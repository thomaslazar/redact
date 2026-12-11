# Milestone 1: shell, save layer and site building

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** An installable Redact PWA, deployed in two channels, where the player starts a site,
builds and rushes rooms on three grid levels around a central elevator, excavates level -2,
and finds the site advanced by the time away (capped at 24 hours) when reopening.

**Architecture:** Pure rule modules (`src/site.js`, `src/time.js`, `src/save.js`) and data
(`src/data/site.js`) with no DOM and no storage; the UI (`src/ui.js` shell, `src/siteview.js`
game screen) renders and saves. Infrastructure is copied from Farreach
(`/Users/ibn/Development/Farreach`) and renamed. A one-line `src/channel.js` decides the
storage and cache prefix; the deploy workflow rewrites it for the testing repository.

**Tech Stack:** Vanilla HTML, CSS, ES modules, `node --test`, IndexedDB, service worker,
GitHub Actions + Pages. No dependencies, no build step.

**Spec:** `docs/superpowers/specs/2026-12-11-first-version-design.md` (sections 3, 5, 6, 7,
13, 14, 15, 16: milestone 1 only).

## Global Constraints

- No frameworks, no dependencies, no build step. Compact, terse JS like Farreach.
- No `Math.random` in `src/`; randomness via `src/rng.js` (copied from Farreach).
- Rule modules (`src/site.js`, `src/time.js`, `src/save.js`, `src/data/*`) never touch the
  DOM, storage or the clock; the UI passes `now` in.
- All visible text in `lang/en.json` and `lang/de.json` (flat keys, `{placeholders}`).
  English and German both complete. Data files reference text by `nameKey` / `descKey`.
- No em-dashes in visible text or docs. Typographic apostrophes (’) in visible text. German
  uses „…“.
- Every storage key, IndexedDB database, Web Lock and cache name starts with the channel
  prefix from `src/channel.js`: `redact-` (release) or `redact-test-` (testing). `sw.js`
  deletes only its own prefix's old caches, and the release never deletes `redact-test-`
  caches.
- Self-hosted fonts with their OFL license. No third-party requests at runtime.
- Dev server: `python3 tools/serve.py` on port 8083.
- Tests: `node --test` (no path argument).
- Conventional Commits, no attribution lines of any kind (no `Co-Authored-By`, no
  "Generated with").
- Code license PolyForm Noncommercial 1.0.0, copyright line
  `Copyright (c) 2026 Thomas Lazar (https://github.com/thomaslazar)`.

## Fixed values (agent calls, tune later)

| Name | Value |
|---|---|
| Grid per level | 6 × 6, `GRID = { w: 6, h: 6 }` |
| Elevator tile | `ELEVATOR = { x: 2, y: 2 }` on every level, pre-built |
| Levels | depths `0` (surface), `-1` (open at start), `-2` (needs digging) |
| Start funding | `START_FUNDING = 1500` |
| Dig level -2 | `DIG = { cost: 800, mins: 240 }` |
| Rush price | `ceil(minutesLeft / 2)` funding, minimum 1 |
| Demolish refund | finished room: `floor(cost / 2)`; unfinished: full cost |
| Away cap | `CAP_MS = 86_400_000` |

Rooms (`zone`: `surface` = depth 0 only, `under` = depth -1 or -2, `deep` = depth -2 only):

| id | size | zone | cost | mins | fixed |
|---|---|---|---|---|---|
| `elevator` | 1×1 | all | - | - | yes, at `ELEVATOR` on each level |
| `admin` | 1×1 | surface | - | - | yes, at (2,1) |
| `visitors` | 1×1 | surface | - | - | yes, at (1,2) |
| `delivery` | 1×1 | surface | - | - | yes, at (3,2) |
| `offices` | 1×1 | surface | 150 | 30 | |
| `corridor` | 1×1 | under | 20 | 5 | |
| `security` | 1×1 | under | 150 | 30 | |
| `quarters` | 1×1 | under | 120 | 30 | |
| `dblock` | 1×1 | under | 150 | 45 | |
| `lab` | 1×1 | under | 250 | 60 | |
| `cellSafe` | 1×1 | under | 200 | 60 | |
| `cellHumanoid` | 1×1 | under | 350 | 120 | |
| `vaultKeter` | 2×2 | deep | 1200 | 480 | |

Rooms do nothing yet beyond existing; their jobs arrive in later milestones.

## Review Focus

1. Device clock jumps backwards (manual change, timezone travel): no negative time, no
   un-finishing of rooms. Test in Task 4.
2. App left open in the background for days (phone asleep, tab frozen): the next tick
   applies at most 24 hours. Test in Task 4 (`tick` uses the same cap).
3. Demolishing a room that is the only link for other rooms: refused, nothing changes.
   Test in Task 3.
4. A 2×2 vault placed at the grid edge, over the elevator, or half over another room:
   refused. Test in Task 3.
5. Release and testing builds open side by side on the same origin: saves, language
   choice, lock and caches never mix. Test in Task 2 (`mark-testing` output) and Task 1
   (prefix used by store and lock).

---

### Task 0 (controller, not a subagent): repository bootstrap

Done by the controller before Task 1: `git init` on `master` with the docs, `AGENTS.md`,
`.gitignore`, `LICENSE.md`; public repositories `thomaslazar/redact` and
`thomaslazar/redact-testing` created; `master` pushed to `redact`; branch
`feat/m1-site` created for this plan. Remotes: `origin` = redact, `testing` =
redact-testing.

### Task 1: core libraries and channel prefix

**Files:**
- Create: `src/channel.js`, `src/rng.js`, `src/i18n.js`, `src/store.js`, `src/lock.js`,
  `src/platform.js`, `tests/channel.test.mjs`, `tools/serve.py`,
  `CONTRIBUTING.md`
- Copy from: the same paths in `/Users/ibn/Development/Farreach`

**Interfaces:**
- Produces: `CHANNEL` (`'release' | 'testing'`), `PREFIX` (`'redact-' | 'redact-test-'`)
  from `src/channel.js`; `mulberry32, hash, rngFor, pick` from `src/rng.js`; `loadLang(code)
  -> Promise<string>`, `t(key, vars)`, `LANGS` from `src/i18n.js`; `MemoryStore`,
  `IdbStore`, `openStore(idb)`, `loadSave(store, slot)`, `commit(store, doc, slot)`,
  `wipe(store, slot)` from `src/store.js` (same behaviour as Farreach, importing
  `migrate, CURRENT` from `./save.js`); `takeLock() -> Promise<boolean>` from
  `src/lock.js`; `installed, persistOnce, shareOrDownload, readFile` from
  `src/platform.js`.

- [ ] **Step 1:** `src/channel.js` is exactly two lines, so the deploy can rewrite the first:
  ```js
  export const CHANNEL = 'release';
  export const PREFIX = CHANNEL === 'testing' ? 'redact-test-' : 'redact-';
  ```
- [ ] **Step 2:** Copy `rng.js`, `i18n.js`, `store.js`, `lock.js`, `platform.js` from Farreach.
  Replace every `farreach-…` literal with `PREFIX + '…'` imported from `./channel.js`:
  language key `PREFIX + 'lang'`, database `PREFIX + 'saves'`, lock `PREFIX + 'game'`,
  BroadcastChannel `PREFIX + 'game'`, persisted flag `PREFIX + 'persisted'`.
- [ ] **Step 3:** Write `tests/channel.test.mjs`:
  - `channel.js defaults to release`: `CHANNEL === 'release'`, `PREFIX === 'redact-'`.
  - `no farreach names left`: no file in `src/` contains `farreach`.
  - `storage names use PREFIX`: every string literal in `src/` passed to
    `localStorage.getItem/setItem`, `indexedDB.open`, `locks.request` or
    `BroadcastChannel` is built from `PREFIX` (grep that each such call's first argument
    contains `PREFIX`).
- [ ] **Step 4:** Copy `tools/serve.py` with default port `8083`. Write `CONTRIBUTING.md`
  from Farreach's, with Redact's name, the `lang/` and SCP folder rules (SCP text lives in
  `scp/`, CC BY-SA 3.0, see `scp/LICENSE.md`; added in a later milestone) and the
  two-channel note.
- [ ] **Step 5:** Run `node --test`. Expected: all pass.
- [ ] **Step 6:** Commit `feat: add core libraries with a channel prefix`.

### Task 2: PWA shell, icons and two-channel deploy

**Files:**
- Create: `index.html`, `style.css` (base only), `manifest.webmanifest`, `sw.js`,
  `icons/icon.svg`, `icons/icon-192.png`, `icons/icon-512.png`,
  `icons/icon-maskable-512.png`, `icons/apple-touch-icon.png`, `icons/testing/` (same four
  PNGs and `icon.svg` in the testing colour), `tools/mark-testing.mjs`,
  `.github/workflows/pages.yml`, `tests/sw.test.mjs`, `tests/mark-testing.test.mjs`

**Interfaces:**
- Consumes: `PREFIX` naming rule from Task 1.
- Produces: `node tools/mark-testing.mjs <siteDir>` rewrites a collected site in place into
  the testing build. `sw.js` exposes `const CACHE_PREFIX = 'redact-';` and
  `const CACHE = CACHE_PREFIX + 'v1';` on their own lines.

- [ ] **Step 1:** `index.html`, `manifest.webmanifest`, `sw.js` follow Farreach's, renamed
  to Redact. Title "Redact"; manifest description "Run a secret containment site for
  anomalies. No ads, no accounts."; colours: background `#0d1117`, theme `#0d1117`. `sw.js`
  `SHELL` lists every file that exists after this task; activate deletes caches where
  `k.startsWith(CACHE_PREFIX) && k !== CACHE && (CACHE_PREFIX === 'redact-test-' ||
  !k.startsWith('redact-test-'))`.
- [ ] **Step 2:** `icons/icon.svg`: a black redaction bar across a light document page
  with two thin text lines above and below (no lettering). Release colours: page
  `#e8e4d8`, bar `#111`, background `#0d1117`. Testing: same art, background `#b3261e` and
  a diagonal "TEST" band is not needed; the red background is the mark. Render PNGs with
  `qlmanage -t -s <size> -o <dir> icon.svg` and `sips -z` (macOS tools, no dependencies);
  maskable keeps the art inside the central 80 %.
- [ ] **Step 3:** Write `tests/mark-testing.test.mjs`: copy the repo's site files to a temp
  dir, run `tools/mark-testing.mjs` on it, then assert:
  - `src/channel.js` first line is `export const CHANNEL = 'testing';`
  - `sw.js` contains `const CACHE_PREFIX = 'redact-test-';`
  - manifest `name` and `short_name` are `Redact Testing`, every icon `src` starts with
    `icons/testing/`
  - `index.html` `<title>` and `apple-mobile-web-app-title` are `Redact Testing`, icon
    links point to `icons/testing/`
  - running it twice gives the same result (idempotent)
  - the release files in the repo are unchanged.
- [ ] **Step 4:** Run it. Expected: FAIL (`tools/mark-testing.mjs` missing).
- [ ] **Step 5:** Implement `tools/mark-testing.mjs` with plain string replacement
  (`node:fs` only); it exits non-zero if any expected anchor is not found.
- [ ] **Step 6:** `tests/sw.test.mjs` from Farreach, plus: cache name matches
  `const CACHE_PREFIX = 'redact-'`; `SHELL` includes every file under `fonts/` once that
  folder exists.
- [ ] **Step 7:** `.github/workflows/pages.yml` from Farreach. Trigger: push to `master`
  and `workflow_dispatch`. Collect step copies `index.html style.css manifest.webmanifest
  sw.js src icons lang` (and `fonts` once it exists) into `_site`, then
  `if [ "${{ github.repository }}" = "thomaslazar/redact-testing" ]; then node
  tools/mark-testing.mjs _site; fi`.
- [ ] **Step 8:** Run `node --test`. Expected: all pass.
- [ ] **Step 9:** Commit `feat: add pwa shell, icons and a testing channel`.

### Task 3: site rules (rooms, placement, building, rush, demolish, digging)

**Files:**
- Create: `src/data/site.js`, `src/site.js`, `tests/site.test.mjs`

**Interfaces:**
- Produces from `src/data/site.js`: `GRID`, `ELEVATOR`, `DEPTHS = [0, -1, -2]`,
  `START_FUNDING`, `DIG`, `ROOMS` (keyed by id: `{ w, h, zone, cost, mins, fixed, nameKey,
  descKey }`, values from the table above; fixed rooms have `cost: 0, mins: 0`), `FIXED`
  (list of `{ type, depth, x, y }` for the elevator on every depth plus admin, visitors,
  delivery).
- Produces from `src/site.js` (all pure; `site` is never mutated; times are site-time ms):
  - `newSite() -> Site` where `Site = { t: 0, funding, dug: { '-2': null }, rooms: Room[],
    next: number }`, `Room = { id: 'r<n>', type, depth, x, y, done }`; fixed rooms have
    `done: 0`. `dug['-2']` is `null` (not started) or the site time it opens.
  - `open(site, depth) -> boolean` (depth 0 and -1 always; -2 when `dug['-2'] !== null &&
    dug['-2'] <= site.t`)
  - `built(site, room) -> boolean` (`room.done <= site.t`)
  - `roomAt(site, depth, x, y) -> Room | null` (covers all tiles of a 2×2)
  - `whyNot(site, type, depth, x, y) -> null | 'level' | 'zone' | 'bounds' | 'taken' |
    'link' | 'funds'` checked in that order; `link` = no tile of the new room shares an edge
    with a tile of an existing room (built or not) on that depth that is connected to the
    elevator. `(x, y)` is the top-left tile.
  - `place(site, type, depth, x, y) -> Site` (throws `Error(reason)` if `whyNot`); pays
    `cost`, `done = t + mins * 60000`.
  - `minsLeft(site, room) -> number` (whole minutes, rounded up, 0 when built)
  - `rushCost(minutes) -> number` (`minutes > 0 ? Math.max(1, Math.ceil(minutes / 2)) : 0`)
  - `rush(site, roomId) -> Site` (throws `'built'` or `'funds'`); sets `done = t`.
  - `whyNotRemove(site, roomId) -> null | 'fixed' | 'link'`; `link` when removing it would
    leave any other room on that depth unconnected to the elevator.
  - `remove(site, roomId) -> Site` refunds per the table; throws `Error(reason)`.
  - `dig(site) -> Site` (throws `'dug'` or `'funds'`), `digMinsLeft(site)`, `rushDig(site)`.
  - `advance(site, ms) -> Site` (`t += max(0, ms)`).
  - `validSite(x) -> boolean` (shape check used by the save module).

- [ ] **Step 1: Write failing tests** in `tests/site.test.mjs`:
  - `new site has fixed rooms and start funding`: 3 elevators + admin + visitors +
    delivery, `funding === 1500`, `open(s, -2) === false`.
  - `placing next to the elevator works and costs`: `place(s, 'lab', -1, 2, 3)` gives
    `funding 1250`, room not built, built after `advance(s, 60 * 60000)`.
  - `whyNot reasons`: `cellSafe` on depth 0 → `'zone'`; `offices` on -1 → `'zone'`;
    `vaultKeter` on -1 → `'zone'`; anything on -2 before digging → `'level'`;
    `(5, 5)` vault → `'bounds'`; on the elevator → `'taken'`; `(0, 0)` on -1 with nothing
    around → `'link'`; with `funding 10` a lab → `'funds'`.
  - `vault 2×2 blocks all four tiles`: after digging, place at (3,2) on -2; `roomAt` returns
    it for (3,2),(4,2),(3,3),(4,3); a corridor at (4,3) → `'taken'`.
  - `chained rooms link through unbuilt rooms`: corridor at (2,3), then corridor at (2,4)
    while the first is still building → allowed.
  - `rush`: lab with 60 min left costs 30; `rush` sets it built and subtracts 30; `rush`
    on a built room throws `'built'`.
  - `remove refunds`: unfinished lab refunds 250; finished lab refunds 125.
  - `remove refuses a cut link` (Review Focus 3): corridors at (2,3) and (2,4); removing
    (2,3) throws `'link'` and the site is unchanged; removing (2,4) works.
  - `fixed rooms cannot be removed`: `'fixed'`.
  - `dig`: costs 800, opens after 240 min, `rushDig` costs 120; second `dig` throws `'dug'`.
  - `advance never goes backwards`: `advance(s, -5000).t === s.t`.
  - `pure`: `Object.freeze` deep-frozen input to `place`, `remove`, `rush`, `dig`,
    `advance` does not throw.
- [ ] **Step 2:** Run `node --test`. Expected: FAIL (modules missing).
- [ ] **Step 3:** Implement `src/data/site.js` and `src/site.js`. Connectivity is a
  flood fill over room tiles on one depth starting from the elevator.
- [ ] **Step 4:** Run `node --test`. Expected: PASS.
- [ ] **Step 5:** Commit `feat: add site rules for building rooms`.

### Task 4: time away and ticking

**Files:**
- Create: `src/time.js`, `tests/time.test.mjs`

**Interfaces:**
- Consumes: `advance` from `src/site.js`.
- Produces: `CAP_MS = 86_400_000`; `elapsed(last, now) -> ms` = `min(CAP_MS, max(0, now -
  last))`; `catchUp(doc, now) -> { doc, away }` where `doc.site` is advanced by
  `elapsed(doc.real, now)`, `doc.real = max(doc.real, now)` (never moves backwards) and
  `away` is the applied ms. The same function serves app start and the per-second tick.

- [ ] **Step 1: Write failing tests:**
  - `applies real time`: 90 minutes later → `away === 5_400_000`, `site.t` up by that.
  - `caps at 24 hours`: 3 days later → `away === CAP_MS` (Review Focus 2).
  - `clock backwards` (Review Focus 1): `now = real - 3_600_000` → `away === 0`, `site.t`
    and `doc.real` unchanged; a later call at `real + 60_000` applies 60 000, not more.
  - `rooms finish while away`: a 60-min lab placed, catch up 2 hours, `built` is true.
- [ ] **Step 2:** Run. Expected: FAIL.
- [ ] **Step 3:** Implement `src/time.js`.
- [ ] **Step 4:** Run. Expected: PASS.
- [ ] **Step 5:** Commit `feat: run site time in real time, capped while away`.

### Task 5: save document

**Files:**
- Create: `src/save.js`, `tests/save.test.mjs`, `tests/store.test.mjs` (copied from
  Farreach and adapted), `tests/fixtures/saves/v1.json`

**Interfaces:**
- Consumes: `newSite, validSite` from `src/site.js`.
- Produces: `CURRENT = 1`; `newSave(rand, nowMs) -> Doc` with `Doc = { v: 1, id (16 hex),
  created (ISO), saved (ISO), real: nowMs, seed, sessions: 0, backedUp: 0, site:
  newSite(), flags: {} }`; `validSave`, `MIGRATIONS = {}`, `migrate`, `startSession`,
  `markBackedUp`, `needsBackup`, `encodeCode`, `decodeCode` as in Farreach. Save code
  prefix `RD1.`.

- [ ] **Step 1: Write failing tests** (adapt Farreach's `tests/save.test.mjs`): new save
  is valid; `real` must be a non-negative integer; code round trip; `decodeCode` rejects a
  Farreach `FR1.` code with `'bad'`; `migrate` rejects `v: 2` with `'newer'`; the v1
  fixture loads unchanged and stays valid (fixture: a site with a built lab, a building
  corridor and -2 being dug).
- [ ] **Step 2:** Run. Expected: FAIL.
- [ ] **Step 3:** Implement `src/save.js`. Note in a comment: migrations use frozen
  literals, never live data; renaming a room id needs a migration.
- [ ] **Step 4:** Run `node --test` (including the store tests). Expected: PASS.
- [ ] **Step 5:** Commit `feat: add the versioned save document`.

### Task 6: shell screens

**Files:**
- Create: `src/ui.js`, `lang/languages.json`, `lang/en.json`, `lang/de.json`,
  `tests/lang.test.mjs`
- Modify: `style.css`, `sw.js` (`SHELL`)

**Interfaces:**
- Consumes: Tasks 1, 4, 5.
- Produces: `src/ui.js` owns the screens title (`menu`), settings, install warning and
  `game`; the game screen is drawn by `drawSite(root, ctx)` from `src/siteview.js`
  (Task 7), where `ctx = { doc, t, act(fn), toast(text), save() }`; `act` applies a pure
  `doc => doc` change, saves it and redraws, and shows rule errors (`Error(reason)`) as a
  toast with key `err` + capitalised reason (`errFunds`, `errLink`, …).

- [ ] **Step 1:** Port Farreach's shell from `src/ui.js` (title, settings with language,
  export to file, import from file, copy and enter save code, delete save, install warning
  with Play anyway, backup reminder after 5 sessions, one-tab lock screen, storage error
  handling, newer/broken save handling). Drop everything empire-, fight- and look-specific.
  Export file name `redact-save-YYYY-MM-DD.json`. Title screen: "Redact", tagline
  "Isolate. Study. Redact.", buttons Continue / New site / Settings, and a "TESTING" label
  plus one line "Test build: it may break, and saves may be lost." when
  `CHANNEL === 'testing'`. Settings shows "Licenses" text: code under PolyForm
  Noncommercial 1.0.0; fonts under OFL; SCP credits to follow.
- [ ] **Step 2:** Lifecycle: on start and on `visibilitychange` to visible, run
  `catchUp(doc, Date.now())` and save; while the game screen is visible, tick every second
  with `catchUp` and redraw only the parts that show time (no save every tick; save on
  every action, on `visibilitychange` to hidden and on `pagehide`).
- [ ] **Step 3:** Write the text in `lang/en.json` and `lang/de.json`, clinical and short
  (spec section 12). Copy `tests/lang.test.mjs` from Farreach; data-file key regex matches
  `nameKey: '…'` and `descKey: '…'`.
- [ ] **Step 4:** Run `node --test`. Expected: PASS.
- [ ] **Step 5:** Commit `feat: add title, settings and save screens`.

### Task 7: site screen

**Files:**
- Create: `src/siteview.js`, `fonts/` (IBM Plex Mono Regular and Bold as `.woff2`, plus
  `fonts/OFL.txt`)
- Modify: `style.css`, `lang/*.json`, `sw.js` (`SHELL`), `.github/workflows/pages.yml`
  (copy `fonts`)

**Interfaces:**
- Consumes: `drawSite(root, ctx)` contract from Task 6; everything in `src/site.js`.

- [ ] **Step 1:** Layout, portrait phone first (360 px wide must fit without horizontal
  scroll):
  ```
  FUNDING 1 250        DAY 3 · 14:05
  [ SURFACE ] [ LEVEL -1 ] [ LEVEL -2 ]
  ┌──┬──┬──┬──┬──┬──┐
  │  │  │AD│  │  │  │   6×6 square tiles, blueprint grid
  │  │VI│▣ │DB│  │  │   ▣ elevator; rooms as labelled boxes
  │  │  │  │  │  │  │   building: hatched, minutes left
  └──┴──┴──┴──┴──┴──┘
  ```
  Day and clock: `DAY n` with `n = floor(t / 86_400_000) + 1` and `HH:MM` of site time
  since day start. Level -2 tab before digging shows "Excavate" with cost and time; while
  digging, minutes left and a Rush button with its price.
- [ ] **Step 2:** Tap an empty tile: a bottom sheet lists every room type allowed by
  `zone` on this depth with name, cost, build time, short description, and disabled state
  with the `whyNot` reason in words. Choosing one calls `place` (top-left = tapped tile).
- [ ] **Step 3:** Tap a room: sheet with name, description, state (building with minutes
  left, or ready), Rush (price, disabled when not enough funding), Demolish (refund
  amount; disabled with reason when `whyNotRemove`). Fixed rooms show only name and
  description.
- [ ] **Step 4:** Look (spec section 13): dark blueprint background `#0d1117`, grid lines
  in muted cyan, rooms as outlined boxes with a short monospace label, documents and
  sheets in IBM Plex Mono on an off-white page `#e8e4d8` with black text; a redaction bar
  (black block) is a reusable CSS class `.redact` for later use. Fonts loaded with
  `@font-face` from `fonts/`, listed in `SHELL`, copied by the workflow.
- [ ] **Step 5:** Browser check with Playwright at 390×844 against `python3 tools/serve.py`
  (port 8083): new site, build a lab next to the elevator, rush it, build a corridor
  chain, try a disconnected tile (reason shown), dig -2 and rush, place a vault, reload the
  page and see everything kept, switch to German and back. Close the browser afterwards.
  Screenshot the site screen to `/private/tmp/claude-501/s/825886111277/scratchpad/m1-site.png`.
- [ ] **Step 6:** Run `node --test`. Expected: PASS.
- [ ] **Step 7:** Commit `feat: add the site screen with building and rush`.

### Task 8: documentation and testing deploy

**Files:**
- Create: `README.md`, `docs/game-design.md`, `docs/architecture.md`
- Modify: `AGENTS.md` (Status, Commands: no longer "planned")

- [ ] **Step 1:** `docs/game-design.md` in the shape of Farreach's (pillars, not wanted,
  the loop diagram, sections per system) from the spec, marking what milestone 1 built and
  what is still to come; the fixed values table lives here. `docs/architecture.md`: files
  and their jobs, rule/UI split, channel prefix and testing build, save schema v1 and the
  migration rule, time model. `README.md`: what Redact is, how to run and test, the two
  channels with their URLs, licenses. Move remaining handover facts not yet in a doc into
  these. Do not delete `tmp/HANDOVER.md`; list in the task report which handover points
  landed where, so the owner can delete it.
- [ ] **Step 2:** Run `node --test`. Expected: PASS.
- [ ] **Step 3:** Commit `docs: describe the design, architecture and milestone 1`.
- [ ] **Step 4 (controller):** `git push testing feat/m1-site:master`, watch the Actions run
  until it deploys, open `https://thomaslazar.github.io/redact-testing/` in Playwright and
  confirm the TESTING mark, red icon in the manifest, and that a new site starts.
