![design, published](https://img.shields.io/badge/design-published-0969da) ![verified 2026-10-18](https://img.shields.io/badge/verified-2026--10--18-6e7781)

The design for the owners: the account owner, the realm owner and one owner per map instance, each holding its side of the game on one thread and reached only through its message queue. Step 3's first stage builds the owner base, the account owner and the realm owner; its second stage, one character alone in the world, builds the first map owners. How maps are scheduled is on [Map scheduler design](Map-scheduler-design), and their timers on [Timer wheel design](Timer-wheel-design). [Roadmap](Roadmap) says how far the build has got.

> [!NOTE]
> **Step 3's first stage of this design is built.** [Owners](Owners) describes what's built; this page stays the direction for the rest.

## The idea

### In short

An owner is one thread over one message queue. It holds its side's state and changes it only while handling a message, so nothing else ever touches that state and nothing needs a lock. Work that crosses owners, or waits on the database, goes out as a message and comes back as one.

### Why

The client already splits the game three ways: most of its messages travel under one of three routing tags, fixed per opcode, which we read as the account, the realm and the world. An owner per side follows that split, and one thread per owner makes each side's rules easy to reason about, because only one message changes its state at a time.

## Decisions

### Locked

**An owner is one thread over one `Channel<T>`.** It holds its side's state and changes it only while handling a message. A reply to a caller outside the owner never continues on the owner's thread.

**No owner waits on the database.** Its reads and writes go to the write-behind queue and come back as messages, as [Persistence design](Persistence-design) describes.

**Each message queue drains by priority.** High-priority messages (movement, casts, targeting) drain in full every tick, held in check by their rate limits so they can't starve the rest. Normal messages drain within a time budget per tick with a guaranteed floor, and the leftovers wait a tick. The budget runs from the start of the tick, and a stopping map drains everything.

**Queued work holds ids, never references.** Queued messages, timers and continuations look their entity up again when they run, and drop out if it's gone.

**A stalled owner is reported, not waited on.** A watchdog reports an owner that stops completing ticks or draining its message queue, with its stack; in the test harness, a stall fails the test. It reads its list of owners again on every check, so maps that open and close are watched too.

**A failure costs one session or one entity, not the server.** A message handler that throws is logged with the message and the session, that session is disconnected, and the owner goes on to the next message; in a map, the session's character is handed back to the realm as well. A map update that throws skips that entity for the tick and counts the fault; repeated faults stop the map, disconnecting its players with their state as of the last confirmed save. No catch hides an error.

**A character is at rest in the realm or held by exactly one map, never both and never neither.** On world entry the realm hands the character off to the map, which owns it until it leaves or logs out and then hands it back (P6, below). Every arrival ends in a character the map holds or one handed back, and every select ends in an arrival or a refusal, so no path leaves a character unselectable until a restart. Maps feed the realm a location record for `/who`, friends and local chat.

**Request-and-reply protocols carry every message whose first check and owner differ.** The client tags a message by where its first check runs, not by who owns the result, so forwarding is normal and the boundary doesn't move. Nine are designed, and the set grows as the message audit finds flows; if a busy flow ever crosses owners, the owner split is revisited rather than the protocols stretched.

| Protocol | Direction | Used by |
|---|---|---|
| **P1** | Map to realm, after a local check | Groups, matching |
| **P2** | Realm to map | Local chat, item links, guild notices |
| **P3** | Escrow, map to realm | Sending mail, listing on the market |
| **P4** | Release, realm to map | Taking mail, market fills, the guild bank |
| **P5** | Account spend | The storefront, account currency |
| **P6** | Character handoff, realm to map and back | World entry and exit |
| **P7** | Map to map, through the realm | Housing donations and placement |
| **P8** | Account to realm | Account-wide friends and presence, for the realm's social module |
| **P9** | Account grant to a map | Claims and character purchases from the storefront, into the inventory of the map holding the character |

Every account change a map asks for, and every account grant a map receives, goes reserve, confirm, apply, commit: the Try-Confirm/Cancel (TCC) pattern.

**The realm is built as modules:** presence, chat, social, guilds, groups, housing communities and the realm core, each owning its data and calling the others directly on the realm's thread. Moving one into an owner of its own later is a table edit and a thread, taken when the load test shows the realm is the bottleneck, presence and chat first. A map keeps the same kind of seams (positions, combat, inventory and economy, progression, housing) on its one thread.

### The account owner

**It holds who may play, and who is playing:** game tokens and realm session keys, each single use and expiring after about a minute; who is in the world, where a second login replaces the first; and the account's suspensions.

**It never reads the database itself.** The sign-on exchange hands it the account's credentials as they were read at login, and the [command layer](Command-layer-design) tells it about suspensions made while the server runs. Creating an account and changing a suspension go to the write-behind queue, and each answer waits for its commit. A suspension that applies now ends the account's world session at once.

### The realm owner

**It keeps each online account's characters,** loaded once per world session through the write-behind queue, and answers character select: list, create, delete, rename and select. Every answer that depends on a write waits for its commit, so the client never hears about a character that isn't saved.

**A character name** is 5 to 31 characters, with no space at either end and at least one space between its parts, each part 1 to 29 letters. The lengths are the client's own limits for a name; letters only is our rule. A name in any case is the same name, and a name already taken or waiting to be saved, in any case, is refused as taken.

**Creation offers** the options that are enabled, aren't costume-only, don't start at level 50, and cost no entitlement or currency, since the first stage has neither. A new character's level is the one its option's experience reaches, and it stands at its faction's configured start location.

**A character's look travels as item visuals.** The character list and entity creates show equipped item visuals, not the look choices made at creation; the server turns those choices into item visuals through the client's character customization table. That arrives with the map side, so until then a new character shows without its chosen face and hair.

**Selecting a character hands it to its world's map.** The realm loads the full character through the write-behind queue, under the character's own key, and hands it to the map that hosts its world. A select ends in an arrival or a refusal with the general reason: for a character the session doesn't list, a load that finds nothing, a world no map hosts, or a map that won't take it. A load that lands after its session closed is dropped and the character freed. A character away from rest is never loaded twice and can't be deleted.

**A second login waits for the hand back.** When a client crashes or is killed, its character may still be in the world as the next session selects it. That select waits until the map hands the character back, then loads it, and reads the map's last save because both use the character's key. A newer waiting select replaces an older one, which is refused with the general reason.

### The map owners

**One shared map per open world, made on first entry.** The client's own world table, from the operator's client data, says which worlds are open world. The new-player tutorial and the maps around it carry a marker no continent has, and they're held, along with every instance type, until that marker is understood: a select into one is refused with the general reason, and the server warns at start-up about any start location that names one.

**A map ticks in a fixed order:** drain the message queue, run due timers, update active entities, drain the event queue, flush replication on the update interval, and hand dirty state to the write-behind queue. The second stage builds the drain, the timers and the saves; entity updates, events and the flush come with other players and creatures. Every tick records its duration and allocations, and a steady-state tick allocates nothing.

**What a map keeps of a character:** its world, zone, position and facing. The zone comes from the client's own reports (`0x00F2` `WorldReady` and `0x063A` `ZoneChange`), and a report of zone 0 keeps the zone the character stood in: on taking control the client repeats the zone it last reported, which is 0 when it hasn't reported one yet. Position and facing come from the client's movement, applied once the client holds control.

**Saves are staggered and only when something changed.** A character's first save falls at a random point within one save interval of its arrival, and each next one an interval after the last, so a map full of arrivals never saves in step. A save is queued only while the character changed since its last one, and once more on every hand back.

**Logging out follows the client's own steps.** The client sends the same request however the player chose to leave. The map answers it with a countdown, zero for now, waits for the client's confirmation, hands the character back, and sends `0x0594` `WorldLogout` to return the client to character select on the same connection ([Client protocol](Client-protocol#leaving)).

**The hand back runs in one order:** the map removes the character, cancels its timer, queues its save, posts the return to the realm, and only then lets the session go. The save is queued before the return, so a load the realm queues after the return, on the same key, reads it.

**A stopping map hands everyone back.** Its last tick drains what's queued, hands every character back, an arrival still queued included, and disconnects them. On shutdown every map stops while the scheduler still ticks, then the realm and account owners stop, and the server waits for every save.

### Knobs

| Knob | Default | Sets |
|---|---|---|
| **`MaxCharactersPerAccount`** | `12` | How many characters one account may hold on the realm |
| **Start locations** | none: world 0 at the origin | Where a new character of each faction stands: a world and a point the operator takes from their own client data, in one of the four classic starting zones (Northern Wilds, Everstar Grove, Crimson Isle, Levian Bay) |
| **`Maps:SaveInterval`** | 60 s | How often a map saves a character that changed; at least 1 s |
| **`Maps:NormalDrainFloor`** | `32` | Normal-priority messages a map handles each tick before its budget applies |
| **`Maps:NormalDrainBudget`** | 5 ms | How far into a tick a map keeps draining normal-priority messages once past the floor |

### Open

- Start locations come from content once the content pipeline exists.

### Rejected

| Idea | What killed it |
|---|---|
| **An actor framework for the owners** | None of them has a tick boundary, and the map tick is the unit everything else is timed against |

## Verification status

| Claim | Basis |
|---|---|
| **The three routing tag values, fixed per opcode** | Established from the client and verified by the message audit |
| **What each tag stands for** | Read from which messages travel under it; not yet established by the audit |
| **The name lengths** | Established from the client |
| **The zone report on taking control, 0 before any other** | Established from the client; [the reference](Messages-Movement#0x063a-zonechange) has it |
| **That a character enters, leaves and re-enters where it stood with the real client** | Owed: an in-game check once the second stage lands |

## Open questions

- Whether character select needs the account messages the old server sent with the list (`0x0968` and its neighbours) for the client to offer every creation option, the Expert start and the level-50 entry among them. A real login against the first stage shows it.
