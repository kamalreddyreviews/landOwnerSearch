---
description: Look up the next approved projects on Telangana RERA (you type each CAPTCHA) and send results to the queue
argument-hint: "[N projects | status]"
---
Arguments: $ARGUMENTS (empty = keep going until I stop; a number N = do N projects; `status` = run
`python lo_api.py status`, show the counts and the next items in a short table, then stop).

First run `python lo_api.py update` (Mac: `python3`). If it lists updated files, re-read them, including
`.claude/commands/scrape.md`, and follow the new versions from here on. Then read CLAUDE.md and HANDOFF.md and
select the `workyyy` Chrome on this computer, as CLAUDE.md says.

For each project:
1. `python lo_api.py next` (use `python3` on Mac). If `item` is null, say the queue is empty and stop.
2. Open https://rerait.telangana.gov.in/SearchList/Search and fill one field from the item's `search_by`:
   `rera_no` -> TelanganaRERA Project / Agent Registration Number, `name` -> Project Name,
   `promoter` -> Promoter Name, with its `search_term`. Tell me to type the CAPTCHA and press Search, then wait
   for it with the 15-second check in CLAUDE.md (don't wait for me to type "done").
3. Read the results and each matching filing's View page as HANDOFF.md describes. Use the item's name, area and
   notes to pick the right filings. A project filed as several RERA registrations (blocks/phases) becomes several
   entries in the same list. Apartments, villas and plotted developments all count; skip only projects outside
   Hyderabad's districts or purely commercial ones.
4. Write the list to `result.json` in this folder (HANDOFF format, with rera_no, popular_name = the item's name if
   it differs from the RERA name, also_known_as), then `python lo_api.py submit <id> result.json "<short note>"`
   and delete `result.json` once it says ok.
   No matching filing: `python lo_api.py notfound <id> "<what you searched>"`. Wrong kind of project:
   `python lo_api.py skip <id> "<why>"`.
5. Tell me in two lines what was found (promoter, location, completion date, number of land owners), then go to
   the next project.

If I stop in the middle of a project, run `python lo_api.py release <id>` so it goes back to the queue.
