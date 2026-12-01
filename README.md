# CC-VAE: Cross-Cancer Variational Autoencoder for Pan-Cancer Single-Cell Integration

CC-VAE is a custom PyTorch framework for integrating single-cell RNA-seq data across cancer types and biological samples. It represents shared cellular programmes, cancer-associated variation, and sample-residual effects through separate latent branches, a sample-and-cancer-conditional hierarchical prior, and residual zero-inflated negative-binomial (ZINB) decoding.

This release contains the executable model and a high-level AnnData API. It is not a renamed scVI configuration or a wrapper around scVI.

## Availability

- **Source repository:** https://github.com/minibelfast/Cross-Cancer-Variational-Autoencoder
- **Release package:** `CC-VAE-2.0.0.zip` (generated with SHA-256 checksums)
- **Python import:** `cc_vae`
- **Distribution name:** `cc-vae`
- **Release version:** 2.0.0
- **License:** author confirmation is still required; see `LICENSE_NOTICE.md`.

## Model overview

CC-VAE uses three factorized Gaussian latent branches:

- `z_shared` (14 dimensions): shared biological states;
- `z_cancer` (3 dimensions): cancer-associated variation;
- `z_sample` (3 dimensions): sample-residual variation.

The sample prior uses sample-and-cancer embeddings with partial pooling. The biological mean decoder receives `z_shared` and `z_cancer`; the residual mean decoder receives only `z_sample` and has no output bias. Corrected expression is obtained by deleting the residual path, so changing the supplied sample label does not affect corrected expression.

The objective combines a ZINB ELBO with optional within-cancer sample invariance, cross-branch de-leakage, retention classifiers, expression-neighbour preservation, cross-covariance penalties, and residual regularization. All components are accessible through `CCVAEConfig`.

## Installation

Python 3.10–3.12 is supported.

```bash
python -m pip install .
```

For an isolated development installation:

```bash
python -m venv .venv
source .venv/bin/activate       # Windows PowerShell: .venv\Scripts\Activate.ps1
python -m pip install -e ".[dev]"
```

The pinned reference environment is provided in `requirements.txt` and `environment.yml`. CPU execution is supported; CUDA is used automatically when available unless `device="cpu"` is specified.

## Input requirements

CC-VAE expects an `anndata.AnnData` object with:

- raw, finite, non-negative integer counts in `adata.layers["counts"]`;
- a sample identifier in `adata.obs["Batch"]`;
- a cancer identifier in `adata.obs["Cancer_Type"]`;
- unique cell and gene names.

The prediction interface requires the training genes in exactly the same order. Continuous normalized matrices are not silently rounded into counts. If normalized expression is available, place the original count matrix in `layers["counts"]` first.

## Quickstart

```python
import scanpy as sc
from cc_vae import fit, predict, get_corrected_expression, save_model, load_model

adata = sc.read_h5ad("your_dataset.h5ad")
model, history, best = fit(
    adata,
    batch_key="Batch",
    cancer_key="Cancer_Type",
    counts_layer="counts",
    epochs=100,
    batch_size=128,
    lr=1e-3,
    weight_decay=1e-5,
    patience=20,
    seed=0,
    save_expression=True,
)

# Shared, cancer, and sample posterior means.
z_shared = adata.obsm["X_ccvae_shared"]
z_cancer = adata.obsm["X_ccvae_cancer"]
z_sample = adata.obsm["X_ccvae_sample"]

# Joint biological representation [z_shared, z_cancer].
z_biological = adata.obsm["X_ccvae"]

# Residual-free and full expression are stored only when save_expression=True.
x_corrected = adata.layers["ccvae_corrected"]
x_full = adata.layers["ccvae_full"]

save_model(model, "cc_vae_checkpoint.pt")
restored = load_model("cc_vae_checkpoint.pt")
z_restored = predict(restored, adata, joint=True)
x_restored = get_corrected_expression(restored, adata, corrected=True)
```

For memory-constrained runs, keep `save_expression=False` (the default) and call `get_corrected_expression` only for the required subset. Gene count and cell count determine memory usage.

## Reproducible example

The release includes a small deterministic two-cancer/two-sample count generator. No external data are required.

```bash
python examples/quickstart.py --epochs 12 --output examples/output
```

The example performs training, latent extraction, corrected-expression checks, checkpoint save/load, and writes a compact JSON report. It is intended for installation testing, not biological benchmarking.

## Custom configuration

```python
from cc_vae import CCVAEConfig, fit

config = CCVAEConfig(
    n_input=adata.n_vars,
    n_batches=adata.obs["Batch"].nunique(),
    n_cancers=adata.obs["Cancer_Type"].nunique(),
    shared_dim=14,
    cancer_dim=3,
    sample_dim=3,
    n_hidden=128,
    n_layers=2,
    dropout_rate=0.1,
    adv_weight=1.0,
    cross_adv_weight=1.0,
    cancer_adv_weight=1.0,
    retention_weight=5.0,
    struct_weight=0.1,
    orth_weight=0.01,
    residual_scale=0.2,
    kl_warmup_epochs=400,
)

model, history, best = fit(adata, config=config, epochs=100, seed=0)
```

To evaluate standard-prior or other controlled variants, construct the appropriate configuration explicitly. Do not treat changing a weight as evidence that a component improves every dataset.

## Validation and reproducibility

```bash
pytest -q
python -m build
```

The tests cover forward/backward propagation, integer-count validation, standard-prior operation, short training, corrected-expression sample-label invariance, and checkpoint round trips. `docs/VALIDATION.md` records the executed checks for this release. `docs/REPRODUCIBILITY.md` describes the environment and release manifest.

## Scope and limitations

- CC-VAE uses RNA counts and sample/cancer labels. It does not currently integrate ATAC-seq, CITE-seq protein abundance, genetic alterations, treatment history, or anatomical sampling sites.
- Spatial coordinates are used only for downstream evaluation in the associated research analysis, not as model inputs.
- Complete batch–biology confounding is not identifiable from expression alone. Sample-conditioned priors and invariance losses do not create identifiability.
- The fixed 20-dimensional total capacity (14+3+3) is a controlled design choice, not an optimum for every dataset scale.
- Current results show dataset-dependent biological-conservation/batch-removal trade-offs. Universal superiority over scVI or other integration methods is not claimed.
- No raw scRNA-seq or HEST matrices are redistributed with this package. External datasets must be obtained from their original sources and used under their respective permissions.

## Citation

If you use CC-VAE, please cite the software and the associated manuscript:

> CC-VAE: Cross-Cancer Variational Autoencoder for Pan-Cancer Single-Cell Integration. Version 2.0.0. https://github.com/minibelfast/Cross-Cancer-Variational-Autoencoder

> Hierarchical disentangled CC-VAE for interpretable cross-cancer single-cell and spatial integration. GPB-D-26-00334, manuscript under revision.

See `CITATION.cff` and `codemeta.json` for machine-readable metadata. A journal citation/DOI should be added only after the publication details are confirmed.

## Package layout

```text
src/cc_vae/       Model, training, API, and simulation utilities
examples/         Self-contained quickstart
tests/            Unit and API regression tests
config/           Documented locked configuration
docs/             Model card, validation, reproducibility, and release notes
```

Issues should be reported through the repository's issue tracker. No automatic upload, release creation, preprint posting, or database accession is performed by the packaging scripts.
