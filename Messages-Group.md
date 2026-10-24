![reference, committed](https://img.shields.io/badge/reference-committed-2ea44f) ![verified 2026-10-23](https://img.shields.io/badge/verified-2026--10--23-6e7781) [![dev c0cf87f](https://img.shields.io/badge/dev-c0cf87f-6e7781)](https://github.com/NexusTomorrow/server/commit/c0cf87f)

Every message in the Group area: its opcode, direction, how far it is verified, and its fields.

> [!NOTE]
> Generated from the message declarations at dev `c0cf87f` by `Tools/NexusTomorrow.ProtocolReference`. Don't edit it by hand: change the declaration's documentation and regenerate.

## Server to client

### `0x0405` GroupAdd

Adds a member to one of the player's groups.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0405` | server to client | purpose | | |

| Field | Bits | Encoding |
|---|---|---|
| `GroupId` | 64 | unsigned |
| `Unknown1` | 32 | unsigned |
| `Member` | | the fields below |
| `Member.Id` | | the fields below |
| `Member.Id.RealmId` | 14 | unsigned |
| `Member.Id.Id` | 64 | unsigned |
| `Member.Flags` | 32 | unsigned |
| `Member.Info` | | the fields below |
| `Member.Info.Name` | varies | wide string |
| `Member.Info.Unknown1` | 14 | unsigned |
| `Member.Info.RaceId` | 14 | unsigned |
| `Member.Info.ClassId` | 14 | unsigned |
| `Member.Info.Unknown4` | 2 | unsigned |
| `Member.Info.Level` | 7 | unsigned |
| `Member.Info.Unknown6` | 7 | unsigned |
| `Member.Info.PathType` | 3 | unsigned |
| `Member.Info.Unknown8` | 17 | unsigned |
| `Member.Info.Unknown9` | 16 | unsigned |
| `Member.Info.Unknown10[0]` | | the fields below |
| `Member.Info.Unknown10[0].Unknown0` | 16 | unsigned |
| `Member.Info.Unknown10[0].Unknown1` | 8 | unsigned |
| `Member.Info.Unknown10[1]` | | the fields below |
| `Member.Info.Unknown10[1].Unknown0` | 16 | unsigned |
| `Member.Info.Unknown10[1].Unknown1` | 8 | unsigned |
| `Member.Info.Unknown10[2]` | | the fields below |
| `Member.Info.Unknown10[2].Unknown0` | 16 | unsigned |
| `Member.Info.Unknown10[2].Unknown1` | 8 | unsigned |
| `Member.Info.Unknown10[3]` | | the fields below |
| `Member.Info.Unknown10[3].Unknown0` | 16 | unsigned |
| `Member.Info.Unknown10[3].Unknown1` | 8 | unsigned |
| `Member.Info.Unknown10[4]` | | the fields below |
| `Member.Info.Unknown10[4].Unknown0` | 16 | unsigned |
| `Member.Info.Unknown10[4].Unknown1` | 8 | unsigned |
| `Member.Info.MenteeId` | | the fields below |
| `Member.Info.MenteeId.RealmId` | 14 | unsigned |
| `Member.Info.MenteeId.Id` | 64 | unsigned |
| `Member.Info.Unknown12` | 32 | unsigned |
| `Member.Info.Unknown13` | 16 | unsigned |
| `Member.Info.Unknown14` | 16 | unsigned |
| `Member.Info.Unknown15` | 16 | unsigned |
| `Member.Info.Unknown16` | 16 | unsigned |
| `Member.Info.Unknown17` | 16 | unsigned |
| `Member.Info.Unknown18` | 16 | unsigned |
| `Member.Info.Unknown19` | 16 | unsigned |
| `Member.Info.Unknown20` | 16 | unsigned |
| `Member.Info.Unknown21` | 16 | unsigned |
| `Member.Info.Unknown22` | 16 | unsigned |
| `Member.Info.Unknown23` | 16 | unsigned |
| `Member.Info.Unknown24` | 16 | unsigned |
| `Member.Info.Unknown25` | 14 | unsigned |
| `Member.Info.Unknown26` | 15 | unsigned |
| `Member.Info.Unknown27` | 32 | unsigned |
| `Member.Info.Unknown28` | 32 | unsigned |
| `Member.Info.Unknown29` | 1 | unsigned |
| `Member.Info.Unknown30` | 32 | unsigned |
| `Member.Info.Unknown31` | 32 | unsigned |
| `Member.Info.Unknown32 count` | 32 | unsigned |
| `Member.Info.Unknown32` | | array, counted by `Member.Info.Unknown32 count` |
| `Member.Info.Unknown32[].Unknown0` | 15 | unsigned |
| `Member.Info.Unknown32[].Unknown1` | 16 | unsigned |
| `Member.Order` | 32 | unsigned |

For its current group the client raises Group_Add with the member's name.

### `0x0410` GroupFlagsChanged

Sets a group's flags.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0410` | server to client | fields | | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `GroupId` | 64 | unsigned | The group, by id. |
| `Unknown1` | 32 | unsigned | The client gives this value no meaning. |
| `Flags` | 32 | unsigned | The group's flags, stored whole. 0x2 makes it a raid (GroupLib.InRaid). 0x10 and 0x20 open and close join requests, and 0x40 and 0x80 open and close referrals, which GroupLib.GetJoinRequestMethod and GroupLib.GetReferralMethod report as a GroupLib.InvitationMethod. The client reads no meaning into 0x1. |

For its current group the client then raises Group_FlagsChanged.

### `0x0414` GroupInstanceDifficultyChanged

Sets a group's instance difficulty.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0414` | server to client | fields | | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `GroupId` | 64 | unsigned | The group, by id. |
| `Unknown1` | 32 | unsigned | The client gives this value no meaning. |
| `Difficulty` | 2 | unsigned | The group's instance difficulty, a GroupLib.Difficulty value (0 normal, 1 veteran), which GroupLib.GetInstanceDifficulty returns. |

The client stores it on whichever of its current and previous groups has the id.

### `0x041D` GroupInviteOutcome

Reports what became of a group invitation.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x041D` | server to client | fields | | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `Unknown0` | 64 | unsigned | The client gives this value no meaning. |
| `PlayerName` | varies | wide string | The player the invitation concerns, by name. |
| `Result` | 5 | unsigned | A GroupLib.Result value. On ExpiredInvitee (10) the client also drops the invitation it holds. |

The client raises Group_Invite_Result with the name and the result.

### `0x041F` GroupInvited

Invites the player to a group.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x041F` | server to client | purpose | | |

| Field | Bits | Encoding |
|---|---|---|
| `InviteId` | 64 | unsigned |
| `LeaderIndex` | 32 | unsigned |
| `InviterIndex` | 32 | unsigned |
| `Members count` | 32 | unsigned |
| `Members` | | array, counted by `Members count` |
| `Members[].Name` | varies | wide string |
| `Members[].Unknown1` | 14 | unsigned |
| `Members[].RaceId` | 14 | unsigned |
| `Members[].ClassId` | 14 | unsigned |
| `Members[].Unknown4` | 2 | unsigned |
| `Members[].Level` | 7 | unsigned |
| `Members[].Unknown6` | 7 | unsigned |
| `Members[].PathType` | 3 | unsigned |
| `Members[].Unknown8` | 17 | unsigned |
| `Members[].Unknown9` | 16 | unsigned |
| `Members[].Unknown10[0]` | | the fields below |
| `Members[].Unknown10[0].Unknown0` | 16 | unsigned |
| `Members[].Unknown10[0].Unknown1` | 8 | unsigned |
| `Members[].Unknown10[1]` | | the fields below |
| `Members[].Unknown10[1].Unknown0` | 16 | unsigned |
| `Members[].Unknown10[1].Unknown1` | 8 | unsigned |
| `Members[].Unknown10[2]` | | the fields below |
| `Members[].Unknown10[2].Unknown0` | 16 | unsigned |
| `Members[].Unknown10[2].Unknown1` | 8 | unsigned |
| `Members[].Unknown10[3]` | | the fields below |
| `Members[].Unknown10[3].Unknown0` | 16 | unsigned |
| `Members[].Unknown10[3].Unknown1` | 8 | unsigned |
| `Members[].Unknown10[4]` | | the fields below |
| `Members[].Unknown10[4].Unknown0` | 16 | unsigned |
| `Members[].Unknown10[4].Unknown1` | 8 | unsigned |
| `Members[].MenteeId` | | the fields below |
| `Members[].MenteeId.RealmId` | 14 | unsigned |
| `Members[].MenteeId.Id` | 64 | unsigned |
| `Members[].Unknown12` | 32 | unsigned |
| `Members[].Unknown13` | 16 | unsigned |
| `Members[].Unknown14` | 16 | unsigned |
| `Members[].Unknown15` | 16 | unsigned |
| `Members[].Unknown16` | 16 | unsigned |
| `Members[].Unknown17` | 16 | unsigned |
| `Members[].Unknown18` | 16 | unsigned |
| `Members[].Unknown19` | 16 | unsigned |
| `Members[].Unknown20` | 16 | unsigned |
| `Members[].Unknown21` | 16 | unsigned |
| `Members[].Unknown22` | 16 | unsigned |
| `Members[].Unknown23` | 16 | unsigned |
| `Members[].Unknown24` | 16 | unsigned |
| `Members[].Unknown25` | 14 | unsigned |
| `Members[].Unknown26` | 15 | unsigned |
| `Members[].Unknown27` | 32 | unsigned |
| `Members[].Unknown28` | 32 | unsigned |
| `Members[].Unknown29` | 1 | unsigned |
| `Members[].Unknown30` | 32 | unsigned |
| `Members[].Unknown31` | 32 | unsigned |
| `Members[].Unknown32 count` | 32 | unsigned |
| `Members[].Unknown32` | | array, counted by `Members[].Unknown32 count` |
| `Members[].Unknown32[].Unknown0` | 15 | unsigned |
| `Members[].Unknown32[].Unknown1` | 16 | unsigned |

The client keeps the invitation, which `GroupInviteAnswer` answers, and raises Group_Invited with the inviter's name.

### `0x0424` GroupJoinRequest

Tells the player that someone asks to join the group.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0424` | server to client | purpose | | |

| Field | Bits | Encoding |
|---|---|---|
| `RequestId` | 64 | unsigned |
| `Requester` | | the fields below |
| `Requester.Id` | | the fields below |
| `Requester.Id.RealmId` | 14 | unsigned |
| `Requester.Id.Id` | 64 | unsigned |
| `Requester.Flags` | 32 | unsigned |
| `Requester.Info` | | the fields below |
| `Requester.Info.Name` | varies | wide string |
| `Requester.Info.Unknown1` | 14 | unsigned |
| `Requester.Info.RaceId` | 14 | unsigned |
| `Requester.Info.ClassId` | 14 | unsigned |
| `Requester.Info.Unknown4` | 2 | unsigned |
| `Requester.Info.Level` | 7 | unsigned |
| `Requester.Info.Unknown6` | 7 | unsigned |
| `Requester.Info.PathType` | 3 | unsigned |
| `Requester.Info.Unknown8` | 17 | unsigned |
| `Requester.Info.Unknown9` | 16 | unsigned |
| `Requester.Info.Unknown10[0]` | | the fields below |
| `Requester.Info.Unknown10[0].Unknown0` | 16 | unsigned |
| `Requester.Info.Unknown10[0].Unknown1` | 8 | unsigned |
| `Requester.Info.Unknown10[1]` | | the fields below |
| `Requester.Info.Unknown10[1].Unknown0` | 16 | unsigned |
| `Requester.Info.Unknown10[1].Unknown1` | 8 | unsigned |
| `Requester.Info.Unknown10[2]` | | the fields below |
| `Requester.Info.Unknown10[2].Unknown0` | 16 | unsigned |
| `Requester.Info.Unknown10[2].Unknown1` | 8 | unsigned |
| `Requester.Info.Unknown10[3]` | | the fields below |
| `Requester.Info.Unknown10[3].Unknown0` | 16 | unsigned |
| `Requester.Info.Unknown10[3].Unknown1` | 8 | unsigned |
| `Requester.Info.Unknown10[4]` | | the fields below |
| `Requester.Info.Unknown10[4].Unknown0` | 16 | unsigned |
| `Requester.Info.Unknown10[4].Unknown1` | 8 | unsigned |
| `Requester.Info.MenteeId` | | the fields below |
| `Requester.Info.MenteeId.RealmId` | 14 | unsigned |
| `Requester.Info.MenteeId.Id` | 64 | unsigned |
| `Requester.Info.Unknown12` | 32 | unsigned |
| `Requester.Info.Unknown13` | 16 | unsigned |
| `Requester.Info.Unknown14` | 16 | unsigned |
| `Requester.Info.Unknown15` | 16 | unsigned |
| `Requester.Info.Unknown16` | 16 | unsigned |
| `Requester.Info.Unknown17` | 16 | unsigned |
| `Requester.Info.Unknown18` | 16 | unsigned |
| `Requester.Info.Unknown19` | 16 | unsigned |
| `Requester.Info.Unknown20` | 16 | unsigned |
| `Requester.Info.Unknown21` | 16 | unsigned |
| `Requester.Info.Unknown22` | 16 | unsigned |
| `Requester.Info.Unknown23` | 16 | unsigned |
| `Requester.Info.Unknown24` | 16 | unsigned |
| `Requester.Info.Unknown25` | 14 | unsigned |
| `Requester.Info.Unknown26` | 15 | unsigned |
| `Requester.Info.Unknown27` | 32 | unsigned |
| `Requester.Info.Unknown28` | 32 | unsigned |
| `Requester.Info.Unknown29` | 1 | unsigned |
| `Requester.Info.Unknown30` | 32 | unsigned |
| `Requester.Info.Unknown31` | 32 | unsigned |
| `Requester.Info.Unknown32 count` | 32 | unsigned |
| `Requester.Info.Unknown32` | | array, counted by `Requester.Info.Unknown32 count` |
| `Requester.Info.Unknown32[].Unknown0` | 15 | unsigned |
| `Requester.Info.Unknown32[].Unknown1` | 16 | unsigned |
| `Requester.Order` | 32 | unsigned |

The client keeps it as the pending request, which `GroupRequestAnswer` answers, and raises Group_JoinRequest with the requester's name.

### `0x0427` Server0427

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0427` | server to client | unverified | | |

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
| `Unknown1.Unknown8[].Id` | | the fields below |
| `Unknown1.Unknown8[].Id.RealmId` | 14 | unsigned |
| `Unknown1.Unknown8[].Id.Id` | 64 | unsigned |
| `Unknown1.Unknown8[].Flags` | 32 | unsigned |
| `Unknown1.Unknown8[].Info` | | the fields below |
| `Unknown1.Unknown8[].Info.Name` | varies | wide string |
| `Unknown1.Unknown8[].Info.Unknown1` | 14 | unsigned |
| `Unknown1.Unknown8[].Info.RaceId` | 14 | unsigned |
| `Unknown1.Unknown8[].Info.ClassId` | 14 | unsigned |
| `Unknown1.Unknown8[].Info.Unknown4` | 2 | unsigned |
| `Unknown1.Unknown8[].Info.Level` | 7 | unsigned |
| `Unknown1.Unknown8[].Info.Unknown6` | 7 | unsigned |
| `Unknown1.Unknown8[].Info.PathType` | 3 | unsigned |
| `Unknown1.Unknown8[].Info.Unknown8` | 17 | unsigned |
| `Unknown1.Unknown8[].Info.Unknown9` | 16 | unsigned |
| `Unknown1.Unknown8[].Info.Unknown10[0]` | | the fields below |
| `Unknown1.Unknown8[].Info.Unknown10[0].Unknown0` | 16 | unsigned |
| `Unknown1.Unknown8[].Info.Unknown10[0].Unknown1` | 8 | unsigned |
| `Unknown1.Unknown8[].Info.Unknown10[1]` | | the fields below |
| `Unknown1.Unknown8[].Info.Unknown10[1].Unknown0` | 16 | unsigned |
| `Unknown1.Unknown8[].Info.Unknown10[1].Unknown1` | 8 | unsigned |
| `Unknown1.Unknown8[].Info.Unknown10[2]` | | the fields below |
| `Unknown1.Unknown8[].Info.Unknown10[2].Unknown0` | 16 | unsigned |
| `Unknown1.Unknown8[].Info.Unknown10[2].Unknown1` | 8 | unsigned |
| `Unknown1.Unknown8[].Info.Unknown10[3]` | | the fields below |
| `Unknown1.Unknown8[].Info.Unknown10[3].Unknown0` | 16 | unsigned |
| `Unknown1.Unknown8[].Info.Unknown10[3].Unknown1` | 8 | unsigned |
| `Unknown1.Unknown8[].Info.Unknown10[4]` | | the fields below |
| `Unknown1.Unknown8[].Info.Unknown10[4].Unknown0` | 16 | unsigned |
| `Unknown1.Unknown8[].Info.Unknown10[4].Unknown1` | 8 | unsigned |
| `Unknown1.Unknown8[].Info.MenteeId` | | the fields below |
| `Unknown1.Unknown8[].Info.MenteeId.RealmId` | 14 | unsigned |
| `Unknown1.Unknown8[].Info.MenteeId.Id` | 64 | unsigned |
| `Unknown1.Unknown8[].Info.Unknown12` | 32 | unsigned |
| `Unknown1.Unknown8[].Info.Unknown13` | 16 | unsigned |
| `Unknown1.Unknown8[].Info.Unknown14` | 16 | unsigned |
| `Unknown1.Unknown8[].Info.Unknown15` | 16 | unsigned |
| `Unknown1.Unknown8[].Info.Unknown16` | 16 | unsigned |
| `Unknown1.Unknown8[].Info.Unknown17` | 16 | unsigned |
| `Unknown1.Unknown8[].Info.Unknown18` | 16 | unsigned |
| `Unknown1.Unknown8[].Info.Unknown19` | 16 | unsigned |
| `Unknown1.Unknown8[].Info.Unknown20` | 16 | unsigned |
| `Unknown1.Unknown8[].Info.Unknown21` | 16 | unsigned |
| `Unknown1.Unknown8[].Info.Unknown22` | 16 | unsigned |
| `Unknown1.Unknown8[].Info.Unknown23` | 16 | unsigned |
| `Unknown1.Unknown8[].Info.Unknown24` | 16 | unsigned |
| `Unknown1.Unknown8[].Info.Unknown25` | 14 | unsigned |
| `Unknown1.Unknown8[].Info.Unknown26` | 15 | unsigned |
| `Unknown1.Unknown8[].Info.Unknown27` | 32 | unsigned |
| `Unknown1.Unknown8[].Info.Unknown28` | 32 | unsigned |
| `Unknown1.Unknown8[].Info.Unknown29` | 1 | unsigned |
| `Unknown1.Unknown8[].Info.Unknown30` | 32 | unsigned |
| `Unknown1.Unknown8[].Info.Unknown31` | 32 | unsigned |
| `Unknown1.Unknown8[].Info.Unknown32 count` | 32 | unsigned |
| `Unknown1.Unknown8[].Info.Unknown32` | | array, counted by `Unknown1.Unknown8[].Info.Unknown32 count` |
| `Unknown1.Unknown8[].Info.Unknown32[].Unknown0` | 15 | unsigned |
| `Unknown1.Unknown8[].Info.Unknown32[].Unknown1` | 16 | unsigned |
| `Unknown1.Unknown8[].Order` | 32 | unsigned |
| `Unknown1.Unknown9` | | the fields below |
| `Unknown1.Unknown9.RealmId` | 14 | unsigned |
| `Unknown1.Unknown9.Id` | 64 | unsigned |
| `Unknown1.Unknown10` | 14 | unsigned |
| `Unknown1.Unknown11` | | the fields below |
| `Unknown1.Unknown11.Unknown0 count` | 32 | unsigned |
| `Unknown1.Unknown11.Unknown0` | | array, counted by `Unknown1.Unknown11.Unknown0 count` |
| `Unknown1.Unknown11.Unknown0[].Unknown0` | 32 | unsigned |
| `Unknown1.Unknown11.Unknown0[].Unknown1` | 32 | unsigned |

### `0x042A` GroupLeaderPhaseChanged

Tells the player that the group's leader has moved into another phase.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x042A` | server to client | purpose | | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned |
| `Unknown1` | 32 | unsigned |
| `Unknown2` | 1 | unsigned |

The client raises GroupLeaderPhaseChanged with the three fields.

### `0x042D` GroupLeft

Takes the player out of a group.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x042D` | server to client | fields | | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `GroupId` | 64 | unsigned | The group, by id. |
| `Reason` | 4 | unsigned | Why, a GroupLib.RemoveReason value. |

For its current group the client raises Group_Left with `Reason` and makes its previous group current.

### `0x042F` GroupLootRulesChanged

Sets a group's loot rules.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x042F` | server to client | fields | | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `GroupId` | 64 | unsigned | The group, by id. |
| `Unknown1` | 32 | unsigned | The client gives this value no meaning. |
| `NormalRule` | 3 | unsigned | The rule GroupLib.GetLootRules reports as eNormalRule. |
| `ThresholdRule` | 3 | unsigned | The rule GroupLib.GetLootRules reports as eThresholdRule. |
| `ThresholdQuality` | 4 | unsigned | The quality GroupLib.GetLootRules reports as eThresholdQuality. |
| `HarvestRule` | 2 | unsigned | The rule GroupLib.GetLootRules reports as eHarvestRule. |

For its current group the client then raises Group_LootRulesChanged.

### `0x0431` Server0431

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0431` | server to client | unverified | | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 64 | unsigned |
| `Unknown1 count` | 32 | unsigned |
| `Unknown1` | | array, counted by `Unknown1 count` |
| `Unknown1[].Unknown0` | 32 | unsigned |
| `Unknown1[].Unknown1` | 32 | unsigned |

### `0x0437` GroupMemberFlagsChanged

Sets a group member's flags.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0437` | server to client | fields | | |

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

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0438` | server to client | fields | | |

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

### `0x043A` GroupMentoringRangeWarning

Warns that a mentoring pair has moved out of range, or ends the warning.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x043A` | server to client | fields | | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `TimeUntilCancelled` | 32 | unsigned | How long the pair has to come back in range before mentoring ends, in milliseconds. |
| `TimerStopped` | 1 | unsigned | True when the countdown has stopped: the pair is back in range, or the time ran out. |

While the player is in a group, the client raises Group_MentorLeftAOI with the time in seconds and the flag.

### `0x0441` GroupMentoringChanged

Starts or ends a mentoring pair in the player's current group.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0441` | server to client | fields | | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `GroupId` | 64 | unsigned | The group, by id. |
| `Unknown1` | 32 | unsigned | The client gives this value no meaning. |
| `MentorId` | | the fields below | The member who mentors. |
| `MentorId.RealmId` | 14 | unsigned | The realm the id belongs to. |
| `MentorId.Id` | 64 | unsigned | The id within its realm. What it identifies, a character or a residence, depends on the member that holds it. |
| `MenteeId` | | the fields below | The member mentored. |
| `MenteeId.RealmId` | 14 | unsigned | The realm the id belongs to. |
| `MenteeId.Id` | 64 | unsigned | The id within its realm. What it identifies, a character or a residence, depends on the member that holds it. |
| `Ended` | 1 | unsigned | True when the mentor stops mentoring, false when it starts. |

When one starts, the client raises Group_MentorRelationship with the mentor and the mentee.

### `0x0443` GroupOperationResult

Reports the result of a group operation.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0443` | server to client | fields | | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `GroupId` | 64 | unsigned | The group, by id. |
| `MemberId` | | the fields below | The member the operation concerned. |
| `MemberId.RealmId` | 14 | unsigned | The realm the id belongs to. |
| `MemberId.Id` | 64 | unsigned | The id within its realm. What it identifies, a character or a residence, depends on the member that holds it. |
| `Result` | 6 | unsigned | A GroupLib.ActionResult value, the event's eResult. |

For its current group the client raises Group_Operation_Result with the member's name and the result.

### `0x0447` GroupMemberPromoted

Makes a member the group's leader.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0447` | server to client | fields | | |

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

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x044C` | server to client | fields | | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `GroupId` | 64 | unsigned | The group, by id. |
| `MemberId` | | the fields below | The member the event names as nMemberIdx. |
| `MemberId.RealmId` | 14 | unsigned | The realm the id belongs to. |
| `MemberId.Id` | 64 | unsigned | The id within its realm. What it identifies, a character or a residence, depends on the member that holds it. |
| `Message` | varies | wide string | The text the event passes as strMessage. |

The client raises Group_ReadyCheck and starts a timer of GameFormula row 1128's value (60000 when the row is missing).

### `0x044F` GroupReferral

Tells the player that a group member asks for another player to be invited.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x044F` | server to client | purpose | | |

| Field | Bits | Encoding |
|---|---|---|
| `RequestId` | 64 | unsigned |
| `Unknown1` | | the fields below |
| `Unknown1.RealmId` | 14 | unsigned |
| `Unknown1.Id` | 64 | unsigned |
| `TargetName` | varies | wide string |

The client keeps it as the pending request, which `GroupRequestAnswer` answers, and raises Group_Referral with the referred player's name.

### `0x0450` GroupRemove

Removes a member from one of the player's groups.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0450` | server to client | fields | | |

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

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0456` | server to client | fields | | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `Unknown0` | 64 | unsigned | The client gives this value no meaning. |
| `PlayerName` | varies | wide string | The name the event passes as strPlayerName. |
| `Result` | 5 | unsigned | A GroupLib.Result value, the event's eResult. |
| `IsJoin` | 1 | unsigned | The event's bIsJoin. |

The client raises Group_Request_Result with the three named fields.

### `0x045B` GroupUnitMarked

Places one of a group's target markers on a unit, or clears it.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x045B` | server to client | fields | | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `GroupId` | 64 | unsigned | The group, by id. |
| `MarkerId` | 32 | unsigned | The marker, a TargetMarker table id. |
| `UnitId` | 32 | unsigned | The unit marked, by unit id; 0 clears the marker. |

For its current or previous group the client moves the marker and raises Group_SetMark.

### `0x0462` GroupMaxSizeChanged

Sets a group's maximum size, which GroupLib.GetGroupMaxSize reports.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0462` | server to client | fields | | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `GroupId` | 64 | unsigned | The group, by id. |
| `Unknown1` | 32 | unsigned | The client gives this value no meaning. |
| `MaxSize` | 32 | unsigned | The maximum size. |

### `0x0466` GroupMemberStats

Updates a group member's level, vitals and path.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0466` | server to client | purpose | | |

| Field | Bits | Encoding |
|---|---|---|
| `GroupId` | 64 | unsigned |
| `MemberId` | | the fields below |
| `MemberId.RealmId` | 14 | unsigned |
| `MemberId.Id` | 64 | unsigned |
| `Level` | 7 | unsigned |
| `EffectiveLevel` | 7 | unsigned |
| `Unknown4` | 17 | unsigned |
| `Unknown5` | 16 | packed float |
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
| `Health` | 16 | packed float |
| `HealthMax` | 16 | packed float |
| `Shield` | 16 | packed float |
| `ShieldMax` | 16 | packed float |
| `InterruptArmor` | 16 | packed float |
| `InterruptArmorMax` | 16 | packed float |
| `Absorption` | 16 | packed float |
| `AbsorptionMax` | 16 | packed float |
| `Mana` | 16 | packed float |
| `ManaMax` | 16 | packed float |
| `HealingAbsorb` | 16 | packed float |
| `HealingAbsorbMax` | 16 | packed float |
| `Unknown19` | 32 | unsigned |
| `Unknown20` | 32 | unsigned |
| `PathType` | 3 | unsigned |

The client stores each field on the member, for whichever of its current and previous groups has the id, where GroupLib.GetGroupMember reports it. It stores a vital that GetGroupMember reports as a whole number with its fraction dropped.

### `0x0467` GroupMemberLocation

Updates where a group member is.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0467` | server to client | purpose | | |

| Field | Bits | Encoding |
|---|---|---|
| `GroupId` | 64 | unsigned |
| `MemberId` | | the fields below |
| `MemberId.RealmId` | 14 | unsigned |
| `MemberId.Id` | 64 | unsigned |
| `Unknown2` | 14 | unsigned |
| `Unknown3` | 15 | unsigned |
| `Unknown4` | 32 | unsigned |
| `Unknown5` | 32 | unsigned |
| `Unknown6` | 1 | unsigned |

The client stores the other fields on the member, for whichever of its current and previous groups has the id; one of them is a World table id, which decides whether GroupLib.GotoGroupInstance may be sent.

### `0x0600` Server0600

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0600` | server to client | unverified | | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | | the fields below |
| `Unknown0.RealmId` | 14 | unsigned |
| `Unknown0.Id` | 64 | unsigned |
| `Unknown1` | 32 | unsigned |

### `0x071A` RaidLockouts

Lists the player's raid lockouts.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x071A` | server to client | fields | | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `Lockouts count` | 32 | unsigned | |
| `Lockouts` | | array, counted by `Lockouts count` | The lockouts. |
| `Lockouts[].SavedInstanceId` | 64 | unsigned | The saved instance, by id. |
| `Lockouts[].WorldId` | 15 | unsigned | The instance's world, a World table id. |
| `Lockouts[].ExpiryTime` | 64 | unsigned | When the lockout ends, as a Windows file time. |
| `Lockouts[].DaysUntilReset` | 32 | float | How many days remain until the lockout ends. |
| `Lockouts[].PrimeLevel` | 32 | unsigned | The instance's prime level. |

The client raises RaidInfoResponse with one entry per lockout.

### `0x088C` Server088C

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x088C` | server to client | unverified | | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned |
| `Unknown1` | 1 | unsigned |
| `Unknown2` | 5 | unsigned |
| `Unknown3` | 32 | unsigned |

### `0x0936` UnitGroupChanged

Sets the group a unit belongs to.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0936` | server to client | fields | | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `UnitId` | 32 | unsigned | The unit, by unit id. |
| `GroupId` | 64 | unsigned | The unit's group, by id; 0 when it is in none. |

The client raises UnitGroupChanged with the unit; Unit.IsInYourGroup compares the unit's group with the player's current group.

## Client to server

### `0x0406` GroupSetFlags

Sets the group's flags: the request GroupLib.ConvertToRaid sends, among others.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0406` | client to server | fields | | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `GroupId` | 64 | unsigned | The player's current group, by id. |
| `Flags` | 32 | unsigned | The group's flags as the client asks for them, by bit as `Flags`. |

GroupLib.ConvertToRaid sends the group's flags with 0x2 set; GroupLib.SetJoinRequestMethod and GroupLib.SetReferralMethod send them with their pair of bits set from a GroupLib.InvitationMethod.

### `0x0408` GroupSetMemberFlags

Sets a group member's flags: the request GroupLib.SetReady sends, among others.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0408` | client to server | fields | | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `GroupId` | 64 | unsigned | The player's current group, by id. |
| `MemberId` | | the fields below | The member. |
| `MemberId.RealmId` | 14 | unsigned | The realm the id belongs to. |
| `MemberId.Id` | 64 | unsigned | The id within its realm. What it identifies, a character or a residence, depends on the member that holds it. |
| `Flags` | 32 | unsigned | The member's flags as the client asks for them, by bit as `Flags`. |
| `ChangedFlags` | 32 | unsigned | The bits that differ from the member's flags as the client holds them. |

GroupLib.SetReady sends the player's own member, with 0x800 (bReady) set or cleared and 0x4000 (bHasSetReady) set.

### `0x0411` GroupGoToInstance

Asks to go to the group's instance: the request GroupLib.GotoGroupInstance sends.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0411` | client to server | fields | | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `GroupId` | 64 | unsigned | The player's current group, by id. |

### `0x0412` GroupSetInstanceDifficulty

Sets the group's instance difficulty: the request GroupLib.SetInstanceDifficulty sends.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0412` | client to server | fields | | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `GroupId` | 64 | unsigned | The player's current group, by id. |
| `Difficulty` | 2 | unsigned | The difficulty asked for, a GroupLib.Difficulty value: 0 normal, 1 veteran. |

### `0x0416` GroupInvite

Invites a player to the group: the request GroupLib.Invite and Unit:InviteToGroup send.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0416` | client to server | fields | | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `PlayerName` | varies | wide string | The player: GroupLib.Invite's strPlayerName, or the unit's name. |
| `RealmName` | varies | wide string | GroupLib.Invite's strRealmName; Unit:InviteToGroup sends it empty. |

GroupLib.Invite's third argument, strMessage, is not sent.

### `0x041A` GroupInviteAnswer

Answers a group invitation: the request GroupLib.AcceptInvite and GroupLib.DeclineInvite send.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x041A` | client to server | purpose | | |

| Field | Bits | Encoding |
|---|---|---|
| `InviteId` | 64 | unsigned |
| `Accepted` | 1 | unsigned |
| `Unknown2` | 32 | unsigned |

### `0x0422` GroupJoin

Asks to join a player's group: the request GroupLib.Join sends.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0422` | client to server | fields | | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `PlayerName` | varies | wide string | The player whose group to join. |
| `RealmName` | varies | wide string | That player's realm, empty when the call gives none. |

The shipped add-ons call GroupLib.Join with the player's display name and the realm name.

### `0x0428` GroupKick

Asks to remove a member from the group: the request GroupLib.Kick sends.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0428` | client to server | fields | | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `GroupId` | 64 | unsigned | The player's current group, by id. |
| `MemberId` | | the fields below | The member to remove; the client never sends the player's own member. |
| `MemberId.RealmId` | 14 | unsigned | The realm the id belongs to. |
| `MemberId.Id` | 64 | unsigned | The id within its realm. What it identifies, a character or a residence, depends on the member that holds it. |

### `0x042B` GroupLeave

Leaves or disbands the player's current group: the request GroupLib.LeaveGroup and GroupLib.DisbandGroup send.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x042B` | client to server | fields | | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `GroupId` | 64 | unsigned | The player's current group, by id. |
| `Disband` | 1 | unsigned | True from GroupLib.DisbandGroup, false from GroupLib.LeaveGroup. |

### `0x042E` GroupSetLootRules

Sets the group's loot rules: the request GroupLib.SetLootRules sends.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x042E` | client to server | fields | | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `GroupId` | 64 | unsigned | The player's current group, by id. |
| `NormalRule` | 3 | unsigned | The rule GroupLib.GetLootRules reports as eNormalRule. |
| `ThresholdRule` | 3 | unsigned | The rule GroupLib.GetLootRules reports as eThresholdRule. |
| `ThresholdQuality` | 4 | unsigned | The quality GroupLib.GetLootRules reports as eThresholdQuality. |
| `HarvestRule` | 2 | unsigned | The rule GroupLib.GetLootRules reports as eHarvestRule. |

The shipped add-ons call it with the four rules GroupLib.GetLootRules reports, in this order.

### `0x0439` GroupCloseMentoringRangeWarning

Dismisses the warning that a mentoring pair is out of range: the request GroupLib.CloseMentoringAOIDialog sends.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0439` | client to server | fields | | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `GroupId` | 64 | unsigned | The player's current group, by id. |
| `PlayerId` | | the fields below | The player's own member. |
| `PlayerId.RealmId` | 14 | unsigned | The realm the id belongs to. |
| `PlayerId.Id` | 64 | unsigned | The id within its realm. What it identifies, a character or a residence, depends on the member that holds it. |

### `0x043B` GroupCancelMentoring

Asks to stop mentoring: the request GroupLib.CancelMentoring sends.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x043B` | client to server | fields | | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `GroupId` | 64 | unsigned | The player's current group, by id. |

### `0x043E` GroupAcceptMentoring

Asks to mentor a group member: the request GroupLib.AcceptMentoring sends.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x043E` | client to server | fields | | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `GroupId` | 64 | unsigned | The player's current group, by id. |
| `MenteeId` | | the fields below | The member to mentor. |
| `MenteeId.RealmId` | 14 | unsigned | The realm the id belongs to. |
| `MenteeId.Id` | 64 | unsigned | The id within its realm. What it identifies, a character or a residence, depends on the member that holds it. |

The client sends it only for a member who is not the player and not already the player's mentee.

### `0x0446` GroupPromote

Asks to make a member the group's leader: the request GroupLib.Promote sends.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0446` | client to server | fields | | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `GroupId` | 64 | unsigned | The player's current group, by id. |
| `MemberId` | | the fields below | The member to promote; the client never sends the player's own member. |
| `MemberId.RealmId` | 14 | unsigned | The realm the id belongs to. |
| `MemberId.Id` | 64 | unsigned | The id within its realm. What it identifies, a character or a residence, depends on the member that holds it. |

### `0x044A` GroupStartReadyCheck

Starts a ready check: the request GroupLib.ReadyCheck sends.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x044A` | client to server | fields | | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `GroupId` | 64 | unsigned | The player's current group, by id. |
| `Message` | varies | wide string | The script call's message. |

The client sends it only while no ready check is running.

### `0x0453` GroupRequestAnswer

Answers a request to join the group: the request GroupLib.AcceptRequest and GroupLib.DenyRequest send.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0453` | client to server | fields | | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `RequestId` | 64 | unsigned | The request's id, as the request gave it. |
| `Accepted` | 1 | unsigned | True from GroupLib.AcceptRequest, false from GroupLib.DenyRequest. |
| `RequesterName` | varies | wide string | The name the request carried: the player asking to join, or the player referred. |
| `IsJoinRequest` | 1 | unsigned | True when it answers a `GroupJoinRequest`, false when it answers a `GroupReferral`. |

It answers the pending request the client keeps from the last `GroupJoinRequest` or `GroupReferral`, whose other fields it sends back unchanged.

## Where the code lives

| Piece | Path |
|---|---|
| Message declarations | `Source/NexusTomorrow.Network.World/Message/Model/Group/` |
| This page's generator | `Tools/NexusTomorrow.ProtocolReference/` |
