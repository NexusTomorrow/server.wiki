![reference, committed](https://img.shields.io/badge/reference-committed-2ea44f) ![verified 2026-10-18](https://img.shields.io/badge/verified-2026--10--18-6e7781) [![bootstrap c3409ba](https://img.shields.io/badge/bootstrap-c3409ba-6e7781)](https://github.com/NexusTomorrow/server/commit/c3409ba) [![run 2026-10-18](https://img.shields.io/badge/run-2026--10--18-6e7781)](https://github.com/NexusTomorrow/server/actions/runs/39100555948)

The harness's moving parts: the harness server and its overrides, the headless client, and the test database. The scenarios that use them are on [Harness scenarios](Harness-scenarios), and why the harness is built this way on [Harness](Harness).

## The harness server

The harness server runs the real [host](Host) in the test process with these overrides, any of which a scenario can change:

| Override | Value |
|---|---|
| **The clock** | A fake one, fixed at a known time, which a scenario advances |
| **The ports** | Three free loopback ports |
| **The console** | Off |
| **The unknown-account secret** | A random one |
| **Creation options** | A fixture list with made-up values: one offered, one disabled |

It runs commands as the actor `harness`, with every permission. On teardown it waits for every owner's queue to empty before it stops the host, and an owner that stalls fails the scenario that stalled it.

## The headless client

- **A scripted login** signs on, logs in and enters character select in one call.
- **A world session** lists, creates, deletes and selects characters, and waits for any message it expects.
- **Its side of each message** comes from the same declarations as the server's.

## The test database

A fresh database is made for each scenario and dropped afterwards, from `NEXUSTOMORROW_TEST_PG`. Without it the scenarios skip; with `NEXUSTOMORROW_TEST_PG_REQUIRED=1`, as in CI, they fail instead. [Running the tests](Running-the-tests) has how to set it up.

## Known edges

- Free ports are unique within one test process, so two test applications can rarely pick the same just-freed port.

## Where the code lives

| Piece | Path |
|---|---|
| The harness server, headless client and world session | `Tests/NexusTomorrow.Harness/` |
| Test databases and fakes shared by every test project | `Tests/NexusTomorrow.Testing/` |
