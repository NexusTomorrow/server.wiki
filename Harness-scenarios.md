![reference, committed](https://img.shields.io/badge/reference-committed-2ea44f) ![verified YYYY-MM-DD](https://img.shields.io/badge/verified-YYYY--MM--DD-6e7781) [![dev 5cbd245](https://img.shields.io/badge/dev-5cbd245-6e7781)](https://github.com/NexusTomorrow/server/commit/5cbd245) [![run YYYY-MM-DD](https://img.shields.io/badge/run-YYYY--MM--DD-6e7781)](https://github.com/NexusTomorrow/server/actions/runs/40087954328)

Every scenario the harness runs, and what each proves. The parts they run on are on [Harness server](Harness-server).

## The pregame scenarios

| Scenario | Proves |
|---|---|
| **A scripted login reaches an empty character list** | Sign-on, login and world in one go, on the configured realm |
| **A mixed-case email logs in to the account** | Case doesn't matter at any step |
| **A created character appears in the next list** | Create, then the list |
| **A character survives a restart** | A second host on the same database lists it |
| **Two accounts can't share a name in any case** | The name rule holds across accounts |
| **A wrong password never reaches the login server** | Sign-on refuses it |
| **An unknown account looks like a wrong password** | The same refusal |
| **A game token works once** | A replayed token is denied |
| **An expired game token is denied** | Advancing the clock past its life |
| **A second login replaces the first** | The first session is kicked and closed |
| **A suspended account is denied** | After `account suspend ... forever` |
| **Delete removes a character from the list** | The list no longer holds it |
| **A message with no row is dropped and the session continues** | A tagged request with no row is dropped without ending the session |
| **A created character is committed once the harness has stopped** | The harness's own drain; the host's shutdown wait is proven by the host's tests |

## The world scenarios

| Scenario | Proves |
|---|---|
| **A created character enters the world in the client's order** | The entry messages in order, at the start location, with one unit across them |
| **The zone the client reports is saved when it leaves** | The reported zone is in the character's row after the session ends |
| **A character re-enters where it stood** | Its moved position and facing come back on the next entry |
| **A second login enters once the first hands the character back** | With the maps paused, the select waits while the map still holds the character, and completes when they resume |
| **A character whose world is held can't enter** | The select fails with the general reason, and no map is made |
| **A world message under another tag ends the session** | The tag check holds |
| **Stopping the server saves where the character stood** | The zone, position and facing are saved on shutdown |
| **A steady-state map tick allocates nothing** | A hundred paused steps, none allocating |
| **A tick that applies the client's movement allocates nothing** | Once warm, applying movement allocates nothing, and the hand-back saves the last position |
| **A logged-out character can be selected again** | The countdown, the return to character select, and entering again |

The stepped scheduler has a test of its own: a map whose tick throws fails the next step with that fault, while the other maps keep ticking.

## Known edges

- The shutdown scenario saves one character; more than one in a map is held by the map's own tests.

## Where the code lives

| Piece | Path |
|---|---|
| The scenarios | `Tests/NexusTomorrow.Harness.Tests/` |
