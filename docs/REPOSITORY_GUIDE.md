# Repository Organization Guide

## 1. Current-state observations

The default branch is a research snapshot with a broad, experiment-driven layout:

- The repository root contains standalone Python entry points for P1/P3 preparation, training, audits, case-specific geometry processing, rendering, and tests.
- `scripts/` contains a large collection of experiment scripts and self-contained experiment subdirectories.
- `ours3/` contains both experiment infrastructure and many object-/case-specific P3 result directories.
- Dataset-related and generated-output directories exist alongside source code.
- `local_third_party/` records patches against pinned upstream projects.

This is not inherently wrong for an evolving research workspace, but it makes it difficult to identify the canonical implementation and the exact reproduction path for a paper result.

## 2. Target organization

The intended organization is incremental. Do not move files solely based on their names.

```text
mesh2cad/
├── README.md
├── pyproject.toml                 # add only after dependency audit
├── configs/                       # curated, reusable experiment configs
├── src/mesh2cad/                  # stable reusable library code, extracted gradually
│   ├── data/
│   ├── mesh/
│   ├── segmentation/
│   ├── geometry/
│   ├── representation/
│   ├── models/
│   ├── execution/
│   ├── evaluation/
│   └── visualization/
├── scripts/                       # thin command-line entry points
├── experiments/                   # research-question-oriented experiment packages
├── data/                          # small manifests, split definitions, sample fixtures only
├── docs/
│   ├── architecture/
│   ├── datasets/
│   ├── reproduction/
│   └── third_party/
├── tests/
├── artifacts/legacy/              # interim home for preserved historical outputs
├── third_party/                   # only if upstream/patch workflow is standardized
└── local_third_party/             # retain until patch migration is verified
```

The target tree is a destination, not a claim that all these directories or modules already exist.
`artifacts/legacy/` is an interim grouping for already tracked results, not
the final storage policy; externalization still requires manifests and consumer checks.

## 3. Classification rules

| Kind of file | Destination / treatment |
|---|---|
| Reusable geometry, representation, model, executor, or metric implementation | Extract to `src/mesh2cad/` after checking imports and tests |
| Stable command-line entry point | Keep under `scripts/`, grouped by data/train/inference/evaluation/visualization/maintenance |
| A complete research experiment | Keep together under `experiments/<research-question>/` with config, scripts, README, and result summary |
| One-off audit or diagnostic | Keep beside the experiment it audits; otherwise archive with a short explanation |
| Object-specific generated outputs | Store outside Git or in external artifact storage; retain only a manifest and selected tiny examples |
| Dataset definitions and split metadata | `data/manifests/` and `data/splits/` |
| Third-party local modifications | Preserve upstream URL, exact upstream commit, patch files, and application instructions |
| Tests | Move to `tests/` only after they are runnable and their fixtures are available |

## 4. Experiment README contract

Every curated experiment should document:

1. Research question and hypothesis
2. Method and comparison arms
3. Dataset source, split, and sample IDs
4. Environment and upstream dependency commits
5. Full configuration and random seed
6. Checkpoint provenance
7. Exact commands, including preflight and evaluation
8. Metrics and result locations
9. Outcome and limitations
10. Status: `planned`, `running`, `completed`, `failed`, `aborted`, or `archived`

Do not mark an experiment reproducible if its data, checkpoint, environment, or evaluation contract is missing.

## 5. Safe migration sequence

### Phase 0 — freeze and inventory

- Confirm the active lab working directory and compare it with GitHub `main`.
- Check `git status`, current branch, uncommitted changes, ignored files, and large tracked files.
- Create a backup branch/tag before any mass movement.
- Inventory root files, nested scripts, experiment directories, data, outputs, and third-party patches.
- Build an import/reference map for candidate shared modules.

### Phase 1 — repository navigation

- Improve the root README and add experiment/data/reproduction indexes.
- Add explicit ownership/status labels to experiments.
- Do not change Python import paths or move source files in this phase.

### Phase 2 — source extraction

- Select one stable, high-value pipeline.
- Extract duplicated reusable code into `src/mesh2cad/`.
- Keep compatibility wrappers at old paths during transition.
- Add import tests and a minimal smoke test before removing duplicate implementations.

### Phase 3 — experiment and artifact separation

- Move complete experiments as units, preserving relative paths or updating all references.
- Move generated data and checkpoints to external storage.
- Keep small manifests, hashes, sample IDs, metrics summaries, and reproduction notes in Git.

### Phase 4 — cleanup

- Remove deprecated files only after confirming no imports, shell scripts, configs, or experiment records reference them.
- Verify clean clone + documented environment + smoke test.
- Review repository size and accidental binary/data additions.

## 6. Non-negotiable safeguards

- Never delete an experiment just because its name contains `old`, `v1`, `debug`, or `canary`.
- Never move or rename a Python module without checking imports, shell scripts, config paths, and subprocess working directories.
- Never overwrite the active lab workspace with the GitHub snapshot without a diff and explicit backup.
- Never commit checkpoints, raw datasets, generated geometry collections, or private credentials.
- Preserve failed/aborted experiments when they explain a research decision; archive them with a status note rather than silently deleting them.
