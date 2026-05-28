# SeemsSmartToMe

> Real-time conversation assistant prototype (R&D, paused).

Web Speech API in the main thread, two web workers for topic extraction and enrichment, OpenAI as the optional intelligence layer — all in the browser, no backend.

**Status:** R&D · paused since September 2025. See [`docs/RETROSPECTIVE.md`](docs/RETROSPECTIVE.md) for what worked and why it was shelved.
**Origin:** internal name *Agente Insider* — kept here as a public proof of execution on browser speech + worker-based AI pipelines.

This is a **side experiment**, not a flagship product. It lives in the portfolio as evidence of the workflow, not as a maintained app. If a future project needs a similar pipeline (always-on mic → topic extraction → external enrichment), this repo is the reference implementation to fork from.

---

## Problem explored

When two people are talking — a meeting, a sales call, a medical consult — relevant context is often one search away but nobody breaks the conversation to look it up. The prototype asks: can a browser-only agent listen, periodically distill what is being said into topics, and surface trustworthy enrichment (news, links, insights) in a side feed without ever leaving the page?

Constraints chosen on purpose:

- **Web-first, no native.** All capture happens through the Web Speech API.
- **Bring-your-own-keys.** Keys live in `localStorage`, never in a backend. The repo has no server.
- **Workers do the heavy lifting.** Summarization and enrichment run off the main thread so the UI stays responsive while the mic is open.
- **Offline-graceful.** Without keys, the app falls back to a local keyword extractor and search-link suggestions so the demo never blanks out.

## Stack

- **React 19** + **TypeScript** + **Vite 7**
- **TailwindCSS 4** (PostCSS pipeline)
- **Zustand** for app state
- **Web Workers** — `orchestrator.worker.ts` (summarization + topic extraction), `enricher.worker.ts` (insights + search links)
- **IndexedDB** (`idb-keyval`) for history cache
- **Vitest** + Testing Library + happy-dom for unit tests
- External API (optional, user-supplied): OpenAI Chat Completions (`gpt-4o-mini`). Earlier branches also called NewsAPI and Bing Web Search; both were removed when the enrichment path was simplified to OpenAI-only — see commit `4299a15`.

See [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) for the data flow.

## Quick start

Requires Node 20+ and a Chromium-based browser (Web Speech API support).

```bash
cp .env.example .env      # add an OpenAI key if you want LLM topics + insights; optional
npm install
npm run dev               # http://localhost:5173
npm test                  # vitest
npm run build             # tsc -b && vite build
```

Without an OpenAI key the app still runs: transcription works, topics come from a local keyword extractor (`src/utils/summarize.ts`), and the enrichment column shows Google / Google News search links instead of LLM-generated insights.

## Project layout

```
src/
  App.tsx                          UI shell, mic control, feed
  store.ts                         Zustand store (settings + history)
  workers/
    orchestrator.worker.ts         buffer → topics (OpenAI or local fallback)
    enricher.worker.ts             topics → insights + search links
  utils/
    summarize.ts                   offline keyword extraction
    db.ts                          IndexedDB persistence
public/
docs/
  ARCHITECTURE.md                  data flow + design choices
  RETROSPECTIVE.md                 what worked, what broke, why it paused
```

## Status and intent

- **Paused since 2025-09-17.** Last commit fixed an orchestrator typing edge case; the pipeline works end-to-end but the product question (who actually wants an always-on listener in the browser tab?) was not answered, so the experiment was shelved.
- **Not maintained.** Issues and PRs may not be reviewed. Dependencies will drift.
- **Reusable parts.** The worker layout (`orchestrator` + `enricher`) and the offline-graceful enrichment pattern are the bits worth lifting into other projects.

## Author

[Lucas Dickel Canova, MD](https://www.lucascanova.com.br) — surgeon and endoscopist building software at the intersection of clinical workflow and AI.

- Portfolio: https://www.lucascanova.com.br/portfolio
- Email: knovihax@gmail.com

## License

[MIT](LICENSE).
