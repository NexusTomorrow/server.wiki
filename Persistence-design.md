![design, published](https://img.shields.io/badge/design-published-0969da) ![verified 2026-10-18](https://img.shields.io/badge/verified-2026--10--18-6e7781)

The design for what's still to build in persistence: the `content` schema and the console's settings, loads on workers of their own, saves as change sets, and transfers that are never half done. Step 3's first stage built the `account`, `realm` and `ops` schemas and the write-behind queue, described on [Persistence](Persistence) and its references; this page holds the rest, and [Roadmap](Roadmap) says how far it has got.

## The idea

### In short

Every owner's reads, not only its writes, go through the queue, so no owner waits on the database once the server runs. An owner snapshots what changed into a change set, and a change counts as saved only once its commit is confirmed. A transfer between characters or owners commits in one transaction, or not at all.

### Why

Maps hold characters for hours and save them as they change, and trades, mail and the storefront move things between characters and between owners. Each needs its loads ordered behind the saves they depend on, and every transfer whole.

## Decisions

### Locked

**Two more schemas' worth of data:** `content`, rebuilt from files as [Server core design](Server-core-design#content-and-encounters) describes, and the console's settings in `ops`. `jsonb` holds only blobs the client owns, and unlock bitsets are `bytea`.

**Ids come from sequences in blocks** of `IdBlockSize`, handed out in memory and refilled off the tick, so an id exists before the save does. Each sequence steps by the block size, so one fetch is one block.

**No owner waits on the database once the server runs.** Owners ask, workers read, and the results come back as messages; only loading at start-up, before an owner ticks, is exempt. The character list and the full load at character select run on load workers. Each load carries a ticket, so a result nobody still wants is dropped, and the result arrives as a message rather than an `await` on the realm's thread, so the realm can't skip re-checking what changed while it waited. The account owner's entitlements and a housing map's plot load the same way, and a map receives its character in the handoff.

**A dirty mark clears only when its commit is confirmed.** An owner snapshots its dirty state on its own thread into an immutable change set and hands it to the write-behind queue, where a save worker applies it in one transaction.

**The queue keeps saves and loads in order.** Every change set names the persistent keys it touches: character, account, guild, plot.

- **One database operation per key is in flight.** A load queues behind any save for the same character, and a newer snapshot merges into a waiting save for the same key, carrying both dirty sets. A transfer that touches several keys never merges.
- **Transfers are all or nothing.** A trade is one change set holding both characters, committed before either client hears about it. Escrow and account spend commit both owners' rows in one transaction.

The connection pool is sized to the workers plus the console. What survives a crash: everything committed. What's lost: anything since the last commit, bounded by the save interval. Transfers are never half done.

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
| **Clearing dirty state before the commit confirms** | A failed write then loses the change silently |
| **Saving a transfer as two saves** | The one save-ordering item duplication on record in another game server came from exactly that |

## Verification status

| Claim | Basis |
|---|---|
| **Order per key across loads and saves** | Designed; held by the queue's own tests as it's built |

## Open questions

- Whether work that fails for a reason other than the database should retry forever, or only failures that can pass later ([Persistence write-behind](Persistence-write-behind#known-edges)).
