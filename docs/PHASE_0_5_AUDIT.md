# Phase 0.5 — Repository Audit

Audit target: GitHub `main` at commit `42360a8e181618e96b84422e87a0c6367c07398e` (2026-10-18 snapshot).

This is a static repository audit from GitHub's committed tree and selected source files. It is **not** a verification of the live lab server working tree, uncommitted files, runtime behavior, or every transitive import.

## 1. Executive findings

1. The repository is experiment-first rather than package-first: reusable code, experiment drivers, diagnostics, generated code, outputs, and third-party patches coexist.
2. The root has 79 entries: 21 directories and 58 files. There are 58 root files, most of them standalone Python scripts.
3. `scripts/` has 220 direct entries: 41 directories and 179 files. Several directories are coherent experiment packages (for example `curve_token_v1`, `curve_token_head_v1`, and `spatiallm_curve_token_v1`), while many other scripts remain flat at the directory root.
4. `ours3/` has 575 direct entries: 425 directories and 150 files. It mixes research experiment folders with hundreds of object-/case-named P3 result folders. Examples of research folders include `a0_a1_a2_a3_core_ablation_finalization_v1`, `spatiallm_curve_token_v1`, and `quantized_cad_representation_audit_v2`.
5. `outputs/` has 20 direct entries: 16 directories and 4 files. Its names indicate generated experiment outputs and replay/visualization material.
6. `local_third_party/` has four vendored projects (CADFit, Dora, Hunyuan3D-Part, SpatialLM) and a README that records upstream commit IDs and local modifications. This provenance is valuable and must be preserved.
7. The recursive Git tree endpoint reported truncation. The returned partial tree had 48,163 entries, including 32,935 Python paths, but these are **partial-tree lower bounds**, not authoritative complete totals. The largest visible subtree contributions were `ours3/` (37,324 entries) and `outputs/` (9,309 entries).

## 2. Concrete architectural and reproducibility risks

### 2.1 Hard-coded machine paths and import-path mutation

The root `p1_train_entrypoint.py` and `p1_preflight.py` embed `/data/home/cuiyuehan/project/mesh2cad` and prepend several repository/experiment paths to `sys.path`. The preflight also references experiment-specific checkpoints, registries, and outputs under `ours3/`.

This makes the current scripts dependent on a particular lab filesystem layout. Before moving these files, introduce a configurable repository/data/output/checkpoint root and preserve compatibility with the existing server layout.

### 2.2 Cross-directory imports

Static inspection found examples of cross-folder dependencies:

- `scripts/generic_cad_runtime.py` imports sibling module `generic_cad_profiles`.
- `scripts/curve_token_head_v1/models.py` imports `curve_encoder_baseline_v1` and `curve_encoder_scale_curvature_v1`.
- `scripts/curve_token_head_v1/train.py` imports package modules using top-level package names.
- `scripts/spatiallm_curve_token_v1/curve_token_injector.py` imports its package and dynamically loads SpatialLM integration modules.
- `p1_train_entrypoint.py` imports `p1_operation_loss_runtime`, `corrected_m2_runtime_audit`, and the SpatialLM curve-token training entry point.

These dependencies mean a bulk move of folders or scripts can break runtime imports even if the files themselves are unchanged.

### 2.3 Third-party integration is patch-based

`local_third_party/README.md` explicitly says these are local edits on top of upstream checkouts and records upstream URLs/commit hashes plus modified/added files. It also notes that downloaded weights are excluded.

Do not flatten these directories into a generic `third_party/` directory or replace them with fresh upstream clones. First preserve the upstream commit, local diff, and patch application instructions. A future cleaner approach may store patch files plus a reproducible setup script, but only after a clean reconstruction test.

### 2.4 Generated CAD programs are mixed with experiment code

The visible tree contains large generated files such as `generated_compiler.py` and `compiled_cadquery.py` under object-specific experiment output trees. Some visible files are roughly 280–396 KB each. These are generated artifacts or generated CAD programs, not automatically reusable library modules.

Keep the canonical source generator/compiler in version control; store bulk generated outputs externally and retain manifests, hashes, and selected examples. Before untracking anything, check whether the generated file is a required paper artifact or a hand-edited deliverable.

### 2.5 Current ignore rules are incomplete

The original `.gitignore` excludes common model/geometry extensions, but it does not prevent all generated CAD code, result folders, caches, or large binary files from entering Git. Conversely, broad global ignores can hide small, important audit artifacts.

The revised ignore rules intentionally do not globally ignore JSON/JSONL, YAML, configs, or all of `outputs/`. Review existing tracked files separately: adding an ignore pattern does not untrack files already committed.

## 3. Directory classification and recommended treatment

| Current path | Observed role | Recommendation |
|---|---|---|
| Root Python files | Mixed P1/P3 launchers, audits, geometry builders, renderers, tests | Keep stable entry points under `scripts/`; group by task only after import/path audit |
| `scripts/` | Main experiment code and utilities | Retain as transitional home; identify reusable modules and curated experiment packages |
| `scripts/curve_token_v1/` | Coherent curve extraction/dataset package | Keep together; likely candidate for a future `experiments/curve_token/` package |
| `scripts/curve_token_head_v1/` | Model/training/evaluation package | Keep together; verify sibling encoder dependencies before relocation |
| `scripts/spatiallm_curve_token_v1/` | SpatialLM runtime integration and experiment driver | Keep together; preserve upstream SpatialLM runtime assumptions |
| `ours3/` research-named directories | Experiment configs, scripts, reports, metrics and/or outputs | Preserve each experiment as a unit; index status and canonical result |
| `ours3/*_p3_xpart_cadfit_routea_v1/` object/case directories | Per-object/per-case result packages | Classify as artifact bundles; keep manifests and selected examples in Git, move bulk outputs only after inventory |
| `outputs/` | Generated run/output trees | Externalize bulk output after checking whether any files are source inputs to later experiments |
| `cad_spatial_dataset/` | Dataset family directories plus dataset table | Keep dataset documentation/manifests; establish external data-root convention |
| `local_third_party/` | Modified upstream projects | Preserve upstream pin + local patch provenance; no blind migration |
| `mesh2cad_stl_00/` and root `p3_*`, `partsam*` directories | Dataset/case-specific content | Inspect manifests and references before deciding source vs generated asset status |

## 4. Proposed migration mapping

Do not apply this mapping as a blind filesystem move. It is a target mapping to use after dependency checks.

| Existing area | Target |
|---|---|
| Stable reusable geometry/DSL/runtime modules | `src/mesh2cad/geometry/`, `representation/`, `execution/` |
| Dataset parsing and split construction | `src/mesh2cad/data/` and `data/manifests/` |
| Model adapters and integration code | `src/mesh2cad/models/` or experiment-local adapter packages |
| Training/inference/evaluation launchers | `scripts/train/`, `scripts/inference/`, `scripts/evaluation/` |
| Coherent research package directories | `experiments/<research-question>/` (move as a whole) |
| Object-specific generated outputs | External artifact store; keep `manifest.json`, hashes, IDs, and selected demos |
| Third-party patches | Keep provenance under `local_third_party/` until patch-based setup is reproducible |
| Tests | `tests/` only after ensuring fixtures and environment are documented |

## 5. Recommended next work, in order

### P0 — Compare live server and GitHub

On the lab server, record:
- `git rev-parse HEAD`, `git status --short --branch`, and current branch
- `git diff` and `git diff --cached`
- ignored/untracked files and large files
- whether the active server copy contains newer files than the GitHub snapshot

Do not pull, reset, checkout, or overwrite the server working tree during this inspection.

### P1 — Build an authoritative inventory

Generate CSV/JSON inventories from the live working tree, including path, file type, byte size, Git tracked status, SHA-256, and classification. For each experiment directory, record README/config/entrypoint/report/checkpoint/metrics presence.

### P2 — Build import and path dependency maps

For every candidate module:
- parse static imports
- search shell scripts, YAML configs, and Python strings for path references
- identify dynamic imports, `sys.path` edits, subprocess working directories, and environment variables
- distinguish external upstream imports from in-repository imports

Start with the P1/M2/SpatialLM path because its launchers demonstrate the strongest coupling.

### P3 — Curate experiments, not just folders

Each curated experiment needs a status, question, canonical entry point, config, dataset/split, checkpoint provenance, evaluation command, result summary, and limitations. Preserve failed and superseded experiments as archived evidence rather than deleting them.

### P4 — Extract one shared module at a time

Start with a high-reuse, low-risk module. Add compatibility wrappers, import tests, and a smoke test. Only then update dependent scripts. Do not begin by moving all root Python files.

### P5 — Artifact reduction

For each generated artifact family, identify downstream consumers and paper/demo requirements. Externalize only after confirming the canonical regeneration path and preserving manifests/checksums.

## 6. Explicit no-change guarantees

This audit has not moved or deleted any source, experiment, dataset, checkpoint, or output. It has not changed the active lab server. All proposed migration paths are recommendations only.

## 7. Audit limitations

- GitHub's recursive tree response was truncated; counts from it are lower bounds.
- The directory counts above are direct-child counts from individual GitHub Contents API listings.
- Static import inspection sampled representative files; it is not a complete transitive dependency graph.
- GitHub `main` was last observed at commit `42360a8` (2026-10-18). It may be behind the live lab workspace.
- Runtime compatibility, test results, file contents omitted by the tree truncation, and server-only data have not been verified.
