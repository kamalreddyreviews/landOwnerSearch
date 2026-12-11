# Handoff: RERA land owner scraping (Hyderabad)

## Goal
For each project the queue gives you, collect the **land owner details** from its **Telangana RERA** filing (https://rerait.telangana.gov.in/SearchList/Search) and send them back as JSON: a list of project objects (several when a project is filed as several RERA registrations). The queue lives in Supabase; helpers reach it with `lo_api.py` from the helper kit. Results get merged into the main dataset later, so **follow the format exactly**.

## Setup
1. Install the **Claude in Chrome** extension, signed in to the same Claude account as Claude Code, and Python 3.
2. Unzip the helper kit you were sent (it includes your personal key in `.env`), open a Claude Code session in it and type `/scrape`. Its README.md has the step-by-step version.

## Output format (a list of project objects)
A JSON **array** with one object per project:

```json
[
  {
    "project": "EXAMPLE TOWERS",
    "searched_as": "Example Towers",
    "builder": "EXAMPLE BUILDERS LLP",
    "location": "Puppalaguda, Gandipet, Ranga Reddy",
    "approved": "25/05/2022",
    "completion": "28/04/2028",
    "project_type": "Residential",
    "litigation": "No",
    "survey_numbers": "340",
    "land_area_sqm": "31438",
    "towers": "5",
    "rera_no": "P02400001234",
    "popular_name": "Example Towers by Example",
    "also_known_as": ["Example Kokapet Towers"],
    "members": [
      {"name": "PERSON A", "role": "Authorized Signatory"},
      {"name": "PERSON B", "role": "Partner"}
    ],
    "owners": [
      {"name": "OWNER ONE", "type": "Individual", "arrangement": "AreaShare", "address": "Not given on RERA"},
      {"name": "OWNER TWO", "type": "Company", "arrangement": "RevenueShare", "address": "Plot No 12, Example Colony"}
    ],
    "source_url": "https://rerait.telangana.gov.in/PrintPreview/PrintPreview?q=...",
    "scraped_on": "2026-12-02"
  }
]
```

Field rules:
- **`project`, `builder`:** copy exactly as RERA shows them, in upper case. `searched_as` is the name from the queue.
- **`location`:** `"Locality, Mandal, District"` taken from the Address Details section.
- **Dates:** keep `DD/MM/YYYY` as shown.
- **`owners`:** one entry per row of the **Promoter (Land Owner / Investor) Details** table. `address` is the "Other Details" column; if it is `NA` or `.`, write `"Not given on RERA"`.
- **No land owners:** if the filing answers **No** to "Are there any Promoter (Land Owner/Investor)…", set `"owners": []`.
- **`members`:** the Member Information table (directors, partners, authorized signatory).
- **`rera_no`:** the project's RERA registration number (`P0` followed by 10 digits). Detail pages don't show it, so take it from the person, the certificate, or a web search for the project, and write `""` if you can't find it.
- **`popular_name`:** the name buyers and listing sites actually use, when it differs from the RERA name (for example RERA "WEST BROOK" is **Cybercity Westbrook**). The site shows it as the title. Write `""` if people use the RERA name.
- **`also_known_as`:** a couple of other names people search by (builder + project, a short form, a common misspelling). Use `[]` if there are none.
- To find these, search the web for the RERA number, or for the project name plus builder and locality. Use a RERA number only if several listing sites agree on it.
- **No phone numbers:** never store phone numbers from a filing, even when it lists one.
- **Valid JSON:** write the file with Python's `json` module (`indent=2`, `ensure_ascii=False`), adding to the array after every project. Re-read the file before each write so nothing is lost.

## Workflow per project
1. **Search:** open the RERA search page in Chrome and type a short, distinctive word into **Project Name**, for example `Vyoma`, not `My Home Vyoma`. If the person gives a RERA number, type it into **TelanganaRERA Project / Agent Registration Number** instead (it finds exactly one project). If the project is filed under a different company, search **Promoter Name** (for example Raghava Wave is filed under VENTURA ESTATE DEVELOPERS).
2. **CAPTCHA:** the search needs a CAPTCHA, and **the person types it**. Claude must never solve, read, bypass or script it. Claude doesn't wait for the person to say "done": it checks the page every 15 seconds for results (see "Waiting for the CAPTCHA" in the helper kit's CLAUDE.md). If the person typed it but forgot to press Search, Claude may click Search.
3. **Results:** moving between result pages (Next) and opening a project's **View** link need **no CAPTCHA**. So one broad search (such as `Prestige` or `Aparna`) can cover several projects. Clicking Next reloads the page, so read each page in a separate step.
4. **Detail page:** open the **View** link (a `PrintPreview?q=...` page) and run the snippet below to extract the fields.
5. **Save:** write the list to `result.json`, send it with `lo_api.py submit` (or `notfound` / `skip` with a note), delete the file, give the person a short summary, then take the next item and ask for the CAPTCHA.

### Extraction snippet (run on the detail page)
```js
const t=document.body.innerText;
const grab=(a,b)=>{const i=t.indexOf(a); if(i<0) return null; const j=b?t.indexOf(b,i+a.length):-1; return t.slice(i, j>0?j:i+800);};
const pname=(t.match(/Project Name\n(.+)\nProject Status/)||[])[1];
const oi=t.indexOf('Promoter(Land Owner/ Investor) Details'); const oj=t.indexOf('Project Details',oi);
({pname,
  promoter: grab('Promoter Information','PAN Number'),
  members:  grab('Member Information','Project Information'),
  project:  grab('Approved Date','Is the project'),
  land:     grab('Sy.No/TS No.','Boundaries East'),
  address:  grab('Address Details\nState','Pin Code'),
  owners: oi<0?[]:t.slice(oi,oj).split('\n').filter(l=>pname&&l.startsWith(pname+'\t')).map(l=>l.split('\t').slice(1).join(' | '))})
```
Each owner line comes back as `name | type | arrangement | office number | other details`. **Drop the office number**, because it is sometimes a phone number.

### Lessons learned
- **Name variants:** RERA names often differ from marketing names. Examples: "Fortune Grande" is **FORTUNE SURAJ BHAN GRANDE**, "DSR Altitudes" is **ALTITUDES BY DSR**, and "Raghava Cinq" is just **CINQ**. If the exact name isn't found, try one distinctive word, or search the builder in **Promoter Name**.
- **4 characters minimum:** RERA rejects Promoter or Project Name searches shorter than 4 characters (a browser pop-up the person must click OK on). For short names add a space, e.g. `GHR ` or `DSR `.
- **Several matches:** if several projects match, pick the one that fits the item's name, area and notes, in Hyderabad (Ranga Reddy, Hyderabad, Medchal or Sangareddy districts). Apartments, villas and **plotted developments** are all in scope; skip projects in other districts and purely commercial ones.
- **Sweeps fill the same details as single projects:** for every filing kept in a builder sweep, fill `rera_no`, `popular_name` and `also_known_as` too (web search "<project> <builder> RERA"; listing sites show the P0 number and the name buyers use). Never leave them blank just because it is a sweep; write `""` only after looking.
- **Completion date 2025 or later only:** in builder sweeps, add a filing only if its completion date (the Revised Proposed Date of Completion when given, else the Proposed Date of Completion) is in **2025 or later**. Older filings are finished projects: skip them and list them in the submit note.
- **Not found:** if a project can't be found after 2 tries, note it and move on.
- **Pace:** go slowly. This is a government site, so don't fire requests in a tight loop.

## Queue
The queue is the `rera_queue` table in Supabase. Items arrive three ways: the owner adds them, a site search finds
nothing, or a visitor uses "Request a project". The owner approves or rejects each one in the site's dashboard.
Helpers only see approved items, one at a time, through `lo_api.py next`.
- **search_by** says which RERA field to fill: `rera_no` → TelanganaRERA Project / Agent Registration Number, `name` → Project Name, `promoter` → Promoter Name. **search_term** is what to type.
- **Status:** `proposed` → `approved` → `in_progress` (claimed by a helper; back to approved after 6 hours) → `scraped` → `done` (the owner loaded it), or `rejected` / `not_found` / `skipped`.

## Rules
- The JSON holds names and addresses of private individuals. Keep it private and send it only to the person who asked for it.
- Never solve or get around the CAPTCHA.

---

## Starting a session
In the helper kit folder, type `/scrape` (or `/scrape 5`, or `/scrape status`). The command and the kit's CLAUDE.md carry the steps above.

---

