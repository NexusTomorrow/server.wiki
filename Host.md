![explanation, committed](https://img.shields.io/badge/explanation-committed-2ea44f) ![verified 2026-10-18](https://img.shields.io/badge/verified-2026--10--18-6e7781) [![bootstrap efc697d](https://img.shields.io/badge/bootstrap-efc697d-6e7781)](https://github.com/NexusTomorrow/server/commit/efc697d) [![run 2026-10-18](https://img.shields.io/badge/run-2026--10--18-6e7781)](https://github.com/NexusTomorrow/server/actions/runs/39092971388)

How the host works as built: the one process that composes the server, checks its settings, migrates on request, and starts and stops everything in order. Running it is on [Running a server](Running-a-server); the design is on [Host design](Host-design).

## The shape

`NexusTomorrow.Server` is one ASP.NET Core process. Its composition root registers the owners, persistence, the gateway's pieces and the command layer once, and the [harness](Harness) builds the same host in-process with its own settings.

The program does one of two things:

- **`NexusTomorrow.Server migrate`** applies every schema's migrations and exits: 0 on success, 1 with the error. It never prints the connection string or its password, even in a driver's error.
- **Anything else** runs the server.

### Settings are checked first

Every settings class is checked when the host starts, before anything touches the database, and a setting that fails stops it with the setting's name, never its value. Settings come from `appsettings.json`, then the environment (with `__` for `:`), then the command line. Each system's knobs are on its own page: [Gateway](Gateway#knobs), [Owners](Owners#knobs), [Persistence](Persistence#knobs), [Command layer](Command-layer#knobs).

### Start-up

Nothing listens until everything behind it runs:

1. Refuse to start while any schema has migrations pending: "run `NexusTomorrow.Server migrate` first".
2. Start the write-behind queue.
3. Take the first block of character ids, waiting up to `Persistence:FirstIdBlockTimeout`, and hand it to the realm owner.
4. Start the account owner, then the realm owner.
5. Open the three listeners.

If any of steps 3 to 5 fails, the owners already started are stopped, the queue gives up its start-up work, and the start fails with the cause. Nothing a player saved is lost, because no player has saved anything yet.

### Shutdown

Kestrel stops accepting connections and closes the open ones. Then the realm owner and the account owner stop, each handling what it already has queued, and the host waits for every queued save to commit, logging the backlog every 5 seconds while it waits.

### Beside it

- **The watchdog** checks the owners once a second on the host's clock ([Owners](Owners-base#the-watchdog)).
- **The console** reads commands from standard input when `Cli:Enabled` is on and input isn't redirected ([Command layer](Command-layer#front-ends)).
- **Time** comes from one injected clock, which the harness replaces with a fake one.

## Knobs

| Setting | Default | Sets |
|---|---|---|
| **`Cli:Enabled`** | on | Whether the console reads commands |
| **Logging** | Information; Warning for ASP.NET Core and EF Core | How much the server logs |

## Known edges

- **Shutdown waits for every save with no time limit,** so a database that's gone for good keeps the process from exiting. Whether to bound it is an open question.
- Stopping doesn't wait for a console line that never comes.

## Where the code lives

| Piece | Path |
|---|---|
| The program and the `migrate` verb | `Source/NexusTomorrow.Server/Program.cs`, `Source/NexusTomorrow.Server/ServerHost.cs` |
| The composition root | `Source/NexusTomorrow.Server/CoreServices.cs` |
| Start-up and shutdown | `Source/NexusTomorrow.Server/CoreLifetime.cs` |
| Settings checks | `Source/NexusTomorrow.Server/OptionsValidation.cs` |
| The console and the watchdog service | `Source/NexusTomorrow.Server/ConsoleFrontEnd.cs`, `Source/NexusTomorrow.Server/OwnerWatchdogService.cs` |
| Default settings | `Source/NexusTomorrow.Server/appsettings.json` |
| Tests | `Tests/NexusTomorrow.Server.Tests/` |
