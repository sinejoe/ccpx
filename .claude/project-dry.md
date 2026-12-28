# Project DRY Notes

> Read this file before scanning the repo for config, credentials, connection info, or "how do
> I run X" answers. Update it whenever you learn something new that belongs here. Never write
> actual secret values - locations/references only.

## Overview

`ccpx.fyi` — a static, single-page crossword player for the Charleston City Paper's weekly
Jonesin' crossword. No framework, and no server beyond one tiny Pages Function for usage counts
(`functions/api/e.js`): `index.html` is one self-contained HTML/CSS/JS
file that fetches puzzle data as JSON at runtime. Puzzle data lives in `puzzles/<date>.json`
(+ `puzzles/index.json` as the newest-first manifest). `build.js` (Node, `npm run build`)
minifies the HTML and generates per-puzzle static variants into `dist/`, which Cloudflare
Pages serves. The weekly content pipeline is implemented as Claude Code skills under `skill/`.

## Resources & Services

- **Cloudflare Pages** — project `ccpx`, account id `ee6dc5f16660ea40f92271ec5fc1ec2b`.
  Builds from git integration on push to `main` (there is **no** `.github/workflows` — don't
  go looking for CI config). Build command `npm run build`, output dir `dist`.
- **Cloudflare DNS/zone** — `ccpx.fyi`, zone id `dea22632210f991842d6a0da8c0e9829`.
- **Workers Analytics Engine** — enabled on the account 2026-09-26 (deploys with an AE binding
  fail with "You need to enable Analytics Engine" until it is). Dataset `CCPX`, bound as `ANALYTICS_ENGINE` in `wrangler.toml`
  (the Pages config source of truth for bindings). Holds the usage counts — see "Usage counts".
- **Cloudflare Web Analytics** — auto-injected beacon on ccpx.fyi (site tag
  `79b096da8ab74a2298882372deabd140`, since 2026-08-16). Reported **zero** page loads for
  ccpx.fyi as of 2026-09-26 even though real browser loads exist; ignore it, use `CCPX`. Its
  script (`static.cloudflareinsights.com`) failed with `ERR_CONNECTION_RESET` in Playwright
  here, consistent with it being blocked for many visitors.
- **Issuu** — source of the weekly issue. Publisher listing:
  `https://issuu.com/charlestoncitypaper`. Static endpoints used by
  `skill/scripts/fetch_issue.py`:
  - `https://issuu.com/charlestoncitypaper/docs/<slug>` (JSON-LD block carries the doc id)
  - `https://svg.issuu.com/<doc-id>/page_<n>.svg` — one fetch yields both the full-res page
    JPEG (base64 data URI inside `<image>`) and the complete vector text layer.
  - Deep link to a page/spread: append `/<page>` to the doc URL.
  Full rationale and dead ends: `skill/references/workflow_notes.md`.
- **npm devDeps** — `html-minifier-terser` (build), `sharp` (OG grid PNGs via
  `generate_og_image.js`).

## Credentials & Secrets (locations only, never values)

- `CF_API_TOKEN_SINE` — shell environment variable; the Cloudflare API token used for
  `wrangler pages deploy` and direct REST calls against the `ccpx` Pages project.
  (`CF_API_TOKEN_CDC` exists in the same shell for a different property.)
  Has Account Analytics Read (added 2026-09-26) for the Analytics Engine SQL API. Writes to
  `CCPX` go through the Pages binding and need no token.
  Defined in `~/.secrets/tools/cloudflare.env`; `~/.profile:81` sources every `*.env` in
  `~/.secrets/tools/` at shell startup, so they're already in the environment — no sourcing
  step needed. (`paypal.env` and `porkbun.env` sit alongside it; same pattern.)
- `CF_API_TOKEN_CCPX` (Pages Edit, can list and delete deployments) is set in the cloud routine
  env, not on this Mac. To run `verify-live.py` locally, use
  `CF_API_TOKEN_CCPX="$CF_API_TOKEN_SINE" python3 skill/automation/verify-live.py`.
- The routine's API-trigger token (`sk-ant-oat01-…`) lives only in the Apps Script project's
  Script Properties as `ROUTINE_TOKEN`. The user keeps it; never put it in chat or the repo.
- `.claude-env` (gitignored) holds only the CF account shortname `sansjoe`, no secret value.
- Nothing in this repo needs a credential to *build* or *serve* — only to deploy.

## Connections

- **Production:** `https://ccpx.fyi/` (current puzzle at `/`, older ones at
  `/archive/<id>`). `_redirects` is a single line, `/archive/*  /  200` — the archive routes
  are real generated directories; this rule is the SPA-ish fallback.
- **Preview:** `https://<branch>.ccpx.pages.dev` from `wrangler pages deploy dist
  --project-name=ccpx --branch=solve-<puzzle-id>`. Preview deploys are **unlisted but
  unauthenticated** — see Gotchas.
- **Local:** `python3 -m http.server 8842` from the repo root. `file://` is blocked by some
  sandboxed browser tooling, so always serve rather than opening the file directly.

## Methods & Conventions

### Weekly MO — the user's standing routine (same every week, don't ask)

User directive (2026-09-25): "i want every week to be same MO." Run straight through without
asking which path to take. Since 2026-10-09 the cloud routine runs these same steps by email
(see "Weekly cloud routine" below); do them by hand only if the routine failed.

1. Fetch → build JSON → verify locally → bake last week's official solve → commit locally.
   **Do not push yet.**
2. `CCPX_PREVIEW=1` build + deploy to `solve-<id>`, hand the user
   `https://solve-<id>.ccpx.pages.dev`.
3. User solves on their iPad and pastes back `crossword:<id>={"rows":[...]}`.
4. **Answer check** (see `skill/SKILL.md` "Reference solve" step 3): pattern/empty-cell
   check, read every answer against its clue, web-check obscure/recent ones, give the user
   a short verdict (N/N checked, what was looked up, conflicts as questions). Only then
   write `puzzles/<date>.solution-hashes.txt` and commit it.
5. Push to `main`, confirm `https://ccpx.fyi` serves the new puzzle, then **delete the
   preview deployment** and confirm zero preview deployments remain.

### Weekly pipeline (the thing that repeats)

`skill/SKILL.md` is the router. Order of operations every week:

1. `python3 skill/scripts/fetch_issue.py` → `working-files/<date>/{page.jpg,svg_text.json,meta.json}`.
   Then hand-fill `puzzleTitle` / `byline` / `constructor` into `meta.json`.
2. `python3 skill/scripts/extract_grid.py working-files/<date>/page.jpg --crop x0,y0,x1,y1`
   → grid pattern + auto-numbering summary (keep it; it's the Step 3 cross-check).
3. Reconstruct clues from `svg_text.json`'s `flatText`. **All Across clues come first in the
   left column; Down starts partway down that same column and continues into the right
   column.** Printed column position does not equal direction — assuming it did shipped a
   real bug.
4. Write `puzzles/<date>.json`, prepend to `puzzles/index.json`, verify in a real browser.
5. Bake last week's official solve in (see below), then commit + push.

### puzzles/<date>.json key order (match it; diffs stay clean)

`id, date, kickerDate, title, subtitle, solutionSalt, solutionHashesFile, pattern, across, down`
— with `solutionSource` and `officialSolutionUrl` appended only once the official printed key
has been transcribed. `id` is the date with dashes stripped (`2026-09-18` → `20260918`).
`kickerDate` is `Mon DD YYYY`. Use real unicode punctuation (curly quotes, em dash); the page
writes these via `textContent`, not `innerHTML`.

### Solution hashes

`puzzles/<date>.solution-hashes.txt`, one line per entry: `<num><A|D>-<sha256hex(solutionSalt + word)>`.
Salt is `ccpxwd-<year>-ref-solve`. **File order convention: every Across entry first sorted by
number, then every Down entry sorted by number.** Interleaving them produces a huge spurious
diff. Plaintext solutions never ship.

Numbering follows `index.html`'s `computeNumbers()`: row-major scan, a cell starts a number if
it starts an Across entry and/or a Down entry. Before trusting a transcription, assert the
resulting Across/Down number sets exactly equal that JSON's existing clue-number lists.

### Reference solve for the current week

1. `CCPX_PREVIEW=1 npm run build`
2. `npx wrangler pages deploy dist --project-name=ccpx --branch=solve-<id>`
3. Give the user the `*.pages.dev` URL — **not** localhost. They solve on a separate device.
4. They paste back `crossword:<id>={"rows":[...]}` from the in-page copy box.
5. Answer check every entry against its clue (web-check obscure ones), report the verdict,
   then write hashes.
6. **Delete the preview deployment once production is live.** Non-optional.

`CCPX_PREVIEW=1` is the only thing that keeps the dev export box in the build; a production
build strips those `dev-export-box:start/end` marker regions from `index.html` outright and
`build.js` throws if any `devExportBox`/`devExportText`/`isPreviewHost` reference survives the
strip. The box must not exist in public source, not merely be runtime-gated.

### Weekly cloud routine (unattended Weekly MO)

The routine follows `skill/automation/RUNBOOK.md`, which overrides interactive habits where they
conflict. 2026-10-30 and 2026-11-06 were the first fully hands-off weeks: no blocks and no manual
steps.

- **Routines:**
  - Main: `trig_01KbVr5VESyUnkJsYV9BTDqc` "ccpx weekly crossword", in cloud env
    `env_016c3Rs2zPrBtAGiAToPnbPX`. Cron `7 12-22 * * 5` UTC, so hourly at :07 on Fridays,
    8am–6pm EDT. It also has an API trigger.
  - Permission-test copy: `trig_01LjMGhpLCCycsHYrk15c7LJ` "ccpx Stage C replay test
    (one-off)". It's disabled, with a dummy cron and the same permissions as main. Rerunning it
    is safe (the push is a no-op). Use it to prove a permission change before a real Friday.
- **Gmail bridge:** `skill/automation/gmail-bridge.gs` is an Apps Script in the mailbox that gets
  the replies.
  - It polls `subject:ccpx newer_than:3d`: every minute on Fridays ET, hourly otherwise. It
    fires the main routine's API trigger on each reply that doesn't start with `[ccpx-bot]`.
  - To reinstall, paste the file and run `install`. Re-running `install` marks pending mail as
    seen, so send a fresh test reply afterwards.
- **Flow:** each fire works out the stage from git + Gmail, does at most one stage, then exits.
  It sends one thread per week, subject `ccpx <DATE>: ready to solve`, and every bot message's
  first line is `[ccpx-bot] Step <N>/3: <label>`:
  - **A, "Step 1/3: solve this":** build the puzzle on `claude/solve-wip`, bake in last week's
    official key, deploy the `solve-<ID>` preview, email the link.
  - **B:** the user replies with the `crossword:<ID>=` line. The routine answer-checks it, then
    sends either "Step 2/3: question" (an open question) or "Step 2/3: reply OK to publish"
    (clean, hashes written).
  - **C:** the user replies OK. The routine runs `node build.js`, then the standalone
    `git push origin claude/solve-wip:main`, then `python3 skill/automation/verify-live.py`,
    then `python3 skill/automation/delete-previews.py`. Last it sends "Step 3/3: published" (or
    "publish failed").
- **Permissions that work:**
  - In the routine's `allowed_tools`: exact rules for the main push (plain and `:*`) and both
    no-argument scripts.
  - In `auto_mode_allow`: `$defaults` plus unconditional publish and preview-cleanup prose.
  - In `auto_mode_environment`: a line saying the owner authorizes these actions.
- **verify-live.py** takes no arguments. The cloud proxy 403s ccpx.fyi, so it polls the CF API
  for a successful production deployment of `git rev-parse HEAD` (15-minute timeout). It also
  checks that `dist/index.html` has no `devExportBox`. It needs `CF_API_TOKEN_CCPX`.
- **delete-previews.py** deletes every preview deployment (both `solve-*` and
  `claude/solve-wip` git previews) and never touches production. It prints `previews left: 0`.

### Usage counts (answering "do we have real users?")

Added 2026-09-26 by user request. The page sends `load` / `start` (first letter typed) /
`complete` (grid filled by typing) at most once per page view each, via `sendBeacon` to
`/api/e`. It only sends from `ccpx.fyi`, so previews and localhost never count. The visitor
ID is a random UUID in `localStorage['ccpx:vid']`; no cookie, no IP or user agent stored.
**Known people are labeled, not excluded** (user, 2026-09-26: "i dont want to not be
counted in, i just want the tracker to know who is me or you"). Visit any page with
`?me=joe` (the user) or `?me=cc` (Claude's live test runs) once per browser: it's stored in
`localStorage['ccpx:me']` and stripped from the URL. The server whitelist (`KNOWN_ME` in
`functions/api/e.js`) is the only place names become labels; anything else = public.
History: `?who=` was rejected as too easily stumbled on by bots, and a secret-token `?zk=`
scheme as too hard to type on a phone — the user picked `?me=` knowingly. There is no
opt-out. Each browser has its own visitor id, and device/browser are parsed from the user
agent (raw UA not stored); iPadOS Safari sends a Mac UA, so the page sends
`navigator.maxTouchPoints` and a touch-capable "Mac" is recorded as iPad. User chose **no
on-page notice**, and numbers **on request** (no dashboard/script). Schema lives in the
header of `functions/api/e.js`: blob1 event, blob2 puzzle id, blob3 country, blob4 region,
blob5 city, blob6 device, blob7 me, blob8 browser, index1 visitor id. (Rows before
2026-09-26's `?me=` deploy have mobile/desktop in blob6 and nothing in blob7/8 — test
traffic only.)

Query via the SQL API (needs the token's Account Analytics Read permission, added 2026-09-26):

```sh
curl -s -H "Authorization: Bearer $CF_API_TOKEN_SINE" \
  "https://api.cloudflare.com/client/v4/accounts/ee6dc5f16660ea40f92271ec5fc1ec2b/analytics_engine/sql" \
  -d "SELECT blob2 AS puzzle,
        if(index1 IN ('d06402ec-f915-4445-b6fc-974fa2142600','0ca3a8d4-d18c-435a-b9ac-42f9497b7653','1a747165-501e-4a61-a41e-a09d558db2b0'), 'joe',
          if(index1 = 'affa981c-c358-4c96-a287-313cc26664a2', 'cc', blob7)) AS me,
        blob1 AS event, count(DISTINCT index1) AS browsers,
        sum(_sample_interval) AS events
      FROM CCPX WHERE timestamp > NOW() - INTERVAL '7' DAY
        AND index1 != '00000000-0000-4000-8000-000000000000'
        AND blob8 != 'Bot/headless'
      GROUP BY puzzle, me, event ORDER BY puzzle, me, event FORMAT JSON"
```

Swap the GROUP BY to `blob3, blob4, blob5` for geo, or `blob7, blob6, blob8, index1` to
list each labeled person's devices. AE keeps data 3 months.
- For a live check, load `https://ccpx.fyi/?me=cc` in Playwright; clear localStorage
  afterwards. Visitor `00000000-0000-4000-8000-000000000000` holds two unlabeled test events
  from before labels existed (2026-09-26 16:18 UTC, US / South Carolina / Charleston); the
  query above excludes it.
- **Reporting format** (user, 2026-09-27): fold joe + cc into a single "you & me" row with
  one number (page loads), no per-event breakdown. Only public visitors get the full
  breakdown (loads / starts / completes / interest, browsers, geo).
- The `if(index1 ...)` relabels three visitors whose only unlabeled loads came before
  their browser got `?me=` (2026-09-26, Charleston): d06402ec = joe's Mac Chrome and
  0ca3a8d4 = joe's iPhone Chrome (both later sent `joe` rows), affa981c = a cc Playwright
  run (1s after cc's 3770f6bc load). User (2026-09-27): count these as known, and don't
  bring them up again when reporting. 1a747165 = joe's iPhone Chrome
  on 2026-12-25 without its label (confirmed 2026-12-28). AE rows can't be edited, so the mapping lives in the
  query — keep it in every usage query.
- Bot/headless user agents are dropped in `functions/api/e.js` since 2026-09-27; the
  query's `blob8 != 'Bot/headless'` hides the one crawler row stored before then
  (Moses Lake, WA, 2026-09-27 15:31 UTC).
- `ORDER BY timestamp` errors ("unable to find type of column") unless `timestamp` is also
  in the SELECT list.
Pre-tracking baseline (2026-09-19→26, from zone logs): ~50 HTML hits/day on `/` (mostly
bots), but only 0–8/day fetches of `/puzzles/index.json`, i.e. real JS-running loads.

### Deleting a preview deployment

```
curl -s -H "Authorization: Bearer $CF_API_TOKEN_SINE" \
  "https://api.cloudflare.com/client/v4/accounts/ee6dc5f16660ea40f92271ec5fc1ec2b/pages/projects/ccpx/deployments?env=preview"
# then DELETE .../deployments/<id>?force=true
```

### Commits

Puzzle data and code/feature changes go in **separate commits**. Branch is `main`; Pages
deploys on push.

### Testing

Real browser only (Playwright MCP, borrowing the current Chrome profile); jsdom is
discouraged and the user's main Chrome is off limits. Useful selectors:

- grid cells: `#grid` children, `SIZE*SIZE` total (225 for 15×15); inputs are
  `.cell[data-r][data-c] > input`
- clue lists are **divs**, not `ul`: `document.getElementById('acrossList').children.length`
  (same for `downList`). `#acrossList li` matches nothing.
- To test usage beacons locally: `npx wrangler pages dev --port 8843` (runs the Function with
  a local AE binding), then in Playwright `context.route('https://ccpx.fyi/**')` → fetch from
  `http://localhost:8843` so `location.hostname` is `ccpx.fyi` and the gate opens.
- To fill a cell programmatically: set `input.value` then
  `input.dispatchEvent(new Event('input',{bubbles:true}))`.

## Gotchas & Notes

- **No cachebuster exists or is needed.** CSS/JS are inline in the HTML and data fetches use
  `cache:'no-store'`; a push to `main` is live in ~1 min.
- **`build.js`'s dev-export strip check is by name.** Any mention of `devExportBox` /
  `devExportText` / `isPreviewHost` outside the marker regions (even a CSS selector in an
  unrelated handler) fails the production build. Run `node build.js` before pushing anything that
  touches served files (`index.html`, `archive.html`, `404.html`, `build.js`, `generate_og_image.js`,
  `puzzles/`, `_redirects`, favicons). Doc-only pushes (`.claude/`, `skill/`, README) can skip it.
- **Solved-grid lock** (`isSolveLocked` in `index.html`): testing it needs a known solve, and
  only hashes are stored — in Playwright, fill the grid with any letters, rebuild
  `SOLUTION_HASHES` from `sha256hex(SOLUTION_SALT + wordText(...))`, and stub `window.confirm`
  (the MCP dialog handler doesn't catch confirms raised inside `run_code`).

- **`extract_grid.py` has never worked bare.** Always pass `--crop`; other dark page content
  confuses line detection. `--crop 20,80,1400,1400` worked for 2026-09-18; the grid moves
  week to week (2026-09-25 it was top-right: `--crop 1390,95,2765,1400`). A crop that clips
  an edge silently yields a 14×14 or shifted pattern — if the result isn't 15×15 with
  numbering matching the printed clues, widen the crop. Locate the grid by viewing a
  downscaled `page.jpg` and scaling coords back up (mind that `sips -Z` scales by the
  *larger* dimension).
- **`printed_solution_grid_CANDIDATE.jpg` routinely has bad bounds** (it grabbed a large ad
  once). Expect to re-crop from `page.jpg` with PIL — `(840,2470,1390,3000)` upscaled 3× with
  LANCZOS was right for the 2026-09-18 issue — and delete both crops once the letters are in
  the hashes file. The crop is gitignored scratch, not an artifact.
- **Preview deploys are unauthenticated.** Obscurity isn't the plan; they get deleted the
  moment production goes live.
- **`timeout` does not exist on this machine** (macOS, no coreutils). Use the Bash tool's own
  `timeout` parameter. Chained `sleep` is blocked by the harness — poll with
  `until curl -sf <url>; do sleep 10; done` instead.
- **Playwright's browser may not be installed:** `Browser "chrome-for-testing" is not
  installed` → `npx --yes @playwright/mcp install-browser chrome-for-testing`.
- **Cloudflare analytics limits on this zone:** `botScore` and `clientRefererHost` are not
  queryable, and `httpRequestsAdaptiveGroups` caps at a 1-day window per query.
- **`index.html` UI logic that looks like cruft isn't.** Arrow-key nav, click-vs-focus
  orientation, typing-replaces-not-inserts, backspace order, instant-vs-smooth scroll, and
  focus-mode sizing are all deliberate regression fixes. `HANDOFF.md` documented them; it was
  removed from the repo but is recoverable via
  `git log --diff-filter=D -- HANDOFF.md` / `git show <sha>:HANDOFF.md`.
- **No on-site admin/import panel.** The export/import feature was deliberately removed. Any
  new way to submit or update a reference solve needs a conversation with the user first.
- **Solve-framing rules are hard requirements:** never call a mismatch "wrong", never flag
  individual cells, always make clear it's *a* submitted solve rather than an official answer
  key, and keep the completion indicator a persistent badge — never a popup.
- **Plaintext solutions** live locally in `working-files/<date>/solution.txt` (gitignored, never
  committed or shipped). The user wants one per puzzle, so write or refresh it whenever hashes are written.
  The old `puzzles/*.solution.json` scratch files are gone. All 9 were rebuilt and hash-verified on 2026-10-04;
  10/09–11/06 were written and hash-verified on 2026-11-06; 11/13–12/11 on 2026-12-13 (11/06–12/04 relabeled official). The header line says "official printed key" once
  `solutionSource` is `official`, otherwise "reference solve". Parse grids by skipping only that first line,
  since rows can start with `#`.
- `.jekyll-cache/` is stale; nothing here uses Jekyll.

**Cloud routine gotchas** (each one stalled a real week before it was fixed):
- **Saving the routine in the Desktop/web UI wipes `auto_mode_allow`** and adds a random
  `outcomes` branch. Change routines only through RemoteTrigger `update`, sending the full
  `session_request`.
- **The cloud classifier can't see tool output or email,** so a conditional prose allow rule
  ("after the user replied OK") can never be met. Exact `allowed_tools` rules plus
  unconditional prose are what work.
- **Commands that need permission must run standalone.** Piping or chaining them (e.g.
  `git push … 2>&1 | tail`) sends them to the classifier, which blocks them as
  [Production Deploy]. Even a read-only `git fetch` right after the push was blocked 3× and
  stalled the run (2026-10-23). The RUNBOOK forbids git commands after the push.
- **Cloud limits:** the cloud git proxy can't delete remote branches (and probably can't
  force-push), so the routine reuses `claude/solve-wip` with fast-forwards only. The cloud
  proxy also 403s `ccpx.fyi`.
- **Pushes to `claude/solve-wip` DO build CF git previews,** despite the `claude/*` exclusion
  in the Pages settings. `delete-previews.py` cleans them up.
- **Gmail URL rewriting:** Gmail rewrites links in stored mail to
  `google.com/url?q=<real>&…`. Unwrap `q=` before using any URL read back from a thread.
- **Gmail subject search matches whole words:** `subject:"ccpx 20"` matched nothing; use
  `subject:ccpx`.
- **Telling bot from human:** the Gmail connector sends as the user, so only the
  `[ccpx-bot]` first line tells bot mail from the user's. User replies quote the bot mail,
  so judge only the text above "On … wrote:".

## Superseded (kept for history, don't rely on these)

- *2026-09-18* — "Cloudflare tokens live in `~/.env.secrets`" (from
  `reference_cf_api_tokens.md`). No such file; it's `~/.secrets/tools/cloudflare.env`,
  auto-sourced via `~/.profile:81`.
- *2026-09-18* — "The dev export box is absent from the DOM on preview builds" (recorded as an
  unresolved bug in an earlier session's topup state). Did not reproduce anywhere; it was a
  stale dev server, not a code defect.
- *2026-09-18* — "Reference solving is done over localhost." It's done over a Cloudflare Pages
  preview URL, because the user solves on a separate device.
- *2026-11-06* — "The routine fires every 2 hours" (RUNBOOK header, cron
  `7 12,14,16,18,20,22 * * 5` from 2026-10-09). The cron is now hourly, `7 12-22 * * 5`; the
  RUNBOOK was fixed in `02b9169`.
- *2026-11-06* — "Excluding `claude/*` in Pages settings stops solve-wip previews." It doesn't;
  `delete-previews.py` removes them.
- *2026-11-06* — "Prose `auto_mode_allow` rules alone let the routine push main / delete
  previews." The cloud classifier ignored them (blocked 10/16, 10/17); exact `allowed_tools`
  rules are what work.
- See also `skill/references/workflow_notes.md` for two more retired beliefs: the
  `<YYMMDD>fullbookweb` doc-slug pattern (404s; resolve the slug from the listing page), and
  the claim that `image.isu.pub` was unreachable without a browser (it's reachable; the SVG
  endpoint is better anyway).

---
**Last updated:** 2026-12-13 — plaintext solutions written for 11/13–12/11; `build.js` pre-push rule narrowed to served files.
