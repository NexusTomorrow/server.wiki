![reference, committed](https://img.shields.io/badge/reference-committed-2ea44f) ![verified 2026-10-16](https://img.shields.io/badge/verified-2026--10--16-6e7781) [![bootstrap 58cb3ba](https://img.shields.io/badge/bootstrap-58cb3ba-6e7781)](https://github.com/NexusTomorrow/server/commit/58cb3ba)

Every message in the GalacticArchive area: its opcode, direction, how far it is verified, and its fields.

This grouping comes from where the declarations sit today. It claims nothing about what these messages do, and it changes when the client's areas are settled.

> [!NOTE]
> Generated from the message declarations at bootstrap `58cb3ba` by `Tools/NexusTomorrow.ProtocolReference`. Don't edit it by hand: change the declaration's documentation and regenerate.

## Server to client

### `0x0102` Server0102

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0102` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| (none) | 0 | |

### `0x0104` Server0104

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0104` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 14 | unsigned |
| `Unknown1` | 32 | unsigned |
| `Unknown2` | 32 | unsigned |

## Client to server

### `0x0103` Client0103

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0103` | client to server | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 14 | unsigned |

### `0x0105` Client0105

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0105` | client to server | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 14 | unsigned |

## Where the code lives

| Piece | Path |
|---|---|
| Message declarations | `Source/NexusTomorrow.Network.World/Message/Model/GalacticArchive/` |
| This page's generator | `Tools/NexusTomorrow.ProtocolReference/` |
