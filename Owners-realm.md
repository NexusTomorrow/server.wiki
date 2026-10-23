![reference, committed](https://img.shields.io/badge/reference-committed-2ea44f) ![verified 2026-10-23](https://img.shields.io/badge/verified-2026--10--23-6e7781) [![dev 56352a6](https://img.shields.io/badge/dev-56352a6-6e7781)](https://github.com/NexusTomorrow/server/commit/56352a6) [![run 2026-10-23](https://img.shields.io/badge/run-2026--10--23-6e7781)](https://github.com/NexusTomorrow/server/actions/runs/40031401017)

The realm owner: each account's characters while its session is on character select, and the answer to every character-select request. How it fits the server is on [Owners](Owners).

## Character select

Each answer that depends on a write waits for its commit, so the client never hears about a character that isn't saved.

| Request | What happens |
|---|---|
| **List** | The first request of a session loads the account's characters once; later ones answer from that copy, which a character's return from the world updates with its world, zone and position. Another session for the same account loads them again |
| **Create** | Checked in order: the list is loaded, the creation option is offered, the path is valid and no look id repeats; the name is allowed; the account isn't full, counting creates in flight; the name isn't taken. Then the character is written, and the reply follows the commit |
| **Delete** | The character has to be in the session's list and at rest, not in the world; the reply follows the commit |
| **Rename** | Only a character marked for rename, one rename at a time, with the same name rules as creation |
| **Select** | Loads the character in full under its own key and hands it to its world's map. Refused with its reason: the character needs a rename, is disabled, or the general reason, which also covers a character not on the list, a load that finds nothing, and a world no map hosts. A select from a session already holding a character is ignored |

The results the client is sent, and what each value means, are on [Messages-Pregame](Messages-Pregame).

## The hand-off

**A select ends in an arrival or a refusal.** The realm loads the character, hands it to the map that hosts its world, and keeps it marked as away until the map hands it back. A load that lands after its session closed is dropped and the character freed. A character away from rest is never loaded twice and can't be deleted.

**A second login waits for the hand-back.** When a client crashes or is killed, its character may still be in the world as the next session selects it. That select waits until the map hands the character back, then loads it, and reads the map's last save because both use the character's key. A newer waiting select replaces an older one, which is refused with the general reason.

**A fault doesn't strand a character.** A fault while listing, creating, deleting, renaming or selecting disconnects the session; a fault handling a load or a return frees the character, answering any waiting select with the general reason.

## Characters

### Names

A character name is 5 to 31 characters, each part 1 to 29: the client's own limits for a whole name and for each part. It has no space at either end, at least two parts, and letters only, which is our rule. A name already taken, or waiting to be saved, is refused as taken whatever its case; the database's index holds the same rule.

### Creation

| Rule | Holds |
|---|---|
| **The options offered** | From the client's character creation table: enabled, not costume-only, not starting at level 50, and needing no entitlement or currency |
| **A new character's level** | The one its option's experience reaches in the client's experience table |
| **Where it stands** | Its faction's configured start location, or the origin of world 0 when there's none |
| **The tables** | Read once at start-up from your client data; without them, every create is refused |

### Ids

Character ids come in blocks from the database, and the realm owner asks for the next block once fewer than half of the current one are left.

## Known edges

- A faction without a start location starts at the origin of world 0, which no map hosts, so its characters can't enter; the server warns at start-up about any start location in a world no map hosts.
- Characters made before the second stage all stand in world 0, so none of them can enter until they're moved.

## Where the code lives

| Piece | Path |
|---|---|
| The realm owner, names and creation options | `Source/NexusTomorrow.Owners/Realm/` |
| The messages between the realm and a map | `Source/NexusTomorrow.Owners/World/` |
| Tests | `Tests/NexusTomorrow.Owners.Tests/` |
