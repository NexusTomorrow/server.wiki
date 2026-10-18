![explanation, committed](https://img.shields.io/badge/explanation-committed-2ea44f) ![verified 2026-10-18](https://img.shields.io/badge/verified-2026--10--18-6e7781) [![bootstrap e8da4aa](https://img.shields.io/badge/bootstrap-e8da4aa-6e7781)](https://github.com/NexusTomorrow/server/commit/e8da4aa) [![run 2026-10-18](https://img.shields.io/badge/run-2026--10--18-6e7781)](https://github.com/NexusTomorrow/server/actions/runs/39083384598)

How persistence works as built: the database and its schemas, the write-behind queue that carries every owner's work, character id blocks, and the one direct read sign-on makes. The `content` schema arrives with the content pipeline; the design is on [Persistence design](Persistence-design).

## The shape

One PostgreSQL 18 database holds three schemas, each with its own context and its own migration history inside the schema:

| Schema | Holds |
|---|---|
| **`account`** | Accounts (email, salt, verifier, when created) and their suspensions (start, end or none, reason, who) |
| **`realm`** | Characters, with their look choices and bone values, and the sequence character ids come from |
| **`ops`** | The command layer's audit rows |

- **Names and emails ignore case.** Both use an ICU collation that compares without case; each schema's first migration creates it if it isn't there, so the schemas can migrate in any order. An email is unique in any case, and so is a character name among the characters not deleted, so deleting a character frees its name.
- **Unsigned ids** are stored as `bigint`.
- **Migrations** are explicit: `NexusTomorrow.Server migrate` applies account, then realm, then ops, and the server won't start while any is pending ([Host](Host)).

### The write-behind queue

No owner ever touches the database. An owner hands the queue a piece of work and gets a completion message back on its own thread.

```mermaid
flowchart TD
    O["An owner"] -->|"work naming its keys"| Q["Write-behind queue"]
    Q -->|"heads every key's line"| W["A save worker"]
    W -->|"one transaction"| DB[("PostgreSQL 18")]
    W -->|"committed, refused or retried"| O
```

- **Every piece of work names its keys:** an account, a character, an email, or a named line such as the audit's. The queue keeps one line per key, all in one arrival order, and a piece of work runs once it's first in every line it names. So work on one key runs one at a time and in order, work on different keys runs side by side, and work across several keys can't deadlock.
- **A failure is retried, never dropped,** at a delay that starts at `FirstRetryDelay` and doubles up to `MaxRetryDelay`, holding its keys meanwhile.
- **A refusal is an answer.** A write that breaks a unique rule, such as an email or a name already taken, completes as refused with the rule's name and isn't retried; the owner turns it into the client's answer.
- **An unreachable database** marks persistence unavailable until the next commit. While it is, logins are refused, and `server status` says so.

### Character ids

The character id sequence steps by 1,000, so one fetch reserves a block of 1,000 ids. The realm owner takes its first block before the server listens, and asks for the next once fewer than half are left.

### The account directory

Sign-on reads an account's salt, verifier and suspensions directly, with one query, because the gateway holds no game state. The query costs the same whether or not the account exists.

## Knobs

| Setting | Default | Sets |
|---|---|---|
| **`Persistence:ConnectionString`** | none, required | The database |
| **`Persistence:SaveWorkers`** | 4 | Workers applying work, at least one |
| **`Persistence:FirstRetryDelay`** | 100 ms | The first wait before a retry |
| **`Persistence:MaxRetryDelay`** | 30 s | The longest wait between retries |
| **`Persistence:FirstIdBlockTimeout`** | 30 s | How long start-up waits for the first block of character ids |

## Vocabulary

| Term | Means here |
|---|---|
| **Work** | One piece of database work an owner hands the queue, with the keys it touches |
| **Key** | What orders work: an account, a character, an email or a named line |
| **Refused** | Completed without writing, because a unique rule said no |

## Known edges

- **A piece of work that fails for a reason other than the database retries forever,** holding its keys, so it blocks its account until the fault is fixed. Whether to retry only failures that can pass later is an open question.
- **Merging a newer save into a waiting one** is built and tested, but no work uses it yet.
- The retry and worker settings are checked by the host's validation only.

## Where the code lives

| Piece | Path |
|---|---|
| Contexts, conventions and migrations | `Source/NexusTomorrow.Persistence/` |
| Account work and the account directory | `Source/NexusTomorrow.Persistence/Account/` |
| Character work and id blocks | `Source/NexusTomorrow.Persistence/Realm/` |
| The audit | `Source/NexusTomorrow.Persistence/Ops/` |
| The write-behind queue | `Source/NexusTomorrow.Persistence/WriteBehind/` |
| Tests | `Tests/NexusTomorrow.Persistence.Tests/` |
