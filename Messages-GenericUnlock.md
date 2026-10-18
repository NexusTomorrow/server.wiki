![reference, committed](https://img.shields.io/badge/reference-committed-2ea44f) ![verified 2026-10-18](https://img.shields.io/badge/verified-2026--10--18-6e7781) [![bootstrap 029ceb6](https://img.shields.io/badge/bootstrap-029ceb6-6e7781)](https://github.com/NexusTomorrow/server/commit/029ceb6)

Every message in the GenericUnlock area: its opcode, direction, how far it is verified, and its fields.

This grouping comes from where the declarations sit today. It claims nothing about what these messages do, and it changes when the client's areas are settled.

> [!NOTE]
> Generated from the message declarations at bootstrap `029ceb6` by `Tools/NexusTomorrow.ProtocolReference`. Don't edit it by hand: change the declaration's documentation and regenerate.

## Server to client

### `0x0129` Server0129

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0129` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 18 | unsigned |

### `0x0189` Server0189

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0189` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned |
| `Unknown1` | 14 | unsigned |

### `0x018A` Server018A

| Opcode | Direction | Verified to |
|---|---|---|
| `0x018A` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 14 | unsigned |
| `Unknown1` | 1 | unsigned |
| `Unknown2` | 1 | unsigned |

### `0x018B` Server018B

| Opcode | Direction | Verified to |
|---|---|---|
| `0x018B` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0 count` | 32 | unsigned |
| `Unknown0` | | array, counted by `Unknown0 count` |
| `Unknown0[].Unknown0` | 14 | unsigned |
| `Unknown0[].Unknown1` | 1 | unsigned |
| `Unknown0[].Unknown2` | 1 | unsigned |
| `Unknown0[].Unknown3` | 32 | unsigned |

### `0x0981` Server0981

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0981` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0 count` | 32 | unsigned |
| `Unknown0` | | array, counted by `Unknown0 count` |
| `Unknown0[]` | 32 | unsigned |

### `0x0982` Server0982

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0982` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 14 | unsigned |

### `0x0983` Server0983

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0983` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0 count` | 32 | unsigned |
| `Unknown0` | | array, counted by `Unknown0 count` |
| `Unknown0[]` | 32 | unsigned |

### `0x0984` Server0984

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0984` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0 count` | 32 | unsigned |
| `Unknown0` | | array, counted by `Unknown0 count` |
| `Unknown0[]` | 32 | unsigned |

## Client to server

### `0x0400` Client0400

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0400` | client to server | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | | the fields below |
| `Unknown0.Unknown0` | 9 | unsigned |
| `Unknown0.Unknown1` | 32 | unsigned |

### `0x078E` Client078E

| Opcode | Direction | Verified to |
|---|---|---|
| `0x078E` | client to server | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 14 | unsigned |

## Where the code lives

| Piece | Path |
|---|---|
| Message declarations | `Source/NexusTomorrow.Network.World/Message/Model/GenericUnlock/` |
| This page's generator | `Tools/NexusTomorrow.ProtocolReference/` |
