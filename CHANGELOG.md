# Change Log

All notable changes to **@koppajs/koppajs-ui5** are documented in this file.

This project uses a **manual, tag-driven release process**.
Tagged versions represent official milestones.

This changelog documents **intentional milestones and guarantees**,
not every internal refactor.

---

## [Unreleased]

This section tracks changes merged after the latest tag.

---

## [0.1.2] - 2026-12-15

- Validate the adapter with Core 3.1.0 and Vite plugin 2.0.1 without narrowing the Core peer range.
- Pin browser validation and release jobs to Ubuntu 24.04 for Playwright 1.58.2.

---

## [0.1.1] - 2026-03-27

- raised the repository minimum to Node.js >= 22, added `.nvmrc` for the maintainer default on Node 22, aligned `test:ci` with coverage, and expanded CI validation to Node 22 and 24

---

## [0.1.0] - 2026-03-27

- aligned repository structure with the current KoppaJS package standard under `docs/{adr,architecture,meta,quality,specs}`
- added package payload validation, tarball consumer smoke testing, release workflow automation with tag/changelog/main guards, and commit-time quality hooks
- fixed declarative UI5 event bridge rebinding so cleared or invalidated `onUi5...` handlers no longer keep stale listeners
- initial `@koppajs/koppajs-ui5` release
- added public config API with `resolveKoppajsUi5Config`, `createKoppajsUi5Module`, and `installKoppajsUi5`
- added official package loading for UI5 `main`, `fiori`, `compatibility`, and `ai`
- added runtime application for theme, language, RTL, and content density
- added `onUi5...` custom-event bridge and unsupported-binding warnings
- added unit, integration, and browser-fixture coverage plus a runnable example app
- added the repository documentation contract, governed root docs, and local `check:docs`/pre-commit enforcement
- added CI automation for `pnpm run check` and `pnpm run validate`
