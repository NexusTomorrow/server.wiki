![explanation, committed](https://img.shields.io/badge/explanation-committed-2ea44f) ![verified 2026-10-23](https://img.shields.io/badge/verified-2026--10--23-6e7781) [![dev 112e7b0](https://img.shields.io/badge/dev-112e7b0-6e7781)](https://github.com/NexusTomorrow/server/commit/112e7b0) [![run 2026-10-23](https://img.shields.io/badge/run-2026--10--23-6e7781)](https://github.com/NexusTomorrow/server/actions/runs/40022180021)

How the owners work as built, and why: one owner per side of the game, the account, the realm and a map per open world, how a character passes between the realm and its map, and how they reach the gateway and the database. The facts to look up are on [Owners base](Owners-base), [Owners account](Owners-account), [Owners realm](Owners-realm) and [Owners map](Owners-map); what's still to build is on [Owners design](Owners-design).

## How it fits together

### The shape

```mermaid
flowchart TD
    GW["Gateway connections"] -->|"tokens, keys"| AO["Account owner"]
    GW -->|"character select"| RO["Realm owner"]
    GW -->|"in the world"| MO["A map"]
    RO <-->|"hand off, hand back"| MO
    AO & RO & MO -->|"work"| WB["Write-behind queue"]
```

**An owner is one queue drained on its own.** The account and realm owners each have a thread; a map is ticked by the [map scheduler](Map-scheduler), on one thread at a time. Each holds one side of the game, and only its own handler touches that state, so the state needs no locks. Everything else talks to it by posting a message, and a reply travels back in the message itself, completed by the owner and carried on outside its thread ([Owners base](Owners-base)).

**No owner waits on the database.** Anything that needs it goes to the write-behind queue as work and comes back as a completion message ([Persistence](Persistence)). So an owner's thread only ever runs the game.

**The account owner decides who may play.** Sign-on hands it an account's credentials as they were read at login, and it issues and redeems the game tokens and session keys that carry a client from sign-on to the world ([Owners account](Owners-account)). The command layer's account changes reach it the same way, as messages.

**The realm owner answers character select.** It keeps each account's characters while its session is on character select, and every answer that depends on a write waits for its commit, so the client never hears about a character that isn't saved. Selecting a character loads it and hands it to the map of its world ([Owners realm](Owners-realm)).

**A map holds the characters in it.** One map serves each open world, made when the first character enters. It sends the world entry, keeps where each character stands, saves it as it changes, and hands it back to the realm when the character leaves or logs out ([Owners map](Owners-map)).

**A character is at rest in the realm or held by exactly one map, never both and never neither.** Every arrival ends in a character the map holds or one handed back, and every select ends in an arrival or a refusal, so no path leaves a character unselectable. A second login while the character is still in the world waits for the hand-back, and reads the map's last save.

**A watchdog watches every owner,** the maps included, reading its list again on every check. It reports one that has messages waiting and stops handling them, and in the test harness that stall fails the scenario. It only reports.

### Why it's built this way

The client already splits the game three ways: most of its messages travel under one of three routing tags, fixed per opcode, which we read as the account, the realm and the world. An owner per side follows that split, and one thread per owner makes each side's rules easy to reason about, because only one message changes its state at a time.

| Idea | What killed it |
|---|---|
| **An actor framework for the owners** | None of them has a tick boundary, and the map tick is the unit everything else is timed against |

## Knobs

| Setting | Default | Sets |
|---|---|---|
| **`Account:TokenLifetime`** | 60 s | How long a game token and a session key last; above zero |
| **`Realm:Id`** | `1` | The realm's id, 1 to 16,383: a character's unit carries it, and the client refuses 0 |
| **`Realm:Name`** | `NexusTomorrow` | The realm's name; required |
| **`Realm:Flags`**, **`Realm:PvpType`**, **`Realm:NoteTextId`** | `0` | What the realm hands the client about itself; the PvP type is 0 or 1 |
| **`Realm:MaxCharactersPerAccount`** | `12` | Characters per account, 1 to 50 |
| **`Realm:StartLocations`** | none | Per faction: world, zone and position for a new character |
| **`Content:ClientDataPath`** | none | The folder holding your extracted tables, for the creation options and which worlds are open |
| **`Maps:SaveInterval`** | 60 s | How often a map saves a character that changed; at least 1 s |
| **`Maps:NormalDrainFloor`** | `32` | Normal-priority messages a map handles each tick before its budget applies |
| **`Maps:NormalDrainBudget`** | 5 ms | How far into a tick a map keeps draining normal-priority messages once past the floor |

## Vocabulary

| Term | Means here |
|---|---|
| **Owner** | A class that holds one side of the game and changes it only on its own thread, from its own queue |
| **Game token** | What sign-on hands the client for the login server: one use, about a minute's life |
| **Session key** | What the login server hands the client for the world connection: 16 bytes, one use |
| **Echo** | A value the login server hands the client and the world connection checks it sends back |

## Known edges

- Every login refusal sends the client's general result until the numbered ones are verified.
- The watchdog can't see a handler stuck with an empty queue behind it, and its report carries no stack.
- Repeated faults don't stop a map, and a map's messages hold their session, not just its id ([Owners design](Owners-design)).

## Where the code lives

| Piece | Path |
|---|---|
| The owner base, the watchdog and the session interface | `Source/NexusTomorrow.Owners/` |
| The account owner | `Source/NexusTomorrow.Owners/Account/` |
| The realm owner, names and creation options | `Source/NexusTomorrow.Owners/Realm/` |
| The messages between the realm, the gateway and a map | `Source/NexusTomorrow.Owners/World/` |
| The map owners, the map directory and the world catalog | `Source/NexusTomorrow.Maps/` |
| Their wiring and the watchdog's timer | `Source/NexusTomorrow.Server/CoreServices.cs`, `Source/NexusTomorrow.Server/OwnerWatchdogService.cs` |
| Tests | `Tests/NexusTomorrow.Owners.Tests/`, `Tests/NexusTomorrow.Maps.Tests/` |
