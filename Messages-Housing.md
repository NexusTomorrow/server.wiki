![reference, committed](https://img.shields.io/badge/reference-committed-2ea44f) ![verified 2026-10-17](https://img.shields.io/badge/verified-2026--10--17-6e7781) [![bootstrap ee2b70d](https://img.shields.io/badge/bootstrap-ee2b70d-6e7781)](https://github.com/NexusTomorrow/server/commit/ee2b70d)

Every message in the Housing area: its opcode, direction, how far it is verified, and its fields.

This grouping comes from where the declarations sit today. It claims nothing about what these messages do, and it changes when the client's areas are settled.

> [!NOTE]
> Generated from the message declarations at bootstrap `ee2b70d` by `Tools/NexusTomorrow.ProtocolReference`. Don't edit it by hand: change the declaration's documentation and regenerate.

## Server to client

### `0x010E` Server010E

| Opcode | Direction | Verified to |
|---|---|---|
| `0x010E` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 64 | unsigned |
| `Unknown1` | 64 | unsigned |
| `Unknown2` | 32 | unsigned |

### `0x024D` Server024D

| Opcode | Direction | Verified to |
|---|---|---|
| `0x024D` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | | the fields below |
| `Unknown0.Unknown0` | 14 | unsigned |
| `Unknown0.Unknown1` | 64 | unsigned |
| `Unknown1` | 7 | unsigned |

### `0x04DD` Server04DD

| Opcode | Direction | Verified to |
|---|---|---|
| `0x04DD` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0 count` | 32 | unsigned |
| `Unknown0` | | array, counted by `Unknown0 count` |
| `Unknown0[].Unknown0` | | the fields below |
| `Unknown0[].Unknown0.Unknown0` | 14 | unsigned |
| `Unknown0[].Unknown0.Unknown1` | 64 | unsigned |
| `Unknown0[].Unknown1` | varies | wide string |
| `Unknown0[].Unknown2` | 32 | unsigned |

### `0x04DE` Server04DE

| Opcode | Direction | Verified to |
|---|---|---|
| `0x04DE` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned; counts `Unknown2` |
| `Unknown1` | 32 | unsigned |
| `Unknown2` | | array, counted by `Unknown0` |
| `Unknown2[].Unknown0` | | the fields below |
| `Unknown2[].Unknown0.Unknown0` | 14 | unsigned |
| `Unknown2[].Unknown0.Unknown1` | 64 | unsigned |
| `Unknown2[].Unknown1` | 64 | unsigned |
| `Unknown2[].Unknown2` | 32 | unsigned |
| `Unknown2[].Unknown3` | 32 | unsigned |
| `Unknown2[].Unknown4` | 32 | unsigned |
| `Unknown2[].Unknown5` | 32 | unsigned |
| `Unknown2[].Unknown6` | 32 | unsigned |
| `Unknown2[].Unknown7` | 32 | float |
| `Unknown2[].Unknown8.X` | 32 | float |
| `Unknown2[].Unknown8.Y` | 32 | float |
| `Unknown2[].Unknown8.Z` | 32 | float |
| `Unknown2[].Unknown9.X` | 32 | float |
| `Unknown2[].Unknown9.Y` | 32 | float |
| `Unknown2[].Unknown9.Z` | 32 | float |
| `Unknown2[].Unknown9.W` | 32 | float |
| `Unknown2[].Unknown10` | 32 | unsigned |
| `Unknown2[].Unknown11` | 32 | unsigned |
| `Unknown2[].Unknown12` | 64 | unsigned |
| `Unknown2[].Unknown13` | 14 | unsigned |

### `0x04DF` Server04DF

| Opcode | Direction | Verified to |
|---|---|---|
| `0x04DF` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0 count` | 32 | unsigned |
| `Unknown0` | | array, counted by `Unknown0 count` |
| `Unknown0[].Unknown0` | | the fields below |
| `Unknown0[].Unknown0.Unknown0` | 14 | unsigned |
| `Unknown0[].Unknown0.Unknown1` | 64 | unsigned |
| `Unknown0[].Unknown1` | 64 | unsigned |
| `Unknown0[].Unknown2` | 64 | unsigned |
| `Unknown0[].Unknown3` | 64 | unsigned |
| `Unknown0[].Unknown4` | 14 | unsigned |
| `Unknown0[].Unknown5` | 32 | unsigned |
| `Unknown0[].Unknown6` | varies | wide string |
| `Unknown0[].Unknown7` | 32 | unsigned |
| `Unknown0[].Unknown8` | 32 | unsigned |
| `Unknown0[].Unknown9` | 32 | unsigned |
| `Unknown0[].Unknown10` | 32 | unsigned |
| `Unknown0[].Unknown11` | 32 | unsigned |
| `Unknown0[].Unknown12` | 32 | unsigned |
| `Unknown0[].Unknown13` | 32 | unsigned |
| `Unknown0[].Unknown14` | 32 | unsigned |
| `Unknown0[].Unknown15` | 32 | unsigned |
| `Unknown0[].Unknown16` | 32 | unsigned |
| `Unknown0[].Unknown17` | 32 | unsigned |
| `Unknown0[].Unknown18` | 32 | unsigned |
| `Unknown0[].Unknown19[0]` | 64 | unsigned |
| `Unknown0[].Unknown19[1]` | 64 | unsigned |
| `Unknown0[].Unknown19[2]` | 64 | unsigned |
| `Unknown0[].Unknown19[3]` | 64 | unsigned |
| `Unknown0[].Unknown19[4]` | 64 | unsigned |
| `Unknown0[].Unknown19[5]` | 64 | unsigned |
| `Unknown0[].Unknown19[6]` | 64 | unsigned |
| `Unknown0[].Unknown19[7]` | 64 | unsigned |
| `Unknown0[].Unknown20` | 1 | unsigned |

### `0x04E1` Server04E1

| Opcode | Direction | Verified to |
|---|---|---|
| `0x04E1` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | | the fields below |
| `Unknown0.Unknown0` | 14 | unsigned |
| `Unknown0.Unknown1` | 64 | unsigned |
| `Unknown1 count` | 32 | unsigned |
| `Unknown1` | | array, counted by `Unknown1 count` |
| `Unknown1[].Unknown0` | 32 | unsigned |
| `Unknown1[].Unknown1` | 32 | unsigned |
| `Unknown1[].Unknown2` | 32 | unsigned |
| `Unknown1[].Unknown3` | 32 | unsigned |
| `Unknown1[].Unknown4[0]` | 32 | unsigned |
| `Unknown1[].Unknown4[1]` | 32 | unsigned |
| `Unknown1[].Unknown4[2]` | 32 | unsigned |
| `Unknown1[].Unknown4[3]` | 32 | unsigned |
| `Unknown1[].Unknown4[4]` | 32 | unsigned |
| `Unknown1[].Unknown5[0]` | 32 | unsigned |
| `Unknown1[].Unknown5[1]` | 32 | unsigned |
| `Unknown1[].Unknown5[2]` | 32 | unsigned |
| `Unknown1[].Unknown5[3]` | 32 | unsigned |
| `Unknown1[].Unknown5[4]` | 32 | unsigned |
| `Unknown1[].Unknown6` | 32 | unsigned |
| `Unknown1[].Unknown7` | 32 | float |
| `Unknown1[].Unknown8` | 3 | unsigned |
| `Unknown1[].Unknown9` | 32 | unsigned |
| `Unknown1[].Unknown10` | 32 | float |
| `Unknown1[].Unknown11` | 32 | float |

### `0x04FE` Server04FE

| Opcode | Direction | Verified to |
|---|---|---|
| `0x04FE` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned; counts `Unknown1`, `Unknown2` |
| `Unknown1` | | array, counted by `Unknown0` |
| `Unknown1[]` | 32 | unsigned |
| `Unknown2` | | array, counted by `Unknown0` |
| `Unknown2[]` | 32 | unsigned |

### `0x0501` Server0501

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0501` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 64 | unsigned |
| `Unknown1` | 14 | unsigned |
| `Unknown2` | 14 | unsigned |
| `Unknown3` | 64 | unsigned |
| `Unknown4` | varies | wide string |
| `Unknown5` | 32 | unsigned |
| `Unknown6` | 32 | unsigned |
| `Unknown7` | 32 | unsigned |

### `0x0506` Server0506

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0506` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 14 | unsigned |
| `Unknown1 count` | 32 | unsigned |
| `Unknown1` | | array, counted by `Unknown1 count` |
| `Unknown1[].Unknown0` | 64 | unsigned |
| `Unknown1[].Unknown1` | 14 | unsigned |
| `Unknown1[].Unknown2` | 14 | unsigned |
| `Unknown1[].Unknown3` | 64 | unsigned |
| `Unknown1[].Unknown4` | varies | wide string |
| `Unknown1[].Unknown5` | 32 | unsigned |
| `Unknown1[].Unknown6` | 32 | unsigned |
| `Unknown1[].Unknown7` | 32 | unsigned |

### `0x0507` Server0507

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0507` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0 count` | 32 | unsigned |
| `Unknown0` | | array, counted by `Unknown0 count` |
| `Unknown0[].Unknown0` | 64 | unsigned |
| `Unknown0[].Unknown1` | 64 | unsigned |
| `Unknown0[].Unknown2` | | the fields below |
| `Unknown0[].Unknown2.Unknown0` | 14 | unsigned |
| `Unknown0[].Unknown2.Unknown1` | 64 | unsigned |
| `Unknown0[].Unknown3` | 32 | unsigned |

### `0x0508` Server0508

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0508` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0 count` | 32 | unsigned |
| `Unknown0` | | array, counted by `Unknown0 count` |
| `Unknown0[].Unknown0` | 64 | unsigned |
| `Unknown0[].Unknown1` | 32 | unsigned |
| `Unknown0[].Unknown2` | 32 | unsigned |
| `Unknown0[].Unknown3` | 32 | unsigned |
| `Unknown1` | 2 | unsigned |

### `0x0514` Server0514

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0514` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | | the fields below |
| `Unknown0.Unknown0` | 14 | unsigned |
| `Unknown0.Unknown1` | 64 | unsigned |
| `Unknown1` | varies | wide string |

### `0x0519` Server0519

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0519` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | | the fields below |
| `Unknown0.Unknown0` | 64 | unsigned |
| `Unknown0.Unknown1` | 64 | unsigned |
| `Unknown0.Unknown2` | | the fields below |
| `Unknown0.Unknown2.Unknown0` | 14 | unsigned |
| `Unknown0.Unknown2.Unknown1` | 64 | unsigned |
| `Unknown0.Unknown3` | 32 | unsigned |
| `Unknown1` | 3 | unsigned |

### `0x051F` Server051F

| Opcode | Direction | Verified to |
|---|---|---|
| `0x051F` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | | the fields below |
| `Unknown0.Unknown0` | 14 | unsigned |
| `Unknown0.Unknown1` | 64 | unsigned |
| `Unknown1` | 32 | unsigned |

### `0x0526` Server0526

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0526` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0 count` | 32 | unsigned |
| `Unknown0` | | array, counted by `Unknown0 count` |
| `Unknown0[].Unknown0` | | the fields below |
| `Unknown0[].Unknown0.Unknown0` | 14 | unsigned |
| `Unknown0[].Unknown0.Unknown1` | 64 | unsigned |
| `Unknown0[].Unknown1` | varies | wide string |
| `Unknown0[].Unknown2` | varies | wide string |

### `0x0527` Server0527

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0527` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0 count` | 32 | unsigned |
| `Unknown0` | | array, counted by `Unknown0 count` |
| `Unknown0[].Unknown0` | | the fields below |
| `Unknown0[].Unknown0.Unknown0` | 14 | unsigned |
| `Unknown0[].Unknown0.Unknown1` | 64 | unsigned |
| `Unknown0[].Unknown1` | varies | wide string |
| `Unknown0[].Unknown2` | varies | wide string |

### `0x0533` Server0533

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0533` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | | the fields below |
| `Unknown0.Unknown0` | 14 | unsigned |
| `Unknown0.Unknown1` | 64 | unsigned |
| `Unknown1` | 32 | unsigned |

### `0x0536` Server0536

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0536` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | | the fields below |
| `Unknown0.Unknown0` | 14 | unsigned |
| `Unknown0.Unknown1` | 64 | unsigned |
| `Unknown1` | varies | wide string |
| `Unknown2` | 7 | unsigned |

### `0x053A` Server053A

| Opcode | Direction | Verified to |
|---|---|---|
| `0x053A` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | | the fields below |
| `Unknown0.Unknown0` | 14 | unsigned |
| `Unknown0.Unknown1` | 64 | unsigned |
| `Unknown1` | 64 | unsigned |
| `Unknown2` | 32 | unsigned |

### `0x053B` Server053B

| Opcode | Direction | Verified to |
|---|---|---|
| `0x053B` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | | the fields below |
| `Unknown0.Unknown0` | 14 | unsigned |
| `Unknown0.Unknown1` | 64 | unsigned |
| `Unknown1` | 32 | unsigned |
| `Unknown2` | 32 | unsigned |
| `Unknown3` | 3 | unsigned |

### `0x0958` Server0958

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0958` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned |
| `Unknown1` | 16 | unsigned |
| `Unknown2` | 16 | unsigned |
| `Unknown3 count` | 8 | unsigned |
| `Unknown3` | | array, counted by `Unknown3 count` |
| `Unknown3[].Unknown0` | 8 | unsigned |
| `Unknown3[].Unknown1` | 32 | unsigned |
| `Unknown3[].Unknown2` | 32 | unsigned |
| `Unknown3[].Unknown3` | 2 | unsigned |

## Client to server

### `0x00C9` Client00C9

| Opcode | Direction | Verified to |
|---|---|---|
| `0x00C9` | client to server | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned |

### `0x04E6` Client04E6

| Opcode | Direction | Verified to |
|---|---|---|
| `0x04E6` | client to server | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | | the fields below |
| `Unknown0.Unknown0` | 14 | unsigned |
| `Unknown0.Unknown1` | 64 | unsigned |
| `Unknown1` | 64 | unsigned |
| `Unknown2` | 32 | unsigned |
| `Unknown3` | 3 | unsigned |
| `Unknown4.X` | 32 | float |
| `Unknown4.Y` | 32 | float |
| `Unknown4.Z` | 32 | float |
| `Unknown5.X` | 32 | float |
| `Unknown5.Y` | 32 | float |
| `Unknown5.Z` | 32 | float |
| `Unknown5.W` | 32 | float |

### `0x04E7` Client04E7

| Opcode | Direction | Verified to |
|---|---|---|
| `0x04E7` | client to server | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 64 | unsigned |

### `0x04EA` Client04EA

| Opcode | Direction | Verified to |
|---|---|---|
| `0x04EA` | client to server | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | | the fields below |
| `Unknown0.Unknown0` | 14 | unsigned |
| `Unknown0.Unknown1` | 64 | unsigned |

### `0x04EC` Client04EC

| Opcode | Direction | Verified to |
|---|---|---|
| `0x04EC` | client to server | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | | the fields below |
| `Unknown0.Unknown0` | 14 | unsigned |
| `Unknown0.Unknown1` | 64 | unsigned |

### `0x04F5` Client04F5

| Opcode | Direction | Verified to |
|---|---|---|
| `0x04F5` | client to server | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0 count` | 32 | unsigned |
| `Unknown0` | | array, counted by `Unknown0 count` |
| `Unknown0[].Unknown0` | | the fields below |
| `Unknown0[].Unknown0.Unknown0` | 14 | unsigned |
| `Unknown0[].Unknown0.Unknown1` | 64 | unsigned |
| `Unknown0[].Unknown1` | 64 | unsigned |
| `Unknown0[].Unknown2` | 32 | unsigned |
| `Unknown0[].Unknown3` | 16 | unsigned |
| `Unknown0[].Unknown4` | 16 | unsigned |
| `Unknown0[].Unknown5` | 32 | unsigned |
| `Unknown0[].Unknown6` | 32 | unsigned |
| `Unknown0[].Unknown7` | 32 | unsigned |
| `Unknown0[].Unknown8` | 32 | float |
| `Unknown0[].Unknown9.X` | 32 | float |
| `Unknown0[].Unknown9.Y` | 32 | float |
| `Unknown0[].Unknown9.Z` | 32 | float |
| `Unknown0[].Unknown10.X` | 32 | float |
| `Unknown0[].Unknown10.Y` | 32 | float |
| `Unknown0[].Unknown10.Z` | 32 | float |
| `Unknown0[].Unknown10.W` | 32 | float |
| `Unknown0[].Unknown11` | 32 | unsigned |
| `Unknown0[].Unknown12` | 32 | unsigned |
| `Unknown0[].Unknown13` | 64 | unsigned |
| `Unknown0[].Unknown14` | 14 | unsigned |

### `0x050A` Client050A

| Opcode | Direction | Verified to |
|---|---|---|
| `0x050A` | client to server | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | | the fields below |
| `Unknown0.Unknown0` | 14 | unsigned |
| `Unknown0.Unknown1` | 64 | unsigned |
| `Unknown1` | 32 | unsigned |
| `Unknown2` | 32 | unsigned |
| `Unknown3` | 32 | unsigned |
| `Unknown4` | 32 | unsigned |
| `Unknown5` | 32 | unsigned |
| `Unknown6` | 32 | unsigned |
| `Unknown7` | 32 | unsigned |
| `Unknown8` | 3 | unsigned |

### `0x050B` Client050B

| Opcode | Direction | Verified to |
|---|---|---|
| `0x050B` | client to server | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 3 | unsigned |
| `Unknown1` | 32 | unsigned; counts `Unknown2`, `Unknown3` |
| `Unknown2` | | array, counted by `Unknown1` |
| `Unknown2[].Unknown0` | | the fields below |
| `Unknown2[].Unknown0.Unknown0` | | the fields below |
| `Unknown2[].Unknown0.Unknown0.Unknown0` | 14 | unsigned |
| `Unknown2[].Unknown0.Unknown0.Unknown1` | 64 | unsigned |
| `Unknown2[].Unknown0.Unknown1` | 64 | unsigned |
| `Unknown2[].Unknown0.Unknown2` | 32 | unsigned |
| `Unknown2[].Unknown0.Unknown3` | 16 | unsigned |
| `Unknown2[].Unknown0.Unknown4` | 16 | unsigned |
| `Unknown2[].Unknown0.Unknown5` | 32 | unsigned |
| `Unknown2[].Unknown0.Unknown6` | 32 | unsigned |
| `Unknown2[].Unknown0.Unknown7` | 32 | unsigned |
| `Unknown2[].Unknown0.Unknown8` | 32 | float |
| `Unknown2[].Unknown0.Unknown9.X` | 32 | float |
| `Unknown2[].Unknown0.Unknown9.Y` | 32 | float |
| `Unknown2[].Unknown0.Unknown9.Z` | 32 | float |
| `Unknown2[].Unknown0.Unknown10.X` | 32 | float |
| `Unknown2[].Unknown0.Unknown10.Y` | 32 | float |
| `Unknown2[].Unknown0.Unknown10.Z` | 32 | float |
| `Unknown2[].Unknown0.Unknown10.W` | 32 | float |
| `Unknown2[].Unknown0.Unknown11` | 32 | unsigned |
| `Unknown2[].Unknown0.Unknown12` | 32 | unsigned |
| `Unknown2[].Unknown0.Unknown13` | 64 | unsigned |
| `Unknown2[].Unknown0.Unknown14` | 14 | unsigned |
| `Unknown3` | | array, counted by `Unknown1` |
| `Unknown3[]` | 1 | unsigned |

### `0x050D` Client050D

| Opcode | Direction | Verified to |
|---|---|---|
| `0x050D` | client to server | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0[0]` | 32 | unsigned |
| `Unknown0[1]` | 32 | unsigned |
| `Unknown0[2]` | 32 | unsigned |
| `Unknown0[3]` | 32 | unsigned |
| `Unknown0[4]` | 32 | unsigned |
| `Unknown0[5]` | 32 | unsigned |
| `Unknown1[0]` | | the fields below |
| `Unknown1[0].Unknown0` | | the fields below |
| `Unknown1[0].Unknown0.Unknown0` | 14 | unsigned |
| `Unknown1[0].Unknown0.Unknown1` | 64 | unsigned |
| `Unknown1[0].Unknown1` | 64 | unsigned |
| `Unknown1[0].Unknown2` | 32 | unsigned |
| `Unknown1[0].Unknown3` | 16 | unsigned |
| `Unknown1[0].Unknown4` | 16 | unsigned |
| `Unknown1[0].Unknown5` | 32 | unsigned |
| `Unknown1[0].Unknown6` | 32 | unsigned |
| `Unknown1[0].Unknown7` | 32 | unsigned |
| `Unknown1[0].Unknown8` | 32 | float |
| `Unknown1[0].Unknown9.X` | 32 | float |
| `Unknown1[0].Unknown9.Y` | 32 | float |
| `Unknown1[0].Unknown9.Z` | 32 | float |
| `Unknown1[0].Unknown10.X` | 32 | float |
| `Unknown1[0].Unknown10.Y` | 32 | float |
| `Unknown1[0].Unknown10.Z` | 32 | float |
| `Unknown1[0].Unknown10.W` | 32 | float |
| `Unknown1[0].Unknown11` | 32 | unsigned |
| `Unknown1[0].Unknown12` | 32 | unsigned |
| `Unknown1[0].Unknown13` | 64 | unsigned |
| `Unknown1[0].Unknown14` | 14 | unsigned |
| `Unknown1[1]` | | the fields below |
| `Unknown1[1].Unknown0` | | the fields below |
| `Unknown1[1].Unknown0.Unknown0` | 14 | unsigned |
| `Unknown1[1].Unknown0.Unknown1` | 64 | unsigned |
| `Unknown1[1].Unknown1` | 64 | unsigned |
| `Unknown1[1].Unknown2` | 32 | unsigned |
| `Unknown1[1].Unknown3` | 16 | unsigned |
| `Unknown1[1].Unknown4` | 16 | unsigned |
| `Unknown1[1].Unknown5` | 32 | unsigned |
| `Unknown1[1].Unknown6` | 32 | unsigned |
| `Unknown1[1].Unknown7` | 32 | unsigned |
| `Unknown1[1].Unknown8` | 32 | float |
| `Unknown1[1].Unknown9.X` | 32 | float |
| `Unknown1[1].Unknown9.Y` | 32 | float |
| `Unknown1[1].Unknown9.Z` | 32 | float |
| `Unknown1[1].Unknown10.X` | 32 | float |
| `Unknown1[1].Unknown10.Y` | 32 | float |
| `Unknown1[1].Unknown10.Z` | 32 | float |
| `Unknown1[1].Unknown10.W` | 32 | float |
| `Unknown1[1].Unknown11` | 32 | unsigned |
| `Unknown1[1].Unknown12` | 32 | unsigned |
| `Unknown1[1].Unknown13` | 64 | unsigned |
| `Unknown1[1].Unknown14` | 14 | unsigned |
| `Unknown1[2]` | | the fields below |
| `Unknown1[2].Unknown0` | | the fields below |
| `Unknown1[2].Unknown0.Unknown0` | 14 | unsigned |
| `Unknown1[2].Unknown0.Unknown1` | 64 | unsigned |
| `Unknown1[2].Unknown1` | 64 | unsigned |
| `Unknown1[2].Unknown2` | 32 | unsigned |
| `Unknown1[2].Unknown3` | 16 | unsigned |
| `Unknown1[2].Unknown4` | 16 | unsigned |
| `Unknown1[2].Unknown5` | 32 | unsigned |
| `Unknown1[2].Unknown6` | 32 | unsigned |
| `Unknown1[2].Unknown7` | 32 | unsigned |
| `Unknown1[2].Unknown8` | 32 | float |
| `Unknown1[2].Unknown9.X` | 32 | float |
| `Unknown1[2].Unknown9.Y` | 32 | float |
| `Unknown1[2].Unknown9.Z` | 32 | float |
| `Unknown1[2].Unknown10.X` | 32 | float |
| `Unknown1[2].Unknown10.Y` | 32 | float |
| `Unknown1[2].Unknown10.Z` | 32 | float |
| `Unknown1[2].Unknown10.W` | 32 | float |
| `Unknown1[2].Unknown11` | 32 | unsigned |
| `Unknown1[2].Unknown12` | 32 | unsigned |
| `Unknown1[2].Unknown13` | 64 | unsigned |
| `Unknown1[2].Unknown14` | 14 | unsigned |
| `Unknown1[3]` | | the fields below |
| `Unknown1[3].Unknown0` | | the fields below |
| `Unknown1[3].Unknown0.Unknown0` | 14 | unsigned |
| `Unknown1[3].Unknown0.Unknown1` | 64 | unsigned |
| `Unknown1[3].Unknown1` | 64 | unsigned |
| `Unknown1[3].Unknown2` | 32 | unsigned |
| `Unknown1[3].Unknown3` | 16 | unsigned |
| `Unknown1[3].Unknown4` | 16 | unsigned |
| `Unknown1[3].Unknown5` | 32 | unsigned |
| `Unknown1[3].Unknown6` | 32 | unsigned |
| `Unknown1[3].Unknown7` | 32 | unsigned |
| `Unknown1[3].Unknown8` | 32 | float |
| `Unknown1[3].Unknown9.X` | 32 | float |
| `Unknown1[3].Unknown9.Y` | 32 | float |
| `Unknown1[3].Unknown9.Z` | 32 | float |
| `Unknown1[3].Unknown10.X` | 32 | float |
| `Unknown1[3].Unknown10.Y` | 32 | float |
| `Unknown1[3].Unknown10.Z` | 32 | float |
| `Unknown1[3].Unknown10.W` | 32 | float |
| `Unknown1[3].Unknown11` | 32 | unsigned |
| `Unknown1[3].Unknown12` | 32 | unsigned |
| `Unknown1[3].Unknown13` | 64 | unsigned |
| `Unknown1[3].Unknown14` | 14 | unsigned |
| `Unknown1[4]` | | the fields below |
| `Unknown1[4].Unknown0` | | the fields below |
| `Unknown1[4].Unknown0.Unknown0` | 14 | unsigned |
| `Unknown1[4].Unknown0.Unknown1` | 64 | unsigned |
| `Unknown1[4].Unknown1` | 64 | unsigned |
| `Unknown1[4].Unknown2` | 32 | unsigned |
| `Unknown1[4].Unknown3` | 16 | unsigned |
| `Unknown1[4].Unknown4` | 16 | unsigned |
| `Unknown1[4].Unknown5` | 32 | unsigned |
| `Unknown1[4].Unknown6` | 32 | unsigned |
| `Unknown1[4].Unknown7` | 32 | unsigned |
| `Unknown1[4].Unknown8` | 32 | float |
| `Unknown1[4].Unknown9.X` | 32 | float |
| `Unknown1[4].Unknown9.Y` | 32 | float |
| `Unknown1[4].Unknown9.Z` | 32 | float |
| `Unknown1[4].Unknown10.X` | 32 | float |
| `Unknown1[4].Unknown10.Y` | 32 | float |
| `Unknown1[4].Unknown10.Z` | 32 | float |
| `Unknown1[4].Unknown10.W` | 32 | float |
| `Unknown1[4].Unknown11` | 32 | unsigned |
| `Unknown1[4].Unknown12` | 32 | unsigned |
| `Unknown1[4].Unknown13` | 64 | unsigned |
| `Unknown1[4].Unknown14` | 14 | unsigned |
| `Unknown1[5]` | | the fields below |
| `Unknown1[5].Unknown0` | | the fields below |
| `Unknown1[5].Unknown0.Unknown0` | 14 | unsigned |
| `Unknown1[5].Unknown0.Unknown1` | 64 | unsigned |
| `Unknown1[5].Unknown1` | 64 | unsigned |
| `Unknown1[5].Unknown2` | 32 | unsigned |
| `Unknown1[5].Unknown3` | 16 | unsigned |
| `Unknown1[5].Unknown4` | 16 | unsigned |
| `Unknown1[5].Unknown5` | 32 | unsigned |
| `Unknown1[5].Unknown6` | 32 | unsigned |
| `Unknown1[5].Unknown7` | 32 | unsigned |
| `Unknown1[5].Unknown8` | 32 | float |
| `Unknown1[5].Unknown9.X` | 32 | float |
| `Unknown1[5].Unknown9.Y` | 32 | float |
| `Unknown1[5].Unknown9.Z` | 32 | float |
| `Unknown1[5].Unknown10.X` | 32 | float |
| `Unknown1[5].Unknown10.Y` | 32 | float |
| `Unknown1[5].Unknown10.Z` | 32 | float |
| `Unknown1[5].Unknown10.W` | 32 | float |
| `Unknown1[5].Unknown11` | 32 | unsigned |
| `Unknown1[5].Unknown12` | 32 | unsigned |
| `Unknown1[5].Unknown13` | 64 | unsigned |
| `Unknown1[5].Unknown14` | 14 | unsigned |

### `0x050E` Client050E

| Opcode | Direction | Verified to |
|---|---|---|
| `0x050E` | client to server | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | | the fields below |
| `Unknown0.Unknown0` | 14 | unsigned |
| `Unknown0.Unknown1` | 64 | unsigned |
| `Unknown1` | 32 | unsigned |
| `Unknown2` | 3 | unsigned |
| `Unknown3` | 3 | unsigned |

### `0x0510` Client0510

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0510` | client to server | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | | the fields below |
| `Unknown0.Unknown0` | 14 | unsigned |
| `Unknown0.Unknown1` | 64 | unsigned |
| `Unknown1` | 32 | unsigned |
| `Unknown2` | 32 | unsigned |
| `Unknown3` | 32 | unsigned |
| `Unknown4` | 32 | unsigned |
| `Unknown5` | 3 | unsigned |
| `Unknown6[0]` | | the fields below |
| `Unknown6[0].Unknown0` | 32 | unsigned |
| `Unknown6[0].Unknown1` | 32 | unsigned |
| `Unknown6[0].Unknown2` | 32 | unsigned |
| `Unknown6[0].Unknown3` | 32 | unsigned |
| `Unknown6[0].Unknown4` | 32 | unsigned |
| `Unknown6[1]` | | the fields below |
| `Unknown6[1].Unknown0` | 32 | unsigned |
| `Unknown6[1].Unknown1` | 32 | unsigned |
| `Unknown6[1].Unknown2` | 32 | unsigned |
| `Unknown6[1].Unknown3` | 32 | unsigned |
| `Unknown6[1].Unknown4` | 32 | unsigned |
| `Unknown6[2]` | | the fields below |
| `Unknown6[2].Unknown0` | 32 | unsigned |
| `Unknown6[2].Unknown1` | 32 | unsigned |
| `Unknown6[2].Unknown2` | 32 | unsigned |
| `Unknown6[2].Unknown3` | 32 | unsigned |
| `Unknown6[2].Unknown4` | 32 | unsigned |
| `Unknown6[3]` | | the fields below |
| `Unknown6[3].Unknown0` | 32 | unsigned |
| `Unknown6[3].Unknown1` | 32 | unsigned |
| `Unknown6[3].Unknown2` | 32 | unsigned |
| `Unknown6[3].Unknown3` | 32 | unsigned |
| `Unknown6[3].Unknown4` | 32 | unsigned |
| `Unknown6[4]` | | the fields below |
| `Unknown6[4].Unknown0` | 32 | unsigned |
| `Unknown6[4].Unknown1` | 32 | unsigned |
| `Unknown6[4].Unknown2` | 32 | unsigned |
| `Unknown6[4].Unknown3` | 32 | unsigned |
| `Unknown6[4].Unknown4` | 32 | unsigned |

### `0x0513` Client0513

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0513` | client to server | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 1 | unsigned |

### `0x0515` Client0515

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0515` | client to server | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | | the fields below |
| `Unknown0.Unknown0` | 14 | unsigned |
| `Unknown0.Unknown1` | 64 | unsigned |
| `Unknown1` | varies | wide string |

### `0x0518` Client0518

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0518` | client to server | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | | the fields below |
| `Unknown0.Unknown0` | 14 | unsigned |
| `Unknown0.Unknown1` | 64 | unsigned |
| `Unknown1` | varies | wide string |
| `Unknown2` | 32 | unsigned |

### `0x0525` Client0525

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0525` | client to server | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | | the fields below |
| `Unknown0.Unknown0` | 14 | unsigned |
| `Unknown0.Unknown1` | 64 | unsigned |
| `Unknown1` | 2 | unsigned |

### `0x0529` Client0529

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0529` | client to server | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | | the fields below |
| `Unknown0.Unknown0` | 14 | unsigned |
| `Unknown0.Unknown1` | 64 | unsigned |
| `Unknown1` | varies | wide string |

### `0x052A` Client052A

| Opcode | Direction | Verified to |
|---|---|---|
| `0x052A` | client to server | unverified |

| Field | Bits | Encoding |
|---|---|---|
| (none) | 0 | |

### `0x052B` Client052B

| Opcode | Direction | Verified to |
|---|---|---|
| `0x052B` | client to server | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | | the fields below |
| `Unknown0.Unknown0` | 14 | unsigned |
| `Unknown0.Unknown1` | 64 | unsigned |
| `Unknown1` | 32 | unsigned |

### `0x052C` Client052C

| Opcode | Direction | Verified to |
|---|---|---|
| `0x052C` | client to server | unverified |

| Field | Bits | Encoding |
|---|---|---|
| (none) | 0 | |

### `0x052D` Client052D

| Opcode | Direction | Verified to |
|---|---|---|
| `0x052D` | client to server | unverified |

| Field | Bits | Encoding |
|---|---|---|
| (none) | 0 | |

### `0x052E` Client052E

| Opcode | Direction | Verified to |
|---|---|---|
| `0x052E` | client to server | unverified |

| Field | Bits | Encoding |
|---|---|---|
| (none) | 0 | |

### `0x052F` Client052F

| Opcode | Direction | Verified to |
|---|---|---|
| `0x052F` | client to server | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | | the fields below |
| `Unknown0.Unknown0` | 14 | unsigned |
| `Unknown0.Unknown1` | 64 | unsigned |

### `0x0531` Client0531

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0531` | client to server | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 64 | unsigned |
| `Unknown1` | | the fields below |
| `Unknown1.Unknown0` | 14 | unsigned |
| `Unknown1.Unknown1` | 64 | unsigned |
| `Unknown2` | varies | wide string |
| `Unknown3` | | the fields below |
| `Unknown3.Unknown0` | 14 | unsigned |
| `Unknown3.Unknown1` | 64 | unsigned |
| `Unknown4` | varies | wide string |

### `0x0538` Client0538

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0538` | client to server | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | | the fields below |
| `Unknown0.Unknown0` | 14 | unsigned |
| `Unknown0.Unknown1` | 64 | unsigned |
| `Unknown1` | 1 | unsigned |

### `0x053C` Client053C

| Opcode | Direction | Verified to |
|---|---|---|
| `0x053C` | client to server | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | | the fields below |
| `Unknown0.Unknown0` | 14 | unsigned |
| `Unknown0.Unknown1` | 64 | unsigned |
| `Unknown1` | 1 | unsigned |

### `0x0788` Client0788

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0788` | client to server | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | | the fields below |
| `Unknown0.Unknown0` | 14 | unsigned |
| `Unknown0.Unknown1` | 64 | unsigned |
| `Unknown1` | varies | wide string |
| `Unknown2` | 1 | unsigned |

## Where the code lives

| Piece | Path |
|---|---|
| Message declarations | `Source/NexusTomorrow.Network.World/Message/Model/Housing/` |
| This page's generator | `Tools/NexusTomorrow.ProtocolReference/` |
