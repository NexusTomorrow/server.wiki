![reference, committed](https://img.shields.io/badge/reference-committed-2ea44f) ![verified 2026-10-24](https://img.shields.io/badge/verified-2026--10--24-6e7781) [![dev f2ad749](https://img.shields.io/badge/dev-f2ad749-6e7781)](https://github.com/NexusTomorrow/server/commit/f2ad749) [![run 2026-10-24](https://img.shields.io/badge/run-2026--10--24-6e7781)](https://github.com/NexusTomorrow/server/actions/runs/40118426194)

The account owner: who may play and who is playing. It holds game tokens, session keys, the sessions in the world, and the suspensions changed while the server runs, and gives every account the full game. How it fits the server is on [Owners](Owners).

## A login

The account owner never reads the database itself: sign-on hands it an account's credentials as they were read at login. A login then passes it twice.

1. Once sign-on proves the password, the owner issues a **game token**. Each account has one live token at a time, so a new one replaces the last.
2. The login connection redeems it. The token is used up whether or not the redeem succeeds, and it's refused when it's unknown or expired, when the account name differs (ignoring case), or when the account is suspended. On success the owner makes a **session key** of 16 random bytes and an **echo** value, both with the token's lifetime.
3. The world connection redeems the session key. The echo and the account name have to match, and a suspension stored since the key was issued still applies. On success the owner sends the account's entitlements, premium tier and creation level limit ([The full game](#the-full-game)).

**A second login replaces the first.** The earlier session is kicked and disconnected, and the new one takes its place. A session that closes takes the account offline only if it's still the current one.

**An online session can be looked up by its account's email,** compared without regard to case: the owner answers with the account's current world session, or nothing when it's offline. Only a Debug build's developer tools ask this, never a client message, so its cost, which grows with the accounts online, never rides on client traffic.

## The full game

Until accounts store their own, every account holds the same defaults, set by the `AccountDefaults` section ([Host settings](Host-settings#accountdefaults)), so no free-to-play limit shapes how the server behaves.

| Holds | By default |
|---|---|
| **Entitlements, one of each** | The launch game's set (4, 10 and 14 to 21), the top premium tier's own (22), and 61 and 62, which open the Chua Warrior and the Aurin Engineer on the create screen |
| **Store licences, each at its cap** | 12, 3, 27, 23, 25, 26, 36, 71, 74 and 75, character slots among them, and 42 and 43, which add marketplace orders and auctions |
| **Premium tier** | 1, the top tier of the premium system the client runs |
| **Creation level limit** | 3, which offers the Expert start |

A licence's cap is its row's maximum count in the `Entitlement` table under `Content:ClientDataPath`, never more, or 1 when the row sets none; one with no row is left out, with a warning at start-up. A configured list replaces the whole set.

**The world grant sends them first.** When the world connection redeems its session key, the owner sends `AccountEntitlements` (`0x0968`), `AccountPremiumTier` (`0x097F`) and `CreationLevelLimit` (`0x0036`), in that order, before the grant completes, so they reach the client ahead of the first character list: character select reads the account's entitlements, tier and creation limit from these alone. Every player's unit carries the tier too.

**The tier's reward properties go with world entry.** The client never works out a player's reward properties itself: one it isn't sent reads as 0, or 1.0 for a scalar. So world entry ends with `RewardPropertiesChanged` (`0x092C`), holding the values the premium tier gives, composed once at start-up by the client's own rule from the `RewardPropertyPremiumModifier` and `RewardProperty` tables under `Content:ClientDataPath` ([Owners map](Owners-map#world-entry)). A value tied to an entitlement counts the account's holding of it up to its cap, so with every licence at its cap the tier's values are the client's own maximum. With a table missing, the server logs a warning and sends none.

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
- No account stores its own entitlements yet, so every account holds the configured defaults.
- The echo value is random, while the client takes it as the player's account id, the id it matches against the account friend messages to recognize its own account.

## Where the code lives

| Piece | Path |
|---|---|
| The account owner | `Source/NexusTomorrow.Owners/Account/` |
| Tests | `Tests/NexusTomorrow.Owners.Tests/` |
