![reference, committed](https://img.shields.io/badge/reference-committed-2ea44f) ![verified 2026-10-23](https://img.shields.io/badge/verified-2026--10--23-6e7781) [![bootstrap b094213](https://img.shields.io/badge/bootstrap-b094213-6e7781)](https://github.com/NexusTomorrow/server/commit/b094213)

Every message in the Group area: its opcode, direction, how far it is verified, and its fields.

> [!NOTE]
> Generated from the message declarations at bootstrap `b094213` by `Tools/NexusTomorrow.ProtocolReference`. Don't edit it by hand: change the declaration's documentation and regenerate.

## Server to client

### `0x0405` GroupAdd

Adds a member to one of the player's groups.

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0405` | server to client | purpose |

| Field | Bits | Encoding |
|---|---|---|
| `GroupId` | 64 | unsigned |
| `Unknown1` | 32 | unsigned |
| `Member` | | the fields below |
| `Member.Unknown0` | | the fields below |
| `Member.Unknown0.RealmId` | 14 | unsigned |
| `Member.Unknown0.Id` | 64 | unsigned |
| `Member.Unknown1` | 32 | unsigned |
| `Member.Unknown2` | | the fields below |
| `Member.Unknown2.Unknown0` | varies | wide string |
| `Member.Unknown2.Unknown1` | 14 | unsigned |
| `Member.Unknown2.Unknown2` | 8 | unsigned |
| `Member.Unknown2.Unknown3` | 6 | unsigned |
| `Member.Unknown2.Unknown4` | 8 | unsigned |
| `Member.Unknown2.Unknown5` | 6 | unsigned |
| `Member.Unknown2.Unknown6` | 2 | unsigned |
| `Member.Unknown2.Unknown7` | 7 | unsigned |
| `Member.Unknown2.Unknown8` | 7 | unsigned |
| `Member.Unknown2.Unknown9` | 3 | unsigned |
| `Member.Unknown2.Unknown10` | 17 | unsigned |
| `Member.Unknown2.Unknown11` | 16 | unsigned |
| `Member.Unknown2.Unknown12[0]` | | the fields below |
| `Member.Unknown2.Unknown12[0].Unknown0` | 16 | unsigned |
| `Member.Unknown2.Unknown12[0].Unknown1` | 8 | unsigned |
| `Member.Unknown2.Unknown12[1]` | | the fields below |
| `Member.Unknown2.Unknown12[1].Unknown0` | 16 | unsigned |
| `Member.Unknown2.Unknown12[1].Unknown1` | 8 | unsigned |
| `Member.Unknown2.Unknown12[2]` | | the fields below |
| `Member.Unknown2.Unknown12[2].Unknown0` | 16 | unsigned |
| `Member.Unknown2.Unknown12[2].Unknown1` | 8 | unsigned |
| `Member.Unknown2.Unknown12[3]` | | the fields below |
| `Member.Unknown2.Unknown12[3].Unknown0` | 16 | unsigned |
| `Member.Unknown2.Unknown12[3].Unknown1` | 8 | unsigned |
| `Member.Unknown2.Unknown12[4]` | | the fields below |
| `Member.Unknown2.Unknown12[4].Unknown0` | 16 | unsigned |
| `Member.Unknown2.Unknown12[4].Unknown1` | 8 | unsigned |
| `Member.Unknown2.Unknown13` | | the fields below |
| `Member.Unknown2.Unknown13.RealmId` | 14 | unsigned |
| `Member.Unknown2.Unknown13.Id` | 64 | unsigned |
| `Member.Unknown2.Unknown14` | 32 | unsigned |
| `Member.Unknown2.Unknown15` | 16 | unsigned |
| `Member.Unknown2.Unknown16` | 16 | unsigned |
| `Member.Unknown2.Unknown17` | 16 | unsigned |
| `Member.Unknown2.Unknown18` | 16 | unsigned |
| `Member.Unknown2.Unknown19` | 16 | unsigned |
| `Member.Unknown2.Unknown20` | 16 | unsigned |
| `Member.Unknown2.Unknown21` | 16 | unsigned |
| `Member.Unknown2.Unknown22` | 16 | unsigned |
| `Member.Unknown2.Unknown23` | 16 | unsigned |
| `Member.Unknown2.Unknown24` | 16 | unsigned |
| `Member.Unknown2.Unknown25` | 16 | unsigned |
| `Member.Unknown2.Unknown26` | 16 | unsigned |
| `Member.Unknown2.Unknown27` | 14 | unsigned |
| `Member.Unknown2.Unknown28` | 15 | unsigned |
| `Member.Unknown2.Unknown29` | 32 | unsigned |
| `Member.Unknown2.Unknown30` | 32 | unsigned |
| `Member.Unknown2.Unknown31` | 1 | unsigned |
| `Member.Unknown2.Unknown32` | 32 | unsigned |
| `Member.Unknown2.Unknown33` | 32 | unsigned |
| `Member.Unknown2.Unknown34 count` | 32 | unsigned |
| `Member.Unknown2.Unknown34` | | array, counted by `Member.Unknown2.Unknown34 count` |
| `Member.Unknown2.Unknown34[].Unknown0` | 15 | unsigned |
| `Member.Unknown2.Unknown34[].Unknown1` | 16 | unsigned |
| `Member.Unknown3` | 32 | unsigned |

For its current group the client raises Group_Add with the member's name.

### `0x0410` GroupFlagsChanged

Sets a group's flags.

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0410` | server to client | purpose |

| Field | Bits | Encoding |
|---|---|---|
| `GroupId` | 64 | unsigned |
| `Unknown1` | 32 | unsigned |
| `Flags` | 32 | unsigned |

For its current group the client then raises Group_FlagsChanged.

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
| `Unknown3[].Unknown13.RealmId` | 14 | unsigned |
| `Unknown3[].Unknown13.Id` | 64 | unsigned |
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
| `Unknown1.Unknown0.RealmId` | 14 | unsigned |
| `Unknown1.Unknown0.Id` | 64 | unsigned |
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
| `Unknown1.Unknown2.Unknown13.RealmId` | 14 | unsigned |
| `Unknown1.Unknown2.Unknown13.Id` | 64 | unsigned |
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
| `Unknown0.RealmId` | 14 | unsigned |
| `Unknown0.Id` | 64 | unsigned |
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
| `Unknown1.Unknown8[].Unknown0.RealmId` | 14 | unsigned |
| `Unknown1.Unknown8[].Unknown0.Id` | 64 | unsigned |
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
| `Unknown1.Unknown8[].Unknown2.Unknown13.RealmId` | 14 | unsigned |
| `Unknown1.Unknown8[].Unknown2.Unknown13.Id` | 64 | unsigned |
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
| `Unknown1.Unknown9.RealmId` | 14 | unsigned |
| `Unknown1.Unknown9.Id` | 64 | unsigned |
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

### `0x042D` GroupLeft

Takes the player out of a group.

| Opcode | Direction | Verified to |
|---|---|---|
| `0x042D` | server to client | fields |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `GroupId` | 64 | unsigned | The group, by id. |
| `Reason` | 4 | unsigned | Why, a GroupLib.RemoveReason value. |

For its current group the client raises Group_Left with `Reason` and makes its previous group current.

### `0x042F` GroupLootRulesChanged

Sets a group's loot rules.

| Opcode | Direction | Verified to |
|---|---|---|
| `0x042F` | server to client | fields |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `GroupId` | 64 | unsigned | The group, by id. |
| `Unknown1` | 32 | unsigned | The client gives this value no meaning. |
| `NormalRule` | 3 | unsigned | The rule GroupLib.GetLootRules reports as eNormalRule. |
| `ThresholdRule` | 3 | unsigned | The rule GroupLib.GetLootRules reports as eThresholdRule. |
| `ThresholdQuality` | 4 | unsigned | The quality GroupLib.GetLootRules reports as eThresholdQuality. |
| `HarvestRule` | 2 | unsigned | The rule GroupLib.GetLootRules reports as eHarvestRule. |

For its current group the client then raises Group_LootRulesChanged.

### `0x0437` GroupMemberFlagsChanged

Sets a group member's flags.

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0437` | server to client | fields |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `GroupId` | 64 | unsigned | The group, by id. |
| `Unknown1` | 32 | unsigned | The client gives this value no meaning. |
| `MemberId` | | the fields below | The member. |
| `MemberId.RealmId` | 14 | unsigned | The realm the id belongs to. |
| `MemberId.Id` | 64 | unsigned | The id within its realm. What it identifies, a character or a residence, depends on the member that holds it. |
| `Flags` | 32 | unsigned | The member's flags, by bit under the names the event's tFlags uses: 0x2 bCanInvite, 0x4 bCanKick, 0x8 bDisconnected, 0x10 bPending, 0x20 bTank, 0x40 bHealer, 0x80 bDPS, 0x100 bMainTank, 0x200 bMainAssist, 0x400 bRaidAssistant, 0x800 bReady, 0x1000 bRoleLocked, 0x2000 bCanMark, 0x4000 bHasSetReady. |
| `IsFromPromotion` | 1 | unsigned | Passed to the event as bIsFromPromotion. |

For its current group the client raises Group_MemberFlagsChanged with the member, `IsFromPromotion` and the changed flags by name, when any changed.

### `0x0438` GroupMemberOrderChanged

Sets the order of a group's members.

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0438` | server to client | fields |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `GroupId` | 64 | unsigned | The group, by id. |
| `Unknown1` | 32 | unsigned | The client gives this value no meaning. |
| `MemberCount` | 32 | unsigned; counts `MemberIds`, `Orders` | How many members the two lists hold. |
| `MemberIds` | | array, counted by `MemberCount` | The members, by id. |
| `MemberIds[].RealmId` | 14 | unsigned | The realm the id belongs to. |
| `MemberIds[].Id` | 64 | unsigned | The id within its realm. What it identifies, a character or a residence, depends on the member that holds it. |
| `Orders` | | array, counted by `MemberCount` | Each member's order, in the same position; GroupLib.GetGroupMember reports it plus one as nOrder. |
| `Orders[]` | 32 | unsigned | |

For its current group the client then raises Group_MemberOrderChanged.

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
| `Unknown1.RealmId` | 14 | unsigned |
| `Unknown1.Id` | 64 | unsigned |
| `Unknown2` | 6 | unsigned |

### `0x0447` GroupMemberPromoted

Makes a member the group's leader.

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0447` | server to client | fields |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `GroupId` | 64 | unsigned | The group, by id. |
| `Unknown1` | 32 | unsigned | The client gives this value no meaning. |
| `LeaderId` | | the fields below | The new leader. |
| `LeaderId.RealmId` | 14 | unsigned | The realm the id belongs to. |
| `LeaderId.Id` | 64 | unsigned | The id within its realm. What it identifies, a character or a residence, depends on the member that holds it. |

The client clears the old leader's mark and marks the new one; for its current group it raises Group_MemberPromoted with the new leader's name and whether that is the player.

### `0x044C` GroupReadyCheck

Starts a ready check in the player's current group.

| Opcode | Direction | Verified to |
|---|---|---|
| `0x044C` | server to client | fields |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `GroupId` | 64 | unsigned | The group, by id. |
| `MemberId` | | the fields below | The member the event names as nMemberIdx. |
| `MemberId.RealmId` | 14 | unsigned | The realm the id belongs to. |
| `MemberId.Id` | 64 | unsigned | The id within its realm. What it identifies, a character or a residence, depends on the member that holds it. |
| `Message` | varies | wide string | The text the event passes as strMessage. |

The client raises Group_ReadyCheck and starts a timer of GameFormula row 1128's value (60000 when the row is missing).

### `0x044F` Server044F

| Opcode | Direction | Verified to |
|---|---|---|
| `0x044F` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 64 | unsigned |
| `Unknown1` | | the fields below |
| `Unknown1.RealmId` | 14 | unsigned |
| `Unknown1.Id` | 64 | unsigned |
| `Unknown2` | varies | wide string |

### `0x0450` GroupRemove

Removes a member from one of the player's groups.

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0450` | server to client | fields |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `GroupId` | 64 | unsigned | The group, by id. |
| `Unknown1` | 32 | unsigned | The client gives this value no meaning. |
| `MemberId` | | the fields below | The member to remove. |
| `MemberId.RealmId` | 14 | unsigned | The realm the id belongs to. |
| `MemberId.Id` | 64 | unsigned | The id within its realm. What it identifies, a character or a residence, depends on the member that holds it. |
| `Reason` | 4 | unsigned | Why, a GroupLib.RemoveReason value. |

For its current group the client raises Group_Remove with the member's name and `Reason`.

### `0x0456` GroupRequestResult

Reports how the server processed a request to join a group.

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0456` | server to client | fields |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `Unknown0` | 64 | unsigned | The client gives this value no meaning. |
| `PlayerName` | varies | wide string | The name the event passes as strPlayerName. |
| `Result` | 5 | unsigned | A GroupLib.Result value, the event's eResult. |
| `IsJoin` | 1 | unsigned | The event's bIsJoin. |

The client raises Group_Request_Result with the three named fields.

### `0x045B` Server045B

| Opcode | Direction | Verified to |
|---|---|---|
| `0x045B` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 64 | unsigned |
| `Unknown1` | 32 | unsigned |
| `Unknown2` | 32 | unsigned |

### `0x0462` GroupMaxSizeChanged

Sets a group's maximum size, which GroupLib.GetGroupMaxSize reports.

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0462` | server to client | fields |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `GroupId` | 64 | unsigned | The group, by id. |
| `Unknown1` | 32 | unsigned | The client gives this value no meaning. |
| `MaxSize` | 32 | unsigned | The maximum size. |

### `0x0466` Server0466

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0466` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 64 | unsigned |
| `Unknown1` | | the fields below |
| `Unknown1.RealmId` | 14 | unsigned |
| `Unknown1.Id` | 64 | unsigned |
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
| `Unknown1.RealmId` | 14 | unsigned |
| `Unknown1.Id` | 64 | unsigned |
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
| `Unknown0.RealmId` | 14 | unsigned |
| `Unknown0.Id` | 64 | unsigned |
| `Unknown1` | | the fields below |
| `Unknown1.RealmId` | 14 | unsigned |
| `Unknown1.Id` | 64 | unsigned |
| `Unknown2` | 32 | unsigned |

### `0x0600` Server0600

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0600` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | | the fields below |
| `Unknown0.RealmId` | 14 | unsigned |
| `Unknown0.Id` | 64 | unsigned |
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

### `0x0406` GroupSetFlags

Sets the group's flags: the request GroupLib.ConvertToRaid sends, among others.

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0406` | client to server | purpose |

| Field | Bits | Encoding |
|---|---|---|
| `GroupId` | 64 | unsigned |
| `Flags` | 32 | unsigned |

GroupLib.ConvertToRaid sends the group's flags with 0x2 set.

### `0x0408` GroupSetMemberFlags

Sets a group member's flags: the request GroupLib.SetReady sends, among others.

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0408` | client to server | fields |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `GroupId` | 64 | unsigned | The player's current group, by id. |
| `MemberId` | | the fields below | The member. |
| `MemberId.RealmId` | 14 | unsigned | The realm the id belongs to. |
| `MemberId.Id` | 64 | unsigned | The id within its realm. What it identifies, a character or a residence, depends on the member that holds it. |
| `Flags` | 32 | unsigned | The member's flags as the client asks for them, by bit as `Flags`. |
| `ChangedFlags` | 32 | unsigned | The bits that differ from the member's flags as the client holds them. |

GroupLib.SetReady sends the player's own member, with 0x800 (bReady) set or cleared and 0x4000 (bHasSetReady) set.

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

### `0x0416` GroupInvite

Invites a player to the group: the request GroupLib.Invite and Unit:InviteToGroup send.

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0416` | client to server | fields |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `PlayerName` | varies | wide string | The player: GroupLib.Invite's strPlayerName, or the unit's name. |
| `RealmName` | varies | wide string | GroupLib.Invite's strRealmName; Unit:InviteToGroup sends it empty. |

GroupLib.Invite's third argument, strMessage, is not sent.

### `0x041A` GroupInviteAnswer

Answers a group invitation: the request GroupLib.AcceptInvite and GroupLib.DeclineInvite send.

| Opcode | Direction | Verified to |
|---|---|---|
| `0x041A` | client to server | purpose |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 64 | unsigned |
| `Accepted` | 1 | unsigned |
| `Unknown2` | 32 | unsigned |

### `0x0422` GroupJoin

Asks to join a player's group: the request GroupLib.Join sends.

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0422` | client to server | fields |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `PlayerName` | varies | wide string | The player whose group to join. |
| `RealmName` | varies | wide string | That player's realm, empty when the call gives none. |

The shipped add-ons call it as GroupLib.Join(strDisplayName, strRealmName).

### `0x0428` Client0428

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0428` | client to server | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 64 | unsigned |
| `Unknown1` | | the fields below |
| `Unknown1.RealmId` | 14 | unsigned |
| `Unknown1.Id` | 64 | unsigned |

### `0x042B` GroupLeave

Leaves or disbands the player's current group: the request GroupLib.LeaveGroup and GroupLib.DisbandGroup send.

| Opcode | Direction | Verified to |
|---|---|---|
| `0x042B` | client to server | fields |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `GroupId` | 64 | unsigned | The player's current group, by id. |
| `Disband` | 1 | unsigned | True from GroupLib.DisbandGroup, false from GroupLib.LeaveGroup. |

### `0x042E` GroupSetLootRules

Sets the group's loot rules: the request GroupLib.SetLootRules sends.

| Opcode | Direction | Verified to |
|---|---|---|
| `0x042E` | client to server | fields |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `GroupId` | 64 | unsigned | The player's current group, by id. |
| `NormalRule` | 3 | unsigned | The rule GroupLib.GetLootRules reports as eNormalRule. |
| `ThresholdRule` | 3 | unsigned | The rule GroupLib.GetLootRules reports as eThresholdRule. |
| `ThresholdQuality` | 4 | unsigned | The quality GroupLib.GetLootRules reports as eThresholdQuality. |
| `HarvestRule` | 2 | unsigned | The rule GroupLib.GetLootRules reports as eHarvestRule. |

The shipped add-ons call it with the four rules GroupLib.GetLootRules reports, in this order.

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
| `Unknown1.RealmId` | 14 | unsigned |
| `Unknown1.Id` | 64 | unsigned |

### `0x044A` GroupStartReadyCheck

Starts a ready check: the request GroupLib.ReadyCheck sends.

| Opcode | Direction | Verified to |
|---|---|---|
| `0x044A` | client to server | fields |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `GroupId` | 64 | unsigned | The player's current group, by id. |
| `Message` | varies | wide string | The script call's message. |

The client sends it only while no ready check is running.

### `0x0453` GroupRequestAnswer

Answers a request to join the group: the request GroupLib.AcceptRequest and GroupLib.DenyRequest send.

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0453` | client to server | purpose |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 64 | unsigned |
| `Accepted` | 1 | unsigned |
| `Unknown2` | varies | wide string |
| `Unknown3` | 1 | unsigned |

## Where the code lives

| Piece | Path |
|---|---|
| Message declarations | `Source/NexusTomorrow.Network.World/Message/Model/Group/` |
| This page's generator | `Tools/NexusTomorrow.ProtocolReference/` |
