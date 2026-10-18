![reference, committed](https://img.shields.io/badge/reference-committed-2ea44f) ![verified 2026-10-18](https://img.shields.io/badge/verified-2026--10--18-6e7781) [![bootstrap 5aae370](https://img.shields.io/badge/bootstrap-5aae370-6e7781)](https://github.com/NexusTomorrow/server/commit/5aae370)

Every admin command, the permission it needs, and whether it's console-only.

> [!NOTE]
> Generated from the command definitions at bootstrap `5aae370` by `Tools/NexusTomorrow.ProtocolReference`. Don't edit it by hand: change the definition and regenerate.

| Command | Permission | Console only | Does |
|---|---|---|---|
| `account create <email> <password, secret>` | `account.create` | No | Create an account that can log in. |
| `account suspend <email> <hours> [reason...]` | `account.suspend` | Yes | Suspend an account for a number of hours, or forever, and remove it from the world. |
| `account unsuspend <email>` | `account.unsuspend` | Yes | End every suspension in force for an account. |
| `help` | none | No | List every command you may run, with its usage. |
| `server status` | `server.status` | No | Show the accounts online, each owner's queue, the persistence backlog and whether the database is reachable. |

## Where the code lives

| Piece | Path |
|---|---|
| The command definitions | `Source/NexusTomorrow.Commands/Builtin/` |
| The dispatcher and help | `Source/NexusTomorrow.Commands/CommandDispatcher.cs` |
| This page's generator | `Tools/NexusTomorrow.ProtocolReference/` |
