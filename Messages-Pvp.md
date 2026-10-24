![reference, committed](https://img.shields.io/badge/reference-committed-2ea44f) ![verified 2026-10-23](https://img.shields.io/badge/verified-2026--10--23-6e7781) [![dev b0e85ca](https://img.shields.io/badge/dev-b0e85ca-6e7781)](https://github.com/NexusTomorrow/server/commit/b0e85ca)

Every message in the Pvp area: its opcode, direction, how far it is verified, and its fields.

This area groups messages by the client feature they belong to; a message may sit here provisionally until its reading confirms the area. None is verified to its purpose yet, so this page claims nothing about what they do.

> [!NOTE]
> Generated from the message declarations at dev `b0e85ca` by `Tools/NexusTomorrow.ProtocolReference`. Don't edit it by hand: change the declaration's documentation and regenerate.

## Server to client

### `0x00C1` Server00C1

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x00C1` | server to client | unverified | | |

| Field | Bits | Encoding |
|---|---|---|
| (none) | 0 | |

### `0x00EB` Server00EB

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x00EB` | server to client | unverified | | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 5 | unsigned |

### `0x0114` Server0114

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0114` | server to client | unverified | | |

| Field | Bits | Encoding |
|---|---|---|
| (none) | 0 | |

### `0x013C` Server013C

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x013C` | server to client | unverified | | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0 count` | 32 | unsigned |
| `Unknown0` | | array, counted by `Unknown0 count` |
| `Unknown0[].Unknown0` | 8 | unsigned |
| `Unknown0[].Unknown1` | 3 | unsigned |
| `Unknown0[].Unknown2` | 32 | unsigned |
| `Unknown0[].Unknown3` | 32 | unsigned |
| `Unknown0[].Unknown4` | 32 | unsigned |
| `Unknown0[].Unknown5` | 32 | unsigned |

### `0x013D` Server013D

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x013D` | server to client | unverified | | |

| Field | Bits | Encoding |
|---|---|---|
| (none) | 0 | |

### `0x013E` Server013E

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x013E` | server to client | unverified | | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned |

### `0x0140` Server0140

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0140` | server to client | unverified | | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0 count` | 32 | unsigned |
| `Unknown0` | | array, counted by `Unknown0 count` |
| `Unknown0[].Unknown0` | 8 | unsigned |
| `Unknown0[].Unknown1` | 3 | unsigned |
| `Unknown0[].Unknown2` | 32 | unsigned |
| `Unknown0[].Unknown3` | 32 | unsigned |
| `Unknown0[].Unknown4` | 32 | unsigned |
| `Unknown0[].Unknown5` | 32 | unsigned |

### `0x05E5` Server05E5

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x05E5` | server to client | unverified | | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned |
| `Unknown1` | 32 | unsigned |

### `0x05E8` Server05E8

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x05E8` | server to client | unverified | | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 2 | unsigned |
| `Unknown1` | | the fields below |
| `Unknown1.Unknown0` | 3 | unsigned |
| `Unknown1.Unknown1` | 32 | unsigned |

### `0x05E9` Server05E9

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x05E9` | server to client | unverified | | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 2 | unsigned |
| `Unknown1` | 3 | unsigned |
| `Unknown2` | 32 | unsigned |
| `Unknown3` | 32 | unsigned |

### `0x05EA` Server05EA

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x05EA` | server to client | unverified | | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 3 | unsigned |
| `Unknown1` | 32 | unsigned |

### `0x05ED` Server05ED

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x05ED` | server to client | unverified | | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned |
| `Unknown1` | 32 | unsigned |
| `Unknown2` | 32 | unsigned |
| `Unknown3` | 32 | unsigned |
| `Unknown4` | 3 | unsigned |

### `0x05EE` Server05EE

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x05EE` | server to client | unverified | | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | varies | wide string |
| `Unknown1` | varies | wide string |
| `Unknown2` | 32 | unsigned |
| `Unknown3` | 32 | unsigned |

### `0x0893` Server0893

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0893` | server to client | unverified | | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned |
| `Unknown1` | 32 | unsigned |

### `0x0894` Server0894

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0894` | server to client | unverified | | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned |
| `Unknown1` | 32 | unsigned |
| `Unknown2` | 3 | unsigned |

### `0x0895` Server0895

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0895` | server to client | unverified | | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned |
| `Unknown1` | 32 | unsigned |

### `0x0896` Server0896

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0896` | server to client | unverified | | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned |
| `Unknown1` | 32 | unsigned |

### `0x08BD` Server08BD

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x08BD` | server to client | unverified | | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned |
| `Unknown1` | 3 | unsigned |

## Client to server

### `0x00E8` Client00E8

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x00E8` | client to server | unverified | | |

| Field | Bits | Encoding |
|---|---|---|
| (none) | 0 | |

### `0x00E9` Client00E9

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x00E9` | client to server | unverified | | |

| Field | Bits | Encoding |
|---|---|---|
| (none) | 0 | |

### `0x00EA` Client00EA

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x00EA` | client to server | unverified | | |

| Field | Bits | Encoding |
|---|---|---|
| (none) | 0 | |

### `0x00EC` Client00EC

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x00EC` | client to server | unverified | | |

| Field | Bits | Encoding |
|---|---|---|
| (none) | 0 | |

### `0x0170` Client0170

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0170` | client to server | unverified | | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 1 | unsigned |

### `0x0173` Client0173

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0173` | client to server | unverified | | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 1 | unsigned |

## Where the code lives

| Piece | Path |
|---|---|
| Message declarations | `Source/NexusTomorrow.Network.World/Message/Model/Pvp/` |
| This page's generator | `Tools/NexusTomorrow.ProtocolReference/` |
