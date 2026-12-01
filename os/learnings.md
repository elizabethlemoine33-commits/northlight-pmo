---
phase: Phase 16 — Compliance Dashboard (in progress; number proposed)
completed: in progress, entries of 2026-11-11, 2026-11-20 and 2026-11-30
---

## Phase 16 Learnings (so far)

- **A dashboard that waits for a hand-opened record misses the moment it matters most** — the first real internal incident (2026-11-10) turned red only after Elizabeth opened the record by hand, 54 minutes after the ClickUp entry. The ClickUp register is now the trigger (PR #122); it has not yet been proven on live data.
- **A rarely used screen must explain itself** — she expects to forget the incident screen between uses, and during a real incident felt unsure where things went. Plain-language help and room to breathe are requirements, not polish. Redesign is queued, mockup first.
- **Transparent selects show a white popup** — the incident panel's dropdowns had light text on the browser's own white list, so options looked empty until hovered. The one CSS fix covered only `select.nl-input`. Use one shared rule so a new dropdown is right by default.
- **A watcher that ignores drill entries cannot be drilled** — the register watcher skips `drill`, `draft` and `test` tags, so a drill needs a different, very specific, hand-set tag (proposed `nl-drill-live`). Drills are now quarterly, first the week of Dec 14.
- **Do not infer intent from an unchanged field** — Claude told Elizabeth the rotation next-due dates needed updating after the incident; she had left them alone on purpose (the incident was a fix in the moment; the regular schedule stands). Ask, or leave it.
- **Check the policy wording against the code before building** — A2.1 said the OS ignores entries tagged draft, drill or test, so a drill entry would have raised nothing and exercised nothing. Reading the amendment against the watcher showed it; a one-exact-tag exception (set by hand, never by the OS) was settled in the amendment first, then built.
- **Write the amendment first, in one pass** — three new powers (evidence upload, a nightly journal, agent read access) went into one amendment (A3): questions answered in chat, approved, recorded, then built. Finance got its own amendment in its own session so the two did not tangle. Splitting a big session by area kept each one readable.
- **A silent checker looks the same as a broken one** — the compliance agent will only report when something is off, so a weekly "checked, nothing found" line and a run-status-log row are part of the design, not extras.
- **Measure noise against what was generated, not only what was reviewed, and make deduplication airtight** — Casey's review of the agent scope. A missed duplicate inflates the noise rate and makes the daily cap meaningless, so the dedupe mechanism gets its own review before it ships.
- **Say what a check cannot catch** — images and PDFs cannot be checked for keys on upload, so those rely on a crop-out reminder; the key checklist guesses likely keys from names because the register has no supplier field. Both are written down as limits, not hidden.

- **Ship code before renaming ClickUp statuses** (Nov 19 to 20) — the register was renamed first, the watcher did not know the new names, and open-incident false reds plus three duplicate records followed (fixed in PR #185). Six statuses now: closed, quiet and red are decided in code, and an unknown status counts as critical.
- **A count must separate our own accounts from outsiders** — the first Drive sharing count showed 858 "others", which was the dispatcher service account, and published forms showed 0 public because visibility was not queried. Own accounts are now found from the Google Cloud project, public files by a visibility query, and published forms are allowed for a named reason (OPS-001).
- **Negated wording is not a warning** — a supplier post saying "this is not a security incident" raised a red banner. Negated security phrases are stripped before the keyword test, but "cannot rule out" is left alone.
- **Feedback attaches to a message, so one message per finding** — Riley's emoji feedback could only be per message, so each finding is its own Slack message. Questions are capped at 350 characters, emails are redacted before text reaches the model, and tokens are logged so the cost is a real number.
- **An alert is a doorbell for its draft** — the supplier alert had no link to its draft, so confirming or dismissing the draft changed nothing. The link, the 24-hour re-title and the once-only flag live in the saved feed state, not in a timer, so a restart loses nothing; if the Dispatcher is down the escalation is late, not lost (PR #198).
- **Say what the plan cannot do, then accept it in the Decision Log** — private repos on the free GitHub plan cannot have branch protection or secret scanning, and Railway audit logs are Enterprise-only. "Main is protected" was true only for public repos and was corrected in four files; the acceptances carry compensating controls and a review date (2027-05-20).
- **A shared checkout is not safe for uncommitted work** — another session ran a hard reset and wiped uncommitted edits. Work goes in a git worktree, staged by explicit path, removed after the PR merges.
- **Close small backlog items on purpose** — Kit wording and the IONOS relevance rule were closed as won't do (Slack muting covers the noise), and the hourly heartbeat was dropped; each has a stated reason, so none sits open by default.
- **A tripwire is only as good as its false-alarm list, and measuring it is what makes it honest** (Nov 23 to 24) - writing the tests found two attacks it missed and one ordinary sentence it flagged; the catch rate went from 11 of 33 to 26 of 35. Run new tests against the old code to prove they can fail.
- **A list that has to be updated when someone adds a Claude call is a better control than a reminder** - the test that lists every file that calls Claude fails when a new one is not listed.
- **The publish gate trusted where a call came from, not proof of approval** - it now needs a signed approval, and a daily check looks for any blog commit without one.
- **A token that quietly does everything is a risk of its own** - the audit found one that could have pushed code Railway would run; blog commits now use a single-repository token and the PMO write has its own variable.
- **Trace the code before presenting a gap** - the newsletter route looked like a live hole and a certain false alarm; neither was true.
- **A health check that shares a queue with the work it checks can look red when the queue is merely busy**, and reading the audit log's real row shape caught a bug the first tests could not.

---
phase: Phase 15 — Retire Blue Bear, Social Posts & Sonnet 5.5 Migration
completed: 2026-11-10
---

## Phase 15 Learnings

*Drawn from the Phase 15 dashboard and decisions log; closed by Elizabeth on 2026-11-10, five weeks after the three briefs shipped on 2026-10-02.*

- **A one-variable rollback is what makes moving everything at once safe** — all 16 Sonnet calls moved to 5.5 together (`SONNET_MODEL`), because testing covered the main skills and the remaining unknowns only show up in real use. Rollback is one Railway variable and works until 4.5 retires on 24 Nov.
- **Posts from Claude Code sessions need an approval gate** — the 1 Oct post went out with planning notes and damaged characters. Nothing now sends until Elizabeth approves the exact text (copy-review state, ClickUp audit task, Slack DM).
- **Observation posts that never saved thread context made replies silently ignored** — Casey now saves context and always acknowledges an @Casey reply (PR #19).
- **A phase left at "verification in progress" goes stale** — this one stayed at 90% for five weeks after everything shipped and was never closed in the registry. Real-use checks need a date and an owner, or an explicit "close without confirming".
- **Open items can be done without the page knowing** — at close, six of the seven open-item entries turned out to be done already (the test key revoked, the small fixes built, the blog polish tested, the repo loose ends done, plus the verifications and the Buffer decision) and only needed confirming. The one left, Casey replies after PR #19, does not apply in #northlight-pmo: Casey is not a member and her PMO observations go to #northlight-build-log. Close phases when the work is done, not when the page catches up.

---
phase: Phase 14 — ClickUp Resilience & Advisory Board Automation
completed: 2026-08-12
---

## Phase 14 Learnings

- **Two separate ClickUp rate-limit systems — know which you're hitting** — the real ClickUp API (100 req/min, Business plan) and the MCP connector quota (50 calls/day, Free Forever) are independent systems with different error formats and cooldown durations. A "wait 1152 minutes" error from the MCP connector is NOT the ClickUp API rate limit. Treating them as the same problem wastes time on the wrong fix.
- **Reconnecting a broken MCP connector makes things worse** — after the connector entered a "multiple workspaces" broken state, each reconnect attempt worsened the state (empty workspace list). Stop touching it; route around it with an alternative. The batch endpoint is that alternative.
- **Assignee-based routing is an invisible dependency** — isAssignedToClaude() worked fine until it didn't. Closing or renaming the Claude ClickUp account would have silently broken the morning dispatcher with no error. Explicit skill:* tags are visible in ClickUp, survive account changes, and are the correct routing mechanism.
- **CoWork proof-of-concept → OS production is the right sequencing** — the advisory board review was validated in CoWork first (logic proven, format confirmed by Elizabeth), then migrated to the dispatcher with proper infrastructure. Don't build production automation in CoWork; do use it for proving an idea before the build.

---

---
phase: Phase 13 — Content Repurpose & Pre-Intake Trend Spotting
completed: 2026-08-04
---

## Phase 13 Learnings

- **Dual-purpose UI reduces friction better than a new trigger** — reusing the existing checkmark for both feed interest and intake flagging means Elizabeth's workflow is unchanged. Adding a second "flag for intake" button would have created a choice where the right answer was always both. When two signals mean the same thing at the point of action, merge them in the backend, not the UI.
- **Auto-scheduling beats user-triggered for regular jobs** — the 5pm Atlantic news scorer fires whether or not Elizabeth remembers to trigger it. User-triggered scoring fails exactly when the backlog builds up (busy days). Reliable scheduled jobs should be the default pattern for anything that needs to run on a cadence.
- **POST SOURCE as a mode signal is clean and extensible** — detecting repurpose mode from the existing POST SOURCE field requires one startsWith() check and no new routing infrastructure. The signal is visible to Elizabeth in ClickUp without any additional fields. Pattern applies: use existing descriptive fields as mode signals before adding new ones.

---

---
phase: Phase 12 — LinkedIn Wiring & Round Table Depth
completed: 2026-08-04
---

## Phase 12 Learnings

- **Advisory board outputs need OS anchors in the same session** — the LinkedIn strategy was finalized at an advisory board session on August 3 and required a full follow-on phase to wire into the OS. For future advisory board decisions that create execution obligations, create the OS wiring tasks immediately — don't wait for the next session to discover the gap.
- **Task description as the pipeline's shared data layer** — writing Round Table direction back to the ClickUp task description lets the content-strategist read it without adding new storage dependencies. It leverages existing extractSection() infrastructure. Watch for description-length limits if more sections accumulate.
- **npm audit exit code 1 ≠ failure when the remaining issues need --force** — npm audit fix exits with code 1 when outstanding vulnerabilities remain even if it successfully applied non-breaking fixes. The test is the output text ("found 0 vulnerabilities"), not the exit code.

---

---
phase: Phase 11 — Round Table Memory & LinkedIn Foundation
completed: 2026-08-04
---

## Phase 11 Learnings

- **Railway filesystem = wrong store for any cross-session state** — Harper's standing brief was initially written to the filesystem, caught immediately, and switched to Drive in the same session. Rule: if a write must survive a redeploy, it goes to Drive. No exceptions for Round Table state.
- **Echo-back channel routing creates noise when the reply isn't a response to user action** — the stale approval message used `event.channel` (correct for command replies, wrong for system cleanup). Operational messages should go to a fixed ops channel or be silenced — not echoed back to wherever Elizabeth happens to be writing.
- **Strategy decisions need an OS anchor before execution begins** — the LinkedIn strategy was finalized at the advisory board level but the OS had no knowledge of it (no doctrine, no orchestrator context, no tag infrastructure). The gap: advisory board outputs a document; the OS doesn't ingest it automatically. Phase 12 exists to close this.

---

---
phase: Phase 10 — Dispatcher Observability & Session Logging
completed: 2026-07-24
---

## Phase 10 Learnings

- **Railway "native Slack" = Incoming Webhook URL — not a direct connector** — Railway notifications accept a webhook URL and POST deploy events to it. For Slack, create an Incoming Webhook at api.slack.com/apps and paste that URL into Railway's notification config. The UI shows "Integrations" (Vercel only) and webhook config as separate sections — check both.
- **Define activity log scope before instrumenting, not after** — without a clear boundary ("what question does this log answer?"), every new job becomes a candidate for logActivity(). The answer here: "did it run?" Reasoning lives in Drive docs; session decisions live in the 5 AM summary. Casey's 90-day review (2026-10-24) locks this in.
- **Phase A (no-code) before Phase B (code) — worth keeping as sequencing practice** — Railway notification was live before the first Phase B push landed. The deploy confirmation appeared in #northlight-build-log without any manual check. Correct sequencing of prerequisites means the first real deploy is already observable.

---

---
phase: Phase 9 — Marketing Round Table
completed: 2026-07-22
---

## Phase 9 Learnings (Sessions 1–4)

- **Personal knowledge bases should be fetched at session time, not baked into specs** — pulling from a public GitHub repo at Round Table session start means the knowledge base stays current without any rebuild cycle. The 30-min TTL cache makes it fast across debate rounds without hammering the network on every call.
- **Per-persona injection scope matters as much as the content itself** — Wren needs the full corpus (frameworks + observations) because she's drafting to a standard; Sage only needs the worldview and principles to verify authenticity; Devon only needs framework names for named-entity awareness. Over-injecting leads to blended voices; under-injecting leaves value on the table.
- **Topic-scoring frameworks to select relevant content is good enough for Harper** — a simple keyword-count score against the scenario text picks the right 1–2 frameworks for Harper's context without requiring a vector database. For a 4-framework corpus, it's exact enough.
- **Drive doc export (`files.export`) reads Google Docs without parsing complexity** — exporting as `text/plain` via the Drive API is simpler than downloading and parsing the binary format. The `readDriveDoc(fileId)` pattern is now reusable anywhere a Drive doc needs to be injected as context.
- **Scope and deferral decisions require alignment, not unilateral calls** — do not defer committed session items to the next phase without a conversation with Elizabeth first. Elizabeth is product manager; Claude is project executor. When scope is unclear or seems large, surface the tradeoff and ask — don't decide and announce.

## Phase 9 Learnings (Sessions 1–3)

- **Lazy-fetch beats eager-fetch for conditional UI** — fetching rejection comments only when the ⊛ button is clicked (not at kanban load) prevents N+1 requests on every pipeline render. Pattern: button visibility via cheap field already in the task object (`status`); expensive fetch deferred until user intent is confirmed.
- **`status === REJECTED` is better than `rejectionCount > 0` as a button gate** — rejectionCount requires a ClickUp comment fetch at kanban load time; status is already in the task data from the existing `/api/marketing/tasks` call. Same UX, zero extra requests.
- **HMR errors persist across page refreshes if the module failed mid-update** — a `[hmr] Failed to reload` error can stick in the console even after the underlying syntax issue is fixed. Force a full browser navigate (not just reload) to confirm whether a compile error is real or stale.
- **Optional catch binding `catch {}` (no variable) can silently break Babel transforms** — use `catch (e)` or `catch (err)` for safety even when the error isn't used. The ES2019 feature is in spec but not universally supported in all project Babel configs.
- **Fragment `<>...</>` wrapping a return with a conditional modal + a main card is the correct pattern** — `modalTaskContext && <Modal />` at the top of the fragment renders the overlay without nesting it inside the card div. State lives in the parent component (`MarketingKanban`), not in the card itself.

---

---
phase: Phase 8 — Security Hardening & System Observability
completed: 2026-07-18
---

## Phase 8 Learnings

- **Auth logging with IP/UA is cheap and immediately useful** — `appendAuthEvent()` adding login/logout/blocked to Drive on every auth event costs almost nothing and creates an audit trail that would have been opaque before. Ship it early, not as an afterthought.
- **429 retry needs `Retry-After` header respect, not a fixed backoff** — Slack's API sends the actual wait time; ignoring it and using a fixed 1s retry causes cascading failures. Pattern: read `Retry-After`, `retry_after`, or `x-rate-limit-reset` headers; fall back to exponential only when the header is absent.
- **Queue monitoring as a Drive-backed count is "good enough"** — reading the Drive JSON queue files to count pending items gives the dashboard a live number without a dedicated database. Works well for low-volume queues (< 100 items); revisit if queues grow.
- **Skeleton key should be scoped to the minimum surface area it unlocks** — the key was originally middleware-wide; scoping it to `/schedule-social` only reduces blast radius without changing functionality. Always scope security bypasses to the exact route that needs them.

---

---
phase: Phase 7 — Hardening + Navigation Rework
completed: 2026-07-15
---

## What Shipped

- **Block 1** — Fixed OAuth premature-close error: token fetch was returning an invalid response on session resume; resolved race condition in the auth middleware.
- **Block 2** — Railway blog auto-publish: scheduled July 10 publish ran successfully; confirmed via Railway logs.
- **Block 3** — Advisory Board retests: CMO Doctrine, CFO finance, CPO Doctrine, and session-expiry modal all re-tested and passing. GEO Analytics module shipped in Marketing tab. Advisory Board: X-ray contrarian pushback capability added; auto-generate markdown documentation from bot recommendations shipped.
- **Block 4** — OS Navigation Rework: collapsed 11 top-level tabs → 7 (`Home`, `Focus`, `Marketing`, `Finance`, `Compass`, `Capture`, `System`). Added sticky two-row nav (primary tabs + subtabs). Subtab state lifted to App.jsx and persisted via `sessionStorage`. MarketingPanel refactored to accept `subTab`/`onSubTabChange` props. Commit `4e010e9`.
- **Block 5** — GEO Audit History migrated from ephemeral JSON file to Google Sheets ("GEO Audit History" tab on Finance sheet). Resolved Railway container reset data loss.
- **Block 6** — Background job + polling pattern to replace SSE (Railway nginx proxy kills long-lived SSE connections).
- **Block 7** — npm audit: `form-data` CRLF injection CVE fixed; Slack `#finance` channel cleanup scoped (prerequisite for Sam ambient flag mode).

## Decisions

| Decision | Choice | Rationale |
|---|---|---|
| Where to store GEO audit history | Google Sheets (Finance sheet, new tab) | Railway filesystem is ephemeral — any redeploy wipes local JSON. Sheets persists across deploys and is already connected. |
| Long-running GEO audit delivery | Background job + polling (not SSE) | Railway nginx proxy has a hard timeout on SSE connections, causing premature stream close. Polling is simpler and Railway-compatible. |
| Subtab state location | Lifted to App.jsx | Subtab row must live inside the `sticky top-0 z-20` div (so it doesn't scroll away). Panel components can't render that zone — state had to be in App. |
| Python → Node.js for Railway | Port all scripts to Node.js | Railway's delta snapshot breaks Dockerfile multi-stage builds with Python; Node.js is the native runtime for the rest of the codebase. |
| Finance subtabs | None (flat layout) | Finance has 3 panels (Summary, Revenue, Expense) that all benefit from being visible together; subtabs would fragment information the user needs at a glance. |
| Work tab retirement | Distribute content to Home + Focus | Goals/Wins/Review belong on Home (daily context). Clients/Jobs/Learning belong in Focus (active workstreams). No content lost — reorganized. |

## Learnings

- **Railway ephemeral filesystem is a hard constraint** — any state that must survive a redeploy needs an external store (Sheets, Postgres, Redis). Don't write to the container filesystem for anything persistent.
- **Railway nginx proxy kills SSE** — long-lived streaming connections get terminated. The fix pattern is: start background job → return job ID → client polls `/status/:id` until done. Cleaner than SSE anyway.
- **Sticky subtabs require state at the App level** — if a panel component owns its own subtab state, the subtab row can't be in the sticky header. Lift it up or the second nav row scrolls away.
- **`hidden` attribute vs CSS `display:none`** — using the HTML `hidden` attribute for panel visibility keeps all panels mounted (good for `sessionStorage` and connection persistence) while hiding them from view. No routing needed.
- **MarketingPanel internal subtab bar was a blocker** — the component managed its own tab state, which made it impossible to lift the bar to App. Refactoring to props-in/callback-out unblocked sticky nav without changing the panel's rendering logic.
- **`sessionStorage` for tab + subtab persistence** — survives page refresh but not browser close. Right balance for an OS dashboard (restore context on accidental refresh, but start fresh each session).
