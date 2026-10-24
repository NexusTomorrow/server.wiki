![design, published](https://img.shields.io/badge/design-published-0969da) ![verified 2026-10-23](https://img.shields.io/badge/verified-2026--10--23-6e7781)

The design for the server core we're building: how one process splits the game between owners, how every message is declared, how state reaches the database, how the core is hosted, and how we check all of it against the client. Step 3's first stage, the pregame server, is built and the rest is agreed; [Roadmap](Roadmap) says in what order it gets built and how far along that is. Creature AI, the volume of combat rules and the volume of content are out of scope here: this page fixes their shape, not their contents.

## The idea

### In short

One process holds three kinds of owner (the account, the realm, and one per map instance), each single-threaded over its own state and reached only through its message queue. A gateway holds every client connection and routes each message by an opcode table, checked against the tag the client already puts on most of its messages. Every message is declared once, with the width of every field, and its reader and writer are generated from that declaration and checked against the client's own layouts. An open-world zone is one map that everyone in it shares. The core is built to be hosted publicly, and ground truth is the client and play, never agreement with another server. In pattern terms, the owners are actors built by hand around a game loop, and entities are classes composed from components, not an entity component system.

### Why a new core

NexusTomorrow started from NexusForever's `game_rework` branch. We kept the leaves that carry over cleanly (the game table layer, the enums, cryptography, file IO, the map tools) and we're rewriting the trunk: process topology, threading, entity lifecycle, persistence, the codec and verification. The login front door lived in the trunk too, and the core's first stage has rebuilt it around the old sign-on message models; permissions and GM command definitions come back later, lifted from the old code when the core is ready for them.

**The trunk gets rewritten either way.** The player core, maps, the send path and persistence are mostly plumbing that this design replaces, whichever route we took.

**The riskiest systems need mechanisms the old trunk doesn't have:** one event dispatch, transfers between owners, replication that serializes a change once, server-side geometry, a settled content API. Retrofitting them into code written on the assumption they don't exist costs more than building on them from the start.

**Most of the future is new behaviour anyway.** The old server sent 270 of its 609 message models. The game rules port: about 40 to 45% of the old game code is rules that carry over nearly as written.

The cost is a dark period. There's no playable server of our own until milestone one runs. What would reverse the decision is a need for a continuously playable server built from our own code before then, or too few hands to carry the porting. Neither holds today.

### What the client fixes

The client is fixed, and these facts about it shape everything below.

| Fact | What it decides |
|---|---|
| **Most client messages travel under a routing tag, one fixed per opcode:** 3, 11 or 19, which we read as the world, the realm and the account. Some go untagged, the login and character select's requests among them, and some tagged ones go before the world | Three owning sides; the opcode table routes to them and checks the client's tag |
| **One socket per session**, and the client changes server only at login or Realm Select | Maps in other processes would need every session relayed to them; in one process the gateway hands each message straight to its owner |
| **The client owns its own movement** and drops server movement for a unit it controls | Corrections revoke control, move with a time reset, and grant it back with `RebuildMovement` set, without which the server's earlier track keeps playing |
| **Stats, properties and unit state replicate as absolute snapshots, while movement keys append to a running track,** with no culling or cap on the client, and duplicate creates are ignored. The client clamps a movement key older than its newest up to that key's time | AOI (area of interest, who is sent what) is ours. Resending a snapshot is safe; a movement resend sets `UnitMovement.Reset`, and movement is never conflated |
| **The client never extrapolates another entity:** after its last movement key, it holds there until the next one arrives | Sending a distant entity fewer keys means playing it later, not just sending less |
| **The update interval is 125 ms by default**, settable from 25 to 1,000 ms per instance in `WorldSettings` (`0x00F1`), with a clock per entity. It's the period of the client's movement timer, though the client also sends movement outside it, and a value set in one world holds until the next world's `WorldSettings` | The tick rate and the update interval are ours to choose, per instance |
| **The server decides every spell outcome**; the client predicts only the global cooldown | Every hit test and all combat geometry live on the server |
| **The client evaluates the same table rows the server must:** spell conditions, target rules, prerequisites, telegraph shapes | Shared evaluators have to agree with the client's |
| **The transport pings with raw opcode 0 every 500 ms** and expects opcode 1 back | The gateway answers it |
| **384 game tables**, all loaded by the client, with their schema embedded | All 384 are typed data, and the client's schema is the authority |
| **Never shipped with the client:** spawns, patrols, loot, vendor stock, creature AI, encounter scripts, trigger volumes | Ours to invent or source |
| **A cast is sent once its blocker has 500 ms or less left** | The server keeps one pending cast per caster, not a tolerance |
| **Crowd control needs two messages with one id:** the `CCStateSet` spell effect and message `0x087F` | Crowd control is a two-message protocol |
| **Effect ticks never run on the client**, and effect flag `0x2` means "until removed" | The server emits every tick's result |
| **The client was built for many realms:** account-level state travels under the account's tag and character-level social state under the realm's | Account friends and their presence live on the account owner, character friends on the realm |
| **The client hides no unit by phase or stealth** | Hiding a unit from a viewer is the server's job: a per-viewer visibility predicate filters the fan-out |
| **The client runs only a shape check on a character name, and no check on a channel chat line** | The server is the only text filter |
| **The client copies some lists into fixed arrays with no bound:** `0x010B`'s 260 and 5, `PlayerState`'s 54 | Each list the server sends declares the client's capacity, and the writer refuses to write past it |
| **A unit's path is kept only from `UnitPathTypeChanged` (`0x08B8`)**, and reads 2147483647 without it | World entry sends it for the player |
| **An entitlement's count is the character's plus the account's,** capped at its table row's maximum, and the trade money limit applies only under reward property 20 of `RewardPropertiesChanged` (`0x092C`) | Entitlements live on the account owner, and the account's base set goes before character select |
| **The client confirms a logout countdown at its deadline, whether or not it asked for one** | The server sends `LogoutCountdown` only in answer to a request, and ends any countdown it starts by sending one of 0 |
| **Revoking movement control also switches off the client's knockdown-break dash** | Stun and root revoke nothing until the spells and combat wave is designed |
| **An action set's ability slots name spells the client already holds,** from `AbilityBookChanged` (`0x01A0`), and `ActionSetChanged` (`0x019D`) reads result 1 as Ok, showing an error for any other | The ability book goes out before any action set, and an accepted change answers with result 1 |
| **A unit's look is laid over its own only when `UnitVisualsChanged` (`0x0905`) sets its temporary bit;** clear, its race and gender become the unit's own and its bone values apply | A real look change goes out with the bit at 0 |
| **The client fills underwear into an empty chest or legs slot itself** | The server sends no item for either; an empty slot is enough |

## How it fits together

### The shape

```mermaid
flowchart TD
    CL["Client connections"] --> GW["Gateway"]
    WEB["Web console and portal, a process of their own"] -->|"authenticated, private address"| API["Admin API"]
    API --> CMD["Command layer"]
    CLI["CLI"] --> CMD
    GW -->|account rows| AC["Account owner"]
    GW -->|realm rows| RE["Realm owner"]
    GW -->|map rows| MA["Map owners"]
    RE -->|P8| AC
    AC <-->|P5, P9| MA
    GW -->|telemetry, reports| OPS["Operations sink"]
    CMD --> AC & RE & MA
    AC & RE & MA -->|saves, loads| WB["Write-behind queue"]
    WB --> DB[("PostgreSQL 18")]
```

| Owner | Holds | Runs on |
|---|---|---|
| **Account** | Accounts, entitlements, account currency, account-wide collections, account friends and their presence | Its own thread |
| **Realm** | Characters at rest, presence, chat, character friends and the rest of social, guilds, groups, housing communities, mail, matching | Its own thread, built as modules |
| **Map**, one per map instance | The world: its entities, and the characters in it | A shared pool for the long tail of maps, or a dedicated thread for a heavy one; each map runs on one thread at a time, to its own deadline |

The gateway frames, decrypts and unwraps each message, looks up its opcode's row in the opcode table, checks the client's tag against it and posts the message to the owner's message queue. It also runs the login exchange itself, and never touches game state. A message the client sends untagged is routed by its row alone, so login goes to the account owner and character select to the realm. Everything else in the process, the admin API and the write-behind queue included, talks to owners by message.

**Ownership follows the client's routing.** The client was built for many realms, so account-level state lives on the account owner and character-level social state on the realm. The realm feeds the account owner the presence its account friends see (P8), and the account owner delivers account-level items into the inventory of the map holding the character (P9).

### Knobs

| Knob | Default | Sets |
|---|---|---|
| **`CastQueueWindowMs`** | `500` | How early a queued cast may arrive, the client's own default |
| **`EventCascadeLimit`** | not set yet | How deep events raised by event handlers may chain in one drain |
| **`MaxUnsentBytesPerSession`** | not set yet | The soft limit on a session's unsent backlog |
| **`UnsentOverLimitSeconds`** | about `10` | How long a backlog may stay over the soft limit |
| **`HardUnsentBytesPerSession`** | several times the soft limit | The backlog that drops a session at once |
| **`AdminApiUrl`** | loopback | Where the admin API listens for the web app, which signs in to it with a credential of its own |

AOI and sleeping cells have their own settings, listed with them below. The gateway's, the owners', persistence's and the map scheduler's knobs, the tick and the update interval among them, are on each system's own pages.

### The systems

The core is built as these systems. Each one's design is on this page until the work to build it is planned; then it moves to a page of its own, and an explanation and reference pages follow once it lands, as [Documentation standards](Documentation-standards#a-systems-pages) describes. This table always points at a system's current page.

| System | Does | Described on |
|---|---|---|
| **Host** | Composition root, configuration, start-up and orderly shutdown | [Host](Host), [Host design](Host-design) |
| **Gateway** | Client connections: framing, decryption, the opcode table, login, and each session's writer | [Gateway](Gateway), [Gateway design](Gateway-design) |
| **Codec** | Reads and writes every message from one declaration | [Codec](Codec), [Message audit design](Message-audit-design) |
| **Owners** | The account, realm and map owners and their message queues | [Owners](Owners), [Owners design](Owners-design) |
| **Map scheduler** | Runs maps to their deadlines on the pool and dedicated threads | [Map scheduler](Map-scheduler), [Map scheduler design](Map-scheduler-design) |
| **Timer wheel** | Millisecond timers, waits and cooldowns per owner | [Timer wheel](Timer-wheel), [Timer wheel design](Timer-wheel-design) |
| **Event stream** | Typed game events per owner, dispatched from a queue | [Events and read models](#events-and-read-models) |
| **Read model** | What a map needs from the realm or account, pushed as refreshes | [Events and read models](#events-and-read-models) |
| **Entities** | World entities, units, players and creatures, and player components | [Entities, replication and the codec](#entities-replication-and-the-codec) |
| **Replication** | Dirty sets, AOI, serializing once, the flush | [Entities, replication and the codec](#entities-replication-and-the-codec) |
| **Persistence** | Change sets, the write-behind queue, id blocks, one context per schema | [Persistence](Persistence), [Persistence design](Persistence-design) |
| **Rules** | The cast evaluator, the effect engine and the shared formula curves | [Authority and combat](#authority-and-combat) |
| **Content** | Tables, content files, the importer and validator, trigger volumes | [Content and encounters](#content-and-encounters) |
| **Encounters** | C# scripts bound by data id, the signal router, waits | [Content and encounters](#content-and-encounters) |
| **Command layer** | Typed admin commands, permission checks and the audit | [Command layer](Command-layer), [Command layer design](Command-layer-design) |
| **Admin API** | The command layer's remote front end, for the web console and player portal in their own process | [Commands, the admin API and the web app](#commands-the-admin-api-and-the-web-app) |
| **CLI** | The local command front end | [Command layer dispatcher](Command-layer-dispatcher#front-ends), [Host](Host) |
| **Harness** | The server in-process with headless clients, and its controls | [Harness](Harness), [Harness design](Harness-design) |
| **Tools** | Bring-up, the content importer and validator, later the geometry bake | [Repository and releases](#repository-and-releases) |

## Decisions

The systems step 3 builds first, the host, the gateway, the owners, persistence, the command layer, the harness, the map scheduler and the timer wheel, have pages of their own, what's built and its design, linked from [the systems](#the-systems). What's below is the rest of the core, and the decisions that span systems.

### Ownership and the tick

**One world.** An open-world zone is one map instance that every player in it shares, never copied into layers, shards or channels, so the people in a place can always see and interact with each other. A crowded zone is answered by making its map's tick cheaper: AOI, update rates, a dedicated thread. Instanced content (dungeons, raids, PvP, housing) stays instanced, as the game designed it. The four classic starting zones are open world in the client's tables, so each is one shared map too; the new-player tutorial and the maps around it carry a marker no continent has, and are likely instanced once it's understood. That makes one map's capacity the ceiling on how many players can gather in one place, and the load test under [Hosting](#hosting) measures exactly that.

The owners themselves, their message queues, how a character passes between them and the protocols between them are on [Owners](Owners), and what a map's tick does on [Owners map](Owners-map). How maps share the process, the tick and the update interval included, is on [Map scheduler](Map-scheduler), and how owners keep time on [Timer wheel](Timer-wheel). Each links its design page for what's still to build. What follows is the rule for what runs at all.

**Only what a player can reach runs.** Each grid cell in a map carries an awake flag, recomputed when a player crosses a cell boundary.

| State | When | What runs |
|---|---|---|
| **Awake** | A player is within the wake radius | Full AI, sent to clients |
| **Offline** | An ambient population with no player near | A zone director moves the population's record at its own cadence; no creatures exist |
| **Asleep** | Static and named spawns with no player near | Nothing. Respawns and cooldowns stay correct because timers are absolute |

The radii nest (fold back beyond become real, become real at or beyond wake, wake beyond AOI's admit radius), so nothing is ever seen asleep and records don't thrash, and a cap limits how many records turn real per check. Creatures in combat, encounters in progress and map-level systems (public events, respawn timers, the director) stay awake regardless. The settings are the wake radius, the become-real and fold-back radii, records turned real per check, and the director's cadence per map type. The core builds the cell flags, the skipping, a slot in the tick for map-level systems on their own cadence, and the call that turns a record into creatures and back; what the director decides belongs to the combat track.

### Entities, replication and the codec

**Entities are classes in a shallow hierarchy that mirrors the client's entity types:** world entities, units, players, creatures and the rest. A player's state is a set of components, each registered once against a lifecycle: load from the saved character, tick only if it opts in, snapshot for saving, send on world entry at a declared position, dispose. The world-entry order is client protocol, so a start-up check fails if a component skips the lifecycle or is missing from the order.

**A change is serialized once.** Each entity keeps a dirty set; at the flush, each changed message is written once into a pooled buffer and fanned out to every session whose AOI list holds that entity and whose viewer the per-viewer visibility predicate admits. The client hides no unit by phase or stealth, so hiding one is the server's job; the predicate admits every viewer by default. Each session's single writer then encrypts its own copy with its own key.

**A slow client catches up instead of replaying.** A newer snapshot of the same kind for the same entity replaces an unsent older one in a session's send queue (conflation). Movement is never conflated: a key the client blends appends to the entity's running track, so dropping an unsent `UnitMovement` would lose keys, and a movement resend sets `UnitMovement.Reset`. So what lingers in a lagging backlog is events and entry bursts. Two limits decide when a session is dropped, and no other session ever waits on it:

- **Past the soft limit,** `MaxUnsentBytesPerSession`, a session is dropped only if its backlog stays above it for `UnsentOverLimitSeconds`, so world entry, a packed capital or a decorated house never trips it.
- **Past the hard limit,** `HardUnsentBytesPerSession`, it's dropped at once, which bounds memory against a client that reads slowly on purpose.

The console shows each session's backlog.

**AOI lives inside each map, and everyone in range is visible** unless the per-viewer predicate hides them. An entity is admitted at one radius and dropped at a larger one, with a limit on swaps per check. Distance sets how often an entity updates, not whether it's seen: nearby entities at the instance's update interval, distant ones in slower tiers.

- **A slower tier sends fewer keys and plays the entity later,** by a timestamp offset of its own. The client plays each entity's keys at their own timestamps, not at the update interval, and never extrapolates. So a tier's rate is ours to choose, as long as its offset covers its key spacing and jitter; fewer keys on the old schedule would make a distant player stop and start. An entity that changes tier must have `UnitMovement.Reset` set: without it, an entity moving to a faster tier stalls, because the client holds an older key at its newest key's time.
- **Creatures go as path or spline segments** the client plays on its own, which costs little at any distance.
- **A per-viewer cap stays only as a safety valve,** set high per map type and filled by priority: group first, then target, then whoever is attacking the viewer, then nearest.

The settings are the admit and drop radii, the tiers and their update rates, the safety cap per map type, the priority order and swaps per check, with defaults set from play at milestone one. The cost is that a crowded map's outbound traffic grows with what its players can see, which the load test measures.

**Movement is validated and relayed.** The server checks speed, jump distance, clock skew and any displacement the client runs itself, and keeps each entity's timestamps monotonic. A `ClientMovement` command outside the client's confirmed list is refused, except commands 3 and 25, which are logged until the client's keyed path is read. On a violation it revokes control (`MovementControlEnd`, `0x0639`), moves the unit with a time reset, and grants control back (`MovementControl`, `0x0636`) with `RebuildMovement` set; without it the server's earlier track keeps playing after the grant.

**Each message is declared once.** A declaration is a C# type marked with its opcode and direction, every field carrying its bit width and signedness, plus four computed shapes: a string, a counted array, a union picked by a type field, and a byte-aligned blob. A source generator writes the reader, writer and size for both directions, so the test harness's client side comes from the same declaration as the server's. **A field without an explicit width is a build error,** and a count's width isn't the client's capacity: the client copies some lists into fixed arrays with no bound, so every list the server sends declares its client capacity, and the writer refuses to write past it. A one-off converter turned the old message models into declarations, and was deleted once its work was proven. [Codec](Codec) has how it fits together, its reference pages the declaration format, the generator's rules and the facts table, and [Codec design](Codec-design) the conversion.

### Events and read models

**Each owner has one typed event stream,** about 46 events. Five of them carry nearly half the bindings: creature killed, progress granted, entity activated, area presence and quest completed.

**Dispatch is queued.** Events raised during a tick are drained after the entity update and before the replication flush, looping until the queue is empty. Events raised by handlers join the same drain, up to `EventCascadeLimit` levels deep; past that the cascade is logged and cut. No handler ever runs inside another handler's stack.

**Consumers find their rows through indexes, not scans.** Quests, achievements, challenges, path missions, public events, reward tracks and scripts match table rows through indexes built at load, keyed by type and data id, so an event touches only the rows that name it.

**Crossing owners is a message.** Five kinds of event leave a map: guild progress, realm-first claims, content results, account grants and read-model refreshes.

**Prerequisites read a pushed read model.** Of 273 prerequisite types, 170 can be answered from the map's own state and 38 need data the realm or account pushes as refreshes, such as guild membership and entitlements. The other 65 are unknown or deprecated, and fail closed.

**An entitlement counts the character's and the account's together:** a character's count of one is its character count plus its account count, capped at the table row's maximum. The base set (10 and 14 to 19) is the account's, sent before character select, and the trade money limit is a gate of its own, needing reward property 20 of `RewardPropertiesChanged` (`0x092C`) at world entry.

**Every collection check goes through one interface:** mounts, pets, flair, costumes, dyes and titles. Each type declares whether it's per character or per account, as data, and storage follows that scope.

### Authority and combat

**The server decides everything** except the player's own movement, which it validates, and displacement the client runs itself (ForcedMove, effect type 3, and VectorSlide, type 142), which it validates against the effect's own math. It runs the same math for creatures.

**The cast evaluator does the client's checks, from the same columns:** edge-to-edge range (minimum, maximum and vertical), facing, line of sight and its two opt-outs, the 11-bit condition vocabulary, crowd-control masks, the global cooldown kinds and charges. A failed check returns the cast result the client would show. A cast that arrives while its blocker has `CastQueueWindowMs` or less left takes the caster's single pending slot and starts when the blocker ends.

**Effects run on the timer wheel in milliseconds:** delay, tick, duration, and "until removed". The server emits every tick's result. Handlers for the 150 effect types decode their data words through the client's own per-type schema, and get built in order of how often each type appears in the tables.

**Telegraphs are nine shapes.** A target is hit when its centre lies inside the shape grown by its hit radius (not grown under flag `0x200`), gated by the effect's phase flags.

**Crowd control is two messages with one id**, the `CCStateSet` spell effect and message `0x087F`, removed with `0x0880`, and timed by the same `GameFormula` curve the client displays. The rating curves are one shared family, for the same reason.

**Two interim defaults hold until the evidence exists.** Line of sight passes, counted and logged, until the geometry bake exists. Stun and root revoke nothing yet: revoking movement control also switches off the client's knockdown-break dash, so an interim revoke waits on the spells and combat wave's design.

**The server is the only filter a character name or a chat line meets.** The client runs only the shape check on a name and no check on a channel chat line. Each text type is checked against its client rule record (flags, minimum, maximum), the client's strictest word filter runs on names and chat lines, and a chat line is held to 1 to 499 UTF-16 units. The filter's lists are read from your client's tables at run time, never copied into the repository.

**The map tick allocates nothing in steady state,** asserted in the test harness. The runtime uses Server GC, switched to sustained low latency after load.

### Content and encounters

**All 384 tables load once at start-up** as typed, immutable data, each checked against the client's embedded schema.

**World data is files, and the database is built from them.** One JSONL file per zone, one record per line: spawns, trigger volumes, spline bindings, our vendor stock and loot, creature overrides, script bindings. Records are sorted by id with a fixed key order and canonical numbers, and hold no client strings. An importer rebuilds the read-only `content` schema from the files in one transaction.

**A private pack can layer over the public files.** Should a licence ever bring server data that can't be public, such as drops, spawns or creature AI, the importer layers a pack from the server's own disk over the public `Content/` files, the private one winning. Public CI validates the public pack and the local tier validates the private one. Nothing from a private pack reaches the repository: no ids, constants or names in code, tests or commits. Behaviour in it is data the public engine runs, because on the FSF's reading a private script assembly loaded into the server would form one combined program with it under the AGPL.

**Ids are permanent.** A spawn id carries its zone: the world id in the high bits and a per-zone sequence below.

**The existing world database is converted once,** by a direct parser: 78,031 spawns plus hand-built instances.

**Validation runs in two tiers.** The public tier checks format, id uniqueness, enum ranges and that every script name exists. The local tier, which needs the client's tables, checks every id against the client and reports coverage: worlds without spawns, vendors and quest givers not placed. That report drives content work.

**Creatures' presentation comes from the client's own data.** A small per-creature sequencer runs the client's `Creature2Action` rules (birth, death, combat and awareness events, random branches, waits) as visual effects, plus the bark text. It carries no fight behaviour, because those rules carry none.

**Encounters are C# scripts bound by data id:** a spell's script id, a creature, a map or instance, a quest, a public event or a trigger volume.

- A signal router dispatches spell effect type 81 (selector, signal id, payload) by signal id.
- Handlers cover spawn, death, entering combat, signals and entering a volume.
- `await Wait(ms)` resumes on the map's timer wheel, on the map's thread, without allocating, and is cancelled when its entity despawns or its map unloads.
- Scripts hold ids and look them up again after every wait. The registry is built at start-up.

**Trigger volumes are content too,** keyed by the volume ids the tables already reference. A one-time generator seeds them from the objectives' marker locations, which cover 468 of the 511 volumes; the other 43 are placed by hand. Each map tests only players against them, through its grid, with hysteresis on enter and leave.

**Collision, line of sight and navigation come from an offline bake** of the client's terrain and model files, extending the map generator. Its output is built from the client, so it stays on your machine with the rest of your client data.

### Commands, the admin API and the web app

Every admin action is a typed command, whichever front end it comes from; the commands, their permissions and their audit are on [Command layer design](Command-layer-design). This section is the web side.

**The web console and the player portal are a repository and a process of their own,** because nothing that isn't the game shares the game server's failure domain. A portal that goes down is an inconvenience; a game server brought down by something that isn't the game is the bigger failure. So a flood on the web side costs the portal, never a map tick, and the portal can run on another host behind a CDN. The web app reaches the server only through the admin API, and never connects to the server's database.

**The admin API is the command layer's remote front end:** an authenticated listener in the server process, on loopback until it's configured for a private address, carrying typed commands to the dispatcher and the live feed out. The commands' definitions and permission keys are the contract the two repositories share. The server builds its side (the command layer, permissions, the audit, runtime settings, the live feed and the admin API), and the web app builds its own (sign-in, origin rules, the admin area and the portal) against it.

**Signing in to the web uses the same credential as the game,** checked against the account's SRP6 verifier through the admin API. Holding any console permission requires an enrolled TOTP second factor, enforced at the admin gate and when a role is granted. The web app keeps its own sessions, with expiry and revocation; sign-in attempts are rate-limited, antiforgery is on, and it refuses to start without a configured Data Protection key.

**The web console accepts only its own origin.** `WebSocketOptions.AllowedOrigins` is set, since ASP.NET Core accepts WebSocket connections from any origin by default; CORS is off on the Blazor hub, with a Content Security Policy, `X-Frame-Options` and WebSocket compression off.

**Runtime settings are a typed registry** (type, limits, default, description, when a change takes effect). Owners read an immutable snapshot at the start of each tick, swapped by the command layer, and the audit records old and new values.

**The player portal replaces creating accounts by console command.** It covers registration with email verification, password reset (which writes a new SRP6 verifier), account settings, two-factor enrolment, character pages, and a link to the running server's source, which the AGPL's section 13 owes every player. The message of the day carries the same link.

**The admin API and the web app come before a public server.** Until then operators use the server's console and, once they're built, in-game commands, and accounts come from `account create`.

### Hosting

**The core is built to be hosted publicly, and a fresh install is safe by default.** Every listener binds to loopback until it's configured otherwise, which still suits hosting for yourself beside your client. A public deployment is configuration, never a code change.

**Linux is the reference host,** Ubuntu LTS, the same as the CI runner. Windows stays supported for development and for hosting beside the client; the map tick's wait is the only code that differs by OS. Before Linux is called the reference, the table and map extraction runs once on Linux, since the client's paths come from a case-insensitive file system.

**A public deployment adds what one process can't do for itself:**

- PostgreSQL backups with point-in-time recovery, and a restore that's been tested;
- metrics exported from `System.Diagnostics.Metrics` to an outside collector through OpenTelemetry, as well as to the console;
- a host with network-level DDoS protection, since nothing inside the process stops a flood.

**A load test finds the ceiling.** Once the core skeleton lands, a harness scenario puts hundreds of headless clients in one map. Its numbers say how many players one place holds, whether PvP needs a shorter update interval, and when anything below has to change.

**It stays one process until one of three things holds:** one machine is no longer enough, which the load test says; script faults the process can't survive (a stack overflow, running out of memory, a loop that never yields) take the server down; or garbage-collection pauses shared by every map exceed the tick budget. The split then is map-host processes, each running a pool of maps behind a gateway, with the realm and account in a core process. Layering isn't one of the options.

### Verification

**Ground truth is the client and play.** Nothing is verified by agreeing with another server.

**Every message is checked against a client-facts table:** per message, its direction, whether it's fixed or computed, its total bits on the empty path, and its field widths in order. The table is our own data, public in the repository. It catches wrong widths, missing or extra fields, wrong enum widths, opcode swaps between different layouts and order swaps of different widths. It can't see swaps of equal width, signedness or meaning. Generated round-trip tests cover every message.

**The test harness runs the server in-process with headless clients** speaking the real protocol; its controls and the gates that fail a test are on [Harness design](Harness-design).

**In-game checks** are a short checklist per feature on the real client. A test-only add-on, installed only in your client's own add-on folder, records every stock add-on's status and errors after world entry.

| Tier | Runs |
|---|---|
| **Public CI**, GitHub-hosted, no client data | The codec facts check and round trips, rule tests on hand-made fixture tables, the migration guard, harness scenarios on fixture tables |
| **Local**, with your client's tables and maps | Harness scenarios on real data, local content validation, in-game checks |

**Public CI never prints the client's data.** No assertion or log prints a table row, and workflows run with read-only permissions, actions pinned by commit, and no self-hosted runners.

### Repository and releases

**The layout** is `Source/`, `Content/` (the public per-zone files), `Tests/` and `Tools/` (bring-up, the content importer and validator), with the client-facts table beside the codec. What's there today is on [Repository layout](Repository-layout).

**Bring-up is one PowerShell script:** check prerequisites, extract tables and maps from your own client, start PostgreSQL (installed, or one container), run the migrations, import content, start the server. It uses the same binary and configuration shape as a real deployment.

**A pushed tag builds a release:** a framework-dependent publish, one migration bundle per schema, and checksums. Versions are CalVer, and each release records the content version it imported. **A server deploys only tagged releases,** which keeps the source it runs public, as the AGPL's section 13 asks.

## Rejected

| Idea | What killed it |
|---|---|
| **Refactoring the old trunk in place** | The riskiest systems need mechanisms it doesn't have, and retrofitting them into code that assumes they don't exist costs more than building on them |
| **Layering an open-world zone** into copies, shards or channels | Players in one place have to be able to see and interact with each other. A crowded zone gets a cheaper tick instead |
| **Copies of each starting zone, 20 players apiece,** as the original servers ran them | The client's tables make the starting zones open world, and a server this size never sees the launch-day crowds the copies were for. The load test can reopen it |
| **Maps in separate processes from the start** | The client holds one socket per session and changes server only at login or Realm Select, so separate map processes need every session relayed to them. One process relays nothing, and the split waits for one of the three triggers under [Hosting](#hosting) |
| **An entity component system** | The client fixes the entity vocabulary and takes every change as its own message, so an ECS's flexibility buys nothing the client can use |
| **A per-viewer cap that hides players in range** | In one world everyone in range is seen. Distance changes how often an entity updates, not whether it's there |
| **Checking our behaviour against another server** | Agreement proves agreement, not correctness. The client and play are the reference |
| **Default field widths in the codec** | The old models' default 64-bit width for enums caused most of the 70 layout mismatches found against the client |
| **A tolerance for early casts** | The client sends a queued cast inside a 500 ms window on purpose; a pending slot matches what it does |
| **Reloading scripts while the server runs, in the first version** | A restart is cheap until it's the bottleneck |
| **The web console and portal inside the server process** | Anything that isn't the game would share its failure domain: a flood on the portal, or a fault in it, would cost the game |

## Verification status

| Claim | Basis |
|---|---|
| **The client facts** in the table above | Established from the 16042 client and its tables, each checked on its own |
| **No extrapolation, absolute snapshots with duplicate creates ignored, the 125 ms default, and the client owning its movement** | Checked again to the message audit's standard, two independent readings each, on 2026-10-17 |
| **The correction recipe:** revoke, move with a time reset, grant back with `RebuildMovement` set | Inferred from how the client owns its movement; the revoke itself resets the unit's clock, and the client was seen keeping the server's track after a grant without the bit. Seen in game once the map side runs |
| **What each routing tag stands for** | Read from which messages travel under it; the [message audit](Message-audit-design) has verified the tag values, not yet their meaning |
| **The telegraph hit rule** | Inferred, not yet seen in game: the first thing checked once combat runs |
| **The AOI tiers** | Designed from how the client plays other entities, which two independent readings of the client agree on; not yet seen in game: checked at milestone one's "see another player move" |
| **Prerequisites: 170, 38 and 65 of 273** | Counted from the tables |
| **The old server's figures** (270 of 609 models sent, 40 to 45% of game code portable, 70 layout mismatches) | Counted from the old code |
| **How many players one map holds** | Not known. Measured by the load test |
| **Stun and root, and the client's own movement** | Revoking control also switches off the knockdown-break dash, so nothing is revoked until the spells and combat wave is designed |
| **The design checkpoint's client facts** in the table above (the running movement track, no hiding by phase or stealth, the text checks, the unbounded lists, the path type's store, the logout deadline, entitlement counts) | Established from the client for milestone one's design checkpoint, 2026-10-24 |
| **The world database's 78,031 spawns** | Counted from its files |

## Open questions

- **Milestone one:** an in-game pass that opens every window once; what enables the level-50 entry on the create screen; whether a distant player in a slower AOI tier moves smoothly on another client, and how a tier change looks.
- **The load test:** how many players one map holds, whether PvP needs a shorter update interval, and whether a lagging session's distant entities should move to slower tiers before it's dropped.
- **Collection scope:** per character or per account, settled for each collection type before its system is built.
- **Instance lockouts:** which owner holds them, how they're saved, and how a group's lock works. Settled before dungeons.
- **World sockets:** the map's state for the props the game swaps on its sockets for dynamic events, and what drives it. Settled with the content pipeline.
- **The combat track:** a general creature AI by archetype and difficulty, fed by per-creature ability lists that never shipped; the living world as the direction for creature behaviour, with a director per zone keeping off-screen life as records; lag compensation for telegraph hits, testing a target where its own client reported it at the moment of the hit and bounding how far back; how stun and root hold the player's movement without switching off the knockdown-break dash; ForcedMove's details; the signal selector values and what a spell's script id means at run time; the meaning of the many `GameFormula` rows beyond those named here; collision and line of sight through the geometry bake.
