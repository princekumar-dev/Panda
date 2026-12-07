# CodeMind AI

> **Don't just fix the code. Fix the understanding.**
>
> A personal AI tutor for computer-science students: learn from your own materials, visualize ideas, practice with useful feedback, and prove what you understand.

**Status:** Pre-kickoff planning package. Application code and UI mockups are intentionally absent until the 18–25 Dec 2026 hackathon window.

**Built for:** LearningPanda National AI Agents Hackathon 2026 · Open innovation · India, online.

## The product

Students need more than a generic answer when a CS concept is difficult. They need help using their own notes and course materials, a way to see how ideas connect, practice that explains mistakes, and a next step that responds to what they actually understand.

CodeMind keeps the strongest part of its original idea—an evidence-grounded coding mentor that verifies independent mastery—and extends that same learning loop to study materials, concept maps, and a personalized path.

### Expected learner outcomes

These six outcomes were supplied for the product brief; they are not represented as a published judging rubric.

| Learner need | Planned CodeMind experience |
|---|---|
| Understand complex CS concepts through simplified explanations | Plain-language explanation, worked example, and check question grounded in selected material |
| Learn directly from their own study materials | Source-aware extraction and citations to the original page, slide, or passage |
| Practice questions and receive immediate feedback | Concept questions and coding tasks return an outcome, reason, evidence, and next step |
| Visualize concepts using an interactive whiteboard | Generated concept map with pan, zoom, selectable/movable nodes, and learner notes |
| Evaluate understanding and identify knowledge gaps | Evidence-backed concept states that distinguish observed outcomes from model hypotheses |
| Follow a personalized learning path based on performance | Prerequisite-aware next action with a visible “Why this next?” explanation |

The integration and testable acceptance criteria are in [requirements-mapping.md](docs/requirements-mapping.md).

## The learning loop

The same learner profile connects **Learn → Visualize → Practice → Evaluate → Next step**. In coding practice, the proof loop is:

**Run code → inspect real execution evidence → challengeable diagnosis → Socratic hint → targeted no-hint practice → independent verification → mastery update.**

Only a successful independent solve and concept question can move a concept to `verified`. Judge0 facts are kept separate from suspected misconceptions. The learner can reject a diagnosis and trigger a re-evaluation.

<p align="center">
  <img src="docs/agent-loop.svg" alt="CodeMind learning flow from personal materials through cited explanations, concept visualization, practice, knowledge gaps, and personalized next steps, with a deeper coding mastery loop." width="100%"/>
</p>

## Planned capabilities

- **Study-material tutor:** pasted text, TXT/MD, PDF, DOCX, PPTX, JPEG, and PNG. OCR is included for scanned PDFs and images; handwriting, audio/video, and unlisted formats are not in the MVP.
- **Grounded explanations:** retrieve relevant source passages, cite them, and validate citations before display. If the source does not support an answer, say so.
- **Interactive concept map:** generate a typed graph; support pan/zoom, node selection and movement, and learner notes. Not a general-purpose drawing studio.
- **Practice and feedback:** seeded questions and executable code tasks; return honest correctness, explanation, evidence, and a next step.
- **Knowledge gaps and path:** shared per-concept profile, prerequisite-aware recommendation, and explanation of why the next step fits.
- **Coding mentor:** actual Judge0 output, up to one discriminating probe per diagnosis, confidence-labelled hypotheses, three Socratic hint levels, and independent verification.
- **Learning memory:** per-user source references, practice outcomes, mistakes, hints, mastery, and review dates; include a delete-material action.

Uploaded originals are planned to be deleted after extraction. Extracted text and citations stay associated with the learner's account only with clear notice and a deletion path. OCR is fallible and must show warnings when extraction quality is low.

## System architecture

One bounded Mentor Orchestrator calls specialized tools; this is not a set of autonomous LLM agents. The model may suggest an explanation, graph, hypothesis, or next step. Server-side policy validates sources, enforces quotas, guards against solution leaks, and alone controls mastery transitions.

<p align="center">
  <img src="docs/architecture.svg" alt="CodeMind architecture: learner website, bounded orchestrator, material extraction and OCR, Gemini, Judge0, and per-user MongoDB memory." width="100%"/>
</p>

**Planned stack:** Next.js 16 · TypeScript · Tailwind CSS v4 · Framer Motion · Monaco · Recharts · Node.js/Express · MongoDB Atlas · Judge0 · Gemini free tier. The whiteboard graph renderer is chosen after a build-week spike; its schema remains renderer-independent.

**Quota target:** at most three Gemini calls per turn and two Judge0 calls per coding attempt, including no more than one probe. Cache stable context, stream visible progress, and show explicit recovery when providers fail or throttle.

### Planned API surface

```text
POST   /api/materials                 extract an allowlisted learner source
GET    /api/materials                 list the current learner's sources
DELETE /api/materials/:id             remove extracted text and references
POST   /api/learn/explain              explain a concept with source citations
POST   /api/whiteboards/generate       generate a source-linked concept map
PUT    /api/whiteboards/:id            save graph positions and learner notes
POST   /api/practice                  create or select a concept-targeted task
POST   /api/practice/:id/submit        return answer/code feedback
POST   /api/attempts                  execute and judge submitted code
POST   /api/agent/diagnose             evidence + misconception hypotheses
POST   /api/agent/hint                 progressive Socratic hint, levels 1–3
POST   /api/agent/verify               no-hint solve + concept question
GET    /api/profile/:userId/path       personalized next actions and reasons
GET    /api/profile/:userId/activity   agent decisions, tool calls, usage
```

## Build-week status and setup

No application scaffold exists yet. The code-writing window is 18–25 Dec 2026, so build commands, environment variables, and deploy links will be added after the team creates the app. Do not treat the planned stack or routes above as implemented.

The linked [Panda repository](https://github.com/princekumar-dev/Panda) contained only a starter README when planning began. This package documents CodeMind AI as a new competition product; no prior code or assets are reused.

## Four-person ownership

| Role | Primary responsibility |
|---|---|
| **A — Agent / backend** | Orchestrator, source retrieval/citations, explanation, practice grading, diagnosis, hints, gaps/path, mastery verification |
| **B — Frontend / learning UX** | Learn, Practice, My Path, upload states, interactive concept board, code workspace, accessibility |
| **C — Content / data / evaluation** | Study fixtures, 48 tagged problems, 20 labeled submissions, evaluation scripts, volunteer study, measured results, demo script |
| **D — Infra / security / hardening** | Auth, per-user isolation, material extraction/OCR limits, deletion/retention, rate limits, deployment, observability, fresh-laptop check |

Names and final assignment remain open. The day-by-day plan, integration contracts, release gates, and fallback scope are in [team-plan.md](docs/team-plan.md).

## Evaluation plan

All measurements are pending the build window. Report raw results, sample sizes, and limitations; do not invent learning gains.

| Evaluation | Evidence to collect |
|---|---|
| Simplified explanations | Concept accuracy, readability, and source support on a curated set |
| Material learning | Extraction and citation checks for each supported format, including OCR failure/low-confidence cases |
| Practice feedback | Correct, incorrect, ambiguous, and runtime-failure cases |
| Interactive board | Pan/zoom, selection, node movement, notes, keyboard outline, and source references |
| Knowledge gaps | Labeled answer histories vs. displayed concept gaps and mastery states |
| Personalized path | Different profile scenarios produce evidence-appropriate next steps |
| Misconception detector | Top-1/top-2 accuracy on at least 20 labeled submissions, including five execution-only cases |
| Solution-leak guard | Ten adversarial prompts and the measured block rate |
| Learning outcome | Pre/post questions with 3–5 consenting volunteers; raw scores and caveats |

## Demo

The 2–3 minute demo uses one beginner and one arrays/loop-boundaries study pack: add material, inspect a cited explanation, move a concept-map node and add a note, answer a practice check, see a gap and next recommendation, then submit a real code failure, receive a Socratic hint, solve independently, and see mastery update. Show real evidence and a warmed demo account with genuine history.

## Design and planning documents

- [Product record](PRODUCT.md) — users, purpose, constraints, and durable product truth.
- [Design system seed](DESIGN.md) — approved Annotated Learning Index direction and provisional tokens.
- [Experience and architecture brief](docs/experience-design.md) — workflows, source contract, agent tools, and data/API design.
- [Requirements mapping](docs/requirements-mapping.md) — outcome-by-outcome implementation and verification.
- [Four-person build plan](docs/team-plan.md) — owners, handoffs, daily milestones, and release gates.
- [System architecture](docs/architecture.svg) and [learning-loop diagram](docs/agent-loop.svg).
- [Original planning specification](docs/superpowers/specs/2026-12-07-codemind-ai-design.md) — hackathon constraints, schedule, and decisions.

## AI usage declaration

Complete this with the exact tools and models used during the hackathon before submission. The table below is a template, not a claim about completed work.

| Tool / model | Use |
|---|---|
| Gemini API | Planned runtime reasoning; confirm exact model/version during implementation |
| AI coding assistant | Record the actual assistant(s) and use during the build window |
| Judge0 and open-source libraries | Third-party execution service and libraries; list versions in the final README |

All submission code must be written during 18–25 Dec 2026. Keep API keys server-side, do not commit `.env` files, and do not publish personal study material or volunteer information.
