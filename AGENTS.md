# Return42 Agent Guide

## Purpose

Return42 contains a Python edge-communication and ClinicLink package plus a React/TypeScript and Tauri desktop application. Keep changes scoped, reproducible, and grounded in current repository files and tool output.

## Dependency and security work

- Treat `pyproject.toml`, `cliniclink-desktop/package-lock.json`, and `cliniclink-desktop/src-tauri/Cargo.lock` as dependency sources of truth.
- Refresh live advisory data before dependency changes. Prefer the smallest stable upstream-supported release that satisfies the existing dependency constraints.
- Use precise `cargo update -p <package>@<old-version> --precise <patched-version>` operations for targeted Rust lockfile remediation. Do not broadly regenerate the lockfile.
- Do not use Tauri prereleases, unofficial forks/backports, audit ignores, or alert suppression for `glib` / `RUSTSEC-2024-0429`. Stable Tauri 2 currently retains the affected GTK3/`glib 0.18` chain; leave this blocker visible.
- Do not claim that a remote alert is resolved until a reviewed remote change lands and GitHub re-evaluates it.

## Validation

Run clean installation and relevant checks after dependency edits. The Tauri build requires the release workflow's generated sidecar:

```sh
python -m pip install -e '.[dev]' pyinstaller
python -m PyInstaller --onefile --name r42-cliniclink --distpath dist scripts/windows_entrypoints/r42-cliniclink.py
cp dist/r42-cliniclink cliniclink-desktop/src-tauri/sidecars/r42-cliniclink

python -m pytest -q
python -m build
python -m pip_audit

cd cliniclink-desktop
npm ci
npm audit
npx tsc --noEmit
npm test
npm run build

cd src-tauri
cargo fetch --locked
cargo audit
cargo check --locked
cargo test --locked
cargo build --locked
```

The existing frontend production build failure caused by Tailwind CSS 4's separate PostCSS plugin requirement is pre-existing and must not be hidden or conflated with Rust dependency results.

## Documentation and remote safety

Keep `AGENTS.md`, `REQUIREMENTS.md`, `DESIGN.md`, `TECHNICAL.md`, `CHANGELOG.md`, and `TODO.md` current as work occurs. Preserve local ignore negations for `AGENTS.md` and `REQUIREMENTS.md`. Do not commit, push, mutate pull requests or alerts, change repository settings, or delete branches unless separately authorized.
