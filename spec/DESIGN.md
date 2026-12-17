# DESIGN — Meta LiveDocs rebuild

Architecture and contracts. Written after SPEC.md is stable.

## Architecture
One repo, two parts. Frontend: React + Vite SPA (query box, live trace
panel, report view with badges, history drawer, export button). Backend:
TypeScript Express server that (a) serves `frontend/dist` in production,
(b) runs the research pipeline, (c) proxies all Meta Model API calls so
the key never leaves the server. Pipeline stages, in order: plan
(entities) → ground (Meta Responses API + web_search, per entity) →
enrich (GitHub REST, free, no key) → synthesize (Meta Chat
Completions, structured JSON report) → verify (mechanical quote-match,
then Muse Spark judge) → render. (The Slice 2 fetch stage — direct
source-page fetches — was deleted in M-2; nothing is fetched anymore.)
Progress streams over SSE; the final report is one JSON object the
frontend renders. Deterministic ranking (adoption + health) is computed
in code; the LLM only writes wording and verdicts.

## Data Model
- Report { id, query, createdAt, entities[], claims[], sources[],
  verdict, traceSummary }. IDs are client-generated UUIDs; history is
  keyed by id, refresh never duplicates.
- Entity { name, repo?, stars?, lastRelease?, healthScore (0–100),
  healthSignals[] }.
- Source { id, url, title, kind, fetchedAt, excerpt }.
- Claim { text, sourceIds[], excerpt, verdict: "verified" |
  "needs-review", reason }.
- No server-side tables. The evidence archive is the Report JSON
  rendered as Markdown on export (client-side).

## API Contracts
- GET /api/health → { ok, model (null when no provider is
  configured), provider, llmConfigured, metaConfigured,
  envWarning (null, or a warning when MODEL_API_KEY is set but the
  active provider is not Meta — QA S3 M1) } (metaConfigured is
  boolean only — never leaks key presence details beyond that).
- POST /api/research { query } → SSE stream, events:
  { type: "plan", entities[] } → { type: "source", source } →
  { type: "progress", stage, detail } → { type: "report", report } |
  { type: "error", message, partial? }.
- POST /api/verify { claim, sourceUrl?, excerpt? } → { verdict, excerpt, reason }
  (also used inside the pipeline; exposed so a judge can re-check a
  single claim). The URL is a reference only: the check runs against
  the supplied excerpt text (the fetch adapter was deleted in M-2, so
  no page is fetched). Without an excerpt the verdict is needs-review.
- All Meta calls use base https://api.meta.ai/v1, Bearer MODEL_API_KEY,
  model muse-spark-1.3. Synthesis requests cap max_tokens; every call
  logs model + input/output token counts server-side (no content logged).
  Token caps (QA S3 C1, 2026-10-27): judge + synthesis caps are 8000
  — Muse Spark spends most of its completion budget on reasoning, and
  a 2000 judge cap truncated the JSON answer (0/7 verified on QA's
  live run). Caps are pinned by unit tests; never cut them without a
  live multi-claim judge re-run.
- Env contract (QA S3 M1, 2026-10-27): Meta activation requires ALL
  THREE vars — LLM_BASE_URL=https://api.meta.ai/v1,
  LLM_MODEL=muse-spark-1.3, MODEL_API_KEY. MODEL_API_KEY alone does
  NOT activate Meta (the client defaults to the FastRouter base when
  the base/model vars are unset). Health reports provider none +
  envWarning in that state; the T-7 deploy checklist requires the
  triple.

## Known limitation — grounded excerpts are summaries, not page quotes (QA S3 M2, 2026-10-27)
- Meta Responses web_search returns url_citations (real: the model did
  browse those URLs) but the "excerpt" attached to a grounded source
  is the model's own summary text from the Responses output — it is
  NOT text copied from the cited page (annotation indices point into
  model output, not page text, so no page quote can be recovered
  from them).
- Consequence for T-5: mechanical quote-match on a grounded claim
  checks the claim's words against Meta's summary, not the page.
  A "Verified" badge on a grounded claim therefore means "the claim
  agrees with Meta's grounded summary of the cited page", which is
  weaker than "the claim appears on the cited page". GitHub-source
  claims are genuinely checked against API data (descriptions,
  release bodies), so the weakness is specific to grounded sources.
- Disclosure (the honest fix — no faked page quotes): the UI labels
  grounded excerpts as grounded summaries wherever they are shown
  (claim details, source details, Markdown export), the header no
  longer says "fetched source" (nothing is fetched post-M-2), and
  this section documents the semantics. Judges reading a report
  should treat grounded Verified badges as summary-agreement, and
  GitHub Verified badges as data-checked.

## Key Decisions
- Decision: Muse Spark 1.3 Standard via Meta Model API — Rationale: it
  is what the application promised and it maximizes the Meta-tooling
  score (rejected: Contributor ids — training clause; Wonder — less
  documented API posture; Llama — retired API).
- Decision: Responses API + web_search for grounding, Chat Completions
  for synthesis — Rationale: grounding returns citations natively;
  chat path is the simplest structured-JSON route with the OpenAI SDK
  (rejected: SerpApi — scope question + cost + weaker tooling score;
  rejected: Responses-only — synthesis JSON is cleaner over chat).
- Decision: Fresh repo, fresh code — Rationale: originality is a
  submission requirement and the team repo must not be touched
  (rejected: forking prior LiveDocs — team artifact + originality risk).
- Decision: Single Render service, no keepalive — Rationale: protects
  the 750h/month budget; wakes on visit (rejected: Vercel + Render
  split — more moving parts; Azure — trial LIMITED).
- Decision: Stateless server + localStorage — Rationale: no DB expiry
  risk (rejected: Postgres — CivicLens free DB expires Nov 24).
- Decision: Mechanical quote-match AND LLM judge for Verified —
  Rationale: either alone is weak; both agreeing is the honest bar
  (rejected: LLM-only verdicts — unverifiable; mechanical-only —
  misses paraphrase support, hence Needs review not Contradicted).

## Risks
1. Responses web_search citation shape differs from third-party docs —
   de-risked by Slice 1's throwaway probe (deleted after); fallback is
   chat synthesis + direct-fetch verification only, with grounding
   citations dropped but quote verification kept.
2. API key / credits / rules acceptance still pending on the maintainer (T-0) —
   de-risked by making T-0 the first task (Oct 26–27) and by the
   pay-as-you-go fallback with a $5 budget log if credits don't land.
3. Oct 31 blackout compresses the schedule against a hard Nov 4
   deadline — de-risked by front-loading Slices 1–2 to Oct 26–30 and by
   a documented cut: if time runs short, Slice 3's LLM judge degrades
   to mechanical-only verification (badge wording changes, spec updated
   first).

## Interim provider (approved 2026-10-26 — the maintainer's "different api key" go)
- Decision: Slice 2 is built NOW on FastRouter (OpenAI-compatible
  `/chat/completions`, base `https://api.fastrouter.ai/api/v1`, model
  `openai/gpt-5.2` — both verified live 2026-10-26 with a tiny call,
  ~$0.00008) because the Meta key is billing-blocked
  (`billing_not_configured`). The LLM client is provider-agnostic:
  base URL + model + key come from env, so Meta's Chat Completions
  endpoint (base `https://api.meta.ai/v1`, model `muse-spark-1.3`)
  plugs into the SAME client at migration.
- Decision: Interim grounding is fetch-based (GitHub API + direct
  docs/README/release fetches), NOT Meta Responses web_search and NOT
  SerpApi. The grounding step is a swappable adapter; migration swaps
  it for Meta Responses + web_search (M-2). Interim report quality is
  lower (fewer sources) but every claim is still source-linked (FR-3).
- RULE: The FINAL submission MUST run on Meta (Muse Spark 1.3 via Meta
  Model API) — the 25% Meta-tooling score depends on it. SPEC.md
  remains the target state; this section records a temporary
  deviation, not a spec change. No interim-provider code ships in the
  submission without migration + full re-verification (M-3).
- MIGRATION DONE 2026-10-27 (M-1/M-2): backend runs on Meta base +
  muse-spark-1.3 + MODEL_API_KEY (goal hidden_files/.env, transient
  local use; Doppler still empty); grounding is Meta Responses
  web_search (backend/src/grounding.ts); the interim fetch adapter
  (backend/src/fetching.ts) is DELETED, not a fallback; the UI
  "Interim provider" note is replaced by a Meta provider label.
  Verification (T-5) and archive/history (T-6) are built on Meta.
  Remaining before T-7: adversarial QA pass + the maintainer browser
  confirmation (M-3 remainder, parent steps).
- Interim key handling: FastRouter key 1 read from Doppler (muse/dev)
  at server start, transiently, never written to disk or printed.
  Note: this is a NEW use of that key (prior scopes: LiveDocs apps,
  TasteRoute, VulnIntel fallback, HackerRank check) — the maintainer's
  "different api key" go authorizes it; he can veto the choice.

## Known limitation — entity resolution can pick an adjacent repo (QA S1–S4, 2026-10-26)
- The vs path resolves correctly and stably (React Query →
  TanStack/query, SWR → vercel/swr, verified across runs).
- The single-topic discovery path can resolve a contender to an
  adjacent repo: "TanStack Query" resolves to a Firebase adapter
  because the top-10 GitHub search results for "TanStack Query" do
  not contain TanStack/query at all (its name is just "query" and
  its description contains neither word) — no scoring tweak can
  recover a repo the search never returns. Likewise, an archived
  true home (e.g. angular/angular.js) can lose to a live adjacent
  repo (a styleguide literally named "angularjs-styleguide"),
  because the live-wins rule has no margin comparison, and the
  score threshold (15) is weak enough that tutorials, style
  guides, and adapters qualify as "found".
- The mismatch is VISIBLE (entity cards show the actual repo) and
  every claim is still sourced to the shown repo — nothing is
  fabricated — but a report can compare the wrong project. The
  UI carries a discovery-path note saying exactly this.
- Deliberately NOT fixed by further heuristic tuning (diminishing
  returns; each tweak risked the vs path). Principled fix is M-2:
  Meta Responses web_search grounding returns canonical project
  pages, and entity resolution can use grounded URLs instead of
  GitHub name guessing. Until M-2, the demo path is the vs query.
