---
name: CodeMind AI
description: Don't just fix the code. Fix the understanding.
colors:
  learning-paper: "#F3F0E7"
  clean-surface: "#FBFAF6"
  library-pine: "#173D35"
  annotation-clay: "#C56645"
  reading-ink: "#36424A"
  rule-line: "#D6D2C8"
  confirmed-error: "#983D2E"
  verified-success: "#236447"
  caution: "#775B13"
typography:
  display:
    fontFamily: "Newsreader, Georgia, serif"
    fontSize: "clamp(1.75rem, 3vw, 2.5rem)"
    fontWeight: 600
    lineHeight: 1.15
    letterSpacing: "-0.02em"
  body:
    fontFamily: "DM Sans, Arial, sans-serif"
    fontSize: "14px"
    fontWeight: 400
    lineHeight: 1.55
  label:
    fontFamily: "DM Sans, Arial, sans-serif"
    fontSize: "11px"
    fontWeight: 600
    lineHeight: 1.4
    letterSpacing: "0.04em"
  code:
    fontFamily: "ui-monospace, SFMono-Regular, Consolas, monospace"
    fontSize: "13px"
    fontWeight: 400
    lineHeight: 1.65
rounded:
  sm: "4px"
  md: "8px"
spacing:
  xs: "4px"
  sm: "8px"
  md: "16px"
  lg: "24px"
  xl: "32px"
components:
  button-primary:
    backgroundColor: "{colors.library-pine}"
    textColor: "{colors.clean-surface}"
    rounded: "{rounded.sm}"
    padding: "10px 14px"
  button-secondary:
    backgroundColor: "{colors.clean-surface}"
    textColor: "{colors.reading-ink}"
    rounded: "{rounded.sm}"
    padding: "9px 13px"
---

# Design System: CodeMind AI

## Overview

**Creative North Star: "The Annotated Learning Index"**

CodeMind should feel like a clear, contemporary reference system for learning: calm enough for focused coding, personal enough to remember a student's history, and exact enough to show where every diagnosis came from. Its premium quality comes from evidence, hierarchy, and consistency—not luxury effects or decorative complexity.

The approved visual world borrows the warmth of a reader's reference desk and the precision of margin annotations. Keep the learning website recognizable. The world contributes a warm paper ground, pine-green navigation, restrained clay annotations, a literary display voice, and a single signature move: evidence markers that connect an explanation to its source passage, test, or code line. The whiteboard may contain a functional concept map; the rest of the interface must not become a map metaphor.

This is a pre-implementation design seed, not a record of shipped UI. The hackathon specification prohibits pre-kickoff mockups and application code. The `.impeccable/design.json` sidecar records tonal and narrative metadata only; it deliberately contains no component markup. Validate and adjust these provisional tokens during the 18–25 Dec build window.

**Key Characteristics:**
- Familiar learning-product structure, never a themed artifact.
- Confirmed execution facts and suspected misconceptions have visibly different treatments.
- Evidence references lead back to the learner's source material, a real failing test, or a code line.
- The interactive concept map stays a purposeful learning tool, not decorative chrome.
- Mastery is visually celebrated only after independent verification succeeds.

## Colors

Warm paper and pine establish a calm working surface; clay is reserved for evidence annotations and never carries critical text by itself.

### Primary
- **Library Pine** (`#173D35`): navigation, primary actions, and selected states.
- **Annotation Clay** (`#C56645`): evidence markers and restrained emphasis; pair with dark ink for small text.

### Secondary
- **Verified Green** (`#236447`): verified mastery and successful independent checks only.

### Neutral
- **Learning Paper** (`#F3F0E7`): application ground.
- **Clean Surface** (`#FBFAF6`): editor, evidence, and reading surfaces.
- **Reading Ink** (`#36424A`): primary text and code-adjacent labels.
- **Rule Line** (`#D6D2C8`): dividers and low-emphasis boundaries.
- **Confirmed Error** (`#983D2E`): execution failure and invalid-index states.
- **Caution** (`#775B13`): uncertain or attention-needed states.

### Named Rules
**The Evidence Colour Rule.** Clay marks a reference or annotation; red marks a confirmed execution error; green marks verified success. Never use colour alone to communicate confidence or mastery.

## Typography

**Display Font:** Newsreader (with Georgia fallback)<br>
**Body Font:** DM Sans (with Arial fallback)<br>
**Label/Mono Font:** DM Sans for labels; system monospace for code and measured values.

**Character:** Newsreader lends a quiet editorial voice to concept names and teaching prompts. DM Sans keeps controls and dense work areas direct; monospace remains reserved for code, line numbers, and execution data.

### Hierarchy
- **Display** (600, 28–40px, 1.15): page and concept titles.
- **Headline** (600, 20–24px, 1.25): diagnosis and section headings.
- **Title** (600, 15–18px, 1.35): panel titles and problem names.
- **Body** (400, 14–16px, 1.55): explanations and learner-facing guidance; keep long reading lines near 65–75 characters.
- **Label** (600, 11–12px, 1.4): evidence kind, confidence, language, and status; use sentence case unless a short metadata code benefits from uppercase.
- **Code** (400, 13px, 1.65): source, test diff, trace, and line numbers.

### Named Rules
**The Meaningful Mono Rule.** Monospace is for code, identifiers, line numbers, and measured output—not a generic "technical" mood.

## Layout

Keep a familiar learning-product shell: persistent navigation between Learn, Practice, and My Path, with the current task receiving the main workspace. Material explanations, the concept map, practice feedback, and evidence must have distinct readable regions. In code practice, the editor and test results remain dominant; evidence and mentoring never cover code. Use a compact 4px spacing base with 8px, 16px, 24px, and 32px steps. Reflow to one column on narrow screens, preserving the active task before supporting evidence and guidance. Never hide a source citation, failing test, or current next step behind hover or an icon.

These are direction-level constraints. Exact panel widths and breakpoints are provisional until the day 1–2 implementation is designed and tested.

## Elevation & Depth

Prefer tonal separation and fine rules over shadows. The page ground, work surface, and selected navigation state should remain distinct without floating-card stacks. Reserve a soft, offset shadow for a true overlay that must separate from surrounding content; do not use shadows as decoration.

### Named Rules
**The Flat Workbench Rule.** The editor and evidence surfaces sit in the layout; they do not float as nested cards.

## Shapes

Use restrained 4px control corners and up to 8px on larger reading surfaces. Keep dividers thin and neutral. Evidence connectors may use a fine line and a small numbered marker; avoid paper grain, faux book edges, ornamental stamps, and physical-library props.

## Components

The component patterns below are design contracts for implementation, not pre-kickoff code or mockups.

### Buttons
- **Shape:** 4px radius.
- **Primary:** Library Pine with Clean Surface text; compact, action-led label.
- **Hover / Focus:** darken the pine slightly on hover; show a high-contrast, 2px focus ring with offset on keyboard focus.
- **Secondary:** clean surface, Reading Ink text, 1px Rule Line border.

### Chips
- **Style:** plain text with a subtle surface tint and a thin border; never color-only.
- **State:** pair labels such as "Confirmed", "Suspected", "Medium confidence", and "Verified" with their state colour.

### Cards / Containers
- **Corner Style:** 4px for standard panels; 8px maximum for grouped reading regions.
- **Background:** Clean Surface over Learning Paper.
- **Shadow Strategy:** flat by default; separate regions with spacing and Rule Line.
- **Border:** 1px Rule Line where the region boundary is otherwise unclear.
- **Internal Padding:** 16px compact, 24px for a primary reading region.

### Inputs / Fields
- **Style:** clean surface, 1px Rule Line, 4px radius.
- **Focus:** 2px Library Pine focus ring with offset.
- **Error / Disabled:** confirmed errors use text plus Confirmed Error; disabled controls retain readable contrast.

### Navigation
- Use familiar web navigation patterns. Library Pine identifies the active destination; labels remain explicit and keyboard-operable.
- On narrow screens, expose the same destinations through a standard menu control and keep the active section visible.

### Evidence Annotation
- Separate the execution fact from the conceptual hypothesis.
- Link each claim to its source line or test result with a small, consistent marker.
- Confidence is text and remains challengeable through a clearly named action.

## Do's and Don'ts

### Do:
- **Do** make execution evidence visible before the student reads the diagnosis.
- **Do** label a suspected misconception and its confidence explicitly.
- **Do** preserve familiar editor, test, button, tab, and navigation affordances.
- **Do** distinguish code facts, hypotheses, and verified mastery in both text and colour.
- **Do** treat all visual measurements as provisional until tested in the build window.

### Don't:
- **Don't** display an unverified hypothesis as a confirmed cause.
- **Don't** show a complete corrected program as a teaching hint.
- **Don't** award verified mastery from a hinted solve or encouraging copy.
- **Don't** style the overall interface as a literal library, map, or printed artifact; a map is allowed only as the functional concept-board content.
- **Don't** add pre-kickoff UI mockups or application code.
