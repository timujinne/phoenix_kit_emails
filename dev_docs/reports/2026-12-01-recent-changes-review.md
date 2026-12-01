# Review of the post-0.10.1 changes

**Reviewer:** Mistral Vibe
**Date:** 2026-12-01
**Base:** `4873e17` (the base of the 2026-11-23 follow-up review; `e85ef08` landed its
fixes and `73d3ff8` cut 0.10.1) up to HEAD `77b4273`
**Scope:** `5c3fd2f` + `e80f505` (lock-only "Update dependencies" / "Lib upgrades"),
`d6ab139` (CSP inline-handler fix), `5e68844` + `5acffbf` + `13ba783` (PR #63, lock-only
security updates), `77b4273` (export test registry teardown fix + the PR #63 review doc)

## What was verified clean

- **PR #63 and the other lock-only commits.** `mix.lock` delta since `4873e17`:
  `phoenix_kit` 3.7.0 → 3.10.0, `ecto` 3.14.3 → 3.15.0, `ecto_sql` 3.14.0 → 3.15.0,
  `db_connection` 2.10.2 → 2.10.3, `mdex` 0.14.7 → 0.15.0 (+`mdex_native` 0.3.2 → 0.3.5),
  `ex_aws` 2.7.0 → 2.8.3, `ex_aws_s3` 2.5.9 → 2.6.1, `phoenix_kit_templates` 0.2.5 → 0.2.6,
  plus transitive bumps (eqrcode, etcher, fresco, h2, hackney, leaf, wax_, webtransport).
  Every pin in `mix.exs` still holds: the core pin `>= 3.5.0 and < 4.0.0` admits 3.10.0,
  core's own `mdex ~> 0.13` admits 0.15.0, and `db_connection` is only transitive
  (ecto_sql/postgrex). `mix hex.audit` (part of the gate) reports no advisories.
  PR #63 carries a `CODEX_REVIEW.md`; the merge tree matches `e80f505`'s resolution.
- **`d6ab139` (CSP inline handlers).** The changelog's "seven inline event handlers"
  matches the diff exactly: 3 filter dropdowns in `emails.html.heex`, 2 in
  `blocklist.html.heex`, 2 wrappers in `queue.html.heex`. The replacement patterns are
  correct against locked core 3.10.0: `data-pk-blur` is the same attribute core's own
  templates put on the dropdown `<ul>` (`phoenix_kit_web/live/activity/index.html.heex`),
  and the delegated listener exists in `phoenix_kit.js` (`pkClosest(e.target,
  "[data-pk-blur]")` → `active.blur()`). The queue wrappers' `phx-click={%Phoenix.LiveView.JS{}}`
  is the right mechanism: LiveView resolves a click to the closest `phx-click`, so the
  wrapper swallows the click before the row's `view_details` (verified in context at
  `queue.html.heex` — checkbox and Retry button keep their own, closer, bindings).
  A repo-wide grep over `lib/` finds zero remaining inline event handlers and zero
  `javascript:` URLs; `<script>`/`<style>` appear only in `templates.ex` (email bodies,
  correctly exempt — a message is not a page) and inside a moduledoc of the export mix
  task (blanked by the test's heredoc rule). `test/csp_inline_tags_test.exs` passes
  (5 tests) and its exemption lists point at files that exist and still contain the
  tags they exempt. The AGENTS.md CSP section is accurate: `PhoenixKitWeb.CSP` exists in
  locked 3.10.0, and the feature-detect is still needed because the floor is 3.5.0.
- **`77b4273` (export test registry teardown).** The `ModuleRegistry` calls match core
  3.10.0's API (`start_link/1` with default opts, `register/1`, `unregister/1`,
  `all_modules/0`). `start_supervised!/1` in `setup_all` is valid on Elixir 1.19 and
  keeps the registry alive across each test's `on_exit`; the describe-level
  register/unregister with `on_exit` only undoes what it adds, and the module is
  `async: false`, so there is no cross-test race. The file passes standalone
  (15 tests, 0 failures).
- **Dropdowns without `data-pk-blur` are pre-existing, not a regression.** The date-range
  form and the two legend popovers in `emails.html.heex` and the export menu in
  `metrics.html.heex` never had an inline blur handler; daisyUI closes them on focus
  loss exactly as before `d6ab139`. No change needed.

## Findings

### 1. [OBSERVATION — FIXED] The Unreleased changelog skipped the lock-only changes

**File:** `CHANGELOG.md`

The repo convention (the 0.10.1 entry; finding #5 of the 2026-11-23 follow-up review) is
that `mix.lock` moves are documented in the Unreleased section. PR #63's security
advisories (`db_connection` 2.10.3, EEF-CVE-2026-133555; `mdex` 0.15.0 /
`mdex_native` 0.3.5) and the `phoenix_kit` 3.7.0 → 3.10.0 resolution (with `ecto` 3.15.0
et al.) landed without any entry. Added `### Changed` (lockfile resolution, pin
unchanged) and `### Security` (the two advisories) under Unreleased.

### 2. [OBSERVATION] `data-pk-blur` needs core ≥ 3.10; the floor stays 3.5.0

The locked core has the listener, but a host on core 3.9.0 or older gets the documented
degradation (filter still applies, dropdown stays open until a click elsewhere). Raising
the floor is a release decision for the maintainer — left alone.

## Gate

- `MIX_ENV=test mix test`: **928 tests + 12 doctests, 0 failures** (PostgreSQL-backed).
- `mix precommit`: green — `compile --force --warnings-as-errors`,
  `deps.unlock --check-unused`, `mix hex.audit` (no advisories), `format
  --check-formatted`, `credo --strict` (no issues), dialyzer (passed with the 2
  configured skips in `.dialyzer_ignore.exs`), `docs --warnings-as-errors`.
