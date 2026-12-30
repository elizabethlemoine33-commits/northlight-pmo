# Northlight Connections, Phase 3: Safety, Daily Use and Results (executive brief)

Started 2026-11-27. Status: planned, nothing built. Project: Northlight Connections (private local tool; separate from the Northlight OS dispatcher by design). Dashboard: northlight-pmo/northlight-connections/phase-3.html. Build source: the change spec of 27 Nov 2026, saved in the repo's docs folder.

## What the phase is
Phases 1 and 2 built the tool, then made it fit the ISMS and AIMS. Daily use since then (and 24 pull requests, 28 to 51, merged 12 to 19 Nov) produced a list of changes: safer recovery, faster daily screens, richer person records, an update-file route so Claude chat sessions can feed the app without it connecting to anything, and a Results page that answers "is it working". Two backlog tasks join it: the persona marker and the coffee chat campaign review.

## Scope (20 work items, one pull request each)
- **WP0 Safety and recovery, first:** backup before every migration, undo for automatic changes, update files cannot move stages by themselves, all file text treated as untrusted, local server accepts only the app, export and Forget cover every new field, Electron kept current.
- **Round 1:** notes box (5,000 characters), Today in batches of 15, goal filter shows that goal's stage only, booked meeting time on the person page, layout and Today dashboard pass, menu revamp (waiting on a pick; option A recommended).
- **Round 2:** separate person windows and right-click menu, Aurora Brief invites, filters with AND.
- **Round 3:** update-file reader, brief and email flag on the card, conversation log with channel, Results dashboard, Settings pages and Grow network automation, message templates and what works, docs.
- **Folded in from the backlog:** Work opportunity goal in the app (Elizabeth, no code, first); persona marker (after Round 3 migrations, privacy wording checked first); coffee chat campaign review with a job-title keyword rule (after Grow network automation, templates and the Work opportunity goal).

## Three key decisions
1. One phase, with the rounds as milestones, because the packages depend on each other (Elizabeth, Nov 27).
2. No email addresses or phone numbers are stored; files with any other column are refused whole (Elizabeth, Nov 27).
3. ISO and ISMS writes go through a scribe session, as for the AIMS-004 pages: build sessions queue exact text with Elizabeth's approval; one session writes it through the dispatcher (Elizabeth, Nov 27).

## Rules for every build session
Tests on fake data only; never open the default data folder; no real data in the repo; the templates bank is loaded from a file she supplies and never committed; a manual backup before each round is installed; Elizabeth merges every pull request.

## Open
Menu option (A recommended); retention periods for briefs and booking details; the three coffee-page notice lines; where the title line sits for Track A and Track B; LinkedIn's terms before the weekend brief task; scribe confirmation.
