# pdfcraft (Vibeclones mirror)

Hosted copies of the browser (WebAssembly) builds of [pdfcraft](https://github.com/storytold/pdfcraft), a PDF reader and editor by ArtCraft. This repo only mirrors upstream release zips; the code is theirs.

- Latest: `/pdfcraft/latest/`
- Specific version: `/pdfcraft/v<version>/`
- Version list: `/pdfcraft/versions.json`

Each version folder is the unmodified contents of upstream's `pdfcraft-web-<version>.zip` release asset, including its license files. One exception: GitHub refuses files over 100 MB, so where a program file is larger than that, `scripts/shrink.py` stores it compressed (`.wasm.gz`) and adds a short script to `index.html` that unpacks it as the app loads. Upstream license: Apache-2.0. A scheduled workflow mirrors new releases.
