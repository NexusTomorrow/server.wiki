![reference, committed](https://img.shields.io/badge/reference-committed-2ea44f) ![verified 2026-10-18](https://img.shields.io/badge/verified-2026--10--18-6e7781) [![bootstrap 5aae370](https://img.shields.io/badge/bootstrap-5aae370-6e7781)](https://github.com/NexusTomorrow/server/commit/5aae370)

Every message in the Inventory area: its opcode, direction, how far it is verified, and its fields.

This area groups messages by the client feature they belong to; a message may sit here provisionally until its reading confirms the area. None is verified to its purpose yet, so this page claims nothing about what they do.

> [!NOTE]
> Generated from the message declarations at bootstrap `5aae370` by `Tools/NexusTomorrow.ProtocolReference`. Don't edit it by hand: change the declaration's documentation and regenerate.

## Server to client

### `0x00BA` Server00BA

| Opcode | Direction | Verified to |
|---|---|---|
| `0x00BA` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | | the fields below |
| `Unknown0.Unknown0` | 32 | unsigned |
| `Unknown0.Unknown1` | 18 | unsigned |
| `Unknown0.Unknown2` | 32 | unsigned |
| `Unknown0.Unknown3` | 64 | unsigned |
| `Unknown0.Unknown4` | 32 | unsigned |
| `Unknown0.Unknown5` | 64 | unsigned |
| `Unknown0.Unknown6` | 64 | unsigned |
| `Unknown0.Unknown7` | 18 | unsigned |
| `Unknown0.Unknown8[0]` | 8 | unsigned |
| `Unknown0.Unknown8[1]` | 8 | unsigned |
| `Unknown0.Unknown8[2]` | 8 | unsigned |
| `Unknown0.Unknown8[3]` | 8 | unsigned |
| `Unknown0.Unknown8[4]` | 8 | unsigned |
| `Unknown0.Unknown8[5]` | 8 | unsigned |
| `Unknown0.Unknown8[6]` | 8 | unsigned |
| `Unknown0.Unknown8[7]` | 8 | unsigned |
| `Unknown0.Unknown8[8]` | 8 | unsigned |
| `Unknown0.Unknown8[9]` | 8 | unsigned |
| `Unknown0.Unknown8[10]` | 8 | unsigned |
| `Unknown0.Unknown8[11]` | 8 | unsigned |
| `Unknown0.Unknown8[12]` | 8 | unsigned |
| `Unknown0.Unknown8[13]` | 8 | unsigned |
| `Unknown0.Unknown8[14]` | 8 | unsigned |
| `Unknown0.Unknown8[15]` | 8 | unsigned |
| `Unknown0.Unknown8[16]` | 8 | unsigned |
| `Unknown0.Unknown8[17]` | 8 | unsigned |
| `Unknown0.Unknown8[18]` | 8 | unsigned |
| `Unknown0.Unknown8[19]` | 8 | unsigned |
| `Unknown0.Unknown9[0]` | 8 | unsigned |
| `Unknown0.Unknown9[1]` | 8 | unsigned |
| `Unknown0.Unknown9[2]` | 8 | unsigned |
| `Unknown0.Unknown9[3]` | 8 | unsigned |
| `Unknown0.Unknown9[4]` | 8 | unsigned |
| `Unknown0.Unknown9[5]` | 8 | unsigned |
| `Unknown0.Unknown9[6]` | 8 | unsigned |
| `Unknown0.Unknown9[7]` | 8 | unsigned |
| `Unknown0.Unknown9[8]` | 8 | unsigned |
| `Unknown0.Unknown9[9]` | 8 | unsigned |
| `Unknown0.Unknown9[10]` | 8 | unsigned |
| `Unknown0.Unknown9[11]` | 8 | unsigned |
| `Unknown0.Unknown9[12]` | 8 | unsigned |
| `Unknown0.Unknown9[13]` | 8 | unsigned |
| `Unknown0.Unknown9[14]` | 8 | unsigned |
| `Unknown0.Unknown9[15]` | 8 | unsigned |
| `Unknown0.Unknown9[16]` | 8 | unsigned |
| `Unknown0.Unknown9[17]` | 8 | unsigned |
| `Unknown0.Unknown9[18]` | 8 | unsigned |
| `Unknown0.Unknown9[19]` | 8 | unsigned |
| `Unknown0.Unknown9[20]` | 8 | unsigned |
| `Unknown0.Unknown9[21]` | 8 | unsigned |
| `Unknown0.Unknown9[22]` | 8 | unsigned |
| `Unknown0.Unknown9[23]` | 8 | unsigned |
| `Unknown0.Unknown9[24]` | 8 | unsigned |
| `Unknown0.Unknown9[25]` | 8 | unsigned |
| `Unknown0.Unknown9[26]` | 8 | unsigned |
| `Unknown0.Unknown9[27]` | 8 | unsigned |
| `Unknown0.Unknown9[28]` | 8 | unsigned |
| `Unknown0.Unknown9[29]` | 8 | unsigned |
| `Unknown0.Unknown9[30]` | 8 | unsigned |
| `Unknown0.Unknown9[31]` | 8 | unsigned |
| `Unknown0.Unknown10[0]` | 64 | unsigned |
| `Unknown0.Unknown10[1]` | 64 | unsigned |
| `Unknown0.Unknown11[0]` | 4 | unsigned |
| `Unknown0.Unknown11[1]` | 4 | unsigned |
| `Unknown0.Unknown12` | 32 | unsigned |

### `0x00BC` Server00BC

| Opcode | Direction | Verified to |
|---|---|---|
| `0x00BC` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0 count` | 32 | unsigned |
| `Unknown0` | | array, counted by `Unknown0 count` |
| `Unknown0[].Unknown0` | 32 | unsigned |
| `Unknown0[].Unknown1` | 18 | unsigned |
| `Unknown0[].Unknown2` | 32 | unsigned |
| `Unknown0[].Unknown3` | 64 | unsigned |
| `Unknown0[].Unknown4` | 32 | unsigned |
| `Unknown0[].Unknown5` | 64 | unsigned |
| `Unknown0[].Unknown6` | 64 | unsigned |
| `Unknown0[].Unknown7` | 18 | unsigned |
| `Unknown0[].Unknown8[0]` | 8 | unsigned |
| `Unknown0[].Unknown8[1]` | 8 | unsigned |
| `Unknown0[].Unknown8[2]` | 8 | unsigned |
| `Unknown0[].Unknown8[3]` | 8 | unsigned |
| `Unknown0[].Unknown8[4]` | 8 | unsigned |
| `Unknown0[].Unknown8[5]` | 8 | unsigned |
| `Unknown0[].Unknown8[6]` | 8 | unsigned |
| `Unknown0[].Unknown8[7]` | 8 | unsigned |
| `Unknown0[].Unknown8[8]` | 8 | unsigned |
| `Unknown0[].Unknown8[9]` | 8 | unsigned |
| `Unknown0[].Unknown8[10]` | 8 | unsigned |
| `Unknown0[].Unknown8[11]` | 8 | unsigned |
| `Unknown0[].Unknown8[12]` | 8 | unsigned |
| `Unknown0[].Unknown8[13]` | 8 | unsigned |
| `Unknown0[].Unknown8[14]` | 8 | unsigned |
| `Unknown0[].Unknown8[15]` | 8 | unsigned |
| `Unknown0[].Unknown8[16]` | 8 | unsigned |
| `Unknown0[].Unknown8[17]` | 8 | unsigned |
| `Unknown0[].Unknown8[18]` | 8 | unsigned |
| `Unknown0[].Unknown8[19]` | 8 | unsigned |
| `Unknown0[].Unknown9[0]` | 8 | unsigned |
| `Unknown0[].Unknown9[1]` | 8 | unsigned |
| `Unknown0[].Unknown9[2]` | 8 | unsigned |
| `Unknown0[].Unknown9[3]` | 8 | unsigned |
| `Unknown0[].Unknown9[4]` | 8 | unsigned |
| `Unknown0[].Unknown9[5]` | 8 | unsigned |
| `Unknown0[].Unknown9[6]` | 8 | unsigned |
| `Unknown0[].Unknown9[7]` | 8 | unsigned |
| `Unknown0[].Unknown9[8]` | 8 | unsigned |
| `Unknown0[].Unknown9[9]` | 8 | unsigned |
| `Unknown0[].Unknown9[10]` | 8 | unsigned |
| `Unknown0[].Unknown9[11]` | 8 | unsigned |
| `Unknown0[].Unknown9[12]` | 8 | unsigned |
| `Unknown0[].Unknown9[13]` | 8 | unsigned |
| `Unknown0[].Unknown9[14]` | 8 | unsigned |
| `Unknown0[].Unknown9[15]` | 8 | unsigned |
| `Unknown0[].Unknown9[16]` | 8 | unsigned |
| `Unknown0[].Unknown9[17]` | 8 | unsigned |
| `Unknown0[].Unknown9[18]` | 8 | unsigned |
| `Unknown0[].Unknown9[19]` | 8 | unsigned |
| `Unknown0[].Unknown9[20]` | 8 | unsigned |
| `Unknown0[].Unknown9[21]` | 8 | unsigned |
| `Unknown0[].Unknown9[22]` | 8 | unsigned |
| `Unknown0[].Unknown9[23]` | 8 | unsigned |
| `Unknown0[].Unknown9[24]` | 8 | unsigned |
| `Unknown0[].Unknown9[25]` | 8 | unsigned |
| `Unknown0[].Unknown9[26]` | 8 | unsigned |
| `Unknown0[].Unknown9[27]` | 8 | unsigned |
| `Unknown0[].Unknown9[28]` | 8 | unsigned |
| `Unknown0[].Unknown9[29]` | 8 | unsigned |
| `Unknown0[].Unknown9[30]` | 8 | unsigned |
| `Unknown0[].Unknown9[31]` | 8 | unsigned |
| `Unknown0[].Unknown10[0]` | 64 | unsigned |
| `Unknown0[].Unknown10[1]` | 64 | unsigned |
| `Unknown0[].Unknown11[0]` | 4 | unsigned |
| `Unknown0[].Unknown11[1]` | 4 | unsigned |
| `Unknown0[].Unknown12` | 32 | unsigned |

### `0x00BD` Server00BD

| Opcode | Direction | Verified to |
|---|---|---|
| `0x00BD` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned |

### `0x0111` Server0111

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0111` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | | the fields below |
| `Unknown0.Unknown0` | | the fields below |
| `Unknown0.Unknown0.Unknown0` | 64 | unsigned |
| `Unknown0.Unknown0.Unknown1` | 64 | unsigned |
| `Unknown0.Unknown0.Unknown2` | 18 | unsigned |
| `Unknown0.Unknown0.Unknown3` | | the fields below |
| `Unknown0.Unknown0.Unknown3.Unknown0` | 9 | unsigned |
| `Unknown0.Unknown0.Unknown3.Unknown1` | 32 | unsigned |
| `Unknown0.Unknown0.Unknown4` | 32 | unsigned |
| `Unknown0.Unknown0.Unknown5` | 32 | unsigned |
| `Unknown0.Unknown0.Unknown6` | 64 | unsigned |
| `Unknown0.Unknown0.Unknown7` | 32 | unsigned |
| `Unknown0.Unknown0.Unknown8` | 64 | unsigned |
| `Unknown0.Unknown0.Unknown9` | 32 | float |
| `Unknown0.Unknown0.Unknown10` | 32 | unsigned |
| `Unknown0.Unknown0.Unknown11` | 8 | unsigned |
| `Unknown0.Unknown0.Unknown12` | 32 | unsigned |
| `Unknown0.Unknown0.Unknown13` | 32 | unsigned |
| `Unknown0.Unknown0.Unknown14` | 32 | unsigned |
| `Unknown0.Unknown0.Unknown15[0]` | | the fields below |
| `Unknown0.Unknown0.Unknown15[0].Unknown0` | 3 | unsigned |
| `Unknown0.Unknown0.Unknown15[0].Unknown1` | 32 | unsigned |
| `Unknown0.Unknown0.Unknown15[0].Unknown2` | 32 | unsigned |
| `Unknown0.Unknown0.Unknown15[1]` | | the fields below |
| `Unknown0.Unknown0.Unknown15[1].Unknown0` | 3 | unsigned |
| `Unknown0.Unknown0.Unknown15[1].Unknown1` | 32 | unsigned |
| `Unknown0.Unknown0.Unknown15[1].Unknown2` | 32 | unsigned |
| `Unknown0.Unknown0.Unknown16` | 18 | unsigned |
| `Unknown0.Unknown0.Unknown17 count` | 3 | unsigned |
| `Unknown0.Unknown0.Unknown17` | | array, counted by `Unknown0.Unknown0.Unknown17 count` |
| `Unknown0.Unknown0.Unknown17[]` | 32 | unsigned |
| `Unknown0.Unknown0.Unknown18 count` | 4 | unsigned |
| `Unknown0.Unknown0.Unknown18` | | array, counted by `Unknown0.Unknown0.Unknown18 count` |
| `Unknown0.Unknown0.Unknown18[]` | 32 | unsigned |
| `Unknown0.Unknown0.Unknown19 count` | 6 | unsigned |
| `Unknown0.Unknown0.Unknown19` | | array, counted by `Unknown0.Unknown0.Unknown19 count` |
| `Unknown0.Unknown0.Unknown19[].Unknown0` | 14 | unsigned |
| `Unknown0.Unknown0.Unknown19[].Unknown1` | 64 | unsigned |
| `Unknown0.Unknown0.Unknown20` | 32 | unsigned |
| `Unknown0.Unknown1` | 6 | unsigned |

### `0x0148` Server0148

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0148` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 64 | unsigned |
| `Unknown1` | 6 | unsigned |

### `0x014D` Server014D

| Opcode | Direction | Verified to |
|---|---|---|
| `0x014D` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| (none) | 0 | |

### `0x017F` Server017F

| Opcode | Direction | Verified to |
|---|---|---|
| `0x017F` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 64 | unsigned |
| `Unknown1` | 32 | unsigned |
| `Unknown2` | 6 | unsigned |

### `0x019E` Server019E

| Opcode | Direction | Verified to |
|---|---|---|
| `0x019E` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned |

### `0x01A7` Server01A7

| Opcode | Direction | Verified to |
|---|---|---|
| `0x01A7` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 64 | unsigned |
| `Unknown1` | 32 | unsigned |

### `0x0566` Server0566

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0566` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0 count` | 32 | unsigned |
| `Unknown0` | | array, counted by `Unknown0 count` |
| `Unknown0[]` | 64 | unsigned |

### `0x056A` Server056A

| Opcode | Direction | Verified to |
|---|---|---|
| `0x056A` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 64 | unsigned |
| `Unknown1` | 32 | unsigned |

### `0x056B` Server056B

| Opcode | Direction | Verified to |
|---|---|---|
| `0x056B` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 64 | unsigned |
| `Unknown1` | 64 | unsigned |
| `Unknown2` | 32 | unsigned |
| `Unknown3` | 64 | unsigned |

### `0x056C` Server056C

| Opcode | Direction | Verified to |
|---|---|---|
| `0x056C` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 64 | unsigned |
| `Unknown1` | 64 | unsigned |
| `Unknown2` | 64 | unsigned |
| `Unknown3` | 18 | unsigned |
| `Unknown4 count` | 3 | unsigned |
| `Unknown4` | | array, counted by `Unknown4 count` |
| `Unknown4[]` | 32 | unsigned |

### `0x056D` Server056D

| Opcode | Direction | Verified to |
|---|---|---|
| `0x056D` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 64 | unsigned |
| `Unknown1` | 32 | unsigned |
| `Unknown2 count` | 4 | unsigned |
| `Unknown2` | | array, counted by `Unknown2 count` |
| `Unknown2[]` | 32 | unsigned |

### `0x089A` Server089A

| Opcode | Direction | Verified to |
|---|---|---|
| `0x089A` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned |
| `Unknown1` | 1 | unsigned |

### `0x090B` Server090B

| Opcode | Direction | Verified to |
|---|---|---|
| `0x090B` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned |
| `Unknown1 count` | 32 | unsigned |
| `Unknown1` | | array, counted by `Unknown1 count` |
| `Unknown1[].Unknown0` | 32 | unsigned |
| `Unknown1[].Unknown1` | 32 | unsigned |
| `Unknown2 count` | 32 | unsigned |
| `Unknown2` | | array, counted by `Unknown2 count` |
| `Unknown2[].Unknown0` | 32 | unsigned |
| `Unknown2[].Unknown1` | 4 | unsigned |
| `Unknown2[].Unknown2` | 32 | unsigned |
| `Unknown2[].Unknown3` | 32 | unsigned |
| `Unknown2[].Unknown4` | 32 | unsigned |
| `Unknown2[].Unknown5` | 17 | unsigned |
| `Unknown2[].Unknown6` | 32 | unsigned |
| `Unknown2[].Unknown7` | 32 | unsigned |
| `Unknown2[].Unknown8` | 32 | unsigned |
| `Unknown2[].Unknown9` | 64 | unsigned |
| `Unknown2[].Unknown10` | 32 | unsigned |
| `Unknown2[].Unknown11` | | the fields below |
| `Unknown2[].Unknown11.Unknown0` | 3 | unsigned |
| `Unknown2[].Unknown11.Unknown1` | 32 | unsigned |
| `Unknown2[].Unknown11.Unknown2` | 32 | unsigned |
| `Unknown2[].Unknown12` | | the fields below |
| `Unknown2[].Unknown12.Unknown0` | 3 | unsigned |
| `Unknown2[].Unknown12.Unknown1` | 32 | unsigned |
| `Unknown2[].Unknown12.Unknown2` | 32 | unsigned |
| `Unknown3` | 32 | float |
| `Unknown4` | 32 | float |
| `Unknown5` | 1 | unsigned |
| `Unknown6` | 1 | unsigned |
| `Unknown7` | 1 | unsigned |

### `0x0933` Server0933

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0933` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned |
| `Unknown1 count` | 32 | unsigned |
| `Unknown1` | | array, counted by `Unknown1 count` |
| `Unknown1[].Unknown0` | 7 | unsigned |
| `Unknown1[].Unknown1` | 15 | unsigned |
| `Unknown1[].Unknown2` | 14 | unsigned |
| `Unknown1[].Unknown3` | 32 | unsigned |

### `0x0980` Server0980

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0980` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned |

## Client to server

### `0x00BB` Client00BB

| Opcode | Direction | Verified to |
|---|---|---|
| `0x00BB` | client to server | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned |

### `0x00BE` Client00BE

| Opcode | Direction | Verified to |
|---|---|---|
| `0x00BE` | client to server | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned |
| `Unknown1` | 32 | unsigned |

### `0x012A` Client012A

| Opcode | Direction | Verified to |
|---|---|---|
| `0x012A` | client to server | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 64 | unsigned |
| `Unknown1` | 32 | unsigned |

### `0x0149` Client0149

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0149` | client to server | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | | the fields below |
| `Unknown0.Unknown0` | 9 | unsigned |
| `Unknown0.Unknown1` | 32 | unsigned |

### `0x015E` Client015E

| Opcode | Direction | Verified to |
|---|---|---|
| `0x015E` | client to server | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 9 | unsigned |
| `Unknown1` | 32 | unsigned |
| `Unknown2` | 64 | unsigned |

### `0x0166` Client0166

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0166` | client to server | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | | the fields below |
| `Unknown0.Unknown0` | 9 | unsigned |
| `Unknown0.Unknown1` | 32 | unsigned |
| `Unknown1` | 32 | unsigned |

### `0x017D` Client017D

| Opcode | Direction | Verified to |
|---|---|---|
| `0x017D` | client to server | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 64 | unsigned |
| `Unknown1` | | the fields below |
| `Unknown1.Unknown0` | 9 | unsigned |
| `Unknown1.Unknown1` | 32 | unsigned |
| `Unknown2` | 32 | unsigned |

### `0x0182` Client0182

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0182` | client to server | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | | the fields below |
| `Unknown0.Unknown0` | 9 | unsigned |
| `Unknown0.Unknown1` | 32 | unsigned |
| `Unknown1` | | the fields below |
| `Unknown1.Unknown0` | 9 | unsigned |
| `Unknown1.Unknown1` | 32 | unsigned |

### `0x0184` Client0184

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0184` | client to server | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 14 | unsigned |
| `Unknown1` | 32 | unsigned |
| `Unknown2` | 9 | unsigned |
| `Unknown3` | 32 | unsigned |

### `0x0943` Client0943

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0943` | client to server | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned |
| `Unknown1` | | the fields below |
| `Unknown1.Unknown0` | 9 | unsigned |
| `Unknown1.Unknown1` | 32 | unsigned |
| `Unknown2` | 32 | unsigned |
| `Unknown3` | | the fields below |
| `Unknown3.Unknown0` | 9 | unsigned |
| `Unknown3.Unknown1` | 32 | unsigned |
| `Unknown4` | | the fields below |
| `Unknown4.Unknown0.X` | 32 | float |
| `Unknown4.Unknown0.Y` | 32 | float |
| `Unknown4.Unknown0.Z` | 32 | float |

## Where the code lives

| Piece | Path |
|---|---|
| Message declarations | `Source/NexusTomorrow.Network.World/Message/Model/Inventory/` |
| This page's generator | `Tools/NexusTomorrow.ProtocolReference/` |
