# Northlight Connections — Update Log

*One to three lines per session. Newest at top.*

---

| Date | Session | What Shipped | Phase |
|---|---|---|---|
| 2026-11-30 | WP0 done, WP1 started | PR 58 (version 0.5.2) merged and installed; About shows the versions. WP0 complete (PRs 53, 54, 55, 57, 58). WP1 (bigger notes box) started. | Phase 3 — 5% (1 of 20 done) |
| 2026-11-30 | WP0 last part in review | 0.5.1 (PR 57, form fix) merged and installed; forms confirmed working. PR 58 (version 0.5.2): Settings About section, release routine (docs/RELEASE.md), smoke test checks About; 0.5.2 installer built. WP0 card in review; closes when PR 58 is merged and installed. | Phase 3 — 0% (WP0 in review) |
| 2026-11-30 | WP0 regression fixed (0.5.1) | Installed 0.5.0 refused every form button (Chromium sends Origin null on a form post under a no-referrer policy; the new origin check treated it as another website). Nothing lost. Fixed in pull request 57 (version 0.5.1), with a real-window smoke test (npm run smoke) added to the release routine. 0.5.1 installer built; waiting for Elizabeth to merge and install. | Phase 3 — 0% (1 item in progress) |
| 2026-11-30 | WP0 merged, installer built | Pull requests 53, 54 and 55 merged. Version 0.5.0 installer built (PR 56 carries the version number). Waiting for Elizabeth to install it and check Settings and Activity. WP0 still in progress: Electron version line and per-package audit coverage. | Phase 3 — 0% (1 item in progress) |
| 2026-11-30 | WP0 built, awaiting merge | Pull requests 53 (local server and Electron hardening), 54 (verified safety copies, restore-check date) and 55 (undo for automatic runs), stacked, 206 tests passing, none merged yet. WP0 card in progress; Electron version line and per-package audit coverage still to build. | Phase 3 — 0% (1 item in progress) |
| 2026-11-27 | Phase 3 planned | Safety, Daily Use and Results registered at 0%. Source: change spec of 27 Nov 2026 (WP0 to WP15) plus the persona marker and the coffee chat campaign review folded in from the backlog. Nothing built. | Phase 3 — 0% |
| 2026-11-12 to 2026-11-19 | Between phases (recorded late) | PRs 28 to 51 merged and not on any earlier dashboard, taken from the merge log: bulk actions, goal reports and drill-downs, fixed navigation and Back, open-record tabs, automatic follow-up dates, decline suggestions, Missed stage, Grow network routine folder, audit log (version 0.4.0). Dates and titles from the git merge log only; contents not re-verified. | Phase 2 close to Phase 3 |
| 2026-11-12 | Phase 1 and Phase 2 complete | Phase 2, Privacy, Reminders and Connectors: PRs 16 to 27 merged (plus website PR 89). Encrypted backups and restore, newest two kept; export a person and retention review; in-app reminders (tray, 9:00 AM notification, snooze, Open profile); read-only Claude connector, off by default, clients always an ID and stage; calendar matching with confirmation; ISMS/AIMS amendments, registers and privacy policy updated. Phase 1 closed (37 of 37 tasks). 124 tests. | Phase 2 — 100% |
| 2026-11-11 | Build-out and brand | PRs 9 to 15 merged: desktop app and installer, Backup, monthly target (6 coffee chats a month), add person by hand with source, links, conversation log and merge, tidy-ups, hidden-connections file, brand theme, sortable columns and saved views, tier suggestions, board view, graphic empty states. 36 of 37 tasks done; only the Phase 1 finish line is open. Connectors agreed for the next phase. | Phase 1 — 97% |
| 2026-11-05 | Build, real-data testing, cleanup | PRs 1 to 7 merged: real export imported (1,813 people); relationship model, stage library, change history, Do not contact, Not in latest export, Forget this person and Help are live. Merged branches deleted. Phase stays open. | Phase 1 — 60% |
| 2026-11-05 | Planning + first build | Project defined and registered. Private repo, plan (docs/PLAN.md), importer with counts-only preview, and a rough demo on fake data (PR 1). Feedback from first look: stage belongs to a goal (person can be in more than one); stage as a clickable arrow. | Phase 1 — 33% |

---
