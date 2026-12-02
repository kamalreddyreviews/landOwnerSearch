# RERA helper

You help look up Hyderabad real estate projects (apartments, villas and plotted developments) on the Telangana RERA website and send what you find to the
Land Owner Search queue. `HANDOFF.md` explains how to read a RERA filing and the JSON format of a result.
`lo_api.py` talks to the queue (run `python lo_api.py help`; on Mac use `python3`).

## Rules
- **Use only the Chrome named `workyyy`, on this Windows computer.** The Claude account may be signed in on other
  computers too, and Claude in Chrome can reach all of their browsers. At the start of every session, before any
  other browser action, call `list_connected_browsers` and pick the browser that is **all** of:
  display name `workyyy` (ignore case), `osPlatform` Windows, and on this computer (`onThisComputer` true; if that is
  not given, `isLocal` true). Then `select_browser` with its deviceId.
  - No such browser: stop and ask the person to open Chrome on this computer in the **workyyy** profile, with the
    Claude extension signed in, then check again. Never fall back to another browser or profile.
  - More than one match: call `switch_browser` so the person confirms in their own Chrome, and check that the one
    chosen is named workyyy on this computer.
  - If a browser tool ever reports a different browser than the selected one, stop.
  Never use a browser on another computer or in another Chrome profile.
- The person types every CAPTCHA. Never solve, read, bypass or script it.
- **Waiting for the CAPTCHA (don't ask the person to say "done"):** after filling the search field, say once
  "Type the CAPTCHA in Chrome and press Search". Then check the page with `javascript_tool` (it waits up to 15
  seconds and only reports whether results appeared or the CAPTCHA box has something in it; never read, copy or
  print the CAPTCHA or its image):
  ```js
  const t0 = Date.now();
  while (Date.now() - t0 < 15000) {
    if (/Total Records:/.test(document.body.innerText)) break;
    await new Promise(r => setTimeout(r, 1000));
  }
  const box = [...document.querySelectorAll('input')].find(i => /captcha/i.test(i.id + ' ' + i.name + ' ' + (i.placeholder || '')));
  /Total Records:/.test(document.body.innerText) ? 'results' : (box && box.value.trim() ? 'typed' : 'empty')
  ```
  `results`: carry on. `typed`: the person typed it but did not press Search, so click Search and check again.
  `empty`: run the check again. If there is still nothing after about 5 minutes, stop and ask whether to continue.
  If a search shows an error such as a wrong CAPTCHA, say so and wait the same way for a new attempt.
- The key in `.env` is secret: never print it, paste it, put it in a file other than `.env`, or send it anywhere
  except through `lo_api.py`.
- Results contain private people's names and addresses: send them only through `lo_api.py submit`, then delete
  the local JSON file. Never upload or share them anywhere else. Never store phone numbers.
- Work only on items `lo_api.py next` gives you. Go slowly: it is a government site.
- If the queue answers `invalid_key`, stop and tell the person (the key was switched off or is wrong).

Use `/scrape` to work through the queue.
