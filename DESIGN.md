# Design

## System architecture

Return42 uses a local-first mesh plane, a trust plane for authenticated control operations, and an optional gateway/SIP plane for WAN connectivity. The repository also contains the ClinicLink FastAPI services and a Tauri desktop client. Existing architecture details remain in `design-spec.md`; this document records current implementation and maintenance decisions.

## Dependency remediation design

The 2026-11-30 security follow-up is a lockfile-only change. Each vulnerable Rust package is updated independently with an exact stable patched version so Cargo can prove compatibility with existing manifests and retain unrelated dependency versions.

| Package | Before | After | Design reason |
| --- | --- | --- | --- |
| `cookie` | 0.18.1 | 0.18.3 | First patched stable release for nonce reuse |
| `h2` | 0.4.15 | 0.4.16 | First patched stable release for empty DATA frame handling |
| `url` | 2.5.8 | 2.5.9 | First patched stable release for nested blob URL stack exhaustion |
| `rustix` | 1.1.4 | 1.1.6 | First patched stable release for zero-length xattr buffers |
| `tokio` | 1.53.0 | 1.53.3 | Smallest patched release in the existing 1.53 line |

Cargo additionally selects `form_urlencoded 1.2.3` as required by the `url` update. No application code, dependency manifest, frontend package, Python package, Tauri version, or `glib` version changes.

## Explicitly unresolved constraint

Stable Tauri 2 uses the Linux GTK3 binding chain, whose `gtk 0.18.2` dependency requires `glib ^0.18`. `RUSTSEC-2024-0429` is patched only in `glib >=0.20.0`. The remediation therefore excludes `glib`: a precise update is incompatible, while Tauri 3 prereleases and unofficial backports are prohibited. The alert remains visible rather than being suppressed.

## Validation design

Validation uses a fresh Python environment, npm clean installation, locked Cargo fetching, current dependency audits, typechecks, tests, and builds. The Rust build reproduces the release workflow's PyInstaller sidecar before running Cargo gates. Existing unrelated build failures remain documented instead of being fixed as part of the security patch.
