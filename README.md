# Mesh2CAD

Research codebase for mesh-to-CAD reconstruction and executable CAD generation.

This repository is a **source-code snapshot of the lab workspace**, not a self-contained release package. It contains Python and shell scripts, experiment-specific code, documentation, and local patches to selected third-party projects.

## Project scope

The current codebase covers several connected research and engineering components:

- Mesh and part-level data preparation
- Geometry processing and segmentation integrations (including PartSAM and XPart)
- CAD representations, DSLs, and curve-token experiments
- Model integration and training/inference workflows (including SpatialLM)
- CAD construction, assembly, STEP export, and geometry validation
- Experiment audits, metrics, visualizations, and case studies

The repository contains multiple research iterations. Not every script or experiment directory is a supported, end-to-end pipeline. Check the relevant experiment README before running code.

## Repository contents

| Path | Purpose |
|---|---|
| `scripts/` | Experiment scripts, training/inference utilities, audits, and pipeline tools |
| `ours3/` | Experiment-specific runs, case studies, and supporting scripts |
| `cad_spatial_dataset/` | Dataset documentation and repository-side dataset metadata |
| `artifacts/legacy/` | Preserved generated CAD and historical result directories moved from the repository root |
| `p3_*/`, `partsam*/` | Remaining case-specific code and outputs; inspect before moving or cleaning |
| `local_third_party/` | Local modifications and additions based on pinned upstream projects; see its README |
| `outputs/` | Existing generated outputs and experiment artifacts |
| `docs/` | Repository organization, data policy, and reproduction guidance |
| `experiments/` | Curated entry points and indexes for reproducible research experiments |

## Data and checkpoints

Large source datasets, meshes, CAD solids, generated STEP files, caches, and model checkpoints are **not intended to be committed to Git**. The lab working copy keeps the large assets outside the source snapshot (historically under `/data/home/cuiyuehan/project/mesh2cad`).

See [Data and Artifact Policy](docs/DATA_AND_ARTIFACTS.md) before adding data or generated files. Dataset documentation and manifests may be committed when they are small, versioned, and useful for reproducing an experiment.

## Third-party code

`local_third_party/` records local changes on top of upstream projects. These are not a replacement for the upstream repositories. Before reproducing an integration, read [local_third_party/README.md](local_third_party/README.md), check out the recorded upstream commit, and apply the documented local changes.

## Reproduction

There is no single universal install/run command for the entire research workspace because experiments use different upstream environments and dependencies.

1. Identify the experiment in [experiments/README.md](experiments/README.md).
2. Read that experiment's README and configuration.
3. Confirm the required dataset, checkpoint, upstream commit, and environment.
4. Run its preflight/verification step before training or batch inference.
5. Record the command, config, random seed, code revision, and output location.

The [repository organization guide](docs/REPOSITORY_GUIDE.md) explains the current layout and the staged cleanup plan.
For the current code locations and entry points, use the [code map](docs/CODE_MAP.md).

## Repository status

This branch groups a first batch of generated CAD and historical result directories under `artifacts/legacy/`. Their original names and contents are preserved; active experiment directories remain at their existing paths until dependency and reproducibility checks are complete.

## Citation and use

This repository is a research code snapshot. For paper-specific results, use the exact experiment configuration, data split, checkpoint, and evaluation script associated with that result. Do not infer a result from a directory name alone.
