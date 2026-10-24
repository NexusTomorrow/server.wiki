![reference, committed](https://img.shields.io/badge/reference-committed-2ea44f) ![verified 2026-10-24](https://img.shields.io/badge/verified-2026--10--24-6e7781) [![dev f2be972](https://img.shields.io/badge/dev-f2be972-6e7781)](https://github.com/NexusTomorrow/server/commit/f2be972) [![run 2026-10-24](https://img.shields.io/badge/run-2026--10--24-6e7781)](https://github.com/NexusTomorrow/server/actions/runs/40122056833)

How the 16042 client talks to a server: its connections, the envelopes and keys every message travels in, and the conversation from logging in to the end of the loading screen. It covers what the [message audit](Message-audit-design) has verified so far; world messages join it as their areas are checked. Each message's fields, with their widths and meanings, are in the generated [message reference](Messages), which lists every message by opcode and links the page for its area: pregame's are on [Messages-Pregame](Messages-Pregame), and world entry's on [Messages-WorldEntry](Messages-WorldEntry), [Messages-Entity](Messages-Entity), [Messages-Movement](Messages-Movement) and [Messages-PlayerPath](Messages-PlayerPath).

## The shape

### Three connections

A client talks to three servers in turn, and keeps more than one connection open at once.

| Connection | Opened | Carries |
|---|---|---|
| **Sign-on** | First, to the address on the client's command line | A text exchange that proves the password and hands the client a game token |
| **Login** | After sign-on | The login itself, then the hand-off to a realm. It stays open after the hand-off |
| **World** | When the login server hands the client to a realm | Character select, realm select and the game itself |

```mermaid
sequenceDiagram
    participant C as Client
    participant L as Login server
    participant W as World server
    L->>C: ServerHello 0x0003, bare
    C->>L: LoginRequest 0x0592
    L->>C: LoginAccepted 0x0591
    L->>C: RealmHandoff 0x03DB
    C->>W: opens the world connection
    W->>C: ServerHello 0x0003
    C->>W: WorldHello 0x058F, then re-keys
    C->>W: CharacterListRequest 0x07E0
    W->>C: CharacterList 0x0117
    C->>W: CharacterSelect 0x07DD
    W->>C: EnterWorld 0x00AD
```

The diagram leaves out the envelopes below, which wrap every message after the first greeting.

### Envelopes and keys

**Everything after the first greeting is encrypted.** The client sends every message inside a `ClientEnvelope` (`0x0244`): a 32-bit length in clear, then the message, encrypted with the key of the connection it's sent on. Servers answer inside one of two envelopes, and the client picks the key by the envelope's opcode, not by the connection it arrives on:

| Envelope | Opcode | Key |
|---|---|---|
| **`LoginEnvelope`** | `0x0076` | The login connection's |
| **`WorldEnvelope`** | `0x03DC` | The world connection's |

The client drops any server message that arrives bare, except a `ServerHello` on the login connection.

**The keys:**
- The login connection uses a key fixed by the build.
- A world connection starts under that same fixed key.
- Once the client has greeted a world server, it switches that connection to a key derived from the session key the login server handed it.

**Inside the envelope, a message travels on its own or under a tag.** A `TaggedMessage` (`0x038C`) carries one whole message under a 5-bit tag, 0x03, 0x0B or 0x13, and a message of a given opcode always travels under the same tag. The client sends tagged messages before the world as well as in it: at character select, one goes out under tag 0x13. Other messages go on their own with no tag, among them `LoginRequest`, `WorldHello`, `CharacterListRequest`, `CharacterSelect`, `CharacterDelete` and `PregameKeepAlive`. What each tag value is for isn't established yet; [Server core design](Server-core-design#what-the-client-fixes) has how the design reads them.

**Character creation travels as a `NestedMessage` (`0x025C`):** one already-encoded message, unencrypted inside the envelope. It's the only message the client sends that way.

### The greeting checks the build

**Every connection opens with the server's `ServerHello` (`0x0003`).** On the login connection the client checks two of its fields and ends the login unless both match:

| Field | Must be |
|---|---|
| **The build** | 16042 |
| **The protocol version** | `0x097998A0` |

On a world connection the client checks neither. It reads only the realm id, and only on the world connection the login opens, where it keeps that id as its current realm. The rest of the greeting's fields carry no meaning to the client.

## The conversation, step by step

### Signing on

**Before any of the messages below, the client signs on over a separate text exchange.** It proves the account's password with SRP6 without ever sending it. Both sides then switch the exchange to RC4 under the key that proof produced, and the client receives a game token for the login.

The exchange moves through fixed states, and the server accepts each request only in its own; [Gateway sign-on](Gateway-sign-on) has them. After logging in, the client also asks for its account's verified addresses; the server answers with an empty list, which the client takes as ready.

> [!NOTE]
> Sign-on isn't part of the message audit: it's a text protocol, not the bit-packed messages the audit covers. Our own server runs it, and a real 16042 client signs on, logs in and reaches character select through it, which proves the proof, the key and the cipher match the client's.

### Logging in

1. The login server greets the client with a bare `ServerHello`. If the greeting passes its checks, the client answers with `LoginRequest` (`0x0592`), once it has an account name: its build, the account name as typed, the user id and game token sign-on gave it, and a description of the client and its machine.
2. The server accepts with `LoginAccepted` (`0x0591`) or refuses with `LoginDenied` (`0x063D`). A refusal carries a result the client turns into a message of its own, then it closes its connections and returns to the login screen.
3. After accepting, the server sends `RealmHandoff` (`0x03DB`). Realm notices (`RealmNotices`, `0x0763`) can arrive at any point.

### Handing off to the world server

**`RealmHandoff` tells the client where to go next:** the world server's address and port, the session key, a value the client sends back and takes as the player's account id, and the realm's name, flags and PvP type.

1. The client opens a connection to that world server and waits there for its `ServerHello`. The login connection stays open.
2. It answers with `WorldHello` (`0x058F`): the echo value and the session key, both sent back unchanged, and the account name the login server accepted.
3. Right after sending it, the client switches the world connection to the key derived from the session key.

### Character select

**Each time the client enters character select it sends `CharacterListRequest` (`0x07E0`):** after a world connection's greeting, on choosing the current realm or backing out of realm select, and after leaving the world. The server answers with `CharacterList` (`0x0117`), which replaces the client's list. It holds the account's characters and its character creation options.

| The client sends | The server answers | Notes |
|---|---|---|
| **`CharacterCreate`** (`0x025B`), inside a `NestedMessage` | `CharacterCreateResult` (`0x00DC`) | On success the client selects the new character itself |
| **`CharacterDelete`** (`0x0352`) | `CharacterDeleteResult` (`0x00E6`) | |
| **`CharacterRename`** (`0x0786`) | `CharacterRenameResult` (`0x014B`) | A name that fails the client's own check is refused without sending |
| **`CharacterSelect`** (`0x07DD`) | `EnterWorld` (`0x00AD`), or `CharacterSelectFailed` (`0x0162`) | See [Entering the world](#entering-the-world) |

Each answer is taken only while its request is pending.

**The server can also send these on character select, unprompted:**

| Message | Opcode | Does |
|---|---|---|
| **`DeletedCharacterList`** | `0x0116` | The account's deleted characters |
| **`AccountEntitlements`** | `0x0968` | The account's entitlements, and how many of each it holds; the create screen offers an option that needs one only when the account holds it |
| **`AccountPremiumTier`** | `0x097F` | The account's premium tier |
| **`CreationLevelLimit`** | `0x0036` | A level that limits the creation options the client offers |
| **`SubscriptionState`** | `0x033D` | The account's subscription state |
| **`LoginQueueStatus`**, **`LoginQueueFinished`** | `0x0717`, `0x0715` | The login queue's progress and its end |
| **`RealmAnnouncement`** | `0x03E1` | A realm-wide announcement, taken on every screen |
| **`PtrCopyQueued`** | `0x06EA` | A copy of a character to the test realm was queued |

Character select reads the account's entitlements, premium tier and creation level limit from these three messages alone, so a server sends them before the first `CharacterList`.

While the client sits on character select or realm select, it sends `PregameKeepAlive` (`0x0241`) at most about once a minute.

### Realm select and transfers

1. From character select, the client asks for the realm list with `RealmListRequest` (`0x07A4`), and realm select takes over the connection. The server answers with `RealmList` (`0x0761`), which also carries the realm notices.
2. The player's choice goes back as `RealmChoice` (`0x07DF`).
   - **The current realm:** the client carries on in character select without waiting.
   - **Another realm:** the server answers with `RealmRedirect` (`0x07A1`): a session key and the realm's details. Which of its values names the world server to connect to isn't established yet.

**Transfers.** While the subscription hasn't expired, the client can ask which realms a character could move to with `TransferDestinationsRequest` (`0x03EE`). The answer is `TransferDestinationList` (`0x0862`), and a transfer's outcome comes back as `RealmTransferResult` (`0x0765`).

### Entering the world

**`EnterWorld` (`0x00AD`) answers a pending `CharacterSelect`.** The client shows the world's loading screen and loads the world, around a point the message gives. That point isn't the character's position, which arrives later in the world's own messages. The same message changes world from inside the game.

**Then the server puts the player into the world, and the client says when it's ready.** The loading screen stays up until the server's last message:

```mermaid
sequenceDiagram
    participant C as Client
    participant W as World server
    W->>C: EnterWorld 0x00AD
    Note over C: loading screen, loads the world
    W->>C: UnitCreate 0x0262, the player's unit
    W->>C: PlayerUnit 0x019B
    W->>C: UnitPathTypeChanged 0x08B8
    W->>C: WorldSettings 0x00F1
    W->>C: MovementControl 0x0636
    C->>W: MovementControlReceipt 0x0635
    C->>W: ZoneChange 0x063A
    W->>C: PathState 0x06BC
    W->>C: PlayerState 0x025E
    C->>W: WorldReady 0x00F2
    W->>C: WorldEntryComplete 0x0061
    Note over C: leaves the loading screen
```

1. The player's own unit arrives in a `UnitCreate` (`0x0262`), and `PlayerUnit` (`0x019B`) names it as the player: the unit the client moves. The client refuses `PlayerUnit` when no unit has its id, so the create comes first. It also refuses one whose unit has no base faction, but only after taking that unit as the player, and the refusal undoes nothing: the client keeps that player and refuses every later `PlayerUnit` while it has it. So the player's unit carries its base faction from the start. `UnitPathTypeChanged` (`0x08B8`) follows the player's own `UnitCreate` with its path type: it's the client's only store of a unit's path, which reads 2147483647 without it.
2. `WorldSettings` (`0x00F1`) can come any time after `EnterWorld`. It carries the world's difficulty and prime level for the interface, and the period of the client's movement timer.
3. `MovementControl` (`0x0636`) hands the client a unit to move. The client sends the message's ticket straight back in a `MovementControlReceipt` (`0x0635`), takes the unit over and starts sending its movement (`ClientMovement`, `0x0637`). On some takeovers of the player's own unit it also sends a `ZoneChange` (`0x063A`) at once: always the first, and typically one after a `MovementControlEnd`. A mark on the unit the client last moved decides it: a `MovementControlEnd` sets the mark, a new unit starts with it, and taking a unit over clears it.
4. `PathState` (`0x06BC`) sets the player's path: the active one, each path's XP and which paths are unlocked. `PlayerState` (`0x025E`) follows with the player's own values, kept apart from the unit: the amount of each currency, experience, item proficiencies, entitlements and the like. The client sends nothing back, and doesn't need it to finish entering the world.
5. Once the world is loaded, `PlayerUnit` has named the player and `WorldSettings` has arrived, the client sends `WorldReady` (`0x00F2`), once per world.
6. The server answers with `WorldEntryComplete` (`0x0061`). No other message lets the client leave the loading screen.

Until `PlayerUnit` arrives, the client ignores `MovementControl`, drops `PathState` and refuses `PlayerState`, keeping none of it, so those three always follow it.

**Reward properties come from the server alone.** The client never works out a player's reward properties itself: one it hasn't been sent in `RewardPropertiesChanged` (`0x092C`) reads as 0, or as 1.0 for a scalar.

**Moving.** The client stamps its movement with its own clock, never the server's. Each time its movement timer runs it checks the zone of the unit it moves, and sends a `ZoneChange` when that changes; the zone id is the same one `WorldReady` carries. A `MovementControlEnd` (`0x0639`) takes control back: the client sends no more movement until the next `MovementControl`, and drops what it gathered but hadn't sent. Other units' movement reaches it in `UnitMovement` (`0x0638`). What comes after, from the movement messages' fields to chatting, belongs to the areas the audit checks next; milestone one's list of messages is on the [Roadmap](Roadmap#milestone-one-exactly).

### Leaving

**Logging out.** The client asks to leave the world with `LogoutRequest` (`0x00BF`), the same request however the player chose to leave: whether it was logging out or exiting the game, the client keeps to itself. It can cancel the request with another while it's still counting down. The server's `LogoutCountdown` (`0x0092`) starts the countdown, and the client confirms a countdown at its deadline whether or not it asked for one. While a request is pending, the client sends `LogoutConfirm` (`0x00C0`) once: when the countdown ends, or at once when the player confirms. Seen with the real client against our own server: after the same exchange, the client goes back to character select when the player chose to log out, and closes when they chose to exit the game.

| Message | Opcode | Taken on | The client |
|---|---|---|---|
| **`Kicked`** | `0x036A` | Character select, realm select and in the world | Drops its connections and shows a message |
| **`WorldLogout`** | `0x0594` | In the world only; the pregame screens drop it | Ends the session: back to character select on the same connection, or a disconnect message, as the message says |

## Vocabulary

| Term | Means here |
|---|---|
| **Login connection** | The connection to the login server, after sign-on |
| **World connection** | A connection to a realm's world server |
| **Envelope** | The encrypted wrapper every message after the first greeting travels in |
| **Nested message** | One already-encoded message carried unencrypted inside an envelope; only character creation uses it |
| **The build's fixed key** | The key every login and new world connection starts under |
| **Session key** | The key the login server hands the client for the world connection, sent back in `WorldHello` |

## How sure this is

| Part | Basis |
|---|---|
| **Every message named here but those in the next row** | Verified to the `Fields` rung: two independent readings of the client agree on every stated fact, and the area was reviewed |
| **`CharacterList`, `CharacterSelectFailed`, `CharacterDeleteResult`, `DeletedCharacterList`, `SubscriptionState`, `LoginQueueStatus`, `RealmList`, `RealmRedirect`, `TransferDestinationsRequest`, `TransferDestinationList`, `RealmTransferResult`, `Kicked`, `WorldLogout`, `UnitCreate`, `PlayerState`, `WorldSettings`, `ClientMovement`, `UnitMovement`, `LogoutCountdown` and `RewardPropertiesChanged`** | Verified to `Purpose`: what each is for is settled, but not yet all of its fields. The server may send one once every member it sets is verified, and handle the client's `ClientMovement` once every member its handler reads is |
| **The order and the conditions on each step** | Established from the client, and seen with the real client against our own server from login through entering the world, moving and logging out |
| **Sign-on** | Our own server's, and a real client signs on through it; a text exchange, outside the audit |
| **The conversation from login to logging out** | Seen with the real client against our own server: logging in, character select and creation, entering the world, moving, logging out and exiting |

## Known edges

- Only what the message audit has verified is here; world messages join as their areas are checked.
- What each routing tag stands for isn't established yet.

## Where the code lives

| Piece | Path |
|---|---|
| The greeting and the client's envelopes | `Source/NexusTomorrow.Network/Message/Model/` |
| The login server's messages | `Source/NexusTomorrow.Network.Auth/Message/Model/` |
| Character select, realm select and `EnterWorld` | `Source/NexusTomorrow.Network.World/Message/Model/Pregame/` |
| The rest of world entry | `Source/NexusTomorrow.Network.World/Message/Model/WorldEntry/`, `Source/NexusTomorrow.Network.World/Message/Model/Entity/`, `Source/NexusTomorrow.Network.World/Message/Model/Movement/`, `Source/NexusTomorrow.Network.World/Message/Model/PlayerPath/` |
| The tagged wrapper | `Source/NexusTomorrow.Network.World/Message/Model/Connection/` |
| The sign-on exchange | `Source/NexusTomorrow.Network.Sts/`, `Source/NexusTomorrow.Gateway/Sts/` |
| SRP6 and RC4 | `Source/NexusTomorrow.Cryptography/` |
| Frames, envelopes and the packet cipher | `Source/NexusTomorrow.Transport/` |
| The check that holds each message to its rung | `Tests/NexusTomorrow.Network.Codec.Tests/Verification/` |
