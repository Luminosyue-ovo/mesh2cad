# Current code map

This is a navigation map for the current checkout, not a declaration that any
implementation is canonical or that a numbered experiment can be removed.
The counts below come from the 2026-12-13 Phase 0.5 static inventory. They
include generated Python, so file counts do not measure maintained source size.

| Location | Current role | Where to start |
| --- | --- | --- |
| [Repository root](../) | Standalone P1/P3 entry points, preparation, audits, rendering, and ad hoc tests | See the groups below |
| [scripts/](../scripts/) | Method implementations and experiment-specific commands | [scripts index](../scripts/README.md) |
| [ours3/](../ours3/) | Case-specific experiments, scripts, reports, and generated CAD | [ours3 index](../ours3/README.md) |
| [cad_spatial_dataset/](../cad_spatial_dataset/) | Dataset-side notes and small processing code | Inspect its existing notes and manifests before use |
| [local_third_party/](../local_third_party/) | Local additions to pinned upstream projects | [Upstream and patch notes](../local_third_party/README.md) |
| [outputs/](../outputs/) | Existing run outputs and historical copies | Treat as experimental evidence until consumers are checked |
| [artifacts/legacy/](../artifacts/legacy/) | First batch of grouped generated CAD and historical P3 results | [Move map and constraints](../artifacts/README.md) |
| `p3_*`, `partsam*` | Remaining case-specific code and generated CAD collections | Check imports and experiment provenance before moving |
| [experiments/](../experiments/) | Curated experiment index; most experiments still live at old paths | [Experiment index](../experiments/README.md) |

## Root-level entry points

| Task | Current files | Status |
| --- | --- | --- |
| P1 preparation and training | [`p1_prepare_masks.py`](../scripts/data/p1_prepare_masks.py), [`p1_preflight.py`](../scripts/data/p1_preflight.py), [`p1_train_entrypoint.py`](../scripts/data/p1_train_entrypoint.py), [`prepare_p1_cq_overfit.py`](../scripts/data/prepare_p1_cq_overfit.py) | Preserve paths until data, checkpoint, and import contracts are recorded |
| P3 batch construction and validation | [`p3_batch.py`](../scripts/maintenance/p3_batch.py), [`p3_parts_batch.py`](../scripts/maintenance/p3_parts_batch.py), [`finalize_p3_parts_results.py`](../scripts/maintenance/finalize_p3_parts_results.py) | `finalize_p3_parts_results.py` has a pre-existing AST syntax error; do not treat it as a verified runnable entry point |
| PartSAM preparation | [`build_partsam_p1.py`](../scripts/data/build_partsam_p1.py) | Byte-identical copies exist in experiment and output directories; identify the authoritative entry before consolidation |
| Evaluation and diagnostics | [`ast_parameter_audit.py`](../ast_parameter_audit.py), [`operation_confusion_audit.py`](../operation_confusion_audit.py), [`placement_scale_audit.py`](../placement_scale_audit.py) | `placement_scale_audit.py` has a pre-existing AST syntax error |
| Visualization | [`visualization_protocol_v2.py`](../scripts/visualization/visualization_protocol_v2.py), [`render_p3_samples.py`](../scripts/visualization/render_p3_samples.py), [`visualize_airplane_smooth.py`](../scripts/visualization/visualize_airplane_smooth.py) | Case-specific scripts; do not infer general library status |

## What the inventory says

- `ours3/`: 27,847 files, including 27,008 Python files. Source and generated
  results are mixed within some experiment directories.
- `scripts/`: 620 files across 220 first-level entries. The directory mixes
  reusable components, experiment runners, evaluation, and visualization.
- `outputs/`: 11,742 files; the audit classifies this as output material, but
  some subdirectories also contain copied scripts.
- The whole checkout has 48,340 Python files; 37,374 were *heuristically*
  flagged as generated Python. Confirm each candidate before removing it.

## Cleanup rule

Keep the current experiment path working while documenting its command,
configuration, seed, dataset manifest, checkpoint, metrics, and upstream
revision. A duplicate file is only a consolidation candidate; it is not proof
that an experiment or result can be deleted. The intended migration sequence
and destination layout are in [REPOSITORY_GUIDE.md](REPOSITORY_GUIDE.md).
