![reference, committed](https://img.shields.io/badge/reference-committed-2ea44f) ![verified 2026-10-16](https://img.shields.io/badge/verified-2026--10--16-6e7781) [![bootstrap 58cb3ba](https://img.shields.io/badge/bootstrap-58cb3ba-6e7781)](https://github.com/NexusTomorrow/server/commit/58cb3ba)

Every message in the Info area: its opcode, direction, how far it is verified, and its fields.

This grouping comes from where the declarations sit today. It claims nothing about what these messages do, and it changes when the client's areas are settled.

> [!NOTE]
> Generated from the message declarations at bootstrap `58cb3ba` by `Tools/NexusTomorrow.ProtocolReference`. Don't edit it by hand: change the declaration's documentation and regenerate.

## Server to client

### `0x0106` Server0106

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0106` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 8 | unsigned |

### `0x0366` Server0366

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0366` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 3 | unsigned |
| `Unknown1` | 32 | unsigned |
| `Unknown2` | 1 | unsigned |

### `0x04DA` Server04DA

| Opcode | Direction | Verified to |
|---|---|---|
| `0x04DA` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 1 | unsigned |
| `Unknown1` | 2 | unsigned |
| `Unknown2` | 64 | unsigned |
| `Unknown3` | 32 | unsigned |
| `Unknown4` | 32 | unsigned |

### `0x0598` Server0598

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0598` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | | the fields below |
| `Unknown0.Unknown0` | 3 | unsigned |
| `Unknown0.Unknown1` | | the fields below |
| `Unknown0.Unknown1.Unknown0` | 14 | unsigned |
| `Unknown0.Unknown1.Unknown1` | 64 | unsigned |
| `Unknown0.Unknown2` | varies | terminated wide string |
| `Unknown0.Unknown3` | 14 | unsigned |

### `0x0599` Server0599

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0599` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | | the fields below |
| `Unknown0.Unknown0` | 3 | unsigned |
| `Unknown0.Unknown1` | | the fields below |
| `Unknown0.Unknown1.Unknown0` | 14 | unsigned |
| `Unknown0.Unknown1.Unknown1` | 64 | unsigned |
| `Unknown0.Unknown2` | varies | terminated wide string |
| `Unknown0.Unknown3` | 14 | unsigned |
| `Unknown1` | 1 | unsigned |
| `Unknown2` | 3 | unsigned |
| `Unknown3` | 8 | unsigned |
| `Unknown4` | 6 | unsigned |
| `Unknown5` | 32 | unsigned |
| `Unknown6` | 1 | unsigned |
| `Unknown7` | 32 | float |

### `0x059D` Server059D

| Opcode | Direction | Verified to |
|---|---|---|
| `0x059D` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 14 | unsigned |
| `Unknown1` | varies | wide string |

### `0x0642` Server0642

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0642` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 17 | unsigned |
| `Unknown1` | 9 | unsigned |
| `Unknown2` | 21 | unsigned |

### `0x0845` Server0845

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0845` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned |
| `Unknown1` | 32 | unsigned |
| `Unknown2` | 32 | unsigned |

## Client to server

### `0x0597` Client0597

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0597` | client to server | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 4 | unsigned |
| `Unknown1` | | the fields below |
| `Unknown1.Unknown0` | 14 | unsigned |
| `Unknown1.Unknown1` | 64 | unsigned |

### `0x059C` Client059C

| Opcode | Direction | Verified to |
|---|---|---|
| `0x059C` | client to server | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 14 | unsigned |

## Where the code lives

| Piece | Path |
|---|---|
| Message declarations | `Source/NexusTomorrow.Network.World/Message/Model/Info/` |
| This page's generator | `Tools/NexusTomorrow.ProtocolReference/` |
