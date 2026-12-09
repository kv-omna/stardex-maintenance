# Stardex Maintenance

Weekly Stardex hygiene for the Omna team. One run cleans up your own candidates (your emails, scorecards, calls and pipeline) and logs everything to the shared tracker.

Tracker: [Stardex Maintenance Tracker](https://docs.google.com/spreadsheets/d/1XXoZ90gupObT8JKu-i8ax4qE6hTP-MFnzGRULf_W0GI/edit). The whole team has Editor access.

## What it does, in order

| Step | Skill | Rules |
|---|---|---|
| 1. Emails | stardex-email-bounce-sync | Stars the address a candidate replied from, booked a call with, or named in an auto-reply. Marks bounces with Stardex's bounced flag, removes junk addresses, sets stars (bulk tools). Guesses work emails (MBB formats, or a pattern 2+ colleagues share); otherwise logs "No working email". |
| 1b. Resumes | stardex-resume-sync | Finds resume attachments from candidates in your Gmail and adds them to their Stardex profiles (through Google Drive, since Stardex only uploads from a link). Skips ones already there; unclear files become questions. |
| 2. Do not contact | stardex-dnc-sync | Only when a reply clearly says they won't move now. 6 months by default; dated plans end 1 month before the date; opt-outs are permanent. Any openness ("happy to explore") means no DNC. Sets the DNC expiration date and a specific reason in Stardex. Never on anyone screened or later in a live pipeline. |
| 3. Non-negotiables | stardex-nonnegotiables-sync | Hard constraints only (only / won't / must). Adds a suffix to the last name, e.g. Ashton (London), and a line in Non-Negotiables. Never overwrites. |
| 4. Location | stardex-location-sync | Adds Location Preferences tags from what candidates said. Never removes a tag unless they ruled a city out. |
| 5. Pipeline | stardex-pipeline-sync | For jobs you're on: moves candidates forward based on email, calendar, Slack and client ATS. Rejections only with clear evidence. Quiet candidates go to "Your call", never auto-rejected. Referred friends are added only once they reply to you themselves. |
| 6. Scorecards | stardex-scorecard-sync | Logs the past week's screening calls that are missing an Omna Screen scorecard, from Granola and Calendar. Uses the rating you wrote in Granola; if there isn't one, it asks you for a rating as a question. Needs Granola. |

Also included: stardex-email-cleanup (run on a specific list) and the orchestrator, stardex-weekly-maintenance.

## Questions
Anything the run can't decide is left unchanged and listed at the end of the run's report in Claude. Answer there, e.g. `1A, 2C`: Claude makes the changes straight away and marks Review complete in the tracker. Unanswered questions are chased in KV's Monday check-in DM, with a link back to the run. At the start of your first run, Claude asks once whether to add a weekly calendar reminder 1 hour after your run time. It never asks again.

## Needs
Stardex, Gmail, Google Calendar, Google Sheets, Google Drive, Granola, Slack, all signed in with your Omna account. Ashby optional.

## Changelog
- 0.16.1: sync test, no behaviour changes.
