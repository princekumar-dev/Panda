# CodeMind AI experience and architecture brief

**Status:** Approved pre-kickoff product direction; implementation begins 18 Dec 2026.<br>
**Product:** Standalone AI-powered CS learning website and personal digital tutor.<br>
**Visual direction:** The Annotated Learning Index.<br>
**Source of added outcomes:** User-supplied “5. Expected Outcome”; the linked Panda repo contains only a one-line README.<br>
**Build boundary:** Documentation and diagrams only before kickoff; no app source or UI mockups.

## Product synthesis

The original CodeMind idea is an evidence-grounded coding mentor: diagnose why code fails, teach without giving away the solution, and verify independent mastery. The expanded competition outcome adds learning from personal materials, a concept whiteboard, immediate practice feedback, explicit gap evaluation, and a personalized path.

These are not separate tutor products. A shared concept model and learner profile connect **Learn**, **Visualize**, **Practice**, and **My Path**. The coding mentor remains CodeMind's differentiator and the end-to-end demo proof.

## Core learner journey

1. **Bring material:** paste text or add a supported file. The learner sees extraction status and can remove a source.
2. **Understand:** choose a concept and receive a simpler explanation grounded in the learner's source excerpts, with page/slide or passage references.
3. **Visualize:** open a generated concept map; pan, zoom, move nodes, inspect linked explanations, and add personal notes.
4. **Practice:** answer a short knowledge check or solve a coding task. Give correctness and a useful next step immediately.
5. **See gaps:** show which concepts need work, why the system thinks so, and what evidence supports that judgment.
6. **Choose the next step:** recommend a concept based on prerequisites, demonstrated gaps, and review timing; explain the recommendation and allow the learner to choose another.
7. **Prove mastery:** for a concept marked ready, require a no-hint solve plus a conceptual check. Only then change mastery to verified.

### Product areas

- **Learn:** source library, concept selection, simplified explanations, and citations.
- **Visualize:** interactive concept map generated from selected material, with learner-owned notes.
- **Practice:** knowledge questions and code exercises with immediate feedback; code failures open the evidence-grounded Socratic mentor.
- **My Path:** current concept states, evidence-backed gaps, prerequisite-aware next step, and review due.

Avoid a generic chat landing page. The assistant is embedded in the task and must reference a source, an execution result, or the learner's recorded history.

## Study-material contract

### MVP input formats

Support pasted text and an explicit allowlist of TXT, Markdown, PDF, DOCX, PPTX, JPEG, and PNG. Read text-based files directly; use OCR for scanned PDFs and images. Handwriting, audio, video, password-protected documents, and formats outside the allowlist are not silently accepted.

Treat OCR output as fallible. Preserve page/slide and passage coordinates when available, show an extraction warning when text quality is low, and never invent a citation when extraction provides no usable source location. OCR should run with visible progress and a clear retry or paste-text fallback.

### Grounding and privacy

- Extract and chunk material with stable `sourceId`, page/slide, and passage references.
- Retrieve only the relevant chunks for a response; ask the model to cite those IDs.
- Validate every returned citation against retrieved chunks before showing it.
- If the source does not support an answer, say so and ask the learner to select another passage or use a clearly labelled general explanation.
- Delete the uploaded original after extraction. Keep extracted text and source references per account only with clear notice and a delete-material action.
- Never send an entire library to the model when a few relevant excerpts will do. Keep provider keys server-side; document that selected excerpts are sent to Gemini for the requested explanation.
- Apply an explicit file-type allowlist, upload/page caps, per-user rate limits, and safe parser/OCR timeouts. Final cap values and parser choices are day-18 implementation decisions.

## Interactive concept board

The v1 board is a concept map, not a general-purpose drawing studio. The agent returns a validated graph document with typed nodes and labelled edges. Each node can reference source chunks and include a short explanation, example, misconception, or practice prompt.

Required interactions: pan, zoom, select a node, drag/reposition nodes, and add/edit a learner note. Provide keyboard-operable node selection and a readable non-canvas outline of the same graph. Preserve source references when a node moves or a note is added. Do not claim that learner-added notes are verified knowledge.

An SVG or React graph library (for example `@xyflow/react`) is a build-week choice after a small integration spike. Keep the graph schema independent of its renderer so the team can change libraries without changing agent output.

## Practice, feedback, and gaps

- Use deterministic tests for code tasks and keyed answers for objective questions. For free-response answers, return the reason and source evidence, not just a score.
- Feedback includes outcome, a concise explanation, supporting source/test evidence, and one next action.
- Build a lightweight concept prerequisite map for the seeded CS scope. Do not turn the map into a promised curriculum ontology.
- Track per-concept attempts, correctness, hints, independent solves, source engagement, and review outcomes.
- Distinguish **new**, **developing**, **verified**, and **at risk**. Confidence and observed evidence accompany a gap; a low score alone does not establish a misconception.
- Recommend the next concept from prerequisite readiness, demonstrated gaps, and due reviews. Show a short “Why this next?” explanation.
- A practice score or model-generated explanation alone never marks mastery verified. The independent no-hint solve and concept question remain the gate.

## Coding mentor loop

| Moment | Student sees | System rule |
|---|---|---|
| Before a run | Problem, concept, editor, and Run/Submit controls | No diagnosis before execution evidence exists. |
| Run completed | Real tests, stdout/stderr, exit status, and source line where available | Keep Judge0 facts separate from model interpretation. |
| Diagnosis ready | Confirmed error plus separate suspected concept, confidence, and “That’s not it” | Rejection re-diagnoses with the objection; do not defend a weak hypothesis. |
| Teaching | One Socratic prompt at the current hint level | Never return a full corrected program. |
| Targeted practice | A new or seeded task for the diagnosed concept | Select difficulty from the profile; lock hints during verification. |
| Independent verification | No-hint solve and one conceptual “why?” answer | Both must pass to verify mastery. |
| Later session | Relevant prior mistake, material, and next action | Adapt from persisted facts, not an invented learning claim. |

### Execution edge cases

- **Execution-only error:** show the failure and its source; do not invent a conceptual misconception.
- **Probe inconclusive:** lower confidence, state the uncertainty, and ask a clarifying question or choose another task.
- **Judge0 unavailable or quota exhausted:** preserve the error visibly and offer a retry; never substitute fabricated or stale output.
- **LLM quota or schema error:** keep execution facts, say diagnosis is delayed, and offer retry; do not return a success-shaped fallback.
- **Solution-leak validator rejects output:** regenerate as a Socratic question and log the rejection; if retry still leaks, fail closed with a recovery message.

## Mentor orchestrator contract

One orchestrator owns the state machine and calls specialized tools. Tool results are typed observations. The model may suggest explanations, hypotheses, graph content, and next actions; server-side policy controls citations, hint locks, tool budgets, profile writes, and mastery transitions.

### Tool responsibilities

| Tool | Boundary |
|---|---|
| `extract_material` | Parse allowlisted files, OCR scans/images where supported, and return source-aware text plus extraction warnings. |
| `retrieve_sources` | Return only relevant, permission-checked chunks and stable citations for the current concept/question. |
| `explain_concept` | Produce a simpler explanation and check question grounded in retrieved passages. |
| `generate_concept_map` | Return schema-validated nodes/edges with source references; the client renders and edits position/notes. |
| `generate_practice` / `grade_practice` | Select or generate a concept-targeted question, then return result, rationale, and evidence. |
| `assess_gaps` / `recommend_path` | Update evidence-backed concept state and explain the next prerequisite-ready action. |
| `run_code` / `diagnose` / `probe_hypothesis` | Run via Judge0; return execution facts and at most one discriminating probe per diagnosis. |
| `teach_hint` / `generate_challenge` / `verify_mastery` | Continue the Socratic coding loop; verification has hints locked and requires solve plus concept answer. |
| `update_profile` / `schedule_revision` | Persist learner evidence and review date; only verified independent evidence moves mastery to verified. |

### Turn policy and quota

1. Load the authenticated learner profile and the selected material/concept context.
2. Retrieve only a few relevant source chunks; include source IDs in the model input.
3. Call the minimum necessary tool and validate structured output and citations before streaming.
4. Use code execution facts before diagnosing a code misconception; run no more than one probe per diagnosis.
5. Stop after six tool actions in one turn. Resume only on a learner action or an explicit workflow transition.
6. Target at most three Gemini calls and two Judge0 calls per coding attempt. Cache stable context and repeated deterministic work; show progress while slower OCR runs.
7. Log `runId`, tool decisions, source IDs, cache state, and usage without logging secrets or unnecessary raw file contents.

## Data and API outline

### Learning profile

Extend the existing profile with:

- `materials`: owner, display name, processing state, source chunk references, and deletion state; never expose another user's material.
- `concepts`: mastery state, gap evidence, prerequisites, source references, correctness, hints, independent solves, and review date.
- `whiteboards`: concept ID, versioned node/edge JSON, source IDs, and learner notes.
- `history`: material explanations, practice outcomes, coding attempts, feedback, and `runId`.
- `nextBestAction`: action type, concept ID, reason, and evidence IDs.

Persist extracted material only under the learner's account with a delete path. Do not persist original uploads after extraction by default.

### Planned API additions

```text
POST /api/materials                 upload/extract an allowlisted source
GET  /api/materials                 list current learner's sources
DELETE /api/materials/:id           delete source text and references
POST /api/learn/explain              explain a concept from selected sources
POST /api/whiteboards/generate       generate a cited concept graph
PUT  /api/whiteboards/:id            save graph positions and learner notes
POST /api/practice                   create or select a concept-targeted check
POST /api/practice/:id/submit        grade answer and return evidence
GET  /api/profile/:userId/path       return evidence-backed next actions
```

Existing auth, attempt, agent, profile, and activity routes remain; exact route versioning is a build-week choice.

## Approved visual direction

### The Annotated Learning Index

Use the warmth of a contemporary reference system: paper ground, pine-green navigation, restrained clay annotations, literary display type, and source references that behave like precise margin notes. Keep a familiar learning-product shell. The functional whiteboard may contain a concept map; the rest of the interface is not styled as a literal library or map.

The signature visual move is an evidence annotation binding an explanation to its source passage, test, or code line. The selected palette and provisional type pairing are in [DESIGN.md](../DESIGN.md); token metadata is in [`.impeccable/design.json`](../.impeccable/design.json). Both require validation against the actual screens during the build window.

## Technical boundaries

- **Frontend:** Next.js 16, TypeScript, Tailwind CSS v4, Framer Motion, Monaco Editor, and Recharts; evaluate a graph renderer for the whiteboard during the build window.
- **API and orchestration:** one Node.js/Express/TypeScript service; structured schemas validated server-side.
- **Memory:** MongoDB Atlas stores profiles, attempts, agent runs, and source-aware extracted text under user ownership.
- **Execution:** Judge0 is the public code execution path; no local subprocess runner in the deployed service.
- **Reasoning:** Gemini free tier through one provider wrapper; cache stable prompt context and repeated deterministic stages.
- **Secrets:** API keys and provider credentials remain server-side; never enter a client bundle or screenshot.
- **Delivery:** Vercel frontend, Render API, and MongoDB Atlas, subject to free-tier availability.

## Demo and evaluation proof

The two-to-three-minute demo uses one CS study pack: add material, inspect a cited plain-language explanation, explore its concept map, answer a practice check, see a knowledge gap and next recommendation, then solve a related coding challenge independently and verify mastery. Keep setup/navigation out of the video; show real evidence, not fixture data presented as live results.

Evals map to all six user-supplied outcomes in [requirements-mapping.md](requirements-mapping.md). Include OCR/source-citation checks, explanation grounding, practice feedback, board interactions, gap identification, path selection, misconception detection, solution-leak attempts, and the small volunteer learning study. Report sample sizes and caveats; do not invent performance gains.

## Build-week handoff

- Four role workstreams, interfaces, day-by-day milestones, and acceptance gates are in [team-plan.md](team-plan.md).
- The first UI design and implementation window is 18 Dec; this pre-kickoff package contains no UI mockups or application code.
- The integrated six-outcome vertical slice is due by the end of 22 Dec; after 23 Dec noon, only polish and fixes.
- Judges will inspect the live URL, public repository, and demo video. Include real auth, per-user isolation, seed/reset tooling, and fresh-laptop verification.
- Open decision: final member names and whether the eval harness is C's full responsibility or shared.
