# Ledgerleave: technical write-up

*Written 2026-12-12 by a scheduled run, for `main` at `d54b0fa`. Build Log #14. Synthetic data only (D-1). Every number below is agreement between a TypeScript implementation and a Python reference written by the same author on fixtures that author generated (D-24). None of it says the sample policies are right for any company, and the sick policy is not any jurisdiction's law (D-26).*

## 1. Shape of the system

| Layer | Where | Rule |
|---|---|---|
| Accrual engine | `src/accrual/` (`calendar.ts`, `minutes.ts`, `policy.ts`, `events.ts`, `ledger.ts`, `boundaries.ts`, `simulate.ts`) | pure: no clock, database, network, randomness, float or `new Date`; `engine:lint` greps for them (CLAUDE.md non-negotiable 3) |
| Routing engine | `src/routing/` (`org.ts`, `route.ts`, `requests.ts`) | pure; returns ledger *effects* rather than posting, so routing imports nothing from accrual (`NEXT.md`, Phase 1 record) |
| Database layer | `src/leave-db/` (`replay.ts`, `actions.ts`, `notify.ts`, `today.ts`, `archive.ts`, `verify-db.ts`) | the only place a clock or a database is touched |
| Screens | `src/app/o/[org]/leave/` (my leave, inbox, requests, HR, ledger) | read from the database layer; one stylesheet, `leave.css` |
| Oracle | `tools/leavelib.py`, `reference_leave.py`, `golden_answers.py`, `build_fixtures.py`, `verify_fixtures.py` | test oracles, stdlib only; product code never reads `expected_*.csv` or `ledger.csv` |

Stack: a clone of saas-foundation (cloned at v1.3.0, merged forward to v1.7.0 in PR #10), Next.js 16, Prisma 7, PostgreSQL 17, vitest, Playwright, port 7300 (D-4, D-55). Foundation modules kept: orgs, roles, invites, audit, notifications as an outbox. Billing removed (D-46); share links unwired (D-31). RLS stays off (D-64).

## 2. The hard problems and how they were solved

### 2.1 A balance that is never stored

`balance(asOf)` is the sum of ledger minutes with `effective ≤ asOf`; `available` is the sum of every posted entry (D-8, L1/L2). Usage is one row per working day, so every boundary question (calendar, anniversary, policy year) becomes an effective-date comparison. A schema test finds 0 columns named like `balance`/`available` and 0 `date` columns; the 18 day columns are `CHAR(10)` (`docs/EVAL.md`, Phase 2).

### 2.2 Time as integers on a calendar axis

Minutes are integers and a work day is 480 (D-6); rounding (`HALF_UP` or `FLOOR`) happens once per accrual event. Dates are `YYYY-MM-DD` strings; the calendar module works on civil-day numbers with no date library (D-7, D-32: the shape was ported from Bookable, the arithmetic rewritten because Bookable uses a polyfill). CI runs the whole job under `TZ=America/Chicago` so a `Date` on a day path would go red (D-33). "Today" for an org is computed from the injected clock in exactly one module, `src/leave-db/today.ts`, in the org's IANA zone (D-43); a grep test keeps `Intl.DateTimeFormat` out of everywhere else (`docs/EVAL.md`, Phase 3).

### 2.3 Ordering within a day

Within one day the replay posts opening adjustments and transfers, then accruals, then request events, then year boundaries (D-9). That order decides golden cases GA-06 and GA-14. Live actions needed one more rule: a command's position within its day (`RequestCommand.ordinal`), and a replay that keeps the as-of day open so a later action the same day still lands before the day's boundaries (D-38).

### 2.4 Retroactive entries

A reversal or late approval dated into a closed policy year recomputes forfeiture from that boundary once and posts the difference as one `CARRYOVER_RECOMPUTED` row; past accruals are never recomputed (D-10). The fixtures carry both directions: E013 −960 and E024 +480 (`docs/EVAL.md`).

### 2.5 Routing with a frozen chain

Nine rules (R1–R9) produce an ordered chain from a routing table, each step with ordered reason codes: inactive approver climbs a level, no self-approval, one-hop delegation, fallback HR primary → other HR → CEO, duplicate approvers collapse (D-18, D-19). The chain is frozen at submit; at approval time the actor must be the step's approver, employed that day, and hold HR if the step selected an HR holder, or the event is void and logged (D-20). Two owner decisions changed the fallback so it skips the person who delegated (D-44, then D-56 for the depth-exceeded path, goldens GR-16 and GR-18). Both regenerated the expected files with 0 bytes moved, because the fixtures contain 0 instances of either path (`docs/EVAL.md`).

### 2.6 One write path for history and live actions

Fixture events are stored as *commands* (`RequestCommand`, append-only); the engine's verdict on each is a `RequestEvent` row written only by the replay (D-37). The replay requires stored rows to be a prefix of the engine's answer and inserts only the rest; anything else is `ReplayDivergence` and writes nothing (D-38). A live approve or cancel is one appended command plus the same replay, in one transaction (D-39). Triggers refuse UPDATE and DELETE on five tables (10 tamper tests), and the ledger sequence is assigned by a trigger (D-36, D-37; `docs/EVAL.md`, Phase 2).

### 2.7 Nothing leaves

Notifications are queued to the outbox as `QUEUED` and the template's drain is not wired into cron (D-40): 759 rows on the fixtures, 0 sent. On the live demo the cron is removed entirely, so the fixture org stays frozen at 2025-12-31 (D-57).

## 3. Testing and gates

| Gate | Result | Source |
|---|---|---|
| `leave:eval` | `ledger.csv` 5057, `expected_balances.csv` 198, `expected_requests.csv` 389 rows, 0 diffs | `docs/EVAL.md`, `NEXT.md` |
| `ledger:verify` | 198 employee-year rows recomputed from entries alone, 0 diffs | `docs/EVAL.md` |
| From the database | `leave:eval:db` 0 diffs ×3; second replay inserts 0; ledger hash `d2a090f80d2b…` | `docs/EVAL.md`, Phase 2 |
| Golden cases | GA-01..GA-20, GR-01..GR-18; `golden_answers.py` OK | `docs/EVAL.md`, D-56 |
| The gate goes red on purpose | carryover cap 2400 → 2401 in a copy, no code change: `leave:eval` exit 1, 45 ledger lines differ; CI red on a throwaway branch (run 40261695679) | `docs/EVAL.md` |
| Browser | GR-15 walked by Playwright; axe 0 violations, light and dark, 8 page states | `docs/EVAL.md`, Phase 3 |
| Suite size | 408 tests at the Phase 3 gate; 546 passed / 36 skipped after foundation v1.6.2 | `docs/EVAL.md`; `NEXT.md` (2026-11-09) |
| CI on `main` | latest run on `d54b0fa`: success, 2026-12-08 (run 48148795728) | GitHub Actions |

CI order: typecheck, then `engine:lint → leave:eval → ledger:verify → fixtures:check`, then the database steps; `leave:eval` runs before `fixtures:check` so a product write into `fixtures/` fails `git diff --exit-code` (D-33). A second job, `modules-removed`, proves the tree builds without the removed module.

## 4. What broke, and what it taught

- **Hand derivations were wrong more than once.** Three golden derivations at kickoff (Review log in `docs/decisions.md`), two in Phase 1 and two in Phase 2 were corrected against the oracle before being pinned; no expected value was edited (D-25, `NEXT.md`).
- **A stale incremental typecheck hid an error** that CI caught (run 40319426296); the local check became `rm tsconfig.tsbuildinfo && tsc --noEmit` (`NEXT.md`, Phase 2).
- **The browser walk found two defects** the unit tests did not: an inline notice that disappeared with its card (fixed by D-52) and pages that awaited `params` before the guard (`NEXT.md`, Phase 3).
- **Production found five things** (D-59): Neon defaulted to PostgreSQL 18; the import's 60-second transaction expired over the network (raised to 600 s, `da1bbf4`); a Cloudflare record did not publish on first save; a shared demo owner could archive the walk org (D-58); non-`main` pushes built failing Previews (Preview builds turned off, D-63).
- **A nightly-close design was wrong on paper.** "Replay yesterday closed" would diverge once a live action had already replayed today; the close replays today open instead (D-51).

## 5. Limits and not verified

- **Agreement, not correctness** (D-24). Same author for spec, fixtures and code.
- **Not generated by the fixtures:** half days, overlapping requests, zero-day requests, requests outside employment, mid-window policy edits, several delegations by one approver at once (`docs/EVAL.md`, "Not generated").
- **Codes with 0 fixture hits** (`DELEGATE_LACKS_HR_ROLE`, `FALLBACK_TO_CEO`, `UNROUTABLE` and six others) are covered only by unit tests (`docs/EVAL.md`).
- **2026 holidays are not in the fixture** (D-27).
- **Known flake:** `leave.spec` and `demo.spec` race on the demo seed in parallel workers; passes with `--workers=1` (`NEXT.md`). An unconfirmed 4-failure `npm test` run, re-run 429/429, suspected database contention (`NEXT.md`).
- **Not verified in this run:** which build production serves; whether `MIGRATE_URL` is set in Vercel Production as PR #11 requires; cost after 2026-10-28; the content of the private exec brief; whether Ledger posts 135/136 were ever posted.

## 6. Sources

`CLAUDE.md` · `README.md` · `NEXT.md` · `prd-ledgerleave.md` · `docs/decisions.md` (D-1..D-64, O-1..O-14) · `docs/EVAL.md` · `docs/DEMO.md` · `docs/CLOSEOUT.md` · `docs/design-brief.md` · `docs/portfolio-overlap.md` · `.github/workflows/ci.yml` · `vercel.json` · PRs #1, #3–#12.
