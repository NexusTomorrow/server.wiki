![reference, committed](https://img.shields.io/badge/reference-committed-2ea44f) ![verified 2026-10-23](https://img.shields.io/badge/verified-2026--10--23-6e7781) [![dev 5d51533](https://img.shields.io/badge/dev-5d51533-6e7781)](https://github.com/NexusTomorrow/server/commit/5d51533)

Every message in the AccountInventory area: its opcode, direction, how far it is verified, and its fields.

This area groups messages by the client feature they belong to; a message may sit here provisionally until its reading confirms the area. None is verified to its purpose yet, so this page claims nothing about what they do.

> [!NOTE]
> Generated from the message declarations at dev `5d51533` by `Tools/NexusTomorrow.ProtocolReference`. Don't edit it by hand: change the declaration's documentation and regenerate.

## Server to client

### `0x0918` Server0918

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0918` | server to client | unverified | | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 14 | unsigned |
| `Unknown1` | 32 | unsigned |

### `0x0966` Server0966

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0966` | server to client | unverified | | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0 count` | 32 | unsigned |
| `Unknown0` | | array, counted by `Unknown0 count` |
| `Unknown0[].Unknown0` | 5 | unsigned |
| `Unknown0[].Unknown1` | 64 | unsigned |

### `0x0968` Server0968

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0968` | server to client | unverified | | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0 count` | 32 | unsigned |
| `Unknown0` | | array, counted by `Unknown0 count` |
| `Unknown0[].Unknown0` | 32 | unsigned |
| `Unknown0[].Unknown1` | 32 | unsigned |

### `0x0969` Server0969

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0969` | server to client | unverified | | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0 count` | 32 | unsigned |
| `Unknown0` | | array, counted by `Unknown0 count` |
| `Unknown0[].Unknown0` | 32 | unsigned |
| `Unknown0[].Unknown1` | 32 | unsigned |

### `0x096A` Server096A

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x096A` | server to client | unverified | | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned |
| `Unknown1` | | the fields below |
| `Unknown1.Unknown0` | 64 | unsigned |
| `Unknown1.Unknown1` | 32 | unsigned |
| `Unknown1.Unknown2` | 5 | unsigned |
| `Unknown1.Unknown3` | 1 | unsigned |
| `Unknown1.Unknown4` | | the fields below |
| `Unknown1.Unknown4.RealmId` | 14 | unsigned |
| `Unknown1.Unknown4.Id` | 64 | unsigned |

### `0x096B` Server096B

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x096B` | server to client | unverified | | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned |
| `Unknown1 count` | 32 | unsigned |
| `Unknown1` | | array, counted by `Unknown1 count` |
| `Unknown1[].Unknown0` | 64 | unsigned |
| `Unknown1[].Unknown1` | 32 | unsigned |
| `Unknown1[].Unknown2` | 5 | unsigned |
| `Unknown1[].Unknown3` | 1 | unsigned |
| `Unknown1[].Unknown4` | | the fields below |
| `Unknown1[].Unknown4.RealmId` | 14 | unsigned |
| `Unknown1[].Unknown4.Id` | 64 | unsigned |

### `0x096C` Server096C

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x096C` | server to client | unverified | | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned |
| `Unknown1` | 64 | unsigned |

### `0x096D` Server096D

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x096D` | server to client | unverified | | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0 count` | 32 | unsigned |
| `Unknown0` | | array, counted by `Unknown0 count` |
| `Unknown0[].Unknown0` | 64 | unsigned |
| `Unknown0[].Unknown1` | 32 | unsigned |
| `Unknown0[].Unknown2` | 5 | unsigned |
| `Unknown0[].Unknown3` | 1 | unsigned |
| `Unknown0[].Unknown4` | | the fields below |
| `Unknown0[].Unknown4.RealmId` | 14 | unsigned |
| `Unknown0[].Unknown4.Id` | 64 | unsigned |

### `0x096E` Server096E

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x096E` | server to client | unverified | | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned |
| `Unknown1` | 32 | unsigned |
| `Unknown2` | 32 | unsigned |
| `Unknown3` | 32 | unsigned |
| `Unknown4` | 32 | unsigned |
| `Unknown5` | 32 | float |
| `Unknown6` | 3 | unsigned |

### `0x096F` Server096F

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x096F` | server to client | unverified | | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned |

### `0x0970` Server0970

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0970` | server to client | unverified | | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned |
| `Unknown1` | 32 | unsigned |

### `0x0971` Server0971

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0971` | server to client | unverified | | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 3 | unsigned |
| `Unknown1` | 32 | float |

### `0x0973` Server0973

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0973` | server to client | unverified | | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned |
| `Unknown1` | 32 | unsigned |

### `0x0974` Server0974

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0974` | server to client | unverified | | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | | the fields below |
| `Unknown0.Unknown0` | 32 | unsigned |
| `Unknown0.Unknown1` | 32 | unsigned |

### `0x0975` Server0975

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0975` | server to client | unverified | | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | | the fields below |
| `Unknown0.Unknown0` | 64 | unsigned |
| `Unknown0.Unknown1` | 32 | unsigned |
| `Unknown0.Unknown2` | 5 | unsigned |
| `Unknown0.Unknown3` | 1 | unsigned |
| `Unknown0.Unknown4` | | the fields below |
| `Unknown0.Unknown4.RealmId` | 14 | unsigned |
| `Unknown0.Unknown4.Id` | 64 | unsigned |

### `0x0976` Server0976

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0976` | server to client | unverified | | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | | the fields below |
| `Unknown0.Unknown0` | 64 | unsigned |
| `Unknown0.Unknown1` | 32 | unsigned |
| `Unknown0.Unknown2` | 64 | unsigned |
| `Unknown0.Unknown3` | varies | wide string |
| `Unknown0.Unknown4` | 32 | unsigned |
| `Unknown0.Unknown5` | | the fields below |
| `Unknown0.Unknown5.RealmId` | 14 | unsigned |
| `Unknown0.Unknown5.Id` | 64 | unsigned |
| `Unknown0.Unknown6` | 64 | unsigned |
| `Unknown0.Unknown7` | 5 | unsigned |
| `Unknown0.Unknown8` | 64 | unsigned |
| `Unknown0.Unknown9` | | the fields below |
| `Unknown0.Unknown9.RealmId` | 14 | unsigned |
| `Unknown0.Unknown9.Id` | 64 | unsigned |

### `0x0977` Server0977

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0977` | server to client | unverified | | |

| Field | Bits | Encoding |
|---|---|---|
| (none) | 0 | |

### `0x0979` Server0979

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0979` | server to client | unverified | | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0 count` | 32 | unsigned |
| `Unknown0` | | array, counted by `Unknown0 count` |
| `Unknown0[].Unknown0` | 64 | unsigned |
| `Unknown0[].Unknown1` | 32 | unsigned |
| `Unknown0[].Unknown2` | 64 | unsigned |
| `Unknown0[].Unknown3` | varies | wide string |
| `Unknown0[].Unknown4` | 32 | unsigned |
| `Unknown0[].Unknown5` | | the fields below |
| `Unknown0[].Unknown5.RealmId` | 14 | unsigned |
| `Unknown0[].Unknown5.Id` | 64 | unsigned |
| `Unknown0[].Unknown6` | 64 | unsigned |
| `Unknown0[].Unknown7` | 5 | unsigned |
| `Unknown0[].Unknown8` | 64 | unsigned |
| `Unknown0[].Unknown9` | | the fields below |
| `Unknown0[].Unknown9.RealmId` | 14 | unsigned |
| `Unknown0[].Unknown9.Id` | 64 | unsigned |

### `0x097C` Server097C

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x097C` | server to client | unverified | | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 64 | unsigned |

### `0x097D` Server097D

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x097D` | server to client | unverified | | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | varies | wide string |
| `Unknown1` | 1 | unsigned |

### `0x097E` Server097E

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x097E` | server to client | unverified | | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 64 | unsigned |
| `Unknown1` | 1 | unsigned |

### `0x097F` Server097F

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x097F` | server to client | unverified | | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 5 | unsigned |

## Client to server

### `0x0233` Client0233

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0233` | client to server | unverified | | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | varies | wide string |

### `0x0265` Client0265

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0265` | client to server | unverified | | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 64 | unsigned |
| `Unknown1` | 1 | unsigned |

### `0x026B` Client026B

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x026B` | client to server | unverified | | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | | the fields below |
| `Unknown0.RealmId` | 14 | unsigned |
| `Unknown0.Id` | 64 | unsigned |
| `Unknown1` | 64 | unsigned |
| `Unknown2` | 1 | unsigned |

### `0x03F1` Client03F1

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x03F1` | client to server | unverified | | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | varies | wide string |
| `Unknown1` | 64 | unsigned |
| `Unknown2` | 32 | unsigned |
| `Unknown3` | | the fields below |
| `Unknown3.RealmId` | 14 | unsigned |
| `Unknown3.Id` | 64 | unsigned |

### `0x03F2` Client03F2

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x03F2` | client to server | unverified | | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | varies | wide string |
| `Unknown1` | | the fields below |
| `Unknown1.RealmId` | 14 | unsigned |
| `Unknown1.Id` | 64 | unsigned |

### `0x0770` Client0770

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0770` | client to server | unverified | | |

| Field | Bits | Encoding |
|---|---|---|
| (none) | 0 | |

### `0x078F` Client078F

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x078F` | client to server | unverified | | |

| Field | Bits | Encoding |
|---|---|---|
| (none) | 0 | |

### `0x079E` Client079E

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x079E` | client to server | unverified | | |

| Field | Bits | Encoding |
|---|---|---|
| (none) | 0 | |

### `0x07C6` Client07C6

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x07C6` | client to server | unverified | | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | varies | wide string |

### `0x0839` Client0839

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0839` | client to server | unverified | | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 64 | unsigned |

## Where the code lives

| Piece | Path |
|---|---|
| Message declarations | `Source/NexusTomorrow.Network.World/Message/Model/AccountInventory/` |
| This page's generator | `Tools/NexusTomorrow.ProtocolReference/` |
