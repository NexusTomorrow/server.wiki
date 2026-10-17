![reference, committed](https://img.shields.io/badge/reference-committed-2ea44f) ![verified 2026-10-17](https://img.shields.io/badge/verified-2026--10--17-6e7781) [![bootstrap ee2b70d](https://img.shields.io/badge/bootstrap-ee2b70d-6e7781)](https://github.com/NexusTomorrow/server/commit/ee2b70d)

Every message in the Friendship area: its opcode, direction, how far it is verified, and its fields.

This grouping comes from where the declarations sit today. It claims nothing about what these messages do, and it changes when the client's areas are settled.

> [!NOTE]
> Generated from the message declarations at bootstrap `ee2b70d` by `Tools/NexusTomorrow.ProtocolReference`. Don't edit it by hand: change the declaration's documentation and regenerate.

## Server to client

### `0x00CA` Server00CA

| Opcode | Direction | Verified to |
|---|---|---|
| `0x00CA` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 64 | unsigned |
| `Unknown1` | 32 | unsigned |

### `0x00CB` Server00CB

| Opcode | Direction | Verified to |
|---|---|---|
| `0x00CB` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| (none) | 0 | |

### `0x00CC` Server00CC

| Opcode | Direction | Verified to |
|---|---|---|
| `0x00CC` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 15 | unsigned |

### `0x00CD` Server00CD

| Opcode | Direction | Verified to |
|---|---|---|
| `0x00CD` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 15 | unsigned |

### `0x00CE` Server00CE

| Opcode | Direction | Verified to |
|---|---|---|
| `0x00CE` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | varies | wide string |

### `0x00D1` Server00D1

| Opcode | Direction | Verified to |
|---|---|---|
| `0x00D1` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| (none) | 0 | |

### `0x00DF` Server00DF

| Opcode | Direction | Verified to |
|---|---|---|
| `0x00DF` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| (none) | 0 | |

### `0x00EE` Server00EE

| Opcode | Direction | Verified to |
|---|---|---|
| `0x00EE` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| (none) | 0 | |

### `0x0101` Server0101

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0101` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| (none) | 0 | |

### `0x010D` Server010D

| Opcode | Direction | Verified to |
|---|---|---|
| `0x010D` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| (none) | 0 | |

### `0x010F` Server010F

| Opcode | Direction | Verified to |
|---|---|---|
| `0x010F` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 64 | unsigned |
| `Unknown1` | varies | wide string |
| `Unknown2` | 2 | unsigned |
| `Unknown3` | 5 | unsigned |
| `Unknown4` | 5 | unsigned |
| `Unknown5` | 32 | unsigned |
| `Unknown6` | 32 | unsigned |
| `Unknown7 count` | 32 | unsigned |
| `Unknown7` | | array, counted by `Unknown7 count` |
| `Unknown7[].Unknown0` | 7 | unsigned |
| `Unknown7[].Unknown1` | 15 | unsigned |
| `Unknown7[].Unknown2` | 14 | unsigned |
| `Unknown7[].Unknown3` | 32 | unsigned |
| `Unknown8 count` | 32 | unsigned |
| `Unknown8` | | array, counted by `Unknown8 count` |
| `Unknown8[].Unknown0` | 7 | unsigned |
| `Unknown8[].Unknown1` | 15 | unsigned |
| `Unknown8[].Unknown2` | 14 | unsigned |
| `Unknown8[].Unknown3` | 32 | unsigned |
| `Unknown9` | 15 | unsigned |
| `Unknown10` | 15 | unsigned |
| `Unknown11` | 14 | unsigned |
| `Unknown12` | 32 | unsigned |
| `Unknown13` | 32 | unsigned |
| `Unknown14` | 32 | unsigned |
| `Unknown15` | 32 | unsigned |
| `Unknown16` | 32 | unsigned |
| `Unknown17` | 3 | unsigned |
| `Unknown18` | 1 | unsigned |
| `Unknown19` | 1 | unsigned |
| `Unknown20` | 32 | unsigned |
| `Unknown21` | 4 | unsigned; counts `Unknown22`, `Unknown23` |
| `Unknown22` | | array, counted by `Unknown21` |
| `Unknown22[]` | 32 | unsigned |
| `Unknown23` | | array, counted by `Unknown21` |
| `Unknown23[]` | 32 | unsigned |
| `Unknown24 count` | 32 | unsigned |
| `Unknown24` | | array, counted by `Unknown24 count` |
| `Unknown24[]` | 32 | unsigned |
| `Unknown25` | 32 | unsigned |

### `0x0110` Server0110

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0110` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned |
| `Unknown1` | 18 | unsigned |
| `Unknown2` | 32 | unsigned |
| `Unknown3` | 8 | unsigned |

### `0x0139` Server0139

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0139` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned |
| `Unknown1 count` | 5 | unsigned |
| `Unknown1` | | array, counted by `Unknown1 count` |
| `Unknown1[]` | 32 | unsigned |

### `0x0145` Server0145

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0145` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 3 | unsigned |

### `0x014D` Server014D

| Opcode | Direction | Verified to |
|---|---|---|
| `0x014D` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| (none) | 0 | |

### `0x0157` Server0157

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0157` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 4 | unsigned |
| `Unknown1` | 32 | unsigned |

### `0x0160` Server0160

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0160` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| (none) | 0 | |

### `0x016B` Server016B

| Opcode | Direction | Verified to |
|---|---|---|
| `0x016B` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 4 | unsigned |
| `Unknown1` | 32 | unsigned |
| `Unknown2` | 4 | unsigned; counts `Unknown3`, `Unknown4` |
| `Unknown3` | | array, counted by `Unknown2` |
| `Unknown3[]` | 32 | unsigned |
| `Unknown4` | | array, counted by `Unknown2` |
| `Unknown4[]` | 32 | unsigned |

### `0x016D` Server016D

| Opcode | Direction | Verified to |
|---|---|---|
| `0x016D` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 16 | unsigned |

### `0x016E` Server016E

| Opcode | Direction | Verified to |
|---|---|---|
| `0x016E` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned |

### `0x0181` Server0181

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0181` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned |

### `0x0183` Server0183

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0183` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned |
| `Unknown1` | 1 | unsigned |

### `0x0186` Server0186

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0186` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 14 | unsigned |

### `0x0187` Server0187

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0187` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| (none) | 0 | |

### `0x0188` Server0188

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0188` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0 count` | 32 | unsigned |
| `Unknown0` | | array, counted by `Unknown0 count` |
| `Unknown0[]` | 32 | unsigned |

### `0x019A` Server019A

| Opcode | Direction | Verified to |
|---|---|---|
| `0x019A` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 6 | unsigned |
| `Unknown1` | 32 | unsigned |

### `0x019C` Server019C

| Opcode | Direction | Verified to |
|---|---|---|
| `0x019C` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0 count` | 7 | unsigned |
| `Unknown0` | | array, counted by `Unknown0 count` |
| `Unknown0[]` | 16 | unsigned |

### `0x019E` Server019E

| Opcode | Direction | Verified to |
|---|---|---|
| `0x019E` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned |

### `0x01A4` Server01A4

| Opcode | Direction | Verified to |
|---|---|---|
| `0x01A4` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned |
| `Unknown1` | 32 | unsigned |
| `Unknown2` | 32 | unsigned |
| `Unknown3` | 32 | unsigned |
| `Unknown4` | 32 | unsigned |

### `0x01A6` Server01A6

| Opcode | Direction | Verified to |
|---|---|---|
| `0x01A6` | server to client | unverified |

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

### `0x01A8` Server01A8

| Opcode | Direction | Verified to |
|---|---|---|
| `0x01A8` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 64 | unsigned |
| `Unknown1` | 32 | unsigned |

### `0x01A9` Server01A9

| Opcode | Direction | Verified to |
|---|---|---|
| `0x01A9` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 14 | unsigned |
| `Unknown1` | 32 | unsigned |

### `0x01B2` Server01B2

| Opcode | Direction | Verified to |
|---|---|---|
| `0x01B2` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0 count` | 32 | unsigned |
| `Unknown0` | | array, counted by `Unknown0 count` |
| `Unknown0[].Unknown0` | 15 | unsigned |
| `Unknown0[].Unknown1` | 16 | unsigned |

### `0x01EF` Server01EF

| Opcode | Direction | Verified to |
|---|---|---|
| `0x01EF` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0 count` | 8 | unsigned |
| `Unknown0` | | array, counted by `Unknown0 count` |
| `Unknown0[].Unknown0` | 32 | unsigned |
| `Unknown0[].Unknown1` | 14 | unsigned |
| `Unknown0[].Unknown2` | 64 | unsigned |
| `Unknown0[].Unknown3` | 32 | unsigned |
| `Unknown0[].Unknown4` | 32 | unsigned |
| `Unknown0[].Unknown5` | 8 | unsigned |
| `Unknown0[].Unknown6 count` | 8 | unsigned |
| `Unknown0[].Unknown6` | | array, counted by `Unknown0[].Unknown6 count` |
| `Unknown0[].Unknown6[].Unknown0` | 5 | unsigned |
| `Unknown0[].Unknown6[].Unknown1` | 32 | unsigned |
| `Unknown0[].Unknown6[].Unknown2` | 32 | unsigned |

### `0x0347` Server0347

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0347` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned |
| `Unknown1` | varies | wide string |

### `0x0348` Server0348

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0348` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned |
| `Unknown1` | 32 | unsigned |
| `Unknown2` | 32 | unsigned |
| `Unknown3` | 32 | unsigned |
| `Unknown4` | 32 | unsigned |
| `Unknown5` | 32 | unsigned |
| `Unknown6` | 32 | unsigned |
| `Unknown7` | 32 | unsigned |
| `Unknown8` | 32 | unsigned |
| `Unknown9` | 32 | unsigned |
| `Unknown10` | 32 | unsigned |
| `Unknown11` | 32 | unsigned |

### `0x0349` Server0349

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0349` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| (none) | 0 | |

### `0x034A` Server034A

| Opcode | Direction | Verified to |
|---|---|---|
| `0x034A` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned |

### `0x034B` Server034B

| Opcode | Direction | Verified to |
|---|---|---|
| `0x034B` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| (none) | 0 | |

### `0x034C` Server034C

| Opcode | Direction | Verified to |
|---|---|---|
| `0x034C` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 5 | unsigned |
| `Unknown1` | 32 | unsigned |
| `Unknown2` | 32 | unsigned |
| `Unknown3` | 32 | unsigned |
| `Unknown4` | 32 | unsigned |
| `Unknown5` | 32 | unsigned |
| `Unknown6` | 32 | unsigned |

### `0x034D` Server034D

| Opcode | Direction | Verified to |
|---|---|---|
| `0x034D` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned |
| `Unknown1` | 32 | unsigned |
| `Unknown2` | 32 | unsigned |
| `Unknown3` | 32 | unsigned |
| `Unknown4` | 32 | unsigned |
| `Unknown5` | 32 | unsigned |
| `Unknown6` | 32 | unsigned |
| `Unknown7` | 32 | unsigned |
| `Unknown8` | 32 | unsigned |
| `Unknown9` | 32 | unsigned |
| `Unknown10` | 32 | unsigned |
| `Unknown11` | 32 | unsigned |
| `Unknown12` | 32 | unsigned |
| `Unknown13` | 32 | unsigned |
| `Unknown14` | 32 | unsigned |
| `Unknown15` | 32 | unsigned |

### `0x034E` Server034E

| Opcode | Direction | Verified to |
|---|---|---|
| `0x034E` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | varies | wide string |
| `Unknown1` | 32 | unsigned |
| `Unknown2` | 32 | unsigned |
| `Unknown3` | 32 | unsigned |
| `Unknown4` | 32 | unsigned |
| `Unknown5 count` | 32 | unsigned |
| `Unknown5` | | array, counted by `Unknown5 count` |
| `Unknown5[].Unknown0` | varies | wide string |
| `Unknown5[].Unknown1` | 64 | unsigned |
| `Unknown5[].Unknown2` | 64 | unsigned |
| `Unknown5[].Unknown3` | 64 | unsigned |
| `Unknown5[].Unknown4` | 64 | unsigned |
| `Unknown5[].Unknown5` | 64 | unsigned |

### `0x034F` Server034F

| Opcode | Direction | Verified to |
|---|---|---|
| `0x034F` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned |
| `Unknown1` | 2 | unsigned |

### `0x0350` Server0350

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0350` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned |

### `0x0351` Server0351

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0351` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned |
| `Unknown1` | 32 | unsigned |
| `Unknown2` | 32 | unsigned |
| `Unknown3` | 32 | unsigned |
| `Unknown4` | 32 | unsigned |
| `Unknown5` | 32 | unsigned |
| `Unknown6` | 32 | unsigned |
| `Unknown7` | 32 | unsigned |

### `0x036F` Server036F

| Opcode | Direction | Verified to |
|---|---|---|
| `0x036F` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned |
| `Unknown1` | 1 | unsigned |

### `0x0399` Server0399

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0399` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned |
| `Unknown1` | 3 | unsigned |
| `Unknown2 count` | 32 | unsigned |
| `Unknown2` | | array, counted by `Unknown2 count` |
| `Unknown2[].Unknown0` | varies | wide string |
| `Unknown2[].Unknown1` | | the fields below |
| `Unknown2[].Unknown1.Unknown0` | 14 | unsigned |
| `Unknown2[].Unknown1.Unknown1` | 64 | unsigned |
| `Unknown2[].Unknown2` | 8 | unsigned |
| `Unknown2[].Unknown3` | 6 | unsigned |
| `Unknown2[].Unknown4` | 8 | unsigned |
| `Unknown2[].Unknown5` | 6 | unsigned |
| `Unknown2[].Unknown6` | 8 | unsigned |
| `Unknown2[].Unknown7` | 24 | unsigned |
| `Unknown2[].Unknown8` | 32 | unsigned |
| `Unknown2[].Unknown9` | 15 | unsigned |
| `Unknown2[].Unknown10` | 14 | unsigned |

### `0x039A` Server039A

| Opcode | Direction | Verified to |
|---|---|---|
| `0x039A` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned |
| `Unknown1` | | the fields below |
| `Unknown1.Unknown0` | 14 | unsigned |
| `Unknown1.Unknown1` | 64 | unsigned |

### `0x039C` Server039C

| Opcode | Direction | Verified to |
|---|---|---|
| `0x039C` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned |
| `Unknown1` | varies | wide string |

### `0x039F` Server039F

| Opcode | Direction | Verified to |
|---|---|---|
| `0x039F` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned |
| `Unknown1 count` | 32 | unsigned |
| `Unknown1` | | array, counted by `Unknown1 count` |
| `Unknown1[].Unknown0` | 64 | unsigned |
| `Unknown1[].Unknown1` | 2 | unsigned |
| `Unknown1[].Unknown2` | varies | wide string |
| `Unknown1[].Unknown3` | varies | wide string |
| `Unknown1[].Unknown4` | 32 | float |
| `Unknown1[].Unknown5` | 32 | unsigned |

### `0x03A0` Server03A0

| Opcode | Direction | Verified to |
|---|---|---|
| `0x03A0` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned |
| `Unknown1` | 64 | unsigned |

### `0x03A3` Server03A3

| Opcode | Direction | Verified to |
|---|---|---|
| `0x03A3` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0 count` | 32 | unsigned |
| `Unknown0` | | array, counted by `Unknown0 count` |
| `Unknown0[].Unknown0` | 32 | unsigned |
| `Unknown0[].Unknown1` | 64 | unsigned |
| `Unknown0[].Unknown2` | varies | wide string |
| `Unknown0[].Unknown3` | 32 | float |
| `Unknown0[].Unknown4` | varies | wide string |
| `Unknown0[].Unknown5` | varies | wide string |
| `Unknown0[].Unknown6` | 3 | unsigned |
| `Unknown0[].Unknown7 count` | 32 | unsigned |
| `Unknown0[].Unknown7` | | array, counted by `Unknown0[].Unknown7 count` |
| `Unknown0[].Unknown7[].Unknown0` | varies | wide string |
| `Unknown0[].Unknown7[].Unknown1` | | the fields below |
| `Unknown0[].Unknown7[].Unknown1.Unknown0` | 14 | unsigned |
| `Unknown0[].Unknown7[].Unknown1.Unknown1` | 64 | unsigned |
| `Unknown0[].Unknown7[].Unknown2` | 8 | unsigned |
| `Unknown0[].Unknown7[].Unknown3` | 6 | unsigned |
| `Unknown0[].Unknown7[].Unknown4` | 8 | unsigned |
| `Unknown0[].Unknown7[].Unknown5` | 6 | unsigned |
| `Unknown0[].Unknown7[].Unknown6` | 8 | unsigned |
| `Unknown0[].Unknown7[].Unknown7` | 24 | unsigned |
| `Unknown0[].Unknown7[].Unknown8` | 32 | unsigned |
| `Unknown0[].Unknown7[].Unknown9` | 15 | unsigned |
| `Unknown0[].Unknown7[].Unknown10` | 14 | unsigned |

### `0x03A4` Server03A4

| Opcode | Direction | Verified to |
|---|---|---|
| `0x03A4` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0 count` | 16 | unsigned |
| `Unknown0` | | array, counted by `Unknown0 count` |
| `Unknown0[].Unknown0` | 64 | unsigned |
| `Unknown0[].Unknown1` | | the fields below |
| `Unknown0[].Unknown1.Unknown0` | 14 | unsigned |
| `Unknown0[].Unknown1.Unknown1` | 64 | unsigned |
| `Unknown0[].Unknown2` | 15 | unsigned |

### `0x03A5` Server03A5

| Opcode | Direction | Verified to |
|---|---|---|
| `0x03A5` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned |

### `0x03A6` Server03A6

| Opcode | Direction | Verified to |
|---|---|---|
| `0x03A6` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | varies | wide string |
| `Unknown1` | varies | wide string |
| `Unknown2` | 3 | unsigned |
| `Unknown3` | 1 | unsigned |

### `0x03AA` Server03AA

| Opcode | Direction | Verified to |
|---|---|---|
| `0x03AA` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned |
| `Unknown1` | 3 | unsigned |

### `0x03AD` Server03AD

| Opcode | Direction | Verified to |
|---|---|---|
| `0x03AD` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned |
| `Unknown1` | varies | wide string |

### `0x03AE` Server03AE

| Opcode | Direction | Verified to |
|---|---|---|
| `0x03AE` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 64 | unsigned |
| `Unknown1` | varies | wide string |

### `0x03B0` Server03B0

| Opcode | Direction | Verified to |
|---|---|---|
| `0x03B0` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 64 | unsigned |

### `0x03B1` Server03B1

| Opcode | Direction | Verified to |
|---|---|---|
| `0x03B1` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned |
| `Unknown1` | 32 | float |

### `0x03B2` Server03B2

| Opcode | Direction | Verified to |
|---|---|---|
| `0x03B2` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned |
| `Unknown1` | | the fields below |
| `Unknown1.Unknown0` | 14 | unsigned |
| `Unknown1.Unknown1` | 64 | unsigned |
| `Unknown2` | 8 | unsigned |

### `0x03B5` Server03B5

| Opcode | Direction | Verified to |
|---|---|---|
| `0x03B5` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | | the fields below |
| `Unknown0.Unknown0` | 64 | unsigned |
| `Unknown0.Unknown1` | | the fields below |
| `Unknown0.Unknown1.Unknown0` | 14 | unsigned |
| `Unknown0.Unknown1.Unknown1` | 64 | unsigned |
| `Unknown0.Unknown2` | varies | wide string |
| `Unknown0.Unknown3` | 4 | unsigned |

### `0x03BA` Server03BA

| Opcode | Direction | Verified to |
|---|---|---|
| `0x03BA` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0 count` | 16 | unsigned |
| `Unknown0` | | array, counted by `Unknown0 count` |
| `Unknown0[].Unknown0` | 64 | unsigned |
| `Unknown0[].Unknown1` | | the fields below |
| `Unknown0[].Unknown1.Unknown0` | 14 | unsigned |
| `Unknown0[].Unknown1.Unknown1` | 64 | unsigned |
| `Unknown0[].Unknown2` | 3 | unsigned |
| `Unknown0[].Unknown3` | 32 | float |
| `Unknown0[].Unknown4` | varies | wide string |
| `Unknown0[].Unknown5` | varies | wide string |
| `Unknown0[].Unknown6` | 8 | unsigned |
| `Unknown0[].Unknown7` | 6 | unsigned |
| `Unknown0[].Unknown8` | 3 | unsigned |
| `Unknown0[].Unknown9` | 8 | unsigned |

### `0x03BB` Server03BB

| Opcode | Direction | Verified to |
|---|---|---|
| `0x03BB` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 64 | unsigned |

### `0x03BE` Server03BE

| Opcode | Direction | Verified to |
|---|---|---|
| `0x03BE` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0 count` | 16 | unsigned |
| `Unknown0` | | array, counted by `Unknown0 count` |
| `Unknown0[].Unknown0` | 64 | unsigned |
| `Unknown0[].Unknown1` | | the fields below |
| `Unknown0[].Unknown1.Unknown0` | 14 | unsigned |
| `Unknown0[].Unknown1.Unknown1` | 64 | unsigned |
| `Unknown0[].Unknown2` | varies | wide string |
| `Unknown0[].Unknown3` | 4 | unsigned |

### `0x03C0` Server03C0

| Opcode | Direction | Verified to |
|---|---|---|
| `0x03C0` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 8 | unsigned; counts `Unknown1`, `Unknown2` |
| `Unknown1` | | array, counted by `Unknown0` |
| `Unknown1[]` | 64 | unsigned |
| `Unknown2` | | array, counted by `Unknown0` |
| `Unknown2[]` | 32 | unsigned |

### `0x03C3` Server03C3

| Opcode | Direction | Verified to |
|---|---|---|
| `0x03C3` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 64 | unsigned |

### `0x03C4` Server03C4

| Opcode | Direction | Verified to |
|---|---|---|
| `0x03C4` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | varies | wide string |
| `Unknown1` | 6 | unsigned |

### `0x03C6` Server03C6

| Opcode | Direction | Verified to |
|---|---|---|
| `0x03C6` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | | the fields below |
| `Unknown0.Unknown0` | 14 | unsigned |
| `Unknown0.Unknown1` | 64 | unsigned |
| `Unknown1` | 32 | unsigned |

### `0x03C9` Server03C9

| Opcode | Direction | Verified to |
|---|---|---|
| `0x03C9` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 64 | unsigned |
| `Unknown1` | varies | wide string |

### `0x03CA` Server03CA

| Opcode | Direction | Verified to |
|---|---|---|
| `0x03CA` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | | the fields below |
| `Unknown0.Unknown0` | 14 | unsigned |
| `Unknown0.Unknown1` | 64 | unsigned |
| `Unknown1` | 32 | float |

### `0x03CB` Server03CB

| Opcode | Direction | Verified to |
|---|---|---|
| `0x03CB` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 64 | unsigned |
| `Unknown1` | 4 | unsigned |

## Client to server

### `0x00B8` Client00B8

| Opcode | Direction | Verified to |
|---|---|---|
| `0x00B8` | client to server | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 1 | unsigned |

### `0x00C8` Client00C8

| Opcode | Direction | Verified to |
|---|---|---|
| `0x00C8` | client to server | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 5 | unsigned |

### `0x00D7` Client00D7

| Opcode | Direction | Verified to |
|---|---|---|
| `0x00D7` | client to server | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 14 | unsigned |
| `Unknown1` | 32 | unsigned |
| `Unknown2` | 64 | unsigned |

### `0x00DA` Client00DA

| Opcode | Direction | Verified to |
|---|---|---|
| `0x00DA` | client to server | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned |
| `Unknown1` | 32 | unsigned |

### `0x00ED` Client00ED

| Opcode | Direction | Verified to |
|---|---|---|
| `0x00ED` | client to server | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 64 | unsigned |
| `Unknown1` | 8 | unsigned |
| `Unknown2` | 8 | unsigned |
| `Unknown3` | 8 | unsigned |
| `Unknown4` | 8 | unsigned |
| `Unknown5` | 8 | unsigned |
| `Unknown6` | 8 | unsigned |
| `Unknown7` | 8 | unsigned |
| `Unknown8` | 8 | unsigned |
| `Unknown9` | 8 | unsigned |
| `Unknown10` | 8 | unsigned |
| `Unknown11` | 8 | unsigned |
| `Unknown12` | 8 | unsigned |
| `Unknown13` | 1 | unsigned |
| `Unknown14` | 1 | unsigned |
| `Unknown15` | 1 | unsigned |

### `0x00FB` Client00FB

| Opcode | Direction | Verified to |
|---|---|---|
| `0x00FB` | client to server | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned |

### `0x00FC` Client00FC

| Opcode | Direction | Verified to |
|---|---|---|
| `0x00FC` | client to server | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 1 | unsigned |
| `Unknown1` | 32 | unsigned |
| `Unknown2` | 32 | unsigned |
| `Unknown3` | 32 | unsigned |

### `0x00FD` Client00FD

| Opcode | Direction | Verified to |
|---|---|---|
| `0x00FD` | client to server | unverified |

| Field | Bits | Encoding |
|---|---|---|
| (none) | 0 | |

### `0x00FF` Client00FF

| Opcode | Direction | Verified to |
|---|---|---|
| `0x00FF` | client to server | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0 count` | 32 | unsigned |
| `Unknown0` | | array, counted by `Unknown0 count` |
| `Unknown0[]` | 32 | unsigned |

### `0x011B` Client011B

| Opcode | Direction | Verified to |
|---|---|---|
| `0x011B` | client to server | unverified |

| Field | Bits | Encoding |
|---|---|---|
| (none) | 0 | |

### `0x011D` Client011D

| Opcode | Direction | Verified to |
|---|---|---|
| `0x011D` | client to server | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned |

### `0x012D` Client012D

| Opcode | Direction | Verified to |
|---|---|---|
| `0x012D` | client to server | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | varies | wide string |

### `0x0142` Client0142

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0142` | client to server | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 64 | unsigned |
| `Unknown1` | 14 | unsigned |
| `Unknown2` | 1 | unsigned |

### `0x014C` Client014C

| Opcode | Direction | Verified to |
|---|---|---|
| `0x014C` | client to server | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 64 | unsigned |
| `Unknown1` | 64 | unsigned |
| `Unknown2` | 64 | unsigned |

### `0x0150` Client0150

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0150` | client to server | unverified |

| Field | Bits | Encoding |
|---|---|---|
| (none) | 0 | |

### `0x015E` Client015E

| Opcode | Direction | Verified to |
|---|---|---|
| `0x015E` | client to server | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 9 | unsigned |
| `Unknown1` | 32 | unsigned |
| `Unknown2` | 64 | unsigned |

### `0x0167` Client0167

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0167` | client to server | unverified |

| Field | Bits | Encoding |
|---|---|---|
| (none) | 0 | |

### `0x017C` Client017C

| Opcode | Direction | Verified to |
|---|---|---|
| `0x017C` | client to server | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 8 | unsigned |
| `Unknown1` | 8 | unsigned |
| `Unknown2` | 8 | unsigned |
| `Unknown3` | 8 | unsigned |
| `Unknown4` | 8 | unsigned |
| `Unknown5` | 8 | unsigned |
| `Unknown6` | 8 | unsigned |
| `Unknown7` | 8 | unsigned |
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

### `0x017E` Client017E

| Opcode | Direction | Verified to |
|---|---|---|
| `0x017E` | client to server | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 1 | unsigned |

### `0x01B0` Client01B0

| Opcode | Direction | Verified to |
|---|---|---|
| `0x01B0` | client to server | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned |
| `Unknown1` | 2 | unsigned |
| `Unknown2` | 3 | unsigned |

### `0x0253` Client0253

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0253` | client to server | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | varies | wide string |
| `Unknown1` | varies | wide string |

### `0x0397` Client0397

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0397` | client to server | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | varies | wide string |
| `Unknown1` | varies | wide string |

### `0x0398` Client0398

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0398` | client to server | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | | the fields below |
| `Unknown0.Unknown0` | 14 | unsigned |
| `Unknown0.Unknown1` | 64 | unsigned |
| `Unknown1` | varies | wide string |

### `0x039B` Client039B

| Opcode | Direction | Verified to |
|---|---|---|
| `0x039B` | client to server | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | varies | wide string |

### `0x039D` Client039D

| Opcode | Direction | Verified to |
|---|---|---|
| `0x039D` | client to server | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 64 | unsigned |
| `Unknown1` | 32 | unsigned |
| `Unknown2` | varies | wide string |

### `0x039E` Client039E

| Opcode | Direction | Verified to |
|---|---|---|
| `0x039E` | client to server | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 1 | unsigned |

### `0x03A1` Client03A1

| Opcode | Direction | Verified to |
|---|---|---|
| `0x03A1` | client to server | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 64 | unsigned |
| `Unknown1` | 1 | unsigned |

### `0x03A2` Client03A2

| Opcode | Direction | Verified to |
|---|---|---|
| `0x03A2` | client to server | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 64 | unsigned |

### `0x03A7` Client03A7

| Opcode | Direction | Verified to |
|---|---|---|
| `0x03A7` | client to server | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 3 | unsigned |

### `0x03AC` Client03AC

| Opcode | Direction | Verified to |
|---|---|---|
| `0x03AC` | client to server | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | varies | wide string |

### `0x03AF` Client03AF

| Opcode | Direction | Verified to |
|---|---|---|
| `0x03AF` | client to server | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 64 | unsigned |

### `0x03B3` Client03B3

| Opcode | Direction | Verified to |
|---|---|---|
| `0x03B3` | client to server | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | | the fields below |
| `Unknown0.Unknown0` | 14 | unsigned |
| `Unknown0.Unknown1` | 64 | unsigned |
| `Unknown1` | 4 | unsigned |
| `Unknown2` | varies | wide string |

### `0x03B4` Client03B4

| Opcode | Direction | Verified to |
|---|---|---|
| `0x03B4` | client to server | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | varies | wide string |
| `Unknown1` | varies | wide string |
| `Unknown2` | 4 | unsigned |
| `Unknown3` | varies | wide string |

### `0x03B7` Client03B7

| Opcode | Direction | Verified to |
|---|---|---|
| `0x03B7` | client to server | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | varies | wide string |
| `Unknown1` | varies | wide string |

### `0x03BC` Client03BC

| Opcode | Direction | Verified to |
|---|---|---|
| `0x03BC` | client to server | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 64 | unsigned |
| `Unknown1` | 3 | unsigned |

### `0x03BD` Client03BD

| Opcode | Direction | Verified to |
|---|---|---|
| `0x03BD` | client to server | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0 count` | 8 | unsigned |
| `Unknown0` | | array, counted by `Unknown0 count` |
| `Unknown0[]` | 64 | unsigned |

### `0x03BF` Client03BF

| Opcode | Direction | Verified to |
|---|---|---|
| `0x03BF` | client to server | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0 count` | 8 | unsigned |
| `Unknown0` | | array, counted by `Unknown0 count` |
| `Unknown0[].Unknown0` | 14 | unsigned |
| `Unknown0[].Unknown1` | 64 | unsigned |
| `Unknown1 count` | 8 | unsigned |
| `Unknown1` | | array, counted by `Unknown1 count` |
| `Unknown1[]` | 64 | unsigned |

### `0x03C1` Client03C1

| Opcode | Direction | Verified to |
|---|---|---|
| `0x03C1` | client to server | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | | the fields below |
| `Unknown0.Unknown0` | 14 | unsigned |
| `Unknown0.Unknown1` | 64 | unsigned |
| `Unknown1` | 4 | unsigned |

### `0x03C2` Client03C2

| Opcode | Direction | Verified to |
|---|---|---|
| `0x03C2` | client to server | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | varies | wide string |
| `Unknown1` | varies | wide string |
| `Unknown2` | 4 | unsigned |

### `0x03C7` Client03C7

| Opcode | Direction | Verified to |
|---|---|---|
| `0x03C7` | client to server | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | | the fields below |
| `Unknown0.Unknown0` | 14 | unsigned |
| `Unknown0.Unknown1` | 64 | unsigned |
| `Unknown1` | varies | wide string |

### `0x03C8` Client03C8

| Opcode | Direction | Verified to |
|---|---|---|
| `0x03C8` | client to server | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | varies | wide string |
| `Unknown1` | varies | wide string |
| `Unknown2` | varies | wide string |

## Both ways

### `0x038F` Message038F

| Opcode | Direction | Verified to |
|---|---|---|
| `0x038F` | both ways | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 64 | unsigned |
| `Unknown1` | 14 | unsigned |
| `Unknown2` | 64 | unsigned |
| `Unknown3` | 32 | unsigned |
| `Unknown4` | 32 | unsigned |
| `Unknown5` | 32 | unsigned |

## Where the code lives

| Piece | Path |
|---|---|
| Message declarations | `Source/NexusTomorrow.Network.World/Message/Model/Friendship/` |
| This page's generator | `Tools/NexusTomorrow.ProtocolReference/` |
