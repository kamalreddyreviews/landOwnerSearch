# RERA helper kit

Thanks for helping. Claude looks up Hyderabad projects (apartments, villas and plots) on the Telangana RERA website in your Chrome
and sends the results to the Land Owner Search queue. **You only type the CAPTCHA** each time it asks.

## One-time setup
1. Install:
   - [Claude desktop app](https://claude.ai/download), signed in (Claude Code needs a paid plan).
   - [Google Chrome](https://www.google.com/chrome/) with the [Claude in Chrome extension](https://claude.ai/chrome),
     signed in to the same Claude account.
   - [Python 3](https://www.python.org/downloads/) (Windows: tick "Add python.exe to PATH" in the installer).
2. Unzip this kit into a folder, e.g. `Documents\rera-helper`. Keep the `.env` file in it: it holds your personal
   key. Don't share it with anyone.
3. Check it works: open a terminal in the folder and run `python lo_api.py status` (Mac: `python3`).
   It should show your name and how many projects are waiting.

## Each time
1. Open Chrome in the **workyyy** profile and leave it open.
2. In the Claude desktop app, open the **Code** tab and start a session in the kit folder.
3. Type `/scrape` (or `/scrape 5`, or `/scrape status`).
4. Claude works only in the Chrome profile named **workyyy** on this computer: keep Chrome open in that profile,
   with the Claude extension signed in. If it can't find it, Claude asks you to open it.
5. When Claude says so: **type the CAPTCHA in Chrome and press Search.** Claude checks the page every 15 seconds and
   carries on by itself; you don't need to type anything in Claude.
6. Stop whenever you like. The projects are given out by the queue, so you always continue where you left off,
   and new ones appear as they get approved.

Claude uses only the Chrome on your computer. If the extension asks to allow rerait.telangana.gov.in, allow it.
If Claude ever opens tabs on another computer, stop the session.

## Rules
- Only you type CAPTCHAs. Never use a CAPTCHA-solving tool or service.
- Results contain people's names and addresses. They go only to the queue; don't copy or share them anywhere.
- Your key works only for this queue. If it stops working ("invalid_key"), message Kamal.

## Problems
- `python` not found: reinstall Python with "Add to PATH" ticked, or try `py lo_api.py status`.
- Claude can't reach Chrome: open Chrome, check the Claude extension is signed in, start a new session.
- RERA site down or slow: stop and try later.
