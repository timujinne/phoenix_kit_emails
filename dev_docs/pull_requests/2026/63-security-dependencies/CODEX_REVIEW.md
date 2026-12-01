# Code Review: PR #63 — Update db_connection to 2.10.3 and mdex to 0.15.0 (security advisories)

**Reviewed:** 2026-12-01
**Reviewer:** Codex (GPT-6)
**PR:** https://github.com/BeamLabEU/phoenix_kit_emails/pull/63
**Author:** Tymofii Shapovalov (timujinne)
**Head SHA:** 5acffbff4328cdc20c72f263dd126fa551346f3e
**Status:** Merged

## Summary

The PR updates three Hex lock entries, bringing `db_connection` to 2.10.3,
`mdex` to 0.15.0 and `mdex_native` to 0.3.5. Main had independently adopted
all three entries in `e80f505`. The merge tree matches that commit exactly,
including its other dependency updates.

MDEx 0.15.0 removes the deprecated `~m` sigil. A source
search found no uses in the plugin or in the locked Leaf and PhoenixKit
libraries that depend on MDEx.

## Issues Found

### 1. [BUG - MEDIUM] Export test teardown raced with registry shutdown — FIXED

**File:** `test/phoenix_kit/modules/emails/code_review_integration_test.exs`, registry setup and export tests

One integration test failed after its assertions passed. Its cleanup checked
that the registry existed, then called it while the linked test process was
shutting it down. The fix gives the test module’s supervisor ownership of
the registry when needed. Export tests now undo only registrations they add.

**Confidence:** 100/100

## What Was Done Well

The PR pairs MDEx with a native package satisfying its increased minimum
version and keeps the existing dependency declarations intact.

## Validation

The full PostgreSQL-backed suite passed with 928 tests and 12 doctests.
`mix precommit` passed, including the Hex audit, strict Credo,
Dialyzer with two configured skips, and documentation generation.

## Verdict

Approved with fixes. The merge records the reviewed dependency updates without changing
main’s resolved packages.
