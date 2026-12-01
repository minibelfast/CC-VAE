# Author release checklist

The following steps are intentionally **not executed** by the packaging workflow.

1. Review `LICENSE_NOTICE.md`, select a software license, and add the approved `LICENSE` text.
2. Confirm author names, repository URL, version number, and manuscript citation.
3. Confirm INT21/INT23 permissions before publishing any derived spatial maps.
4. Run installation, `pytest -q`, quickstart, and `python -m build` in a clean environment.
5. Inspect `MANIFEST_SHA256.json` and verify `CC-VAE-2.0.0.zip` against its `.sha256` file.
6. Create a Git tag/release only after author approval:

   ```bash
   git tag -a v2.0.0 -m "CC-VAE 2.0.0"
   git push origin v2.0.0
   gh release create v2.0.0 CC-VAE-2.0.0.zip CC-VAE-2.0.0.zip.sha256 \
     --title "CC-VAE: Cross-Cancer Variational Autoencoder for Pan-Cancer Single-Cell Integration" \
     --notes-file RELEASE_NOTES.md
   ```

7. Update the manuscript's availability links only after the real release URL is available. Do not invent a release link, DOI, or database accession.
