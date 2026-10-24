![reference, committed](https://img.shields.io/badge/reference-committed-2ea44f) ![verified 2026-10-24](https://img.shields.io/badge/verified-2026--10--24-6e7781) [![dev 64f6adc](https://img.shields.io/badge/dev-64f6adc-6e7781)](https://github.com/NexusTomorrow/server/commit/64f6adc)

Every message in the Reward area: its opcode, direction, how far it is verified, and its fields.

> [!NOTE]
> Generated from the message declarations at dev `64f6adc` by `Tools/NexusTomorrow.ProtocolReference`. Don't edit it by hand: change the declaration's documentation and regenerate.

## Server to client

### `0x07C7` Server07C7

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x07C7` | to client | unverified | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | | the fields below |
| `Unknown0.Unknown0` | 3 | unsigned |
| `Unknown0.Unknown1` | 32 | unsigned |
| `Unknown0.Unknown2` | 32 | unsigned |
| `Unknown0.Unknown3` | 8 | unsigned |
| `Unknown0.Unknown4` | 32 | unsigned |

### `0x07C8` Server07C8

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x07C8` | to client | unverified | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0 count` | 32 | unsigned |
| `Unknown0` | | array, counted by `Unknown0 count` |
| `Unknown0[].Unknown0` | 3 | unsigned |
| `Unknown0[].Unknown1` | 32 | unsigned |
| `Unknown0[].Unknown2` | 32 | unsigned |
| `Unknown0[].Unknown3` | 8 | unsigned |
| `Unknown0[].Unknown4` | 32 | unsigned |

### `0x07C9` Server07C9

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x07C9` | to client | unverified | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | | the fields below |
| `Unknown0.Unknown0` | 3 | unsigned |
| `Unknown0.Unknown1` | 32 | unsigned |
| `Unknown0.Unknown2` | 32 | unsigned |
| `Unknown0.Unknown3` | 8 | unsigned |
| `Unknown0.Unknown4` | 32 | unsigned |

### `0x07CA` Server07CA

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x07CA` | to client | unverified | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0 count` | 32 | unsigned |
| `Unknown0` | | array, counted by `Unknown0 count` |
| `Unknown0[].Unknown0` | 32 | unsigned |
| `Unknown0[].Unknown1` | 14 | unsigned |
| `Unknown0[].Unknown2` | 32 | float |
| `Unknown0[].Unknown3` | 8 | unsigned |
| `Unknown0[].Unknown4` | 32 | unsigned |

### `0x07CB` Server07CB

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x07CB` | to client | unverified | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | | the fields below |
| `Unknown0.Unknown0` | 3 | unsigned |
| `Unknown0.Unknown1` | 32 | unsigned |
| `Unknown0.Unknown2` | 32 | unsigned |
| `Unknown0.Unknown3` | 8 | unsigned |
| `Unknown0.Unknown4` | 32 | unsigned |

### `0x07CD` Server07CD

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x07CD` | to client | unverified | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | | the fields below |
| `Unknown0.Unknown0` | 14 | unsigned |
| `Unknown0.Unknown1` | 32 | unsigned |
| `Unknown0.Unknown2[0]` | 8 | unsigned |
| `Unknown0.Unknown2[1]` | 8 | unsigned |
| `Unknown0.Unknown2[2]` | 8 | unsigned |
| `Unknown0.Unknown2[3]` | 8 | unsigned |
| `Unknown0.Unknown3` | 32 | unsigned; counts `Unknown0.Unknown5` |
| `Unknown0.Unknown4` | 32 | unsigned |
| `Unknown0.Unknown5` | | array, counted by `Unknown0.Unknown3` |
| `Unknown0.Unknown5[]` | 32 | unsigned |
| `Unknown0.Unknown6` | 1 | unsigned |

### `0x07D0` Server07D0

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x07D0` | to client | unverified | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 14 | unsigned |

### `0x07D3` Server07D3

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x07D3` | to client | unverified | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0 count` | 32 | unsigned |
| `Unknown0` | | array, counted by `Unknown0 count` |
| `Unknown0[].Unknown0` | 14 | unsigned |
| `Unknown0[].Unknown1` | 32 | unsigned |
| `Unknown0[].Unknown2[0]` | 8 | unsigned |
| `Unknown0[].Unknown2[1]` | 8 | unsigned |
| `Unknown0[].Unknown2[2]` | 8 | unsigned |
| `Unknown0[].Unknown2[3]` | 8 | unsigned |
| `Unknown0[].Unknown3` | 32 | unsigned; counts `Unknown0[].Unknown5` |
| `Unknown0[].Unknown4` | 32 | unsigned |
| `Unknown0[].Unknown5` | | array, counted by `Unknown0[].Unknown3` |
| `Unknown0[].Unknown5[]` | 32 | unsigned |
| `Unknown0[].Unknown6` | 1 | unsigned |

### `0x07D5` Server07D5

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x07D5` | to client | unverified | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 14 | unsigned |
| `Unknown1` | 32 | unsigned |
| `Unknown2[0]` | 8 | unsigned |
| `Unknown2[1]` | 8 | unsigned |
| `Unknown2[2]` | 8 | unsigned |
| `Unknown2[3]` | 8 | unsigned |
| `Unknown3` | 32 | unsigned |
| `Unknown4` | 1 | unsigned |

### `0x092C` RewardPropertiesChanged

Sets the player's reward properties. The client answers a reward property query only from these entries; for a property it never received, it reads 0 for a Discrete value and 1.0 for a scalar one.

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x092C` | to client | purpose | |

| Field | Bits | Encoding |
|---|---|---|
| `Properties count` | 8 | unsigned |
| `Properties` | | array, counted by `Properties count` |
| `Properties[].Property` | 6 | unsigned |
| `Properties[].Data` | 32 | unsigned |
| `Properties[].ValueType` | 2 | unsigned; selects `Properties[].Value` |
| `Properties[].Value` | | union, selected by `Properties[].ValueType` |
| `Properties[].Value(0)` | | when `Properties[].ValueType` is 0 |
| `Properties[].Value(0).Value` | 32 | float |
| `Properties[].Value(1)` | | when `Properties[].ValueType` is 1 |
| `Properties[].Value(1).Value` | 32 | unsigned |
| `Properties[].Value(2)` | | when `Properties[].ValueType` is 2 |
| `Properties[].Value(2).Value` | 32 | float |
| `Properties[].Unknown4 count` | 8 | unsigned |
| `Properties[].Unknown4` | | array, counted by `Properties[].Unknown4 count` |
| `Properties[].Unknown4[].Unknown0` | 4 | unsigned |
| `Properties[].Unknown4[].Unknown1` | 32 | unsigned |
| `Properties[].Unknown4[].Unknown2` | 2 | unsigned; selects `Properties[].Unknown4[].Unknown3` |
| `Properties[].Unknown4[].Unknown3` | | union, selected by `Properties[].Unknown4[].Unknown2` |
| `Properties[].Unknown4[].Unknown3(0)` | | when `Properties[].Unknown4[].Unknown2` is 0 |
| `Properties[].Unknown4[].Unknown3(0).Unknown0` | 32 | float |
| `Properties[].Unknown4[].Unknown3(1)` | | when `Properties[].Unknown4[].Unknown2` is 1 |
| `Properties[].Unknown4[].Unknown3(1).Unknown0` | 32 | unsigned |
| `Properties[].Unknown4[].Unknown3(2)` | | when `Properties[].Unknown4[].Unknown2` is 2 |
| `Properties[].Unknown4[].Unknown3(2).Unknown0` | 32 | float |

## Client to server

### `0x07CC` Client07CC

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x07CC` | to server | unverified | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned |

### `0x07CE` Client07CE

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x07CE` | to server | unverified | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 14 | unsigned |
| `Unknown1` | 32 | unsigned |

### `0x07CF` Client07CF

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x07CF` | to server | unverified | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 14 | unsigned |

## Where the code lives

| Piece | Path |
|---|---|
| Message declarations | `Source/NexusTomorrow.Network.World/Message/Model/Reward/` |
| This page's generator | `Tools/NexusTomorrow.ProtocolReference/` |
