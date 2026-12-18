# PR #2449 — Add Accessible Focus Management and Route Announcements (Avenx.js)

Avenx.js is a frontend framework with a client-side router for building web applications.

**Repository:** [Avenx-JS/avenx-js](https://github.com/Avenx-JS/avenx-js)  
**Pull Request:** [#2449](https://github.com/Avenx-JS/avenx-js/pull/2449)  
**Status:** Merged (December 17, 2026)  
**Role:** Contributor (Author)

## Overview
This contribution made client-side route changes more accessible by moving focus to the newly rendered page and announcing the resolved page title to screen readers. Both behaviors are enabled by default and can be customized or disabled by the application.

## Problem
When a single-page application changes routes without a full page load, keyboard and screen-reader users may not be informed that new content has appeared or where they are in the page. A router needs to manage focus and announce route changes without disrupting scroll restoration or repeatedly announcing the current page.

## What I Implemented
- Move focus to the new page container after navigation, or to an element marked `data-ax-focus`.
- Add `tabindex="-1"` when the selected focus target has no `tabindex`, and focus it with `preventScroll` so restored scroll position is preserved.
- Announce the resolved document title through a persistent polite live region by default.
- Add `focus: 'none'` and `announce: false` options for applications that manage focus or announcements themselves, alongside fine-grained `a11y` options.
- Skip focus movement and announcements on same-route navigation; do not move focus on the initial page load.
- Document the router accessibility behavior and add regression coverage.

## Technical Details
- **Core focus:** Router accessibility, keyboard focus management, and screen-reader announcements.
- **Key files changed:**
  - `lib/core/runtime/AvenxRouter.js`
  - `lib/core/runtime/navigation/A11yManager.js`
  - `docs/src/content/docs/api-reference/router-guard.md`
  - `docs/src/content/docs/core-concepts/routing.md`
  - `test/unit/routerA11y.test.js`
- **Validation reported in the PR:**
  - Passed: `node test/run-tests.js test/unit/routerA11y.test.js`
  - Passed: `node test/run-tests.js test/unit/routerCollaborators.test.js`
  - Passed: Prettier checks on changed source, test, and documentation files
  - Passed: `git diff --check`
  - `npm test` did not complete and produced no final summary.
  - `npm run lint`, `npm run test:plugins`, `npm run test:docs`, and `npm run test:snapshots` were blocked by existing compiler errors; the PR also noted an existing undeclared `#reservedPage` field affecting a scroll-restoration test.
- **Systems affected:** Router navigation, route accessibility behavior, router documentation, and unit tests.

## Impact
Keyboard users are moved to the new page after client-side navigation, while screen-reader users hear the resolved route title. Applications can opt out or choose a focus target, and focus management preserves scroll restoration and avoids redundant updates for same-route navigation.

## Contribution Outcome
- Fixed the accessibility issue tracked by [Avenx-JS/avenx-js#2373](https://github.com/Avenx-JS/avenx-js/issues/2373).
- Reviewed and merged by a maintainer.

## Why This Matters
Client-side navigation should provide the orientation cues that full page loads normally provide. This change adds those cues without taking focus control away from applications that need custom behavior.