![design, published](https://img.shields.io/badge/design-published-0969da) ![verified 2026-10-24](https://img.shields.io/badge/verified-2026--10--24-6e7781) [![dev 4fe163d](https://img.shields.io/badge/dev-4fe163d-6e7781)](https://github.com/NexusTomorrow/server/commit/4fe163d) [![run 2026-10-24](https://img.shields.io/badge/run-2026--10--24-6e7781)](https://github.com/NexusTomorrow/server/actions/runs/40122991973)

The order we build the server core in, and where it stands. What each step builds is on [Server core design](Server-core-design); this page is about sequence and progress.

## The idea

### In short

We build the core in seven steps, and each one ends green in public CI and, where it has one, passes its check in game. The first goal anyone can see is milestone one: log in, create a character, enter the world, walk, see another player move, and `/say`. Milestone two, a living character, gives that character its items and gear, its looks, its abilities and the people it plays with. Milestone three is combat, and milestone four the world around it: quests, achievements and the wider economy. Each step gets its own plan once the step before it is done, so every plan starts from code that exists rather than code we assume.

### Why this order

The order follows what each step needs to be tested at all.

- **The codec comes before anything that sends a message,** because nothing that talks to a client can be tested until messages can be declared. The codec's converter also needs the leaves split out of the old code first, so steps 1 and 2 share one plan.
- **Messages are checked before the core skeleton uses them,** because a message the client misreads fails silently, far from its cause. Milestone one's go first, and the skeleton starts as soon as pregame's are verified, so the project stops depending on the old server. From Stage 2b on, each stage waits for the messages it uses, and the rest of the audit carries on behind it.
- **The core skeleton comes before milestone one,** because the milestone's checks run in the test harness, and the harness drives the server through the command layer the skeleton builds.
- **A living character comes before combat.** Combat is the longest and hardest system to build, and the character systems around it are largely understood already. Building them first gives combat a character that already has items, stats and abilities, and roughs in much of what combat needs on the way. Within milestone two the content pipeline and the world database conversion go first, because none of the rest works without the game's tables and its world, and the event stream and read model come in only as far as its systems need them.
- **The world comes after combat,** because quests and loot lean on it.
- **The web console and player portal wait for a public server,** since a private one manages its accounts from the server's console and every account already holds the full game. They aren't a numbered step: [Before a public server](#before-a-public-server) says why.

## The steps

| Step | Delivers | Done when | Status |
|---|---|---|---|
| **1. Repository** | The seeded repository, cut to the leaves that carry over, renamed, with nullable reference types on, tests and CI | Builds green with the leaves alone | Done on `main` |
| **2. Codec** | The declaration format, the source generator, a converter from the old message models, the client-facts table and its check | Every message declared; the facts check passes after fixing what it reports | Done on `main`: stage 3 closed after its review at `c6b56e9`. All 1,119 of the client's messages declared, 1,104 agree with the client's full layouts, 18 disagreements pinned. The message audit carries on alongside step 3: pregame has 27 of its 42 messages verified to their fields, world entry eight, movement eight, logout two, the unit stat updates two and the tagged wrapper one, chat 18, entity commands 20, and 397 more in the areas swept since: abilities, account inventory, cinematic, costume, friendship, group, guild, hazard, housing, info, instance, inventory, mail, map, marketplace, matchmaking, option, pet, player path, quest, spell, support and utility, counting `0x0759`, `0x0179` and `0x088C`, which the map, hazard and group sweeps moved to story, tutorial and entity |
| **3. Core skeleton** | Owners and their message queues, the map scheduler, the timer wheel, the gateway and transport, the write-behind queue, the command layer and CLI, the test harness | Harness scenarios for routing, the owner protocols, saves and the allocation gate pass | Stage 1, the pregame slice, is done on `main` at `e8da4aa`: the real client logs in through our own server and creates a character, on PostgreSQL 18, with no part of the old server running. Its systems are on [Host](Host), [Gateway](Gateway), [Owners](Owners), [Persistence](Persistence), [Command layer](Command-layer) and [Harness](Harness), and [Running a server](Running-a-server) has how to run it. Stage 2a, one character alone in the world, is done on `dev` at `1a27ee7`: select hands the character to its world's map, which sends world entry in the client's order, keeps where the character stands, saves it, and hands it back when it leaves or logs out to character select, all seen with the real client against our own server. Its systems are on [Map scheduler](Map-scheduler), [Timer wheel](Timer-wheel) and [Owners map](Owners-map). Milestone one's side of the protocol is now checked to the end ([each milestone's protocol first](#locked)): every member the server sends for logging in, character select and creation, world entry, walking, seeing others and `/say` is verified. Stage 2b is done on `dev` at `c224bc4`: two players see each other, watch each other walk and talk with `/say`, and the create screen offers the full set of races, classes and starts, all proven by the harness and still to be checked in game. Its systems are on [Owners map](Owners-map#other-players), [Owners realm](Owners-realm#chat-lines) and [Owners account](Owners-account#the-full-game) |
| **4. Milestone one** | Pregame on the lifted login front door; character list, create and select; world entry; movement relay; seeing others; `/say` | The milestone scenarios pass, and an in-game pass shows no add-on errors | Built on `dev` with Stage 2b; the in-game pass is still to do ([Milestone one, exactly](#milestone-one-exactly)) |
| **5. Milestone two: a living character** | In order: the content pipeline, which loads the game's tables from the server operator's own client files at run time and never ships them, and the world database conversion; inventory and equipment with the character sheet; appearance; the ability book and action bar, for display until combat; then friends, group, guild and mail. The event stream and read model come in as far as these need them. It's planned window by window: each of the client's windows, and the messages that light it | Every window it covers lights; each system's tests and in-game check | Planned |
| **6. Milestone three: combat** | Spells, targeting, telegraphs and the cast queue, with the geometry bake they need, on a character that already has items, stats and abilities | The combat track's tests and in-game check | Planned |
| **7. Milestone four: the world** | Quests and achievements, and the wider economy: loot, trade, crafting and the store | Each system's tests and in-game check | Planned |

### Before a public server

The web console and the player portal are built before the server is hosted publicly, outside the numbered steps, as a repository and a process of their own. They reach the server only through an authenticated admin API on a private address, one more front end of the command layer, and never connect to its database, so the portal can go down without taking the game with it ([Server core design](Server-core-design#commands-the-admin-api-and-the-web-app)). Until then operators use the server's console and, once they're built, in-game commands, and accounts come from `account create`. They're done when every command is refused without its permission and audited, and the origin and second-factor rules hold.

### Milestone one, exactly

The conversation that leads up to it, from logging in to the end of the loading screen, is on [Client protocol](Client-protocol). World entry takes these server messages and no more, sent in this order, with one report from the client before the last:

| Opcode | What it does | Note |
|---|---|---|
| **`0x00AD`** `EnterWorld` | Moves the client into a world, with a point for the world to load around. The character's own position comes later, from the world | First. The client accepts it only once a character is selected |
| **`0x0262`** `UnitCreate` | Creates the player's own unit | Verified to its purpose; its fields aren't yet |
| **`0x019B`** `PlayerUnit` | Names that unit as the player, the unit the client moves | Refused if the unit doesn't exist yet or has no base faction; a faction refusal can't be retried |
| **`0x08B8`** `UnitPathTypeChanged` | The player's path type, the client's only store of a unit's path | After the player's own `UnitCreate`. Without it the path reads 2147483647 |
| **`0x00F1`** `WorldSettings` | The world's settings, among them the period of the client's movement timer | Sent on every world entry. Verified to its purpose, and the timer's period to its meaning |
| **`0x0636`** `MovementControl` | Gives the client control of the unit's movement | The only way to grant it; without it the player can't move |
| **`0x06BC`** `PathState` | The player's path | The one message whose absence shows an add-on error |
| **`0x025E`** `PlayerState` | The player's own values: the amount of each currency, experience, item proficiencies, entitlements and the like. Most of the client's interface waits for it | Never a stub: even the first one has to be well formed, though its lists can start empty. Verified to its purpose; its fields aren't yet |
| **`0x00F2`** `WorldReady`, from the client | Says the world and the player are loaded | Sent once `PlayerUnit` and `WorldSettings` have arrived |
| **`0x0061`** `WorldEntryComplete` | Ends the loading screen | The answer to `WorldReady`, and the only way to end it |

Seeing others adds their `UnitCreate` (`0x0262`), their movement relayed in `UnitMovement` (`0x0638`), and `0x0355` `UnitDestroyed` when they leave. `/say` is the client's `0x01C3` `ChatSend`; it adds `0x01C2` `ChatSendAccepted` to the sender, which is how it sees its own line, and `0x01C8` `ChatMessageReceived` to listeners, on the client's built-in Say channel (type 4, id 0).

**Stage 2b built milestone one,** on `dev` at `c224bc4`. Other players appear within 128 world units and leave beyond 160. Each player's movement is relayed to the others, passing on only the movement commands verified against the client. `/say` reaches everyone within 155 units, with the server the only filter on chat lines and character names. The create screen offers the full set of races, classes and starts. The harness proves each of these with headless clients, and the in-game pass is still to do. Known gaps: appearance isn't part of it, so until milestone two every character shows as an untextured silhouette; a `/say` line's speech bubble hasn't been seen drawn; and the speaker's own line carries only its name, realm and unit.

**Every account holds the full game.** Until accounts store their own, every account takes the same defaults, so no free-to-play limit shapes how the server behaves: the highest premium tier (entitlement 22); the launch game's set (4, 10 and 14 to 21); 61 and 62, which open the Chua Warrior and the Aurin Engineer on the create screen; and every store licence at the cap the client's tables set (12, 3, 27, 23, 25, 26, 36, 71, 74 and 75). Of the loyalty program's perks (32 to 46) it holds only 42 and 43, which add marketplace orders and bids rather than any boost to play. Before character select the server sends them in `AccountEntitlements` (`0x0968`), the tier in `AccountPremiumTier` (`0x097F`), and `CreationLevelLimit` (`0x0036`) at 3 or more, which offers the Expert start. Logging out sends `LogoutCountdown` (`0x0092`) only in answer to a request, and ends any countdown it starts by sending one of 0.

The core sends a message once its purpose is verified and every member it sets is too, the rest going as defaults, and handles a client message once its fields are verified, or, on a row marked for it, once its purpose is and every member its handler reads is too ([Message audit design](Message-audit-design#the-test-that-holds-it); both decided 2026-10-18, built with step 3's second stage). So the audit's path to milestone one is done: every member world entry and seeing others set in `UnitCreate` (`0x0262`), `PlayerState` (`0x025E`) and `UnitMovement` (`0x0638`) is verified, as is every member the server reads from the client's own `ClientMovement` (`0x0637`). The tagged wrapper the client sends many of its messages in, `TaggedMessage` (`0x038C`), the control messages around movement and chat's channel messages are verified to their fields, and chat's lines, `ChatSendAccepted` (`0x01C2`) and `ChatMessageReceived` (`0x01C8`), to their purpose with every member the server sets verified, the client's `ChatSend` (`0x01C3`) to its purpose with its text and channel verified, and `UnitDestroyed` (`0x0355`) to its purpose with the unit id it names verified.

## Where it stands

### Step 1

Done on `main`:

- the repository seeded once from NexusForever's `game_rework` with its full history, and the old server trunk deleted in one commit;
- the eleven projects that carried over renamed to `NexusTomorrow.*`;
- the SDK pinned, central package management, and a test workflow that runs only when dispatched;
- the SRP6 session key fixed to always be 64 bytes (it came out at 63 bytes on roughly one login in 256, which would give the client and server different world ciphers);
- nullable reference types on in nine of the eleven projects, with `Network.Auth` and `Network.World` left for step 2, which has since turned them on;
- the code standard adopted and enforced in the build, with the tree normalized, formatted and renamed to it.

Both run-time checks the nullable work left owed are done, on a machine with a client: `MapGenerator` extracted all 384 tables for step 3's first stage, and `ClientConnector` wrote its `config.json` from the first-run prompts and started the client. `ClientConnector` sits in the client's own folder, and finds the client and its settings there however it's started.

### Step 2

The codec is built and on `main`: the bit reader and writer, the hot-path switch, the declaration language, the source generator, and the client facts table with its check. All 1,119 of the client's messages are declared, and the facts check is the proof: 1,104 agree with the client's full layouts, and 18 disagreements are pinned, each with its reason. How it works is on [Codec](Codec), and how it was built on [Codec design](Codec-design).

**An audit of every message carries on alongside the build.** We assume every message and opcode we inherited is wrong until the client says otherwise, and check each one against the client: its layout, then what it's for and what each field means, and for milestone one's flows, the order the client expects. Each declaration records how far it's verified, a test holds it there, and until then it carries a neutral name, so nothing is used before it's checked. The design is on [Message audit design](Message-audit-design), and the results are the generated [protocol reference](Messages).

**Where it stands:** 483 messages are verified to their fields. Pregame (login, realm select and character select) has 27 of its 42, world entry, the tagged wrapper, movement with both dashes, the unit stat updates and logout 21, chat 18, entity commands 20, and the other 397 in the areas swept since: abilities, account inventory, cinematic, costume, friendship, group, guild, hazard, housing, info, instance, inventory, mail, map, marketplace, matchmaking, option, pet, player path, quest, spell, support and utility, counting `0x0759`, `0x0179` and `0x088C`, which the map, hazard and group sweeps moved to story, tutorial and entity. Thirteen of pregame's, `0x0117` `CharacterList` among them, and `0x0262` `UnitCreate`, `0x025E` `PlayerState`, `0x00F1` `WorldSettings`, `0x0689` `WorldRemovalWarning`, `0x0637` `ClientMovement`, `0x0638` `UnitMovement`, `0x00FB` `FallingDamage`, `0x0092` `LogoutCountdown` and the connection's four reports, `0x0240` `FrameTimeReport` among them, are verified to their purpose, as are 194 messages in the areas swept since, 9 in chat, 14 in entity commands and reward's `0x092C` `RewardPropertiesChanged`; the core may send or handle each once every member it sets or reads is verified. The 71 messages the 16042 client never acts on are marked dormant, so the server never sends or handles them, and the client has been seen taking 10 messages' layouts as declared ahead of their meanings ([Messages](Messages)). What's left for milestone one is under [Milestone one, exactly](#milestone-one-exactly).

## Decisions

### Locked

**There's no upstream.** The repository was seeded once and is never synced: no cherry-picks, and no comparing against NexusForever's server. The trunk is replaced, so upstream's changes to it don't apply, and the leaves have already moved on.

**One plan per step,** written when the step before it is done.

**A living character before combat** (decided 2026-10-24). After milestone one comes milestone two, the character's own systems and the windows they light; then combat as milestone three, and the world as milestone four. [Why this order](#why-this-order) has the reasoning.

**The web app stays out of the game's failure domain** (decided 2026-10-24). The web console and the player portal are their own repository and process, and reach the server only through the admin API. A portal that goes down is an inconvenience; a game server brought down by something that isn't the game is the bigger failure.

**Each milestone's protocol before its server work** (decided 2026-10-21, milestone by milestone since 2026-10-23). After Stage 2a, server work waits until the messages it uses, and the client's rules around them, are checked. Milestone one goes first: `UnitCreate` (`0x0262`), `PlayerState` (`0x025E`) and `ClientMovement` (`0x0637`) to their fields, the rest of the connection and unit messages, and the client's rules that milestone one depends on. Then Stage 2b goes ahead on a plan of its own, and the rest of the client is read behind it, each system's messages before that system's server work starts. Every system after Stage 2a talks to the client in messages nobody has checked yet, and a wrong guess about one costs far more once code is built on it. The audit's rungs are on [Message audit design](Message-audit-design).

**One world.** An open-world zone is one map that every player in it shares, never split into layers or shards, so the people in a place can always see each other. Capacity work goes into making a crowded map cheaper to run, and once step 3 lands a load test measures how many players one map holds. [Server core design](Server-core-design#ownership-and-the-tick) has the rule, and [Map scheduler design](Map-scheduler-design) how maps run.

**Built to be hosted publicly.** The core is designed, built and documented for a public deployment: Linux as the reference host, client ports hardened against hostile input, backups with a tested restore, outside monitoring, and DDoS protection at the host. A fresh install still binds everything to loopback, so going public is configuration. [Server core design](Server-core-design#hosting) has the details.

**Out of scope for the core:**

| Area | Why |
|---|---|
| **Creature AI and the volume of combat rules** | The combat track's work. The core fixes the combat contract and the effect engine's shape |
| **Content volume** | The core builds the pipeline; filling the world is content work |

### Rejected

| Idea | What killed it |
|---|---|
| **Keeping a playable server running through the rebuild** | It would mean refactoring the old trunk in place, which the [server core design](Server-core-design) rejects. The cost is a dark period until milestone one |
| **Syncing with NexusForever** | The trunk it changes is the part we replace, and the leaves have diverged |
| **Building game systems before the core skeleton** | Every system would be written against plumbing that's about to change |

## Verification status

| Claim | Basis |
|---|---|
| **Steps 1 and 2, and step 3's Stage 1, Stage 2a and Stage 2b, build and their tests pass** | The CI run in the header badge: 1,277 of 1,277, step 1's seven among them, and the Release build's checks |
| **Two players see each other, walk and talk** | The harness's world scenarios, with two headless clients; not yet seen with the real client |
| **One character alone in the world works with the real client** | Seen against our own server on 2026-10-18: entry at the configured start in the client's order, the map ticking 40 times a second with none skipped, Log Out back to character select, Exit Game, a closed client and a killed one logging back in, and the chosen path shown. Dashing and sprinting don't work yet |
| **The SRP6 key fix** | A test that fails on the old derivation and passes on the new one |
| **`MapGenerator` still works** | Run against a real client for step 3's first stage: all 384 tables extracted |
| **`ClientConnector` still works** | Run against a real client: it asked for the host and language, wrote `config.json` and started the client |
| **The pregame server works with the real client** | The client logged in and created a character on our server; a mixed-case email logs in too; a wrong password is still to be tried with it |
| **Milestone one's message list** | Established from the client; the in-game pass that opens every window once is still to do |

## Open questions

- What enables the level-50 entry on the create screen.

## Where the code lives

| Piece | Path |
|---|---|
| What each step delivers | `Source/`, `Tools/` |
| The tests behind each step's status | `Tests/` |
| The CI workflow that runs them | `.github/workflows/test.yml` |
