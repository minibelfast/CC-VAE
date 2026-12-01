# CC-VAE 2.0.0 validation report

Validation was executed in an isolated Python environment using the reference package dependencies.

## Installation

- Package built successfully: `cc_vae-2.0.0-py3-none-any.whl`.
- Installed distribution: `cc-vae 2.0.0`.
- Public import: `import cc_vae`.
- Public model/config classes: `CCVAE` and `CCVAEConfig`.

The shared base environment's global `pip check` reported pre-existing dependency conflicts in unrelated packages. These were not treated as CC-VAE test results. CC-VAE and its direct dependencies were imported and version-checked separately.

## Regression tests

Command:

```bash
python -m pytest -q tests
```

Result:

```text
6 passed in 5.85s
```

Covered checks:

1. Finite forward/backward propagation and gradients.
2. Residual-free corrected-expression invariance after swapping sample labels.
3. Standard-prior operation with zero auxiliary weights.
4. Checkpoint save/load and gene-order validation.
5. Rejection of non-integer count input.
6. Finite short-training history, valid checkpoint selection, and output shapes.

## End-to-end quickstart

Command:

```bash
python examples/quickstart.py --epochs 12 --device cpu --output examples/output
```

Result:

```json
{
  "status": "pass",
  "cells": 256,
  "genes": 100,
  "epochs_requested": 12,
  "epochs_run": 12,
  "latent_shape": [256, 17],
  "corrected_shape": [256, 100],
  "sample_label_invariance_max_abs_difference": 0.0,
  "checkpoint_roundtrip_max_abs_difference": 0.0,
  "first_training_total": 248.93604278564453,
  "last_training_total": 228.47953033447266,
  "best_validation_elbo": 215.46780395507812,
  "device": "cpu"
}
```

The 12-epoch schedule allowed all active components to start before validation-ELBO checkpoint selection. The quickstart is an installation test only and is not evidence of biological performance.

## Distribution build

Command:

```bash
python -m build --no-isolation --outdir dist .
```

Successfully generated:

- `cc_vae-2.0.0-py3-none-any.whl`
- `cc_vae-2.0.0.tar.gz`

The final release archive is created separately from these build artifacts and includes source files, documentation, examples, tests, and SHA-256 manifests.
