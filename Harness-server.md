![reference, committed](https://img.shields.io/badge/reference-committed-2ea44f) ![verified 2026-10-24](https://img.shields.io/badge/verified-2026--10--24-6e7781) [![dev f2ad749](https://img.shields.io/badge/dev-f2ad749-6e7781)](https://github.com/NexusTomorrow/server/commit/f2ad749) [![run 2026-10-24](https://img.shields.io/badge/run-2026--10--24-6e7781)](https://github.com/NexusTomorrow/server/actions/runs/40118426194)

The harness's moving parts: the harness server and its overrides, the stepped map scheduler, the headless client, and the test database. The scenarios that use them are on [Harness scenarios](Harness-scenarios), and why the harness is built this way on [Harness](Harness).

## The harness server

The harness server runs the real [host](Host) in the test process with these overrides, any of which a scenario can change:

| Override | Value |
|---|---|
| **The clock** | A fake one, fixed at a known time, which a scenario advances |
| **The ports** | Three free loopback ports |
| **The console** | Off |
| **The unknown-account secret** | A random one |
| **Randomness** | One seeded source, seed 1 unless a scenario passes another |
| **Creation options** | Three, with made-up values: one offered and one disabled for faction 166, one offered for faction 167 |
| **Reward properties** | Our own fixture: the top tier and one made-up value, so world entry ends with them |
| **Client tables** | None, so the store licences, whose caps come from the `Entitlement` table, aren't sent, and the word filter allows every text |
| **Worlds** | World 1 open, world 2 held |
| **Start locations** | Faction 166 in world 1, zone 3, at (100, 10, -200); faction 167 in held world 2 |
| **The save interval** | One hour, so a scenario saves only when it means to |
| **The maps** | The stepped scheduler below, in place of the real one |

It runs commands as the actor `harness`, with every permission. On teardown it resumes the maps, waits for every owner's queue and every map's queue to empty, each within 10 s, and stops the host within 30 s. An owner that stalls, or a map whose tick threw, fails the scenario.

## The stepped scheduler

A scenario's maps run on a stepped scheduler instead of the real one, so the test says when the world moves.

| Control | Does |
|---|---|
| **Resume** | Runs a background loop: one step, then a short wait, again |
| **Pause** | Stops the loop, waits for the step in progress, then reports any fault it held |
| **Tick n** | Runs n steps on the caller's thread |
| **Tick until** | Steps until a condition holds or a cap is reached |

- **A step is 25 ms of test time:** the clock moves only inside a step, and each step ticks every map that's due, in the order the maps registered.
- **No stagger:** a map's first deadline is the moment it registers, so a paused scenario is deterministic.
- **A tick that throws** is caught for that map and the step goes on to the next. The first fault is held and reported once, by the next step, pause or check.

## The headless client

- **A scripted login** signs on, logs in and enters character select in one call.
- **A world session** lists, creates, deletes and selects characters, and waits for any message it expects.
- **The account's block** arrives before the first list: the entitlements, premium tier and creation level limit the grant sent are kept on the world session.
- **Entering the world** is one call: select the character, read the nine entry messages in the client's order, take control, report the zone, and wait for the end of the loading screen.
- **Moving** sends one movement message: the client's time, a position and a facing.
- **Saying a line** sends one `ChatSend` on the Say channel, under the realm's tag, with the client's id for the line.
- **Logging out** sends the request, takes the countdown, confirms, and waits for the return to character select.
- **Its side of each message** comes from the same declarations as the server's, and a tagged message goes inside `TaggedMessage` (`0x038C`) under its row's tag.

## The test database

A fresh database is made for each scenario and dropped afterwards, from `NEXUSTOMORROW_TEST_PG`. Without it the scenarios skip; with `NEXUSTOMORROW_TEST_PG_REQUIRED=1`, as in CI, they fail instead. [Running the tests](Running-the-tests) has how to set it up.

## Known edges

- Free ports are unique within one test process, so two test applications can rarely pick the same just-freed port.
- The seed isn't logged, so a scenario that passes its own has to say which.

## Where the code lives

| Piece | Path |
|---|---|
| The harness server, the stepped scheduler, the headless client and world session | `Tests/NexusTomorrow.Harness/` |
| Test databases and fakes shared by every test project | `Tests/NexusTomorrow.Testing/` |
