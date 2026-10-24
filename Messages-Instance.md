![reference, committed](https://img.shields.io/badge/reference-committed-2ea44f) ![verified 2026-10-23](https://img.shields.io/badge/verified-2026--10--23-6e7781) [![dev 4933089](https://img.shields.io/badge/dev-4933089-6e7781)](https://github.com/NexusTomorrow/server/commit/4933089)

Every message in the Instance area: its opcode, direction, how far it is verified, and its fields.

This area groups messages by the client feature they belong to; a message may sit here provisionally until its reading confirms the area. None is verified to its purpose yet, so this page claims nothing about what they do.

> [!NOTE]
> Generated from the message declarations at dev `4933089` by `Tools/NexusTomorrow.ProtocolReference`. Don't edit it by hand: change the declaration's documentation and regenerate.

## Server to client

### `0x00D3` Server00D3

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x00D3` | to client | unverified | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned |

### `0x0154` Server0154

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x0154` | to client | unverified | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned |

### `0x0155` Server0155

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x0155` | to client | unverified | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 15 | unsigned |
| `Unknown1` | 1 | unsigned |

### `0x0158` Server0158

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x0158` | to client | unverified | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned |

### `0x0164` Server0164

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x0164` | to client | unverified | |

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

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x0555` | to client | unverified | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 1 | unsigned |

## Client to server

### `0x00D2` Client00D2

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x00D2` | to server | unverified | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned |

### `0x0153` Client0153

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x0153` | to server | unverified | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned |

### `0x0163` Client0163

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x0163` | to server | unverified | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned |
| `Unknown1` | 2 | unsigned |
| `Unknown2` | 8 | unsigned |
| `Unknown3` | 11 | unsigned |

### `0x057C` Client057C

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x057C` | to server | unverified | |

| Field | Bits | Encoding |
|---|---|---|
| (none) | 0 | |

### `0x0719` Client0719

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x0719` | to server | unverified | |

| Field | Bits | Encoding |
|---|---|---|
| (none) | 0 | |

### `0x07B4` Client07B4

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x07B4` | to server | unverified | |

| Field | Bits | Encoding |
|---|---|---|
| (none) | 0 | |

## Where the code lives

| Piece | Path |
|---|---|
| Message declarations | `Source/NexusTomorrow.Network.World/Message/Model/Instance/` |
| This page's generator | `Tools/NexusTomorrow.ProtocolReference/` |
