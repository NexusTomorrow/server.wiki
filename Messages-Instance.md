![reference, committed](https://img.shields.io/badge/reference-committed-2ea44f) ![verified 2026-10-18](https://img.shields.io/badge/verified-2026--10--18-6e7781) [![bootstrap e8da4aa](https://img.shields.io/badge/bootstrap-e8da4aa-6e7781)](https://github.com/NexusTomorrow/server/commit/e8da4aa)

Every message in the Instance area: its opcode, direction, how far it is verified, and its fields.

This grouping comes from where the declarations sit today. It claims nothing about what these messages do, and it changes when the client's areas are settled.

> [!NOTE]
> Generated from the message declarations at bootstrap `e8da4aa` by `Tools/NexusTomorrow.ProtocolReference`. Don't edit it by hand: change the declaration's documentation and regenerate.

## Server to client

### `0x00D3` Server00D3

| Opcode | Direction | Verified to |
|---|---|---|
| `0x00D3` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned |

### `0x0154` Server0154

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0154` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned |

### `0x0155` Server0155

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0155` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 15 | unsigned |
| `Unknown1` | 1 | unsigned |

### `0x0158` Server0158

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0158` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned |

### `0x0164` Server0164

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0164` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned |
| `Unknown1` | 2 | unsigned |
| `Unknown2` | 11 | unsigned |
| `Unknown3` | 2 | unsigned |
| `Unknown4` | 8 | unsigned |
| `Unknown5` | 8 | unsigned |
| `Unknown6` | 8 | unsigned |
| `Unknown7` | 1 | unsigned |
| `Unknown8` | 8 | unsigned |
| `Unknown9` | 1 | unsigned |
| `Unknown10` | 1 | unsigned |

### `0x0555` Server0555

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0555` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 1 | unsigned |

### `0x071A` Server071A

| Opcode | Direction | Verified to |
|---|---|---|
| `0x071A` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0 count` | 32 | unsigned |
| `Unknown0` | | array, counted by `Unknown0 count` |
| `Unknown0[].Unknown0` | 64 | unsigned |
| `Unknown0[].Unknown1` | 15 | unsigned |
| `Unknown0[].Unknown2` | 64 | unsigned |
| `Unknown0[].Unknown3` | 32 | float |
| `Unknown0[].Unknown4` | 32 | unsigned |

## Client to server

### `0x00D2` Client00D2

| Opcode | Direction | Verified to |
|---|---|---|
| `0x00D2` | client to server | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned |

### `0x0153` Client0153

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0153` | client to server | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned |

### `0x0163` Client0163

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0163` | client to server | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned |
| `Unknown1` | 2 | unsigned |
| `Unknown2` | 8 | unsigned |
| `Unknown3` | 11 | unsigned |

### `0x057C` Client057C

| Opcode | Direction | Verified to |
|---|---|---|
| `0x057C` | client to server | unverified |

| Field | Bits | Encoding |
|---|---|---|
| (none) | 0 | |

### `0x0719` Client0719

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0719` | client to server | unverified |

| Field | Bits | Encoding |
|---|---|---|
| (none) | 0 | |

### `0x07B4` Client07B4

| Opcode | Direction | Verified to |
|---|---|---|
| `0x07B4` | client to server | unverified |

| Field | Bits | Encoding |
|---|---|---|
| (none) | 0 | |

## Where the code lives

| Piece | Path |
|---|---|
| Message declarations | `Source/NexusTomorrow.Network.World/Message/Model/Instance/` |
| This page's generator | `Tools/NexusTomorrow.ProtocolReference/` |
