![reference, committed](https://img.shields.io/badge/reference-committed-2ea44f) ![verified 2026-10-18](https://img.shields.io/badge/verified-2026--10--18-6e7781) [![bootstrap c3409ba](https://img.shields.io/badge/bootstrap-c3409ba-6e7781)](https://github.com/NexusTomorrow/server/commit/c3409ba)

Every message in the Group area: its opcode, direction, how far it is verified, and its fields.

This area groups messages by the client feature they belong to; a message may sit here provisionally until its reading confirms the area. None is verified to its purpose yet, so this page claims nothing about what they do.

> [!NOTE]
> Generated from the message declarations at bootstrap `c3409ba` by `Tools/NexusTomorrow.ProtocolReference`. Don't edit it by hand: change the declaration's documentation and regenerate.

## Server to client

### `0x0405` Server0405

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0405` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 64 | unsigned |
| `Unknown1` | 32 | unsigned |
| `Unknown2` | | the fields below |
| `Unknown2.Unknown0` | | the fields below |
| `Unknown2.Unknown0.Unknown0` | 14 | unsigned |
| `Unknown2.Unknown0.Unknown1` | 64 | unsigned |
| `Unknown2.Unknown1` | 32 | unsigned |
| `Unknown2.Unknown2` | | the fields below |
| `Unknown2.Unknown2.Unknown0` | varies | wide string |
| `Unknown2.Unknown2.Unknown1` | 14 | unsigned |
| `Unknown2.Unknown2.Unknown2` | 8 | unsigned |
| `Unknown2.Unknown2.Unknown3` | 6 | unsigned |
| `Unknown2.Unknown2.Unknown4` | 8 | unsigned |
| `Unknown2.Unknown2.Unknown5` | 6 | unsigned |
| `Unknown2.Unknown2.Unknown6` | 2 | unsigned |
| `Unknown2.Unknown2.Unknown7` | 7 | unsigned |
| `Unknown2.Unknown2.Unknown8` | 7 | unsigned |
| `Unknown2.Unknown2.Unknown9` | 3 | unsigned |
| `Unknown2.Unknown2.Unknown10` | 17 | unsigned |
| `Unknown2.Unknown2.Unknown11` | 16 | unsigned |
| `Unknown2.Unknown2.Unknown12[0]` | | the fields below |
| `Unknown2.Unknown2.Unknown12[0].Unknown0` | 16 | unsigned |
| `Unknown2.Unknown2.Unknown12[0].Unknown1` | 8 | unsigned |
| `Unknown2.Unknown2.Unknown12[1]` | | the fields below |
| `Unknown2.Unknown2.Unknown12[1].Unknown0` | 16 | unsigned |
| `Unknown2.Unknown2.Unknown12[1].Unknown1` | 8 | unsigned |
| `Unknown2.Unknown2.Unknown12[2]` | | the fields below |
| `Unknown2.Unknown2.Unknown12[2].Unknown0` | 16 | unsigned |
| `Unknown2.Unknown2.Unknown12[2].Unknown1` | 8 | unsigned |
| `Unknown2.Unknown2.Unknown12[3]` | | the fields below |
| `Unknown2.Unknown2.Unknown12[3].Unknown0` | 16 | unsigned |
| `Unknown2.Unknown2.Unknown12[3].Unknown1` | 8 | unsigned |
| `Unknown2.Unknown2.Unknown12[4]` | | the fields below |
| `Unknown2.Unknown2.Unknown12[4].Unknown0` | 16 | unsigned |
| `Unknown2.Unknown2.Unknown12[4].Unknown1` | 8 | unsigned |
| `Unknown2.Unknown2.Unknown13` | | the fields below |
| `Unknown2.Unknown2.Unknown13.Unknown0` | 14 | unsigned |
| `Unknown2.Unknown2.Unknown13.Unknown1` | 64 | unsigned |
| `Unknown2.Unknown2.Unknown14` | 32 | unsigned |
| `Unknown2.Unknown2.Unknown15` | 16 | unsigned |
| `Unknown2.Unknown2.Unknown16` | 16 | unsigned |
| `Unknown2.Unknown2.Unknown17` | 16 | unsigned |
| `Unknown2.Unknown2.Unknown18` | 16 | unsigned |
| `Unknown2.Unknown2.Unknown19` | 16 | unsigned |
| `Unknown2.Unknown2.Unknown20` | 16 | unsigned |
| `Unknown2.Unknown2.Unknown21` | 16 | unsigned |
| `Unknown2.Unknown2.Unknown22` | 16 | unsigned |
| `Unknown2.Unknown2.Unknown23` | 16 | unsigned |
| `Unknown2.Unknown2.Unknown24` | 16 | unsigned |
| `Unknown2.Unknown2.Unknown25` | 16 | unsigned |
| `Unknown2.Unknown2.Unknown26` | 16 | unsigned |
| `Unknown2.Unknown2.Unknown27` | 14 | unsigned |
| `Unknown2.Unknown2.Unknown28` | 15 | unsigned |
| `Unknown2.Unknown2.Unknown29` | 32 | unsigned |
| `Unknown2.Unknown2.Unknown30` | 32 | unsigned |
| `Unknown2.Unknown2.Unknown31` | 1 | unsigned |
| `Unknown2.Unknown2.Unknown32` | 32 | unsigned |
| `Unknown2.Unknown2.Unknown33` | 32 | unsigned |
| `Unknown2.Unknown2.Unknown34 count` | 32 | unsigned |
| `Unknown2.Unknown2.Unknown34` | | array, counted by `Unknown2.Unknown2.Unknown34 count` |
| `Unknown2.Unknown2.Unknown34[].Unknown0` | 15 | unsigned |
| `Unknown2.Unknown2.Unknown34[].Unknown1` | 16 | unsigned |
| `Unknown2.Unknown3` | 32 | unsigned |

### `0x0410` Server0410

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0410` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 64 | unsigned |
| `Unknown1` | 32 | unsigned |
| `Unknown2` | 32 | unsigned |

### `0x0414` Server0414

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0414` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 64 | unsigned |
| `Unknown1` | 32 | unsigned |
| `Unknown2` | 2 | unsigned |

### `0x041D` Server041D

| Opcode | Direction | Verified to |
|---|---|---|
| `0x041D` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 64 | unsigned |
| `Unknown1` | varies | wide string |
| `Unknown2` | 5 | unsigned |

### `0x041F` Server041F

| Opcode | Direction | Verified to |
|---|---|---|
| `0x041F` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 64 | unsigned |
| `Unknown1` | 32 | unsigned |
| `Unknown2` | 32 | unsigned |
| `Unknown3 count` | 32 | unsigned |
| `Unknown3` | | array, counted by `Unknown3 count` |
| `Unknown3[].Unknown0` | varies | wide string |
| `Unknown3[].Unknown1` | 14 | unsigned |
| `Unknown3[].Unknown2` | 8 | unsigned |
| `Unknown3[].Unknown3` | 6 | unsigned |
| `Unknown3[].Unknown4` | 8 | unsigned |
| `Unknown3[].Unknown5` | 6 | unsigned |
| `Unknown3[].Unknown6` | 2 | unsigned |
| `Unknown3[].Unknown7` | 7 | unsigned |
| `Unknown3[].Unknown8` | 7 | unsigned |
| `Unknown3[].Unknown9` | 3 | unsigned |
| `Unknown3[].Unknown10` | 17 | unsigned |
| `Unknown3[].Unknown11` | 16 | unsigned |
| `Unknown3[].Unknown12[0]` | | the fields below |
| `Unknown3[].Unknown12[0].Unknown0` | 16 | unsigned |
| `Unknown3[].Unknown12[0].Unknown1` | 8 | unsigned |
| `Unknown3[].Unknown12[1]` | | the fields below |
| `Unknown3[].Unknown12[1].Unknown0` | 16 | unsigned |
| `Unknown3[].Unknown12[1].Unknown1` | 8 | unsigned |
| `Unknown3[].Unknown12[2]` | | the fields below |
| `Unknown3[].Unknown12[2].Unknown0` | 16 | unsigned |
| `Unknown3[].Unknown12[2].Unknown1` | 8 | unsigned |
| `Unknown3[].Unknown12[3]` | | the fields below |
| `Unknown3[].Unknown12[3].Unknown0` | 16 | unsigned |
| `Unknown3[].Unknown12[3].Unknown1` | 8 | unsigned |
| `Unknown3[].Unknown12[4]` | | the fields below |
| `Unknown3[].Unknown12[4].Unknown0` | 16 | unsigned |
| `Unknown3[].Unknown12[4].Unknown1` | 8 | unsigned |
| `Unknown3[].Unknown13` | | the fields below |
| `Unknown3[].Unknown13.Unknown0` | 14 | unsigned |
| `Unknown3[].Unknown13.Unknown1` | 64 | unsigned |
| `Unknown3[].Unknown14` | 32 | unsigned |
| `Unknown3[].Unknown15` | 16 | unsigned |
| `Unknown3[].Unknown16` | 16 | unsigned |
| `Unknown3[].Unknown17` | 16 | unsigned |
| `Unknown3[].Unknown18` | 16 | unsigned |
| `Unknown3[].Unknown19` | 16 | unsigned |
| `Unknown3[].Unknown20` | 16 | unsigned |
| `Unknown3[].Unknown21` | 16 | unsigned |
| `Unknown3[].Unknown22` | 16 | unsigned |
| `Unknown3[].Unknown23` | 16 | unsigned |
| `Unknown3[].Unknown24` | 16 | unsigned |
| `Unknown3[].Unknown25` | 16 | unsigned |
| `Unknown3[].Unknown26` | 16 | unsigned |
| `Unknown3[].Unknown27` | 14 | unsigned |
| `Unknown3[].Unknown28` | 15 | unsigned |
| `Unknown3[].Unknown29` | 32 | unsigned |
| `Unknown3[].Unknown30` | 32 | unsigned |
| `Unknown3[].Unknown31` | 1 | unsigned |
| `Unknown3[].Unknown32` | 32 | unsigned |
| `Unknown3[].Unknown33` | 32 | unsigned |
| `Unknown3[].Unknown34 count` | 32 | unsigned |
| `Unknown3[].Unknown34` | | array, counted by `Unknown3[].Unknown34 count` |
| `Unknown3[].Unknown34[].Unknown0` | 15 | unsigned |
| `Unknown3[].Unknown34[].Unknown1` | 16 | unsigned |

### `0x0424` Server0424

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0424` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 64 | unsigned |
| `Unknown1` | | the fields below |
| `Unknown1.Unknown0` | | the fields below |
| `Unknown1.Unknown0.Unknown0` | 14 | unsigned |
| `Unknown1.Unknown0.Unknown1` | 64 | unsigned |
| `Unknown1.Unknown1` | 32 | unsigned |
| `Unknown1.Unknown2` | | the fields below |
| `Unknown1.Unknown2.Unknown0` | varies | wide string |
| `Unknown1.Unknown2.Unknown1` | 14 | unsigned |
| `Unknown1.Unknown2.Unknown2` | 8 | unsigned |
| `Unknown1.Unknown2.Unknown3` | 6 | unsigned |
| `Unknown1.Unknown2.Unknown4` | 8 | unsigned |
| `Unknown1.Unknown2.Unknown5` | 6 | unsigned |
| `Unknown1.Unknown2.Unknown6` | 2 | unsigned |
| `Unknown1.Unknown2.Unknown7` | 7 | unsigned |
| `Unknown1.Unknown2.Unknown8` | 7 | unsigned |
| `Unknown1.Unknown2.Unknown9` | 3 | unsigned |
| `Unknown1.Unknown2.Unknown10` | 17 | unsigned |
| `Unknown1.Unknown2.Unknown11` | 16 | unsigned |
| `Unknown1.Unknown2.Unknown12[0]` | | the fields below |
| `Unknown1.Unknown2.Unknown12[0].Unknown0` | 16 | unsigned |
| `Unknown1.Unknown2.Unknown12[0].Unknown1` | 8 | unsigned |
| `Unknown1.Unknown2.Unknown12[1]` | | the fields below |
| `Unknown1.Unknown2.Unknown12[1].Unknown0` | 16 | unsigned |
| `Unknown1.Unknown2.Unknown12[1].Unknown1` | 8 | unsigned |
| `Unknown1.Unknown2.Unknown12[2]` | | the fields below |
| `Unknown1.Unknown2.Unknown12[2].Unknown0` | 16 | unsigned |
| `Unknown1.Unknown2.Unknown12[2].Unknown1` | 8 | unsigned |
| `Unknown1.Unknown2.Unknown12[3]` | | the fields below |
| `Unknown1.Unknown2.Unknown12[3].Unknown0` | 16 | unsigned |
| `Unknown1.Unknown2.Unknown12[3].Unknown1` | 8 | unsigned |
| `Unknown1.Unknown2.Unknown12[4]` | | the fields below |
| `Unknown1.Unknown2.Unknown12[4].Unknown0` | 16 | unsigned |
| `Unknown1.Unknown2.Unknown12[4].Unknown1` | 8 | unsigned |
| `Unknown1.Unknown2.Unknown13` | | the fields below |
| `Unknown1.Unknown2.Unknown13.Unknown0` | 14 | unsigned |
| `Unknown1.Unknown2.Unknown13.Unknown1` | 64 | unsigned |
| `Unknown1.Unknown2.Unknown14` | 32 | unsigned |
| `Unknown1.Unknown2.Unknown15` | 16 | unsigned |
| `Unknown1.Unknown2.Unknown16` | 16 | unsigned |
| `Unknown1.Unknown2.Unknown17` | 16 | unsigned |
| `Unknown1.Unknown2.Unknown18` | 16 | unsigned |
| `Unknown1.Unknown2.Unknown19` | 16 | unsigned |
| `Unknown1.Unknown2.Unknown20` | 16 | unsigned |
| `Unknown1.Unknown2.Unknown21` | 16 | unsigned |
| `Unknown1.Unknown2.Unknown22` | 16 | unsigned |
| `Unknown1.Unknown2.Unknown23` | 16 | unsigned |
| `Unknown1.Unknown2.Unknown24` | 16 | unsigned |
| `Unknown1.Unknown2.Unknown25` | 16 | unsigned |
| `Unknown1.Unknown2.Unknown26` | 16 | unsigned |
| `Unknown1.Unknown2.Unknown27` | 14 | unsigned |
| `Unknown1.Unknown2.Unknown28` | 15 | unsigned |
| `Unknown1.Unknown2.Unknown29` | 32 | unsigned |
| `Unknown1.Unknown2.Unknown30` | 32 | unsigned |
| `Unknown1.Unknown2.Unknown31` | 1 | unsigned |
| `Unknown1.Unknown2.Unknown32` | 32 | unsigned |
| `Unknown1.Unknown2.Unknown33` | 32 | unsigned |
| `Unknown1.Unknown2.Unknown34 count` | 32 | unsigned |
| `Unknown1.Unknown2.Unknown34` | | array, counted by `Unknown1.Unknown2.Unknown34 count` |
| `Unknown1.Unknown2.Unknown34[].Unknown0` | 15 | unsigned |
| `Unknown1.Unknown2.Unknown34[].Unknown1` | 16 | unsigned |
| `Unknown1.Unknown3` | 32 | unsigned |

### `0x0427` Server0427

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0427` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | | the fields below |
| `Unknown0.Unknown0` | 14 | unsigned |
| `Unknown0.Unknown1` | 64 | unsigned |
| `Unknown1` | | the fields below |
| `Unknown1.Unknown0` | 64 | unsigned |
| `Unknown1.Unknown1` | 32 | unsigned |
| `Unknown1.Unknown2` | 32 | unsigned; counts `Unknown1.Unknown8` |
| `Unknown1.Unknown3` | 32 | unsigned |
| `Unknown1.Unknown4` | 3 | unsigned |
| `Unknown1.Unknown5` | 3 | unsigned |
| `Unknown1.Unknown6` | 4 | unsigned |
| `Unknown1.Unknown7` | 2 | unsigned |
| `Unknown1.Unknown8` | | array, counted by `Unknown1.Unknown2` |
| `Unknown1.Unknown8[].Unknown0` | | the fields below |
| `Unknown1.Unknown8[].Unknown0.Unknown0` | 14 | unsigned |
| `Unknown1.Unknown8[].Unknown0.Unknown1` | 64 | unsigned |
| `Unknown1.Unknown8[].Unknown1` | 32 | unsigned |
| `Unknown1.Unknown8[].Unknown2` | | the fields below |
| `Unknown1.Unknown8[].Unknown2.Unknown0` | varies | wide string |
| `Unknown1.Unknown8[].Unknown2.Unknown1` | 14 | unsigned |
| `Unknown1.Unknown8[].Unknown2.Unknown2` | 8 | unsigned |
| `Unknown1.Unknown8[].Unknown2.Unknown3` | 6 | unsigned |
| `Unknown1.Unknown8[].Unknown2.Unknown4` | 8 | unsigned |
| `Unknown1.Unknown8[].Unknown2.Unknown5` | 6 | unsigned |
| `Unknown1.Unknown8[].Unknown2.Unknown6` | 2 | unsigned |
| `Unknown1.Unknown8[].Unknown2.Unknown7` | 7 | unsigned |
| `Unknown1.Unknown8[].Unknown2.Unknown8` | 7 | unsigned |
| `Unknown1.Unknown8[].Unknown2.Unknown9` | 3 | unsigned |
| `Unknown1.Unknown8[].Unknown2.Unknown10` | 17 | unsigned |
| `Unknown1.Unknown8[].Unknown2.Unknown11` | 16 | unsigned |
| `Unknown1.Unknown8[].Unknown2.Unknown12[0]` | | the fields below |
| `Unknown1.Unknown8[].Unknown2.Unknown12[0].Unknown0` | 16 | unsigned |
| `Unknown1.Unknown8[].Unknown2.Unknown12[0].Unknown1` | 8 | unsigned |
| `Unknown1.Unknown8[].Unknown2.Unknown12[1]` | | the fields below |
| `Unknown1.Unknown8[].Unknown2.Unknown12[1].Unknown0` | 16 | unsigned |
| `Unknown1.Unknown8[].Unknown2.Unknown12[1].Unknown1` | 8 | unsigned |
| `Unknown1.Unknown8[].Unknown2.Unknown12[2]` | | the fields below |
| `Unknown1.Unknown8[].Unknown2.Unknown12[2].Unknown0` | 16 | unsigned |
| `Unknown1.Unknown8[].Unknown2.Unknown12[2].Unknown1` | 8 | unsigned |
| `Unknown1.Unknown8[].Unknown2.Unknown12[3]` | | the fields below |
| `Unknown1.Unknown8[].Unknown2.Unknown12[3].Unknown0` | 16 | unsigned |
| `Unknown1.Unknown8[].Unknown2.Unknown12[3].Unknown1` | 8 | unsigned |
| `Unknown1.Unknown8[].Unknown2.Unknown12[4]` | | the fields below |
| `Unknown1.Unknown8[].Unknown2.Unknown12[4].Unknown0` | 16 | unsigned |
| `Unknown1.Unknown8[].Unknown2.Unknown12[4].Unknown1` | 8 | unsigned |
| `Unknown1.Unknown8[].Unknown2.Unknown13` | | the fields below |
| `Unknown1.Unknown8[].Unknown2.Unknown13.Unknown0` | 14 | unsigned |
| `Unknown1.Unknown8[].Unknown2.Unknown13.Unknown1` | 64 | unsigned |
| `Unknown1.Unknown8[].Unknown2.Unknown14` | 32 | unsigned |
| `Unknown1.Unknown8[].Unknown2.Unknown15` | 16 | unsigned |
| `Unknown1.Unknown8[].Unknown2.Unknown16` | 16 | unsigned |
| `Unknown1.Unknown8[].Unknown2.Unknown17` | 16 | unsigned |
| `Unknown1.Unknown8[].Unknown2.Unknown18` | 16 | unsigned |
| `Unknown1.Unknown8[].Unknown2.Unknown19` | 16 | unsigned |
| `Unknown1.Unknown8[].Unknown2.Unknown20` | 16 | unsigned |
| `Unknown1.Unknown8[].Unknown2.Unknown21` | 16 | unsigned |
| `Unknown1.Unknown8[].Unknown2.Unknown22` | 16 | unsigned |
| `Unknown1.Unknown8[].Unknown2.Unknown23` | 16 | unsigned |
| `Unknown1.Unknown8[].Unknown2.Unknown24` | 16 | unsigned |
| `Unknown1.Unknown8[].Unknown2.Unknown25` | 16 | unsigned |
| `Unknown1.Unknown8[].Unknown2.Unknown26` | 16 | unsigned |
| `Unknown1.Unknown8[].Unknown2.Unknown27` | 14 | unsigned |
| `Unknown1.Unknown8[].Unknown2.Unknown28` | 15 | unsigned |
| `Unknown1.Unknown8[].Unknown2.Unknown29` | 32 | unsigned |
| `Unknown1.Unknown8[].Unknown2.Unknown30` | 32 | unsigned |
| `Unknown1.Unknown8[].Unknown2.Unknown31` | 1 | unsigned |
| `Unknown1.Unknown8[].Unknown2.Unknown32` | 32 | unsigned |
| `Unknown1.Unknown8[].Unknown2.Unknown33` | 32 | unsigned |
| `Unknown1.Unknown8[].Unknown2.Unknown34 count` | 32 | unsigned |
| `Unknown1.Unknown8[].Unknown2.Unknown34` | | array, counted by `Unknown1.Unknown8[].Unknown2.Unknown34 count` |
| `Unknown1.Unknown8[].Unknown2.Unknown34[].Unknown0` | 15 | unsigned |
| `Unknown1.Unknown8[].Unknown2.Unknown34[].Unknown1` | 16 | unsigned |
| `Unknown1.Unknown8[].Unknown3` | 32 | unsigned |
| `Unknown1.Unknown9` | | the fields below |
| `Unknown1.Unknown9.Unknown0` | 14 | unsigned |
| `Unknown1.Unknown9.Unknown1` | 64 | unsigned |
| `Unknown1.Unknown10` | 14 | unsigned |
| `Unknown1.Unknown11` | | the fields below |
| `Unknown1.Unknown11.Unknown0 count` | 32 | unsigned |
| `Unknown1.Unknown11.Unknown0` | | array, counted by `Unknown1.Unknown11.Unknown0 count` |
| `Unknown1.Unknown11.Unknown0[].Unknown0` | 32 | unsigned |
| `Unknown1.Unknown11.Unknown0[].Unknown1` | 32 | unsigned |

### `0x042A` Server042A

| Opcode | Direction | Verified to |
|---|---|---|
| `0x042A` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned |
| `Unknown1` | 32 | unsigned |
| `Unknown2` | 1 | unsigned |

### `0x042D` Server042D

| Opcode | Direction | Verified to |
|---|---|---|
| `0x042D` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 64 | unsigned |
| `Unknown1` | 4 | unsigned |

### `0x042F` Server042F

| Opcode | Direction | Verified to |
|---|---|---|
| `0x042F` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 64 | unsigned |
| `Unknown1` | 32 | unsigned |
| `Unknown2` | 3 | unsigned |
| `Unknown3` | 3 | unsigned |
| `Unknown4` | 4 | unsigned |
| `Unknown5` | 2 | unsigned |

### `0x0437` Server0437

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0437` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 64 | unsigned |
| `Unknown1` | 32 | unsigned |
| `Unknown2` | | the fields below |
| `Unknown2.Unknown0` | 14 | unsigned |
| `Unknown2.Unknown1` | 64 | unsigned |
| `Unknown3` | 32 | unsigned |
| `Unknown4` | 1 | unsigned |

### `0x0438` Server0438

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0438` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 64 | unsigned |
| `Unknown1` | 32 | unsigned |
| `Unknown2` | 32 | unsigned; counts `Unknown3`, `Unknown4` |
| `Unknown3` | | array, counted by `Unknown2` |
| `Unknown3[].Unknown0` | 14 | unsigned |
| `Unknown3[].Unknown1` | 64 | unsigned |
| `Unknown4` | | array, counted by `Unknown2` |
| `Unknown4[]` | 32 | unsigned |

### `0x043A` Server043A

| Opcode | Direction | Verified to |
|---|---|---|
| `0x043A` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned |
| `Unknown1` | 1 | unsigned |

### `0x0441` Server0441

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0441` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 64 | unsigned |
| `Unknown1` | 32 | unsigned |
| `Unknown2` | 14 | unsigned |
| `Unknown3` | 64 | unsigned |
| `Unknown4` | 14 | unsigned |
| `Unknown5` | 64 | unsigned |
| `Unknown6` | 1 | unsigned |

### `0x0443` Server0443

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0443` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 64 | unsigned |
| `Unknown1` | | the fields below |
| `Unknown1.Unknown0` | 14 | unsigned |
| `Unknown1.Unknown1` | 64 | unsigned |
| `Unknown2` | 6 | unsigned |

### `0x0447` Server0447

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0447` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 64 | unsigned |
| `Unknown1` | 32 | unsigned |
| `Unknown2` | | the fields below |
| `Unknown2.Unknown0` | 14 | unsigned |
| `Unknown2.Unknown1` | 64 | unsigned |

### `0x044C` Server044C

| Opcode | Direction | Verified to |
|---|---|---|
| `0x044C` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 64 | unsigned |
| `Unknown1` | | the fields below |
| `Unknown1.Unknown0` | 14 | unsigned |
| `Unknown1.Unknown1` | 64 | unsigned |
| `Unknown2` | varies | wide string |

### `0x044F` Server044F

| Opcode | Direction | Verified to |
|---|---|---|
| `0x044F` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 64 | unsigned |
| `Unknown1` | | the fields below |
| `Unknown1.Unknown0` | 14 | unsigned |
| `Unknown1.Unknown1` | 64 | unsigned |
| `Unknown2` | varies | wide string |

### `0x0450` Server0450

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0450` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 64 | unsigned |
| `Unknown1` | 32 | unsigned |
| `Unknown2` | | the fields below |
| `Unknown2.Unknown0` | 14 | unsigned |
| `Unknown2.Unknown1` | 64 | unsigned |
| `Unknown3` | 4 | unsigned |

### `0x0456` Server0456

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0456` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 64 | unsigned |
| `Unknown1` | varies | wide string |
| `Unknown2` | 5 | unsigned |
| `Unknown3` | 1 | unsigned |

### `0x045B` Server045B

| Opcode | Direction | Verified to |
|---|---|---|
| `0x045B` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 64 | unsigned |
| `Unknown1` | 32 | unsigned |
| `Unknown2` | 32 | unsigned |

### `0x0462` Server0462

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0462` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 64 | unsigned |
| `Unknown1` | 32 | unsigned |
| `Unknown2` | 32 | unsigned |

### `0x0466` Server0466

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0466` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 64 | unsigned |
| `Unknown1` | | the fields below |
| `Unknown1.Unknown0` | 14 | unsigned |
| `Unknown1.Unknown1` | 64 | unsigned |
| `Unknown2` | 7 | unsigned |
| `Unknown3` | 7 | unsigned |
| `Unknown4` | 17 | unsigned |
| `Unknown5` | 16 | unsigned |
| `Unknown6[0]` | | the fields below |
| `Unknown6[0].Unknown0` | 16 | unsigned |
| `Unknown6[0].Unknown1` | 8 | unsigned |
| `Unknown6[1]` | | the fields below |
| `Unknown6[1].Unknown0` | 16 | unsigned |
| `Unknown6[1].Unknown1` | 8 | unsigned |
| `Unknown6[2]` | | the fields below |
| `Unknown6[2].Unknown0` | 16 | unsigned |
| `Unknown6[2].Unknown1` | 8 | unsigned |
| `Unknown6[3]` | | the fields below |
| `Unknown6[3].Unknown0` | 16 | unsigned |
| `Unknown6[3].Unknown1` | 8 | unsigned |
| `Unknown6[4]` | | the fields below |
| `Unknown6[4].Unknown0` | 16 | unsigned |
| `Unknown6[4].Unknown1` | 8 | unsigned |
| `Unknown7` | 16 | packed float |
| `Unknown8` | 16 | packed float |
| `Unknown9` | 16 | packed float |
| `Unknown10` | 16 | packed float |
| `Unknown11` | 16 | packed float |
| `Unknown12` | 16 | packed float |
| `Unknown13` | 16 | packed float |
| `Unknown14` | 16 | packed float |
| `Unknown15` | 16 | packed float |
| `Unknown16` | 16 | packed float |
| `Unknown17` | 16 | packed float |
| `Unknown18` | 16 | packed float |
| `Unknown19` | 32 | unsigned |
| `Unknown20` | 32 | unsigned |
| `Unknown21` | 3 | unsigned |

### `0x0467` Server0467

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0467` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 64 | unsigned |
| `Unknown1` | | the fields below |
| `Unknown1.Unknown0` | 14 | unsigned |
| `Unknown1.Unknown1` | 64 | unsigned |
| `Unknown2` | 14 | unsigned |
| `Unknown3` | 15 | unsigned |
| `Unknown4` | 32 | unsigned |
| `Unknown5` | 32 | unsigned |
| `Unknown6` | 1 | unsigned |

### `0x049F` Server049F

| Opcode | Direction | Verified to |
|---|---|---|
| `0x049F` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | | the fields below |
| `Unknown0.Unknown0` | 14 | unsigned |
| `Unknown0.Unknown1` | 64 | unsigned |
| `Unknown1` | | the fields below |
| `Unknown1.Unknown0` | 14 | unsigned |
| `Unknown1.Unknown1` | 64 | unsigned |
| `Unknown2` | 32 | unsigned |

### `0x0600` Server0600

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0600` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | | the fields below |
| `Unknown0.Unknown0` | 14 | unsigned |
| `Unknown0.Unknown1` | 64 | unsigned |
| `Unknown1` | 32 | unsigned |

### `0x071A` Server071A

| Opcode | Direction | Verified to |
|---|---|---|
| `0x071A` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0 count` | 32 | unsigned |
| `Unknown0` | | array, counted by `Unknown0 count` |
| `Unknown0[].Unknown0` | 64 | unsigned |
| `Unknown0[].Unknown1` | 15 | unsigned |
| `Unknown0[].Unknown2` | 64 | unsigned |
| `Unknown0[].Unknown3` | 32 | float |
| `Unknown0[].Unknown4` | 32 | unsigned |

### `0x088C` Server088C

| Opcode | Direction | Verified to |
|---|---|---|
| `0x088C` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned |
| `Unknown1` | 1 | unsigned |
| `Unknown2` | 5 | unsigned |
| `Unknown3` | 32 | unsigned |

### `0x0936` Server0936

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0936` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned |
| `Unknown1` | 64 | unsigned |

## Client to server

### `0x0406` Client0406

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0406` | client to server | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 64 | unsigned |
| `Unknown1` | 32 | unsigned |

### `0x0408` Client0408

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0408` | client to server | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 64 | unsigned |
| `Unknown1` | | the fields below |
| `Unknown1.Unknown0` | 14 | unsigned |
| `Unknown1.Unknown1` | 64 | unsigned |
| `Unknown2` | 32 | unsigned |
| `Unknown3` | 32 | unsigned |

### `0x0411` Client0411

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0411` | client to server | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 64 | unsigned |

### `0x0412` Client0412

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0412` | client to server | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 64 | unsigned |
| `Unknown1` | 2 | unsigned |

### `0x0416` Client0416

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0416` | client to server | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | varies | wide string |
| `Unknown1` | varies | wide string |

### `0x041A` Client041A

| Opcode | Direction | Verified to |
|---|---|---|
| `0x041A` | client to server | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 64 | unsigned |
| `Unknown1` | 1 | unsigned |
| `Unknown2` | 32 | unsigned |

### `0x0422` Client0422

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0422` | client to server | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | varies | wide string |
| `Unknown1` | varies | wide string |

### `0x0428` Client0428

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0428` | client to server | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 64 | unsigned |
| `Unknown1` | | the fields below |
| `Unknown1.Unknown0` | 14 | unsigned |
| `Unknown1.Unknown1` | 64 | unsigned |

### `0x042B` Client042B

| Opcode | Direction | Verified to |
|---|---|---|
| `0x042B` | client to server | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 64 | unsigned |
| `Unknown1` | 1 | unsigned |

### `0x042E` Client042E

| Opcode | Direction | Verified to |
|---|---|---|
| `0x042E` | client to server | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 64 | unsigned |
| `Unknown1` | 3 | unsigned |
| `Unknown2` | 3 | unsigned |
| `Unknown3` | 4 | unsigned |
| `Unknown4` | 2 | unsigned |

### `0x0439` Client0439

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0439` | client to server | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 64 | unsigned |
| `Unknown1` | 14 | unsigned |
| `Unknown2` | 64 | unsigned |

### `0x043B` Client043B

| Opcode | Direction | Verified to |
|---|---|---|
| `0x043B` | client to server | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 64 | unsigned |

### `0x043E` Client043E

| Opcode | Direction | Verified to |
|---|---|---|
| `0x043E` | client to server | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 64 | unsigned |
| `Unknown1` | 14 | unsigned |
| `Unknown2` | 64 | unsigned |

### `0x0446` Client0446

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0446` | client to server | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 64 | unsigned |
| `Unknown1` | | the fields below |
| `Unknown1.Unknown0` | 14 | unsigned |
| `Unknown1.Unknown1` | 64 | unsigned |

### `0x044A` Client044A

| Opcode | Direction | Verified to |
|---|---|---|
| `0x044A` | client to server | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 64 | unsigned |
| `Unknown1` | varies | wide string |

### `0x0453` Client0453

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0453` | client to server | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 64 | unsigned |
| `Unknown1` | 1 | unsigned |
| `Unknown2` | varies | wide string |
| `Unknown3` | 1 | unsigned |

## Where the code lives

| Piece | Path |
|---|---|
| Message declarations | `Source/NexusTomorrow.Network.World/Message/Model/Group/` |
| This page's generator | `Tools/NexusTomorrow.ProtocolReference/` |
