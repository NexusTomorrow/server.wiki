![explanation, committed](https://img.shields.io/badge/explanation-committed-2ea44f) ![verified 2026-10-18](https://img.shields.io/badge/verified-2026--10--18-6e7781) [![bootstrap e8da4aa](https://img.shields.io/badge/bootstrap-e8da4aa-6e7781)](https://github.com/NexusTomorrow/server/commit/e8da4aa) [![run 2026-10-18](https://img.shields.io/badge/run-2026--10--18-6e7781)](https://github.com/NexusTomorrow/server/actions/runs/39083384598)

How the owners work as built: the owner base every owner runs on, the watchdog that reports a stalled one, and the two owners the first stage built, the account owner and the realm owner. The map owners come with the map side; the whole design is on [Owners design](Owners-design).

## The shape

### One thread over one queue

An owner is a class holding one side of the game, run by one background thread that drains one message queue. Only the owner's own handler touches its state, so the state needs no locks.

```mermaid
flowchart TD
    GW["Gateway connections"] -->|"tokens, keys, admin"| AO["Account owner"]
    GW -->|"character select"| RO["Realm owner"]
    CMD["Command layer"] -->|"create, suspend, lift"| AO
    AO & RO -->|"work"| WB["Write-behind queue"]
    WB -->|"completion message"| AO & RO
    WD["Watchdog, every second"] -.->|"progress check"| AO & RO
```

- **Posting** puts a message on the queue and returns at once; it's refused once the owner is stopping.
- **Stopping** closes the queue, so what's already queued still drains. An owner stopped before it started can't be started afterwards, and starting one twice is an error.
- **A reply** travels back in the message itself: the owner completes it, and the caller carries on outside the owner's thread.
- **A handler that throws** is logged, the owner answers the caller with a refusal or drops the session that sent it, and the next message runs. A failure while reporting the fault can't stop the thread either.

Anything that needs the database goes to the write-behind queue as work and comes back as a completion message, so no owner thread ever waits on it. [Persistence](Persistence) has how.

### The watchdog

Once a second, on the host's clock, the watchdog asks each owner how many messages it has handled. An owner with messages waiting that hasn't handled one for 10 seconds is logged as stalled, and the log repeats while it lasts. It only reports: it never stops or restarts an owner.

## The account owner

The account owner decides who may play and who is playing. It holds game tokens, session keys, the sessions in the world, and the suspensions changed while the server runs. It never reads the database itself: sign-on hands it an account's credentials as they were read at login.

**A login passes it twice:**

1. Once sign-on proves the password, the account owner issues a **game token**. Each account has one live token at a time, so a new one replaces the last.
2. The login connection redeems it. The token is used up whether or not the redeem succeeds, and it's refused when it's unknown or expired, when the account name differs (ignoring case), or when the account is suspended. On success the owner makes a **session key** of 16 random bytes and an **echo** value, both with the token's lifetime.
3. The world connection redeems the session key. The echo and the account name have to match, and a suspension stored since the key was issued still applies.

**A second login replaces the first.** The earlier session is kicked and disconnected, and the new one takes its place. A session that closes takes the account offline only if it's still the current one.

**Admin changes** arrive from the [command layer](Command-layer): creating an account, and suspending or lifting a suspension. Each one goes to the write-behind queue, and its answer waits for the commit. A suspension combines with what's already in force, the later end and an indefinite one winning, and only a lift sets aside the suspension the account's credentials carried. A suspension that applies now kicks the account's session at once.

## The realm owner

The realm owner keeps each account's characters while its session is on character select, and answers every character-select request. Each answer that depends on a write waits for its commit, so the client never hears about a character that isn't saved.

| Request | What happens |
|---|---|
| **List** | The first request of a session loads the account's characters once; later ones answer from that copy. Another session for the same account loads them again |
| **Create** | Checked in order: the list is loaded, the creation option is offered, the path is valid and no look id repeats; the name is allowed; the account isn't full, counting creates in flight; the name isn't taken. Then the character is written, and the reply follows the commit |
| **Delete** | The character has to be in the session's list; the reply follows the commit |
| **Rename** | Only a character marked for rename, one rename at a time, with the same name rules as creation |
| **Select** | Refused with its reason: the character needs a rename, is disabled, or the general reason. There's no world to enter yet |

The results the client is sent, and what each value means, are on [Messages-Pregame](Messages-Pregame).

**A character name** stays within the client's own length limits for a whole name and for each part, has no space at either end and at least two parts, and is made of letters only. A name already taken, or waiting to be saved, is refused as taken whatever its case; the database's index holds the same rule.

**Creation offers** the options from the client's character creation table that are enabled, aren't costume-only, don't start at level 50, and need no entitlement or currency. A new character's level is the one its option's experience reaches in the client's experience table, and it stands at its faction's configured start location, or at the origin of world 0 when there's none. The two tables are read once at start-up from your client data; without them, every create is refused.

**Character ids** come in blocks from the database, and the realm owner asks for the next block once fewer than half of the current one are left.

## In the client

After a character is created, the client selects it by itself and plays the new character's opening cinematic. Then it waits, because there's no world to enter until the map side exists.

## Knobs

| Setting | Default | Sets |
|---|---|---|
| **`Account:TokenLifetime`** | 60 s | How long a game token and a session key last; above zero |
| **`Realm:Id`** | `1` | The realm's id, 0 to 16,383 |
| **`Realm:Name`** | `NexusTomorrow` | The realm's name; required |
| **`Realm:Flags`**, **`Realm:PvpType`**, **`Realm:NoteTextId`** | `0` | What the realm hands the client about itself; the PvP type is 0 or 1 |
| **`Realm:MaxCharactersPerAccount`** | `12` | Characters per account, 1 to 50 |
| **`Realm:StartLocations`** | none | Per faction: world, zone and position for a new character |
| **`Content:ClientDataPath`** | none | The folder holding your extracted tables, for the creation options |

The watchdog's second and its 10-second stall are fixed in code.

## Vocabulary

| Term | Means here |
|---|---|
| **Owner** | A class that holds one side of the game and changes it only on its own thread, from its own queue |
| **Game token** | What sign-on hands the client for the login server: one use, about a minute's life |
| **Session key** | What the login server hands the client for the world connection: 16 bytes, one use |
| **Echo** | A value the login server hands the client and the world connection checks it sends back |

## Known edges

- The watchdog reports only an owner with messages waiting, so a handler stuck with an empty queue behind it goes unseen.
- Every login refusal sends the client's general result, and a kick sends reason 0, until the numbered ones are verified.
- Selecting a character is always refused until the map side exists.
- An expired token stays counted until the next token is issued or redeemed.
- Start locations aren't checked at start-up; a faction without one starts at the origin of world 0.

## Where the code lives

| Piece | Path |
|---|---|
| The owner base, the watchdog and the session interface | `Source/NexusTomorrow.Owners/` |
| The account owner | `Source/NexusTomorrow.Owners/Account/` |
| The realm owner, names and creation options | `Source/NexusTomorrow.Owners/Realm/` |
| Their wiring and the watchdog's timer | `Source/NexusTomorrow.Server/CoreServices.cs`, `Source/NexusTomorrow.Server/OwnerWatchdogService.cs` |
| Tests | `Tests/NexusTomorrow.Owners.Tests/` |
