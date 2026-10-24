![explanation, committed](https://img.shields.io/badge/explanation-committed-2ea44f) ![verified 2026-10-24](https://img.shields.io/badge/verified-2026--10--24-6e7781) [![dev f2ad749](https://img.shields.io/badge/dev-f2ad749-6e7781)](https://github.com/NexusTomorrow/server/commit/f2ad749) [![run 2026-10-24](https://img.shields.io/badge/run-2026--10--24-6e7781)](https://github.com/NexusTomorrow/server/actions/runs/40118426194)

How the host works as built, and why: the one process that composes the server, checks its settings and the database before it listens, and starts and stops everything in order. The steps are on [Host lifecycle](Host-lifecycle), running it is on [Running a server](Running-a-server), and how it was designed on [Host design](Host-design).

> [!NOTE]
> **This page and [Host lifecycle](Host-lifecycle) replace [Host design](Host-design),** whose every decision is built.

## How it fits together

### The shape

**One process, one composition root.** `NexusTomorrow.Server` is one ASP.NET Core process. Its composition root registers the owners, the maps and their scheduler, persistence, the gateway's pieces and the command layer once, and the [harness](Harness) builds the same host in-process with its own settings.

**Settings are checked before anything else.** Every settings class is checked when the host starts, before anything touches the database, so a setting it can't use stops the start with the setting's name, never its value.

**Migrating is its own step.** The server refuses to start while a schema has migrations pending, and `NexusTomorrow.Server migrate` applies them and exits.

**Start-up builds from the back.** The write-behind queue starts first, then the owners behind it, then the map scheduler, and only then the listeners, so nothing a client can reach runs before what it depends on. Shutdown runs the other way: stop taking connections, stop the maps while the scheduler still ticks so each hands its characters back, stop the owners, then wait for the database ([Host lifecycle](Host-lifecycle)).

**The host keeps the clock.** No code reads the system clock: the host supplies one injected clock, and the harness swaps in a fake one.

### Why it's built this way

The harness builds this same host in-process, so the composition the tests drive is the one that runs. A setting checked at start turns a mistake into a refusal to start, not a failure at the first login. And the shutdown order is what keeps saves whole.

## Knobs

Every setting a Release build reads, with its default and what the host checks at start-up, is on [Host settings](Host-settings), section by section; each system's own page explains what its settings do together. Logging sits outside them: Information by default, Warning for ASP.NET Core and EF Core. A Debug build also reads `Tools:Oracle` for its developer tools ([Repository layout](Repository-layout)).

## Known edges

- Shutdown waits for every save with no time limit; [Host lifecycle](Host-lifecycle#known-edges) has the detail.

## Where the code lives

| Piece | Path |
|---|---|
| The program and the `migrate` verb | `Source/NexusTomorrow.Server/Program.cs`, `Source/NexusTomorrow.Server/ServerHost.cs` |
| The composition root | `Source/NexusTomorrow.Server/CoreServices.cs` |
| Start-up and shutdown | `Source/NexusTomorrow.Server/CoreLifetime.cs` |
| Settings checks | `Source/NexusTomorrow.Settings/`; each section's rules sit on its settings class |
| Default settings | `Source/NexusTomorrow.Server/appsettings.json` |
| Tests | `Tests/NexusTomorrow.Server.Tests/` |
