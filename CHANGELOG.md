# Changelog

## 1.0.6 - 2026-12-18

- Development and build dependencies moved to fixed releases: `cross-spawn` 7.1.2 (CVE-2026-137197, CVE-2026-137198), `glob` 14.0.9 (CVE-2026-137196), `minimatch` 11.0.18 (CVE-2026-140006, CVE-2026-140007, CVE-2026-140008).
- CI and release builds run on the Node.js 24.24.0 security release (Node.js 22 and 26 lanes moved to 22.24.0 and 26.15.1 where tested).
- `npm audit` of the development install reports 0 vulnerabilities (previously 5).

## 1.0.5 - 2026-11-04

- Adopt verified unified-engine and unified-diff security releases and refresh the remaining Stackline dependencies.
- Audit development and fresh consumer installations; validate the README selected by npm before publication.

## 1.0.2 - 2026-09-28

- Replace stale direct runtime and development dependencies with verified Stackline maintenance forks, preserving existing import names and compatibility tests.
- Use verified @stackline/unified-engine 1.0.2 and @stackline/unified-diff 1.0.3, with packed direct/alias API and CLI consumers.

## 1.0.1 (2026-09-28)

- Standardize package documentation, preserve the API reference and upstream attribution, and add Stackline community links.
- Add focused npm discovery keywords and consistent repository metadata.
- Keep runtime behavior and dependency versions unchanged.
- Correct the pinned artifact-upload action commit while preserving the publish.yml workflow and Prod environment.
