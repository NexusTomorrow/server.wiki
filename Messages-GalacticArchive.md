![reference, committed](https://img.shields.io/badge/reference-committed-2ea44f) ![verified 2026-10-23](https://img.shields.io/badge/verified-2026--10--23-6e7781) [![dev 79db3c5](https://img.shields.io/badge/dev-79db3c5-6e7781)](https://github.com/NexusTomorrow/server/commit/79db3c5)

Every message in the GalacticArchive area: its opcode, direction, how far it is verified, and its fields.

This area groups messages by the client feature they belong to; a message may sit here provisionally until its reading confirms the area. None is verified to its purpose yet, so this page claims nothing about what they do.

> [!NOTE]
> Generated from the message declarations at dev `79db3c5` by `Tools/NexusTomorrow.ProtocolReference`. Don't edit it by hand: change the declaration's documentation and regenerate.

## Server to client

### `0x0102` Server0102

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0102` | server to client | unverified | | |

| Field | Bits | Encoding |
|---|---|---|
| (none) | 0 | |

### `0x0104` Server0104

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0104` | server to client | unverified | | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 14 | unsigned |
| `Unknown1` | 32 | unsigned |
| `Unknown2` | 32 | unsigned |

### `0x0187` Server0187

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0187` | server to client | unverified | | |

| Field | Bits | Encoding |
|---|---|---|
| (none) | 0 | |

## Client to server

### `0x0103` Client0103

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0103` | client to server | unverified | | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 14 | unsigned |

### `0x0105` Client0105

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0105` | client to server | unverified | | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 14 | unsigned |

## Where the code lives

| Piece | Path |
|---|---|
| Message declarations | `Source/NexusTomorrow.Network.World/Message/Model/GalacticArchive/` |
| This page's generator | `Tools/NexusTomorrow.ProtocolReference/` |
