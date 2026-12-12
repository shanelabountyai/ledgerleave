# Ledgerleave in Brief

*Project write-up, 2026-12-11 (written 2026-12-12 by a scheduled run). Build Log #14. A sample build on synthetic data, not a client engagement. Every claim cites the file, decision (D-) or pull request it rests on; anything this run could not check says "not verified".*

## At a glance

| Question | Answer |
|---|---|
| **Who it's for** | A synthetic 50-person company's three roles from the PRD personas: an HR manager who owns the leave policies and answers balance disputes, a manager who approves from an inbox and is sometimes away, and an hourly employee who wants to see who will approve and whether the balance covers it before submitting (`prd-ledgerleave.md`, Personas). Nobody real uses it; there are no users or customers. |
| **What was decided** | A balance is never stored: it is the sum of an append-only ledger (D-8). Policies and the routing table are data with closed vocabularies (D-15, D-18). The approval chain is frozen at submit, so a later org change cannot reroute a request in flight; an approval by the wrong person is logged as void, never applied (D-20). Overlapping requests are denied at submit (D-45). Deployed as a password-gated demo with no cron (D-57). |
| **What was left out** | Half days (O-5), payroll and payout at termination (O-7), pending requests reserving balance (O-2), projected future accruals at submit (O-1), blackout dates, calendar sync, sending email (notices queue and are never sent, D-40), policy editing in the UI, an LLM anywhere (O-8). See `docs/CLOSEOUT.md`, "Out of scope". |
| **The complete journey** | An employee previews a request (working days, minutes, the chain it would freeze, balance and overlap verdicts) and submits it; each approver sees it in their inbox when their step is current; an approval by someone who is no longer the step's approver is recorded as void with a reason code; HR can reassign a stuck step; on final approval the ledger gets one usage row per working day; a cancellation writes mirroring reversals. The employee's balance and a row-by-row ledger are recomputed on every page load. This is the 10-minute browser walk in `docs/DEMO.md` §3. |
| **Why someone comes back in week three** | Not designed for, not verified. The repo records no return-visit hook or usage data. The product's own reason to return is the next leave request or approval, and the monthly accruals that change a balance, but the live demo has its nightly close turned off (D-57), so its balances do not accrue on their own. |
| **Design** | One stylesheet over semantic HTML, no component library: teal accent, Hanken Grotesk and Newsreader self-hosted, tabular numbers, status pills that always carry the word, a "Synthetic data" scope banner on every leave page (`docs/design-brief.md`). Screens show days; the ledger keeps exact minutes as a muted second line (D-60). axe reported 0 violations in light and dark on 8 page states (`docs/EVAL.md`, Phase 3). |

## What it is

PTO and approvals for an invented 50-person company (15 hourly, 35 salaried), three sample leave policies, and two years of leave history (2024–2025), all generated from a seed (D-1). It is a learning project built around two engines that nothing else in the portfolio had (`docs/portfolio-overlap.md`): one that derives every leave balance by replaying a ledger under policy rules, and one that turns a request into an ordered chain of approvals with a reason code on every step.

The sick-leave policy is a sample shaped like a statutory accrual floor. It is not any jurisdiction's law, and nothing here is HR, payroll or employment-law advice (D-26, README).

## The problem it models

From the PRD: balances typed into a spreadsheet after each payroll, so nobody can say what a balance was on a given date or why; a cancelled vacation "fixed" by editing the number; approvals by email, where an absent manager stalls a request and nobody can later say who approved what or whether they were allowed to (`prd-ledgerleave.md`, Problem Statement).

## What was built

| Phase | What | Where it is proven |
|---|---|---|
| 1 | The two engines and the request state machine, with no database | `leave:eval`: 0 diffs against the Python reference on 5057 ledger entries, 198 employee-years and 389 requests (`docs/EVAL.md`) |
| 2 | Database tables that refuse edits and deletes, one replay path for history and live actions, a notification outbox that never sends | the same three files rebuilt from database rows alone, 0 diffs; a second replay writes 0 rows; 759 notices queued, 0 sent (`docs/EVAL.md`, Phase 2) |
| 3 | My leave with a preview, approvals inbox, request page, HR console, per-employee ledger, nightly close | the GR-15 golden case walked in a browser by Playwright; HR table equals the reference's 198 rows (`docs/EVAL.md`, Phase 3) |
| Deploy | Password-gated demo at https://leave.labintelligence.co | D-57, D-59; live checks recorded 2026-10-28 |

**What the numbers mean.** Every "0 diffs" above is agreement between the TypeScript engines and a Python reference written by the same author from the same brief, on fixtures that author generated. It shows the code does what the brief says. It says nothing about whether these policies suit any real company (D-24).

## The decisions that shaped it

- **No balance column anywhere** (D-8). A test reads the schema and finds 0 columns named like a balance (`docs/EVAL.md`, Phase 2).
- **The chain freezes at submit** (D-20). In the demo, a manager who took over the team after submit presses Approve and it is recorded as `VOID … APPROVER_NOT_STEP_APPROVER`; an HR approver who lost the HR role gets `APPROVER_INELIGIBLE_ROLE_REVOKED` (`docs/DEMO.md` §3).
- **Retroactive changes recompute year-end forfeiture, not past accruals** (D-10). The fixtures show it both ways: one take-back of 960 minutes and one give-back of 480 (`docs/EVAL.md`).
- **Owner calls on 2026-10-26** (D-42 to D-47): an explicit, audited link from a sign-in account to an employee; "today" is the org's calendar day in its own time zone, computed in one module; the HR fallback skips the person who delegated; overlap denial; billing removed; an org with history is archived, never deleted.
- **Shared demo accounts cannot archive the demo org** (D-58), found while checking the live demo before its first visitor.

## Status

- **Live:** https://leave.labintelligence.co, behind a shared password (D-57, D-59). Production deploys `main` through Vercel (D-59); the latest `main` (`d54b0fa`, PR #12) passed CI on 2026-12-08. Which build production serves today, and whether the `MIGRATE_URL` that PR #11 asks for was set in Vercel, were **not verified** in this run (no Vercel access from a scheduled run).
- **Cost:** measured once, 2026-10-27 to 10-28: Vercel $0.06, Neon 0.10 compute-hours (D-59). Nothing measured since; **not verified** for later months.
- **Earlier write-ups:** an exec brief (private Claude Docs link in `docs/CLOSEOUT.md`, last noted as v2 on 2026-10-28) and two LinkedIn drafts, Ledger posts 135 and 136, recorded as drafted and not yet posted (`NEXT.md`, `docs/CLOSEOUT.md`). This run could not open either, so whether they differ from this brief is not verified.

## What is next (from the repo, not new proposals)

- Post Ledger 135/136 with the first comments in `docs/CLOSEOUT.md` (`NEXT.md`, top).
- Decide whether O-8, an LLM policy explainer scored against the golden cases, is worth a phase (`docs/CLOSEOUT.md`).
- Open defaults still in force: O-1, O-2, O-3, O-4, O-5, O-7, O-9, O-10 (`docs/decisions.md`, "Open").

Technical detail: `docs/WRITEUP.md`.
