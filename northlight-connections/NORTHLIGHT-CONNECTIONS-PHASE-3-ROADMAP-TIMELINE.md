# Northlight Connections, Phase 3: order of work

Order and dependencies only. No dates are promised; the dashboard records what actually happens.

| Step | Work | Runs in | Depends on |
|---|---|---|---|
| 0 | Elizabeth creates the Work opportunity goal in the app (no code) | Elizabeth | nothing |
| 0 | Elizabeth sends the menu pick, retention periods and coffee-page lines | Elizabeth | nothing |
| 1 | WP0 safety and recovery (one PR) | Claude Code | nothing |
| 2 | Round 1: WP1, WP2, WP3, WP4, WP5 (WP6 when the menu is chosen) | Claude Code | WP0 |
| 3 | Round 2: WP7, WP8, WP9 | Claude Code | Round 1 |
| 4 | Round 3: WP10 update-file reader, WP11 card, WP11b log, WP14 Settings and Grow network, WP15 templates, WP13 Results, WP12 docs | Claude Code | Round 2; WP4 before WP10 meetings; WP11 before WP11b and WP13 |
| 5 | WP16 persona marker | Claude Code | Round 3 migrations; privacy wording checked through the scribe |
| 6 | WP17 coffee chat review and job-title keyword rule | Elizabeth decides, then Claude Code | WP14c, WP15, Work opportunity goal, her answer on the title line |
| After WP10 | Weekend brief task, reminder and follow-up drafts, Kit match, email log | Local task and chat sessions | WP10; LinkedIn terms checked |

Every round: manual backup before installing; `npm test` passing; rebuild with `npm run dist`; Help page and `docs/UI.md` updated; ISO obligations touched by the round queued to the scribe (backup counts for the restore test, retention for briefs and booking details, monthly Electron task, AIMS-004 A5 and A6, privacy policy).
