# Markdown and Mermaid standards

## Document structure and headings

- Give each file one H1 title. Nest sections in order (H1, H2, H3) without skipping levels.
- Use short bullets for actions and compact tables for comparisons, decisions, validation
  results, TODOs and configuration settings. Give each row one subject.
- Use bold for a key term or ID when it helps scanning. Keep paragraphs in regular text.
- Use backticks for paths, commands, identifiers, hashes and configuration keys.
- Link to the canonical record with a relative Markdown link. Keep facts in one place
  and link to them from summaries, progress notes and handoffs.
- Follow existing repository formatting conventions first. Save files as UTF-8 without
  a BOM, with LF line endings and a trailing newline.

## Evidence in `AI-Memory/`

For each substantive entry, record the date (`YYYY-MM-DD`), a status label and evidence.
Use a relative path, command, commit SHA or checksum to identify the source. Where evidence
is missing, say what is missing. Keep new and updated memory in English.

| Status | Use it for |
| --- | --- |
| Confirmed | A fact backed by a source or a user decision. |
| Verified | A result checked against the stated revision, inputs or environment. |
| Hypothesis | An explanation that still needs testing. |
| Pending | A planned action or an outstanding check. |
| Superseded | A prior entry replaced by a newer record. Link to its replacement. |
| Unknown | A fact or result the available evidence cannot establish. |

Record observations and verified results separately from hypotheses and plans. A
passing local test supports only the conditions it covered. Leave unchecked outcomes
pending or unknown. Never backfill or invent results.

Keep `AI-Memory/07_HANDOFF.md` as one current snapshot. Archive older snapshots in
`AI-Memory/archive/` and retain links so readers can trace decisions without searching
old handoffs.

## Mermaid for relationships and workflows

Use a fenced `mermaid` block when a diagram explains a pipeline, workflow, architecture,
state machine, sequence, schema or timeline more clearly than prose. Plot measured data
with a plotting tool such as Python or R.

- Start with widely supported syntax such as `flowchart LR`, `flowchart TD`,
  `sequenceDiagram`, `stateDiagram-v2`, `erDiagram`, `classDiagram`, `gantt` or
  `timeline`. Verify support in the target GitHub or IDE renderer before using
  experimental syntax.
- Use descriptive `snake_case` IDs and quote node labels containing parentheses,
  brackets, colons or slashes. For example, use `memory_repo["Project memory (AI-Memory/)"]`.
  Keep raw HTML out of labels.
- Focus each diagram on one relationship or workflow. Aim for about 5–15 nodes
  and split crowded diagrams at a meaningful boundary.
- Add `accTitle` and `accDescr` where supported, or put a plain-text caption immediately
  above the diagram so readers can follow it without a renderer.
- Check fence boundaries, label quoting and diagram syntax before finishing. Preview in
  the target renderer when available.

The coordinator passes the accepted result into the shared memory record.

```mermaid
flowchart LR
    coordinator["Gemini (coordinator)"] --> codex_worker["Codex (worker)"]
    codex_worker --> verification["Review results"]
    verification --> memory_repo["Project memory (AI-Memory/)"]
    memory_repo --> next_task["Start the next task"]
```

## Keep entries concise

Open with the decision, result or next action. Skip filler, repeated recaps and forced
groups of three. Use horizontal rules only to separate major sections that need a
visible break. Move background to the canonical record and link to it.
