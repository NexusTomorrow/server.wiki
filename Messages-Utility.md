![reference, committed](https://img.shields.io/badge/reference-committed-2ea44f) ![verified 2026-10-24](https://img.shields.io/badge/verified-2026--10--24-6e7781) [![dev 41dbd56](https://img.shields.io/badge/dev-41dbd56-6e7781)](https://github.com/NexusTomorrow/server/commit/41dbd56)

Every message in the Utility area: its opcode, direction, how far it is verified, and its fields.

> [!NOTE]
> Generated from the message declarations at dev `41dbd56` by `Tools/NexusTomorrow.ProtocolReference`. Don't edit it by hand: change the declaration's documentation and regenerate.

## Server to client

### `0x0694` PlayedTime

Answers `PlayedTimeRequest` with the character's creation time and played times. The client turns the four values into lines of text and raises PlayedTime with them for its add-ons, and the chat log shows the lines.

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x0694` | to client | fields | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `CreationTime` | 64 | unsigned | When the character was created, as a UTC file time: 100-nanosecond intervals since 1601-01-01, the value `FromFileTimeUtc` reads. The client shows it as a date in the player's local time. |
| `TimePlayedSession` | 32 | unsigned | The time played this session, in seconds. The client shows it in hours, minutes and seconds. |
| `TimePlayedTotal` | 32 | unsigned | The character's total time played, in seconds. The client shows it in days, hours, minutes and seconds. |
| `TimePlayedLevel` | 32 | unsigned | The time played at the character's current level, in seconds. The client shows it in days, hours, minutes and seconds. |

### `0x071C` RandomRollResult

A random roll's result, which the client writes as a line of the chat log. The client shows a roll only by a roller it can name: the player, or a member of the player's group.

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x071C` | to client | purpose | |

| Field | Bits | Encoding |
|---|---|---|
| `CharacterId` | | the fields below |
| `CharacterId.RealmId` | 14 | unsigned |
| `CharacterId.Id` | 64 | unsigned |
| `Unknown1` | 32 | unsigned |
| `Unknown2` | 32 | unsigned |
| `Unknown3` | 32 | unsigned |

## Client to server

### `0x03E0` ServerCommand

A command for the server, typed in the chat input after /c or /cc. The client sends the text as typed, with no check of its own, so whatever the server does with it is the server's to gate.

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x03E0` | to server | fields | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `Text` | varies | wide string | The text that follows the chat command, without the command itself. |

### `0x0693` PlayedTimeRequest

Asks for the character's played time. The client sends it, empty, when the player types the /played chat command, and shows the answer, `PlayedTime`, in the chat log.

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x0693` | to server | fields | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| (none) | 0 | | |

### `0x071B` RandomRollRequest

Asks for a random roll in a range, when the player types the /roll or /random chat command. The client sends the range only, and sends nothing unless `Minimum` is at most `Maximum` and `Maximum` is at most 1,000,000. The server draws the roll and answers with `RandomRollResult`.

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x071B` | to server | fields | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `Unknown0` | | the fields below | The client gives this value no meaning. It always sends realm 0 and id 0. |
| `Unknown0.RealmId` | 14 | unsigned | The realm the id belongs to. |
| `Unknown0.Id` | 64 | unsigned | The id within its realm. What it identifies, a character or a residence, depends on the member that holds it. |
| `Minimum` | 32 | unsigned | The low end of the range: the first number when the player types two, and 1 when the player types one. |
| `Maximum` | 32 | unsigned | The high end of the range: the second number when the player types two, and the one number when the player types one. |
| `Unknown3` | 32 | unsigned | The client gives this value no meaning. It always sends 0. |

## Where the code lives

| Piece | Path |
|---|---|
| Message declarations | `Source/NexusTomorrow.Network.World/Message/Model/Utility/` |
| This page's generator | `Tools/NexusTomorrow.ProtocolReference/` |
