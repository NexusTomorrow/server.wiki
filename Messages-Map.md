![reference, committed](https://img.shields.io/badge/reference-committed-2ea44f) ![verified 2026-10-17](https://img.shields.io/badge/verified-2026--10--17-6e7781) [![bootstrap 1b7e100](https://img.shields.io/badge/bootstrap-1b7e100-6e7781)](https://github.com/NexusTomorrow/server/commit/1b7e100)

Every message in the Map area: its opcode, direction, how far it is verified, and its fields.

This grouping comes from where the declarations sit today. It claims nothing about what these messages do, and it changes when the client's areas are settled.

> [!NOTE]
> Generated from the message declarations at bootstrap `1b7e100` by `Tools/NexusTomorrow.ProtocolReference`. Don't edit it by hand: change the declaration's documentation and regenerate.

## Server to client

### `0x01B4` Server01B4

| Opcode | Direction | Verified to |
|---|---|---|
| `0x01B4` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned |
| `Unknown1` | varies | byte block, 32-bit length |

### `0x0737` Server0737

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0737` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | | the fields below |
| `Unknown0.Unknown0` | 14 | unsigned |
| `Unknown0.Unknown1` | 1 | unsigned |

### `0x0758` Server0758

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0758` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 14 | unsigned |
| `Unknown1 count` | 32 | unsigned |
| `Unknown1` | | array, counted by `Unknown1 count` |
| `Unknown1[].Unknown0` | 14 | unsigned |
| `Unknown1[].Unknown1` | 1 | unsigned |

### `0x07E4` Server07E4

| Opcode | Direction | Verified to |
|---|---|---|
| `0x07E4` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| (none) | 0 | |

### `0x07E5` Server07E5

| Opcode | Direction | Verified to |
|---|---|---|
| `0x07E5` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0.X` | 32 | float |
| `Unknown0.Y` | 32 | float |
| `Unknown0.Z` | 32 | float |
| `Unknown1` | 32 | float |

### `0x0965` Server0965

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0965` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 14 | unsigned |
| `Unknown1` | 21 | unsigned |
| `Unknown2` | 32 | unsigned |
| `Unknown3` | 1 | unsigned |

## Client to server

### `0x0754` Client0754

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0754` | client to server | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 14 | unsigned |

## Where the code lives

| Piece | Path |
|---|---|
| Message declarations | `Source/NexusTomorrow.Network.World/Message/Model/Map/` |
| This page's generator | `Tools/NexusTomorrow.ProtocolReference/` |
