# AdaptiveFit — Status

_Last updated: 2026-11-30 by Claude (weekly status review, first one made against GitHub main)._

## Now (deployed & live on main — prod `/api/health` reports `5cf1ca6` = GitHub main, checked 2026-11-30)
- Multi-thread coach: general chat + per-workout debrief threads, rename + delete (QA still owed, see Ops).
- Coach on Gemini with retry/backoff, summarizer pre-step, leaked-tool-call salvage, `proposeReplaceSession` (2026-09-29).
- Smart training/activity classifier + ask-flow; auto-classify of AF-overlapping fit_sessions.
- GPS active run (Phase 2, `3e23f4e`, 2026-05-02) and Google Fit → Health Connect sync (Phase 3 `31b2e93` 2026-05-02; Phase 8 HC migration 2026-05-18).
- Analytics dual-axis charts; roadmap collapses same-day duplicates; workout reminders + Sunday week start.
- Hardening round AF-1…AF-6 (2026-11-05→11-09): security upgrade (next 15.5.29), security headers + commit SHA in `/api/health` + read-only prod smoke, CI + Dependabot, atomic apply/revert + coach can't rewrite past sessions, migrations from empty DB via journal, per-user daily coach budget.
- Railway config as code: `.railway/railway.ts` (PR #12, 2026-11-16).

## Last shipped
- PR #12 (2026-11-16) — Railway deploy settings moved into `.railway/railway.ts`. Live (prod serves `5cf1ca6`).

## Next
- **Not defined.** Phases 1–3 + Phase 8 all shipped; `ADAPTIVEFIT_EXECUTION_PLAN.md` checkboxes are stale. Candidate list is `BACKLOG.md` "Active backlog" (top: AF → HC write-back). Eran to pick.

## 🔴 Ops actions (Eran only) — with age
_Dates are when the item was FIRST flagged, carried forward, never reset. Anything open >2 weeks is BLOCKING._

| first flagged | age | item | verify-by |
|---|---|---|---|
| 2026-06-22 | **23 weeks — BLOCKING** | 🔴 **Multi-thread coach QA has never been run** (legacy URL redirects, rename persistence, delete-then-recreate). Run it on the Pixel 9, or say "close it" and it leaves this table. | Eran only (device QA). |

Open dependabot PRs: #2/#3/#4 (Actions majors, since 2026-11-07), #14 (minor/patch, 2026-11-28).

## Pending QA
- Multi-thread coach rename/delete checklist — see Ops.
- 2026-09-29 open question: multi-step coach turns may stop after step 1 (needs the `coachChatTurn response` log line). Not observed since.

## Known sharp edges
See CLAUDE.md — `.next` cache after route renames, sandbox can't push.

## Changelog (newest first)
_Entries older than ~6 weeks are in `STATUS-ARCHIVE.md`._

- 2026-11-30 — Weekly review against GitHub. **Closed as never open:** "Phase 2/3 dead Next" (both shipped 2026-05-02: `3e23f4e`, `31b2e93`; escalated in error from 07-20). **Closed:** uncommitted `.gitignore` row (`.claude/` and `_to_delete/` are in `.gitignore` on main; Mac tree clean). "Now" refreshed with AF-1…6 and PR #12. Coach QA stays open (23 weeks).
- 2026-11-16 — PR #12: Railway config as code (`.railway/railway.ts`).
- 2026-11-09 — PR #10: repo hygiene (gradlew LF + executable; Dependabot minor/patch only).
- 2026-11-05→11-07 — PR #1: AF-1 security upgrade, AF-2 CI + Dependabot, AF-4 headers + SHA in health + prod smoke, AF-5 atomic actions, AF-6 migrations journal + daily coach budget, AF-B6 roadmap rows carry their date.
