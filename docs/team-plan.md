# Four-person build plan

**Build window:** 18–25 Dec 2026 (eight calendar dates inclusive).<br>
**Pre-kickoff boundary:** plans, source docs, README, and diagrams only; no application code or UI mockups.
**Integrated product contract:** see [experience-design.md](experience-design.md) and [requirements-mapping.md](requirements-mapping.md).

## Workstream ownership

| Role | Owns | Handoffs and definition of done |
|---|---|---|
| **A — Agent / backend** | One bounded orchestrator; material retrieval and cited explanations; code diagnosis/probes; Socratic hints; practice grading; gap assessment; path recommendation; mastery verification; schemas and solution-leak guard. | Agrees typed request/event schemas with B and source/graph schemas with C. Done when each model claim is validated against sources, orchestration stops at six tool actions, and only the server policy can mark mastery verified. |
| **B — Frontend / learning UX** | Learn, Practice, and My Path experiences; upload and extraction states; cited explanation; interactive concept map; immediate feedback; code workspace and evidence panel; responsive and keyboard-accessible states. | Agrees API/event contracts with A and graph interactions with C. Done when all six outcomes are reachable from visible UI states, including loading, empty, error, and retry. UI design starts during the event, not before kickoff. |
| **C — Content / data / evaluation** | Curated source pack and extraction fixtures; 48 tagged problems across eight concepts; 20 labeled misconception submissions including five execution-only cases; practice answer keys; acceptance tests and evaluation scripts; volunteer consent/scheduling; measured results, README results table, demo script. | Delivers stable `conceptId`, source citation, expected extraction, answer, and test fixtures to A/B/D. Done when every user outcome has a runnable check and all reported numbers have raw supporting data. |
| **D — Infra / security / hardening** | Auth and per-user isolation; material upload allowlist, extraction/OCR worker limits, deletion/retention path; MongoDB models and migrations; rate limits and secrets; Judge0/Gemini quota tracking; deployment, seed/reset tooling, activity logs, fresh-laptop check, recording support. | Agrees upload and data-retention contract with A/B/C. Done when one learner cannot access another's material/profile, originals are removed after extraction, quota failures are explicit, and the live URL is reproducible. |

Role titles do not imply named team assignments; fill names and availability before kickoff. The final eval-harness split between C and shared contributors remains open.

## Integration contracts

- **A ↔ B:** typed SSE events for `extraction`, `execution`, `explanation`, `evidence`, `hint`, `practice`, `verification`, and `profile_update`; every failure includes a user-actionable recovery.
- **A ↔ C:** stable concept IDs, source citations, answer keys, expected tool outputs, and expected gap/path results.
- **B ↔ C:** concept-board graph schema, source references, interaction checklist, and test fixtures.
- **D ↔ all:** auth/session identity, upload limits, source ownership, retention/deletion, quota errors, and seed/reset behavior.
- **All:** 15-minute daily sync; one shared scope/cut list; no work enters the demo path without a tested integration.

## Day-by-day plan

| Date | A — Agent | B — Frontend | C — Content/evals | D — Infra |
|---|---|---|---|---|
| **18 Dec** | Freeze schemas and agent budget; wire attempt API and Judge0. | Scaffold Learn/Practice/My Path navigation and coding workspace. | Seed concept IDs, source pack, question/problem bank, and extraction fixtures. | Auth, per-user Mongo models, file allowlist, size/page caps, CI/lint, secrets. |
| **19 Dec** | Source retrieval, citation validation, diagnosis schema, one-probe limit. | Material add/import flow, extraction state, cited explanation view. | Verify text/PDF/DOCX/PPTX/image fixtures; label initial misconceptions. | Safe extraction/OCR worker spike; originals cleanup and deletion tests. |
| **20 Dec** | Material-grounded explanation, concept-map generation, Socratic hint loop. | Interactive board (pan/zoom/select/drag/notes), evidence panel, streamed states. | Curate examples and answer keys; validate board nodes against source IDs. | Quota tracker, run logs, extraction limits, error reporting. |
| **21 Dec** | Practice grading, gap assessment, prerequisite-aware next action. | Practice feedback, gap view, “Why this next?”, profile/history states. | Finish 48 tagged problems and 20 labeled submissions; start outcome checks. | Profile persistence, demo account seed/reset, activity route. |
| **22 Dec** | Independent verification gate and full cross-mode state machine. | Connect material → board → practice → code proof flow; mobile/accessibility pass. | Run required acceptance suite and report failures, not just passes. | Staging deploy and end-to-end security/data-isolation tests. |
| **23 Dec** | Fix integration defects only; stabilize latency and model schemas. | Visual polish, responsive states, keyboard navigation. | Finish README, citations, measured-results tables, demo script. | Production hardening, rate limits, deployment, keep-alive and backup plan. |
| **24 Dec** | On-call bug fixes; no scope expansion. | Support demo and capture approved screens during build week. | Run volunteer pre/post checks with consent; record evals and limitations. | Test public URL on a fresh laptop; record 2–3 minute demo. |
| **25 Dec** | Freeze and verify release candidate. | Freeze. | Verify README, AI declaration, and evidence links. | Check secrets, repo state, live URL, submit early. |

## Release gates

- **By end of 19 Dec:** supported source types produce inspectable text or a clear extraction failure; citations point to a source location.
- **By end of 20 Dec:** a grounded explanation and concept graph render; board interactions preserve the graph and its references.
- **By end of 21 Dec:** practice feedback, evidence-backed gaps, and a personalized next action use the same concept profile.
- **By end of 22 Dec:** the six user-supplied outcomes work in one complete journey, including the independent mastery gate.
- **By 23 Dec noon:** feature freeze. Afterwards only polish, fixes, and recovery improvements.
- **Before submission:** raw eval data, volunteer consent, fresh-laptop setup, AI declaration, no secrets, real demo history, and public repository all checked.

## Scope protection and fallback

Do not cut any of the six requested outcomes. Reduce breadth instead:

1. One introductory CS unit and its eight-concept prerequisite map.
2. Prefer the tagged bank to unconstrained generation when model quota or latency is poor.
3. Keep the whiteboard to cited concept nodes, edges, drag/pan/zoom, and notes; omit freehand drawing and collaboration.
4. Support the stated file allowlist but cap file size/pages and OCR work; unsupported or low-confidence input must fail explicitly with a paste-text path.
5. Keep review scheduling as stored dates and a due card; do not build a scheduler service.
6. If a day slips, cut secondary animation, chart polish, and optional language support before ingestion, whiteboard, feedback, gap assessment, or path recommendation.

## Risks to track

| Risk | Mitigation / verification |
|---|---|
| OCR produces wrong text or citations | Test scanned fixtures; surface confidence/warnings; cite only validated page/slide/passages. |
| Uploaded content contains prompt injection | Treat extracted text as untrusted source data; delimit it, ignore embedded instructions, and validate tool output. |
| Private material leaks between users | Owner-scope every query and delete path; test cross-user access denial. |
| Gemini/Judge0 free quota or latency | Cap calls, cache stable stages, stream progress, track usage, and provide explicit retry/fallback. |
| Whiteboard becomes a feature sink | Use graph schema and interaction checklist; no general-purpose drawing tools. |
| Team builds modules that do not integrate | Agree contracts on day 18; integrate a vertical slice daily. |
| Small volunteer sample looks stronger than it is | Report raw scores, sample, and caveats; do not generalize or invent gains. |
