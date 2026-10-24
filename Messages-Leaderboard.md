![reference, committed](https://img.shields.io/badge/reference-committed-2ea44f) ![verified 2026-10-23](https://img.shields.io/badge/verified-2026--10--23-6e7781) [![dev c0cf87f](https://img.shields.io/badge/dev-c0cf87f-6e7781)](https://github.com/NexusTomorrow/server/commit/c0cf87f)

Every message in the Leaderboard area: its opcode, direction, how far it is verified, and its fields.

This area groups messages by the client feature they belong to; a message may sit here provisionally until its reading confirms the area. None is verified to its purpose yet, so this page claims nothing about what they do.

> [!NOTE]
> Generated from the message declarations at dev `c0cf87f` by `Tools/NexusTomorrow.ProtocolReference`. Don't edit it by hand: change the declaration's documentation and regenerate.

## Server to client

### `0x0579` Server0579

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0579` | server to client | unverified | | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 4 | unsigned |
| `Unknown1` | 32 | unsigned |
| `Unknown2` | 32 | unsigned |
| `Unknown3` | 64 | unsigned |
| `Unknown4 count` | 32 | unsigned |
| `Unknown4` | | array, counted by `Unknown4 count` |
| `Unknown4[].Unknown0` | 64 | unsigned |
| `Unknown4[].Unknown1` | 5 | unsigned |
| `Unknown4[].Unknown2` | 32 | unsigned |
| `Unknown4[].Unknown3` | 32 | unsigned |
| `Unknown4[].Unknown4` | 32 | unsigned |
| `Unknown4[].Unknown5` | 32 | unsigned |
| `Unknown4[].Unknown6` | 32 | unsigned |
| `Unknown4[].Unknown7` | 32 | unsigned |
| `Unknown4[].Unknown8` | varies | wide string |
| `Unknown4[].Unknown9 count` | 32 | unsigned |
| `Unknown4[].Unknown9` | | array, counted by `Unknown4[].Unknown9 count` |
| `Unknown4[].Unknown9[].Unknown0` | varies | wide string |
| `Unknown4[].Unknown9[].Unknown1` | 5 | unsigned |

### `0x057A` Server057A

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x057A` | server to client | unverified | | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 4 | unsigned |
| `Unknown1` | 64 | unsigned |
| `Unknown2 count` | 32 | unsigned |
| `Unknown2` | | array, counted by `Unknown2 count` |
| `Unknown2[].Unknown0` | 64 | unsigned |
| `Unknown2[].Unknown1` | 5 | unsigned |
| `Unknown2[].Unknown2` | 32 | unsigned |
| `Unknown2[].Unknown3` | 32 | unsigned |
| `Unknown2[].Unknown4` | 32 | unsigned |
| `Unknown2[].Unknown5` | varies | wide string |
| `Unknown2[].Unknown6 count` | 32 | unsigned |
| `Unknown2[].Unknown6` | | array, counted by `Unknown2[].Unknown6 count` |
| `Unknown2[].Unknown6[].Unknown0` | varies | wide string |
| `Unknown2[].Unknown6[].Unknown1` | 5 | unsigned |

## Client to server

### `0x0799` Client0799

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0799` | client to server | unverified | | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 4 | unsigned |

### `0x079A` Client079A

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x079A` | client to server | unverified | | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 4 | unsigned |
| `Unknown1` | 32 | unsigned |
| `Unknown2` | 32 | unsigned |

## Where the code lives

| Piece | Path |
|---|---|
| Message declarations | `Source/NexusTomorrow.Network.World/Message/Model/Leaderboard/` |
| This page's generator | `Tools/NexusTomorrow.ProtocolReference/` |
