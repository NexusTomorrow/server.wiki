![reference, committed](https://img.shields.io/badge/reference-committed-2ea44f) ![verified 2026-10-24](https://img.shields.io/badge/verified-2026--10--24-6e7781) [![dev 5cbd245](https://img.shields.io/badge/dev-5cbd245-6e7781)](https://github.com/NexusTomorrow/server/commit/5cbd245) [![run 2026-10-24](https://img.shields.io/badge/run-2026--10--24-6e7781)](https://github.com/NexusTomorrow/server/actions/runs/40087954328)

The account owner: who may play and who is playing. It holds game tokens, session keys, the sessions in the world, and the suspensions changed while the server runs. How it fits the server is on [Owners](Owners).

## A login

The account owner never reads the database itself: sign-on hands it an account's credentials as they were read at login. A login then passes it twice.

1. Once sign-on proves the password, the owner issues a **game token**. Each account has one live token at a time, so a new one replaces the last.
2. The login connection redeems it. The token is used up whether or not the redeem succeeds, and it's refused when it's unknown or expired, when the account name differs (ignoring case), or when the account is suspended. On success the owner makes a **session key** of 16 random bytes and an **echo** value, both with the token's lifetime.
3. The world connection redeems the session key. The echo and the account name have to match, and a suspension stored since the key was issued still applies.

**A second login replaces the first.** The earlier session is kicked and disconnected, and the new one takes its place. A session that closes takes the account offline only if it's still the current one.

**An online session can be looked up by its account's email,** compared without regard to case: the owner answers with the account's current world session, or nothing when it's offline. Only a Debug build's developer tools ask this, never a client message, so its cost, which grows with the accounts online, never rides on client traffic.

## Admin changes

Admin changes arrive from the [command layer](Command-layer): creating an account, and suspending or lifting a suspension. Each one goes to the write-behind queue, and its answer waits for the commit.

| Change | Rule |
|---|---|
| **A new suspension** | Combines with what's already in force: the later end wins, and an indefinite one beats any end |
| **A lift** | The only change that sets aside the suspension the account's credentials carried |
| **A suspension that applies now** | Kicks the account's session at once |

## Known edges

- Every login refusal sends the client's general result, and a kick sends its one value at 0, until what they carry is verified.
- An expired token stays counted until the next token is issued or redeemed.
- The echo value is random, while the client takes it as the player's account id, the id it matches against the account friend messages to recognize its own account.

## Where the code lives

| Piece | Path |
|---|---|
| The account owner | `Source/NexusTomorrow.Owners/Account/` |
| Tests | `Tests/NexusTomorrow.Owners.Tests/` |
