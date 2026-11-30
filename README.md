# PDFium Skia for Windows (`x64` / `arm64`)

Automated, reproducible **Windows `pdfium.dll`** builds compiled with Chromium's **Skia** graphics backend (`pdf_use_skia = true`) and optional **V8 JavaScript + XFA** (`pdf_enable_v8 = true`, `pdf_enable_xfa = true`).

Standard public Windows `pdfium.dll` distributions only ship PDFium's CPU **AGG** backend. This repository builds a single self-contained Skia-enabled `pdfium.dll` directly on GitHub Actions using upstream Chromium/PDFium sources and [`bblanchon/pdfium-binaries`](https://github.com/bblanchon/pdfium-binaries) packaging scripts.

## Key Configuration
- `pdf_use_skia = true` (plus optional `pdf_use_agg = true` fallback; `FPDF_InitLibrary()` defaults to **Skia** automatically)
- Verified `FPDF_RenderPageSkia`, `FPDF_InitLibrary`, and `FPDF_RenderPageBitmap` PE exports
- Single self-contained `pdfium.dll` (only links standard Windows system DLLs)
- Optional **V8 + XFA** toggle at build time
- Bundled third-party attribution notices in `licenses/` (including `pdfium.txt` and `skia.txt`)

## How to Build Your Own Copy
1. Fork this repository (or use **Actions** directly if you are the repo owner).
2. Open **Actions → Build PDFium (Skia) → Run workflow**.
3. Choose `target_cpu` (`x64`, `arm64`, or `both`), `enable_v8`, and `keep_agg_fallback`.
4. Download the generated zip from **Artifacts** (contains `bin/pdfium.dll`, `lib/pdfium.dll.lib`, `include/`, `args.gn`, and `licenses/`).

## Drop-In Usage
Replace your existing Windows `pdfium.dll` (e.g. from `PDFiumCore`, C/C++, Rust, or Python bindings) with `bin/pdfium.dll`. Standard calls to `FPDF_InitLibrary()` automatically use Skia; `FPDF_InitLibraryWithConfig()` can toggle between Skia (`1`) and AGG (`0`) when built with `keep_agg_fallback = true`.

## Credits & Licenses
- Workflow scripts in this repository: **MIT License**
- Compiled binaries: subject to **PDFium / Skia (`BSD-3-Clause`)**, **V8**, and bundled third-party licenses included inside each build's `licenses/` directory.
- Build harness & Windows patches powered by [`bblanchon/pdfium-binaries`](https://github.com/bblanchon/pdfium-binaries).
