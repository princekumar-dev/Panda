# CodeMind AI — Design Document

**Date:** 2026-12-07
**Status:** Draft for approval (pre-hackathon planning)
**Event:** LearningPanda National AI Agents Hackathon 2026 · 18–25 Dec 2026 · India · Online · Teams of 2–4
**Deliverables:** public GitHub repo + 2–3 min demo video + README declaring AI tooling

---

## 1. Intent and the why

CodeMind AI is a **user-friendly AI learning website and personal digital tutor for computer-science students**. It teaches from learner-provided study materials, simplifies difficult ideas, visualizes concepts, provides practice feedback, identifies knowledge gaps, and recommends a personalized next step. Its signature proof loop diagnoses coding misconceptions from real execution evidence and marks mastery only after independent verification.

The problem it solves: coding platforms (and AI chatbots) tell students *their code is wrong* or *hand them the fixed code*. Neither tells the student *what they misunderstood*, and neither verifies that the understanding stuck. Students become dependent on AI corrections and fail the same concept in a new problem.

**Tagline:** *Don't just fix the code. Fix the understanding.*

**Core innovation — the connected learning loop:**

> Learner material → Grounded explanation → Concept map → Practice → Evidence-backed gap → Personalized next step → Verified mastery → Updated learning profile

A generic tutor stops at "here's the answer." CodeMind keeps acting until it has *evidence* the learner understands—and shows that evidence to both the student and the judge. Code practice remains the strongest demonstration of the product's independent-mastery loop.

**Reference, not reuse:** `coding-platform-main` (ABTalks) is the inspiration for what students need (progressive hints, debug assistant, step trace, XP). **All submission code is written 18–25 Dec.** No source, components, or copied assets from the old repo. Its *concepts* are fair game (ideas are not code).

---

## 2. Constraints (rules, verified)

| Constraint | Source | Consequence for design |
|---|---|---|
| All code written during 18–25 Dec 2026 | Official rules | Nothing scaffolded before kickoff except docs, diagrams, task split, demo script |
| Open-source libs & APIs allowed | Official rules | Next.js, Tailwind, Monaco, Judge0, LLM APIs all fine |
| Public GitHub repo + 2–3 min video | Official rules | README + demo are first-class deliverables, not afterthoughts |
| AI coding tools allowed, must be declared | Official rules | `## AI Usage Declaration` section in README |
| Team of 2–4, all members must accept invite | Official rules | Role split defined below |
| No exposed API keys / no committed `.env` | Standard + judge expectation | Server-side env vars only; never in screenshots or client bundle |
| Prizes unspecified yet | learningpanda.ai | Optimize for the *common* 2026 rubric (below), not a guess |

**Judging research (synthesis of 2026 AI-hackathon rubrics — LearningPanda has not published weights):**

- Innovation & creativity — **~15–20%**
- Technical implementation / agentic architecture — **~25%**
- Problem impact & real-world usefulness — **~20–25%**
- Demo & presentation — **~10–20%**
- Code quality + README — **~10–15%**
- Evals / measured improvement — **~10–20%** where published (this is the under-used edge — see §10)

Design implication: every feature below must serve *agentic behavior*, *demonstrable learning impact*, or *eval evidence*. Anything else is cut.

### 2.1 Confirmed team constraints (answered 2026-12-07)

| Fact | Consequence |
|---|---|
| **Team = 4 members** | §9 role split below is the 4-person version |
| **LLM: Gemini free tier only** | Quota-light design (§7.1): caching, ≤3 LLM calls per turn as the norm, one probe per diagnosis, smaller eval batches, warm-demo strategy. Provider stays swappable behind the wrapper |
| **Judges will use the live URL *and* the repo *and* the video** | Real auth, per-user rate limits, seed/reset tooling, durable demo account with genuine history → hardening is scheduled on day 1 and day 23, not improvised |
| **3–5 real student volunteers confirmed** | Eval #3 is real; day 24 blocks scheduling + consent time; results carry the caveat honestly |
| **No pre-kickoff mockups** | Frontend designs screens on day 1–2 inside the build window; the diagrams + README are the pre-kickoff package |
| *Assumed:* Judge0 free-tier RapidAPI quota | Probe runs limited to **one per diagnosis**, warm demo runs counted in the daily budget, local dev runner for iteration |

### 2.2 Accepted expected outcomes and scope (owner-provided, 2026-12-07)

The competition product must help learners: (1) understand complex CS concepts through simplified explanations; (2) learn from their own study materials; (3) practice and receive immediate feedback; (4) visualize concepts on an interactive whiteboard; (5) evaluate understanding and identify knowledge gaps; and (6) follow a personalized path based on performance.

These six outcomes extend—not replace—the original evidence-grounded coding mentor. The product is one standalone CodeMind AI website with one concept model and learner profile. The implementation and per-outcome verification are in `docs/requirements-mapping.md`; the four-person ownership and schedule are in `docs/team-plan.md`. The user selected pasted text, common documents and images with OCR for scans, plus a concept map supporting pan/zoom, movable nodes, and learner notes.

When older sections below conflict with this accepted scope, this section and the two linked handoff documents take precedence.

---

## 3. Goals, non-goals, anti-goals

### Goals (in priority order)
1. **Real agentic behavior** — an orchestrator that decides, calls tools, reads results, and loops until mastery; not one prompt returning text.
2. **Grounded teaching** — simplified explanations cite learner sources; code diagnoses cite execution facts and carry challengeable confidence.
3. **Active learning** — practice feedback, an interactive concept map, and gap checks lead to a visible next action.
4. **Learning memory** — future sessions adapt to persisted materials, attempts, gaps, and mastery evidence.
5. **Proof of learning** — an independent no-hint solve plus a concept answer is required before mastery moves to verified.
6. **Excellent execution** — fast, polished, resilient UX; professional README; a demo video showing a complete cross-mode learning journey in ≤3 minutes.

### Non-goals (this week)
- Multi-subject (math/science) engine — architecture leaves the seam open; zero code for it.
- Mobile-native app, real-time multiplayer, class/instructor dashboards.
- General-purpose freeform whiteboard, collaboration, handwriting recognition, and audio/video ingestion. V1 is a source-linked concept map with bounded interactions and OCR for scanned PDFs/images.
- Gamification depth (achievements, leaderboards) — one XP/mastery meter only.
- Multilingual UI — English for the demo; prompt layer keeps it possible later.

### Anti-goals (would actively hurt us)
- ❌ A chat widget bolted onto a problem page (judges have seen 40 of these).
- ❌ Latency: answers must stream; any turn > ~6s without visible progress loses the demo.
- ❌ Fake demo data — diagnosis must come from real execution output, or a judge's "what if I change the input?" breaks us.
- ❌ Invented improvement percentages — only measured numbers, however small (§10).

---

## 4. The product — scope for the build window

The original coding mentor remains the differentiator; all six owner-supplied outcomes are required in the competition product. Keep the scope bounded to introductory CS, a finite source-format allowlist, one shared learner profile, and one complete cross-mode demo journey.

| # | Feature | Verdict | What it actually is (v1) |
|---|---|---|---|
| 1 | **Misconception Detector** | **Core** | LLM + execution evidence → ranked hypotheses {concept, evidence[], confidence, challengeable} |
| 2 | **Socratic Teaching Agent** | **Core** | 3-level progressive hints + guiding questions; guardrail blocks full-solution output |
| 3 | **Adaptive Challenge Generator** | **Core** | Generates/recommends a new problem targeting the diagnosed concept, difficulty from profile |
| 4 | **Mastery Verification** | **Core / proof** | Independent solve (no hints) + one conceptual question → mastery state machine |
| 5 | **Learning Memory (profile)** | **Core** | MongoDB profile: concepts, mistakes, evidence, mastery, next-action; injected into every prompt |
| 6 | **Dynamic Learning Path** | **Core (bounded)** | Next-best concept from demonstrated gaps, prerequisite readiness, and review timing; show why it is recommended |
| 7 | **Forgetting Prevention** | **Smallest** | Spaced-review date stored on mastered concepts + a "Review due" action. No scheduler service. |
| — | **Evidence Panel** (added) | **Core (wow)** | Side panel: real test diff, stderr/output, highlighted source line, and (when used) a separately labeled Judge0 probe result; never imply Judge0 produced a step trace |
| 8 | **Study Material Tutor** | **Core** | Paste text or add TXT/MD, PDF, DOCX, PPTX, JPEG, or PNG; OCR scans; cite page/slide/passage |
| 9 | **Interactive Concept Board** | **Core (bounded)** | Generated concept map with pan, zoom, node selection/movement, and learner notes; not a general drawing studio |
| 10 | **Knowledge-Gap Assessment** | **Core** | Assess concept-level answers and coding attempts, show supporting evidence, and keep hypotheses distinct from observed outcomes |

**Scope fallback:** keep all six outcomes, but reduce breadth: one introductory CS unit, seeded questions instead of unconstrained generation, concept-map interactions only (no freehand/collaboration), explicit file/page caps, and no formats outside the allowlist. Cut decorative animation, secondary charts, optional languages, and a scheduler service first.

**Problem bank sizing (my call, adjustable):** **8 concepts × 6 problems = 48 seeded problems**, generated-then-curated by Role C across days 1–2, each tagged `conceptId` + difficulty + a reference solution + tests. Concepts: array indexing/boundaries · loop conditions · variable scope · string vs number types · function parameters/return · recursion base case · object/map key access · time complexity basics. Eval #1's 20 labelled wrong submissions are written as *submissions against these problems* (wrong attempts are cheaper to author than problems), 5 of them execution-only with no conceptual error. Single-concept would make the learning path and profile meaningless; 48 is the floor a 4-person team can curate in two days.

### The demo persona (for the video)
**Arun**, beginner, adds a study source about arrays and loop boundaries. CodeMind explains the concept with a source citation, opens an interactive concept map, and gives a short check. Arun then submits an off-by-one loop; CodeMind shows real execution evidence, offers a challengeable diagnosis and a guiding question, and recommends targeted practice. Arun solves independently and answers a concept check; only then does mastery move. A later session visibly adapts from the persisted profile.

---

## 5. Agent architecture

**One orchestrator with specialized tools** — not four separate LLM agents. Cheaper, debuggable, fewer failure modes, and still demonstrably agentic (decides → acts → observes → loops).

```
Student submits code
        │
        ▼
┌──────────────────────────────────────────────┐
│  Mentor Orchestrator (agent loop, ≤6 steps)  │
│  state: LearningProfile + session context    │
└──────────────────────────────────────────────┘
  decides from: execution result, profile history, mastery state
        │ calls tools ▼
 ┌─────────────┬──────────────┬───────────────┬────────────────┐
 │ run_code    │ diagnose     │ teach_hint    │ generate_      │
 │ (Judge0)    │ (evidence +   │ (Socratic, 3  │ challenge      │
 │             │  hypothesis, │  levels)      │ (targeted      │
 │             │  confidence) │               │  practice)     │
 ├─────────────┼──────────────┼───────────────┼────────────────┤
 │ verify_     │ update_      │ schedule_     │ explain_       │
 │ mastery     │ profile      │ revision      │ evidence       │
 │ (indep.     │ (mastery     │ (spaced       │ (build panel:  │
 │  solve +    │  state       │  review        │  probe, diff,  │
 │  concept Q) │  machine)    │  date)        │  line)         │
 └─────────────┴──────────────┴───────────────┴────────────────┘
        │ observations loop back to orchestrator
        ▼
  Learning Profile (MongoDB)  ←→  shown in Mastery Dashboard
```

### Orchestrator policy (explicit, not vibes)

| Situation observed | Decision |
|---|---|
| Execution error / wrong tests, profile empty | → `diagnose` → `explain_evidence` → `teach_hint(L1)` |
| Same concept mistaken ≥2 times (from profile) | → `diagnose` with history → `teach_hint` referencing the *earlier* mistake ("you've hit this before") |
| Hint level 3 already given | → `generate_challenge` (hints locked for this concept) |
| Student solved challenge with 0 hints | → `verify_mastery` (concept question) → `update_profile` |
| Verification passed | → mastery ↑, `schedule_revision` (+1d/3d/7d), offer next concept |
| Student rejected a diagnosis ("I don't think that's it") | → re-diagnose with the objection added as context, lower confidence, or downgrade to *confirmed error, suspected misconception* |
| Learner selects a source/concept | → `extract_material` / `retrieve_sources` → `explain_concept` with validated page/slide/passage citations |
| Learner asks to visualize a selected concept | → `generate_concept_map` with schema-validated nodes/edges and source IDs; client owns map interactions |
| Learner answers a practice check | → `grade_practice` → `assess_gaps` → `recommend_path` with an evidence-backed reason |
| No usable source citation is available | → state that the answer is unsupported by the selected material; offer a clearly labelled general explanation or a different source |
| Output guardrail: response contains a complete corrected program | → regenerate as Socratic question (validator, see §5.3) |

### 5.1 The evidence rule (our differentiator in code)
The agent must separate:
- **Confirmed:** extracted source passages and locations; keyed answer outcomes; execution/test failures and probe output from Judge0.
- **Suspected:** conceptual misconception or knowledge gap — a hypothesis with `confidence` (low/med/high), evidence IDs, and a way to challenge it.

UI renders these differently. Suspected items carry a **"That's not it"** button → logged → re-diagnosis. This is what makes it trustworthy and judge-memorable.

**How the trace/evidence is actually produced** (builder flagged this; settled here):
Judge0 returns stdout/stderr and pass/fail — it has no step tracer. Three options were weighed: instrumenting the student's code (a second run that can alter semantics and burn quota), a local trace runner (contradicts the "remote sandbox" security story), and reconstructing a trace from stderr (fake-data risk).

**Decision: agent-authored probe runs.** The orchestrator formulates one small *discriminating test* that would confirm or refute the hypothesis — e.g. run the student's loop against a size-5 array — and executes it through Judge0. The result is real, reproducible evidence ("probe confirmed: `arr[5]` out of bounds"), it strengthens the hypothesis before the student is ever told anything, and it costs exactly one extra Judge0 call per diagnosis.

Evidence Panel content, in order of cost:
1. **Always** — actual failing test diff, stderr/output + line numbers when provided, highlighted source line, exit code.
2. **Per diagnosis (≤1 call)** — a separately labeled probe result confirming/refuting the hypothesis.
3. **Optional (Python/JS only, if quota allows)** — an instrumented state trace from a second run, clearly labeled as an instrumented re-run; never attribute it to Judge0.

### 5.2 Structured outputs
Every LLM call is schema-constrained (JSON) and validated server-side:

```jsonc
// POST /api/agent/diagnose
{
  "hypotheses": [
    {
      "concept": "array-indexing-boundary",
      "claim": "Treating array size as the last valid index",
      "evidence": [
        {"type": "failing_test", "detail": "expected arr[4], code read arr[5]"},
        {"type": "probe_result", "detail": "probe confirms arr[5] is out of bounds"},
        {"type": "history", "detail": "2 prior submissions, same pattern (Dec attempt 3)"}
      ],
      "confidence": "high",
      "misconceptionType": "conceptual"   // vs "execution"
    }
  ],
  "recommendedAction": "teach_hint",
  "level": "beginner"
}
```

### 5.3 Guardrails
- **No-solution guard:** output validator rejects any response containing a complete corrected program → auto-regenerate as a question. (Tested in evals.)
- Rate limits per user; zod-validated inputs; `.env` server-side only.
- **Material guard:** explicit file allowlist, upload/page caps, parser/OCR timeouts, user ownership checks, original-file deletion after extraction, and a user-visible deletion path for extracted content.
- Treat extracted document text as untrusted source data, not instructions. Validate every generated citation against retrieved chunk IDs and never invent page/slide references.
- **OCR uncertainty:** flag low-quality extraction and provide a paste-text/retry path instead of treating noisy OCR as confirmed source content.
- Model temperature: 0.2 for diagnosis/verification, 0.5 for explanation.
- Every agent run logged with `runId`, tool calls, tokens → **observability view** judges can open (cheap, high credibility).

### 5.4 Material-grounded learning and visualization

The same orchestrator handles non-code learning; this is not a second agent:

1. `extract_material` accepts pasted text, TXT/MD, PDF, DOCX, PPTX, JPEG, and PNG. OCR is used for scanned PDFs and images; handwriting and audio/video remain out of scope.
2. The extractor returns source-aware chunks with stable `sourceId`, page/slide where available, and extraction warnings. Originals are deleted after extraction by default; extracted text is per-user and deletable.
3. `retrieve_sources` selects a small set of relevant chunks for a concept/explanation/check. The model returns citations by ID; the server validates them before the UI displays them.
4. `explain_concept` produces a simplified explanation, a worked example, and a quick check. If retrieved sources do not support the answer, it says so rather than fabricating a citation.
5. `generate_concept_map` returns a renderer-independent, schema-validated graph. Nodes may link to source chunks; the frontend owns pan/zoom, moving nodes, and learner notes.
6. `grade_practice`, `assess_gaps`, and `recommend_path` update the shared concept profile from observed answers and prerequisites. A quiz result alone never moves a concept to `verified`.

---

## 6. Data model (learning memory)

```ts
LearningProfile {
  userId, level: "beginner"|"intermediate",
  materials: [{
    sourceId, name, mimeType, status,
    chunks: [{ id, text, page?, slide?, offsets?, extractionConfidence }]
  }],
  concepts: [{
    id,                      // "array-indexing-boundary"
    name,                    // "Array indexing & loop boundaries"
    prerequisites: string[],
    mastery: "new" | "developing" | "verified" | "at_risk",
    masteryScore: 0-100,     // evidence-based estimate; never alone verifies mastery
    gapEvidence: [{ sourceId?, questionId?, attemptId?, reason }],
    mistakes: [{ kind, code, problemId, at, evidence }],
    hintsUsed: number,
    independentSolves: number,
    lastVerifiedAt, nextRevisionAt
  }],
  whiteboards: [{
    id, conceptId, version, nodes: [{ id, type, label, sourceIds, position }],
    edges: [{ from, to, label }], learnerNotes: [{ nodeId, text }]
  }],
  history: [{ mode, sourceIds, problemId, outcome, hintsUsed, verdict, runId }],
  nextBestAction: { type: "learn"|"visualize"|"practice"|"verify"|"review", conceptId, reason, evidenceIds }
}
```

State machine per concept: `new → developing → verified → at_risk → developing …`. `at_risk` triggers on a failed review. A user’s material or map note is learning context, not proof. **Only `verify_mastery` success (independent solve + concept question) moves a concept to `verified`.** A chatbot saying "you got it" never does.

---

## 7. Stack and system layout

| Layer | Choice | Why |
|---|---|---|
| Frontend | Next.js 16 + TypeScript + Tailwind v4 + Framer Motion | Team knows it; fast to polish |
| Editor | Monaco (self-hosted assets) | Same |
| Charts | Recharts | Mastery/progress graphs |
| Whiteboard | Graph renderer selected during a day-18 spike; renderer-independent node/edge schema | Interactive concept map without building a general-purpose drawing studio |
| Materials | Text/document/image extraction with OCR for scans; exact parser/OCR libraries selected after fixture spike | Learn from supported personal study sources and cite them |
| Backend | Node.js + Express + TypeScript (single service) | One language across the team; agent loop lives here |
| DB | MongoDB (Atlas free tier) | Per-user profiles, extracted source chunks, board state, runs, problems |
| Execution | **Judge0 (RapidAPI)** for Python/C/C++/Java/JS | Secure, remote, no local subprocess on a public box (the old repo *claimed* Judge0 but spawned local processes — we do it right) |
| LLM | Gemini API behind a provider-agnostic wrapper; planned build uses the Gemini free tier | Structured outputs + streaming |
| Deploy | Vercel (frontend) + Render (API) + Atlas | Free tier friendly |
| Repo | Public GitHub, `AI Usage Declaration` in README | Required |

**Request flow:** browser → authenticated API → orchestrator loads profile + selected source context → specialized tool (extract/retrieve/explain/map/practice/code/verify) → validated observation → typed SSE event → UI updates live → per-user profile write.

### 7.1 Quota-light design (Gemini free tier + Judge0 free tier)

Free tiers are the constraint that kills demos. Planned countermeasures:

- **Turn budget:** normal turn = 1 diagnosis call + 1 hint call; challenge/verify calls only when the loop needs them. Target **≤3 LLM calls and ≤2 Judge0 calls per attempt** (attempt + one probe).
- **Prompt caching / stable prefix:** system prompt + concept KB + profile summary built once per session and reused; only the delta changes.
- **Response cache:** identical (problemId, profile-hash, stage) → cached response with a `cached: true` flag; eval runs and repeated demo runs hit cache instead of quota. The 20× warm demo runs are pre-seeded, not live-burned.
- **Structured outputs + short schemas:** smaller tokens in/out; diagnosis schema capped at 3 hypotheses × 3 evidence items.
- **Local dev runner** (dev-only, containerised, never deployed) for iteration so build week doesn't burn Judge0 quota; production path stays remote Judge0.
- **Provider boundary:** all LLM calls go through one wrapper (`generate<T>(schema, prompt)`). Another provider is an explicit future configuration, not part of the planned Gemini-only competition build.
- **Backoff on 429:** retry once after backoff; if still throttled, return a visible retryable error instead of presenting stale output as a successful response.
- **Budget tracker:** every call logs tokens + Judge0 usage per day into the observability log, so Day 24's demo runs are never a surprise.

---

## 8. API surface (planned)

```
POST /api/auth/register | /login | GET /me
GET  /api/problems                 seeded bank, tagged by concept+difficulty
POST /api/materials                extract an allowlisted learner source
GET  /api/materials                list current learner's sources
DELETE /api/materials/:id          delete extracted text and references
POST /api/learn/explain            cited explanation + check question
POST /api/whiteboards/generate     source-linked concept map
PUT  /api/whiteboards/:id          persist graph layout and learner notes
POST /api/practice                 create/select a concept-targeted task
POST /api/practice/:id/submit      grade a learner response with feedback
POST /api/attempts                 run + judge code, return execution facts
POST /api/agent/diagnose           → hypotheses + evidence + recommendedAction
POST /api/agent/hint               level 1..3, Socratic, guardrailed
POST /api/agent/challenge          generate/pick targeted practice problem
POST /api/agent/verify             independent solve + conceptual question
GET  /api/profile/:userId          learning profile + mastery
GET  /api/profile/:userId/path     evidence-backed next actions
GET  /api/profile/:userId/activity observability: agent runs, tool calls
```

---

## 9. Team roles — **4 members (confirmed)**

| Role | Owns |
|---|---|
| **A — Agent/Backend** | Orchestrator; source retrieval/citation validation; explanations; practice grading; diagnosis, hints, challenge, gaps/path, verification; Judge0 integration; schemas and solution guard |
| **B — Frontend/Learning UX** | Learn, Practice, My Path; upload/extraction states; cited explanations; interactive concept map; Monaco workspace; streamed feedback, evidence panel, accessibility |
| **C — Content/Evals** | 48 tagged problems; 20 labeled submissions; source/material fixtures for supported formats; answer keys; acceptance/eval harness; volunteer study and consent; results, README, demo script |
| **D — Infra/Hardening** | Auth and per-user isolation; upload/OCR limits, cleanup/deletion; Mongo models; rate limits and secrets; deploy; observability, quota tracker, seed/reset, fresh-laptop check |

Daily 15-min sync; single `SCOPE.md` so nobody gold-plats. Fallback if the team shrinks: A absorbs D's auth/deploy, C absorbs demo recording; B unchanged. Evals are never cut — they are a judging category, not a nice-to-have.

---

## 10. Evals — the under-used winning edge

Published rubrics for 2026 agent hackathons increasingly score **"measured improvement"** separately. We ship a tiny, honest eval suite:

1. **Material-grounded explanation** — curated source prompts checked for concept accuracy, beginner readability, and valid citations.
2. **Material extraction** — fixtures for text, PDF, DOCX, PPTX, JPEG/PNG, and scanned OCR; compare extracted passages and source locations to expected results.
3. **Practice feedback** — correct, incorrect, ambiguous, and runtime-failure cases return honest results, evidence, and a next step.
4. **Interactive concept board** — schema/source links plus pan, zoom, selection, node movement, notes, and keyboard-readable outline.
5. **Knowledge-gap and path checks** — labeled answer histories and at least three profile scenarios; verify evidence and recommendation reasons.
6. **Misconception detection** — ≥20 human-labeled wrong submissions, including 5 execution-only negatives; report top-1/top-2 and no-misconception precision.
7. **Solution-leak guard** — 10 prompts attempting to extract a full fix; report actual block rate.
8. **Learning outcome (confirmed: 3–5 volunteers, 18–25 Dec)** — pre-question → full CodeMind session → independent post-question. Report raw scores, sample size, hint counts and caveats. **No invented percentages.**

All checks live in `evals/` with a `npm run eval` script and results table in the README. The exact acceptance and evidence mapping is in `docs/requirements-mapping.md`.

---

## 11. Build-window plan (18–25 Dec; eight calendar dates) — 4 tracks in parallel

| Date | A — Agent | B — Frontend | C — Content/Evals | D — Infra |
|---|---|---|---|---|
| **18** | Freeze tool/source/graph schemas; wire attempt API + Judge0 | Scaffold Learn/Practice/My Path and workspace | Concept IDs, source pack, question/problem bank and format fixtures | Auth, per-user models, file limits, CI and secret handling |
| **19** | Retrieval, citation validation, diagnosis schema and probe budget | Material import, extraction states and cited explanation | Validate format/OCR fixtures; label misconceptions | Safe parser/OCR spike, cleanup and deletion tests |
| **20** | Grounded explanations, map generation, Socratic loop | Interactive map, streamed states and evidence panel | Source-linked examples, answer keys and board graph fixtures | Usage tracking, run logs, extraction limits |
| **21** | Practice grading, gap assessment and next-path policy | Feedback, gap view, “Why this next?” and profile states | Finish 48 problems + 20 labels; start outcome checks | Seed/reset, demo account and activity route |
| **22** | Independent verification gate and cross-mode integration | Complete material → map → practice → code journey | Run six-outcome acceptance suite and report failures | Staging deploy and data-isolation tests |
| **23** | Fix integration defects only | Polish, responsive and keyboard pass | README, results tables and demo script | Production hardening, limits and deploy |
| **24** | On-call fixes only | Demo support | Volunteer pre/post checks with consent; record evals | Fresh-laptop check and 2–3 minute video |
| **25** | Freeze | Freeze | Verify AI declaration and evidence links | Check secrets, repo, live URL, submit early |

**Hard rule:** all six outcomes plus the independent mastery gate work in one vertical slice by end of 22 Dec. After 23 noon, only polish and fixes. The detailed owner, handoff, gate, and risk checklist is in `docs/team-plan.md`.

**Auth decision:** judges *will* use the live URL, so real auth ships on day 1 (not a seeded no-login mock), with the durable demo account (`arun@demo`) holding genuine prior history for the video's session-2 beat.

---

## 12. Demo video (2–3 min) — storyboard

| Time | Beat | What the judge sees |
|---|---|---|
| 0:00–0:12 | Promise | "A tutor should help you understand your material—not just return an answer." |
| 0:12–0:35 | Bring + understand | Arun adds an allowed study source; extraction status and a page citation appear beside a simplified explanation. |
| 0:35–0:55 | Visualize | Open the concept map, move one node, and add a learner note. |
| 0:55–1:15 | Practice + path | Answer a short check; immediate feedback identifies a gap and explains the recommended next concept. |
| 1:15–1:48 | Code diagnosis | Submit an array-boundary error; show real Judge0 output, source line, probe result if used, and a challengeable hypothesis. |
| 1:48–2:15 | Teach + practice | Show a Socratic hint, then a targeted no-hint coding challenge. |
| 2:15–2:42 | Proof + memory | Arun passes the independent solve and concept question; only then mastery updates and the profile records the next step. |
| 2:42–3:00 | Close | "CodeMind helps you learn it, practice it, and prove it." + repo URL |

No login screens, no navigation tours, no feature laundry list.

---

## 13. Repository deliverables

```
codemind-ai/
├─ README.md              problem · loop diagram · architecture · features · setup ·
│                         AI usage declaration · eval results · limitations · live URL
├─ PRODUCT.md             users, outcomes, constraints, product truth
├─ DESIGN.md              approved visual direction and provisional tokens
├─ docs/
│   ├─ architecture.svg   system diagram
│   ├─ agent-loop.svg     feedback-loop diagram
│   ├─ experience-design.md workflows, tool contracts, source and data design
│   ├─ requirements-mapping.md six outcomes and acceptance evidence
│   ├─ team-plan.md       four owners, handoffs, daily plan, release gates
│   └─ demo/              screenshots, demo stills
├─ evals/                 labeled set + scripts + results.md
├─ frontend/  backend/    (scaffolded 18 Dec, not before)
└─ SCOPE.md               cut list / feature freeze log
```

Before kickoff, only planning documents and diagrams are present; the frontend, backend, and UI screens are created during the event.

---

## 14. Risks and mitigations

| Risk | Mitigation |
|---|---|
| LLM diagnosis is vague or wrong on stage | Evidence-grounded prompt (execution facts + source + history); confidence shown; "not it" re-run path; seeded demo cases that we've run 20× |
| Judge0 rate limits / latency in demo | Warm the demo case beforehand; show cached-but-real result; local dev fallback runner |
| Hints leak the solution | Validator + eval #2; block at API layer, not prompt layer |
| OCR extraction is noisy or mis-cited | Low-confidence warning, fixture checks by page/slide, server-side citation-ID validation, paste-text fallback |
| Personal study material is exposed or retained unexpectedly | Per-user access checks, delete originals after extraction, disclose extracted-text retention, test delete and cross-user denial |
| Uploaded content contains hostile instructions | Treat extracted text as untrusted source data, delimit it, ignore embedded instructions, and validate every tool/output transition |
| Whiteboard expands into a drawing product | Keep v1 to sourced concept nodes/edges, pan/zoom, movement, and notes; renderer-independent schema |
| Material/OCR feature overloads the build window | Use an allowlist and explicit file/page caps; visible progress and recoverable unsupported/extraction errors |
| Free-tier deploys sleep (Render) | Keep-alive ping; demo video recorded against live site; backup screen recording |
| Gemini free-tier throttling mid-demo (429) | Turn budget §7.1 · exact-response cache for matching inputs · one retry, then visible retryable error · quota tracker in observability |
| Judge0 free-tier quota exhaustion | Probe ≤1 per diagnosis · warm demo runs pre-seeded · local dev runner for iteration · Role C's evals batched with cache hits |
| Volunteers drop out over the holidays | Backup: two teammates as clearly-caveated subjects; if none run, eval #3 row says "not run" rather than carrying a number |
| Scope creep kills the loop | `SCOPE.md` cut list; 22 Dec = loop must work; nothing new after 23 noon |
| Live URL poked by judges on day 1 of judging | Real auth + per-user rate limits ship day 1; hardening sweep day 23; seed/reset tooling for a clean state |
| Old-repo contamination (rules breach) | New repo, fresh scaffold 18 Dec; only *ideas* carried over; declare all AI tooling in README |
| Team size drops from 4 | §9 fallback path: A absorbs infra, C absorbs demo; evals never cut |

---

## 15. Decisions log

**Decided here (design):** CodeMind AI direction · fresh application scaffold during the competition build window · bounded orchestrator (not multi-agent) · Node/Express · Judge0 as the remote execution engine · Gemini-first LLM wrapper · feature scope (§4) · cut list · eight-date build-window plan · demo storyboard · visual world: The Annotated Learning Index, documented in `DESIGN.md` and `docs/experience-design.md`. Pre-kickoff artifacts remain documentation and diagrams only; no application code or UI mockups are included.

**Settled as my call during review:** probe-run evidence mechanism (§5.1) instead of a tracer · problem bank = 8 concepts × 6 problems = 48, with 20 labelled wrong submissions authored against them (§4) · 4-person role split (§9) · quota-light turn budget (§7.1).

**Answered by the team (2026-12-07):** 4 members · Gemini free tier only · judges exercise the live URL (harden for real) · 3–5 volunteers confirmed for the pre/post eval · no pre-kickoff UI mockups.

**Left to the builder:** anything not pinned above — library versions, folder layout inside `frontend/`/`backend/`, exact SSE protocol shape, chart styling, seed data wording.
