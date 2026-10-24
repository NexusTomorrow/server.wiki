![explanation, committed](https://img.shields.io/badge/explanation-committed-2ea44f) ![verified YYYY-MM-DD](https://img.shields.io/badge/verified-YYYY--MM--DD-6e7781) [![dev 5cbd245](https://img.shields.io/badge/dev-5cbd245-6e7781)](https://github.com/NexusTomorrow/server/commit/5cbd245) [![run YYYY-MM-DD](https://img.shields.io/badge/run-YYYY--MM--DD-6e7781)](https://github.com/NexusTomorrow/server/actions/runs/40087954328)

How the test harness works as built, and why: the real server run in-process, headless clients that speak the client's protocol over real sockets, maps the test steps by hand, and scenarios that drive it the way an admin and a player would. The facts to look up are on [Harness server](Harness-server) and [Harness scenarios](Harness-scenarios); what's still to build is on [Harness design](Harness-design).

## How it fits together

### The shape

```mermaid
flowchart TD
    S["A scenario"] -->|"account create, as the harness"| H["The real host, in-process"]
    S -->|"step, pause, resume"| M["Stepped maps"]
    S --> HC["Headless client"]
    HC -->|"STS, login, world: real sockets"| H
    H --> M
```

**It runs the real host.** A scenario starts the same composition the server runs ([Host](Host)), in the test process, on free loopback ports, against a fresh database, with a fake clock, fixture worlds and its console off.

**It sets up through the command layer.** A scenario creates accounts and changes them as an admin would, through the [command layer](Command-layer), never by reaching into an owner.

**Its clients speak the client's protocol.** A headless client's side of each message comes from the same declarations as the server's, so the two can't drift apart, and it talks over real sockets, from sign-on to standing in the world.

**The test says when the world moves.** Maps run on a stepped scheduler in 25 ms steps of test time, in the order they registered, so a scenario can pause the world, hold a map mid-flow, and step it on exactly when it means to.

**A stall or a fault fails the scenario.** On teardown the harness waits for every owner's queue and every map's queue to empty, and a map tick that threw is reported, so nothing that goes wrong in the background passes unseen.

### Why it's built this way

The checks that matter are the ones a real client would notice, and a scenario is the closest a test gets to one without the client: the same host, the same sockets and the same bytes. Expectations are written from what the client needs, never computed by the code under test. Stepping the maps by hand is what lets a scenario prove an ordering, such as a second login waiting for the first session's character to come back.

## Known edges

- The seed a scenario runs with isn't logged yet, and there's no allocation check per flush until replication exists ([Harness design](Harness-design)).

## Where the code lives

| Piece | Path |
|---|---|
| The harness server, the stepped scheduler, the headless client and world session | `Tests/NexusTomorrow.Harness/` |
| The scenarios | `Tests/NexusTomorrow.Harness.Tests/` |
| Test databases and fakes shared by every test project | `Tests/NexusTomorrow.Testing/` |
