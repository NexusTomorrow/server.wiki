![design, published](https://img.shields.io/badge/design-published-0969da) ![verified 2026-10-23](https://img.shields.io/badge/verified-2026--10--23-6e7781)

The design for what's still to build in the owners: the rest of a map's tick, a map's response to repeated faults, the protocols between owners beyond the character hand-off, and the realm's modules. Step 3's first and second stages built the owner base, the account and realm owners, the map owners and the hand-off between the realm and a map, described on [Owners](Owners) and its references; this page holds the rest. How maps are scheduled is on [Map scheduler](Map-scheduler), and how far the build has got on [Roadmap](Roadmap).

## The idea

### In short

A map's tick grows to run its entities, its events and its replication. Owners reach each other only through request-and-reply protocols, the character hand-off being the first, and the realm grows as modules on its one thread.

### Why

The client's three routing tags read as the account, the realm and the world. Most of what the client does crosses between them, a trade or a guild notice or a storefront purchase, and each crossing has to be a message, never a shared reference, so that no owner's state is ever touched from another's thread.

## Decisions

### Locked

**A map's tick runs in a fixed order:** drain the message queue, run due timers, update active entities, drain the event queue, flush replication on the update interval, and hand dirty state to the write-behind queue. The drain, the timers and the saves are built; entity updates, events and the flush come with other players and creatures.

**Queued work holds ids, never references.** Queued messages, timers and continuations look their entity up again when they run, and drop out if it's gone. A map's timers and saves already do; the messages between the gateway and a map still carry their session.

**The watchdog's report carries the stalled owner's stack.**

**A map update that throws skips that entity for the tick and counts the fault; repeated faults stop the map,** disconnecting its players with their state as of the last confirmed save. No catch hides an error.

**Ownership follows the client's routing.** The client was built for many realms, so account-level state, account friends and their presence among it, lives on the account owner, and character-level social state, character friends among it, on the realm.

**Maps feed the realm a location record** for `/who`, friends and local chat, and the realm feeds the account owner the presence its account friends see (P8).

**Request-and-reply protocols carry every message whose first check and owner differ.** The client tags a message by where its first check runs, not by who owns the result, so forwarding is normal and the boundary doesn't move. Nine are designed, the character hand-off among them is built, and the set grows as the message audit finds flows; if a busy flow ever crosses owners, the owner split is revisited rather than the protocols stretched.

| Protocol | Direction | Used by |
|---|---|---|
| **P1** | Map to realm, after a local check | Groups, matching |
| **P2** | Realm to map | Local chat, item links, guild notices |
| **P3** | Escrow, map to realm | Sending mail, listing on the market |
| **P4** | Release, realm to map | Taking mail, market fills, the guild bank |
| **P5** | Account spend | The storefront, account currency |
| **P6** | Character handoff, realm to map and back | World entry and exit; built, on [Owners realm](Owners-realm#the-hand-off) |
| **P7** | Map to map, through the realm | Housing donations and placement |
| **P8** | Realm to account | Presence for account friends, which live on the account owner |
| **P9** | Account to a map | Account-level deliveries into the inventory of the map holding the character: grants, claims and storefront items |

Every account change a map asks for, and every account grant a map receives, goes reserve, confirm, apply, commit: the Try-Confirm/Cancel (TCC) pattern.

**The realm is built as modules:** presence, chat, social, guilds, groups, housing communities and the realm core, each owning its data and calling the others directly on the realm's thread. Moving one into an owner of its own later is a table edit and a thread, taken when the load test shows the realm is the bottleneck, presence and chat first. A map keeps the same kind of seams (positions, combat, inventory and economy, progression, housing) on its one thread.

**A character's look travels as item visuals.** The character list and entity creates show equipped item visuals, not the look choices made at creation; the server turns those choices into item visuals through the client's character customization table. Until then a character shows without its chosen face and hair.

### Open

- Start locations come from content once the content pipeline exists.

### Rejected

None recorded for what's left. The owners' rejected ideas are on [Owners](Owners#why-its-built-this-way).

## Verification status

| Claim | Basis |
|---|---|
| **The three routing tag values, fixed per opcode** | Established from the client and verified by the message audit |
| **What each tag stands for** | Read from which messages travel under it; not yet established by the audit |

## Open questions

- Which opcode-table rows take the account requests character select sends under the realm's tag (an account item's take and gift, the account storefront's purchase, the lockbox key, the daily rewards), and the leg that carries them to the account owner. Nothing milestone one sends depends on it.
