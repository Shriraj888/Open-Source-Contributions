# PR #828 — Redact URL Fragments in Log Messages (Apogee)

Apogee is a private AI summarizer for content you read, available as a browser extension.

**Repository:** [darshi1337/apogee](https://github.com/darshi1337/apogee)  
**Pull Request:** [#828](https://github.com/darshi1337/apogee/pull/828)  
**Status:** Merged (December 17, 2026)  
**Role:** Contributor (Author)

## Overview
This contribution updated Apogee's log sanitization so URL fragments are redacted alongside query parameters. Fragments can contain OAuth access tokens, authorization codes, route state, or other sensitive values, so removing them from diagnostic messages reduces the chance of exposing secrets in logs.

## Problem
The log sanitizer already redacted URL query strings, but URL fragments were left intact. That meant sensitive values such as `#access_token=...` or `#code=...` could still appear in logged messages.

## What I Implemented
- Redacted the portion of a URL beginning at `#` as `#[redacted-fragment]`.
- Added tests covering an access token and state in a fragment, an authorization code, and a benign section anchor.
- Kept the change within existing log sanitization and test code; it adds no network calls or extension permissions.

## Technical Details
- **Core focus:** Sensitive-data redaction in diagnostic logs.
- **Files changed:**
  - `apogee-extension/lib/util/log.js`
  - `apogee-extension/tests/util/log.test.js`
- **Validation reported in the PR:**
  - Passed: 12 focused log tests.
  - `npm test` did not complete successfully: dependency installation hit an npm internal error and left `linkedom` missing for extractor tests; `i18n.test.js` also failed because `createCancelControl` was not found.
  - Formatting, lint, build, consistency checks, and manual browser-extension testing were not reported as completed.
- **Systems affected:** Log message sanitization and its unit tests.

## Impact
URL fragments are now masked in log messages, matching the existing query-redaction policy. This helps keep tokens, authorization codes, and route-specific data out of diagnostics while preserving the URL's host and path for troubleshooting.

## Related Issue
- Closes [darshi1337/apogee#805](https://github.com/darshi1337/apogee/issues/805).

## Why This Matters
Logs are useful for diagnosing failures, but they should not unnecessarily retain authentication material. Extending the existing sanitizer to cover URL fragments closes a privacy gap with a small, focused change and regression tests.