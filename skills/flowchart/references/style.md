# Flowchart Style Reference

Single source of truth for every /flowchart render. The renderer subagent MUST
read this file before writing any Mermaid. Do not improvise styles.

## Semantic shape vocabulary (meaning is fixed, never decorative)

| Logic element | Mermaid shape | Syntax | Class |
|---|---|---|---|
| Start / End | stadium | `A([Start])` | `terminal` |
| Atomic action (one step, no branching) | rounded rectangle | `B(Parse file)` | `action` |
| Decision (one condition, 2+ exits) | diamond | `C{valid?}` | `decision` |
| External system / side effect (API, DB, file write) | parallelogram | `D[/write to DB/]` | `external` |
| Sub-process (has its own chart) | double rectangle | `E[[ingest pipeline]]` | `subproc` |
| Error / failure outcome | rounded rectangle | `F(reject + log)` | `error` |

## Palette (light background; max these 6 colors, nothing else)

```
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#eef4fb','primaryTextColor':'#1c2c4c','primaryBorderColor':'#5b7ea8','lineColor':'#4a5568','fontSize':'14px'}}}%%
classDef terminal fill:#1c2c4c,stroke:#1c2c4c,color:#ffffff
classDef action fill:#eef4fb,stroke:#5b7ea8,color:#1c2c4c
classDef decision fill:#fdf3e3,stroke:#c98a42,color:#5a3d1a
classDef external fill:#f3eefb,stroke:#8a6db1,color:#3d2a5a
classDef subproc fill:#eef7f0,stroke:#5b9a6e,color:#1e4028
classDef error fill:#fbeeee,stroke:#b15858,color:#5a1c1c
```

Contrast rule (non-negotiable): dark text on light shapes, light text on dark
shapes. All text on the page background must be dark.

## Edge rules

- Happy path flows top-to-bottom in one spine (DRAKON skewer); exceptions
  branch RIGHT off the spine.
- Label EVERY edge leaving a decision (`-->|yes|`, `-->|no|`, `-->|timeout|`).
  An unlabeled decision edge is a defect.
- Loop-back edges (retries) are dashed: `-.->|retry|`.
- No crossing edges if avoidable; if unavoidable, restructure or split into a
  sub-process node.

## Layout rules

- Direction: `flowchart TD` (top-down) by default; `LR` only when the chart is
  a pipeline with no branching.
- Max ~15 nodes per chart. Bigger logic → factor into sub-process nodes
  (`[[name]]`) and render each as its own chart file.
- Subgraphs only for genuine swimlanes (different actors/systems), never for
  decoration.

## File conventions

- Editable source: `~/.claude/flowcharts/<slug>.mmd` (slug = short-kebab-case)
- Rendered output: `~/Downloads/<slug>.png`
- Render command: `npx -y -p @mermaid-js/mermaid-cli mmdc -s 3 -i <slug>.mmd -o <out>.png`
- The .mmd MUST begin with a comment block recording: date, one-line purpose,
  and the logic-table location (chat or file) so future edits re-derive context.
