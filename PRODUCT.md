# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Stack

Next.js 16, TypeScript, Tailwind CSS v4, Framer Motion, Monaco Editor, Recharts, Node.js/Express/TypeScript, MongoDB Atlas, Judge0, and a Gemini-first provider wrapper. This is the planned hackathon stack; implementation begins during the stated build window.

## Users

Students learning computer science who want a personal tutor that can explain their own course material, help them visualize ideas, give immediate practice feedback, identify knowledge gaps, and recommend what to learn next. The first demo persona is a beginner programmer.

## Product Purpose

CodeMind AI is a user-friendly, AI-powered learning website that acts as a personal digital tutor. It helps learners simplify complex CS concepts, learn from their own study materials, visualize ideas on an interactive concept board, practice with immediate feedback, evaluate knowledge gaps, and follow a personalized learning path. Its distinguishing proof loop verifies independent understanding before marking a concept mastered.

## Positioning

CodeMind AI is a standalone competition product, not a reskin or extension of the linked Panda repository. Unlike a one-shot tutor that answers from generic context, it grounds explanations in a learner's materials and history, links claims to evidence, and continues through practice until the learner demonstrates understanding independently.

## Operating Context

Learners add their study materials, choose a concept, read a simplified explanation with source references, explore an editable concept map, and complete related knowledge checks or coding exercises. They receive immediate feedback, see evidence-backed gaps, and get a next-step recommendation from their profile. In coding practice, a learner submits code, reviews execution evidence and a challengeable misconception hypothesis, receives progressive hints, solves a targeted problem without hints, and answers a conceptual verification question. A persisted learning profile connects these modes across sessions.

## Capabilities and Constraints

- The planned mentor uses one orchestrator with specialized tools and a bounded agent loop, not a collection of separate LLM agents.
- Confirmed execution failures must be distinguished from suspected conceptual misconceptions; suspected diagnoses include evidence and confidence and can be challenged.
- Only successful independent verification can move a concept to verified mastery.
- Explanations must be grounded in learner-provided study materials where available, with citations to the source file and page/slide or extracted passage.
- The planned material allowlist is pasted text, TXT/MD, PDF, DOCX, PPTX, and PNG/JPEG images; scanned PDFs and images require OCR. Handwriting, audio, video, and unsupported/failed extraction are not silently treated as readable content.
- The interactive whiteboard is a generated concept map with pan/zoom, draggable nodes, selectable explanations, and learner notes; it is not a general-purpose drawing application.
- Practice feedback is immediate and evidence-linked. Knowledge-gap results and the next learning-path step must be explainable from observed answers and concept prerequisites.
- The Evidence Panel presents the student's failing test, stderr and source line. Any instrumented trace is labeled as a separate re-run, never as Judge0 output.
- The hackathon specification requires all submission code to be written during 18–25 Dec 2026. Before kickoff, the team may prepare documentation, diagrams, task split, README, and demo script, but not application code or UI mockups.
- The confirmed team has four members. Gemini free tier is the only planned LLM service; the normal budget is at most three LLM calls per turn and one Judge0 probe per diagnosis.
- Judges will inspect the live URL, public repository, and demo video. Three to five student volunteers are confirmed for the learning-outcome evaluation, subject to consent.
- Uploaded originals should be deleted after extraction; extracted text and source references may persist per account only with clear user notice and a delete-material action. Final retention duration and maximum upload size are build-week decisions.
- Evaluation results, testimonials, learning gains, and product performance claims must not be invented.
- Final role allocation remains open.

## Brand Commitments

- Product name: CodeMind AI.
- Tagline: “Don't just fix the code. Fix the understanding.”
- The requested design quality is premium. The approved visual direction is documented in `DESIGN.md`.

## Evidence on Hand

The planning brief and draft README describe the proposed product, agent policy, stack, evaluation plan, and demo persona. The user supplied a six-outcome expected-product statement. The linked Panda repository currently contains only a one-line README and supplies no additional product requirements. No live application, measured evaluation results, user research, or product imagery exists yet; future materials must not imply otherwise.

## Product Principles

- Teach understanding instead of returning a completed fix.
- Ground explanations in observable execution evidence.
- Present conceptual diagnoses as challengeable hypotheses, not facts.
- Treat independent verification as the only proof of mastery.
- Preserve learning history so future help adapts to the student.
