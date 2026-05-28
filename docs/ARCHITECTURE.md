# Architecture

Short tour of the data flow. The whole thing runs in the browser — no backend.

## High-level flow

```
   ┌──────────────┐   chunks    ┌────────────────────────┐
   │ Web Speech   │ ─────────▶  │ orchestrator.worker.ts │
   │ Recognition  │             │  - buffer transcript    │
   │ (main thread)│             │  - every N seconds:     │
   └──────────────┘             │    extract topics       │
          ▲                     │    (OpenAI chat or      │
          │ start/stop          │    local keyword fallb.)│
          │                     └───────────┬─────────────┘
   ┌──────┴───────┐                         │ topics
   │   App.tsx    │                         ▼
   │ (React 19 +  │             ┌────────────────────────┐
   │  Zustand)    │ ◀──────────  │ enricher.worker.ts     │
   │              │ news/insights│  - OpenAI chat → 3      │
   └──────┬───────┘             │    insights + 3 items   │
          │                     │  - offline / no-key:    │
          ▼                     │    Google search links  │
   ┌──────────────┐             └────────────────────────┘
   │  IndexedDB   │
   │ (idb-keyval) │  history cache, settings
   └──────────────┘
```

## Threads and modules

- **Main thread (`src/App.tsx`)** — owns the Web Speech `SpeechRecognition` instance, the Zustand store, and the UI. It forwards transcript chunks to the orchestrator and renders whatever the workers emit.
- **`src/workers/orchestrator.worker.ts`** — accumulates transcript text in a buffer and, on a configurable cadence (10s or 30s), produces a fresh set of topics. With an OpenAI key it calls a chat completion; without one it falls back to `utils/summarize.ts` (local keyword extraction).
- **`src/workers/enricher.worker.ts`** — receives topics and (with an OpenAI key) asks `gpt-4o-mini` for three insights plus three news-style items in a strict JSON envelope. The call is wrapped in a `withTimeout` race (10s) so a slow vendor cannot stall the feed. Offline / no-key mode returns Google and Google News search-link cards instead. An earlier branch also called NewsAPI and Bing Web Search — both were removed when the enrichment path was consolidated on OpenAI (`4299a15`); the trade-off is discussed in [`RETROSPECTIVE.md`](RETROSPECTIVE.md).
- **`src/store.ts`** — Zustand store for cadence, language, API keys, transcript, topics and feed. Keys are persisted in `localStorage`; nothing touches a server.
- **`src/utils/db.ts`** — thin `idb-keyval` wrapper for history and settings cache; enables the JSON export feature and the "resume after refresh" behavior.

## Design choices worth calling out

1. **Two workers, not one.** Topic extraction and enrichment have different latency profiles — extraction is periodic and cheap, enrichment is bursty and slow. Splitting them keeps the orchestrator on schedule even when the enrichment call is slow or times out.
2. **Bring-your-own-keys.** All vendor calls happen from the browser with the user's keys. This is fine for an R&D demo but would need a server proxy before any real deployment (CORS, key leakage, rate limiting).
3. **Offline-graceful by default.** Every external dependency has a fallback path. The product never shows an empty state because a key is missing; it degrades to local extraction + search links.
4. **No transcript leaves the device unless the user has a key.** The local-only path is the privacy-preserving default.

## Known limitations (why it was paused)

- Web Speech API support is uneven across browsers; Safari and Firefox are partial-to-none.
- BYO-key is friction for non-developers; productizing would require a backend.
- The "do users actually want an always-on browser listener?" question never got a clear yes during informal testing.

See the root [`README.md`](../README.md) for status and intent.
