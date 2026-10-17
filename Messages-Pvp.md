![reference, committed](https://img.shields.io/badge/reference-committed-2ea44f) ![verified 2026-10-17](https://img.shields.io/badge/verified-2026--10--17-6e7781) [![bootstrap cb7a9f0](https://img.shields.io/badge/bootstrap-cb7a9f0-6e7781)](https://github.com/NexusTomorrow/server/commit/cb7a9f0)

Every message in the Pvp area: its opcode, direction, how far it is verified, and its fields.

This grouping comes from where the declarations sit today. It claims nothing about what these messages do, and it changes when the client's areas are settled.

> [!NOTE]
> Generated from the message declarations at bootstrap `cb7a9f0` by `Tools/NexusTomorrow.ProtocolReference`. Don't edit it by hand: change the declaration's documentation and regenerate.

## Server to client

### `0x00C1` Server00C1

| Opcode | Direction | Verified to |
|---|---|---|
| `0x00C1` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| (none) | 0 | |

### `0x00EB` Server00EB

| Opcode | Direction | Verified to |
|---|---|---|
| `0x00EB` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 5 | unsigned |

### `0x0114` Server0114

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0114` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| (none) | 0 | |

### `0x013D` Server013D

| Opcode | Direction | Verified to |
|---|---|---|
| `0x013D` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| (none) | 0 | |

### `0x013E` Server013E

| Opcode | Direction | Verified to |
|---|---|---|
| `0x013E` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned |

### `0x0893` Server0893

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0893` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned |
| `Unknown1` | 32 | unsigned |

### `0x0894` Server0894

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0894` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned |
| `Unknown1` | 32 | unsigned |
| `Unknown2` | 3 | unsigned |

### `0x0895` Server0895

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0895` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned |
| `Unknown1` | 32 | unsigned |

### `0x0896` Server0896

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0896` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned |
| `Unknown1` | 32 | unsigned |

### `0x08BD` Server08BD

| Opcode | Direction | Verified to |
|---|---|---|
| `0x08BD` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned |
| `Unknown1` | 3 | unsigned |

## Client to server

### `0x00E8` Client00E8

| Opcode | Direction | Verified to |
|---|---|---|
| `0x00E8` | client to server | unverified |

| Field | Bits | Encoding |
|---|---|---|
| (none) | 0 | |

### `0x00E9` Client00E9

| Opcode | Direction | Verified to |
|---|---|---|
| `0x00E9` | client to server | unverified |

| Field | Bits | Encoding |
|---|---|---|
| (none) | 0 | |

### `0x00EA` Client00EA

| Opcode | Direction | Verified to |
|---|---|---|
| `0x00EA` | client to server | unverified |

| Field | Bits | Encoding |
|---|---|---|
| (none) | 0 | |

### `0x00EC` Client00EC

| Opcode | Direction | Verified to |
|---|---|---|
| `0x00EC` | client to server | unverified |

| Field | Bits | Encoding |
|---|---|---|
| (none) | 0 | |

### `0x0170` Client0170

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0170` | client to server | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 1 | unsigned |

### `0x0173` Client0173

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0173` | client to server | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 1 | unsigned |

## Where the code lives

| Piece | Path |
|---|---|
| Message declarations | `Source/NexusTomorrow.Network.World/Message/Model/Pvp/` |
| This page's generator | `Tools/NexusTomorrow.ProtocolReference/` |
