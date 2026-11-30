# Changelog

## Unreleased

### Security

- Updated `cliniclink-desktop/src-tauri/Cargo.lock` with the smallest stable patched releases for five current RustSec findings:
  - `cookie` 0.18.1 to 0.18.3 for `RUSTSEC-2026-0594`.
  - `h2` 0.4.15 to 0.4.16 for `RUSTSEC-2026-0258`.
  - `url` 2.5.8 to 2.5.9 for `RUSTSEC-2026-0592`.
  - `rustix` 1.1.4 to 1.1.6 for `RUSTSEC-2026-0486`.
  - `tokio` 1.53.0 to 1.53.3 for `RUSTSEC-2026-0386`.
- Included Cargo's required `form_urlencoded` 1.2.2 to 1.2.3 transitive update.
- Verified in the final audit that default `cargo audit` exits 0 with zero vulnerability entries; the previous `rustix` and `tokio` unsound warnings are cleared.
- Preserved `glib 0.18.5` and Dependabot alert 5 / `RUSTSEC-2024-0429` as an explicit stable-Tauri-2 upstream blocker. No prerelease, fork/backport, ignore, or suppression was introduced.
- Added the required agent, requirements, design, technical, changelog, and task documentation and made globally ignored document names visible through local negations.

### Validation

- Reproduced the release sidecar with PyInstaller before Rust validation.
- Passed 153 Python tests with one third-party deprecation warning, built both Python distribution formats, and found no known Python dependency vulnerabilities. The local `return42` package was not audited because it is not published on PyPI.
- Passed clean frontend installation, zero-vulnerability npm audit, TypeScript checking, and all eight Vitest tests in two files.
- Passed locked Cargo fetching plus fresh-target Rust checking, testing, and building. Rust library, binary, and documentation targets each contain zero tests.
- Final default `cargo audit` reports zero vulnerabilities, one intentional `glib` unsound warning, and seven unmaintained-crate warnings. Strict `--deny unsound` exits 1 solely for `glib`.
- The unchanged frontend production build retains its pre-existing Tailwind CSS 4/PostCSS plugin configuration failure; this security update does not alter that configuration.
- Stored logs and exit codes in `artifacts/return42-security-followup-20261130T184422Z`; no remote mutation was performed.
