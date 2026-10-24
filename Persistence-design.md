![design, published](https://img.shields.io/badge/design-published-0969da) ![verified 2026-10-23](https://img.shields.io/badge/verified-2026--10--23-6e7781)

The design for what's still to build in persistence: the `content` schema and the runtime settings, loads on workers of their own, every owner's state saved as change sets, and transfers that are never half done. Step 3's first and second stages built the `account`, `realm` and `ops` schemas, the write-behind queue, a character's load and the save of where it stands, described on [Persistence](Persistence) and its references; this page holds the rest, and [Roadmap](Roadmap) says how far it has got.

## The idea

### In short

Loads get workers of their own, so a busy save queue never delays a login. Every piece of an owner's state saves the way a character's location already does, as a change set whose dirty mark clears only once its commit is confirmed. A transfer between characters or owners commits in one transaction, or not at all.

### Why

Trades, mail and the storefront move things between characters and between owners. A transfer saved as two writes can be half done, and that's how items get duplicated.

## Decisions

### Locked

**Two more schemas' worth of data:** `content`, rebuilt from files as [Server core design](Server-core-design#content-and-encounters) describes, and the runtime settings in `ops`. `jsonb` holds only blobs the client owns, and unlock bitsets are `bytea`.

**Ids come from sequences in blocks** of `IdBlockSize`, handed out in memory and refilled off the tick, so an id exists before the save does. Each sequence steps by the block size, so one fetch is one block.

**Loads run on load workers,** apart from the save workers. The account owner's entitlements and a housing map's plot load the same way a character does: ticketed, arriving as a message.

**Every owner's dirty state saves as a change set.** An owner snapshots what changed on its own thread into an immutable change set naming the keys it touches (character, account, guild, plot), and its dirty mark clears only when the commit is confirmed. A newer snapshot merges into a waiting save for the same key, carrying both dirty sets.

**Transfers are all or nothing.** A trade is one change set holding both characters, committed before either client hears about it, and it never merges. Escrow and account spend commit both owners' rows in one transaction.

The connection pool is sized to the workers plus the command layer. What survives a crash: everything committed. What's lost: anything since the last commit, bounded by the save interval. Transfers are never half done.

### Knobs

| Knob | Default | Sets |
|---|---|---|
| **`LoadWorkers`** | not set yet | The write-behind queue's pool of load workers |
| **`IdBlockSize`** | `1000` | How many ids a sequence hands out per refill |

### Open

- Nothing in the design.

### Rejected

| Idea | What killed it |
|---|---|
| **Saving a transfer as two saves** | The one save-ordering item duplication on record in another game server came from exactly that |

## Verification status

| Claim | Basis |
|---|---|
| **Order per key across loads and saves** | Designed; held by the queue's own tests as it's built |

## Open questions

- Whether work that fails for a reason other than the database should retry forever, or only failures that can pass later ([Persistence write-behind](Persistence-write-behind#known-edges)).
