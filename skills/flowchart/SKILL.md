---
name: flowchart
description: >-
  Logic-first flowchart generator. Use when the user invokes /flowchart or asks
  for a flowchart/diagram of a process, program, or decision logic. Derives the
  logic as a completeness-checked table FIRST, then renders it to Mermaid + PNG
  via an Opus subagent. Output: editable .mmd in ~/.claude/flowcharts/ and a
  rendered PNG in ~/Downloads.
---

# /flowchart — logic first, pixels last

A flowchart is a PROJECTION of verified logic, never a freehand drawing.
The lead agent (you, current model) owns the logic. A spawned Opus subagent
owns the rendering. Never skip Phase 1 — drawing without the table is the
"boxes around English" failure this skill exists to prevent.

## Phase 0 — Edit or create?

Check `~/.claude/flowcharts/` for an existing .mmd whose name/header matches
the request. If editing: read the .mmd (its header comment links the original
logic), apply the delta to the LOGIC first (update the table, re-verify), then
hand the EDITED source to the renderer. Never regenerate an existing chart
from scratch for an edit.

## Phase 1 — Derive the logic (lead agent, in chat)

Classify the request and pick the matching intermediate representation (IR):

| Logic kind | IR to build | Completeness check |
|---|---|---|
| Interacting conditions / business rules | Decision table | n binary conditions → all 2^n rows present |
| Lifecycle / events / modes | State × event grid | no silently empty cell |
| Sequential pipeline | Step × failure-mode table | every step has a defined failure behavior |
| Existing code ("how does X work") | Trace table with file:line per row | every row cites source; read the code first, NEVER chart from memory |

Build the table in the chat. Every cell must be ADDRESSED, meaning one of:
an action, "impossible — because <reason>", or "don't care (—)".
Undecided ≠ impossible: an empty cell you can't justify is missing logic.

## Phase 2 — Verify (lead agent, in chat)

1. Count check: does the table cover the full space (2^n rows / all cells)?
2. Conflict check: any two rules overlapping with different outcomes?
3. Adversarial pass: actively try to name 3+ scenarios the table does not
   handle (concurrent events, failures mid-step, repeated invocations).
   Fold real findings back into the table.
4. Show the final table to the user in your response (it is the artifact the
   chart will be judged against), but DO NOT wait for approval — proceed.

## Phase 3 — Render (Opus subagent)

Spawn ONE subagent via the Agent tool with `model: "opus"`, tools implied by
type `builder`. The lead writes the subagent prompt and MUST include:

1. Instruction to read `~/.claude/skills/flowchart/references/style.md` first
   and follow it exactly (shapes, palette classes, edge rules, layout rules).
2. The verified logic table, pasted in full.
3. The mapping demand: every table row = a traceable path in the chart;
   no node that lacks a row.
4. File contract: write `~/.claude/flowcharts/<slug>.mmd` (with the required
   header comment), render via
   `npx -y -p @mermaid-js/mermaid-cli mmdc -s 3 -i <slug>.mmd -o ~/Downloads/<slug>.png`
   ~/Downloads receives EXACTLY ONE file: the final `<slug>.png`. Every other
   image the renderer produces — inspection crops, downscaled copies, region
   renders, intermediate passes — goes to a scratch dir (`mktemp -d`), never
   to ~/Downloads. Rationale: the user opens the newest file in Downloads; a
   leftover crop named anything (e.g. `final-bottom.png`) reads as a broken
   export.
5. The visual loop: after rendering, Read the PNG (vision), check for:
   text clipping/overflow, overlapping nodes, arrows crossing through shapes,
   unlabeled decision edges, contrast violations. If the PNG is too large to
   inspect in one vision read, write crops/downscales to the scratch dir and
   inspect those. Fix and re-render. Max 3 passes; ship best at cap.
6. Return value: the final paths of the .mmd and .png plus a one-line list of
   visual defects fixed.

## Phase 4 — Deliver (lead agent)

Verify before announcing:
1. The PNG exists in ~/Downloads with size > 0 AND it is the newest image in
   ~/Downloads matching the slug — if the renderer leaked any scratch images
   (`ls -t ~/Downloads/*<slug>* and obvious strays like insp-*, *-inspect*,
   *-bottom*, *-top*`), move them to ~/.Trash/ so the deliverable is the file
   the user opens.
2. Read the final PNG (vision) and confirm the chart is complete top-to-bottom
   (START node visible at top, terminal nodes at bottom) — do not rely solely
   on the subagent's claim.

Show the user: the table (already in chat), the PNG path, the .mmd path for
future edits, and any assumptions invented in Phase 1 that they should
confirm.

## Hard rules

- Token economy: Mermaid only. Never emit raw SVG, draw.io XML, or
  Excalidraw JSON.
- The renderer subagent receives the TABLE, not the user's prose request —
  the logic decisions are already made by the time rendering starts.
- If the request is about existing code, Phase 1 requires reading the actual
  source; refuse to chart code you haven't opened.
- If the table exceeds ~15 paths, factor into sub-process nodes and render
  multiple linked charts rather than one mega-chart.
