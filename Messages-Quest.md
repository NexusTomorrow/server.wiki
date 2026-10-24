![reference, committed](https://img.shields.io/badge/reference-committed-2ea44f) ![verified 2026-10-23](https://img.shields.io/badge/verified-2026--10--23-6e7781) [![dev c0cf87f](https://img.shields.io/badge/dev-c0cf87f-6e7781)](https://github.com/NexusTomorrow/server/commit/c0cf87f)

Every message in the Quest area: its opcode, direction, how far it is verified, and its fields.

> [!NOTE]
> Generated from the message declarations at dev `c0cf87f` by `Tools/NexusTomorrow.ProtocolReference`. Don't edit it by hand: change the declaration's documentation and regenerate.

## Server to client

### `0x012C` Server012C

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x012C` | server to client | unverified | | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 15 | unsigned |
| `Unknown1` | 32 | unsigned |
| `Unknown2` | 17 | unsigned |

### `0x0176` Server0176

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0176` | server to client | unverified | | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 18 | unsigned |
| `Unknown1` | 3 | unsigned |
| `Unknown2` | 32 | unsigned |
| `Unknown3` | 1 | unsigned |

### `0x0359` Server0359

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0359` | server to client | unverified | | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 14 | unsigned |
| `Unknown1 count` | 32 | unsigned |
| `Unknown1` | | array, counted by `Unknown1 count` |
| `Unknown1[].Unknown0` | 32 | unsigned; selects `Unknown1[].Unknown1` |
| `Unknown1[].Unknown1` | | union, selected by `Unknown1[].Unknown0` |
| `Unknown1[].Unknown1(0)` | | when `Unknown1[].Unknown0` is 0 |
| `Unknown1[].Unknown1(0).Unknown0` | 32 | unsigned |
| `Unknown1[].Unknown1(1)` | | when `Unknown1[].Unknown0` is 1 |
| `Unknown1[].Unknown1(1).Unknown0` | varies | wide string |
| `Unknown1[].Unknown1(3)` | | when `Unknown1[].Unknown0` is 3 |
| `Unknown1[].Unknown1(3).Unknown0` | 1 | unsigned |
| `Unknown1[].Unknown1(4)` | | when `Unknown1[].Unknown0` is 4 |
| `Unknown1[].Unknown1(4).Unknown0` | 18 | unsigned |
| `Unknown1[].Unknown1(5)` | | when `Unknown1[].Unknown0` is 5 |
| `Unknown1[].Unknown1(5).Unknown0` | 15 | unsigned |

### `0x035C` QuestStateChanged

Sets a quest's state in the client's log.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x035C` | server to client | purpose | | |

| Field | Bits | Encoding |
|---|---|---|
| `QuestId` | 15 | unsigned |
| `State` | 32 | unsigned |
| `Unknown2` | 32 | unsigned |

The client then raises QuestStateChanged, or ContractStateChanged when the quest's Quest2 flags carry 0x80000.

### `0x035F` Server035F

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x035F` | server to client | unverified | | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0 count` | 32 | unsigned |
| `Unknown0` | | array, counted by `Unknown0 count` |
| `Unknown0[].Unknown0` | 15 | unsigned |
| `Unknown0[].Unknown1` | 1 | unsigned |
| `Unknown1 count` | 32 | unsigned |
| `Unknown1` | | array, counted by `Unknown1 count` |
| `Unknown1[].Unknown0` | 15 | unsigned |
| `Unknown1[].Unknown1` | 4 | unsigned |
| `Unknown2 count` | 32 | unsigned |
| `Unknown2` | | array, counted by `Unknown2 count` |
| `Unknown2[].Unknown0` | 15 | unsigned |
| `Unknown2[].Unknown1` | 4 | unsigned |
| `Unknown2[].Unknown2` | 32 | unsigned |
| `Unknown2[].Unknown3` | 32 | unsigned |
| `Unknown2[].Unknown4` | 32 | unsigned; counts `Unknown2[].Unknown5`, `Unknown2[].Unknown7` |
| `Unknown2[].Unknown5` | | array, counted by `Unknown2[].Unknown4` |
| `Unknown2[].Unknown5[]` | 32 | unsigned |
| `Unknown2[].Unknown6` | 32 | unsigned |
| `Unknown2[].Unknown7` | | array, counted by `Unknown2[].Unknown4` |
| `Unknown2[].Unknown7[]` | 32 | unsigned |
| `Unknown3` | 64 | unsigned |

### `0x0361` QuestObjectiveUpdated

Sets the progress of one objective of a quest the client holds as active.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0361` | server to client | fields | | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `QuestId` | 15 | unsigned | The quest, as its Quest2 row id. |
| `ObjectiveIndex` | 32 | unsigned | The objective's position among the quest's objectives; the client ignores a position past the last. |
| `Progress` | 32 | unsigned | The objective's progress count. |

The client then raises QuestObjectiveUpdated, or ContractObjectiveUpdated when the quest's Quest2 flags carry 0x80000.

### `0x0362` QuestPeriodicReset

The client's trigger for its QuestPeriodicReset event.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0362` | server to client | purpose | | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 64 | unsigned |
| `Unknown1` | 4 | unsigned |

Only when `Unknown0` differs from the value the client holds does it act: it stores the value and raises QuestPeriodicReset with `Unknown1`'s four bits.

### `0x0363` DialogQuestShare

Offers the player a quest another unit shares.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0363` | server to client | fields | | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `SharingUnitId` | 32 | unsigned | The unit sharing the quest, by unit id. |
| `QuestId` | 15 | unsigned | The quest, as its Quest2 row id. |

For a quest it knows, the client raises Dialog_QuestShare with the quest and the sharing unit.

## Client to server

### `0x035A` QuestAbandon

Abandons a quest: the request the script call Quest:Abandon sends.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x035A` | client to server | fields | | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `QuestId` | 15 | unsigned | The quest, as its Quest2 row id. |

### `0x035B` QuestAccept

Accepts a quest: the request the script call Contract:Accept sends, among others.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x035B` | client to server | purpose | | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | | the fields below |
| `Unknown0.Location` | 9 | unsigned |
| `Unknown0.Slot` | 32 | unsigned |
| `QuestId` | 15 | unsigned |

For a quest the client's log holds in state 4 its senders send `QuestReaccept` instead.

### `0x035E` QuestSetIgnored

Sets whether a quest is ignored: the request the script call Quest:ToggleIgnored leads to.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x035E` | client to server | fields | | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `QuestId` | 15 | unsigned | The quest, as its Quest2 row id. |
| `Ignored` | 1 | unsigned | True to ignore the quest. |

The client sends it only for a quest it knows, and only when the value differs from whether its log holds the quest in state 7.

### `0x0364` QuestSetTracked

Sets whether a quest is tracked: the request the script calls Quest:SetTracked and Quest:ToggleTracked lead to.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0364` | client to server | fields | | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `QuestId` | 15 | unsigned | The quest, as its Quest2 row id. |
| `Tracked` | 1 | unsigned | True to track the quest. |

The client sends it only for a quest it holds as active. It sets its own tracked mark to match before sending, then raises QuestTrackedChanged.

### `0x0365` QuestReaccept

The accept request for a quest the client's log holds in state 4: sent in place of `QuestAccept` by each of its senders, the script call Contract:Accept among them.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0365` | client to server | fields | | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `QuestId` | 15 | unsigned | The quest, as its Quest2 row id. |

### `0x045E` AcceptSharedQuest

Answers a shared quest: the request the script calls Quest:AcceptShare and Quest:RejectShare send.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x045E` | client to server | fields | | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `Unknown0` | 15 | unsigned | The client gives this value no meaning. It always sends 0. |
| `Accepted` | 1 | unsigned | True from Quest:AcceptShare, false from Quest:RejectShare. |

Neither call names the quest.

### `0x045F` QuestShare

Shares a quest: the request the script call Quest:Share sends.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x045F` | client to server | fields | | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `QuestId` | 15 | unsigned | The quest, as its Quest2 row id. |

### `0x07A5` Client07A5

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x07A5` | client to server | unverified | | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned |

## Where the code lives

| Piece | Path |
|---|---|
| Message declarations | `Source/NexusTomorrow.Network.World/Message/Model/Quest/` |
| This page's generator | `Tools/NexusTomorrow.ProtocolReference/` |
