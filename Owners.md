![explanation, committed](https://img.shields.io/badge/explanation-committed-2ea44f) ![verified 2026-10-24](https://img.shields.io/badge/verified-2026--10--24-6e7781) [![dev f2ad749](https://img.shields.io/badge/dev-f2ad749-6e7781)](https://github.com/NexusTomorrow/server/commit/f2ad749) [![run 2026-10-24](https://img.shields.io/badge/run-2026--10--24-6e7781)](https://github.com/NexusTomorrow/server/actions/runs/40118426194)

How the owners work as built, and why: one owner per side of the game, the account, the realm and a map per open world, how a character passes between the realm and its map, and how they reach the gateway and the database. The facts to look up are on [Owners base](Owners-base), [Owners account](Owners-account), [Owners realm](Owners-realm) and [Owners map](Owners-map); what's still to build is on [Owners design](Owners-design).

## How it fits together

### The shape

```mermaid
flowchart TD
    GW["Gateway connections"] -->|"tokens, keys"| AO["Account owner"]
    GW -->|"character select, chat lines"| RO["Realm owner"]
    GW -->|"in the world"| MO["A map"]
    RO <-->|"hand off, hand back, chat lines, relocates"| MO
    AO & RO & MO -->|"work"| WB["Write-behind queue"]
```

**An owner is one queue drained on its own.** The account and realm owners each have a thread; a map is ticked by the [map scheduler](Map-scheduler), on one thread at a time. Each holds one side of the game, and only its own handler touches that state, so the state needs no locks. Everything else talks to it by posting a message, and a reply travels back in the message itself, completed by the owner and carried on outside its thread ([Owners base](Owners-base)).

**No owner waits on the database.** Anything that needs it goes to the write-behind queue as work and comes back as a completion message ([Persistence](Persistence)). So an owner's thread only ever runs the game.

**The account owner decides who may play.** Sign-on hands it an account's credentials as they were read at login, and it issues and redeems the game tokens and session keys that carry a client from sign-on to the world ([Owners account](Owners-account)). The command layer's account changes reach it the same way, as messages. Until accounts store their own, every account holds the full game ([Owners account](Owners-account#the-full-game)).

**The realm owner answers character select.** It keeps each account's characters while its session is on character select, and every answer that depends on a write waits for its commit, so the client never hears about a character that isn't saved. Selecting a character loads it and hands it to the map of its world ([Owners realm](Owners-realm)). It also checks every chat line said from the world before passing it to the speaker's map, and is the only filter a name or a line meets.

**A map holds the characters in it.** One map serves each open world, made when the first character enters. It sends the world entry, keeps where each character stands, saves it as it changes, and hands it back to the realm when the character leaves or logs out. It decides who sees whom, relays each player's movement to the players who see it, and carries `/say` to those in range ([Owners map](Owners-map#other-players)).

**A message for many players is serialised once,** and every session it goes to shares the bytes, so a crowd costs no more to serialise for than one player ([Owners base](Owners-base#sending-to-many)).

**A character is at rest in the realm or held by exactly one map, never both and never neither.** Every arrival ends in a character the map holds or one handed back, and every select ends in an arrival or a refusal, so no path leaves a character unselectable. A second login while the character is still in the world waits for the hand-back, and reads the map's last save.

**A watchdog watches every owner,** the maps included, reading its list again on every check. It reports one that has messages waiting and stops handling them, and in the test harness that stall fails the scenario. It only reports.

### Why it's built this way

The client already splits the game three ways: most of its messages travel under one of three routing tags, fixed per opcode, which we read as the account, the realm and the world. An owner per side follows that split, and one thread per owner makes each side's rules easy to reason about, because only one message changes its state at a time.

| Idea | What killed it |
|---|---|
| **An actor framework for the owners** | None of them has a tick boundary, and the map tick is the unit everything else is timed against |

## Knobs

The owners' settings, with their defaults and what the host checks, are on Host settings under [Account](Host-settings#account), [Realm](Host-settings#realm), [Content](Host-settings#content), [Maps](Host-settings#maps) and [AccountDefaults](Host-settings#accountdefaults).

The account owner keeps a game token and a session key redeemable for `Account:TokenLifetime`. The realm's settings are what it hands the client about itself: its id, which every character's unit carries, so it's 1 to 16,383 and never 0; its name, flags, PvP type and note; and how many characters an account may hold. `Realm:StartLocations` places a new character by faction. `AccountDefaults` sets what every account holds until accounts store their own ([Owners account](Owners-account#the-full-game)). `Content:ClientDataPath` is the folder of your own extracted tables, which the realm reads for the creation options and the word filter, the account owner for the entitlement caps and the reward properties, and the world catalog for which worlds are open. A map saves a character that changed every `Maps:SaveInterval`, and each tick handles at least `Maps:NormalDrainFloor` normal-priority messages before `Maps:NormalDrainBudget` caps the rest ([Owners map](Owners-map)). `Maps:AdmitRadius`, `Maps:DropRadius`, `Maps:VisibleCap` and `Maps:SwapsPerCheck` set who sees whom, and `Maps:SayRange` how far `/say` carries ([Owners map](Owners-map#other-players)).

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
| The owner base, the watchdog, the session interface and the shared serialised message | `Source/NexusTomorrow.Owners/` |
| The account owner | `Source/NexusTomorrow.Owners/Account/` |
| The realm owner, names and creation options | `Source/NexusTomorrow.Owners/Realm/` |
| The text rules and the word filter | `Source/NexusTomorrow.Owners/Text/` |
| The messages between the realm, the gateway and a map | `Source/NexusTomorrow.Owners/World/` |
| The map owners, the map directory and the world catalog | `Source/NexusTomorrow.Maps/` |
| Their wiring and the watchdog's timer | `Source/NexusTomorrow.Server/CoreServices.cs`, `Source/NexusTomorrow.Server/OwnerWatchdogService.cs` |
| Tests | `Tests/NexusTomorrow.Owners.Tests/`, `Tests/NexusTomorrow.Maps.Tests/` |
