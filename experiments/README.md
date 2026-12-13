# Experiment Index

This directory is for **curated, research-question-oriented experiment entry points**. It is being introduced before any bulk migration.

## Current curated candidate

### SpatialLM Curve Token

- Existing implementation: [`scripts/spatiallm_curve_token_v1/`](../scripts/spatiallm_curve_token_v1/)
- Experiment README: [`scripts/spatiallm_curve_token_v1/README.md`](../scripts/spatiallm_curve_token_v1/README.md)
- Scope: compare surface-only, edge-point, and curve-token geometry streams in SpatialLM.
- Important caveat: the existing experiment README reports that the 100-CAD overfit probe saturates across all arms and therefore cannot establish whether curve tokens are used. Treat it as a diagnostic/probe, not as evidence of generalization gains.
- Migration status: not moved; retained at its current path until import and run-path dependencies are audited.

## How to add an experiment

Create one folder per research question, not one folder per object. Each experiment should include:

- `README.md` — research question, method, status, limitations, reproduction
- `configs/` — exact configuration files
- `scripts/` — experiment-specific entry points
- `reports/` — concise result tables and audit summaries (not huge raw outputs)
- `assets_manifest/` — references/hashes for external data and checkpoints, if needed

Use one of these status labels: `planned`, `running`, `completed`, `failed`, `aborted`, `archived`.

Do not copy shared model or geometry implementations into experiment folders. Extract stable shared code only after verifying imports and tests.
