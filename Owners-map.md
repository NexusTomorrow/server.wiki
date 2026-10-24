![reference, committed](https://img.shields.io/badge/reference-committed-2ea44f) ![verified 2026-10-24](https://img.shields.io/badge/verified-2026--10--24-6e7781) [![dev f2ad749](https://img.shields.io/badge/dev-f2ad749-6e7781)](https://github.com/NexusTomorrow/server/commit/f2ad749) [![run 2026-10-24](https://img.shields.io/badge/run-2026--10--24-6e7781)](https://github.com/NexusTomorrow/server/actions/runs/40118426194)

The map owners: which worlds get a map, what a map does each tick, what it keeps of a character and when it saves it, how a character enters, leaves and logs out, who sees whom, how movement and `/say` reach other players, how a character is moved, and how a map stops. How owners fit the server is on [Owners](Owners), and how maps are ticked on [Map scheduler](Map-scheduler).

## Maps and worlds

### Which worlds get a map

The world catalog reads `tbl/World.tbl` from the operator's client data once, at start-up, and classes every world:

| A world is | When its row |
|---|---|
| **Open world** | Has type 0, with flag bit 0 clear |
| **Held** | Has type 0, with flag bit 0 set: the new-player tutorial and the maps around it |
| **Instanced** | Has any other type |
| **Unknown** | Isn't in the table, or no table could be read |

**Only an open world gets a map:** one shared map per world, made the first time a character enters it and placed in the scheduler's pool. A select into any other world is refused with the general reason, and at start-up the server warns about any start location that names one. With no `Content:ClientDataPath`, or no table under it, every world is unknown and no world is hosted.

## A map's tick

### The order

1. If the map has finished, do nothing.
2. If its timer wheel is empty, advance it to just before now.
3. Drain the high-priority queue in full.
4. Drain the normal queue: until it's empty, or once 32 messages are handled and 5 ms of the tick have passed (`Maps:NormalDrainFloor`, `Maps:NormalDrainBudget`). A stopping map drains everything.
5. Run the timers due.
6. Every `Maps:ReplicationEveryTicks` ticks, run the replication flush: who sees whom first, then the movement relay ([Other players](#other-players)).
7. Queue the saves due, for characters still held that changed.
8. If stopping, hand everyone back and finish.
9. Record the tick's duration and what it allocated.

The client's movement is high priority; arrivals, departures, the client's other reports, chat lines and save completions are normal. A steady tick allocates nothing, with players moving and seeing each other.

## A character in a map

### Arriving

| Arrives | The map |
|---|---|
| **A character it already holds** | Logs an error and disconnects the second session; nothing goes back to the realm |
| **For a session that already holds a character here, or has gone** | Hands the character straight back |
| **Anything else** | Holds it, gives its unit an id from the map's own count, starts its save timer, and sends the world entry |

### World entry

The map sends, in order: `EnterWorld` (`0x00AD`), the character's `UnitCreate` (`0x0262`), `PlayerUnit` (`0x019B`), `UnitPathTypeChanged` (`0x08B8`), `WorldSettings` (`0x00F1`), `MovementControl` (`0x0636`), `PlayerState` (`0x025E`), `PathState` (`0x06BC`) and, when the account's premium tier gives any, `RewardPropertiesChanged` (`0x092C`) with them ([Owners account](Owners-account#the-full-game)). The unit carries the character's name, race, class, sex and faction, its position and facing, its level, the account's premium tier, and health of 1,000, our own number until stats exist. `UnitPathTypeChanged` is the client's only store of a unit's path. `WorldSettings` carries the movement interval, the tick times the update interval, 125 ms by default.

- **`WorldReady` (`0x00F2`)** completes the entry once: the map keeps its zone unless it's 0, and answers with `WorldEntryComplete` (`0x0061`). From then the character sees, and is seen by, the other players in range.
- **A `MovementControlReceipt` (`0x0635`)** with the grant's ticket gives the client control; any other ticket is ignored.

### What a map keeps

Its world, zone, position and facing. The zone comes from `WorldReady` and every `ZoneChange` (`0x063A`), a report of zone 0 keeping the zone it had. Position and facing come from the client's movement, finite values only, once the client holds control. The map never changes a character's world.

### Saving

- **The first save** falls at a random point from 1 ms to one save interval after arrival, and each next one an interval after the one before, whether or not that one saved.
- **A save is queued** only while the character has changed since its last committed save and is still held, and on every hand-back where it changed.
- **A save carries the arrival it belongs to,** so a save from an earlier stay can never mark this one clean.

### Leaving

**The hand-back runs in one order:** the map sends the character's destroy to every player who saw it, removes the character, cancels its timer, queues its save if it changed, posts the return to the realm, and only then lets the session go. The save is queued before the return, so a load the realm queues after it, on the same key, reads it. A destroy that fails is logged, and the character goes back all the same; a stopping map sends none, since every player is leaving.

**Logging out** follows the client's steps. A request to leave gets a countdown of zero; a request to cancel clears it. The client's confirmation, while a request is pending, hands the character back and sends `WorldLogout` (`0x0594`) to return the client to character select on the same connection. A confirmation with no request pending is dropped and counted.

**Closing the connection** hands the character back the same way.

### Stopping

A stopping map's last tick takes no more messages, drains what's queued, hands every character back, an arrival still queued included, and disconnects each with "the map stopped". After that it does nothing.

### Faults

| Throws | The map |
|---|---|
| **A handler for a session's message** | Logs it, counts a fault, disconnects the session and hands its character back |
| **A handler for an arrival** | Returns the character as it arrived, or hands it back if this session holds it |
| **A timer or a save** | Logs it and counts a fault; the timers still due run on the next tick |
| **The replication flush** | Logs it and counts a fault; the next flush runs as usual |

## Other players

### Who sees whom

At each replication flush the map files every player in the world on a grid of `Maps:DropRadius`-wide cells over x and z, then checks each player in turn. Distances are measured in three dimensions.

| Holds | Value |
|---|---|
| **Comes into view** | Within `Maps:AdmitRadius`, 128 world units by default |
| **Goes out of view** | Beyond `Maps:DropRadius`, 160 by default, which may not be less than the admit radius, so a player near the edge isn't created and destroyed over and over |
| **The most one player sees** | `Maps:VisibleCap`, 256 by default, nearest first |
| **The most created for one viewer at one flush** | `Maps:SwapsPerCheck`, 32 by default, so a crowd fills in over a few flushes |
| **Who may see whom** | A rule asked per viewer and per player in range; for now it lets every player see every other |

Only a player in the world, from its `WorldReady` on, sees or is seen. A viewer is sent the other player's `UnitCreate` (`0x0262`), then its `UnitPathTypeChanged`, when it comes into view, and `UnitDestroyed` (`0x0355`) when it goes out of view, the rule hides it, or it leaves the map: the client never removes a unit by distance itself. The create carries the other player's latest velocity, commanded velocity, state and mode, and the time its next relay is fitted from, so the unit moves for the new viewer as it does for everyone else.

A create, its path and a destroy are each serialised once per flush, however many viewers take them. A create the send gate or the codec refuses is logged and goes to no viewer; no session is ended over it.

### Movement

Each `ClientMovement` the gateway passes on carries a batch: the client's time for it and its commands in the order sent, only the command arms the client builds, and only commands with finite values ([Gateway](Gateway)). A batch from a player with control waits on that player until the next flush, which relays it to every player who sees the mover as one `UnitMovement` (`0x0638`), in arrival order and never merged with another. A mover never receives its own movement.

| A batch | The map |
|---|---|
| **Older than the last one relayed for that player**, unless the relay is restarting | Drops it |
| **Of more than 31 commands**, the most `UnitMovement` carries | Drops it |
| **Past 16 waiting for one player between flushes** | Drops it |
| **That the send gate or the codec refuses** | Drops it and logs it; no session is ended over it |

The viewers' fit of the mover's clock restarts (`Reset`) on the first batch after a movement grant; after a batch lost to a full queue, once the batches already waiting have gone; after a batch too long or refused; and, for one viewer alone, on the first batch after that viewer was sent the mover's create. Dropping an older batch restarts nothing. Each batch is serialised at most twice, with and without `Reset`, whatever the number of viewers.

### `/say`

The realm checks a line first ([Owners realm](Owners-realm#chat-lines)) and passes it to the map holding the speaker. The map sends the speaker `ChatSendAccepted` (`0x01C2`) with its name, realm and unit, which is how its own chat shows the line. It then sends `ChatMessageReceived` (`0x01C8`) on the Say channel (type 4), with the speaker's id, name and unit, to every other player in the world within `Maps:SayRange`: 155 world units by default, measured in three dimensions from the speaker, our own figure rather than the client's. The listeners are the players as the map filed them at its last flush, and the line is serialised once for all of them.

A line from a speaker not yet in the world is ignored, and one the send gate or the codec refuses is logged, never with its text, and dropped.

### Relocating a character

`character relocate` ([Command layer commands](Command-layer-commands)) reaches the map through the realm. The map ends the client's control of the unit's movement (`MovementControlEnd`, `0x0639`), places the unit for its player and every viewer (`UnitMovement` with `Reset` and `ServerMoved`), drops the batches waiting from before, keeps the new place for the save timer, and grants control again on a new ticket. Movement under the old ticket is ignored until the client answers the new one. The placement is serialised before anything is sent, so a refusal leaves the player in control. The command answers "relocated", or "the character is not in the world" when no map holds it there.

## Log events

| Id | Level | When |
|---|---|---|
| **7003** | Error | A map's handler threw |
| **7004** | Error | A map's timers or saves threw |
| **7005** | Debug | A character entered a map |
| **7006** | Debug | A character was handed back |
| **7007** | Error | A map was asked to hold a character it already holds |
| **7008** | Warning | A select named a world no map can host |
| **7009** | Warning | A start location names a world no map can host |
| **7010** | Warning | The world table couldn't be read |
| **7011** | Warning | No client data path is set, so no world is hosted |
| **7012** | Debug | A map dropped a message it read |
| **7013** | Warning | A player's create couldn't be serialised, so no viewer was sent it |
| **7014** | Error | A map's replication flush threw |
| **7015** | Warning | A movement batch couldn't be relayed, so it was dropped |
| **7016** | Warning | A chat line couldn't be sent, so it was dropped |

## Known edges

- Stats beyond health and level, the look and gear, and the dash and sprint resources aren't sent yet, so every character shows as an untextured silhouette.
- Seeing another player move and `/say` haven't been checked with the real client yet.
- A `/say` line asks for its speech bubble, but none has been seen drawn: whether the Say channel shows bubbles isn't established.
- The speaker's accepted line carries its name, realm and unit, and none of its other sender fields.
- Repeated faults don't stop a map yet ([Owners design](Owners-design)).

## Where the code lives

| Piece | Path |
|---|---|
| The map owner, the player and the world entry | `Source/NexusTomorrow.Maps/MapOwner.cs`, `Source/NexusTomorrow.Maps/Player.cs`, `Source/NexusTomorrow.Maps/WorldEntry.cs` |
| The map directory | `Source/NexusTomorrow.Maps/MapDirectory.cs` |
| Who sees whom, and the map's grid | `Source/NexusTomorrow.Maps/Visibility/` |
| The movement relay | `Source/NexusTomorrow.Maps/Movement/` |
| `/say` in the map | `Source/NexusTomorrow.Maps/Chat/` |
| The world catalog | `Source/NexusTomorrow.Maps/Worlds/` |
| The log events | `Source/NexusTomorrow.Maps/MapLog.cs` |
| The messages between realm, gateway and map | `Source/NexusTomorrow.Owners/World/` |
| Tests | `Tests/NexusTomorrow.Maps.Tests/` |
