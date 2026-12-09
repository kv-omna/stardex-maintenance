---
name: "stardex-email-cleanup"
description: "Clean up emails on a Stardex list in batches: fix MBB firm email formats, remove junk, pick the right starred email, and flag people with no working email."
---

# Stardex email cleanup

> **Inside stardex-weekly-maintenance:** do not ask the user anything during the run. Take the safe default (no change) for anything unclear and return it in a Questions list with evidence and 2 to 3 options, one marked (recommended).

Use when the user asks to clean up, audit or fix emails for a Stardex list (usually an MBB talent list). Work in batches of 100 and report after each batch. No em dashes in reports.

## Inputs
- Stardex list id or name (look up with search-lists if only a name is given).
- Any rule changes the user states in the conversation override the rules below.

## Firm email formats
- McKinsey: first_last@mckinsey.com. Remove .org, external.mckinsey.com, first.last@ and other variants once a first_last address exists. Hyphenated surnames keep the hyphen (pedro_little-siebold@).
- Bain: first.last@bain.com. Remove non-.com Bain domains (bain.de etc.) and replace with the .com version.
- BCG: lastname.firstname@bcg.com (hyphens dropped: adamshull.caleb). Swap or remove non-compliant BCG addresses (first.last, lastnamefirstname, initials, talent.acquisition aliases, generic like scott@ or jb@). EXCEPTION: if the person replied from a first.last BCG address, keep it starred and flag it to the user instead of swapping.
- Generic firm addresses with no name (john@mckinsey.com, max@bcg.com, t@bain.com) are junk: remove.

## Name check and junk removal
- Remove personal emails that clearly belong to someone else (different first or last name, e.g. a Mary Chang address on May Chen, a Daniel Williams address on Dan Ennis, another person's old employer address).
- Remove addresses a stranger replied from saying they are the wrong person, plus blank email entries.
- Ambiguous personal emails (handles, initials, nicknames) are kept but may be unstarred.

## Starring rules (in priority order)
1. Any address the person has replied from stays starred (personal, college or work). If an auto-reply or reply names a new personal address ("reach me at x@gmail.com"), add it and star it.
2. Otherwise star a reliable personal email: one that looks right (contains the name, a clear nickname or matching initials) and has not bounced.
3. Otherwise star the correctly formatted firm email, adding a guess in the firm format if none exists.
- Do not blindly flip people whose work email is already starred if a personal email also exists; only flip when the work email was not replied from and the personal one has not bounced.
- College emails: if starred and never replied from, remove and replace the star with the work or personal email. Unstarred college emails can stay.
- Bounced addresses: unstar. Remove them if they are college or firm-variant addresses; otherwise keep unstarred.
- If the person has left the firm (current company is not the firm), remove firm addresses and star their personal email if they have one.

## Gmail is required
Gmail is a primary source, not optional. Never act on Stardex logged activity alone.
- **Search two ways:** (1) inbox-wide for the window, e.g. `newer_than:7d -from:me` plus any skill-specific queries below; (2) per candidate, for every Stardex person this skill is about to change or flag, search by each of their email addresses and full name (`from:<email> OR to:<email>`, `"<First Last>"`).
- **Read full threads:** open every thread you act on with `get_thread` (PLAIN_TEXT) and read the latest messages. `search_threads` shows only the oldest few messages, so never decide from search results alone.
- **Gmail vs Stardex:** when they disagree, the most recent dated evidence wins.
- **Gmail unavailable** (not connected, or not the user's Omna work inbox): make no changes that would depend on email evidence, and report "Gmail not checked" at the top. Changes based only on scorecards or call transcripts can still go ahead.
- **Show it:** every action and flag lists its sources (e.g. "Gmail 2026-10-20 + Stardex"), and the report says how many Gmail threads were read.

## Workflow per batch
1. Fetch: search-persons with list_ids_included, sort_by created_at asc, limit 100, created_at_gte = previous batch's last created_at + 0.1s. Large results save to a file; parse with python. Skip ids already processed (keep a done_ids file).
2. Classify each person's emails (firm_ok, firm_bad, college, personal_match, personal_mismatch, other_work, invalid) and auto-plan the firm format fixes.
3. Reply check: run search-persons with activity_types_included ["email_response"] over the batch's created_at range. Only people in that result can have replies. For those under review, call get-person-activities type email_response limit 1 to see from_email. Mailer-daemon results are bounces, not replies. Then search Gmail per person in the batch who is under review (by each stored email and full name) for replies, auto-replies naming a new address, and bounces that Stardex did not log.
4. Bounce check: get-person-activities type email limit 1 (status "bounced") for starred personal emails you are unsure about.
5. Build the plan: for each person, list of emails to drop, emails to add, and the email to star. Back up original emails to a file before writing.
6. Execute with the bulk tools in "Stardex write rules" below, batching the whole batch of 100 people per call.
7. Mark the batch ids done and report.

## No-working-email list
Maintain a CSV (Name, Firm, Status, Notes, Batch) of people with no email at all, only bounced emails, or only junk, where no firm-format guess was possible (usually no last name or an unclear compound surname). People who got a guessed email are NOT on this list. Send the CSV at the end or when asked.

## Flag, don't change
- Do-not-contact or opt-out requests (note the reason).
- Engaged candidates and what they said (e.g. relocation limits, timing), and any new personal email mentioned in a thread that isn't in Stardex.
- People who left the firm.
- BCG people who replied from first.last.

## Batch report format
Short bullets: batch number, count and firm mix, number updated, notable flags (replies, bounces, junk removed, college swaps, guesses added, no-email additions), then the next batch start point.

## Stardex write rules (bulk email tools)
Use the dedicated bulk tools; each takes up to 100 rows per call and reports failures per row. Batch all people in a run together.
- **Mark bounces:** `set-persons-email-bounced` with `[{person_id, email, is_bounced: true}]`. The address stays on the person and campaigns skip it. Use `is_bounced: false` only to clear a mark set by mistake. Do not change `contact_data_type` to "bounced".
- **Remove addresses:** `delete-persons-emails` with `[{person_id, email}]`, only for addresses the rules say to remove (wrong person, junk/generic, firm-format variants, bounced college addresses). Cannot be undone: save each person's current emails to a backup file first. To stop emailing an address but keep it, mark it bounced instead.
- **Set stars:** `set-persons-preferred-email` with `[{person_id, email}]`. Removing a starred address leaves no star, so always set the new star after removals.
- **Add addresses:** the only time to use `update-person` `emails` is to add a new address (it replaces the whole list, so send every existing address plus the new one, unchanged).
- **Order per run:** add new addresses, then remove, then mark bounced, then set stars, then read each person back with `get-person-by-id` and confirm the star and bounce flags.
- **Gmail ignores dots:** first.last@gmail.com and firstlast@gmail.com are the same inbox; never add a duplicate.
- **No usable email left:** log the person as "No working email" and say in the report to exclude them from sends.
