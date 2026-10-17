![reference, committed](https://img.shields.io/badge/reference-committed-2ea44f) ![verified 2026-10-17](https://img.shields.io/badge/verified-2026--10--17-6e7781) [![bootstrap 7e90db0](https://img.shields.io/badge/bootstrap-7e90db0-6e7781)](https://github.com/NexusTomorrow/server/commit/7e90db0)

Every message in the Pet area: its opcode, direction, how far it is verified, and its fields.

This grouping comes from where the declarations sit today. It claims nothing about what these messages do, and it changes when the client's areas are settled.

> [!NOTE]
> Generated from the message declarations at bootstrap `7e90db0` by `Tools/NexusTomorrow.ProtocolReference`. Don't edit it by hand: change the declaration's documentation and regenerate.

## Server to client

### `0x0068` Server0068

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0068` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned |
| `Unknown1` | 18 | unsigned |
| `Unknown2` | 5 | unsigned |
| `Unknown3` | 5 | unsigned |

### `0x007E` Server007E

| Opcode | Direction | Verified to |
|---|---|---|
| `0x007E` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 64 | unsigned |
| `Unknown1 count` | 32 | unsigned |
| `Unknown1` | | array, counted by `Unknown1 count` |
| `Unknown1[].Unknown0` | 14 | unsigned |
| `Unknown1[].Unknown1` | 64 | unsigned |
| `Unknown2` | 32 | unsigned |

### `0x012E` Server012E

| Opcode | Direction | Verified to |
|---|---|---|
| `0x012E` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0[0]` | 8 | unsigned |
| `Unknown0[1]` | 8 | unsigned |
| `Unknown0[2]` | 8 | unsigned |
| `Unknown0[3]` | 8 | unsigned |
| `Unknown0[4]` | 8 | unsigned |
| `Unknown0[5]` | 8 | unsigned |
| `Unknown0[6]` | 8 | unsigned |
| `Unknown0[7]` | 8 | unsigned |
| `Unknown0[8]` | 8 | unsigned |
| `Unknown0[9]` | 8 | unsigned |
| `Unknown0[10]` | 8 | unsigned |
| `Unknown0[11]` | 8 | unsigned |
| `Unknown0[12]` | 8 | unsigned |
| `Unknown0[13]` | 8 | unsigned |
| `Unknown0[14]` | 8 | unsigned |
| `Unknown0[15]` | 8 | unsigned |
| `Unknown0[16]` | 8 | unsigned |
| `Unknown0[17]` | 8 | unsigned |
| `Unknown0[18]` | 8 | unsigned |
| `Unknown0[19]` | 8 | unsigned |
| `Unknown0[20]` | 8 | unsigned |
| `Unknown0[21]` | 8 | unsigned |
| `Unknown0[22]` | 8 | unsigned |
| `Unknown0[23]` | 8 | unsigned |
| `Unknown0[24]` | 8 | unsigned |
| `Unknown0[25]` | 8 | unsigned |
| `Unknown0[26]` | 8 | unsigned |
| `Unknown0[27]` | 8 | unsigned |
| `Unknown0[28]` | 8 | unsigned |
| `Unknown0[29]` | 8 | unsigned |
| `Unknown0[30]` | 8 | unsigned |
| `Unknown0[31]` | 8 | unsigned |
| `Unknown0[32]` | 8 | unsigned |
| `Unknown0[33]` | 8 | unsigned |
| `Unknown0[34]` | 8 | unsigned |
| `Unknown0[35]` | 8 | unsigned |
| `Unknown0[36]` | 8 | unsigned |
| `Unknown0[37]` | 8 | unsigned |
| `Unknown0[38]` | 8 | unsigned |
| `Unknown0[39]` | 8 | unsigned |
| `Unknown0[40]` | 8 | unsigned |
| `Unknown0[41]` | 8 | unsigned |
| `Unknown0[42]` | 8 | unsigned |
| `Unknown0[43]` | 8 | unsigned |
| `Unknown0[44]` | 8 | unsigned |
| `Unknown0[45]` | 8 | unsigned |
| `Unknown0[46]` | 8 | unsigned |
| `Unknown0[47]` | 8 | unsigned |
| `Unknown0[48]` | 8 | unsigned |
| `Unknown0[49]` | 8 | unsigned |
| `Unknown0[50]` | 8 | unsigned |
| `Unknown0[51]` | 8 | unsigned |
| `Unknown0[52]` | 8 | unsigned |
| `Unknown0[53]` | 8 | unsigned |
| `Unknown0[54]` | 8 | unsigned |
| `Unknown0[55]` | 8 | unsigned |
| `Unknown0[56]` | 8 | unsigned |
| `Unknown0[57]` | 8 | unsigned |
| `Unknown0[58]` | 8 | unsigned |
| `Unknown0[59]` | 8 | unsigned |
| `Unknown0[60]` | 8 | unsigned |
| `Unknown0[61]` | 8 | unsigned |
| `Unknown0[62]` | 8 | unsigned |
| `Unknown0[63]` | 8 | unsigned |
| `Unknown1 count` | 32 | unsigned |
| `Unknown1` | | array, counted by `Unknown1 count` |
| `Unknown1[].Unknown0` | 2 | unsigned |
| `Unknown1[].Unknown1` | 32 | unsigned |
| `Unknown1[].Unknown2` | varies | wide string |
| `Unknown1[].Unknown3[0]` | 32 | unsigned |
| `Unknown1[].Unknown3[1]` | 32 | unsigned |
| `Unknown1[].Unknown3[2]` | 32 | unsigned |
| `Unknown1[].Unknown3[3]` | 32 | unsigned |

### `0x012F` Server012F

| Opcode | Direction | Verified to |
|---|---|---|
| `0x012F` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | | the fields below |
| `Unknown0.Unknown0` | 2 | unsigned |
| `Unknown0.Unknown1` | 32 | unsigned |
| `Unknown0.Unknown2` | varies | wide string |
| `Unknown0.Unknown3[0]` | 32 | unsigned |
| `Unknown0.Unknown3[1]` | 32 | unsigned |
| `Unknown0.Unknown3[2]` | 32 | unsigned |
| `Unknown0.Unknown3[3]` | 32 | unsigned |

### `0x01AE` Server01AE

| Opcode | Direction | Verified to |
|---|---|---|
| `0x01AE` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 18 | unsigned |

### `0x023B` Server023B

| Opcode | Direction | Verified to |
|---|---|---|
| `0x023B` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| (none) | 0 | |

### `0x068B` Server068B

| Opcode | Direction | Verified to |
|---|---|---|
| `0x068B` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 4 | unsigned |
| `Unknown1` | 2 | unsigned |
| `Unknown2` | 32 | unsigned |
| `Unknown3` | 16 | unsigned |
| `Unknown4` | 14 | unsigned |

### `0x068D` Server068D

| Opcode | Direction | Verified to |
|---|---|---|
| `0x068D` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 14 | unsigned |

### `0x068F` Server068F

| Opcode | Direction | Verified to |
|---|---|---|
| `0x068F` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned |
| `Unknown1` | 5 | unsigned |

### `0x077F` Server077F

| Opcode | Direction | Verified to |
|---|---|---|
| `0x077F` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned |

## Client to server

### `0x0072` Client0072

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0072` | client to server | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned; counts `Unknown1`, `Unknown2` |
| `Unknown1` | | array, counted by `Unknown0` |
| `Unknown1[]` | 32 | unsigned |
| `Unknown2` | | array, counted by `Unknown0` |
| `Unknown2[]` | 8 | unsigned |

### `0x0073` Client0073

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0073` | client to server | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned |
| `Unknown1` | 32 | unsigned |

### `0x068E` Client068E

| Opcode | Direction | Verified to |
|---|---|---|
| `0x068E` | client to server | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned |
| `Unknown1` | 5 | unsigned |

### `0x07ED` Client07ED

| Opcode | Direction | Verified to |
|---|---|---|
| `0x07ED` | client to server | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 2 | unsigned |
| `Unknown1` | 32 | unsigned |
| `Unknown2` | 16 | unsigned |
| `Unknown3` | 14 | unsigned |

## Where the code lives

| Piece | Path |
|---|---|
| Message declarations | `Source/NexusTomorrow.Network.World/Message/Model/Pet/` |
| This page's generator | `Tools/NexusTomorrow.ProtocolReference/` |
