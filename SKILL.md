---
name: research-experiment-recording
description: Maintain low-token, reproducible experiment records in this repository's `experiments/` tree. Use when Codex needs to create or update an experiment entry, backfill completed analysis into `index.md`, `report.md`, and `artifacts.md`, or keep scientific debugging records structured for AI reuse and later reconstruction.
---

# Research Experiment Recording

Treat experiment records as compact machine-readable research state, not chat summaries.

## Read First

Open only these files before writing:

- `experiments/README.md`
- `experiments/_template/report.md`
- `experiments/_template/artifacts.md`

Read `experiments/index.md` only when deciding whether to create a new entry or update an existing one.
Use [`references/quality-bar.md`](./references/quality-bar.md) only as a final checklist.

## Protocol

1. Decide `new entry` vs `update existing entry`.
2. Inspect evidence before writing: outputs, inputs, scripts, definitions, repo state.
3. Keep these three artifacts aligned:
   - `experiments/index.md`
   - `experiments/<entry>/report.md`
   - `experiments/<entry>/artifacts.md`
4. Fill templates directly. Do not restate the template schema in prose.
5. Update `index.md` last.

## Required Content

`report.md` must contain:

- `Question`
- `Standard`
- `Hypotheses`
- `Checks`
- `Findings`
- `Ruled Out`
- `Best Current Explanation`
- `Open Questions`
- `Next Step`

`artifacts.md` must contain:

- `Repo State`
- `Inputs`
- `Outputs`
- `Scripts`
- `Environment`
- `Representative Cases`

`index.md` rows stay one line: date, slug, status, question, key result, next step.

Use `YYYY-MM-DD_<topic_slug>` for entry names.

## Rules

- Use relative paths.
- Use absolute dates.
- Keep findings evidence-backed.
- Separate observations from interpretation.
- Keep unresolved items explicit.
- Leave large outputs in `data/`; record links only.

## Avoid

- Do not leave conclusions only in chat.
- Do not invent values.
- Do not create ad hoc section names.
- Do not write long narrative when a table or list is enough.

## Finish Check

1. `report.md` is readable without chat history.
2. `artifacts.md` is enough to reopen the evidence chain.
3. `index.md` points to the right entry.
4. Key links resolve.
5. Numbers in summaries match inspected files.
