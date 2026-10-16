![reference, committed](https://img.shields.io/badge/reference-committed-2ea44f) ![verified 2026-10-16](https://img.shields.io/badge/verified-2026--10--16-6e7781) [![bootstrap f1e5c15](https://img.shields.io/badge/bootstrap-f1e5c15-6e7781)](https://github.com/NexusTomorrow/server/commit/f1e5c15)

Every message in the Leaderboard area: its opcode, direction, how far it is verified, and its fields.

This grouping comes from where the declarations sit today. It claims nothing about what these messages do, and it changes when the client's areas are settled.

> [!NOTE]
> Generated from the message declarations at bootstrap `f1e5c15` by `Tools/NexusTomorrow.ProtocolReference`. Don't edit it by hand: change the declaration's documentation and regenerate.

## Server to client

### `0x0579` Server0579

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0579` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 4 | unsigned |
| `Unknown1` | 32 | unsigned |
| `Unknown2` | 32 | unsigned |
| `Unknown3` | 64 | unsigned |
| `Unknown4 count` | 32 | unsigned |
| `Unknown4` | | array, counted by `Unknown4 count` |
| `Unknown4[].Unknown0` | 64 | unsigned |
| `Unknown4[].Unknown1` | 5 | unsigned |
| `Unknown4[].Unknown2` | 32 | unsigned |
| `Unknown4[].Unknown3` | 32 | unsigned |
| `Unknown4[].Unknown4` | 32 | unsigned |
| `Unknown4[].Unknown5` | 32 | unsigned |
| `Unknown4[].Unknown6` | 32 | unsigned |
| `Unknown4[].Unknown7` | 32 | unsigned |
| `Unknown4[].Unknown8` | varies | wide string |
| `Unknown4[].Unknown9 count` | 32 | unsigned |
| `Unknown4[].Unknown9` | | array, counted by `Unknown4[].Unknown9 count` |
| `Unknown4[].Unknown9[].Unknown0` | varies | wide string |
| `Unknown4[].Unknown9[].Unknown1` | 5 | unsigned |

### `0x057A` Server057A

| Opcode | Direction | Verified to |
|---|---|---|
| `0x057A` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 4 | unsigned |
| `Unknown1` | 64 | unsigned |
| `Unknown2 count` | 32 | unsigned |
| `Unknown2` | | array, counted by `Unknown2 count` |
| `Unknown2[].Unknown0` | 64 | unsigned |
| `Unknown2[].Unknown1` | 5 | unsigned |
| `Unknown2[].Unknown2` | 32 | unsigned |
| `Unknown2[].Unknown3` | 32 | unsigned |
| `Unknown2[].Unknown4` | 32 | unsigned |
| `Unknown2[].Unknown5` | varies | wide string |
| `Unknown2[].Unknown6 count` | 32 | unsigned |
| `Unknown2[].Unknown6` | | array, counted by `Unknown2[].Unknown6 count` |
| `Unknown2[].Unknown6[].Unknown0` | varies | wide string |
| `Unknown2[].Unknown6[].Unknown1` | 5 | unsigned |

### `0x058C` Server058C

| Opcode | Direction | Verified to |
|---|---|---|
| `0x058C` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | varies | wide string |

### `0x05A0` Server05A0

| Opcode | Direction | Verified to |
|---|---|---|
| `0x05A0` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 9 | unsigned |
| `Unknown1` | 32 | unsigned |

### `0x05A1` Server05A1

| Opcode | Direction | Verified to |
|---|---|---|
| `0x05A1` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0 count` | 32 | unsigned |
| `Unknown0` | | array, counted by `Unknown0 count` |
| `Unknown0[].Unknown0` | 32 | unsigned |
| `Unknown0[].Unknown1` | 32 | unsigned |
| `Unknown0[].Unknown2` | 32 | unsigned |

### `0x05CF` Server05CF

| Opcode | Direction | Verified to |
|---|---|---|
| `0x05CF` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 4 | unsigned |

### `0x063F` Server063F

| Opcode | Direction | Verified to |
|---|---|---|
| `0x063F` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 1 | unsigned |

### `0x0687` Server0687

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0687` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| (none) | 0 | |

### `0x06DE` Server06DE

| Opcode | Direction | Verified to |
|---|---|---|
| `0x06DE` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 1 | unsigned |

### `0x06DF` Server06DF

| Opcode | Direction | Verified to |
|---|---|---|
| `0x06DF` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned; counts `Unknown1`, `Unknown2` |
| `Unknown1` | | array, counted by `Unknown0` |
| `Unknown1[]` | 32 | unsigned |
| `Unknown2` | | array, counted by `Unknown0` |
| `Unknown2[]` | 8 | unsigned |
| `Unknown3` | 32 | unsigned |

### `0x06F7` Server06F7

| Opcode | Direction | Verified to |
|---|---|---|
| `0x06F7` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 15 | unsigned |
| `Unknown1` | 1 | unsigned |

### `0x06FB` Server06FB

| Opcode | Direction | Verified to |
|---|---|---|
| `0x06FB` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned |
| `Unknown1` | 32 | unsigned |

### `0x0718` Server0718

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0718` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 64 | unsigned |
| `Unknown1` | 15 | unsigned |
| `Unknown2` | 64 | unsigned |
| `Unknown3` | 32 | unsigned |
| `Unknown4` | 32 | unsigned |

### `0x078C` Server078C

| Opcode | Direction | Verified to |
|---|---|---|
| `0x078C` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned |
| `Unknown1` | 32 | unsigned |
| `Unknown2` | 32 | unsigned |
| `Unknown3` | 32 | unsigned |

## Client to server

### `0x057B` Client057B

| Opcode | Direction | Verified to |
|---|---|---|
| `0x057B` | client to server | unverified |

| Field | Bits | Encoding |
|---|---|---|
| (none) | 0 | |

### `0x059F` Client059F

| Opcode | Direction | Verified to |
|---|---|---|
| `0x059F` | client to server | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 9 | unsigned |
| `Unknown1` | 32 | unsigned |
| `Unknown2` | 9 | unsigned |
| `Unknown3` | 32 | unsigned |
| `Unknown4` | 9 | unsigned |
| `Unknown5` | 32 | unsigned |
| `Unknown6` | 9 | unsigned |
| `Unknown7` | 32 | unsigned |

### `0x063B` Client063B

| Opcode | Direction | Verified to |
|---|---|---|
| `0x063B` | client to server | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned |

### `0x068A` Client068A

| Opcode | Direction | Verified to |
|---|---|---|
| `0x068A` | client to server | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned |
| `Unknown1` | 32 | unsigned |

### `0x06E7` Client06E7

| Opcode | Direction | Verified to |
|---|---|---|
| `0x06E7` | client to server | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 64 | unsigned |

### `0x0701` Client0701

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0701` | client to server | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 2 | unsigned |
| `Unknown1` | 32 | unsigned |

### `0x0795` Client0795

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0795` | client to server | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | varies | terminated wide string |
| `Unknown1` | varies | terminated wide string |
| `Unknown2` | 32 | unsigned |
| `Unknown3` | varies | terminated wide string |
| `Unknown4` | varies | wide string |
| `Unknown5` | varies | wide string |
| `Unknown6` | varies | wide string |
| `Unknown7` | 32 | unsigned |
| `Unknown8` | 32 | unsigned |
| `Unknown9` | 32 | unsigned |
| `Unknown10` | 32 | unsigned |
| `Unknown11` | 32 | unsigned |
| `Unknown12` | 32 | unsigned |
| `Unknown13` | varies | wide string |
| `Unknown14` | 32 | unsigned |
| `Unknown15` | 32 | unsigned |
| `Unknown16` | 32 | unsigned |
| `Unknown17` | 32 | unsigned |
| `Unknown18` | 32 | unsigned |
| `Unknown19` | 32 | unsigned |
| `Unknown20` | 32 | unsigned |
| `Unknown21` | 32 | unsigned |
| `Unknown22` | 32 | unsigned |

### `0x0799` Client0799

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0799` | client to server | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 4 | unsigned |

### `0x079A` Client079A

| Opcode | Direction | Verified to |
|---|---|---|
| `0x079A` | client to server | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 4 | unsigned |
| `Unknown1` | 32 | unsigned |
| `Unknown2` | 32 | unsigned |

## Both ways

### `0x062A` Message062A

| Opcode | Direction | Verified to |
|---|---|---|
| `0x062A` | both ways | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned |

### `0x0634` Message0634

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0634` | both ways | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned |

### `0x063E` Message063E

| Opcode | Direction | Verified to |
|---|---|---|
| `0x063E` | both ways | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | varies | wide string |

### `0x0760` Message0760

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0760` | both ways | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned |
| `Unknown1` | varies | wide string |
| `Unknown2` | 32 | unsigned |
| `Unknown3` | 32 | unsigned |
| `Unknown4` | 2 | unsigned |
| `Unknown5` | 3 | unsigned |
| `Unknown6` | 3 | unsigned |
| `Unknown7` | 32 | unsigned |
| `Unknown8` | 8 | unsigned |
| `Unknown9` | 8 | unsigned |
| `Unknown10` | 8 | unsigned |
| `Unknown11` | 8 | unsigned |
| `Unknown12` | 8 | unsigned |
| `Unknown13` | 8 | unsigned |
| `Unknown14` | 8 | unsigned |
| `Unknown15` | 8 | unsigned |
| `Unknown16` | 8 | unsigned |
| `Unknown17` | 8 | unsigned |
| `Unknown18` | 8 | unsigned |
| `Unknown19` | 8 | unsigned |
| `Unknown20` | 8 | unsigned |
| `Unknown21` | 8 | unsigned |
| `Unknown22` | 8 | unsigned |
| `Unknown23` | 8 | unsigned |
| `Unknown24` | 14 | unsigned |
| `Unknown25` | 32 | unsigned |
| `Unknown26` | varies | wide string |
| `Unknown27` | 64 | unsigned |
| `Unknown28` | 16 | unsigned |
| `Unknown29` | 16 | unsigned |
| `Unknown30` | 16 | unsigned |
| `Unknown31` | 16 | unsigned |

### `0x0762` Message0762

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0762` | both ways | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned |
| `Unknown1 count` | 8 | unsigned |
| `Unknown1` | | array, counted by `Unknown1 count` |
| `Unknown1[]` | varies | wide string |

## Where the code lives

| Piece | Path |
|---|---|
| Message declarations | `Source/NexusTomorrow.Network.World/Message/Model/Leaderboard/` |
| This page's generator | `Tools/NexusTomorrow.ProtocolReference/` |
