# fortls-tools

Lightweight, zero-dependency JavaScript utilities for generating, validating, and optimizing Fortran developer configuration files in the browser.

Powering the interactive tools at **[FORTLS.com](https://fortls.com)**.

---

## Included Utilities (`src/tools.js`)

- **`.fortls` Generator & Config Optimizer** — Build valid `.fortls` JSON configurations, strip deprecated keys, and enforce standard build exclusions (`build/`, `_build/`, `.git/`, `.fpm/`).
- **`fortls` Config Validator** — Check `.fortls` files for JSON syntax errors and unrecognized configuration keys against `rules/fortls-keys.json`.
- **`fpm.toml` Generator & Validator** — Scaffold and validate Fortran Package Manager (`fpm`) manifests (package naming, SemVer versions, SPDX licenses).
- **VS Code Settings Generator** — Generate `.vscode/settings.json` snippets for the Modern Fortran extension (`fortls`, `gfortran`/`ifx`, `fprettify`).
- **Compiler Flags Builder (`gfortran` & `ifx`)** — Build debug, release, profiling, and OpenMP flag combinations for CLI and `fpm build`.
- **GitHub Actions CI Generator** — Generate `.github/workflows/ci.yml` workflows using `fortran-lang/setup-fpm`.

---

## Quick Usage

All functions run 100% client-side in standard ES2020+ environments with zero external dependencies:

```html
<script src="src/tools.js"></script>
```

---

## Project Scope & Intellectual Property Notice

- **Open-Source Scope:** Only the client-side tool logic (`src/`) and schema rule definitions (`rules/`) in this repository are open-source under the **MIT License**.
- **Reserved Assets:** The **FORTLS.com** website design, domain assets, brand logos, documentation articles, and downloadable PDF guides remain proprietary and are not included under the MIT License.
- **Independent Project:** `fortls-tools` and FORTLS.com are independent community resources and are **not** the official [`fortran-lang/fortls`](https://github.com) language server project.

---

## Support & Community

If these utilities save you time, consider starring this repository or supporting ongoing maintenance:

- **Website & Live Tools:** [://fortls.com](https://fortls.com)
- **Community Discussions:** [FORTLS-HUB/community](https://github.com)
- **GitHub Sponsors:** [://github.com](https://://github.com)
- **Ko-fi:** [://ko-fi.com](https://://ko-fi.com)
- **PayPal:** [paypal.me/fortls](https://paypal.com)

---

## License

MIT License — see [`LICENSE`](./LICENSE) for full details.
