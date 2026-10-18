![explanation, committed](https://img.shields.io/badge/explanation-committed-2ea44f) ![verified 2026-10-18](https://img.shields.io/badge/verified-2026--10--18-6e7781) [![bootstrap e8da4aa](https://img.shields.io/badge/bootstrap-e8da4aa-6e7781)](https://github.com/NexusTomorrow/server/commit/e8da4aa) [![run 2026-10-18](https://img.shields.io/badge/run-2026--10--18-6e7781)](https://github.com/NexusTomorrow/server/actions/runs/39083384598)

How the test harness works as built: the real server run in-process with headless clients over real sockets, and the pregame scenarios it runs. Tick controls and the allocation gate come with the map side; the design is on [Harness design](Harness-design).

## The shape

A scenario starts the real [host](Host) in the test process, on free loopback ports, against a fresh database, with a fake clock and its console off. It sets things up through the [command layer](Command-layer), the way an admin would, and drives headless clients that speak the client's own protocol, then asserts on what those clients receive.

```mermaid
flowchart TD
    S["A scenario"] -->|"account create, as the harness"| H["The real host, in-process"]
    S --> HC["Headless client"]
    HC -->|"STS, login, world: real sockets"| H
    H --> DB[("A fresh test database")]
```

**The harness server** runs the host with these overrides, any of which a scenario can change:

- a fake clock, fixed at a known time, which a scenario advances;
- three free ports, the console off, and a random unknown-account secret;
- a fixture list of creation options with made-up values: one offered, one disabled.

It runs commands as the actor `harness`, with every permission, and on teardown waits for the owners' queues to empty before it stops the host.

**A headless client** signs on, logs in, enters character select and answers to a scripted login in one call. Its side of each message comes from the same declarations as the server's. A world session lists, creates, deletes and selects characters, and waits for any message it expects.

**A fresh database** is made for each scenario and dropped afterwards, from `NEXUSTOMORROW_TEST_PG`. Without it the scenarios skip; with `NEXUSTOMORROW_TEST_PG_REQUIRED=1`, as in CI, they fail instead.

## The pregame scenarios

| Scenario | Proves |
|---|---|
| **A scripted login reaches an empty character list** | Sign-on, login and world in one go, on the configured realm |
| **A mixed-case email logs in to the account** | Case doesn't matter at any step |
| **A created character appears in the next list** | Create, then select refused for want of a world, then the list |
| **A character survives a restart** | A second host on the same database lists it |
| **Two accounts can't share a name in any case** | The name rule holds across accounts |
| **A wrong password never reaches the login server** | Sign-on refuses it |
| **An unknown account looks like a wrong password** | The same refusal |
| **A game token works once** | A replayed token is denied |
| **An expired game token is denied** | Advancing the clock past its life |
| **A second login replaces the first** | The first session is kicked and closed |
| **A suspended account is denied** | After `account suspend ... forever` |
| **Delete removes a character from the list** | |
| **A message with no row is dropped and the session continues** | The gate drops it without ending the session |
| **A created character is committed once the harness has stopped** | The harness's own drain; the host's shutdown wait is proven by the host's tests |

## Known edges

- Free ports are unique within one test process, so two test applications can rarely pick the same just-freed port.
- Tick advance and the zero-allocation gate need a map, so they arrive with the map side.

## Where the code lives

| Piece | Path |
|---|---|
| The harness server, headless client and world session | `Tests/NexusTomorrow.Harness/` |
| The scenarios | `Tests/NexusTomorrow.Harness.Tests/` |
| Test databases and fakes shared by every test project | `Tests/NexusTomorrow.Testing/` |
