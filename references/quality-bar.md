# Experiment Record Quality Bar

Use this checklist when creating or revising experiment records in `experiments/`.

## `report.md`

Ensure `report.md` answers these questions in order:

1. What question is being investigated?
2. What definition, manual, paper, or rule is being used as the standard?
3. What were the starting hypotheses?
4. What was actually checked?
5. What quantitative evidence came out?
6. What explanations were ruled out?
7. What is the current best explanation?
8. What is still unresolved?
9. What should happen next?

Required quality bar:

- Include concrete paths to important evidence.
- Include exact counts, thresholds, medians, quantiles, or representative samples when they drive the conclusion.
- Distinguish observations from interpretations.
- Keep the current best conclusion short and explicit.

## `artifacts.md`

Ensure `artifacts.md` captures:

- branch and commit, or an explicit fallback source
- input data paths
- output data paths
- scripts used
- environment notes that affected the work
- representative sample IDs or orbit IDs when relevant

Required quality bar:

- Another agent should be able to reopen the same files without searching the whole repository.
- If shell `git` is broken, state that and record how the commit was recovered.
- Prefer tables for inputs, outputs, and scripts.

## `index.md`

Keep one row per experiment entry.

Required quality bar:

- Use a stable experiment slug.
- Link to both `report.md` and `artifacts.md`.
- Keep the key result to one sentence.
- Keep the next step actionable.

## Update vs New Entry

Create a new entry when:

- the core question changes
- a new hypothesis thread begins
- the previous entry is now just background

Update an existing entry when:

- the same root question is still being narrowed
- the new run only adds evidence to the existing conclusion
- splitting the story would make reconstruction harder
