![reference, committed](https://img.shields.io/badge/reference-committed-2ea44f) ![verified 2026-10-18](https://img.shields.io/badge/verified-2026--10--18-6e7781) [![bootstrap efc697d](https://img.shields.io/badge/bootstrap-efc697d-6e7781)](https://github.com/NexusTomorrow/server/commit/efc697d)

Every message in the Friendship area: its opcode, direction, how far it is verified, and its fields.

This area groups messages by the client feature they belong to; a message may sit here provisionally until its reading confirms the area. None is verified to its purpose yet, so this page claims nothing about what they do.

> [!NOTE]
> Generated from the message declarations at bootstrap `efc697d` by `Tools/NexusTomorrow.ProtocolReference`. Don't edit it by hand: change the declaration's documentation and regenerate.

## Server to client

### `0x0399` Server0399

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0399` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned |
| `Unknown1` | 3 | unsigned |
| `Unknown2 count` | 32 | unsigned |
| `Unknown2` | | array, counted by `Unknown2 count` |
| `Unknown2[].Unknown0` | varies | wide string |
| `Unknown2[].Unknown1` | | the fields below |
| `Unknown2[].Unknown1.Unknown0` | 14 | unsigned |
| `Unknown2[].Unknown1.Unknown1` | 64 | unsigned |
| `Unknown2[].Unknown2` | 8 | unsigned |
| `Unknown2[].Unknown3` | 6 | unsigned |
| `Unknown2[].Unknown4` | 8 | unsigned |
| `Unknown2[].Unknown5` | 6 | unsigned |
| `Unknown2[].Unknown6` | 8 | unsigned |
| `Unknown2[].Unknown7` | 24 | unsigned |
| `Unknown2[].Unknown8` | 32 | unsigned |
| `Unknown2[].Unknown9` | 15 | unsigned |
| `Unknown2[].Unknown10` | 14 | unsigned |

### `0x039A` Server039A

| Opcode | Direction | Verified to |
|---|---|---|
| `0x039A` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned |
| `Unknown1` | | the fields below |
| `Unknown1.Unknown0` | 14 | unsigned |
| `Unknown1.Unknown1` | 64 | unsigned |

### `0x039C` Server039C

| Opcode | Direction | Verified to |
|---|---|---|
| `0x039C` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned |
| `Unknown1` | varies | wide string |

### `0x039F` Server039F

| Opcode | Direction | Verified to |
|---|---|---|
| `0x039F` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned |
| `Unknown1 count` | 32 | unsigned |
| `Unknown1` | | array, counted by `Unknown1 count` |
| `Unknown1[].Unknown0` | 64 | unsigned |
| `Unknown1[].Unknown1` | 2 | unsigned |
| `Unknown1[].Unknown2` | varies | wide string |
| `Unknown1[].Unknown3` | varies | wide string |
| `Unknown1[].Unknown4` | 32 | float |
| `Unknown1[].Unknown5` | 32 | unsigned |

### `0x03A0` Server03A0

| Opcode | Direction | Verified to |
|---|---|---|
| `0x03A0` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned |
| `Unknown1` | 64 | unsigned |

### `0x03A3` Server03A3

| Opcode | Direction | Verified to |
|---|---|---|
| `0x03A3` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0 count` | 32 | unsigned |
| `Unknown0` | | array, counted by `Unknown0 count` |
| `Unknown0[].Unknown0` | 32 | unsigned |
| `Unknown0[].Unknown1` | 64 | unsigned |
| `Unknown0[].Unknown2` | varies | wide string |
| `Unknown0[].Unknown3` | 32 | float |
| `Unknown0[].Unknown4` | varies | wide string |
| `Unknown0[].Unknown5` | varies | wide string |
| `Unknown0[].Unknown6` | 3 | unsigned |
| `Unknown0[].Unknown7 count` | 32 | unsigned |
| `Unknown0[].Unknown7` | | array, counted by `Unknown0[].Unknown7 count` |
| `Unknown0[].Unknown7[].Unknown0` | varies | wide string |
| `Unknown0[].Unknown7[].Unknown1` | | the fields below |
| `Unknown0[].Unknown7[].Unknown1.Unknown0` | 14 | unsigned |
| `Unknown0[].Unknown7[].Unknown1.Unknown1` | 64 | unsigned |
| `Unknown0[].Unknown7[].Unknown2` | 8 | unsigned |
| `Unknown0[].Unknown7[].Unknown3` | 6 | unsigned |
| `Unknown0[].Unknown7[].Unknown4` | 8 | unsigned |
| `Unknown0[].Unknown7[].Unknown5` | 6 | unsigned |
| `Unknown0[].Unknown7[].Unknown6` | 8 | unsigned |
| `Unknown0[].Unknown7[].Unknown7` | 24 | unsigned |
| `Unknown0[].Unknown7[].Unknown8` | 32 | unsigned |
| `Unknown0[].Unknown7[].Unknown9` | 15 | unsigned |
| `Unknown0[].Unknown7[].Unknown10` | 14 | unsigned |

### `0x03A4` Server03A4

| Opcode | Direction | Verified to |
|---|---|---|
| `0x03A4` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0 count` | 16 | unsigned |
| `Unknown0` | | array, counted by `Unknown0 count` |
| `Unknown0[].Unknown0` | 64 | unsigned |
| `Unknown0[].Unknown1` | | the fields below |
| `Unknown0[].Unknown1.Unknown0` | 14 | unsigned |
| `Unknown0[].Unknown1.Unknown1` | 64 | unsigned |
| `Unknown0[].Unknown2` | 15 | unsigned |

### `0x03A5` Server03A5

| Opcode | Direction | Verified to |
|---|---|---|
| `0x03A5` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned |

### `0x03A6` Server03A6

| Opcode | Direction | Verified to |
|---|---|---|
| `0x03A6` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | varies | wide string |
| `Unknown1` | varies | wide string |
| `Unknown2` | 3 | unsigned |
| `Unknown3` | 1 | unsigned |

### `0x03AA` Server03AA

| Opcode | Direction | Verified to |
|---|---|---|
| `0x03AA` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned |
| `Unknown1` | 3 | unsigned |

### `0x03AD` Server03AD

| Opcode | Direction | Verified to |
|---|---|---|
| `0x03AD` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned |
| `Unknown1` | varies | wide string |

### `0x03AE` Server03AE

| Opcode | Direction | Verified to |
|---|---|---|
| `0x03AE` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 64 | unsigned |
| `Unknown1` | varies | wide string |

### `0x03B0` Server03B0

| Opcode | Direction | Verified to |
|---|---|---|
| `0x03B0` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 64 | unsigned |

### `0x03B1` Server03B1

| Opcode | Direction | Verified to |
|---|---|---|
| `0x03B1` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned |
| `Unknown1` | 32 | float |

### `0x03B2` Server03B2

| Opcode | Direction | Verified to |
|---|---|---|
| `0x03B2` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned |
| `Unknown1` | | the fields below |
| `Unknown1.Unknown0` | 14 | unsigned |
| `Unknown1.Unknown1` | 64 | unsigned |
| `Unknown2` | 8 | unsigned |

### `0x03B5` Server03B5

| Opcode | Direction | Verified to |
|---|---|---|
| `0x03B5` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | | the fields below |
| `Unknown0.Unknown0` | 64 | unsigned |
| `Unknown0.Unknown1` | | the fields below |
| `Unknown0.Unknown1.Unknown0` | 14 | unsigned |
| `Unknown0.Unknown1.Unknown1` | 64 | unsigned |
| `Unknown0.Unknown2` | varies | wide string |
| `Unknown0.Unknown3` | 4 | unsigned |

### `0x03BA` Server03BA

| Opcode | Direction | Verified to |
|---|---|---|
| `0x03BA` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0 count` | 16 | unsigned |
| `Unknown0` | | array, counted by `Unknown0 count` |
| `Unknown0[].Unknown0` | 64 | unsigned |
| `Unknown0[].Unknown1` | | the fields below |
| `Unknown0[].Unknown1.Unknown0` | 14 | unsigned |
| `Unknown0[].Unknown1.Unknown1` | 64 | unsigned |
| `Unknown0[].Unknown2` | 3 | unsigned |
| `Unknown0[].Unknown3` | 32 | float |
| `Unknown0[].Unknown4` | varies | wide string |
| `Unknown0[].Unknown5` | varies | wide string |
| `Unknown0[].Unknown6` | 8 | unsigned |
| `Unknown0[].Unknown7` | 6 | unsigned |
| `Unknown0[].Unknown8` | 3 | unsigned |
| `Unknown0[].Unknown9` | 8 | unsigned |

### `0x03BB` Server03BB

| Opcode | Direction | Verified to |
|---|---|---|
| `0x03BB` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 64 | unsigned |

### `0x03BE` Server03BE

| Opcode | Direction | Verified to |
|---|---|---|
| `0x03BE` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0 count` | 16 | unsigned |
| `Unknown0` | | array, counted by `Unknown0 count` |
| `Unknown0[].Unknown0` | 64 | unsigned |
| `Unknown0[].Unknown1` | | the fields below |
| `Unknown0[].Unknown1.Unknown0` | 14 | unsigned |
| `Unknown0[].Unknown1.Unknown1` | 64 | unsigned |
| `Unknown0[].Unknown2` | varies | wide string |
| `Unknown0[].Unknown3` | 4 | unsigned |

### `0x03C0` Server03C0

| Opcode | Direction | Verified to |
|---|---|---|
| `0x03C0` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 8 | unsigned; counts `Unknown1`, `Unknown2` |
| `Unknown1` | | array, counted by `Unknown0` |
| `Unknown1[]` | 64 | unsigned |
| `Unknown2` | | array, counted by `Unknown0` |
| `Unknown2[]` | 32 | unsigned |

### `0x03C3` Server03C3

| Opcode | Direction | Verified to |
|---|---|---|
| `0x03C3` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 64 | unsigned |

### `0x03C4` Server03C4

| Opcode | Direction | Verified to |
|---|---|---|
| `0x03C4` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | varies | wide string |
| `Unknown1` | 6 | unsigned |

### `0x03C6` Server03C6

| Opcode | Direction | Verified to |
|---|---|---|
| `0x03C6` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | | the fields below |
| `Unknown0.Unknown0` | 14 | unsigned |
| `Unknown0.Unknown1` | 64 | unsigned |
| `Unknown1` | 32 | unsigned |

### `0x03C9` Server03C9

| Opcode | Direction | Verified to |
|---|---|---|
| `0x03C9` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 64 | unsigned |
| `Unknown1` | varies | wide string |

### `0x03CA` Server03CA

| Opcode | Direction | Verified to |
|---|---|---|
| `0x03CA` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | | the fields below |
| `Unknown0.Unknown0` | 14 | unsigned |
| `Unknown0.Unknown1` | 64 | unsigned |
| `Unknown1` | 32 | float |

### `0x03CB` Server03CB

| Opcode | Direction | Verified to |
|---|---|---|
| `0x03CB` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 64 | unsigned |
| `Unknown1` | 4 | unsigned |

### `0x0431` Server0431

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0431` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 64 | unsigned |
| `Unknown1 count` | 32 | unsigned |
| `Unknown1` | | array, counted by `Unknown1 count` |
| `Unknown1[].Unknown0` | 32 | unsigned |
| `Unknown1[].Unknown1` | 32 | unsigned |

## Client to server

### `0x00B8` Client00B8

| Opcode | Direction | Verified to |
|---|---|---|
| `0x00B8` | client to server | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 1 | unsigned |

### `0x0397` Client0397

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0397` | client to server | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | varies | wide string |
| `Unknown1` | varies | wide string |

### `0x0398` Client0398

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0398` | client to server | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | | the fields below |
| `Unknown0.Unknown0` | 14 | unsigned |
| `Unknown0.Unknown1` | 64 | unsigned |
| `Unknown1` | varies | wide string |

### `0x039B` Client039B

| Opcode | Direction | Verified to |
|---|---|---|
| `0x039B` | client to server | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | varies | wide string |

### `0x039D` Client039D

| Opcode | Direction | Verified to |
|---|---|---|
| `0x039D` | client to server | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 64 | unsigned |
| `Unknown1` | 32 | unsigned |
| `Unknown2` | varies | wide string |

### `0x039E` Client039E

| Opcode | Direction | Verified to |
|---|---|---|
| `0x039E` | client to server | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 1 | unsigned |

### `0x03A1` Client03A1

| Opcode | Direction | Verified to |
|---|---|---|
| `0x03A1` | client to server | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 64 | unsigned |
| `Unknown1` | 1 | unsigned |

### `0x03A2` Client03A2

| Opcode | Direction | Verified to |
|---|---|---|
| `0x03A2` | client to server | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 64 | unsigned |

### `0x03A7` Client03A7

| Opcode | Direction | Verified to |
|---|---|---|
| `0x03A7` | client to server | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 3 | unsigned |

### `0x03AC` Client03AC

| Opcode | Direction | Verified to |
|---|---|---|
| `0x03AC` | client to server | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | varies | wide string |

### `0x03AF` Client03AF

| Opcode | Direction | Verified to |
|---|---|---|
| `0x03AF` | client to server | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 64 | unsigned |

### `0x03B3` Client03B3

| Opcode | Direction | Verified to |
|---|---|---|
| `0x03B3` | client to server | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | | the fields below |
| `Unknown0.Unknown0` | 14 | unsigned |
| `Unknown0.Unknown1` | 64 | unsigned |
| `Unknown1` | 4 | unsigned |
| `Unknown2` | varies | wide string |

### `0x03B4` Client03B4

| Opcode | Direction | Verified to |
|---|---|---|
| `0x03B4` | client to server | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | varies | wide string |
| `Unknown1` | varies | wide string |
| `Unknown2` | 4 | unsigned |
| `Unknown3` | varies | wide string |

### `0x03B7` Client03B7

| Opcode | Direction | Verified to |
|---|---|---|
| `0x03B7` | client to server | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | varies | wide string |
| `Unknown1` | varies | wide string |

### `0x03BC` Client03BC

| Opcode | Direction | Verified to |
|---|---|---|
| `0x03BC` | client to server | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 64 | unsigned |
| `Unknown1` | 3 | unsigned |

### `0x03BD` Client03BD

| Opcode | Direction | Verified to |
|---|---|---|
| `0x03BD` | client to server | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0 count` | 8 | unsigned |
| `Unknown0` | | array, counted by `Unknown0 count` |
| `Unknown0[]` | 64 | unsigned |

### `0x03BF` Client03BF

| Opcode | Direction | Verified to |
|---|---|---|
| `0x03BF` | client to server | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0 count` | 8 | unsigned |
| `Unknown0` | | array, counted by `Unknown0 count` |
| `Unknown0[].Unknown0` | 14 | unsigned |
| `Unknown0[].Unknown1` | 64 | unsigned |
| `Unknown1 count` | 8 | unsigned |
| `Unknown1` | | array, counted by `Unknown1 count` |
| `Unknown1[]` | 64 | unsigned |

### `0x03C1` Client03C1

| Opcode | Direction | Verified to |
|---|---|---|
| `0x03C1` | client to server | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | | the fields below |
| `Unknown0.Unknown0` | 14 | unsigned |
| `Unknown0.Unknown1` | 64 | unsigned |
| `Unknown1` | 4 | unsigned |

### `0x03C2` Client03C2

| Opcode | Direction | Verified to |
|---|---|---|
| `0x03C2` | client to server | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | varies | wide string |
| `Unknown1` | varies | wide string |
| `Unknown2` | 4 | unsigned |

### `0x03C7` Client03C7

| Opcode | Direction | Verified to |
|---|---|---|
| `0x03C7` | client to server | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | | the fields below |
| `Unknown0.Unknown0` | 14 | unsigned |
| `Unknown0.Unknown1` | 64 | unsigned |
| `Unknown1` | varies | wide string |

### `0x03C8` Client03C8

| Opcode | Direction | Verified to |
|---|---|---|
| `0x03C8` | client to server | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | varies | wide string |
| `Unknown1` | varies | wide string |
| `Unknown2` | varies | wide string |

## Where the code lives

| Piece | Path |
|---|---|
| Message declarations | `Source/NexusTomorrow.Network.World/Message/Model/Friendship/` |
| This page's generator | `Tools/NexusTomorrow.ProtocolReference/` |
