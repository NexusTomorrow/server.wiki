![reference, committed](https://img.shields.io/badge/reference-committed-2ea44f) ![verified 2026-10-24](https://img.shields.io/badge/verified-2026--10--24-6e7781) [![dev 4211482](https://img.shields.io/badge/dev-4211482-6e7781)](https://github.com/NexusTomorrow/server/commit/4211482)

Every message in the Contract area: its opcode, direction, how far it is verified, and its fields.

This area groups messages by the client feature they belong to; a message may sit here provisionally until its reading confirms the area. None is verified to its purpose yet, so this page claims nothing about what they do.

> [!NOTE]
> Generated from the message declarations at dev `4211482` by `Tools/NexusTomorrow.ProtocolReference`. Don't edit it by hand: change the declaration's documentation and regenerate.

## Server to client

### `0x0252` Server0252

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x0252` | to client | unverified | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0[0]` | 32 | unsigned |
| `Unknown0[1]` | 32 | unsigned |
| `Unknown0[2]` | 32 | unsigned |

## Client to server

### `0x035D` Client035D

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x035D` | to server | unverified | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 15 | unsigned |
| `Unknown1` | 15 | unsigned |
| `Unknown2` | 1 | unsigned |

## Where the code lives

| Piece | Path |
|---|---|
| Message declarations | `Source/NexusTomorrow.Network.World/Message/Model/Contract/` |
| This page's generator | `Tools/NexusTomorrow.ProtocolReference/` |
