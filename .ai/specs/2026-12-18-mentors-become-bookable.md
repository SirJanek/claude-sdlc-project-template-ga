# Spec: Mentors become bookable — profile, prices and slots, public mentor page, opt-in catalogue (E02)

**Issue:** #21 (epic) · stories #28 (E02-S01), #29 (E02-S02), #30 (E02-S03), #31 (E02-S04)
**Design authority:** `.ai/specs/product-brief.md` — R01, R03, R07, R08, R09, R11, R15, D01, D05, D06, D08, D10, D11, D14, N01, N02
**Builds on:** `.ai/specs/implemented/2026-10-18-accounts-and-roles.md` (E01: passwordless sign-in, open mentor sign-up, `pageAccess`)
**Status:** draft — written by `om-auto-write-spec` (autonomous defaults, listed right after the TLDR); one default
needs Jan's confirmation before merge (Q3, currency and price range)

## 📝 TLDR

Today a mentor can sign up and lands on a placeholder page (`/mentor/profile`, "Coming next"); a mentee has
nothing to open — no mentor page, no price, no slot, no catalogue. **Proposed (future behaviour):** a mentor
publishes a profile with a link to public work and no scores, sets a price for 25- and 50-minute sessions,
publishes slots, shares a link to a public page and may join a catalogue; a mentee who follows the link or searches
the catalogue sees public work, price and earliest start before writing anything. Every later story (booking,
payment, session, measures) needs a mentor who can be found and a slot that can be picked. Booking, payment and
payouts stay in E03, the text session in E04: **prices are stored and shown, nothing is charged.**

## Resolved assumptions (autonomous defaults)

Written in `--autonomous` mode: nobody answered the gate, so each question took the most reversible answer with
the smallest scope. Change any of them before merge by editing this spec or replying on the PR.

| # | Question | Applied default | Why | Confirm? |
|---|---|---|---|---|
| Q1 | One epic spec or four specs? | One spec, four phases, one PR each | the run's brief asks for it; E01 precedent; the stories share one data model | reversible |
| Q2 | Address of the share link? | `/mentors/{profileId}` — the profile's UUID; no handle | no uniqueness, reserved-word or rename rules; a handle can be added later with this route kept | reversible |
| Q3 | Currency and price range? | USD, whole dollars, 20–300 per length; a length may have no price | the only source is the design-system PROPOSAL; narrow-then-widen invalidates no stored price; it narrows R11 and becomes a protected `RULES` value | **⚠ NEEDS HUMAN CONFIRMATION** |
| Q4 | What is a slot? | A one-off start with a length of 25 or 50; publishing creates it; no drafts, no recurrence; future only, no overlap, at most 200 upcoming | least machinery; rules can generate such rows later; no evidence on mentor hours (Q06) | reversible |
| Q5 | Removing a slot | Soft removal (`removed_at`), hidden everywhere | a deleted row would erase "this mentor published slots" (D10) | reversible |
| Q6 | Profile fields; unpublish? | Name, headline, `https` link, optional about; no photo; first save publishes; unpublish exists; no draft | #28 and R08 name these; a person must be able to take personal data down | reversible |
| Q7 | Public page before E03 | Read-only times, no booking control, no placeholder | booking is E03; a control that leads nowhere is worse than none | reversible |
| Q8 | Time zones | Stored in UTC; shown in the viewer's browser zone, zone named; no mentor zone setting | no new field; correct for a mentor and a mentee in different zones | reversible |
| Q9 | Technologies | Free-text tags, lower-cased, at most 8, entered in Phase 4; filtered in the browser over ≤ 100 mentors | no curated list to own; no chips or combobox component exists; the catalogue is the first consumer | reversible (free text later needs cleanup to curate) |
| Q10 | Who is in the catalogue, in what order? | Opted in + published + role mentor; without slots still listed with "No slots yet"; by earliest start, then name | R09 asks only for the mentor's choice; `MentorCard` already has the state | reversible |
| Q11 | Moderation? | None; `make set-role … ROLE=mentee` takes a page down | D14 accepts open sign-up and names this as its revisit trigger; no admin screens before E05 | reversible |
| Q12 | "MentorHub" vs "DevMentor" in the header | Not renamed here | brief Q07 is open and owned by Jan; one string, one later change | reversible |
| Q13 | Record link vs catalogue (D08)? | Not in E02; both lead to the same page | commission belongs to E03 (#39), which can add the marker to the catalogue link | reversible |
| Q14 | Domain events for measures? | None | E05 counts from rows, as E01 decided for A07; `EventMap` is a protected contract | reversible |

## 📝 Problem Statement

- A developer with a deadline cannot find someone who has done the exact thing: in 14 days 23 of 109 help threads
  (21%) on a developer Discord got no human reply (`product-brief.md` › Problems, `[DATA]`).
- Developers choose a person by public work: every developer interviewed and 41 of 54 survey respondents; ratings
  were the least chosen signal, 12 of 54 (#28; brief › Product). Three mentor-side interviews reject ratings (N02).
- The freelancer wants the price before writing anything (R03, D11); mentors want to send their own link rather
  than sit in a list next to strangers, and two asked for exactly that door (D06).
- In the code: `/mentor/profile` is a placeholder that says the profile "arrives with the next release (E02-S01)";
  there is no `mentors` or `availability` concept in `db`, `core` or `app`; `packages/ui` already holds
  `MentorCard`, `SlotList` and the E02 screen stories, all marked PROPOSAL because no spec existed.
- Untested beliefs this spec does **not** settle: mentors publish slots at all (A02), soon enough to matter (A03),
  and a share link brings mentees (A04). The spec makes them countable (rows per mentor), it does not prove them.

## 📝 Proposed Solution

One epic spec, **one story = one phase = one PR**, in the order S01 → S02 → S03 → S04. Two new concepts follow
the repository's concept convention: `mentors` (profile, public page, catalogue) and `availability` (slots).

### Flows

1. **Profile (Phase 1).** A signed-in mentor opens `/mentor/profile`, enters name, headline, a link to public work
   and optionally an "about" text, and presses "Publish profile". The page then shows "Your public profile" — what
   a visitor will see — with no score of any kind. "Unpublish profile" takes it down again.
2. **Prices and slots (Phase 2).** On `/mentor/availability` the mentor sets a whole-dollar price for 25 and/or 50
   minutes, then publishes slots: a start time and a length of 25 or 50 minutes. A slot needs a price for its
   length. The profile preview shows the price line and the earliest start.
3. **Public mentor page (Phase 3).** The mentor copies "Your link" (`/mentors/{profileId}`). Anyone — signed in or
   not — opens it and sees name, headline, public work, price per length, earliest start and the upcoming slots.
   No slots → "No times available right now". No booking control exists yet (E03 adds it).
4. **Catalogue (Phase 4).** The mentor adds technologies and switches "List me in the catalogue" on. `/mentors`
   lists opted-in mentors as `MentorCard` rows with a technology filter; each row leads to the public page.
   Switching off removes the row; the share link keeps working.

### Alternatives considered

- **Four specs, one per story.** Rejected: the stories share one data model and one public read path; four
  documents would restate it four times. E01 set the precedent (one epic spec, four phases, one PR each).
- **Recurring weekly availability (Cal.com-style rules).** Rejected for now: a rule engine, exceptions and a
  generator, with no evidence on how many hours mentors give (Q06, A03). One-off slots can be generated from rules
  later without changing the slot table.
- **Mentor-chosen handle in the link (`/m/marta`).** Deferred: uniqueness, reserved words and a rename policy are
  a contract of their own. A handle can be added later with the id route kept as a redirect.
- **Server-side catalogue search with pagination.** Deferred: the first release has at most the invited mentors
  (50 names on the list, A02); filtering 100 rows in the browser matches the design system's list pattern.
- **Prices in their own table.** Rejected: two nullable columns on the profile cover R11; E03 snapshots the price
  on the booking, which is where history matters.

## 📝 Research — what market leaders do (and what we skip)

Benchmark facts are the repository's notes of 2026-09-04 (`research/2026-09-04-benchmark-*.md`), not re-checked
in this run; the Cal.com remarks are general knowledge of the open-source project, not a fresh check.

| Leader | What it gets right | What we take / skip |
|---|---|---|
| Topmate | one expert, one link, own price; commission by channel | take: the link is the base door (D06); skip: service menus, any profession |
| ADPList | booking in minutes; session count as a non-rating trust signal | skip the counter: N02 allows public work only, and there are no sessions yet |
| Codementor | price on every card | take: price always on the row (R03); skip: the 5.0 on every card (N02) |
| Preply | 25/50-minute lengths, slots shown in the visitor's time zone | take both; skip calendar grid (design system: a list, no calendar) |
| Cal.com (open source) | availability rules, buffers, time-zone handling, slugs | take: store UTC, show in the viewer's zone, name the zone; skip rules, buffers, slugs |

## 📝 Architecture

```mermaid
flowchart TD
    mp["(mentor) pages — /mentor/profile (changed), /mentor/availability (new)"]
    pp["public pages — /mentors/[profileId] (new, Phase 3), /mentors (new, Phase 4)"]
    api["app/api/mentors/*, app/api/availability/* — new routes (apiHandler)"]
    prof["core/services/mentors: MentorProfileService (new)"]
    dir["core/services/mentors: MentorDirectoryService (new, public reads)"]
    av["core/services/availability: AvailabilityService (new)"]
    auth["core/http: requireSession, requireRole, pageAccess (existing, unchanged)"]
    ui["ui: MentorCard, SlotList, FormField, FilterBar, RowAction… (existing) + MentorProfile (new)"]
    db["db: mentor_profiles (new), availability_slots (new), users.name (existing)"]
    e03["E03 booking and payment (planned) — reads slots and prices"]
    mp --> api
    pp --> dir
    pp --> api
    api --> auth
    api --> prof
    api --> av
    api --> dir
    prof --> db
    av --> db
    dir --> db
    mp --> ui
    pp --> ui
    e03 -.-> av
```

Takeaway: nothing existing changes shape. Auth, sessions and `pageAccess` are consumed as they are; the new code
is three services, two tables and four pages. The one cross-cutting rule is the **public read boundary**:
`MentorDirectoryService` is the only code that returns mentor data to an unauthenticated caller, and it builds
its result field by field (never an entity spread), so an e-mail address or a user id cannot leak by accident.

- **`MentorProfileService`** (request-scoped): `getOwn(userId)`, `publish(userId, input)` (upserts the profile and
  writes `users.name` in one transaction), `unpublish(userId)`, `setPrices(userId, input)` (Phase 2),
  `setListing(userId, listed)` (Phase 4). Throws `AppError`s only.
- **`AvailabilityService`**: `listOwn(userId, now)`, `publish(userId, input, now)`, `remove(userId, slotId, now)`.
  `publish` runs in one transaction under a transaction-level advisory lock keyed by the profile id (the pattern
  `AuthService.requestEmailLink` uses, bound parameter), so two concurrent requests cannot create overlapping slots
  or pass the cap.
- **`MentorDirectoryService`**: `publicProfile(profileId, now)` (Phase 3), `catalogue(now)` (Phase 4). A mentor is
  publicly visible only when `published_at` is set **and** `users.role = 'mentor'` — so `make set-role EMAIL=…
  ROLE=mentee` takes a page down without any new admin screen (D14's "unknown mentors" risk).
- **Ownership by query, not by helper.** Every write is scoped by `session.userId` in the service
  (`findOne({ id, profile: { user: userId } })` → `NotFoundError`); another mentor's slot answers 404, not 403.
  The generic ownership helper E01 deferred to E03-S01 is still not needed.
- **Authorisation.** Mentor routes: `requireRole(await requireSession(request), 'mentor')` — a mentee and the
  local dev admin (role `admin`) get 403. Public reads (`GET /api/mentors`, the two public pages) take no session.
- **No new event, port, env variable or dependency.** E05 counts from rows (`mentor_profiles.published_at`,
  `availability_slots.created_at`); the `EventMap` contract (BACKWARD_COMPATIBILITY §3) is untouched.
- **Public pages render on the server** (`/mentors/[profileId]`): the price and earliest start are in the first
  HTML (R03, link previews, no JavaScript needed). The read goes through `publicMentorPage()` in `core/http`, which
  never throws — `found | missing | unavailable` — like `pageAccess` (lesson 2026-10-18: a server component that
  awaits a failing DB call answers 500 in `next dev`). The catalogue is a client page on `apiCall`, because the
  design system's list pattern has loading, error and filter states.
- **Formatting lives in `ui`** (`components/mentors/format.ts`): `formatUsd(cents)` → `$45`, `priceLabel(...)` →
  `$45 / 25 min · $80 / 50 min`, `formatStart(iso, timeZone)` → `Tue 27 Oct, 18:00` (design-system formats).

## 📝 Data Model

**`mentor_profiles` (new, Phase 1; additive columns in Phases 2 and 4):**

| Column | Type | Phase | Notes |
|---|---|---|---|
| `id`, `created_at`, `updated_at` | base properties | 1 | UUID; **the public id in the share link** (not `users.id`) |
| `user_id` | `uuid not null unique`, FK `users(id) on delete cascade` | 1 | one profile per account |
| `headline` | `varchar(160) not null` | 1 | "what you have done, in one line" (R08's plain description) |
| `public_work_url` | `varchar(2048) not null` | 1 | `https:` only (R08) |
| `about` | `varchar(2000) null` | 1 | plain text, rendered as text |
| `published_at` | `timestamptz null` | 1 | null = not public |
| `price_25_cents`, `price_50_cents` | `int null`, check `> 0` | 2 | USD cents; null = that length is not offered (R11) |
| `technologies` | `text[] not null default '{}'` | 4 | normalised tags, at most 8 |
| `listed_at` | `timestamptz null` | 4 | null = not in the catalogue (R09) |

The mentor's name stays on `users.name` (nullable since E01, "the mentor gives it in profile setup").

**`availability_slots` (new, Phase 2):**

| Column | Type | Notes |
|---|---|---|
| `id`, `created_at`, `updated_at` | base properties | UUID |
| `mentor_profile_id` | `uuid not null`, FK `mentor_profiles(id) on delete cascade` | index `(mentor_profile_id, starts_at)` |
| `starts_at` | `timestamptz not null` | whole minute, stored in UTC |
| `minutes` | `smallint not null`, check `in (25, 50)` | R01; values from `SLOT_MINUTES` exported by `db` |
| `removed_at` | `timestamptz null` | soft removal — the row stays for the D10 measure "mentors publishing slots" |

Entities: `MentorProfile` (`db/src/entities/mentors/mentor-profile.entity.ts`), `AvailabilitySlot`
(`db/src/entities/availability/availability-slot.entity.ts`), registered in `entities/index.ts`. Three additive
migrations (one per phase 1, 2, 4), each reversible and rehearsed up → down → up with rows.

Sensitive data: name, headline, link and "about" are personal data the mentor publishes on purpose and can take
down (unpublish). E-mail, `users.id`, role and timestamps other than slot starts never leave through a public
read. No payout, bank or card field anywhere (R07, D11). Retention: profile and slot rows live as long as the
account (`on delete cascade`); terms and data processing still have no owner (brief Q05 — before release).

```mermaid
flowchart LR
    classDef newEntity fill:#2f6feb,color:#fff,stroke:#1b4fb0
    classDef existingEntity fill:#e5e7eb,color:#111,stroke:#9ca3af
    entity_1["mentor_profiles (new)"]:::newEntity
    entity_2["availability_slots (new)"]:::newEntity
    entity_3["users (existing: name, role)"]:::existingEntity
    entity_1 -->|"1-1 user_id"| entity_3
    entity_2 -->|"n-1 mentor_profile_id"| entity_1
```

## 📝 API Contracts

All routes are built with `apiHandler` (singleton and custom resources, not plain CRUD), bodies parsed by Zod
schemas in `core/validators/mentors/` and `core/validators/availability/`, standard envelope, CSRF header on
writes. "Mentor" = `requireRole(await requireSession(request), 'mentor')`: 401 without a session, 403 otherwise.

| Phase | Route | Who | In | Out |
|---|---|---|---|---|
| 1 | `GET /api/mentors/profile` | mentor | — | `200 { accountName, profile: OwnProfile \| null }` |
| 1 | `PUT /api/mentors/profile` | mentor | `{ name, headline, publicWorkUrl, about?, technologies? }` (`technologies` from Phase 4) | `200 { profile }`, sets `published_at` when null; `422` with `fieldErrors` |
| 1 | `POST /api/mentors/profile/unpublish` | mentor | — | `200 { profile }` with `publishedAt: null`; `409` without a profile |
| 2 | `PUT /api/mentors/profile/prices` | mentor | `{ price25Cents: int \| null, price50Cents: int \| null }` | `200 { profile }`; `422` out of range or not whole dollars; `409` clearing a price that upcoming slots use; `409` without a profile |
| 2 | `GET /api/availability/slots` | mentor | — | `200 { slots: [{ id, startsAt, minutes }] }` — own, upcoming, not removed, ascending |
| 2 | `POST /api/availability/slots` | mentor | `{ startsAt: ISO 8601 with offset, minutes: 25 \| 50 }` | `200 { slot }`; `422` other length, past start, seconds not zero, **no price for that length** (`fieldErrors.minutes`); `409` overlap, cap reached or no profile |
| 2 | `DELETE /api/availability/slots/{id}` | mentor | — | `200 { removed: true }`; `404` unknown, not own, already removed or already started |
| 4 | `PUT /api/mentors/profile/listing` | mentor | `{ listed: boolean }` | `200 { profile }`; `409` when `listed: true` and the profile is not published; `listed: false` is always accepted |
| 4 | `GET /api/mentors` | public | — | `200 { mentors: CatalogueMentor[], total }` — at most 100, ordered by earliest start (nulls last), then name |

`OwnProfile`: `{ id, name, headline, publicWorkUrl, about, publishedAt }` + `price25Cents, price50Cents,
earliestStartAt` (Phase 2) + `technologies, listed` (Phase 4). `CatalogueMentor`: `{ id, name, headline,
technologies, publicWorkUrl, price25Cents, price50Cents, earliestStartAt }`. `PublicMentor` (the public page's
read, Phase 3): `{ id, name, headline, about, publicWorkUrl, price25Cents, price50Cents, earliestStartAt, slots:
[{ id, startsAt, minutes }] }` — the slot id is exposed on purpose (a UUID; E03 books by it). Both public shapes
have **exactly these keys**; a test pins each key set so a rating, an e-mail or a user id cannot be added
unnoticed (N02).

Validation and limits:

- `name` 1–120 characters after trim; `headline` 1–160; `about` ≤ 2000; `publicWorkUrl` a parseable URL with
  protocol `https:` and ≤ 2048 characters (`javascript:`, `data:`, `http:` refused).
- Prices: whole dollars (cents divisible by 100) within `RULES.sessionPriceUsd` (`min: 20`, `max: 300`); lengths
  from `RULES.sessionLengthsMinutes` (`[25, 50]`, sourced from `db`'s `SLOT_MINUTES`). Both are **business
  parameters adopted by this spec** (BACKWARD_COMPATIBILITY §4); the older MentorHub entries in `RULES`
  (`introMinutes`, `platformFeeTiers`, `serviceFee`…) are neither used nor changed here.
- Slots: start strictly after `now`; no overlap with the mentor's other not-removed slots
  (`[startsAt, startsAt + minutes)`); at most `MENTOR_LIMITS.maxUpcomingSlots` (200) upcoming slots per mentor.
- Technologies: at most 8; each trimmed, lower-cased, inner spaces → `-`, 1–30 characters of `a-z 0-9 + # . -`,
  duplicates dropped (`typescript`, `react`, `c#`, `node.js`, `ai-agents`).
- `MENTOR_LIMITS` (new, next to `AUTH_LIMITS`): technical limits with a reason each — `maxUpcomingSlots: 200`
  (open sign-up: bound what one account can create; added in Phase 2), `maxTechnologies: 8` and
  `catalogueSize: 100` (one unpaginated response; both added in Phase 4). Field lengths are schema constants.

Pages (no JSON): `/mentors/[profileId]` — public; `404` with the "does not exist" page for a malformed id, an
unknown id, an unpublished profile or an account that is no longer a mentor (one answer, no enumeration);
`/mentors` — public.

## 📝 UI/UX

Product UI text in English (British spelling in copy), built from `@mentorhub/ui`, semantic tokens only
(`lint:tokens`). Read `docs/design-system.md` first; the stories named below are the visual reference and lose
their PROPOSAL mark in the phase that implements them (`packages/ui/src/docs/screens/e02.mdx`).

**Components reused (existing):**

| Component | Where in E02 | Story to follow |
|---|---|---|
| `FormField`, `Input`, `Textarea`, `Button`, `Alert` | profile form, prices form, slot form | Epics/E02 › "Mentor · edit profile", Patterns › "Form · …" (all six API states) |
| `RadioGroup` | slot length: exactly two options, 25 and 50 | design system: 2–7 options |
| `RowAction` | "Remove slot" on each published slot row | Design system › RowAction |
| `Switch` + `Label` | "List me in the catalogue" — applied at once, in its **own** section, not inside the saved form | design system: immediate setting → Switch |
| `MentorCard` (`href`, full variant) | catalogue rows; "No slots yet" badge when there is no earliest start | Patterns › "List with filters · …" |
| `FilterBar`, `FilterChip`, `resultCount`, `Select` | catalogue technology filter and "N mentors" status line | Patterns › "List with filters · active filter" |
| `SlotList` | public page — with a new `readOnly` variant (below) | Patterns › "Detail view · mentor profile" |
| `Skeleton`, `ErrorState`, `EmptyState` | catalogue loading / error / empty / no results; public page missing / unavailable | Epics/E02 › "Mentee · catalogue — …", "mentor page — not found" |
| `SessionMenu`, `ExistingAccountNotice` | mentor header; the one-time notice on `/mentor/profile` stays | E01 |

**Not reused: `PriceSummary`.** Its contract is the checkout summary (`when`, `total`, `freeCancellationUntil`,
the 12-hour rule — E03-S01); E02 has no chosen slot and no payment. Prices appear through `MentorCard.priceLabel`,
the profile's price line and the slot rows.

**New in `packages/ui` (each with a story):**

- `MentorProfile` (`components/mentors/MentorProfile.tsx`, Phase 1) — the Patterns › Detail view made a component:
  `h1` name, headline, "about", public-work link (label = host and path, `rel="noopener noreferrer nofollow ugc"`),
  and from Phase 2 the line "Price: … · Earliest start: …". Two consumers: the mentor's preview and the public page.
- `SlotList readOnly` (Phase 3, additive prop) — the same day-grouped rows as a plain list without radio inputs.
  A radio group that leads nowhere would be a control without a reason; E03 switches the page to the selectable form.
- `components/mentors/format.ts` (Phase 2) — the three formatters named under Architecture.

**Screens:**

- **`/mentor/profile`** (changed, Phase 1). Form "Your profile": Name (required), Headline (required, hint "What
  you have done, in one line."), Link to public work (required, hint "Repository, talk or article. Shown instead of
  ratings."), About (optional). Main button "Publish profile", after the first publish "Save changes". Validation
  on blur and on submit, focus on the first error, values kept, double submit blocked. Below: "Your public profile"
  (`MentorProfile`) or, when unpublished, the notice "Your profile is not public." Secondary action "Unpublish
  profile" (reversible, no confirm dialog). Phase 3 adds "Your link" with the address and "Copy link" (after the
  click a `role="status"` line "Link copied"). Phase 4 adds the Technologies field (hint "Up to 8, comma-separated,
  for example typescript, react") and the "Catalogue" section with the switch; unpublished and off → the switch
  cannot be turned on and says "Publish your profile to join the catalogue."; unpublished and on → it stays
  usable for switching off and says "Listed — your row returns when you publish."
- **`/mentor/availability`** (new, Phase 2), title "Prices and slots". Section "Set your prices": two fields
  (hint "Whole USD, between 20 and 300. Leave empty if you do not offer this length."), button "Save prices".
  Section "Publish a slot": Start (`Input type="datetime-local"`, the mentor's local time; hint names the browser's
  time zone), Length (`RadioGroup` 25 min / 50 min; an option without a price is disabled with the reason "Set a
  price for 50-minute sessions first"), button "Publish slot". Section "Published slots": rows grouped by day —
  time, length, price, "Remove slot"; empty → `EmptyState` "No slots yet". A mentor header with "Profile" and
  "Prices and slots" (flat links, design-system R02.6) appears on both mentor pages.
- **`/mentors/[profileId]`** (new, Phase 3, public). Left: `MentorProfile` with the price line and earliest start.
  Right: "Upcoming times" (`SlotList readOnly`) or "No times available right now." Order in the document: name,
  headline, price, earliest start, then everything else — **before any form control** (R03). No booking button,
  no "coming soon" control. Missing → `EmptyState` "This mentor page does not exist" (Phase 4 adds the "Browse the
  catalogue" link). Read failed → `ErrorState` "This page did not load" with "Try again".
- **`/mentors`** (new, Phase 4, public), reached from a new "Mentors" link on the landing page. `PageHeader`
  "Mentors"; `FilterBar` with a Technology `Select` ("All
  technologies" + the distinct technologies of the loaded mentors), the active filter as a chip, "N mentors" /
  "N of M mentors"; rows of `MentorCard` linking to the public page. Tags are shown as stored (lower-case, mono)
  in the filter and on the rows. The filter is client state mirrored to `?technology=`; a value from the address
  that no loaded mentor has is still shown as the active chip and leads to the no-results state. States: loading (`Skeleton`), error ("Mentors did not load", retry; filter bar hidden), empty
  ("No mentors in the catalogue yet" — "Mentors appear here only after they choose to join it."), no results
  ("No mentors for {technology}", "Clear filters").

Time zones: starts are stored in UTC. The mentor enters local time; lists and the catalogue (client-rendered)
show the viewer's browser zone. The server-rendered public page prints starts in UTC, labelled "UTC", and switches
after hydration to the viewer's zone, labelled with the zone name ("Times shown in Europe/Warsaw").

Accessibility: every control inside `FormField` (label, hint, error wired); errors `role="alert"`, result count
and "Link copied" `role="status"`; one `h1` per page; row actions name their object ("Remove slot Tue 27 Oct,
18:00"); public pages work at 320 px.

## 📝 Edge Cases & Failure Scenarios

| Case | Behaviour |
|---|---|
| Publish without a name, headline or link | `422`, message at the field ("Enter your name — it is shown on your public page."), nothing saved |
| Link is `http:`, `javascript:` or not a URL | `422` at the field: "Use a link that starts with https://" |
| Mentee or dev admin calls a mentor route | `403 forbidden`; signed out → `401`; the pages redirect or refuse as `/mentor/profile` does today |
| Prices, slots, listing or unpublish before the first publish (no profile row) | `409` "Publish your profile first." — one status, one condition; the availability page shows it as an `Alert` with a link. An **unpublished** profile still has its row: prices and slots stay editable, they are just not public |
| Price cleared while upcoming slots use that length | `409` "Remove your 3 upcoming 50-minute slots first."; nothing changes |
| Price changed while slots exist | allowed; slot rows show the current price (E03 snapshots the price on the booking) |
| Slot of 30 minutes (crafted request) | `422`; the DB check constraint is the second line of defence |
| Slot in the past, or overlapping another | `422` "Choose a time in the future." / `409` "This time overlaps your slot at 18:00." |
| Two identical slot requests at once | advisory lock per profile: one succeeds, one gets `409` |
| 201st upcoming slot | `409` "You have 200 upcoming slots — remove one first." |
| Removing a slot that already started, or twice | `404`; the list reloads |
| Unpublish while listed and with slots | page → 404, catalogue row gone; `listed_at` and slots are kept, so publishing again restores both |
| Account role changed to mentee (`make set-role`, which also ends the account's sessions) | public page → 404, catalogue row gone; mentor routes → 401 until the person signs in again, then 403; rows kept |
| Public page id malformed or unknown | the same 404 page as "unpublished" — no hint whether the id exists |
| Database down on a public page | `ErrorState` with "Try again", the reason only in the log, never a stack trace; the status stays 200 (a server component cannot set 503 — E01 Phase 3 met the same limit for 403) |
| Catalogue request fails | `ErrorState` "Mentors did not load" with retry; "links shared by mentors still work" |
| More than 100 listed mentors | the first 100 by earliest start; `total` tells the truth; a `warn` log line marks the day pagination is due |
| Earliest start passes while the page is open | shown as loaded; the next load recomputes (`dynamic = 'force-dynamic'`, no cache) |
| A slot E03 has booked | out of scope here: E03 must exclude booked slots from "earliest start" and from `remove` |

## 📝 Risks & Impact Review

**Direction calls (product, for Jan):**

- **Currency and price range (Q3, ⚠).** USD and 20–300 come from a design-system PROPOSAL, not from a decision
  record. The survey asked in EUR, an interviewee named a ceiling in złoty, a staff engineer wants "a high price
  they set". A floor and a cap narrow R11 ("the mentor sets the price"). Narrow-then-widen is the reversible
  order (widening invalidates no stored price), which is why this default was chosen; it still needs a yes.
- **The share link is a UUID, not a name.** `/mentors/3f6c…` works and never collides, but it is not the "my own
  link" a mentor would put in a bio (D06, A04). Adding a handle later is additive; the links already sent keep
  working only if the id route stays.
- **No moderation.** Open sign-up (D14) plus public pages means anyone can publish text and a link. E02's only
  lever is `make set-role` (page down, account kept). D14 already names this as its revisit trigger.
- **One-off slots only.** A mentor who offers "weekday evenings" enters each slot by hand; if A02 fails for that
  reason the measure will show mentors with a profile and no slots.

**Hard to reverse once shipped:**

- `/mentors/{profileId}` and `/mentors` become public URLs mentors send to people (BACKWARD_COMPATIBILITY §1).
- `RULES.sessionPriceUsd` and `RULES.sessionLengthsMinutes` are adopted business parameters (§4); narrowing the
  range later needs a backfill decision for stored prices.
- Three additive migrations (§2): each reversible while the tables are empty; after real profiles exist, `down`
  drops them — the rollback note in each PR must say so.

**Rollout note (Phases 1–2 before 3):** in Phases 1 and 2 "Publish profile" and "Your public profile" describe a
page that does not exist yet; whatever mentors published then becomes reachable the moment Phase 3 is deployed.
That is the meaning of the button they pressed, but the Phase 3 PR must say it in its body, and no deployment
reaches real mentors between the phases without Jan's release approval (AGENTS.md hard rule).

**Cross-system effects:** none on auth, sessions or existing routes. `packages/ui` gains one component, one
additive prop and one formatter module (§3 exports). E03 depends on `availability_slots` and the price columns;
E05 on `published_at`, `listed_at` and slot rows.

**Known scale boundary:** the catalogue is one unpaginated response filtered in the browser; correct up to
`MENTOR_LIMITS.catalogueSize` listed mentors.

**Repository-rule check:** dependency direction `app → core → db`, `ui` imported by `app` only (formatters live in
`ui`, limits in `core`); services registered explicitly in `container.ts`/`cradle.ts`; business parameters only in
`RULES`; no raw SQL with interpolated input (the advisory lock binds its key); every route, page and migration
gets an integration test. No violation is proposed.

## 📝 Decisions in play

| Id | How this spec relies on it | Owner |
|---|---|---|
| R08 / N02 | profile = public-work link + plain description; no rating, score, review count or session counter anywhere; `CatalogueMentor` key set pinned by a test | founder A |
| R01 | slot lengths 25 and 50 only (schema, `RadioGroup`, DB check) | founder A |
| R11 / D08 | the mentor sets a price per length; **commission is not computed, stored or shown in E02** (E03) | Jan |
| R03 / D11 | price and earliest start in the first HTML of the public page and on every catalogue row, before any form control | Jan |
| D05 | earliest start = the first upcoming slot; no response-time promise in any copy | Jan |
| D06 / R09 | share link is the base door; the catalogue is opt-in, default off; opting out leaves the link working | Jan |
| R07 / D11 | no payout, bank or card field in profile, prices or slots | Jan |
| R15 / D14 | open mentor sign-up: no invitation, approval or vetting step before publishing; `make set-role` is the only take-down | Jan |
| N01 | untouched; slot rows say "min", nothing says "call" or "video" | founder A |
| D10 | measurable from rows: `published_at`, slot `created_at` (kept on removal) | Jan |
| D01 | the product is DevMentor; the superseded MentorHub material (`docs/discovery/`, old `RULES` entries, the "MentorHub" header text) is not followed and not cleaned up here (brief Q07) | Jan |

No rule, non-goal or decision is superseded. One default touches R11 and waits for Jan (Q3).

## 📋 Phasing

| Phase | Story | Ships | Independently usable? | Steps | AC |
|---|---|---|---|---|---|
| 1 — Profile | E02-S01, #28 | `mentor_profiles`, profile routes, the real `/mentor/profile` with preview and unpublish, `MentorProfile` | yes: a mentor publishes and sees what visitors will see | 7 | 8 |
| 2 — Prices and slots | E02-S02, #29 | price columns, `availability_slots`, prices and slot routes, `/mentor/availability`, mentor header | yes: prices and earliest start appear in the mentor's preview | 9 | 9 |
| 3 — Public mentor page | E02-S03, #30 | `/mentors/[profileId]`, `SlotList readOnly`, "Your link" | yes: a share link anyone can open | 6 | 8 |
| 4 — Catalogue | E02-S04, #31 | `technologies`, `listed_at`, listing route, `GET /api/mentors`, `/mentors`, "Mentors" link on the landing page | yes: strangers find opted-in mentors | 7 | 9 |

Each phase is one PR against `develop` with `run-integration`. Phases 1, 2 and 4 carry a migration and Phase 3
opens the first unauthenticated read of user-entered data, so all four are `risk-high` under `SDLC.md` (second
review in Codex, `needs-qa`). Planned delivery: Phases 1–2 first (16 steps), Phases 3–4 as a stacked PR (13
steps); 29 steps in total.

**Out of scope (all phases):** booking, the question, payment, Stripe, commission, refunds, payouts (E03); the
text session (E04); measures screens (E05); ratings or any score (N02); video (N01); recurring availability;
profile photo; mentor handle; moderation; e-mail notifications; renaming "MentorHub" in the UI.

## ✅ Acceptance criteria

Functional, one block per phase. **How checked:** `I` = integration test (`tests/integration/`, ephemeral
PostgreSQL, the production server driven by agent-browser with a screenshot per step), `B` = the same steps as a
manual browser walk on `make dev`, `C` = component test (Testing Library) where the integration harness cannot
set the condition. Negative criteria are marked.

### Phase 1 — E02-S01 (#28)

| # | Given / When / Then | Check |
|---|---|---|
| 1.1 | Given a signed-in mentor with no profile on `/mentor/profile`, when they enter a name, a headline and an `https` link to public work and press "Publish profile", then "Your public profile" shows that name, that headline and a link that opens the address entered; after a reload it is still there | I, B |
| 1.2 | Given a published profile, when the preview is shown, then it contains no star, rating, score, review count or session count — no such text and no such element | I, B |
| 1.3 | (negative) Given a mentor without a name, when they press "Publish profile", then publishing is refused with the reason at the Name field and, after a reload, no public profile exists | I, B |
| 1.4 | (negative) Given no link, or a link that is not `https` (`http://…`, `javascript:…`), when they press "Publish profile", then publishing is refused with the reason at the link field | I, B |
| 1.5 | Given a published profile, when the mentor changes the headline and presses "Save changes", then the preview shows the new headline and the profile stays public | I, B |
| 1.6 | Given a published profile, when the mentor presses "Unpublish profile", then the page says the profile is not public, the form keeps the values, and "Publish profile" makes it public again | I, B |
| 1.7 | (negative) Given a signed-out visitor, when they open `/mentor/profile`, then they are sent to sign-in and return to the page after signing in; given a mentee, then the page shows "Mentor account required" and a profile write is refused | I, B |
| 1.8 | Given any state of the profile page, then it asks for no payout, bank or card detail (R07) | I |

### Phase 2 — E02-S02 (#29)

| # | Given / When / Then | Check |
|---|---|---|
| 2.1 | Given a mentor with a profile on `/mentor/availability`, when they enter 45 and 80 and press "Save prices", then after a reload the form shows both and the profile preview shows "$45 / 25 min · $80 / 50 min" | I, B |
| 2.2 | (negative) Given the prices form, when the mentor enters 19, 301 or 45.5, then saving is refused with the reason at the field and the previously saved prices are unchanged | I, B |
| 2.3 | Given prices for both lengths, when the mentor picks a future start, the length 25 min and presses "Publish slot", then the slot appears under "Published slots" on its day with time, "25 min" and "$45"; the length control offers exactly 25 min and 50 min; a crafted request for 30 minutes is refused and creates no slot | I, B |
| 2.4 | Given slots on two different days, when the profile preview is shown, then "Earliest start" names the first one, and no text on the page promises a response or reply time (D05) | I, B |
| 2.5 | (negative) Given a price for 25 minutes only, when the mentor opens "Publish a slot", then the 50 min option cannot be chosen and says "Set a price for 50-minute sessions first"; a crafted request for a 50-minute slot is refused with the same reason and creates no slot | I, B |
| 2.6 | (negative) Given an existing slot at 18:00 for 50 minutes, when the mentor publishes a slot at 18:30, or one in the past, then it is refused with the reason and the list is unchanged | I, B |
| 2.7 | Given two published slots, when the mentor removes the earlier one, then it leaves the list and "Earliest start" moves to the other; removing the last one shows "No slots yet" | I, B |
| 2.8 | (negative) Given upcoming 50-minute slots, when the mentor clears the 50-minute price, then saving is refused, naming how many slots use it | I, B |
| 2.9 | (negative) Given mentor A's slot, when mentor B lists slots or tries to remove it, then B does not see it and the removal answers "not found"; a mentee who opens `/mentor/availability` sees "Mentor account required" and their slot request is refused; a signed-out visitor is sent to sign-in | I |

### Phase 3 — E02-S03 (#30)

| # | Given / When / Then | Check |
|---|---|---|
| 3.1 | Given a mentor with a published profile, prices and slots, when they press "Copy link" and the address is opened in a browser that is not signed in, then the page shows name, headline, public-work link, price per length, earliest start and the upcoming times; the same when signed in as a mentee | I, B |
| 3.2 | Given the public page, when it loads, then price per length and earliest start come before any input field in the page, and they are present in the HTML the server sends (R03) | I |
| 3.3 | (negative) Given a mentor with no upcoming slot, when the link is opened, then the page says "No times available right now", still shows the prices, and offers no booking button or link | I, B |
| 3.4 | (negative) Given an unknown or malformed id, an unpublished profile, or an account whose role is no longer mentor, when the address is opened, then the answer is "This mentor page does not exist" with HTTP 404 and no profile data | I, B |
| 3.5 | Given any public mentor page, then it shows no e-mail address and no rating, score or review count; the mentor's e-mail does not occur in the HTML | I |
| 3.6 | Given an open link, when the mentor changes the headline or removes the earliest slot and the visitor reloads, then the page shows the new headline and the new earliest start | I, B |
| 3.7 | Given a visitor whose browser zone is Europe/Warsaw and a slot stored as 17:00 UTC in winter, when the page is shown, then the time reads 18:00 and the page names the zone | C, B |
| 3.8 | (negative) Given the database is down, when the link is opened, then the page says it did not load and offers "Try again" — no stack trace, no profile data | I |

### Phase 4 — E02-S04 (#31)

| # | Given / When / Then | Check |
|---|---|---|
| 4.1 | (negative) Given a published mentor who has not opted in, when anyone opens `/mentors` or filters it, then that mentor does not appear | I, B |
| 4.2 | Given a mentor who adds the technology `python` and switches "List me in the catalogue" on, when a signed-out visitor opens `/mentors` and chooses `python` in the filter, then the mentor's row shows name, headline, public-work link, prices and earliest start, and no rating, score or review count | I, B |
| 4.3 | (negative) Given a listed mentor, when they switch the catalogue off, then they no longer appear in `/mentors`, and their share link still opens their page | I, B |
| 4.4 | Given the catalogue, when a visitor opens `/mentors?technology=cobol` (a technology no listed mentor has), then the page says "No mentors for cobol" and "Clear filters" brings the full list back; the count line then reads "N mentors" | I, B |
| 4.5 | Given nobody has opted in, when `/mentors` is opened, then it says there are no mentors in the catalogue yet and that mentors appear only after choosing to join | I, B |
| 4.6 | (negative) Given a mentor whose profile is not published and not listed, then the catalogue switch cannot be turned on and gives the reason, and a crafted request to list is refused; given a listed mentor who unpublishes, then the row disappears, the page says the row returns on publishing, and the switch can still be turned off | I, B |
| 4.7 | Given two listed mentors, one with an upcoming slot and one without, when the catalogue loads, then the one with a slot comes first with its earliest start, and the other shows "No slots yet" and still links to their page | I, B |
| 4.8 | Given the landing page, when a signed-out visitor follows "Mentors", then the catalogue opens; when they click a mentor's name in a row, then that mentor's public page opens | I, B |
| 4.9 | (negative) Given the database is down, when `/mentors` is opened, then it says "Mentors did not load" and offers "Try again" (I); given the next request succeeds, when "Try again" is pressed, then the list appears (C) | I, C |

## 📋 Implementation Plan

Rules for every step: one atomic commit; the application works after it; unit tests keep 100% coverage in every
package (`make check`); a new rule is proven by a mutation (remove it → a named test turns red, restore it); the
last step of each phase is the integration test for that phase's acceptance criteria plus the contract documents.
Commit messages reference the story id.

### Phase 1 — Profile (E02-S01, #28) — 7 steps

1. **Entity and migration.** `MentorProfile` (Phase 1 columns) in `db/src/entities/mentors/`, registered;
   `make db-migration NAME=mentor-profiles`, SQL reviewed. *Test:* metadata unit test; a case in
   `tests/integration/migrations.test.ts` (up, down with a row, up, generator reports no changes).
2. **Schema.** `core/validators/mentors/mentor-profile.schema.ts` (field lengths as schema constants).
   *Test:* boundary lengths; `http:`, `javascript:`, `data:` and unparseable links refused; **mutation:** without
   the protocol check the `javascript:` test is red.
3. **`MentorProfileService`.** `getOwn`, `publish` (profile upsert + `users.name` in one transaction; sets
   `publishedAt` only when null), `unpublish`; `container.ts` + `cradle.ts`. *Test:* name written to the account;
   second publish keeps `publishedAt`; unpublish → null; a failing write rolls both tables back.
4. **Routes.** `GET` / `PUT /api/mentors/profile`, `POST /api/mentors/profile/unpublish`. *Test:* 401, 403 (mentee,
   dev admin), CSRF 403, 422 with `fieldErrors` (AC 1.3, 1.4), 200; **mutation:** without `requireRole` the mentee
   test is red.
5. **`MentorProfile` in `ui`.** Component, export, story (default, long text, no "about"). *Test:* renders name,
   headline, link label and `rel`; renders nothing rating-like (AC 1.2 at component level).
6. **Profile page.** Colocated `ProfileForm` (client, `apiCall`); `/mentor/profile` replaces the placeholder: form,
   preview, unpublish; the existing-account notice and the access branches stay. *Test:* Testing Library — required
   markers, error focus, values kept, double submit blocked, preview after save, no payout field (AC 1.8).
7. **Integration and contracts.** `tests/integration/mentor-profile.test.ts` (AC 1.1–1.8); AGENTS.md "Built so
   far"; BACKWARD_COMPATIBILITY §1, §2, §3; `e02.mdx` "edit profile" from PROPOSAL to spec; run log.

### Phase 2 — Prices and slots (E02-S02, #29) — 9 steps

1. **Rules.** `SLOT_MINUTES` in `db`; `RULES.sessionLengthsMinutes`, `RULES.sessionPriceUsd`; `MENTOR_LIMITS`
   (new, `maxUpcomingSlots`) next to `AUTH_LIMITS`; BACKWARD_COMPATIBILITY §4 names the adopted entries.
   *Test:* a unit test pins the values and that `RULES.sessionLengthsMinutes` is `SLOT_MINUTES` (one source).
2. **Migration.** Price columns with checks; `AvailabilitySlot` entity and `availability_slots`;
   `make db-migration NAME=prices-and-slots`. *Test:* as Phase 1 step 1, with rows in both tables.
3. **Schemas.** `mentor-prices.schema.ts`, `validators/availability/slot-create.schema.ts`. *Test:* whole dollars,
   boundary values 19 / 20 / 300 / 301 (read from `RULES`), null allowed; `minutes` 25 / 50 only; offset
   required; seconds refused.
4. **`setPrices`.** Refuses without a profile; refuses clearing a price that upcoming slots use, with the count.
   *Test:* AC 2.2, 2.8 at service level; **mutation:** without the slot count the 2.8 test is red.
5. **`AvailabilityService`.** `listOwn`, `publish` (transaction + advisory lock; price for the length; future;
   overlap; cap), `remove` (scoped by owner, soft). *Test:* every Edge Cases row for slots; concurrent publish
   with a fake that keeps an undo log per transaction; **mutations:** without the price check 2.5 is red, without
   the overlap check 2.6 is red, without the owner scope 2.9 is red.
6. **Routes.** `PUT /api/mentors/profile/prices`; `GET` / `POST /api/availability/slots`; `DELETE
   /api/availability/slots/[id]`; `earliestStartAt` and prices in `OwnProfile`. *Test:* 401 / 403 / 404 / 409 /
   422 / 200 per the contract table.
7. **Formatters and price line.** `components/mentors/format.ts`; `MentorProfile` shows "Price: … · Earliest
   start: …"; stories updated. *Test:* `$45`, one length only, no price, time-zone formatting with a fixed zone.
8. **Availability page.** `/mentor/availability` with colocated `PricesForm`, `SlotForm`, `PublishedSlots`; the
   mentor header on both mentor pages. *Test:* Testing Library — the three access branches (sign-in redirect,
   "Mentor account required", granted), disabled length with its reason, rows grouped by day, remove in progress
   and failed states (`RowAction`).
9. **Integration and contracts.** `tests/integration/mentor-availability.test.ts` (AC 2.1–2.9, plus two
   concurrent publish requests for the same time against real PostgreSQL with `runCompetitor` — exactly one
   slot row; the fake in step 5 cannot prove the advisory lock); AGENTS.md;
   BACKWARD_COMPATIBILITY §1–§4; `e02.mdx` and "What is missing" (slot editor); run log.

### Phase 3 — Public mentor page (E02-S03, #30) — 6 steps

1. **`MentorDirectoryService.publicProfile`.** Published + role mentor, built field by field, upcoming
   not-removed slots, earliest start. *Test:* unknown, unpublished and role-changed → `null`; the key set of
   `PublicMentor` is pinned (no e-mail, no user id); **mutation:** without the `publishedAt` condition the unpublished test is red.
2. **`publicMentorPage()` in `core/http`.** UUID check, `found | missing | unavailable`, never throws.
   *Test:* malformed id → `missing` without a query; a throwing service → `unavailable` and a log line.
3. **`SlotList readOnly`.** Additive prop, story. *Test:* no radio role in the read-only render; the interactive
   render unchanged.
4. **Page.** `(marketing)/mentors/[profileId]/page.tsx` + `not-found.tsx`; colocated client `LocalTimes` for the
   zone switch; no-slots state; document order per R03. *Test:* Testing Library — the three outcomes, order of
   price / earliest start versus the first control, no booking control; `LocalTimes` with a fixed zone (AC 3.7 —
   the integration browser has no time-zone setting).
5. **"Your link".** Address and "Copy link" on `/mentor/profile` for a published profile. *Test:* the address is
   `APP_URL` + `/mentors/{id}`; clipboard call; status line.
6. **Integration and contracts.** `tests/integration/mentor-page.test.ts` (AC 3.1–3.7); AC 3.8 added to the
   database-down block of `app.test.ts` (the file that stops the database runs last); AGENTS.md;
   BACKWARD_COMPATIBILITY §1, §3; `e02.mdx`; run log.

### Phase 4 — Catalogue (E02-S04, #31) — 7 steps

1. **Migration.** `technologies`, `listed_at`; `make db-migration NAME=catalogue-listing`. *Test:* as before; an
   existing profile row survives with `{}` and `null`.
2. **Technologies and listing in the service.** Normalisation in the profile schema (additive optional field);
   `setListing` (published required). *Test:* `" TypeScript, React ,react"` → `typescript, react`; ninth tag
   refused; AC 4.6 at service level; **mutation:** without the published check the 4.6 test is red.
3. **`MentorDirectoryService.catalogue`.** Listed + published + role mentor; one aggregate query for earliest
   starts (no query per mentor); order and cap; `total`. *Test:* AC 4.1, 4.3, 4.7 at service level; the key set of
   `CatalogueMentor` is pinned; **mutation:** without the `listedAt` condition the 4.1 test is red.
4. **Routes.** `PUT /api/mentors/profile/listing`; public `GET /api/mentors`. *Test:* 401 / 403 / 409 / 200; the
   public route answers without a session and carries no e-mail.
5. **Mentor side.** Technologies field in `ProfileForm`; "Catalogue" section with the switch (busy state, inline
   error with retry, disabled with its reason). *Test:* Testing Library.
6. **Catalogue page.** `(marketing)/mentors/page.tsx` with a colocated client `Catalogue`; `?technology=`;
   "Browse the catalogue" on the missing-mentor page and a "Mentors" link on the landing page. *Test:* the six
   list states; filter and clear; an unknown `?technology=`; retry after an error loads the list (AC 4.9); row
   link target.
7. **Integration and contracts.** `tests/integration/mentor-catalogue.test.ts` (AC 4.1–4.8); the failure half
   of AC 4.9 in the database-down block of `app.test.ts`; AGENTS.md;
   BACKWARD_COMPATIBILITY §1–§3; `e02.mdx` and "What is missing" (backlog coverage); run log.
