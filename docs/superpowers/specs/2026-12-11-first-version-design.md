# Redact: first version design

Date: 2026-12-11. Status: draft for the owner's review.

Outcome of the first brainstorm. It replaces the open questions in `tmp/HANDOVER.md`. Lines
marked *(call)* were proposed by the agent and not objected to; everything else the owner
said or chose.

## 1. Intent

A single-player management game about running an underground SCP containment site, played
on a phone in short sittings. A hobby project: the owner wants to play it the way they play
Override. Tagline: "Isolate. Study. Redact."

The heart of the game is **preparedness**. In the SCP universe things go wrong, and the
game is about how well your site is prepared when they do. Building, staffing and research
all feed that; breaches and incidents test it.

The game is built properly from the start (real stack, save layer, deploy to GitHub Pages)
and adjusted from play, not prototyped first: the owner tests on the phone from the deployed
site.

## 2. Goals, non-goals, anti-goals

Goals:
- A site you build that keeps growing as long as it is fun, refreshed by new content in new
  versions.
- Sittings of a few minutes: read the report, act, prepare, close.
- Coming back regularly pays off; staying away never ruins you.
- Each anomaly behaves differently in tests, incidents and breaches.

Non-goals (for this version): away-team missions, digging below level -2, demolishing and
rebuilding at scale, hardcore mode, art, music, original anomalies, SCP-914.

Anti-goals (a failure even if it works):
- Snap decisions against a timer. Nothing in the game needs fast reactions.
- A breach that cannot be put down. The phone must be pocketable at any moment.
- A meter-feeding chore loop (food, power, water to top up).
- Looking like Fallout Shelter, UFO: Enemy Unknown or any other game. Genre and ideas only.

## 3. Constraints

- Stack, save layer, PWA, i18n, ports and naming rules as in `AGENTS.md`: vanilla HTML, CSS,
  ES modules, no dependencies, no build step; pure rule modules; seeded randomness; content
  as data; all visible text in language files; English and German.
- Copy from the siblings where possible: Farreach's `save.js`, `store.js`, `lock.js`,
  `i18n.js`, `platform.js`, `rng.js`, `tools/serve.py`, shell (title, settings, install
  warning) and `sw.js`.
- Licensing (confirmed by the owner): code under PolyForm Noncommercial 1.0.0 like the
  siblings, so third parties may not use it commercially. SCP-derived material (text,
  translations, later images) lives in its own folder under CC BY-SA 3.0 with its own
  license file and a credit for each article.
- Public GitHub repository with GitHub Pages deploy; the owner allowed creating and
  publishing it.
- **Two channels** (owner): a stable release others can play, which is not broken by work in
  progress, and a testing build that may break at any time. *(call, how)*:
  - `thomaslazar/redact` serves the release at `thomaslazar.github.io/redact/`, deployed
    from `master`. Pushing there needs the owner's go-ahead each time.
  - `thomaslazar/redact-testing` serves the testing build at
    `thomaslazar.github.io/redact-testing/`. It has no history of its own: the agent pushes
    the current work branch to its `master` freely during a plan, and its own Pages
    workflow deploys it.
  - The deploy workflow knows which repository it runs in and marks the testing build:
    another name ("Redact Testing"), a differently coloured icon, a "TESTING" mark on the
    title screen and install card.
  - Both share the `thomaslazar.github.io` origin, so the testing build uses its own
    prefix for storage and caches (`redact-test-`), and the release's `sw.js` must not
    delete `redact-test-` caches. Saves are not shared between channels.

## 4. Approaches considered

**How to start building.**
1. Throwaway prototype in `proto/`, then the real game.
2. Real game from day one, deployed to Pages. **Chosen.**
3. Rules and a balance simulator first.

The owner chose 2: the plumbing is quick for an agent, and a deployed build can be tested on
the phone anywhere, while a prototype needs the local server. The simulator (3) is added once
there are numbers worth tuning.

**How a big breach plays.**
1. A live chase on the base map with snap decisions. Rejected: timer pressure is not fun,
   and a chase cannot be put down mid-way and picked up later.
2. Crisis cards: a short turn-based sequence of decisions, no timer. **Chosen.**

**How tests work.**
- A. Staffed rooms that produce. B. Test orders with risk. C. Full experiment design.
- **Chosen: A and B together.** A is the safe steady income, B the risky big payout. C may
  grow out of B later.

**How the site is laid out.**
- Side cut-away (genre default), rooms touching directly, corridor spine, player-built
  corridors.
- **Chosen:** a stack of top-down grid levels around one central elevator, in the spirit of
  the 1994 UFO base screen; corridors are a buildable room type. One elevator only; escape
  is made harder by upgrading it, not by more shafts (owner: more elevators get too
  complicated on a phone).

**Which anomalies.** Real SCPs first, originals maybe later (owner: not the creative type,
and agent-made anomalies would be mash-ups). SCP-173 dropped because of its restricted
original image. Chosen: SCP-999, SCP-049, SCP-106.

## 5. The site

- **Levels.** The surface level plus levels -1 and -2. Each level is a top-down grid of
  about 6×6 tiles (exact size left to the builder; it must fit a phone in portrait). One
  level is shown at a time; the player switches levels. *(call)* Level -1 is open at the
  start; level -2 must be excavated for funding before use.
- **Elevator.** One central elevator tile on every level, pre-built. Everything connects to
  it. Upgrades: a blast door per level landing, a lockdown that stops the car, a checkpoint
  at the landing.
- **Connection.** A room must touch the elevator or a connected room through a tile edge.
  Connections between neighbours are automatic.
- **Corridors** are a cheap 1×1 room type. They add distance and hold blast doors and
  checkpoints.
- **Rooms** take 1×1 or 2×2 tiles. Building costs funding and takes site time. *(call)*
  Rooms can be torn down for a partial refund; large-scale rebuilding comes later.
- **Room types** *(call, exact numbers left to the builder)*:
  - Surface only: Administration (pre-built; funding arrives here), Visitor Entrance
    (pre-built; new hires arrive here), Delivery Bay (pre-built; anomalies and D-class
    batches arrive here), Offices (raise the staff cap).
  - Any underground level: Corridor, Security Post (houses a security team that covers
    nearby tiles), Staff Quarters (beds for researchers and security), D-class Block (beds
    for D-class), Research Lab (needed for test orders and staff training).
  - Containment cells, one type per need: Safe cell (1×1), Humanoid cell (1×1), Keter vault
    (2×2). Each anomaly states which cell it needs. Deeper is safer: a Keter vault only on
    level -2.

## 6. Time

- Site time runs in real time while the game is open, using the device clock.
- While the game is closed, time keeps running for up to **24 hours**, then stops. The
  missing time is worked out when the game opens again (no server, no notifications).
- A pending big breach **freezes site time** until the player deals with it. Putting it off
  costs nothing, but nothing moves on either. *(call)* Away time after the breach began is
  not banked.
- A clock that jumps backwards never produces negative time. Clock cheating is not guarded
  against (single player).
- Hardcore mode (no 24-hour cap) is a later option.
- **Scale:** one site day is one real day. Building takes minutes to hours, tests take hours,
  the allowance is daily; the player queues work and checks in a few times a day.
- **Rush jobs:** any build, test or training can be finished at once for funding; the price
  rises with the time left. The starting budget is enough to rush the first handful of
  rooms, so a new game never starts with waiting.

## 7. Resources

- **Funding.** The Foundation pays a daily allowance for each anomaly held, more for more
  dangerous classes. It pays for building, hiring and salaries. *(call)* No game over:
  funding below zero blocks building and hiring until it recovers.
- **Research.** From routine study and test orders. Spent on upgrades, protocols and staff
  training.
- **D-class.** A stock used up by tests and breaches. *(call)* A small batch arrives every
  site week; more can be requisitioned for funding at a rising price per extra head.
- No survival resources (food, power, water).

## 8. Staff

- **Researchers** do routine study, run test orders and train staff. Scarce and costly.
- **Security** work in teams based at Security Posts. They cover nearby tiles and corridor
  segments, resolve incidents and unlock breach options.
- **D-class** are expendable: test subjects, bait, labour in emergencies.
- Researchers and security have a rank (*(call)* 1 to 3). Rank is raised by training in a
  Research Lab (research and site time). Higher-class anomalies need higher-rank staff to
  study, test or fight them. This is how the site grows into stronger anomalies.
- Hiring costs funding; new hires arrive at the Visitor Entrance after a delay. Staff need
  beds. Staff can be injured (out of action for a while) or killed.
- *(call)* Staff are individuals with a name or number (D-class: "D-4127"), a rank, a
  health state and an assignment to one room. Their room is their position in breaches.
  The UI shows them as counts per room, with the list one tap away.
- Away teams come in a later version.

## 9. Anomalies

**Intake.** Other sites send transfer requests: an anomaly, its class, its daily allowance
and a deadline. Accepting needs a free suitable cell, or one built in time. The first
request is SCP-999 and teaches the basics. **Transfer out** sends an anomaly to another site
for a one-time fee; its allowance ends and unread parts of its file stay redacted. New
anomalies added in later versions join the pool of transfer requests.

**The anomaly file.** Each anomaly has a document in Foundation style. It starts heavily
redacted. Test orders remove redactions one section at a time. What a section reveals is
useful: which breach options work, what raises or lowers its risk. Unread sections show as
black bars, and so do the odds of breach options that depend on them ("Need to Know").

**First slice** (credits and license notes in section 14):

- **SCP-999** (Safe, Safe cell). Friendly and playful; its slime causes euphoria. It never
  breaches in a harmful way. Its incidents are harmless wanderings with a small benefit
  (*(call)* injured staff recover faster, D-class unrest drops). The tutorial anomaly.
- **SCP-049** (Euclid, Humanoid cell). Talks, believes it is curing a "pestilence"; its
  touch kills and it raises the dead as SCP-049-2 instances. Tests include interviews.
  Breach: each person it reaches can become an extra threat, so sealing off areas matters.
- **SCP-106** (Keter, Keter vault on level -2). Corrodes matter and passes through walls.
  Breach: it ignores corridors and doors, going straight for people; blast doors do not
  stop it. Its special recontainment is a recall protocol that uses a D-class as a lure
  (*(call)* adult D-class only; the wiki version's age range is not used). Its vault's
  upgrades (lighting, surveillance) lower its incident risk.

Each anomaly is a data file: class, cell type, allowance, required staff rank, routine
study yield, test orders and their outcomes, incident table, breach behaviour, file
sections. Mechanics specific to one anomaly (049 creating instances, 106 ignoring doors) are
named behaviours in the rules that data files switch on.

## 10. Tests

- **Routine study.** Researchers assigned to an anomaly produce a steady trickle of research
  with almost no risk. It runs while away. *(call)* It never removes redactions beyond the
  first harmless lines.
- **Test orders.** The player picks a test from a short list for one anomaly (for example
  observe, expose a D-class, interview, stress test). Each costs D-class, researcher time or
  both, takes site time, and can be queued before closing the game. It pays more research,
  produces a test log, and removes redactions from one file section. Riskier tests teach
  more and can cause an incident or a breach. About four to six tests per anomaly.
- Test outcomes are seeded, so reloading never rerolls them.

## 11. Incidents and breaches

**Preparedness** is what the player sets up in advance: security coverage, containment
upgrades, corridor blast doors and checkpoints, elevator upgrades, and **standing orders**
(*(call)* a small list unlocked by research, for example "lock down the elevator on breach",
"seal the level on breach", "terminate exposed D-class"). Standing orders act during
incidents and while away, and add options to breach cards.

**Incidents** are small events: a containment fault, D-class unrest, an injured researcher,
a test gone wrong, a short escape. They roll against each anomaly's risk and the site's
state, and resolve on their own, also while away, against preparedness. They cost D-class,
staff health, repairs or funding. They appear in the site report.

**Breaches** are big events. They start as a warning and freeze site time. When the player
opens the breach, it plays as crisis cards:

- Three to five cards, turn by turn, no timer. The breach state saves after every card, so
  the game can be closed mid-breach and resumed.
- The anomaly moves along the site toward people by its own behaviour. *(call)* Each card is
  one step from one **zone** to the next, not one tile: a zone is a room, a run of
  connected corridor tiles, or an elevator landing. A step shows where it is, what is near,
  a few options. Three to five cards is the usual length, not a hard limit: a long route
  gives more cards; a short one fewer.
- *(call)* An elevator lockdown keeps the breach on its level; it does not end it. The
  anomaly then turns on the people on that level, so lockdown trades the site's safety for
  that level's staff. SCP-106 ignores it.
- The options come from what is built and staffed at or near that tile: "Send Security"
  needs a team in range, "Seal Corridor" needs a blast door, "Bait with D-class" needs a
  D-class nearby, "Lock down elevator" needs that upgrade. Some options cost lives ("seal
  with two researchers inside").
- Odds show as numbers when the relevant file section is read, as black bars when not.
- Distance matters: a cell far from people and the elevator gives more cards before anyone
  is at risk. Layout is preparation.
- The breach ends when the anomaly is recontained or reaches the surface. *(call)* Reaching
  the surface means the anomaly is lost to another site and funding takes a large one-time
  penalty.
- The outcome goes to the site report.

## 12. Reports and documents

- On opening the game after an absence, the **site report** summarises the time away:
  funding and research earned, D-class used, incidents, test logs, deaths, pending
  breaches.
- **Tone:** clinical Foundation document style by default, with dry humour in the routine
  paperwork (memos, requisitions, small incident notes). Breach cards and deaths stay
  clinical, never jokey.
- Redaction bars are the house style: in files, logs, odds and reports.

## 13. Look (placeholder until the art pass)

A schematic, blueprint-like look in plain CSS: rooms as labelled boxes on the grid, a
monospace typewriter font for documents, black redaction bars. No art yet. Art comes in a
later pass: the owner logs into Google AI Studio in a Playwright browser and the agent
writes image prompts. Images of real SCPs count as derivatives and go in the CC BY-SA
folder. *(call)* No image may resemble the restricted SCP-173 sculpture; SCP-173 is not in
the game.

## 14. Licensing and credits

- Code: PolyForm Noncommercial 1.0.0 (`LICENSE.md`, copied from the siblings).
- SCP material: its own folder with a CC BY-SA 3.0 license file and credits, including
  translations of SCP text.
- Credit format (from the SCP Wiki licensing guide): the work's name, the author's name in
  quotes, and a link to the source, plus credit to the SCP Wiki. For example: based on
  "SCP-049" by "Gabriel Jade", rewritten by "djkaktus" and "Gabriel Jade",
  https://scpwiki.com/scp-049.
- Checked on 2026-12-11: no special license notes on these articles.
  - SCP-999 by "ProfSnider".
  - SCP-049 by "Gabriel Jade", rewritten by "djkaktus" and "Gabriel Jade".
  - SCP-106 by "Dr Gears".
- Only article text is used. No wiki images or audio.

## 15. Updates and contributions

- The repository is public; others may contribute anomalies, rooms and events as data and
  text.
- On launch the service worker fetches the newest version (network-first). New content
  appears in the game without a reset: new anomalies join the transfer pool, new rooms
  appear in the build menu.
- Saves must load across versions: they store content by id, and a removed or renamed id
  needs a migration (as in Farreach).

## 16. Delivery

*(call)* Built and deployed in small milestones the owner can play, in this order: the
shell, save layer and an empty site with building; SCP-999 with staff, routine study and
tests; incidents, time away and the site report; SCP-049 and SCP-106 with breach cards. The
first version may run out of things to do once all three anomalies are held and the
upgrades are bought; new content in later versions is the answer, not stretched costs.

## 17. Left to the builder

- All numbers: costs, yields, risks, durations, grid size, team sizes, ranks. Tune them so
  a first SCP-049 breach is survivable for a player who built some security, and an
  unprepared site loses people. Write a `tools/sim.mjs` once the economy runs.
- The exact test list, incident tables and breach cards per anomaly, within section 9.
- File layout, the save schema, how SCP text joins the language files and the lang test,
  the screen layout of the grid, report and cards.
- The technical spec under `docs/superpowers/specs/`, `docs/game-design.md` and the
  architecture doc, written from this design.
