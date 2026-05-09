---
name: research-experiment-recording
description: Maintain structured, reproducible experiment records in this repository's `experiments/` tree. Use when Codex needs to create a new experiment entry, update `experiments/index.md`, write or revise `report.md` and `artifacts.md`, backfill conclusions from finished analysis work, or enforce the project's experiment logging conventions during scientific debugging, validation, and root-cause analysis.
---

# Research Experiment Recording

Maintain experiment records as durable research artifacts, not as chat summaries.

## Read The Project Conventions First

Read these files before writing or editing any experiment record:

- `experiments/README.md`
- `experiments/index.md`
- `experiments/_template/report.md`
- `experiments/_template/artifacts.md`

If the repository already contains a completed experiment entry close to the current task, read it as a style and structure reference. In this project, `experiments/2026-05-09_kurpf_dpr_mismatch_root_cause/` is the first canonical example.

Use [`references/quality-bar.md`](./references/quality-bar.md) when you need the section-by-section checklist.

## Follow This Workflow

### 1. Ground The Record In Evidence

Inspect the actual sources before writing:

- result directories such as `data/.../run_summary.json`
- scripts that produced the outputs
- input datasets, metadata files, and paper/manual definitions
- current repository state if code changes matter

Do not write vague statements like "results looked better" or "matching improved" without a concrete statistic, example, or file path.

### 2. Decide Whether This Is A New Entry Or An Update

Create a new dated directory under `experiments/` when the work answers a new question or starts a new hypothesis thread.

Update an existing experiment directory when the work continues the same question and should stay in the same chronology.

Use the naming pattern `YYYY-MM-DD_<topic_slug>`.

### 3. Keep The Three Core Artifacts In Sync

Maintain these files together:

- `experiments/index.md`
- `experiments/<entry>/report.md`
- `experiments/<entry>/artifacts.md`

If one changes, check whether the other two should change as well.

### 4. Write `report.md` As The Scientific Narrative

Use `report.md` to explain:

- the question
- the governing definition or paper standard
- the hypotheses that were tested
- what was checked
- what the numbers show
- what explanations were ruled out
- the current best explanation
- what remains unresolved
- what should happen next

Prefer short evidence-backed sections over long prose. Use explicit dates and concrete quantities.

### 5. Write `artifacts.md` As The Reproduction Map

Use `artifacts.md` to capture:

- branch and commit information, or how it was recovered if `git` is unavailable from shell
- input datasets and reference documents
- output directories and subset files
- scripts used
- environment details that affect reproducibility
- representative samples or edge cases

Record paths so another agent can reopen the evidence without reconstructing the investigation from chat history.

### 6. Update `index.md` Last

Keep the index row short. It should answer:

- what question this entry addresses
- current status
- strongest one-line result
- next action

Link the row to both `report.md` and `artifacts.md`.

## Apply These Writing Rules

- Write in a factual research tone.
- Prefer relative Markdown links inside the repository.
- Use absolute dates, not "today" or "yesterday".
- Make every load-bearing conclusion traceable to a file or a computed number.
- Keep hypotheses and confirmed findings separate.
- Preserve unresolved questions; do not overwrite uncertainty with forced certainty.

## Avoid These Failure Modes

- Do not leave conclusions only in chat.
- Do not invent values that were not checked.
- Do not summarize a run without naming the output directory or file.
- Do not create a new record structure per experiment; follow the repository templates.
- Do not bury the root conclusion after pages of setup.

## Completion Check

Before finishing, verify all of the following:

1. `report.md` can be read without chat context.
2. `artifacts.md` is sufficient to reopen the evidence chain.
3. `index.md` points to the correct entry.
4. Key links resolve.
5. Any numbers in the summary match the inspected files.
