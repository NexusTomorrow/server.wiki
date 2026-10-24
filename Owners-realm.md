![reference, committed](https://img.shields.io/badge/reference-committed-2ea44f) ![verified 2026-10-24](https://img.shields.io/badge/verified-2026--10--24-6e7781) [![dev f2ad749](https://img.shields.io/badge/dev-f2ad749-6e7781)](https://github.com/NexusTomorrow/server/commit/f2ad749) [![run 2026-10-24](https://img.shields.io/badge/run-2026--10--24-6e7781)](https://github.com/NexusTomorrow/server/actions/runs/40118426194)

The realm owner: each account's characters while its session is on character select, the answer to every character-select request, and the checks on every chat line said from the world. How it fits the server is on [Owners](Owners).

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

## Chat lines

A line the client says from the world (`ChatSend`, `0x01C3`) comes to the realm, which checks it before passing it to the map holding the speaker ([Owners map](Owners-map#say)). It goes on only when:

1. it's on the Say channel (type 4), the only channel carried yet;
2. it meets the client's own rule for chat text: 1 to 499 UTF-16 units, none of the units the client refuses in any text, and none from the illegal Unicode set;
3. the word filter allows it ([Text checks](#text-checks));
4. the session's character is held by a map that's still running.

A refused line reaches no one, and is logged by its length and reason, never its text.

**A relocate goes to the character's map.** `character relocate` posts to the realm, which passes it to the map holding the character. A character loading, at rest, or on a map that has stopped is answered "the character is not in the world".

## Characters

### Names

A character name follows the client's own rule for one: 5 to 30 UTF-16 units, two parts joined by one space, only the client's letters (A to Z, a to z and a set of accented Latin letters), starting with a letter, and none from the illegal Unicode set. Then the word filter has to allow it ([Text checks](#text-checks)). A name already taken, or waiting to be saved, is refused as taken whatever its case; the database's index holds the same rule.

### Creation

| Rule | Holds |
|---|---|
| **The options offered** | From the client's character creation table, as the client offers them to the account: enabled, not costume-only, not starting at level 50, costing no currency, and either needing no entitlement and starting at or below the creation level limit, or needing an entitlement the account holds ([Owners account](Owners-account#the-full-game)). So the Chua Warrior, the Aurin Engineer and the Expert start can be created, and the level-50 start can't |
| **A new character's level** | The one its option's experience reaches in the client's experience table |
| **Where it stands** | Its faction's configured start location, or the origin of world 0 when there's none |
| **The tables** | Read once at start-up from your client data; without them, every create is refused |

### Text checks

**The server is the only filter a character name or a chat line meets.** The client checks a name's shape and nothing more, and never runs its word filter on a name or a line, so the server holds each to the client's own rule for that kind of text and then to the word filter. The filter reads the `WordFilter` table under `Content:ClientDataPath` once at start-up, every row whatever its class and language, and checks each word of a text, a run of the client's letters and digits, ignoring case. With no table, it logs a warning and allows every text. A text a player typed is never logged, and neither is a row of the filter.

### Ids

Character ids come in blocks from the database, and the realm owner asks for the next block once fewer than half of the current one are left.

## Known edges

- A faction without a start location starts at the origin of world 0, which no map hosts, so its characters can't enter; the server warns at start-up about any start location in a world no map hosts.
- Characters made before the second stage all stand in world 0, so none of them can enter until they're moved.
- Only the Say channel is carried; a line on any other channel is dropped.

## Where the code lives

| Piece | Path |
|---|---|
| The realm owner, names and creation options | `Source/NexusTomorrow.Owners/Realm/` |
| The text rules and the word filter | `Source/NexusTomorrow.Owners/Text/` |
| The messages between the realm and a map | `Source/NexusTomorrow.Owners/World/` |
| Tests | `Tests/NexusTomorrow.Owners.Tests/` |
