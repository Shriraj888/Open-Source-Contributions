# PR #267 — Bound Session-End Deduplication (Bash Fighter)

Bash Fighter is an open-source browser platform fighter for free-for-all matches of up to 20 players.

**Repository:** [Bash-Entertainment/bash-fighter](https://github.com/Bash-Entertainment/bash-fighter)  
**Pull Request:** [#267](https://github.com/Bash-Entertainment/bash-fighter/pull/267)  
**Status:** Merged (December 20, 2026)  
**Role:** Contributor (Author)

## Overview
This contribution extracted session-end deduplication into a small server module and replaced full-set clearing with oldest-first eviction. The set stays within its 4,000-key limit while retaining recent keys, preventing recently completed sessions from being logged twice when the limit is reached.

## Problem
When the deduplication set exceeded its limit, the server cleared every key. A recent session could then be seen as new and logged twice. Duplicate keys should also remain no-ops rather than triggering eviction.

## What I Implemented
- Added `rememberSessionEnd` to keep the key set capped, evicting the oldest inserted key when needed.
- Preserved existing keys and avoided eviction when the key is already present.
- Updated the server to use the helper before recording session-end logs and stats.
- Added focused tests for oldest-key eviction and duplicate-key handling.

## Technical Details
- **Files changed:**
  - `server/src/index.ts`
  - `server/src/session-end-dedup.ts`
  - `server/test/session-end-dedup.test.ts`
- **Validation reported in the PR:**
  - Passed: `npm run typecheck`
  - Passed: `npm run lint` (4 warnings in unrelated files)
  - Passed: `node scripts/run-tests.mjs server/test/session-end-dedup.test.ts` (2 tests)
  - `npm test` stalled and was stopped.
  - `npm run test:server` failed because test servers did not start.
- **Systems affected:** Server-side session-end deduplication, logging, and stats recording.

## Impact
The deduplication set remains bounded without discarding all recent history at once. This reduces duplicate session-end records while keeping memory use controlled.

## Contribution Outcome
- Closes [Bash-Entertainment/bash-fighter#239](https://github.com/Bash-Entertainment/bash-fighter/issues/239).
- Merged into `main`.