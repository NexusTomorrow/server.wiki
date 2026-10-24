![reference, committed](https://img.shields.io/badge/reference-committed-2ea44f) ![verified 2026-10-23](https://img.shields.io/badge/verified-2026--10--23-6e7781) [![dev b0e85ca](https://img.shields.io/badge/dev-b0e85ca-6e7781)](https://github.com/NexusTomorrow/server/commit/b0e85ca)

Every message in the Loot area: its opcode, direction, how far it is verified, and its fields.

This area groups messages by the client feature they belong to; a message may sit here provisionally until its reading confirms the area. None is verified to its purpose yet, so this page claims nothing about what they do.

> [!NOTE]
> Generated from the message declarations at dev `b0e85ca` by `Tools/NexusTomorrow.ProtocolReference`. Don't edit it by hand: change the declaration's documentation and regenerate.

## Server to client

### `0x00DD` Server00DD

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x00DD` | server to client | unverified | | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 4 | unsigned |
| `Unknown1` | 64 | unsigned |
| `Unknown2` | 64 | unsigned |

### `0x011C` Server011C

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x011C` | server to client | unverified | | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned |
| `Unknown1` | 32 | unsigned |

### `0x0199` Server0199

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0199` | server to client | unverified | | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 14 | unsigned |
| `Unknown1` | 16 | unsigned |

### `0x04FE` Server04FE

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x04FE` | server to client | unverified | | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned; counts `Unknown1`, `Unknown2` |
| `Unknown1` | | array, counted by `Unknown0` |
| `Unknown1[]` | 32 | unsigned |
| `Unknown2` | | array, counted by `Unknown0` |
| `Unknown2[]` | 32 | unsigned |

### `0x07F2` Server07F2

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x07F2` | server to client | unverified | | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned |
| `Unknown1` | 32 | unsigned |
| `Unknown2` | 1 | unsigned |
| `Unknown3 count` | 32 | unsigned |
| `Unknown3` | | array, counted by `Unknown3 count` |
| `Unknown3[].Unknown0` | 32 | unsigned |
| `Unknown3[].Unknown1` | 32 | unsigned |
| `Unknown3[].Unknown2` | 32 | unsigned |
| `Unknown3[].Unknown3` | 32 | unsigned |
| `Unknown3[].Unknown4` | 1 | unsigned |
| `Unknown3[].Unknown5` | 1 | unsigned |
| `Unknown3[].Unknown6` | 1 | unsigned |
| `Unknown3[].Unknown7` | 1 | unsigned |
| `Unknown3[].Unknown8` | 32 | unsigned |
| `Unknown3[].Unknown9` | 64 | unsigned |
| `Unknown3[].Unknown10` | 32 | unsigned |
| `Unknown3[].Unknown11` | 32 | unsigned |
| `Unknown3[].Unknown12 count` | 32 | unsigned |
| `Unknown3[].Unknown12` | | array, counted by `Unknown3[].Unknown12 count` |
| `Unknown3[].Unknown12[].RealmId` | 14 | unsigned |
| `Unknown3[].Unknown12[].Id` | 64 | unsigned |

### `0x089F` Server089F

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x089F` | server to client | unverified | | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned |

### `0x08A1` Server08A1

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x08A1` | server to client | unverified | | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned |

### `0x08A2` Server08A2

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x08A2` | server to client | unverified | | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned |
| `Unknown1` | | the fields below |
| `Unknown1.RealmId` | 14 | unsigned |
| `Unknown1.Id` | 64 | unsigned |
| `Unknown2` | 18 | unsigned |
| `Unknown3` | 32 | unsigned |

### `0x08A3` Server08A3

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x08A3` | server to client | unverified | | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned |
| `Unknown1` | | the fields below |
| `Unknown1.Unknown0` | | the fields below |
| `Unknown1.Unknown0.RealmId` | 14 | unsigned |
| `Unknown1.Unknown0.Id` | 64 | unsigned |
| `Unknown1.Unknown1` | 32 | unsigned |
| `Unknown2` | 18 | unsigned |
| `Unknown3 count` | 32 | unsigned |
| `Unknown3` | | array, counted by `Unknown3 count` |
| `Unknown3[].Unknown0` | | the fields below |
| `Unknown3[].Unknown0.RealmId` | 14 | unsigned |
| `Unknown3[].Unknown0.Id` | 64 | unsigned |
| `Unknown3[].Unknown1` | 32 | unsigned |

### `0x08A6` Server08A6

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x08A6` | server to client | unverified | | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned |
| `Unknown1` | 32 | unsigned |
| `Unknown2` | 32 | unsigned |
| `Unknown3` | 32 | unsigned |
| `Unknown4` | 32 | unsigned |
| `Unknown5` | 64 | unsigned |
| `Unknown6` | 32 | unsigned |
| `Unknown7` | 32 | unsigned |

### `0x0967` Server0967

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0967` | server to client | unverified | | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | | the fields below |
| `Unknown0.CurrencyType` | 5 | unsigned |
| `Unknown0.Amount` | 64 | unsigned |
| `Unknown1` | 64 | unsigned |
| `Unknown2` | 64 | unsigned |
| `Unknown3` | 64 | unsigned |

## Client to server

### `0x00B5` Client00B5

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x00B5` | client to server | unverified | | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned |
| `Unknown1` | 32 | unsigned |
| `Unknown2` | | the fields below |
| `Unknown2.RealmId` | 14 | unsigned |
| `Unknown2.Id` | 64 | unsigned |

### `0x014F` Client014F

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x014F` | client to server | unverified | | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned |
| `Unknown1` | 32 | unsigned |
| `Unknown2` | 1 | unsigned |

### `0x015D` Client015D

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x015D` | client to server | unverified | | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned |
| `Unknown1` | 32 | unsigned |
| `Unknown2` | 2 | unsigned |

### `0x01AD` Client01AD

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x01AD` | client to server | unverified | | |

| Field | Bits | Encoding |
|---|---|---|
| (none) | 0 | |

## Where the code lives

| Piece | Path |
|---|---|
| Message declarations | `Source/NexusTomorrow.Network.World/Message/Model/Loot/` |
| This page's generator | `Tools/NexusTomorrow.ProtocolReference/` |
