# AGENTS.md
Rules version: 2026-12-13
Profile: A (public web app on GitHub Pages)
Type: web app (React, Vite, TypeScript, Tailwind v4)

## 0. Global rules (read first)
Memory tools: `memory_search "dev.rules"`, then `memory_get dev.rules.index`. Follow them; this file only adds repo specifics.
If you have no memory tools: (1) work on a branch, open a PR, run lint, tests and build before merging, never push to `main`; (2) never commit secrets, add no dependency without justification, update every affected doc in the same PR; (3) ask before anything irreversible.
If a rule here or in memory is wrong or missing, fix it (`dev.rules.maintenance`).

## 1. Snapshot
Client-side app that merges, converts and cleans Google Maps Timeline exports (JSON, CSV, KML). All processing happens in the browser; no data leaves the device and no user data is stored. Runtime: `.nvmrc` (Node 26 LTS). Hosting: GitHub Pages serves the committed `docs/` build output.

## 2. Commands
| Task | Command |
|---|---|
| Install | `npm ci` |
| Dev | `npm run dev` (http://localhost:5173) |
| Format | `npm run format` (check: `npm run format:check`; skips `docs/`, `index.html`, markdown, `tools/`) |
| Lint | `npm run lint` |
| Type check | `npx tsc --noEmit` |
| Test | `npm test` (Vitest) |
| Build | `npm run build` (writes `docs/`) |

## 3. Layout and repo rules
- `src/App.tsx` main component; `src/components/` small UI pieces; `src/lib/` pure helpers with unit tests (format detection, formatting); `src/index.css` Tailwind v4 import plus design tokens.
- `docs/` is generated build output served by GitHub Pages. Never edit it by hand. The Husky pre-commit hook runs format check, lint, tests and `npm run build`, then stages `docs/`; commit the rebuilt `docs/` with the source change that caused it.
- Tailwind v4 only: use `@import "tailwindcss";`, never v3 `@tailwind` directives.
- `tools/` holds the optional Google Sheets Apps Script (place-name lookup) with its own README. Its Maps API key is entered by the user, never committed.
- Privacy: no uploads; Google Analytics (GA4 tag in `index.html`) is allowed and disclosed in the README Privacy Note, and events must carry counts only, never file contents or locations. Test data must be synthetic; never commit real location history.

## 4. Testing specifics
New logic in `src/lib/` ships with Vitest tests in the same PR. UI changes: manual check with a sample old-format and new-format file, on mobile and desktop widths, with default, loading, empty and error states.

## 5. Release and deploy
CI (`.github/workflows/test-and-build.yml`, job "Lint, Test & Build") runs tsc, format check, lint, tests, blocking `npm audit` (high), build, a `docs/` freshness check and output checks on PRs and `main`. Deploy is GitHub Pages from `docs/` on `main`: merging a change that touches `src/`, `index.html`, `public/` or build config changes `docs/` and ships; docs-only (README, tools, AGENTS.md) changes leave `docs/` untouched and ship nothing. After merge, load the live page and confirm the change. Tagging: `tag-release.yml` tags `v<package.json version>` and creates GitHub Release notes. Releases: bump `version` in `package.json` and add a Version History row in the README in the release PR; merge creates the tag and Release.

## 6. Docs map (if you change X, check Y; then search the whole repo)
| Change | Check |
|---|---|
| Features, formats or options | `README.md` (What Is This App, How to Use, Key Features), in-app copy in `src/App.tsx`, `index.html` meta and `og-cover-image.png` |
| Setup, scripts or stack | `README.md` For Developers section |
| Data processing behavior | `README.md` Data Processing Logic, tests in `src/lib/` |
| Apps Script | `tools/README.md` |
| Privacy-relevant behavior | `README.md` Privacy Note |

## 7. Ask first (repo-specific)
Anything involving real user data, sending new kinds of data to analytics, changing the hosting setup.

## 8. Known gotchas
- The `main` ruleset (require PR and the `Lint, Test & Build` check) is set by Brandon in GitHub settings; agents do not change rulesets.
- CI fails if `docs/` differs from a fresh build (the Husky hook rebuilds it locally). Do not bypass hooks.
- Tailwind scans only `src/` and `index.html` (`@source` in `src/index.css`); keep it that way so prose edits never change `docs/`.
