![reference, committed](https://img.shields.io/badge/reference-committed-2ea44f) ![verified 2026-10-16](https://img.shields.io/badge/verified-2026--10--16-6e7781) [![bootstrap 58cb3ba](https://img.shields.io/badge/bootstrap-58cb3ba-6e7781)](https://github.com/NexusTomorrow/server/commit/58cb3ba)

Every message in the GenericUnlock area: its opcode, direction, how far it is verified, and its fields.

This grouping comes from where the declarations sit today. It claims nothing about what these messages do, and it changes when the client's areas are settled.

> [!NOTE]
> Generated from the message declarations at bootstrap `58cb3ba` by `Tools/NexusTomorrow.ProtocolReference`. Don't edit it by hand: change the declaration's documentation and regenerate.

## Server to client

### `0x0932` Server0932

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0932` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned |
| `Unknown1` | 32 | unsigned |

### `0x0939` Server0939

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0939` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned |
| `Unknown1` | 14 | unsigned |
| `Unknown2` | 18 | unsigned |
| `Unknown3` | varies | wide string |

### `0x093D` Server093D

| Opcode | Direction | Verified to |
|---|---|---|
| `0x093D` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned |
| `Unknown1` | 5 | unsigned |
| `Unknown2` | 32 | unsigned |
| `Unknown3` | 32 | unsigned |

### `0x093E` Server093E

| Opcode | Direction | Verified to |
|---|---|---|
| `0x093E` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned |
| `Unknown1` | 32 | unsigned |
| `Unknown2` | 64 | unsigned |

### `0x093F` Server093F

| Opcode | Direction | Verified to |
|---|---|---|
| `0x093F` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned |
| `Unknown1` | 32 | unsigned |

### `0x0940` Server0940

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0940` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned |
| `Unknown1` | 32 | unsigned |

### `0x097A` Server097A

| Opcode | Direction | Verified to |
|---|---|---|
| `0x097A` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0 count` | 32 | unsigned |
| `Unknown0` | | array, counted by `Unknown0 count` |
| `Unknown0[].Unknown0` | 64 | unsigned |
| `Unknown0[].Unknown1` | 14 | unsigned |
| `Unknown0[].Unknown2` | 7 | unsigned |

### `0x0980` Server0980

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0980` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned |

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

### `0x0985` Server0985

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0985` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 3 | unsigned |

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

### `0x07B6` Client07B6

| Opcode | Direction | Verified to |
|---|---|---|
| `0x07B6` | client to server | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned |
| `Unknown1` | 32 | unsigned |
| `Unknown2` | 32 | unsigned |
| `Unknown3` | 32 | unsigned |
| `Unknown4 count` | 32 | unsigned |
| `Unknown4` | | array, counted by `Unknown4 count` |
| `Unknown4[].Unknown0` | 4 | unsigned |
| `Unknown4[].Unknown1` | 1 | unsigned |
| `Unknown4[].Unknown2` | 8 | unsigned |
| `Unknown4[].Unknown3` | varies | wide string |

### `0x0942` Client0942

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0942` | client to server | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 2 | unsigned |

## Where the code lives

| Piece | Path |
|---|---|
| Message declarations | `Source/NexusTomorrow.Network.World/Message/Model/GenericUnlock/` |
| This page's generator | `Tools/NexusTomorrow.ProtocolReference/` |
