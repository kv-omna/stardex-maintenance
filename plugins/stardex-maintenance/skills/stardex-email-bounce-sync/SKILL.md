---
name: "stardex-email-bounce-sync"
description: "Scan my recent Stardex email activity and Gmail for bounced emails and candidates replying from a different address, then fix their Stardex emails and stars."
---

# Stardex email bounce and reply sync

> **Inside stardex-weekly-maintenance:** do not ask the user anything during the run. Take the safe default (no change) for anything unclear and return it in a Questions list with evidence and 2 to 3 options, one marked (recommended).

## Scope: the running recruiter's own candidates only
First identify the user's Stardex team member id (`get-clerk-user-data` or `list-team-members`, matched by the user's email). Only act on evidence that belongs to this user:
- **Email:** Stardex email and email_response activities where the activity owner is the user (`activity_owner_ids_included [user id]`), and the user's own Gmail inbox.
- **Scorecards:** only scorecards the user created (filter or check the scorecard's author / created-by team member against the user id).
- **Call transcripts:** only meeting recordings the user hosted or owns (check the recording's owner / host against the user).
- **Calendar:** only events on the user's own calendar.
- **Pipeline:** only jobs where the user is on the job team.
Skip any evidence authored by other recruiters, even when it is visible. A candidate shared with another recruiter can still be updated, but only from this user's own evidence. In the report, never list another recruiter's candidates as unmatched or flagged.

Use when the user asks to sync bounces, fix bounced emails, catch replies from new addresses, or clean up emails based on their outreach (not a specific Stardex list). Default window: the past 7 days, or since the last run if the user says so. Report concisely, no em dashes.

## Step 1: Identify the user
- Find the user's Stardex team member id (get-clerk-user-data or list-team-members, match by the user's email).
- Use the user's Gmail (Gmail connector) for their inbox.

## Step 2: Collect signals

### A. Bounces
- Gmail: search_threads for the window with queries like `from:(mailer-daemon OR postmaster) newer_than:7d` and `subject:("Undeliverable" OR "Returned mail" OR "Delivery Status Notification" OR "Address not found")`. From each, extract the failed recipient address (look for `Recipient Address:`, `<addr>... User unknown`, `wasn't found at`, `account ... is inactive`, `550 5.1.1`).
- Stardex: search-persons with activity_types_included ["email"] and activity_owner_ids_included [user id] in the date range, then get-person-activities type email to find status "bounced". Also check email_response activities whose from_email is a mailer-daemon/postmaster (DSN notices).
- Treat only permanent failures (5.x.x, user unknown, inactive, address not found, group requires authentication) as bounces. Ignore temporary deferrals (4.x.x) and auto-replies.

### B. Replies from a different address
- Stardex: search-persons with activity_types_included ["email_response"] and activity_owner_ids_included [user id] in the date range. For each response, compare email_details.from_email (case-insensitive) with the person's stored emails.
- Gmail: search_threads for replies to the user's outreach in the window (`in:inbox newer_than:7d -from:me` on threads the user started). For each sender not matching a Stardex email, look up the person: search-persons by email first, then by name from the signature or the original recipient address.
- Also catch explicit redirects in reply text or auto-replies: "reach me at", "my personal email is", "please use", "cc'ing my gmail". Extract the new address.

### C. Wrong person and opt-outs
- Replies saying "wrong person", "not me", "you have the wrong email", "stop emailing": the address belongs to someone else.
- Replies asking to be removed or unsubscribed: opt-out.

## Gmail is required
Gmail is a primary source, not optional. Never act on Stardex logged activity alone.
- **Search two ways:** (1) inbox-wide for the window, e.g. `newer_than:7d -from:me` plus any skill-specific queries below; (2) per candidate, for every Stardex person this skill is about to change or flag, search by each of their email addresses and full name (`from:<email> OR to:<email>`, `"<First Last>"`).
- **Read full threads:** open every thread you act on with `get_thread` (PLAIN_TEXT) and read the latest messages. `search_threads` shows only the oldest few messages, so never decide from search results alone.
- **Gmail vs Stardex:** when they disagree, the most recent dated evidence wins.
- **Gmail unavailable** (not connected, or not the user's Omna work inbox): make no changes that would depend on email evidence, and report "Gmail not checked" at the top. Changes based only on scorecards or call transcripts can still go ahead.
- **Show it:** every action and flag lists its sources (e.g. "Gmail 2026-10-20 + Stardex"), and the report says how many Gmail threads were read.

## Step 3: Decide per person
Match each signal to a Stardex person (search-persons by email, then by name plus company). If no confident match, list it as unmatched; do not guess.

Apply these rules (firm formats: McKinsey first_last@mckinsey.com, Bain first.last@bain.com, BCG lastname.firstname@bcg.com):
- **Bounced address:** unstar it. Remove it if it is a college address, a firm-format variant (.org, external, first.last for McKinsey/BCG, bain.de), or a generic address (scott@bcg.com). Otherwise keep it unstarred. Star the next best email: an address they have replied from, else a name-matched personal email that has not bounced, else the correct firm-format email (add a guess if missing and the last name is known).
- **Reply from a new address (or explicit redirect):** add the address (type personal if gmail/yahoo/outlook/icloud etc., else work) and star it. Keep the old address unstarred unless it bounced.
- **Reply from an existing but unstarred address:** star it.
- **BCG reply from first.last@bcg.com:** keep it starred and flag it instead of swapping to lastname.firstname.
- **Wrong person:** remove the address that reached the stranger (and any other address that clearly belongs to someone else), star the next best email, and flag it.
- **Opt-out:** do not change emails; flag it (and note if do_not_contact is not yet set).
- **Everything bounced, nothing to guess:** add to a no-working-email list.

## Step 4: Execute
- Show the user the planned changes first if there are more than ~20 or any removals of personal emails; otherwise proceed.
- Back up each person's current emails before writing.
- Apply with the bulk tools in "Stardex write rules" below (add, remove, mark bounced, star, read back).

## Step 5: Report
Short sections:
- **Bounces fixed:** Name: bounced address -> new starred address.
- **New addresses from replies:** Name: added and starred address (and where it came from).
- **Wrong person / opt-outs:** flags for the user to act on.
- **No working email:** names (also save as CSV and send).
- **Unmatched:** signals that could not be tied to a Stardex person.

## Stardex write rules (bulk email tools)
Use the dedicated bulk tools; each takes up to 100 rows per call and reports failures per row. Batch all people in a run together.
- **Mark bounces:** `set-persons-email-bounced` with `[{person_id, email, is_bounced: true}]`. The address stays on the person and campaigns skip it. Use `is_bounced: false` only to clear a mark set by mistake. Do not change `contact_data_type` to "bounced".
- **Remove addresses:** `delete-persons-emails` with `[{person_id, email}]`, only for addresses the rules say to remove (wrong person, junk/generic, firm-format variants, bounced college addresses). Cannot be undone: save each person's current emails to a backup file first. To stop emailing an address but keep it, mark it bounced instead.
- **Set stars:** `set-persons-preferred-email` with `[{person_id, email}]`. Removing a starred address leaves no star, so always set the new star after removals.
- **Add addresses:** the only time to use `update-person` `emails` is to add a new address (it replaces the whole list, so send every existing address plus the new one, unchanged).
- **Order per run:** add new addresses, then remove, then mark bounced, then set stars, then read each person back with `get-person-by-id` and confirm the star and bounce flags.
- **Gmail ignores dots:** first.last@gmail.com and firstlast@gmail.com are the same inbox; never add a duplicate.
- **No usable email left:** log the person as "No working email" and say in the report to exclude them from sends.
