![reference, committed](https://img.shields.io/badge/reference-committed-2ea44f) ![verified 2026-10-24](https://img.shields.io/badge/verified-2026--10--24-6e7781) [![dev 5cbd245](https://img.shields.io/badge/dev-5cbd245-6e7781)](https://github.com/NexusTomorrow/server/commit/5cbd245)

Every message in the Option area: its opcode, direction, how far it is verified, and its fields.

This area groups messages by the client feature they belong to; a message may sit here provisionally until its reading confirms the area. None is verified to its purpose yet, so this page claims nothing about what they do.

> [!NOTE]
> Generated from the message declarations at dev `5cbd245` by `Tools/NexusTomorrow.ProtocolReference`. Don't edit it by hand: change the declaration's documentation and regenerate.

## Client to server

### `0x00D5` Client00D5

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x00D5` | to server | unverified | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 4 | unsigned |
| `Unknown1` | 1 | unsigned |
| `Unknown2` | 14 | unsigned |

### `0x012B` Client012B

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x012B` | to server | unverified | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned |
| `Unknown1` | 32 | unsigned |

### `0x0248` Client0248

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x0248` | to server | unverified | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 1 | unsigned |
| `Unknown1` | 31 | unsigned |

### `0x0249` Client0249

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x0249` | to server | unverified | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned |

### `0x0570` Client0570

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x0570` | to server | unverified | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 64 | unsigned |

### `0x0571` Client0571

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x0571` | to server | unverified | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned |

## Both ways

### `0x056F` Message056F

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x056F` | both ways | unverified | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0 count` | 32 | unsigned |
| `Unknown0` | | array, counted by `Unknown0 count` |
| `Unknown0[].Unknown0` | 14 | unsigned |
| `Unknown0[].Unknown1` | 32 | unsigned |
| `Unknown0[].Unknown2` | 32 | unsigned |
| `Unknown0[].Unknown3` | 32 | unsigned |
| `Unknown0[].Unknown4` | 32 | unsigned |
| `Unknown0[].Unknown5` | 32 | unsigned |
| `Unknown0[].Unknown6` | 32 | unsigned |
| `Unknown0[].Unknown7` | 32 | unsigned |
| `Unknown0[].Unknown8` | 32 | unsigned |
| `Unknown0[].Unknown9` | 32 | unsigned |
| `Unknown0[].Unknown10` | 32 | unsigned |
| `Unknown0[].Unknown11` | 32 | unsigned |
| `Unknown0[].Unknown12` | 32 | unsigned |
| `Unknown1` | 64 | unsigned |

## Where the code lives

| Piece | Path |
|---|---|
| Message declarations | `Source/NexusTomorrow.Network.World/Message/Model/Option/` |
| This page's generator | `Tools/NexusTomorrow.ProtocolReference/` |
