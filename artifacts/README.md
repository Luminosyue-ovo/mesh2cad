# Preserved research artifacts

`artifacts/legacy/` groups already tracked generated CAD and historical P3
results that previously occupied separate top-level directories. This is an
interim layout: the long-term policy is external artifact storage with small
manifests, checksums, commands, and result summaries kept in Git. No result
files were deleted in this move.

| Previous top-level path | Current path | Notes |
| --- | --- | --- |
| `mesh2cad_stl_00/` | [`legacy/mesh2cad_stl_00/`](legacy/mesh2cad_stl_00/) | Generated per-object CAD Python |
| `p3_xpart_compact_cad_v3/` | [`legacy/p3_xpart_compact_cad_v3/`](legacy/p3_xpart_compact_cad_v3/) | Compact CAD candidate outputs |
| `p3_xpart_compact_cad_v3_21x12/` | [`legacy/p3_xpart_compact_cad_v3_21x12/`](legacy/p3_xpart_compact_cad_v3_21x12/) | Compact CAD candidate outputs |
| `p3_xpart_compact_cad_v4/` | [`legacy/p3_xpart_compact_cad_v4/`](legacy/p3_xpart_compact_cad_v4/) | Compact CAD candidate outputs |
| `p3_parts_cad_results/` | [`legacy/p3_parts_cad_results/`](legacy/p3_parts_cad_results/) | Generated part CAD plus a colocated assembly helper |
| `p3_xpart_open_cases_cad_results/` | [`legacy/p3_xpart_open_cases_cad_results/`](legacy/p3_xpart_open_cases_cad_results/) | Generated CAD with an experiment report |

The P3 producer, finalizer, assembly helper, and visualization scripts now
resolve these two moved result directories from their own file locations.
Other top-level `p3_*`, `partsam*`, and `ours3/` directories still contain
active scripts, hard-coded paths, or experiment records. They need separate
consumer and reproducibility checks before relocation.

See [Data and Artifact Policy](../docs/DATA_AND_ARTIFACTS.md) before adding
new files here.
