# Run: spec for E02 — Mentors become bookable (#21)

**Date:** 2026-12-18 · **Agent:** Claude Code (Fable 5.2), unattended subagent run · **Requested by:** Jan
**Skill:** `om-auto-write-spec 21 --slug mentors-become-bookable --no-mockups` → `om-spec-writing --autonomous`
**Spec:** [.ai/specs/2026-12-18-mentors-become-bookable.md](../specs/2026-12-18-mentors-become-bookable.md)
**Tracker:** #21 (epic), stories #28, #29, #30, #31 · **Branch:** `spec/mentors-become-bookable` (from `origin/develop` `39239c6`)
**PR:** opened by this run against `develop`; its number is in the release comment on #21 (this file is committed before the PR exists)
**Status:** spec written and reviewed; design-only, no code changed

## Goal

One epic spec for E02, one story per phase (S01 → S02 → S03 → S04), each phase shippable as its own PR, with
functional acceptance criteria and a step-level implementation plan. Booking, payment, Stripe, payouts (E03) and
the text session (E04) are out of scope: prices are stored and shown only.

## Steps

- [x] Step 0 — config (`.ai/agentic.config.json`), tracker descriptor (`.ai/trackers/github.md`), no repo-local
  override for either skill (`.ai/skills/` holds only its README), AGENTS.md and `.ai/lessons.md` read
- [x] Step 1 — three-signal check on #21 (no assignee, no `in-progress`, no claim comment; no open PR referencing
  it), claim applied
- [x] Step 2 — worktree `../claude-sdlc-project-template-ga-wt/spec-mentors-become-bookable`
- [x] Step 3 — spec: skeleton with 14 Open Questions, resolved per the autonomous-defaults rules, then research,
  design, acceptance criteria, implementation plan, review
- [x] Step 4 — commit (spec + this log)
- [ ] Step 5 — mockups: skipped (`--no-mockups`)
- [x] Steps 6–8 — PR, labels, assumptions and summary comments, claim released (recorded on the tracker)

## Decisions

- **Path of the worktree** follows the operator's brief, not the skill's default (`.ai/tmp/om-auto-write-spec/`).
- **PR opened inline** (the skill's documented fallback) instead of through `om-open-pr`: that skill stages with
  `git add -A`, and this run may stage only the two files it created; the repository is also a fork, so every `gh`
  call needs an explicit `--repo`. Outcome is the same PR, labels and comments.
- **Worktree not removed** at the end: the operator's machine policy forbids `git worktree remove`; the path is
  reported instead.
- **One ⚠ default (Q3: USD, whole dollars, 20–300)** keeps the PR a draft. The range comes from a Storybook
  PROPOSAL (`patterns.stories.tsx`, prices form), not from a decision record; it narrows R11 and becomes a protected
  `RULES` value. Rejected: a wide technical range (1–1000) — narrowing later would invalidate stored prices.
- **`PriceSummary` is not reused in E02** although the brief named it: its props are a checkout summary (E03-S01).
- **Share link = profile UUID**, slots are one-off and soft-removed, the public page is read-only until E03, the
  catalogue is filtered in the browser, technologies are free-text tags — all listed with reasons in the spec's
  "Resolved assumptions" table. Rejected alternatives are in "Alternatives considered".
- **Acceptance criteria got their own section** between Phasing and the Implementation Plan (the brief asks for
  functional criteria per phase; the skill's template has no slot for them).

## Review (step 8)

Author's pass over the nine heuristics, then a fresh-context reader given only the spec path (scope cohesion and
internal consistency). Its verdict: no split needed, no E03/E04 scope smuggled, no hard forward dependency between
phases; step and criteria counts match the Phasing table. Seventeen findings, all applied:

- High: AC 4.9 could not live in its own integration file (only `app.test.ts` may stop the database) → failure
  half moved there, recovery to a component test; AC 4.4 and AC 2.5 described actions the UI does not offer →
  reworded (address parameter; disabled option + crafted request); the public read had no declared shape →
  `PublicMentor` added with a pinned key set.
- Medium: real-PostgreSQL concurrency case for the advisory lock (`runCompetitor`); `MENTOR_LIMITS` created where
  its first member appears; rollout note for rows published before Phase 3; AC 3.7 marked as a component check (the
  integration browser has no time-zone setting); `set-role` ends sessions (401 before 403); the "Mentors" landing
  link declared; one status (409) for "no profile yet".
- Low: route parameter named `[profileId]`; the catalogue switch stays usable for switching off; rule tests moved
  to the schema step; Design authority line completed; access test for `/mentor/availability`; tags shown as stored.

## Contradictions and gaps found in the sources

- `AGENTS.md` still opens with "1:1 video mentoring marketplace … intro session → weekly plan on credits" and
  lists video rooms and KYC as domains to come; the brief (D01, N01, N02) superseded that. Not edited here.
- `packages/core/src/config/rules.ts` holds MentorHub proposals (`introMinutes: 30`, hourly-rate pricing,
  `platformFeeTiers` 25/20/15, `serviceFee`) that disagree with R01 and D08. The spec adds DevMentor entries and
  leaves the old ones untouched and unused.
- The header on `/mentor/profile` says "MentorHub"; the design system and Storybook say "DevMentor" (brief Q07).
- Currency: the survey asked in EUR, one interviewee named złoty, the design system and benchmarks use USD; no
  decision record names a currency or a price range.
- Storybook's "edit profile" PROPOSAL puts the catalogue `Switch` inside a form saved later, against the design
  system's own rule (immediate setting → Switch); the spec gives it its own section.
- Issue bodies say the brief is "on branch `docs/lesson-04-discovery`, not yet merged"; it is on `develop`. #28
  points at `.ai/specs/2026-10-18-accounts-and-roles.md`; the file is in `implemented/`.
- The brief's goals (D10) speak of "invited mentors"; D14 made sign-up open — the spec has no invitation step.
- `AGENTS.md` names ownership assertions in `core/http/auth.ts`; the file has none (E01 deferred them to E03).

## Files changed

- `.ai/specs/2026-12-18-mentors-become-bookable.md` (new)
- `.ai/runs/2026-12-18-spec-mentors-become-bookable.md` (new, this file)

## Verification

Design-only. Checked by reading: the product brief, decisions D01–D16 and N01–N02, the backlog, the E01 spec,
`packages/app/src/app/(mentor)/mentor/profile/page.tsx`, the `db` entities, `core` container, `http/` layer and
`rules.ts`, the `ui` components and Storybook sources named in the spec, `BACKWARD_COMPATIBILITY.md`, `SDLC.md`,
`docs/design-system.md`, the integration harness exports. **Not run:** `make check`, integration tests, Storybook,
any browser (no code changed; `--no-mockups`). The Mermaid diagrams and tables were not rendered, only checked
for column counts. Benchmark facts are the repository's notes of 2026-09-04, not re-checked.

## Handoff

1. Jan confirms or changes Q3 (currency and price range), then marks the PR ready.
2. After the spec PR merges: `om-auto-implement-spec .ai/specs/2026-12-18-mentors-become-bookable.md` for Phases
   1–2 (16 steps, below the 20-step engine threshold), then Phases 3–4 as a stacked PR (13 steps).
3. Each phase PR: `risk-high` (migration in 1, 2, 4; first unauthenticated read of user data in 3), `run-integration`,
   second review in Codex.
4. Open for the owner beyond Q3: share link as a UUID (Q2), no moderation (Q11), "MentorHub" header text (Q12).
