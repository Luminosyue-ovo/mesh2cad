# Experiment and case-study navigation

`ours3/` has 575 first-level entries in the Phase 0.5 inventory. It combines
experiment scripts, reports, generated CAD Python, and object-specific run
directories. Its folder names are useful search clues, not proof of which
code or result is current.

Representative clusters to review before migration:

| Cluster | Examples | Initial treatment |
| --- | --- | --- |
| Object-specific XPart/CADFit route A | [`cadfit_xpart45_routea_v1/`](cadfit_xpart45_routea_v1/), [`airplane_cadfit_xpart9_routea_v1/`](airplane_cadfit_xpart9_routea_v1/) and many `*_p3_xpart_cadfit_routea_v1/` directories | Retain each object's configuration and result provenance; compare repeated runners before extracting one |
| Mesh-to-CAD assembly | [`full20_object_mesh_to_cad_assembly_v1/`](full20_object_mesh_to_cad_assembly_v1/) | Identify scripts, metrics, and generated assemblies separately |
| CAD recoding and validation | [`cad_recode_val1000_inference_v1/`](cad_recode_val1000_inference_v1/), [`cadfit_val1000_baseline_v1/`](cadfit_val1000_baseline_v1/) | Preserve split and baseline linkage |
| Representation and parameter audits | [`quantized_cad_representation_audit_v2/`](quantized_cad_representation_audit_v2/), [`airplane9_14bit_compact_ir_v1/`](airplane9_14bit_compact_ir_v1/) | Keep audit inputs, metrics, and conclusions together |

The audit found 138 byte-identical `export_step.py` files in the
object-specific route-A family, with similarly repeated `obj_to_stl.py` and
`run_p3.py`. These are candidates for a parameterized common runner only after
each object's inputs and outputs are recorded. Generated `compiled_cadquery.py`,
`generated_compiler.py`, and similar files should be treated as results unless
a maintained source and generation command are identified.

Before deleting or relocating any entry, document its research question,
command, configuration, seed, dataset split, checkpoint, metrics, and upstream
revision. See the [repository code map](../docs/CODE_MAP.md) and
[experiment index](../experiments/README.md).
