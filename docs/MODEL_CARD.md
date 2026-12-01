# CC-VAE model card

## Model details

**Name:** CC-VAE: Cross-Cancer Variational Autoencoder for Pan-Cancer Single-Cell Integration  
**Version:** 2.0.0  
**Type:** Custom hierarchical disentangled variational autoencoder  
**Input:** Raw single-cell integer counts, sample ID, and cancer ID  
**Output:** Shared/cancer/sample posterior means, joint biological embedding, and optional residual-free expression

## Architecture and objective

The posterior is factorized into `z_shared`, `z_cancer`, and `z_sample`. The first two have standard normal priors. `z_sample` uses a sample-and-cancer-conditional hierarchical prior with learned embedding products and sample-specific variance.

The mean expression is decomposed into a biological log-rate from `z_shared,z_cancer` and a bounded residual from `z_sample`. The residual decoder receives no sample one-hot vector and has no output bias. Corrected expression removes the residual path. A ZINB likelihood with observed library size and gene-wise dispersion is used.

Auxiliary losses provide within-cancer adversarial invariance, cross-branch de-leakage, retention, expression-neighbour preservation, cross-covariance penalties, and residual regularization. Validation ELBO selects checkpoints after all active scheduled objectives have started.

## Intended use

- Integrating scRNA-seq datasets across cancer types and biological samples.
- Inspecting shared and context-associated latent variation.
- Producing residual-free expression for downstream analysis.
- Benchmarking against matched scVI and other integration methods under controlled preprocessing and evaluation.

## Out of scope

- ATAC-seq, CITE-seq protein abundance, genetic alterations, treatment history, or anatomical-site covariates.
- Spatially informed model training; spatial coordinates are evaluation-only in the associated study.
- Guaranteed separation under complete batch–biology confounding.
- Universal superiority over scVI or proof that the fixed 20-dimensional capacity is optimal for all atlases.

## Evaluation and limitations

The associated analyses include controlled simulations, donor/slide-held-out evaluation, original-style FC/organ grids, scIB metrics, and transductive spatial validation. Results include negative and dataset-dependent findings: CC-VAE does not uniformly improve clustering, donor transfer, rare-state recovery, mixing, or spatial transfer. Batch–biology confounding remains non-identifiable, and structure/orthogonality terms do not have stable independent gains in every dataset.

## Ethical and data considerations

The package redistributes no patient expression matrices. Users must obtain datasets from original sources and comply with their licenses and display restrictions. INT21/INT23 require author/owner confirmation before public display or redistribution of derived maps.

## Reproducibility

The release includes a deterministic count generator, quickstart, configuration, regression tests, and SHA-256 manifest. Reference execution used Python 3.10, PyTorch 2.4.1, scvi-tools 1.3.3, Scanpy 1.11.5, and RTX 3090 GPUs. CPU execution is supported.

## Contact and citation

Repository: https://github.com/minibelfast/Cross-Cancer-Variational-Autoencoder

Cite the software and the manuscript “Hierarchical disentangled CC-VAE for interpretable cross-cancer single-cell and spatial integration” (GPB-D-26-00334, under revision). Do not assign an unconfirmed DOI or accession.
