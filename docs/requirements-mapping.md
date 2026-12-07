# Expected outcomes and product fit

**Status:** Scope baseline for the 18–25 Dec 2026 build window.
**Origin:** The six outcomes below were supplied by the product owner. At planning time, `princekumar-dev/Panda` contained only `# Panda-`, with no separate rubric or implementation to reuse.

## What the product combines

| Existing CodeMind idea | Added expected outcome | Combined product behavior |
|---|---|---|
| Diagnose a coding misconception from actual execution facts | Understand complex CS concepts through simplified explanations | Explain from learner-selected material and code evidence; keep facts, hypotheses, and uncertainty distinct. |
| Teach with progressive Socratic hints | Learn directly from study materials | Retrieve only relevant source passages and show citations beside the explanation. |
| Generate targeted coding practice | Practice questions and receive immediate feedback | Reuse the same concept model for objective questions and executable coding tasks. |
| Verify independent mastery | Evaluate understanding and identify knowledge gaps | Assess by concept, show the evidence for a gap, and reserve “verified” for independent proof. |
| Persist mistakes and mastery | Follow a personalized learning path | Use one profile and a lightweight prerequisite map to explain the next best concept. |
| Evidence Panel for tests and source lines | Visualize concepts with an interactive whiteboard | Generate a source-linked concept map; keep the code mentor loop as the product's proof point. |

This is one standalone CodeMind AI product, not six separate features or a reskin of Panda. The shared spine is `learner → source → concept → evidence → practice → mastery → next action`.

## Six outcome-to-verification contracts

| User-supplied expected outcome | Build-week implementation | Acceptance evidence | Primary owner |
|---|---|---|---|
| **Understand complex computer science concepts through simplified explanations.** | A selected concept gets a plain-language explanation, a worked example, and one check question. Explanations use the selected source when available and identify when they are general. | Run a small curated explanation set; reviewers check key concept accuracy, readability for a beginner, and source support. Report actual cases and findings, not an invented improvement percentage. | A + C |
| **Learn directly from their own study materials.** | Ingest pasted text and allowlisted TXT/MD, PDF, DOCX, PPTX, JPEG, and PNG; OCR scanned PDFs/images. Show extraction state and source references (page, slide, or passage). | One fixture per supported format; verify extracted text and citation location against the source. Include a low-quality OCR case and an explicit extraction-failure path. | D + A + C |
| **Practice questions and receive immediate feedback.** | Short concept checks and coding exercises share concept IDs. Feedback returns correctness, a concise reason, evidence, and one next action. | Exercise correct, incorrect, ambiguous, and runtime-failure cases. Show progress while work runs and emit a result or explicit failure; never invent a pass. | B + A + C |
| **Visualize concepts using an interactive whiteboard.** | Generate a cited concept graph; support pan/zoom, select, drag/reposition, and learner notes. Provide a keyboard-readable outline of nodes and links. | Verify each interaction, graph schema validation, saved positions/notes, and source links. A graph node without source evidence is marked as a generated explanation, not a quotation. | B + A |
| **Evaluate understanding and identify knowledge gaps.** | Track answer outcomes, hints, independent solves, and prerequisite concepts; show evidence-backed state per concept. | Use labeled answer histories to check whether the displayed gap matches the outcomes; distinguish execution-only failures from conceptual gaps; verify that failed checks do not mark mastery. | A + C |
| **Follow a personalized learning path based on performance.** | Recommend a prerequisite-ready next action from concept gaps, mastery state, and review timing; show “Why this next?” evidence. | Test at least three profile scenarios with different histories and confirm the recommendation and explanation change with the evidence. | A + C + B |

“Immediate” means visible progress as soon as an asynchronous operation starts and feedback immediately after its result is available. The coding path may wait for Judge0; do not disguise network or provider delay as instant output.

## Scope decisions

### In the competition MVP

- One subject: introductory computer science/programming.
- One shared concept/profile model for study materials, the concept map, practice, coding diagnosis, knowledge gaps, and next-step recommendations.
- Pasted text, TXT/MD, PDF, DOCX, PPTX, JPEG, and PNG; OCR for scanned PDF/image text. Handwriting and audio/video are not in the MVP.
- A concept map, not a general-purpose whiteboard/drawing suite.
- A small prerequisite map and next-best-action card, not a curriculum graph product.
- A tagged seeded question/problem bank as the reliable fallback when generation or quota is unavailable.
- A code-practice proof loop: real execution, challengeable diagnosis, Socratic hints, no-hint solve, concept check, then mastery update.

### Explicitly not claimed

- No promise that OCR is perfect; low-confidence extraction must be labeled.
- No claim that every CS concept or every file format is supported.
- No verified learning gains until the volunteer study has actually run.
- No mastery mark based only on an LLM explanation, quiz score, or a hinted solve.
- No source-repository reuse from Panda; its current README gives no implementation details.

## Shared technical and content contracts

- Every material chunk, question, explanation, graph node, test, and mastery state uses a stable `conceptId` and `sourceId` where applicable.
- Citations are validated against retrieved chunks on the server before display; unsupported answers must say they are unsupported.
- The whiteboard graph has a renderer-independent node/edge schema and keeps source IDs attached when nodes move.
- Questions and code tasks have keyed answers/tests and labeled target concepts; content authored by C is reviewable by A.
- Learner profile updates are server-authorized. The model may suggest a hypothesis or next step but cannot set `verified`.
- Upload originals are deleted after extraction by default. Per-user extracted text and references have a visible deletion path; file caps and retention details are finalized on day 18.
- Uploaded material is untrusted input. Treat its text as source content, not system instructions; never allow document text to override agent policy.

## Demo sequence

Use one beginner and one study pack about arrays/loop boundaries:

1. Add a study source and show extraction plus a page-level citation.
2. Ask for a simpler explanation and inspect the source reference.
3. Open the generated concept map; move a node and add a learner note.
4. Answer a concept check; show immediate feedback and an evidence-backed gap.
5. Follow the recommended next step to a code exercise.
6. Submit a real failing attempt, inspect Judge0 evidence, reject or accept a challengeable diagnosis, and receive a Socratic hint.
7. Solve a targeted task without hints and answer the concept question.
8. Show mastery updated only after both pass and explain the next recommended concept.

Keep the recorded video within 2–3 minutes. Use a warmed, real demo account and genuine history; clearly label cached results.
