# Release notes — CC-VAE 2.0.0

## What is included

- Custom shared/cancer/sample CC-VAE architecture and training loop.
- Sample-and-cancer-conditional hierarchical prior and residual ZINB decoder.
- AnnData `fit`/`predict` API with input validation and exact gene-order checks.
- Residual-free expression and checkpoint save/load support.
- Locked real-data configuration, self-contained simulator, quickstart, tests, model card, and citation metadata.

## What is not included

- Raw scRNA-seq or HEST matrices.
- Large trained checkpoints.
- ATAC-seq, CITE-seq, treatment-history, genetic-variant, or anatomical-site models.
- Claims of universal superiority, complete-confounding identifiability, or an optimized 20-dimensional latent capacity for every dataset.

## Validation

See `docs/VALIDATION.md` for executed installation, regression, quickstart, and distribution-build results.

## License status

The source repository did not provide a license file in the material reviewed for this staging package. Authors/repository owners must explicitly approve a software license before public release; see `LICENSE_NOTICE.md`.

## Suggested release assets

- `CC-VAE-2.0.0.zip`
- `CC-VAE-2.0.0.zip.sha256`
- `MANIFEST_SHA256.json` (also included inside the archive)

No GitHub release, external upload, preprint posting, or database submission has been performed by the packaging scripts.
