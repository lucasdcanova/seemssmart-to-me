# Retrospective — why this prototype was paused

A short, honest write-up. The repo is shelved, not abandoned: a few of the choices below are worth lifting into other projects, and a few are the reason this one stopped.

For the system itself see [`ARCHITECTURE.md`](ARCHITECTURE.md). For status and intent see the root [`README.md`](../README.md).

## TL;DR

The pipeline (mic → topics → enrichment → side feed) works end-to-end in a Chromium browser with an OpenAI key. The reasons it was paused are about **product**, **distribution** and **browser fragmentation** — not the architecture:

1. Web Speech API behaviour is too inconsistent across browsers to ship as a serious product.
2. Bring-your-own-key is fine for a demo, hostile for real users.
3. The core hypothesis ("people want a co-pilot listening to their conversations in a browser tab") never produced a clear yes during informal testing.

## What worked

### Two-worker split
Putting topic extraction and enrichment in separate workers paid off immediately. They have different latency profiles — extraction is periodic and cheap (~300 tokens), enrichment is bursty and slow (~800 tokens, sometimes 5–10s). With one worker, every slow enrichment call would stall the next extraction tick; splitting them keeps the orchestrator on its cadence even when the enrichment call times out.

The contract between the workers is intentionally tiny (one message in, one message out, both shapes typed). That contract is the most reusable thing in the repo.

### Offline-graceful fallback
Every external dependency has a non-empty fallback path:

- No OpenAI key → `utils/summarize.ts` extracts keywords locally with a stopword filter.
- OpenAI call fails or returns non-JSON → fall back to keyword extraction.
- Empty topic list → fall back to "keep this on your radar" placeholders so the UI never blanks.
- No key on the enricher → Google / Google News search-link cards.

This is one of the few patterns I would copy into a clinical app verbatim. Clinical UIs that ghost on you when an API is down lose trust fast; a degraded but populated state is almost always better than a spinner that never resolves.

### `withTimeout` on every vendor call
The enricher wraps its OpenAI fetch in a 10-second `Promise.race`. Tiny piece of code, large impact: a single slow upstream cannot freeze the worker, and the user sees a graceful "we couldn't enrich this" instead of a stuck card. Worth copying.

### Zustand + `localStorage` persistence
For a single-page R&D app this was the right amount of state management. The Zustand `persist` middleware with `partialize` keeps the keys but not the transcript history, which is the privacy default I wanted anyway.

## What broke

### Web Speech API fragmentation
The biggest single reason the prototype is paused. The API has three different realities:

- **Chrome / Edge / Brave**: works, but uses Google's cloud recognition behind the scenes. Quality is good, latency is acceptable. Tab must stay foregrounded; switching tabs sometimes silently stops recognition.
- **Safari**: partial support, dictation-style only, frequent disconnects on longer sessions. Not viable for the use case.
- **Firefox**: effectively unsupported as of 2025.

A product that only works in Chromium is fine for an internal demo but a non-starter for a clinical setting where Safari and Firefox are common. The honest fix is a backend that does the recognition (Deepgram / Whisper streaming), and that turns the whole "no server" constraint into a lie.

### Bring-your-own-key in the client
Documented in `ARCHITECTURE.md` as an intentional R&D choice. It still bears repeating that this is **not safe for a real deployment**:

- Keys live in `localStorage`. A shared device leaks them.
- The OpenAI key is sent on every request from the browser. Any extension with `webRequest` access can read it.
- There is no rate limit and no per-user accounting. A misbehaving page or a leaked key can run up a bill fast.

For an R&D demo this was the right amount of code (`zero` backend, ~400 lines of frontend). For anything user-facing the keys must move behind a server proxy. The cost of building that proxy turned out to be the moment I stopped, because building it would also pull in auth, billing, logging, GDPR/LGPD review — i.e. it stopped being a weekend experiment.

### Worker contract drift
The enricher worker went through three signatures in a month:

1. `topics + newsApiKey + bingKey + openaiKey`
2. `topics + openaiKey` (NewsAPI / Bing removed in commit `4299a15`)
3. Same shape, but with stricter `withTimeout`.

`.env.example` and the README kept claiming `VITE_NEWSAPI_KEY` / `VITE_BING_API_KEY` for weeks after the code stopped reading them. That is the kind of slow honesty bug you only catch by re-reading the docs from a stranger's perspective — which is exactly the reason the Round 2 portfolio polish fixed it (this commit and the previous one).

### OpenAI "invent realistic news titles" prompt
The enricher prompt currently asks the model to *invent* news titles when no real source is available (see lines 70–84 of `src/workers/enricher.worker.ts`). That was a deliberate Mechanical-Turk-of-a-fallback in late iterations, but it is a hallucination factory: the titles look plausible, the URLs are search redirects, and a user could mistake them for real headlines. If this code ever moves into a clinical tool, that prompt has to go.

## What I would do differently

If I picked this back up tomorrow, the order of operations would be:

1. **Backend first.** A small Node service that proxies OpenAI, holds the keys, and rate-limits per user. That alone unlocks Safari/Firefox via a streaming-ASR endpoint and removes the BYO-key footgun.
2. **Pick a real ASR.** Deepgram or Whisper streaming, with VAD. Drop the Web Speech API as the production path; keep it as an offline-graceful fallback only.
3. **Kill the "invent news" prompt.** Either wire a real news API back in (NewsAPI / Brave Search / Tavily) or surface "no curated source yet, here are search links" honestly. The prototype's current behaviour is fine for an R&D demo, not for a tool a clinician would trust.
4. **Pick one user.** The original brief was "anyone in a conversation". That is too broad. A medical-consult listener, a sales-call co-pilot and a journalist interview tool look the same on day one and diverge by day thirty. Picking one would have killed half the design surface.

## What stays useful

Even paused, these patterns earned their keep and have been or will be reused in other projects:

- The two-worker split (`orchestrator` cheap, `enricher` expensive) → portable to any always-on capture pipeline.
- The `withTimeout` Promise race → trivial to drop into any vendor-fetching code.
- The "never empty-state when a key is missing" rule → applied in clinical UIs since.
- The Zustand-`persist`-`partialize` pattern for keeping settings but not data → reused.

That is the honest scoreboard. Useful pieces, a real architectural lesson about worker boundaries, and a product hypothesis that did not earn a follow-up.
