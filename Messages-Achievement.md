![reference, committed](https://img.shields.io/badge/reference-committed-2ea44f) ![verified 2026-10-17](https://img.shields.io/badge/verified-2026--10--17-6e7781) [![bootstrap 7e90db0](https://img.shields.io/badge/bootstrap-7e90db0-6e7781)](https://github.com/NexusTomorrow/server/commit/7e90db0)

Every message in the Achievement area: its opcode, direction, how far it is verified, and its fields.

This grouping comes from where the declarations sit today. It claims nothing about what these messages do, and it changes when the client's areas are settled.

> [!NOTE]
> Generated from the message declarations at bootstrap `7e90db0` by `Tools/NexusTomorrow.ProtocolReference`. Don't edit it by hand: change the declaration's documentation and regenerate.

## Server to client

### `0x00AE` Server00AE

| Opcode | Direction | Verified to |
|---|---|---|
| `0x00AE` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0 count` | 32 | unsigned |
| `Unknown0` | | array, counted by `Unknown0 count` |
| `Unknown0[].Unknown0` | 15 | unsigned |
| `Unknown0[].Unknown1` | 32 | unsigned |
| `Unknown0[].Unknown2` | 32 | unsigned |
| `Unknown0[].Unknown3` | 64 | unsigned |

### `0x00AF` Server00AF

| Opcode | Direction | Verified to |
|---|---|---|
| `0x00AF` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 1 | unsigned |
| `Unknown1 count` | 32 | unsigned |
| `Unknown1` | | array, counted by `Unknown1 count` |
| `Unknown1[].Unknown0` | 15 | unsigned |
| `Unknown1[].Unknown1` | 32 | unsigned |
| `Unknown1[].Unknown2` | 32 | unsigned |
| `Unknown1[].Unknown3` | 64 | unsigned |

### `0x075F` Server075F

| Opcode | Direction | Verified to |
|---|---|---|
| `0x075F` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 15 | unsigned |
| `Unknown1` | 1 | unsigned |
| `Unknown2` | varies | wide string |

## Client to server

### `0x0823` Client0823

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0823` | client to server | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned |
| `Unknown1` | varies | byte block, 32-bit length |

## Where the code lives

| Piece | Path |
|---|---|
| Message declarations | `Source/NexusTomorrow.Network.World/Message/Model/Achievement/` |
| This page's generator | `Tools/NexusTomorrow.ProtocolReference/` |
