# PR #2407 — Confirm Stylesheet-Only Live Updates (Avenx.js)

Avenx.js is a frontend framework with a local development server that watches for changes and live-reloads the application.

**Repository:** [Avenx-JS/avenx-js](https://github.com/Avenx-JS/avenx-js)  
**Pull Request:** [#2407](https://github.com/Avenx-JS/avenx-js/pull/2407)  
**Status:** Merged (December 14, 2026)  
**Role:** Contributor (Author)

## Overview
This contribution improved the development experience in `avenx serve` by applying stylesheet-only rebuilds without reloading the page. A brief “Styles updated” notice confirms the change while preserving the current route, application state, scroll position, and focus.

## Problem
Previously, a CSS-only rebuild caused a full page reload. That interrupted the current development session, even though JavaScript and application state had not changed.

## What I Implemented
- Detect stylesheet-only updates and replace the existing `bundle.css` in place.
- Show an accessible, short-lived “Styles updated” status notice after the replacement succeeds.
- Keep full page reload behavior for JavaScript changes or combined JavaScript and CSS changes.
- Preserve the last successful stylesheet and show the build error overlay when a build fails.
- Ensure `--no-live-reload` disables both stylesheet swaps and full page reloads.
- Updated the CLI reference and expanded live-reload client coverage.

## Technical Details
- **Core focus:** Development-server live reload behavior and stylesheet replacement.
- **Files changed:**
  - `bin/commands/serve/liveReload/client.js`
  - `docs/src/content/docs/cli-reference/commands.md`
  - `test/system/checkAccessibility.test.js`
  - `test/unit/serveAssets.test.js`
- **Validation reported in the PR:**
  - Passed: `node test/unit/serveAssets.test.js`
  - Passed: `node test/unit/serveLiveReload.test.js`
  - Passed: `node test/unit/serveBuildWarnings.test.js`
  - `npm test` did not complete successfully; it reported an unrelated missing `[AVX_W84]` diagnostic, fixture symlink `EPERM` errors, and 60-second timeouts. The run was stopped before a final summary.
- **Systems affected:** `avenx serve`, its browser live-reload client, CLI documentation, and tests.

## Impact
CSS-only edits can now be previewed without losing page state or interrupting the current route. JavaScript changes retain the existing full-reload behavior, while failed builds keep the last working stylesheet visible.

## Collaboration Outcome
- Fixed the behavior tracked by [Avenx-JS/avenx-js#2372](https://github.com/Avenx-JS/avenx-js/issues/2372).
- Reviewed and merged by a maintainer.

## Why This Matters
The change makes iterative styling faster and less disruptive without weakening the established reload behavior for application-code changes or masking build failures.