![reference, committed](https://img.shields.io/badge/reference-committed-2ea44f) ![verified 2026-10-24](https://img.shields.io/badge/verified-2026--10--24-6e7781) [![dev f2ad749](https://img.shields.io/badge/dev-f2ad749-6e7781)](https://github.com/NexusTomorrow/server/commit/f2ad749) [![run 2026-10-24](https://img.shields.io/badge/run-2026--10--24-6e7781)](https://github.com/NexusTomorrow/server/actions/runs/40118426194)

The owner base every owner runs on, how an owner sends one message to many sessions, and the watchdog that reports a stalled one. How owners fit the server is on [Owners](Owners).

## The owner base

An owner is a class holding one side of the game, run by one background thread that drains one message queue. The account and realm owners run on this base; a map owner drains its queues on its own tick instead, on the [map scheduler](Map-scheduler) ([Owners map](Owners-map)).

| Operation | Does |
|---|---|
| **Posting** | Puts a message on the queue and returns at once; refused once the owner is stopping |
| **Stopping** | Closes the queue, so what's already queued still drains. An owner stopped before it started can't be started afterwards, and starting one twice is an error |
| **A reply** | Travels back in the message itself: the owner completes it, and the caller carries on outside the owner's thread |
| **A handler that throws** | Is logged; the owner answers the caller with a refusal or drops the session that sent it, and the next message runs. A failure while reporting the fault can't stop the thread either |

Anything that needs the database goes to the write-behind queue as work and comes back as a completion message ([Persistence](Persistence)).

## Sending to many

**A message for many sessions is serialised once.** An owner hands it to the server's serializer, which runs the send gate once and writes the body once, into a buffer from its own pool. Each session it goes to takes a reference, and the last to let go returns the buffer to the pool, cleared. So a message costs the same to serialise however many players it goes to, and the pool's 64 stocked bodies of 256 bytes mean a steady map sends without allocating.

Only the gateway's serializer makes one, so every shared send has passed the send gate. A refusal comes before anything is sent: the gate's as a refusal, and a list longer than the client holds as a codec error ([Codec](Codec)).

## The watchdog

| Holds | Value |
|---|---|
| **How often it checks** | Once a second, on the host's clock |
| **What it asks** | How many messages each owner has handled, or for a map how many ticks it has completed, of every owner that exists at the check, so maps are watched while they exist |
| **What it reports** | An owner with messages waiting that hasn't handled one for 10 seconds, logged as stalled, and again while it lasts |
| **What it never does** | Stop or restart an owner |

In the test harness, an owner that stalls fails the scenario that stalled it.

## Known edges

- The watchdog reports only an owner with messages waiting, so a handler stuck with an empty queue behind it goes unseen.
- The watchdog's second and its 10-second stall are fixed in code.

## Where the code lives

| Piece | Path |
|---|---|
| The owner base, the watchdog, the session interface and the shared serialised message | `Source/NexusTomorrow.Owners/` |
| The server's serializer | `Source/NexusTomorrow.Gateway/Catalog/GatedSerializer.cs` |
| The watchdog's timer | `Source/NexusTomorrow.Server/OwnerWatchdogService.cs` |
| The harness's stall check | `Tests/NexusTomorrow.Harness/HarnessServer.cs` |
| Tests | `Tests/NexusTomorrow.Owners.Tests/` |
