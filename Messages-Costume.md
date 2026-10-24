![reference, committed](https://img.shields.io/badge/reference-committed-2ea44f) ![verified 2026-10-23](https://img.shields.io/badge/verified-2026--10--23-6e7781) [![dev c9e4f31](https://img.shields.io/badge/dev-c9e4f31-6e7781)](https://github.com/NexusTomorrow/server/commit/c9e4f31)

Every message in the Costume area: its opcode, direction, how far it is verified, and its fields.

This area groups messages by the client feature they belong to; a message may sit here provisionally until its reading confirms the area. None is verified to its purpose yet, so this page claims nothing about what they do.

> [!NOTE]
> Generated from the message declarations at dev `c9e4f31` by `Tools/NexusTomorrow.ProtocolReference`. Don't edit it by hand: change the declaration's documentation and regenerate.

## Server to client

### `0x00D8` Server00D8

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x00D8` | server to client | unverified | | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | | the fields below |
| `Unknown0.Unknown0` | 32 | unsigned |
| `Unknown0.Unknown1` | 32 | unsigned |
| `Unknown0.Unknown2` | 2 | unsigned |
| `Unknown0.Unknown3[0]` | 32 | unsigned |
| `Unknown0.Unknown3[1]` | 32 | unsigned |
| `Unknown0.Unknown3[2]` | 32 | unsigned |
| `Unknown0.Unknown3[3]` | 32 | unsigned |
| `Unknown0.Unknown3[4]` | 32 | unsigned |
| `Unknown0.Unknown3[5]` | 32 | unsigned |
| `Unknown0.Unknown3[6]` | 32 | unsigned |
| `Unknown0.Unknown4[0]` | 32 | unsigned |
| `Unknown0.Unknown4[1]` | 32 | unsigned |
| `Unknown0.Unknown4[2]` | 32 | unsigned |
| `Unknown0.Unknown4[3]` | 32 | unsigned |
| `Unknown0.Unknown4[4]` | 32 | unsigned |
| `Unknown0.Unknown4[5]` | 32 | unsigned |
| `Unknown0.Unknown4[6]` | 32 | unsigned |

### `0x00D9` Server00D9

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x00D9` | server to client | unverified | | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0 count` | 32 | unsigned |
| `Unknown0` | | array, counted by `Unknown0 count` |
| `Unknown0[].Unknown0` | 32 | unsigned |
| `Unknown0[].Unknown1` | 32 | unsigned |
| `Unknown0[].Unknown2` | 2 | unsigned |
| `Unknown0[].Unknown3[0]` | 32 | unsigned |
| `Unknown0[].Unknown3[1]` | 32 | unsigned |
| `Unknown0[].Unknown3[2]` | 32 | unsigned |
| `Unknown0[].Unknown3[3]` | 32 | unsigned |
| `Unknown0[].Unknown3[4]` | 32 | unsigned |
| `Unknown0[].Unknown3[5]` | 32 | unsigned |
| `Unknown0[].Unknown3[6]` | 32 | unsigned |
| `Unknown0[].Unknown4[0]` | 32 | unsigned |
| `Unknown0[].Unknown4[1]` | 32 | unsigned |
| `Unknown0[].Unknown4[2]` | 32 | unsigned |
| `Unknown0[].Unknown4[3]` | 32 | unsigned |
| `Unknown0[].Unknown4[4]` | 32 | unsigned |
| `Unknown0[].Unknown4[5]` | 32 | unsigned |
| `Unknown0[].Unknown4[6]` | 32 | unsigned |

### `0x0145` Server0145

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0145` | server to client | unverified | | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 3 | unsigned |

### `0x0257` Server0257

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0257` | server to client | unverified | | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned |
| `Unknown1` | 2 | unsigned |
| `Unknown2` | 4 | unsigned |

### `0x0258` Server0258

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0258` | server to client | unverified | | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned |
| `Unknown1 count` | 32 | unsigned |
| `Unknown1` | | array, counted by `Unknown1 count` |
| `Unknown1[]` | 32 | unsigned |

### `0x0259` Server0259

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0259` | server to client | unverified | | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 18 | unsigned |
| `Unknown1` | 32 | unsigned |

### `0x025A` Server025A

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x025A` | server to client | unverified | | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0 count` | 32 | unsigned |
| `Unknown0` | | array, counted by `Unknown0 count` |
| `Unknown0[]` | 32 | unsigned |

## Client to server

### `0x0144` Client0144

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0144` | client to server | unverified | | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 5 | unsigned |
| `Unknown1` | 2 | unsigned |
| `Unknown2` | 32 | unsigned; counts `Unknown3`, `Unknown4` |
| `Unknown3` | | array, counted by `Unknown2` |
| `Unknown3[]` | 32 | unsigned |
| `Unknown4` | | array, counted by `Unknown2` |
| `Unknown4[]` | 32 | unsigned |
| `Unknown5` | 32 | unsigned; counts `Unknown6` |
| `Unknown6` | | array, counted by `Unknown5` |
| `Unknown6[]` | 32 | float |
| `Unknown7` | 1 | unsigned |

### `0x0255` Client0255

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0255` | client to server | unverified | | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | signed |
| `Unknown1` | 2 | unsigned |
| `Unknown2` | 64 | unsigned |
| `Unknown3[0]` | | the fields below |
| `Unknown3[0].Unknown0` | 18 | unsigned |
| `Unknown3[0].Unknown1[0]` | 32 | unsigned |
| `Unknown3[0].Unknown1[1]` | 32 | unsigned |
| `Unknown3[0].Unknown1[2]` | 32 | unsigned |
| `Unknown3[1]` | | the fields below |
| `Unknown3[1].Unknown0` | 18 | unsigned |
| `Unknown3[1].Unknown1[0]` | 32 | unsigned |
| `Unknown3[1].Unknown1[1]` | 32 | unsigned |
| `Unknown3[1].Unknown1[2]` | 32 | unsigned |
| `Unknown3[2]` | | the fields below |
| `Unknown3[2].Unknown0` | 18 | unsigned |
| `Unknown3[2].Unknown1[0]` | 32 | unsigned |
| `Unknown3[2].Unknown1[1]` | 32 | unsigned |
| `Unknown3[2].Unknown1[2]` | 32 | unsigned |
| `Unknown3[3]` | | the fields below |
| `Unknown3[3].Unknown0` | 18 | unsigned |
| `Unknown3[3].Unknown1[0]` | 32 | unsigned |
| `Unknown3[3].Unknown1[1]` | 32 | unsigned |
| `Unknown3[3].Unknown1[2]` | 32 | unsigned |
| `Unknown3[4]` | | the fields below |
| `Unknown3[4].Unknown0` | 18 | unsigned |
| `Unknown3[4].Unknown1[0]` | 32 | unsigned |
| `Unknown3[4].Unknown1[1]` | 32 | unsigned |
| `Unknown3[4].Unknown1[2]` | 32 | unsigned |
| `Unknown3[5]` | | the fields below |
| `Unknown3[5].Unknown0` | 18 | unsigned |
| `Unknown3[5].Unknown1[0]` | 32 | unsigned |
| `Unknown3[5].Unknown1[1]` | 32 | unsigned |
| `Unknown3[5].Unknown1[2]` | 32 | unsigned |
| `Unknown3[6]` | | the fields below |
| `Unknown3[6].Unknown0` | 18 | unsigned |
| `Unknown3[6].Unknown1[0]` | 32 | unsigned |
| `Unknown3[6].Unknown1[1]` | 32 | unsigned |
| `Unknown3[6].Unknown1[2]` | 32 | unsigned |
| `Unknown4` | 32 | unsigned |
| `Unknown5` | 1 | unsigned |

### `0x0256` Client0256

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0256` | client to server | unverified | | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned |

### `0x038B` Client038B

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x038B` | client to server | unverified | | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 18 | unsigned |

### `0x090F` Client090F

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x090F` | client to server | unverified | | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | | the fields below |
| `Unknown0.Location` | 9 | unsigned |
| `Unknown0.Slot` | 32 | unsigned |

## Where the code lives

| Piece | Path |
|---|---|
| Message declarations | `Source/NexusTomorrow.Network.World/Message/Model/Costume/` |
| This page's generator | `Tools/NexusTomorrow.ProtocolReference/` |
