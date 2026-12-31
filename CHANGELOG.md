# Changelog

All notable changes to REST Explorer are documented in this file. The format follows
[Keep a Changelog](https://keepachangelog.com/) and the project uses
[Semantic Versioning](https://semver.org/).


## 0.1.10 — 2026-12-31

- Icon edge fringe removed completely.


## 0.1.9 — 2026-12-31

- More resource links (Releases, Issues, Changelog, License) via the public
  releases repository.


## 0.1.8 — 2026-12-31

- Icon corners fully transparent (black background removed).


## 0.1.7 — 2026-12-31

- Listing links point only to the public releases repository.


## 0.1.6 — 2026-12-31

- Private project: removed repository/homepage/issues links from the listing.


## 0.1.5 — 2026-12-31

- Fixed icon black corners (transparent rounded corners).
- SEO/marketing README and Marketplace keywords/description.


## 0.1.4 — 2026-12-31

- README cleanup: Marketplace-only installation, no repository links.


## 0.1.3 — 2026-12-31

- First release published automatically by CI/CD via Marketplace Trusted
  Publishing (GitHub Actions OIDC) — no PAT.


## 0.1.2 — 2026-12-31

- Colorful, user-friendly README: banner, badges, 30-second quick start, FAQ.


## 0.1.1 — 2026-12-31

- New bold orange icon and gallery banner.
- README: real screenshots embedded, Marketplace installation instructions.
- Published on the VS Code Marketplace as
  `jubayerhossaingalaxy.vscode-restexplorer`.


## 0.1.0 — 2026-12-31

First release of **REST Explorer**, a continuation of the
[REST Client](https://github.com/Huachao/vscode-restclient) extension (upstream lineage:
`0.26.1`), rebuilt with its own identity. Version 0.1.0 ships as a VSIX; the
Marketplace listing follows once the maintainer repository and publisher are set.

### Added
- Unified structured logging with five levels (VERBOSE, DEBUG, INFO, WARNING, ERROR) on a
  native LogOutputChannel named **REST Explorer**.
- Colorful **Activity Logs** viewer in the Activity Bar with filters, search, request
  timelines and sanitized export.
- Built-in grammar-aware formatter for `.http`/`.rest` documents with
  `rest-explorer.format.*` settings.
- Complete activation/deactivation lifecycle logging with activation IDs.

### Removed
- The **Copy Request As cURL** command, CodeLens and menu entry (see
  `docs/COPY_AS_CURL_REMOVAL_REPORT.md`).
- The upstream Application Insights key. Telemetry ships **off** and carries no third-party
  key; owners opt in via the `VSC_REST_EXPLORER_TELEMETRY_KEY` environment variable.
- Unused dependencies (`node-jws`, `open`).
- All upstream marketplace metadata, badges and screenshots (replaced with new assets).




- **Activation test coverage**: source-level activation/deactivation/reload scenarios and a
  bundle-level activation gate that runs the compiled `dist/extension.cjs` in a stubbed host
  on every test run, so a broken module load can never ship again.
- **HTTP methods integration suite**: all seven methods (GET, POST, PUT, PATCH, DELETE, HEAD,
  OPTIONS) plus error handling (401/500, connection refused, invalid URL, timeout, invalid
  JSON, large payloads, unicode) exercised through the real HTTP client against a real local
  server.

- **Getting Started walkthrough** (`Help → Welcome → Get Started with REST Explorer`) with
  four guided steps: create a request file, send a request, view history, switch environments.
- **Copy as cURL CodeLens** next to every *Send Request* lens; the lens copies exactly the
  request it sits on (the palette command still uses the request at the cursor).
- **Command aliases**: every previous `rest-client.*` command id stays registered as a hidden
  deprecated alias, so existing user keybindings survive the rename
  (see `docs/COMMAND_COMPATIBILITY.md` in the repository).
- **Settings migration**: configuration moved to the `rest-explorer.*` namespace; explicit
  values under the legacy `rest-client.*` namespace are inherited (read-through) until the
  user changes them.
- **History storage migration**: request history moves to `~/.rest-explorer` as a one-time
  copy of `~/.rest-client` (the legacy directory is left untouched).
- Marketplace presentation: new brand assets (icon, panel icons, banner), README with real
  interface screenshots, `galleryBanner`, categories and keywords.



- **Dependency audit (research-driven)**: removed `applicationinsights` (replaced by a
  dependency-free native ingestion client for the owner-opt-in telemetry path, −170 KB
  bundle), removed `node-fetch` (the OIDC token client now uses the already-bundled,
  integration-tested `got`), removed `uuid` (native `crypto.randomUUID()`, Node ≥ 16.7);
  upgraded `js-yaml` 3 → 4 (safe-by-default `load`), `iconv-lite` 0.4 → 0.6 and
  `fs-extra` 5 → 11. `got` stays on 11 (got ≥ 12 is ESM-only and cannot be `require()`d by
  the CJS extension host); `aws-amplify` v5 and `highlight.js` 10.4.1 stay pending a planned
  v11/v6 migration (documented in the roadmap) because swapping them would touch working
  auth/response-rendering paths right before release.

### Changed

- **New identity**: `vscode-restexplorer` v0.1.0; command ids, configuration namespace,
  view types, context keys, output channel names (`REST`, `REST Explorer OIDC`), status-bar
  entries and the HTTP `User-Agent` (`vscode-restexplorer`) all rebranded.
- **New logo** ("The Explorer Lens"): magnifying lens framing a code-chevron pair — API
  exploration over HTTP request/response, light/dark glyph variants included.
- **Response UI (WCAG 2.2 AA)**: complete syntax-highlighting palette re-measured — every
  text token ≥ 4.75:1 contrast in light, dark and high-contrast themes (previous palette had
  10 failing pairs, worst 1.86:1); line-number gutter and collapsed ellipsis fixed.
- Response tab titles render `Name (123 ms)` (the request-name prefix previously evaluated to
  the literal `true`).

### Fixed
- **Extension stuck at "Activating"**: `applicationinsights.setup()` was called at module
  load time and threw `Instrumentation key not found...` when no telemetry key was configured
  (REST Explorer never ships one), aborting the extension host's `require()` of the bundle.
  Telemetry is now lazy and owner-opt-in; activation completes in well under a second.
- **Legacy settings read-through never fired**: the settings bridge treated the manifest
  default of a `rest-explorer.*` key as an explicit value; precedence is now user value in
  either namespace > manifest default > code fallback.

- The code-snippet webview's scroll-to-top control was a dead, CSP-inherited no-op; it now
  scrolls on click on both webview pages and stays hidden until the page is scrolled.
- HTML Preview/Raw commands disappeared for HTTP/2 responses (case-sensitive Content-Type
  lookup); the lookup is case-insensitive now (RFC 9113).
- Webview pages ship a full document shell — `<!DOCTYPE html>`, `<html lang="en">`,
  `<meta charset>` (WCAG 3.1.1).
- Folding lines announce "Fold/Unfold lines N to M" and no longer set `aria-expanded` on the
  role-less icon span.
- Copy actions acknowledge themselves (status-bar flash); editor-title actions explain
  themselves instead of silently doing nothing before the first response/snippet.
- The snippet panel honours `rest-explorer.previewColumn` (was hardcoded to column two).
- UX writing cluster: "using using", missing space in `Error clearing cookies:`, word order of
  the body-from-file note, "Clear Cookies" title casing, Swagger picker placeholder, silent
  Esc handling on the Swagger picker.

- Production VSIX no longer ships the ~13 MB extension source map.
- Format settings moved to the unified `rest-explorer.format.*` namespace.
- `test:unit`, `test` and `verify` now build and stage before testing, so they
  pass from a clean checkout; the ESLint-spawning unit test got a realistic timeout.
- Activation is lazy again (`onLanguage:markdown` plus VS Code's generated
  command/language/view events); the extension no longer activates on every startup.
- README version/platform badges and installation notes match reality
  (VS Code `^1.150.0`, VSIX-first, Marketplace not published yet).


### Security

- Settings-derived font family is CSS-escaped before interpolation into webview styles.
- OIDC errors are user-shaped messages; exception details stay in the output channel.
- Webview CSP unchanged (per-render nonce), HTML preview sandboxed, links
  `rel="noopener noreferrer"`.



