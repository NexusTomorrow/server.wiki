![reference, committed](https://img.shields.io/badge/reference-committed-2ea44f) ![verified 2026-10-23](https://img.shields.io/badge/verified-2026--10--23-6e7781) [![dev c0cf87f](https://img.shields.io/badge/dev-c0cf87f-6e7781)](https://github.com/NexusTomorrow/server/commit/c0cf87f)

Every message in the Progression area: its opcode, direction, how far it is verified, and its fields.

This area groups messages by the client feature they belong to; a message may sit here provisionally until its reading confirms the area. None is verified to its purpose yet, so this page claims nothing about what they do.

> [!NOTE]
> Generated from the message declarations at dev `c0cf87f` by `Tools/NexusTomorrow.ProtocolReference`. Don't edit it by hand: change the declaration's documentation and regenerate.

## Server to client

### `0x01A4` Server01A4

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x01A4` | server to client | unverified | | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned |
| `Unknown1` | 32 | unsigned |
| `Unknown2` | 32 | unsigned |
| `Unknown3` | 32 | unsigned |
| `Unknown4` | 32 | unsigned |

### `0x01AC` Server01AC

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x01AC` | server to client | unverified | | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned |
| `Unknown1` | 32 | unsigned |
| `Unknown2` | 32 | unsigned |
| `Unknown3` | 32 | unsigned |
| `Unknown4` | 32 | unsigned |

## Where the code lives

| Piece | Path |
|---|---|
| Message declarations | `Source/NexusTomorrow.Network.World/Message/Model/Progression/` |
| This page's generator | `Tools/NexusTomorrow.ProtocolReference/` |
