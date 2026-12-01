# Reproducibility

## Reference environment

- Python 3.10.22
- PyTorch 2.4.1+cu124
- scvi-tools 1.3.3
- Scanpy 1.11.5
- AnnData 0.11.4
- NumPy 1.26.4
- pandas 1.5.3
- SciPy 1.15.3
- scikit-learn 1.7.2
- Reference GPU: NVIDIA GeForce RTX 3090

The package also supports CPU execution. `requirements.txt` and `environment.yml` provide the same direct dependencies used for validation.

## Verification workflow

1. Build/install the package in an isolated environment with dependencies supplied by the reference environment.
2. Run `pytest -q` for numerical and API regression tests.
3. Run `python examples/quickstart.py --epochs 12 --output examples/output` for an end-to-end generated-count check.
4. Build source and wheel distributions with `python -m build`.
5. Inspect package contents, exclude generated checkpoints/data/caches, and create SHA-256 manifests.

`docs/VALIDATION.md` records the executed results rather than expected results.

## Data and checkpoint policy

No raw scRNA-seq/HEST matrices or large model checkpoints are included in the source release. The quickstart generates two-cancer/two-sample integer counts with seed 0. It does not emulate a real patient cohort and must not be used as evidence of biological performance.

## Release integrity

The final ZIP contains a top-level `CC-VAE` directory and a `MANIFEST_SHA256.json` file listing every release file's SHA-256 and byte size. A separate `.sha256` file is provided for the ZIP itself. Source version, package version, and checkpoint format are all 2.0.0.
