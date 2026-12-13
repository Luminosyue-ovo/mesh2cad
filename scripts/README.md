# Scripts navigation

`scripts/` currently contains method code and experiment commands in the same
tree. This index points to representative implementations; it does not mark
one experiment as the paper's authoritative result.

| Area | Existing location | Evidence to inspect before running or moving |
| --- | --- | --- |
| Curve extraction and encoding | [`curve_token_v1/`](curve_token_v1/), [`curve_encoder_v1/`](curve_encoder_v1/) | README, `config.py`, dataset build, `train.py`, `evaluate.py` |
| SpatialLM curve-token experiments | [`spatiallm_curve_token_v1/`](spatiallm_curve_token_v1/), [`spatiallm_curve_token_c2_frozen_v2/`](spatiallm_curve_token_c2_frozen_v2/) | README, training scripts, held-out evaluation, upstream SpatialLM revision |
| CAD DSL and canonical data | [`canonical_cad_data_v4/`](canonical_cad_data_v4/), [`cad_dsl_advanced_v4/`](cad_dsl_advanced_v4/) | Converters, `cad_dsl.py`, configuration, tests and consumers |
| Geometry and placement | [`geometry_pack_v2_mesh2cad/`](geometry_pack_v2_mesh2cad/), [`edge_aware_cad_planner_v1/`](edge_aware_cad_planner_v1/) | `fusion_unit_contract.py`, placement variants, evaluation contracts |
| DeepCAD and CADFS | [`deepcad/`](deepcad/), [`cadfs/`](cadfs/) | Dataset builders, conversion and evaluation scripts |
| Other experiments | [`hybrid_geometry_router/`](hybrid_geometry_router/), [`freeform_patch_reconstruction_v1/`](freeform_patch_reconstruction_v1/) | Experiment-specific configuration and result records |

The Phase 0.5 audit found five byte-identical copies of
`fusion_unit_contract.py` and four of `cad_dsl.py` across canonical-data and
geometry-pack locations. Keep their paths until imports, working-directory
assumptions, and experiment results have been verified. Shared extraction is
a later code change, not a reason to delete copies now.

For root-level commands and the wider repository, see [the code map](../docs/CODE_MAP.md).
