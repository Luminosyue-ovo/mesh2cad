# Data and Artifact Policy

## Keep out of Git

Unless a specific small fixture is intentionally approved, do not commit:

- Raw mesh datasets and point clouds
- STEP/BREP/IGES collections and generated CAD assemblies
- Training checkpoints and foundation-model weights
- Precomputed caches and large NumPy arrays
- Render collections, temporary exports, and full run directories
- Credentials, access tokens, and environment-specific secrets

## Keep in Git

- Dataset descriptions and provenance
- Small, versioned manifests and split definitions
- Sample IDs and relative paths resolved through a configurable data root
- SHA-256 checksums and source/version information
- Small fixtures for unit tests, when licensing permits
- Result summaries, selected qualitative examples, and reproduction instructions

## External storage contract

Use a configurable root rather than hard-coded machine paths. For example:

```bash
export MESH2CAD_DATA_ROOT=/path/to/mesh2cad-data
export MESH2CAD_OUTPUT_ROOT=/path/to/mesh2cad-runs
export MESH2CAD_CHECKPOINT_ROOT=/path/to/mesh2cad-checkpoints
```

These variables are a proposed convention; current scripts may not yet support them. Add support incrementally and document the exact variables used by each experiment.

## Before committing a new artifact

1. Check its size and whether it is generated.
2. Confirm redistribution/licensing rights.
3. Prefer a manifest plus checksum over committing the full asset.
4. Ensure the experiment can resolve the asset through documented configuration.
