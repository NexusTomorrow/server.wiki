![reference, committed](https://img.shields.io/badge/reference-committed-2ea44f) ![verified 2026-10-17](https://img.shields.io/badge/verified-2026--10--17-6e7781) [![bootstrap ee2b70d](https://img.shields.io/badge/bootstrap-ee2b70d-6e7781)](https://github.com/NexusTomorrow/server/commit/ee2b70d)

Every message in the Entity area: its opcode, direction, how far it is verified, and its fields.

This grouping comes from where the declarations sit today. It claims nothing about what these messages do, and it changes when the client's areas are settled.

> [!NOTE]
> Generated from the message declarations at bootstrap `ee2b70d` by `Tools/NexusTomorrow.ProtocolReference`. Don't edit it by hand: change the declaration's documentation and regenerate.

## Server to client

### `0x00C4` Server00C4

| Opcode | Direction | Verified to |
|---|---|---|
| `0x00C4` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 8 | unsigned |

### `0x087F` Server087F

| Opcode | Direction | Verified to |
|---|---|---|
| `0x087F` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned |
| `Unknown1` | 5 | unsigned |
| `Unknown2` | 32 | unsigned |

### `0x0880` Server0880

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0880` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned |
| `Unknown1` | 5 | unsigned |
| `Unknown2` | 32 | unsigned |
| `Unknown3` | 32 | unsigned |
| `Unknown4` | 1 | unsigned |

### `0x0881` Server0881

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0881` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned |

## Client to server

### `0x00C3` Client00C3

| Opcode | Direction | Verified to |
|---|---|---|
| `0x00C3` | client to server | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 8 | unsigned |
| `Unknown1` | 8 | unsigned |

### `0x015C` Client015C

| Opcode | Direction | Verified to |
|---|---|---|
| `0x015C` | client to server | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 3 | unsigned |

## Where the code lives

| Piece | Path |
|---|---|
| Message declarations | `Source/NexusTomorrow.Network.World/Message/Model/Entity/` |
| This page's generator | `Tools/NexusTomorrow.ProtocolReference/` |
