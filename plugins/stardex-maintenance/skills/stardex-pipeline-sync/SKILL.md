---
name: "stardex-pipeline-sync"
description: "Sync a Stardex job's candidate stages with the real pipeline tracked in email, client ATS (Ashby etc.), Slack, calendar or sheets. Use for 'update Stardex for [search]', 'sync the [client] pipeline', 'make sure Stardex stages are right'."
---

# Stardex Pipeline Sync

> **Inside stardex-weekly-maintenance:** do not ask the user anything during the run. Take the safe default (no change) for anything unclear and return it in a Questions list with evidence and 2 to 3 options, one marked (recommended).

## Scope: the running recruiter's own candidates only
First identify the user's Stardex team member id (`get-clerk-user-data` or `list-team-members`, matched by the user's email). Only act on evidence that belongs to this user:
- **Email:** Stardex email and email_response activities where the activity owner is the user (`activity_owner_ids_included [user id]`), and the user's own Gmail inbox.
- **Scorecards:** only scorecards the user created (filter or check the scorecard's author / created-by team member against the user id).
- **Call transcripts:** only meeting recordings the user hosted or owns (check the recording's owner / host against the user).
- **Calendar:** only events on the user's own calendar.
- **Pipeline:** only jobs where the user is on the job team.
Skip any evidence authored by other recruiters, even when it is visible. A candidate shared with another recruiter can still be updated, but only from this user's own evidence. In the report, never list another recruiter's candidates as unmatched or flagged.

Brings one Stardex job's pipeline in line with where candidates actually are, for any Omna recruiter on any search. Run one search at a time.

## Step 1: Identify the search and the sources (ask first)

Ask the recruiter, in one AskUserQuestion call (or plain text if unavailable):

1. **Which search?** Client + role (e.g. "CSW AI Ops Lead"). If they already named it, skip.
2. **Where is candidate progress tracked?** multiSelect, options:
   - Email (Gmail): intros, client update threads, candidate replies
   - Client ATS (Ashby, Greenhouse, Lever, etc.)
   - Slack channel (shared client channel or internal)
   - Other (calendar, Granola notes, Google Sheet tracker)
3. If Slack or a sheet was chosen, ask for the channel name or sheet link. If a client ATS was chosen, ask which one.

## Step 2: Get access to each source

For each source chosen, check access before reading anything:

- **Gmail / Google Calendar / Slack / Google Sheets / Granola**: load the tools with ToolSearch (e.g. `+gmail search`, `+slack read`). If a tool loads, access is fine.
- **Client ATS (Ashby etc.)**: call SearchMcpRegistry with the ATS name. If a connector exists and isn't connected, call SuggestConnectors and wait for the recruiter. If none exists, offer two fallbacks: (a) the recruiter exports the pipeline (CSV) or pastes a screenshot, or (b) Claude reads it through the browser if they're signed in.
- Anything that can't be reached: say so in one line and continue with the sources that work. Never stop the whole sync because one source is missing.

## Step 3: Pull the Stardex job

1. `search-jobs` with a vector_search for the client + role, `is_archived=false`, `include=["pipeline_stages"]`. Confirm the job if more than one matches. If the user is not on that job's team, stop and say so.
2. `list-job-candidates` (paginate by 100 until `meta.total` is covered). This gives candidate_id, name and current stage compactly. Prefer it over search-persons, whose output is very large.
3. Note the job's stage list and IDs. Omna's standard order is: Sourced → Responded → Contacted → Omna Screen → Pending Candidate Interest → Confirmed Interest → Shared with Client → Client First Interview → Follow Up Interviews → Finals → Offer → Hired, plus Rejected.

## Step 4: Build the true pipeline from the sources

**Email (Gmail): required for every candidate**
Gmail is the primary source for candidate stages. Never decide a stage from Stardex logged activity alone.
- **Per candidate:** for every candidate on the job past Contacted, and every candidate with activity in the window, search Gmail by each of their email addresses and their full name: `from:<email> OR to:<email>` and `"<First Last>"`. Open every matching thread with `get_thread` (PLAIN_TEXT) and read the latest messages. `search_threads` shows only the 5 oldest messages per thread, so never conclude from search results alone.
- **Per client:** also search the client name, the outreach subject line and the client domain (`from:@client.com OR to:@client.com`) over the search's lifetime, for intro threads, the client update thread ("[Client] <> Omna Search Update"), cal.com booking confirmations and "not moving forward" notes.
- **Referrals:** while reading candidate threads, note anyone a candidate refers (named, cc'd, forwarded or introduced). Then search Gmail for that person's email or name over the window to see whether they replied or wrote to the recruiter themselves (see the Referrals rule in Step 5).
- **Gmail vs Stardex:** when they disagree, the most recent dated evidence wins. Gmail is usually more current than what was logged in Stardex.
- **Gmail unavailable:** if Gmail cannot be reached or is not the user's work inbox, do not change any stage for that job. Report "Gmail not checked, no stage changes made" instead of falling back to Stardex.

**Slack**: read the channel history since the last client update and note candidate mentions and decisions.

**Client ATS**: take its stage per candidate as authoritative for client-side stages (interviews, offer, rejection by client).

**Calendar / Granola**: confirm scheduled screens and interviews and what was decided.

For every candidate, record: name, evidence (source + date), the true stage, and which sources were checked (Gmail, Stardex, Calendar, Slack, ATS). Gmail must appear for every candidate whose stage is changed.

## Step 5: Map to Stardex stages

| Evidence | Stardex stage |
|---|---|
| Outreach sent, no reply | Contacted |
| Replied with interest, wants to learn more, call not booked yet | Omna Screen |
| Omna call booked but not yet happened | Omna Screen |
| Omna call happened, waiting on candidate to confirm | Pending Candidate Interest |
| Omna call happened AND candidate confirmed they want to proceed, not yet sent to client | Confirmed Interest |
| Resume/profile sent to client, or intro made but no interview scheduled | Shared with Client |
| First client interview scheduled or done | Client First Interview |
| Second round, deep dive, or onsite scheduled or done | Follow Up Interviews |
| Final round | Finals |
| Offer extended | Offer |
| Accepted | Hired |
| Withdrew, declined, comp/location/timing mismatch | Rejected, reason "Rejected by candidate" |
| Client passed | Rejected, reason "Rejected by client" |
| Omna decided not to advance | Rejected, reason "Rejected by us" |

Rules:
- **Confirmed Interest needs proof the Omna call happened:** a scorecard, a call transcript, a calendar event in the past, or a post-call email. Interest before the call ("want to learn more", "happy to chat", "let's set up a call") is always Omna Screen, however keen they sound. If unsure whether the call happened, use Omna Screen and note it.
- Only move a candidate **forward**, unless the evidence is a rejection or withdrawal. Never move someone backward without asking.
- **Don't reject someone just for going quiet.** List them under "Your call" instead.
- Candidates in the pipeline who appear in the sources but **aren't on the Stardex job**: find them with `search-persons` by name (check email/LinkedIn to confirm it's the right person), then add them with `update-person` (id + job_id). Use `create-person` with a linkedin_url only if they don't exist at all.
- **Referrals.** When a candidate on the job refers someone (names them, cc's them, forwards the role or makes an intro), act only once the **referred person replies to the recruiter or starts their own conversation** about this search (email reply, new email, booked call). A referral alone, with no reply from the referred person, changes nothing and is not flagged.
  - Find them with `search-persons` by email first, then name + LinkedIn; confirm it's the right person. Use `create-person` (with linkedin_url if known, enrich_record true) only if they don't exist. If there's no email or LinkedIn to confirm who they are, don't create anyone; add it to the Questions list.
  - Add them to the same job with `update-person` (id + job_id), then set the stage from **their own** engagement using the table above (e.g. replied wanting to learn more = Omna Screen). Never copy the referrer's stage.
  - Add a note on the referred person with `create-person-activity` (note): "Referred by <Referrer name> for <job> (email, YYYY-MM-DD)."
  - If it's unclear which job they were referred for (several open searches, or a general "I know some people"), change nothing and add it to the Questions list.
  - Report and log it as "Added to job" with Notes "Referral from <Referrer>".
- Candidates on the Stardex job beyond Contacted with **no evidence in any source**: don't change them. List them under "Your call."
- If a mapping is genuinely ambiguous (e.g. an onsite where the job uses a different interview structure), pick the most reasonable stage, keep it consistent with similar candidates, and note it.

## Step 6: Show the diff, then apply

Show the recruiter a short table before writing anything:

| Candidate | Stardex now | Should be | Evidence | Sources checked |

If the recruiter already asked Claude to "update" or "fix" Stardex, apply the changes straight away and report afterwards. Otherwise ask once ("Apply these N changes?") and apply on yes.

To apply:
- `update-candidate-stage` with candidate_id + stage_id. For Rejected, call `list-rejection-reasons` first, pass `rejection_reason_id`, and put a short `reason_text` from the evidence (e.g. "Withdrew 10/8 - relocating to NYC"). If the recruiter gives no reason, leave it blank and offer to add one.
- For newly added candidates, move them with `update-candidate-stage` using job_id + candidate_name + stage_name.
- Run independent updates in parallel.

## Step 7: Verify and report

Re-pull the job (`search-persons` with job_id, excluding Sourced and Contacted) and check every change landed. Then report in this format, briefly:

- **Moved**: Name: Old → New (one-line reason)
- **Added**: Name, stage
- **Already correct**: names, grouped by stage
- **Your call**: quiet candidates and any with no evidence, with a suggested action

Also flag any loose end found along the way that needs a human reply, e.g. a candidate who emailed asking about a meeting.

## Notes

- Never send emails or Slack messages as part of this skill. It only reads sources and writes to Stardex.
- Never archive candidacies. Use the Rejected stage.
- Through MCP, stage changes only trigger Stardex automations set to run on API/MCP changes. Mention this if the recruiter relies on stage-triggered automations.