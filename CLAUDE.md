# Northlight PMO — Claude Standing Instructions

## ClickUp write-back

After completing any task during a session, immediately mark it complete in ClickUp and append one line to that project's update-log.

When a session plan is finalized and approved, push each task to ClickUp before starting work — do not wait until after completion.

This applies to both:
- Tasks pulled from ClickUp → write completions back when done
- Tasks generated from a session plan → push to ClickUp at plan approval, before work starts

## Update-log format

Append to `C:\Users\erand\Desktop\northlight-pmo\[slug]\update-log.md` (newest first):

```
| YYYY-MM-DD | [short description of what was done] | [session context or phase] |
```

## Registry

Project list IDs and ClickUp folder IDs are in `C:\Users\erand\Desktop\northlight-pmo\data\registry.json`. Read it before asking Elizabeth which list to use.

Every project has its own ClickUp list. Two projects must never share a `clickup_list_id`: the PMO counts and Sam's weekly check would count the same tasks twice (this happened with Finance Tab and Northlight OS until 2026-11-30).

## Project status values

Set `status` in `registry.json`. When a project is `paused` or `closed`, also set `status_since` (YYYY-MM-DD) and `status_reason`.

| Status | Meaning | Open work counted? |
|---|---|---|
| `pre-build` | Registered idea, no work started yet | Yes |
| `building` | Being built now | Yes |
| `live` | Running in production, with ongoing changes | Yes |
| `in-progress` | Ongoing, not a build (for example a campaign) | Yes |
| `paused` | On hold on purpose. Will resume when Elizabeth chooses. | No: Sam and the dashboards skip it |
| `closed` | Finished or set aside. Board kept for reference only. | No: Sam and the dashboards skip it |

A back-end system that Elizabeth does not steer (the Standing PMO itself) is marked `"hidden": true`. The Focus page and Sam leave it out. It is still refreshed and keeps its dashboards.

To reopen a board, change `status` back and clear `status_since` and `status_reason`. Nothing is archived or deleted, so no history is lost.

## End every working session with a wrap

The nightly compliance journal and the compliance reviewer only record what was decided, and why, if a wrap is posted. At the end of any session that changed something or decided something, post a short **Session summary** to #northlight-build-log (Slack channel `C0BJDF448P6`) with these labelled lines: `Done:`, `Decisions:` (each with `Why:`), `Actions:`, `Still open:`, `Learned:`. Say "none" for an empty one. Only a post headed "Session summary" or "Day wrap" counts. No client names, no real people, no credentials. Ask Elizabeth first if you are unsure what to include; she approves what goes out.
