# Marketing Analytics and Posting — Learnings

*Newest at top. Append only — never edit past entries.*

---

## Phase 2 — close (2026-12-07)

- A collapsed section still loads. The "Earlier tools" panel asked Buffer about every past post on each visit and used up the daily limit.
- A loose text match on a Search Console property can read a test subdomain and show zeros. Match the site exactly.
- Check what history is already stored before saying there is none: follower counts went back to June.

## Phase 2 — Direct LinkedIn posting (2026-12-05)

- LinkedIn's Posts API cannot schedule: it accepts only PUBLISHED on create (checked against the 2026-10 docs). Scheduling means the dispatcher holds the post and sends it on the first run after its date.
- Ask for the posting permission through a separate sign-in link (/auth/linkedin?posting=1). If LinkedIn has not approved a scope for the app, requesting it fails the whole sign-in, which would block token renewal.
- Never retry a failed post by itself. If the answer is lost, the post may be live; the alert says so and tells her to look at her profile.
- The approve button in the dashboard said "Buffer" for every post. When a new delivery route is added, check every message that names the old one.

## Phase 1 — Analytics pages and live data (2026-12-05)

- Video posts needed the key ugc, not ugcPost, in LinkedIn's analytics call; sending the wrong key made every video post answer 400.
- Search Console runs through Elizabeth's personal Google sign-in because an organisation policy blocks service-account keys; do not weaken that policy.
- A blank number is never shown as zero: a source that did not answer leaves the slot empty and says so.
- Some numbers have no API (YouTube thumbnail click-through, Google AI features, indexed pages, Bing AI citations, Reddit) and stay typed monthly.
