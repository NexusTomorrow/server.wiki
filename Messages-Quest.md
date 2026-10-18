![reference, committed](https://img.shields.io/badge/reference-committed-2ea44f) ![verified 2026-10-18](https://img.shields.io/badge/verified-2026--10--18-6e7781) [![bootstrap 7c25b27](https://img.shields.io/badge/bootstrap-7c25b27-6e7781)](https://github.com/NexusTomorrow/server/commit/7c25b27)

Every message in the Quest area: its opcode, direction, how far it is verified, and its fields.

This area groups messages by the client feature they belong to; a message may sit here provisionally until its reading confirms the area. None is verified to its purpose yet, so this page claims nothing about what they do.

> [!NOTE]
> Generated from the message declarations at bootstrap `7c25b27` by `Tools/NexusTomorrow.ProtocolReference`. Don't edit it by hand: change the declaration's documentation and regenerate.

## Server to client

### `0x012C` Server012C

| Opcode | Direction | Verified to |
|---|---|---|
| `0x012C` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 15 | unsigned |
| `Unknown1` | 32 | unsigned |
| `Unknown2` | 17 | unsigned |

### `0x0176` Server0176

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0176` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 18 | unsigned |
| `Unknown1` | 3 | unsigned |
| `Unknown2` | 32 | unsigned |
| `Unknown3` | 1 | unsigned |

### `0x0359` Server0359

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0359` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 14 | unsigned |
| `Unknown1 count` | 32 | unsigned |
| `Unknown1` | | array, counted by `Unknown1 count` |
| `Unknown1[].Unknown0` | 32 | unsigned; selects `Unknown1[].Unknown1` |
| `Unknown1[].Unknown1` | | union, selected by `Unknown1[].Unknown0` |
| `Unknown1[].Unknown1(0)` | | when `Unknown1[].Unknown0` is 0 |
| `Unknown1[].Unknown1(0).Unknown0` | 32 | unsigned |
| `Unknown1[].Unknown1(1)` | | when `Unknown1[].Unknown0` is 1 |
| `Unknown1[].Unknown1(1).Unknown0` | varies | wide string |
| `Unknown1[].Unknown1(3)` | | when `Unknown1[].Unknown0` is 3 |
| `Unknown1[].Unknown1(3).Unknown0` | 1 | unsigned |
| `Unknown1[].Unknown1(4)` | | when `Unknown1[].Unknown0` is 4 |
| `Unknown1[].Unknown1(4).Unknown0` | 18 | unsigned |
| `Unknown1[].Unknown1(5)` | | when `Unknown1[].Unknown0` is 5 |
| `Unknown1[].Unknown1(5).Unknown0` | 15 | unsigned |

### `0x035F` Server035F

| Opcode | Direction | Verified to |
|---|---|---|
| `0x035F` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0 count` | 32 | unsigned |
| `Unknown0` | | array, counted by `Unknown0 count` |
| `Unknown0[].Unknown0` | 15 | unsigned |
| `Unknown0[].Unknown1` | 1 | unsigned |
| `Unknown1 count` | 32 | unsigned |
| `Unknown1` | | array, counted by `Unknown1 count` |
| `Unknown1[].Unknown0` | 15 | unsigned |
| `Unknown1[].Unknown1` | 4 | unsigned |
| `Unknown2 count` | 32 | unsigned |
| `Unknown2` | | array, counted by `Unknown2 count` |
| `Unknown2[].Unknown0` | 15 | unsigned |
| `Unknown2[].Unknown1` | 4 | unsigned |
| `Unknown2[].Unknown2` | 32 | unsigned |
| `Unknown2[].Unknown3` | 32 | unsigned |
| `Unknown2[].Unknown4` | 32 | unsigned; counts `Unknown2[].Unknown5`, `Unknown2[].Unknown7` |
| `Unknown2[].Unknown5` | | array, counted by `Unknown2[].Unknown4` |
| `Unknown2[].Unknown5[]` | 32 | unsigned |
| `Unknown2[].Unknown6` | 32 | unsigned |
| `Unknown2[].Unknown7` | | array, counted by `Unknown2[].Unknown4` |
| `Unknown2[].Unknown7[]` | 32 | unsigned |
| `Unknown3` | 64 | unsigned |

### `0x0362` Server0362

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0362` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 64 | unsigned |
| `Unknown1` | 4 | unsigned |

### `0x0363` Server0363

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0363` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned |
| `Unknown1` | 15 | unsigned |

## Client to server

### `0x035A` Client035A

| Opcode | Direction | Verified to |
|---|---|---|
| `0x035A` | client to server | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 15 | unsigned |

### `0x035E` Client035E

| Opcode | Direction | Verified to |
|---|---|---|
| `0x035E` | client to server | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 15 | unsigned |
| `Unknown1` | 1 | unsigned |

### `0x0364` Client0364

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0364` | client to server | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 15 | unsigned |
| `Unknown1` | 1 | unsigned |

### `0x0365` Client0365

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0365` | client to server | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 15 | unsigned |

### `0x045E` Client045E

| Opcode | Direction | Verified to |
|---|---|---|
| `0x045E` | client to server | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 15 | unsigned |
| `Unknown1` | 1 | unsigned |

### `0x045F` Client045F

| Opcode | Direction | Verified to |
|---|---|---|
| `0x045F` | client to server | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 15 | unsigned |

### `0x07A5` Client07A5

| Opcode | Direction | Verified to |
|---|---|---|
| `0x07A5` | client to server | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned |

## Where the code lives

| Piece | Path |
|---|---|
| Message declarations | `Source/NexusTomorrow.Network.World/Message/Model/Quest/` |
| This page's generator | `Tools/NexusTomorrow.ProtocolReference/` |
