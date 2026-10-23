![reference, committed](https://img.shields.io/badge/reference-committed-2ea44f) ![verified 2026-10-23](https://img.shields.io/badge/verified-2026--10--23-6e7781) [![dev 6ed4a19](https://img.shields.io/badge/dev-6ed4a19-6e7781)](https://github.com/NexusTomorrow/server/commit/6ed4a19)

Every message in the Chat area: its opcode, direction, how far it is verified, and its fields.

> [!NOTE]
> Generated from the message declarations at dev `6ed4a19` by `Tools/NexusTomorrow.ProtocolReference`. Don't edit it by hand: change the declaration's documentation and regenerate.

## Server to client

### `0x01B5` ChatChannelActionNotice

Reports an action taken in a chat channel.

| Opcode | Direction | Verified to |
|---|---|---|
| `0x01B5` | server to client | fields |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `Channel` | | the fields below | The channel. |
| `Channel.Type` | 14 | unsigned | The channel's type, an id in the ChatChannel table. |
| `Channel.Id` | 64 | unsigned | The channel's id among the channels of its type. |
| `ActorName` | varies | wide string | The player who acted, by name. |
| `TargetName` | varies | wide string | The player acted on, by name. |
| `Action` | 4 | unsigned | What happened, a ChatChannelAction value. |

The client raises ChatAction with the channel, the action, the actor and the target.

### `0x01B7` ChatChannelFlagsChanged

Sets the player's standing in a chat channel.

| Opcode | Direction | Verified to |
|---|---|---|
| `0x01B7` | server to client | fields |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `Channel` | | the fields below | The channel. |
| `Channel.Type` | 14 | unsigned | The channel's type, an id in the ChatChannel table. |
| `Channel.Id` | 64 | unsigned | The channel's id among the channels of its type. |
| `Flags` | 32 | unsigned | The player's standing in the channel: bit 0 owner, bit 1 moderator. |

The client raises ChatFlag.

### `0x01BB` ChatJoinChannelResult

Reports the result of joining a chat channel.

| Opcode | Direction | Verified to |
|---|---|---|
| `0x01BB` | server to client | fields |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `Unknown0` | 14 | unsigned | The client gives this value no meaning. |
| `ChannelName` | varies | wide string | The channel, by name. |
| `Result` | 5 | unsigned | The result, which the client passes to ChatJoinResult. |

The client raises ChatJoinResult with the name and the result.

### `0x01BC` ChatChannelJoined

Adds a chat channel the player has joined.

| Opcode | Direction | Verified to |
|---|---|---|
| `0x01BC` | server to client | fields |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `Channel` | | the fields below | The channel. |
| `Channel.Type` | 14 | unsigned | The channel's type, an id in the ChatChannel table. |
| `Channel.Id` | 64 | unsigned | The channel's id among the channels of its type. |
| `Name` | varies | wide string | A custom channel's name. |
| `Unknown2` | 32 | unsigned | The client gives this value no meaning. |
| `Flags` | 32 | unsigned | The player's standing in a custom channel, by bit as `Flags`. |
| `Order` | 32 | unsigned | The channel's number, as `Order` asked for it. |

The client takes the channel only when its ChatChannel row allows it, names a zone channel after the zone, and raises ChatJoin.

### `0x01BF` ChatChannelLeft

Takes the player out of a chat channel.

| Opcode | Direction | Verified to |
|---|---|---|
| `0x01BF` | server to client | fields |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `Channel` | | the fields below | The channel. |
| `Channel.Type` | 14 | unsigned | The channel's type, an id in the ChatChannel table. |
| `Channel.Id` | 64 | unsigned | The channel's id among the channels of its type. |
| `Reason` | 2 | unsigned | Why, a ChatChannelLeaveReason value: 1 kicked, 2 banned. |

For a channel the player may leave, the client raises ChatLeave and drops the channel.

### `0x01C0` ChatChannelMembers

Lists a chat channel's members: the answer to `ChatChannelRequestMembers`.

| Opcode | Direction | Verified to |
|---|---|---|
| `0x01C0` | server to client | fields |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `Channel` | | the fields below | The channel. |
| `Channel.Type` | 14 | unsigned | The channel's type, an id in the ChatChannel table. |
| `Channel.Id` | 64 | unsigned | The channel's id among the channels of its type. |
| `MemberCount` | 32 | unsigned; counts `Names`, `Flags` | How many members the two lists hold. |
| `Names` | | array, counted by `MemberCount` | The members, by name. |
| `Names[]` | varies | wide string | |
| `Flags` | | array, counted by `MemberCount` | Each member's flags in the same order, a ChatChannelMemberFlags value: bit 0 owner, bit 1 moderator, bit 2 muted. |
| `Flags[]` | 32 | unsigned | |
| `Unknown4` | 1 | unsigned | The client gives this value no meaning. |

The client raises ChatList.

### `0x01C2` Server01C2

| Opcode | Direction | Verified to |
|---|---|---|
| `0x01C2` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 16 | unsigned |
| `Unknown1` | 1 | unsigned |
| `Unknown2 count` | 5 | unsigned |
| `Unknown2` | | array, counted by `Unknown2 count` |
| `Unknown2[].Unknown0` | 64 | unsigned |
| `Unknown2[].Unknown1` | 18 | unsigned |
| `Unknown2[].Unknown2` | 64 | unsigned |
| `Unknown2[].Unknown3` | 64 | unsigned |
| `Unknown2[].Unknown4` | 32 | unsigned |
| `Unknown2[].Unknown5` | 64 | unsigned |
| `Unknown2[].Unknown6` | 32 | unsigned |
| `Unknown2[].Unknown7` | 32 | unsigned |
| `Unknown2[].Unknown8` | 8 | unsigned |
| `Unknown2[].Unknown9` | 18 | unsigned |
| `Unknown2[].Unknown10 count` | 3 | unsigned |
| `Unknown2[].Unknown10` | | array, counted by `Unknown2[].Unknown10 count` |
| `Unknown2[].Unknown10[]` | 32 | float |
| `Unknown2[].Unknown11 count` | 4 | unsigned |
| `Unknown2[].Unknown11` | | array, counted by `Unknown2[].Unknown11 count` |
| `Unknown2[].Unknown11[]` | 32 | unsigned |
| `Unknown3` | varies | wide string |
| `Unknown4` | varies | wide string |
| `Unknown5` | 32 | unsigned |
| `Unknown6` | 8 | unsigned |

### `0x01C6` ChatNpcSay

Posts a line of the game's own text on a chat channel.

| Opcode | Direction | Verified to |
|---|---|---|
| `0x01C6` | server to client | purpose |

| Field | Bits | Encoding |
|---|---|---|
| `Channel` | | the fields below |
| `Channel.Type` | 14 | unsigned |
| `Channel.Id` | 64 | unsigned |
| `Unknown1` | 21 | unsigned |
| `Unknown2` | 21 | unsigned |

### `0x01C8` Server01C8

| Opcode | Direction | Verified to |
|---|---|---|
| `0x01C8` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | | the fields below |
| `Unknown0.Type` | 14 | unsigned |
| `Unknown0.Id` | 64 | unsigned |
| `Unknown1` | 1 | unsigned |
| `Unknown2` | 1 | unsigned |
| `Unknown3` | 1 | unsigned |
| `Unknown4` | | the fields below |
| `Unknown4.RealmId` | 14 | unsigned |
| `Unknown4.Id` | 64 | unsigned |
| `Unknown5` | varies | wide string |
| `Unknown6` | varies | wide string |
| `Unknown7` | 3 | unsigned |
| `Unknown8` | varies | wide string |
| `Unknown9 count` | 5 | unsigned |
| `Unknown9` | | array, counted by `Unknown9 count` |
| `Unknown9[].Unknown0` | 4 | unsigned; selects `Unknown9[].Unknown3` |
| `Unknown9[].Unknown1` | 16 | unsigned |
| `Unknown9[].Unknown2` | 16 | unsigned |
| `Unknown9[].Unknown3` | | union, selected by `Unknown9[].Unknown0` |
| `Unknown9[].Unknown3(0)` | | when `Unknown9[].Unknown0` is 0 |
| `Unknown9[].Unknown3(0).Unknown0` | 1 | unsigned |
| `Unknown9[].Unknown3(1)` | | when `Unknown9[].Unknown0` is 1 |
| `Unknown9[].Unknown3(1).Unknown0` | 14 | unsigned |
| `Unknown9[].Unknown3(2)` | | when `Unknown9[].Unknown0` is 2 |
| `Unknown9[].Unknown3(2).Unknown0` | 1 | unsigned |
| `Unknown9[].Unknown3(3)` | | when `Unknown9[].Unknown0` is 3 |
| `Unknown9[].Unknown3(3).Unknown0` | 1 | unsigned |
| `Unknown9[].Unknown3(4)` | | when `Unknown9[].Unknown0` is 4 |
| `Unknown9[].Unknown3(4).Unknown0` | 18 | unsigned |
| `Unknown9[].Unknown3(5)` | | when `Unknown9[].Unknown0` is 5 |
| `Unknown9[].Unknown3(5).Unknown0` | 15 | unsigned |
| `Unknown9[].Unknown3(6)` | | when `Unknown9[].Unknown0` is 6 |
| `Unknown9[].Unknown3(6).Unknown0` | 14 | unsigned |
| `Unknown9[].Unknown3(7)` | | when `Unknown9[].Unknown0` is 7 |
| `Unknown9[].Unknown3(7).Unknown0` | 14 | unsigned |
| `Unknown9[].Unknown3(8)` | | when `Unknown9[].Unknown0` is 8 |
| `Unknown9[].Unknown3(8).Unknown0` | 64 | unsigned |
| `Unknown9[].Unknown3(8).Unknown1` | 18 | unsigned |
| `Unknown9[].Unknown3(8).Unknown2` | 64 | unsigned |
| `Unknown9[].Unknown3(8).Unknown3` | 64 | unsigned |
| `Unknown9[].Unknown3(8).Unknown4` | 32 | unsigned |
| `Unknown9[].Unknown3(8).Unknown5` | 64 | unsigned |
| `Unknown9[].Unknown3(8).Unknown6` | 32 | unsigned |
| `Unknown9[].Unknown3(8).Unknown7` | 32 | unsigned |
| `Unknown9[].Unknown3(8).Unknown8` | 8 | unsigned |
| `Unknown9[].Unknown3(8).Unknown9` | 18 | unsigned |
| `Unknown9[].Unknown3(8).Unknown10 count` | 3 | unsigned |
| `Unknown9[].Unknown3(8).Unknown10` | | array, counted by `Unknown9[].Unknown3(8).Unknown10 count` |
| `Unknown9[].Unknown3(8).Unknown10[]` | 32 | float |
| `Unknown9[].Unknown3(8).Unknown11 count` | 4 | unsigned |
| `Unknown9[].Unknown3(8).Unknown11` | | array, counted by `Unknown9[].Unknown3(8).Unknown11 count` |
| `Unknown9[].Unknown3(8).Unknown11[]` | 32 | unsigned |
| `Unknown9[].Unknown3(9)` | | when `Unknown9[].Unknown0` is 9 |
| `Unknown9[].Unknown3(9).Unknown0` | 64 | unsigned |
| `Unknown9[].Unknown3(10)` | | when `Unknown9[].Unknown0` is 10 |
| `Unknown9[].Unknown3(10).Unknown0` | 14 | unsigned |
| `Unknown9[].Unknown3(10).Unknown1` | 32 | float |
| `Unknown9[].Unknown3(10).Unknown2` | 32 | float |
| `Unknown9[].Unknown3(11)` | | when `Unknown9[].Unknown0` is 11 |
| `Unknown9[].Unknown3(11).Unknown0` | 32 | unsigned |
| `Unknown10` | 1 | unsigned |
| `Unknown11` | 16 | unsigned |
| `Unknown12` | 32 | unsigned |
| `Unknown13` | 8 | unsigned |

### `0x01CA` ChatNpcSayCustom

Posts a line on a chat channel, part from the game's own text and part given.

| Opcode | Direction | Verified to |
|---|---|---|
| `0x01CA` | server to client | purpose |

| Field | Bits | Encoding |
|---|---|---|
| `Channel` | | the fields below |
| `Channel.Type` | 14 | unsigned |
| `Channel.Id` | 64 | unsigned |
| `Unknown1` | 21 | unsigned |
| `Unknown2` | varies | wide string |

### `0x01D3` ChatSendResult

Reports the result of sending a chat line.

| Opcode | Direction | Verified to |
|---|---|---|
| `0x01D3` | server to client | fields |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `Channel` | | the fields below | The channel. |
| `Channel.Type` | 14 | unsigned | The channel's type, an id in the ChatChannel table. |
| `Channel.Id` | 64 | unsigned | The channel's id among the channels of its type. |
| `Result` | 5 | unsigned | The result, a ChatResult value. |
| `ChatId` | 16 | unsigned | The line the result is for, by the slot the client filed it under when it sent it; the client frees the slot. |

The client raises ChatResult, unless the channel's ChatChannel row suppresses it.

### `0x01D9` ChatWhisperFailed

Reports that a whisper could not be delivered.

| Opcode | Direction | Verified to |
|---|---|---|
| `0x01D9` | server to client | fields |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `TargetName` | varies | wide string | The player the whisper was for, by name. |
| `IsAccountWhisper` | 1 | unsigned | True for an account whisper. |
| `ChatId` | 16 | unsigned | The line the result is for, by the slot the client filed it under when it sent it; the client frees the slot. |

The client raises ChatTellFailed on the whisper channel, or on the account whisper channel.

### `0x01DA` ChatZoneChanged

Tells the client which zone the player is in, for its zone channels' names.

| Opcode | Direction | Verified to |
|---|---|---|
| `0x01DA` | server to client | fields |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `ZoneId` | 15 | unsigned | The zone, a WorldZone table id. |

The client renames every zone channel after the zone and raises ChatZoneChange.

## Client to server

### `0x01BA` ChatJoinChannel

Asks to join a chat channel: the request ChatSystemLib.JoinChannel sends, and its slash command.

| Opcode | Direction | Verified to |
|---|---|---|
| `0x01BA` | client to server | fields |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `ChannelType` | 14 | unsigned | The channel's type, an id in the ChatChannel table; 18 for a custom channel. |
| `Name` | varies | wide string | A custom channel's name. |
| `Password` | varies | wide string | A custom channel's password. |
| `Order` | 32 | unsigned | The number the client gives the channel, which `Order` sends back. |

### `0x01BD` ChatChannelKick

Kicks a player from a chat channel: the request a channel's Kick call sends, and its slash command.

| Opcode | Direction | Verified to |
|---|---|---|
| `0x01BD` | client to server | fields |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `Channel` | | the fields below | The channel. |
| `Channel.Type` | 14 | unsigned | The channel's type, an id in the ChatChannel table. |
| `Channel.Id` | 64 | unsigned | The channel's id among the channels of its type. |
| `PlayerName` | varies | wide string | The player to kick, by name. |

The client sends it only for a name that passes its name check.

### `0x01BE` ChatLeaveChannel

Leaves a chat channel: the request a channel's Leave call sends, and its slash command.

| Opcode | Direction | Verified to |
|---|---|---|
| `0x01BE` | client to server | fields |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `Channel` | | the fields below | The channel. |
| `Channel.Type` | 14 | unsigned | The channel's type, an id in the ChatChannel table. |
| `Channel.Id` | 64 | unsigned | The channel's id among the channels of its type. |

### `0x01C3` Client01C3

| Opcode | Direction | Verified to |
|---|---|---|
| `0x01C3` | client to server | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | | the fields below |
| `Unknown0.Type` | 14 | unsigned |
| `Unknown0.Id` | 64 | unsigned |
| `Unknown1` | varies | wide string |
| `Unknown2 count` | 5 | unsigned |
| `Unknown2` | | array, counted by `Unknown2 count` |
| `Unknown2[].Unknown0` | 4 | unsigned; selects `Unknown2[].Unknown3` |
| `Unknown2[].Unknown1` | 16 | unsigned |
| `Unknown2[].Unknown2` | 16 | unsigned |
| `Unknown2[].Unknown3` | | union, selected by `Unknown2[].Unknown0` |
| `Unknown2[].Unknown3(0)` | | when `Unknown2[].Unknown0` is 0 |
| `Unknown2[].Unknown3(0).Unknown0` | 1 | unsigned |
| `Unknown2[].Unknown3(1)` | | when `Unknown2[].Unknown0` is 1 |
| `Unknown2[].Unknown3(1).Unknown0` | 14 | unsigned |
| `Unknown2[].Unknown3(2)` | | when `Unknown2[].Unknown0` is 2 |
| `Unknown2[].Unknown3(2).Unknown0` | 1 | unsigned |
| `Unknown2[].Unknown3(3)` | | when `Unknown2[].Unknown0` is 3 |
| `Unknown2[].Unknown3(3).Unknown0` | 1 | unsigned |
| `Unknown2[].Unknown3(4)` | | when `Unknown2[].Unknown0` is 4 |
| `Unknown2[].Unknown3(4).Unknown0` | 18 | unsigned |
| `Unknown2[].Unknown3(5)` | | when `Unknown2[].Unknown0` is 5 |
| `Unknown2[].Unknown3(5).Unknown0` | 15 | unsigned |
| `Unknown2[].Unknown3(6)` | | when `Unknown2[].Unknown0` is 6 |
| `Unknown2[].Unknown3(6).Unknown0` | 14 | unsigned |
| `Unknown2[].Unknown3(7)` | | when `Unknown2[].Unknown0` is 7 |
| `Unknown2[].Unknown3(7).Unknown0` | 14 | unsigned |
| `Unknown2[].Unknown3(8)` | | when `Unknown2[].Unknown0` is 8 |
| `Unknown2[].Unknown3(8).Unknown0` | 64 | unsigned |
| `Unknown2[].Unknown3(8).Unknown1` | 18 | unsigned |
| `Unknown2[].Unknown3(8).Unknown2` | 64 | unsigned |
| `Unknown2[].Unknown3(8).Unknown3` | 64 | unsigned |
| `Unknown2[].Unknown3(8).Unknown4` | 32 | unsigned |
| `Unknown2[].Unknown3(8).Unknown5` | 64 | unsigned |
| `Unknown2[].Unknown3(8).Unknown6` | 32 | unsigned |
| `Unknown2[].Unknown3(8).Unknown7` | 32 | unsigned |
| `Unknown2[].Unknown3(8).Unknown8` | 8 | unsigned |
| `Unknown2[].Unknown3(8).Unknown9` | 18 | unsigned |
| `Unknown2[].Unknown3(8).Unknown10 count` | 3 | unsigned |
| `Unknown2[].Unknown3(8).Unknown10` | | array, counted by `Unknown2[].Unknown3(8).Unknown10 count` |
| `Unknown2[].Unknown3(8).Unknown10[]` | 32 | float |
| `Unknown2[].Unknown3(8).Unknown11 count` | 4 | unsigned |
| `Unknown2[].Unknown3(8).Unknown11` | | array, counted by `Unknown2[].Unknown3(8).Unknown11 count` |
| `Unknown2[].Unknown3(8).Unknown11[]` | 32 | unsigned |
| `Unknown2[].Unknown3(9)` | | when `Unknown2[].Unknown0` is 9 |
| `Unknown2[].Unknown3(9).Unknown0` | 64 | unsigned |
| `Unknown2[].Unknown3(10)` | | when `Unknown2[].Unknown0` is 10 |
| `Unknown2[].Unknown3(10).Unknown0` | 14 | unsigned |
| `Unknown2[].Unknown3(10).Unknown1` | 32 | float |
| `Unknown2[].Unknown3(10).Unknown2` | 32 | float |
| `Unknown2[].Unknown3(11)` | | when `Unknown2[].Unknown0` is 11 |
| `Unknown2[].Unknown3(11).Unknown0` | 32 | unsigned |
| `Unknown3` | 16 | unsigned |

### `0x01CD` ChatChannelSetModerator

Sets whether a player moderates a chat channel: the request a channel's SetModerator call sends, and its slash command.

| Opcode | Direction | Verified to |
|---|---|---|
| `0x01CD` | client to server | fields |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `Channel` | | the fields below | The channel. |
| `Channel.Type` | 14 | unsigned | The channel's type, an id in the ChatChannel table. |
| `Channel.Id` | 64 | unsigned | The channel's id among the channels of its type. |
| `PlayerName` | varies | wide string | The player, by name. |
| `IsModerator` | 1 | unsigned | True to make the player a moderator, false to remove them. |

### `0x01CE` ChatChannelSetMute

Mutes or unmutes a player in a chat channel: the request a channel's SetMute call sends, and its slash commands.

| Opcode | Direction | Verified to |
|---|---|---|
| `0x01CE` | client to server | fields |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `Channel` | | the fields below | The channel. |
| `Channel.Type` | 14 | unsigned | The channel's type, an id in the ChatChannel table. |
| `Channel.Id` | 64 | unsigned | The channel's id among the channels of its type. |
| `PlayerName` | varies | wide string | The player, by name. |
| `IsMuted` | 1 | unsigned | True to mute the player, false to unmute them. |

### `0x01CF` ChatChannelPassOwner

Passes a chat channel's ownership to another player: the request a channel's PassOwner call sends, and its slash command.

| Opcode | Direction | Verified to |
|---|---|---|
| `0x01CF` | client to server | fields |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `Channel` | | the fields below | The channel. |
| `Channel.Type` | 14 | unsigned | The channel's type, an id in the ChatChannel table. |
| `Channel.Id` | 64 | unsigned | The channel's id among the channels of its type. |
| `PlayerName` | varies | wide string | The new owner, by name. |

### `0x01D0` ChatChannelSetPassword

Sets a chat channel's password: the request a channel's SetPassword call sends, and its slash command.

| Opcode | Direction | Verified to |
|---|---|---|
| `0x01D0` | client to server | fields |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `Channel` | | the fields below | The channel. |
| `Channel.Type` | 14 | unsigned | The channel's type, an id in the ChatChannel table. |
| `Channel.Id` | 64 | unsigned | The channel's id among the channels of its type. |
| `Password` | varies | wide string | The new password; the slash command sends it empty when given none. |

### `0x01D2` ChatChannelRequestMembers

Asks for a chat channel's members: the request a channel's RequestMembers call sends, and its slash command.

| Opcode | Direction | Verified to |
|---|---|---|
| `0x01D2` | client to server | fields |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `Channel` | | the fields below | The channel. |
| `Channel.Type` | 14 | unsigned | The channel's type, an id in the ChatChannel table. |
| `Channel.Id` | 64 | unsigned | The channel's id among the channels of its type. |

The server answers with `ChatChannelMembers`.

### `0x01D4` Client01D4

| Opcode | Direction | Verified to |
|---|---|---|
| `0x01D4` | client to server | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | varies | wide string |
| `Unknown1` | varies | wide string |
| `Unknown2` | varies | wide string |
| `Unknown3 count` | 5 | unsigned |
| `Unknown3` | | array, counted by `Unknown3 count` |
| `Unknown3[].Unknown0` | 4 | unsigned; selects `Unknown3[].Unknown3` |
| `Unknown3[].Unknown1` | 16 | unsigned |
| `Unknown3[].Unknown2` | 16 | unsigned |
| `Unknown3[].Unknown3` | | union, selected by `Unknown3[].Unknown0` |
| `Unknown3[].Unknown3(0)` | | when `Unknown3[].Unknown0` is 0 |
| `Unknown3[].Unknown3(0).Unknown0` | 1 | unsigned |
| `Unknown3[].Unknown3(1)` | | when `Unknown3[].Unknown0` is 1 |
| `Unknown3[].Unknown3(1).Unknown0` | 14 | unsigned |
| `Unknown3[].Unknown3(2)` | | when `Unknown3[].Unknown0` is 2 |
| `Unknown3[].Unknown3(2).Unknown0` | 1 | unsigned |
| `Unknown3[].Unknown3(3)` | | when `Unknown3[].Unknown0` is 3 |
| `Unknown3[].Unknown3(3).Unknown0` | 1 | unsigned |
| `Unknown3[].Unknown3(4)` | | when `Unknown3[].Unknown0` is 4 |
| `Unknown3[].Unknown3(4).Unknown0` | 18 | unsigned |
| `Unknown3[].Unknown3(5)` | | when `Unknown3[].Unknown0` is 5 |
| `Unknown3[].Unknown3(5).Unknown0` | 15 | unsigned |
| `Unknown3[].Unknown3(6)` | | when `Unknown3[].Unknown0` is 6 |
| `Unknown3[].Unknown3(6).Unknown0` | 14 | unsigned |
| `Unknown3[].Unknown3(7)` | | when `Unknown3[].Unknown0` is 7 |
| `Unknown3[].Unknown3(7).Unknown0` | 14 | unsigned |
| `Unknown3[].Unknown3(8)` | | when `Unknown3[].Unknown0` is 8 |
| `Unknown3[].Unknown3(8).Unknown0` | 64 | unsigned |
| `Unknown3[].Unknown3(8).Unknown1` | 18 | unsigned |
| `Unknown3[].Unknown3(8).Unknown2` | 64 | unsigned |
| `Unknown3[].Unknown3(8).Unknown3` | 64 | unsigned |
| `Unknown3[].Unknown3(8).Unknown4` | 32 | unsigned |
| `Unknown3[].Unknown3(8).Unknown5` | 64 | unsigned |
| `Unknown3[].Unknown3(8).Unknown6` | 32 | unsigned |
| `Unknown3[].Unknown3(8).Unknown7` | 32 | unsigned |
| `Unknown3[].Unknown3(8).Unknown8` | 8 | unsigned |
| `Unknown3[].Unknown3(8).Unknown9` | 18 | unsigned |
| `Unknown3[].Unknown3(8).Unknown10 count` | 3 | unsigned |
| `Unknown3[].Unknown3(8).Unknown10` | | array, counted by `Unknown3[].Unknown3(8).Unknown10 count` |
| `Unknown3[].Unknown3(8).Unknown10[]` | 32 | float |
| `Unknown3[].Unknown3(8).Unknown11 count` | 4 | unsigned |
| `Unknown3[].Unknown3(8).Unknown11` | | array, counted by `Unknown3[].Unknown3(8).Unknown11 count` |
| `Unknown3[].Unknown3(8).Unknown11[]` | 32 | unsigned |
| `Unknown3[].Unknown3(9)` | | when `Unknown3[].Unknown0` is 9 |
| `Unknown3[].Unknown3(9).Unknown0` | 64 | unsigned |
| `Unknown3[].Unknown3(10)` | | when `Unknown3[].Unknown0` is 10 |
| `Unknown3[].Unknown3(10).Unknown0` | 14 | unsigned |
| `Unknown3[].Unknown3(10).Unknown1` | 32 | float |
| `Unknown3[].Unknown3(10).Unknown2` | 32 | float |
| `Unknown3[].Unknown3(11)` | | when `Unknown3[].Unknown0` is 11 |
| `Unknown3[].Unknown3(11).Unknown0` | 32 | unsigned |
| `Unknown4` | 16 | unsigned |
| `Unknown5` | 1 | unsigned |

## Both ways

### `0x01B6` Message01B6

| Opcode | Direction | Verified to |
|---|---|---|
| `0x01B6` | both ways | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 14 | unsigned |
| `Unknown1` | 64 | unsigned |

### `0x01B8` Message01B8

| Opcode | Direction | Verified to |
|---|---|---|
| `0x01B8` | both ways | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 4 | unsigned; selects `Unknown3` |
| `Unknown1` | 16 | unsigned |
| `Unknown2` | 16 | unsigned |
| `Unknown3` | | union, selected by `Unknown0` |
| `Unknown3(0)` | | when `Unknown0` is 0 |
| `Unknown3(0).Unknown0` | 1 | unsigned |
| `Unknown3(1)` | | when `Unknown0` is 1 |
| `Unknown3(1).Unknown0` | 32 | unsigned |
| `Unknown3(2)` | | when `Unknown0` is 2 |
| `Unknown3(2).Unknown0` | 1 | unsigned |
| `Unknown3(3)` | | when `Unknown0` is 3 |
| `Unknown3(3).Unknown0` | 1 | unsigned |
| `Unknown3(4)` | | when `Unknown0` is 4 |
| `Unknown3(4).Unknown0` | 18 | unsigned |
| `Unknown3(5)` | | when `Unknown0` is 5 |
| `Unknown3(5).Unknown0` | 15 | unsigned |
| `Unknown3(6)` | | when `Unknown0` is 6 |
| `Unknown3(6).Unknown0` | 14 | unsigned |
| `Unknown3(7)` | | when `Unknown0` is 7 |
| `Unknown3(7).Unknown0` | 32 | unsigned |
| `Unknown3(8)` | | when `Unknown0` is 8 |
| `Unknown3(8).Unknown0` | 64 | unsigned |
| `Unknown3(8).Unknown1` | 18 | unsigned |
| `Unknown3(8).Unknown2` | 64 | unsigned |
| `Unknown3(8).Unknown3` | 64 | unsigned |
| `Unknown3(8).Unknown4` | 32 | unsigned |
| `Unknown3(8).Unknown5` | 64 | unsigned |
| `Unknown3(8).Unknown6` | 32 | unsigned |
| `Unknown3(8).Unknown7` | 32 | unsigned |
| `Unknown3(8).Unknown8` | 8 | unsigned |
| `Unknown3(8).Unknown9` | 18 | unsigned |
| `Unknown3(8).Unknown10 count` | 3 | unsigned |
| `Unknown3(8).Unknown10` | | array, counted by `Unknown3(8).Unknown10 count` |
| `Unknown3(8).Unknown10[]` | 32 | unsigned |
| `Unknown3(8).Unknown11 count` | 4 | unsigned |
| `Unknown3(8).Unknown11` | | array, counted by `Unknown3(8).Unknown11 count` |
| `Unknown3(8).Unknown11[]` | 32 | unsigned |
| `Unknown3(9)` | | when `Unknown0` is 9 |
| `Unknown3(9).Unknown0` | 64 | unsigned |
| `Unknown3(10)` | | when `Unknown0` is 10 |
| `Unknown3(10).Unknown0` | 14 | unsigned |
| `Unknown3(10).Unknown1` | 32 | unsigned |
| `Unknown3(10).Unknown2` | 32 | unsigned |
| `Unknown3(11)` | | when `Unknown0` is 11 |
| `Unknown3(11).Unknown0` | 32 | unsigned |

### `0x01C1` Message01C1

| Opcode | Direction | Verified to |
|---|---|---|
| `0x01C1` | both ways | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | varies | wide string |
| `Unknown1 count` | 5 | unsigned |
| `Unknown1` | | array, counted by `Unknown1 count` |
| `Unknown1[].Unknown0` | 4 | unsigned; selects `Unknown1[].Unknown3` |
| `Unknown1[].Unknown1` | 16 | unsigned |
| `Unknown1[].Unknown2` | 16 | unsigned |
| `Unknown1[].Unknown3` | | union, selected by `Unknown1[].Unknown0` |
| `Unknown1[].Unknown3(0)` | | when `Unknown1[].Unknown0` is 0 |
| `Unknown1[].Unknown3(0).Unknown0` | 1 | unsigned |
| `Unknown1[].Unknown3(1)` | | when `Unknown1[].Unknown0` is 1 |
| `Unknown1[].Unknown3(1).Unknown0` | 32 | unsigned |
| `Unknown1[].Unknown3(2)` | | when `Unknown1[].Unknown0` is 2 |
| `Unknown1[].Unknown3(2).Unknown0` | 1 | unsigned |
| `Unknown1[].Unknown3(3)` | | when `Unknown1[].Unknown0` is 3 |
| `Unknown1[].Unknown3(3).Unknown0` | 1 | unsigned |
| `Unknown1[].Unknown3(4)` | | when `Unknown1[].Unknown0` is 4 |
| `Unknown1[].Unknown3(4).Unknown0` | 18 | unsigned |
| `Unknown1[].Unknown3(5)` | | when `Unknown1[].Unknown0` is 5 |
| `Unknown1[].Unknown3(5).Unknown0` | 15 | unsigned |
| `Unknown1[].Unknown3(6)` | | when `Unknown1[].Unknown0` is 6 |
| `Unknown1[].Unknown3(6).Unknown0` | 14 | unsigned |
| `Unknown1[].Unknown3(7)` | | when `Unknown1[].Unknown0` is 7 |
| `Unknown1[].Unknown3(7).Unknown0` | 32 | unsigned |
| `Unknown1[].Unknown3(8)` | | when `Unknown1[].Unknown0` is 8 |
| `Unknown1[].Unknown3(8).Unknown0` | 64 | unsigned |
| `Unknown1[].Unknown3(8).Unknown1` | 18 | unsigned |
| `Unknown1[].Unknown3(8).Unknown2` | 64 | unsigned |
| `Unknown1[].Unknown3(8).Unknown3` | 64 | unsigned |
| `Unknown1[].Unknown3(8).Unknown4` | 32 | unsigned |
| `Unknown1[].Unknown3(8).Unknown5` | 64 | unsigned |
| `Unknown1[].Unknown3(8).Unknown6` | 32 | unsigned |
| `Unknown1[].Unknown3(8).Unknown7` | 32 | unsigned |
| `Unknown1[].Unknown3(8).Unknown8` | 8 | unsigned |
| `Unknown1[].Unknown3(8).Unknown9` | 18 | unsigned |
| `Unknown1[].Unknown3(8).Unknown10 count` | 3 | unsigned |
| `Unknown1[].Unknown3(8).Unknown10` | | array, counted by `Unknown1[].Unknown3(8).Unknown10 count` |
| `Unknown1[].Unknown3(8).Unknown10[]` | 32 | unsigned |
| `Unknown1[].Unknown3(8).Unknown11 count` | 4 | unsigned |
| `Unknown1[].Unknown3(8).Unknown11` | | array, counted by `Unknown1[].Unknown3(8).Unknown11 count` |
| `Unknown1[].Unknown3(8).Unknown11[]` | 32 | unsigned |
| `Unknown1[].Unknown3(9)` | | when `Unknown1[].Unknown0` is 9 |
| `Unknown1[].Unknown3(9).Unknown0` | 64 | unsigned |
| `Unknown1[].Unknown3(10)` | | when `Unknown1[].Unknown0` is 10 |
| `Unknown1[].Unknown3(10).Unknown0` | 14 | unsigned |
| `Unknown1[].Unknown3(10).Unknown1` | 32 | unsigned |
| `Unknown1[].Unknown3(10).Unknown2` | 32 | unsigned |
| `Unknown1[].Unknown3(11)` | | when `Unknown1[].Unknown0` is 11 |
| `Unknown1[].Unknown3(11).Unknown0` | 32 | unsigned |
| `Unknown2` | 1 | unsigned |
| `Unknown3` | 16 | unsigned |

### `0x01C4` Message01C4

| Opcode | Direction | Verified to |
|---|---|---|
| `0x01C4` | both ways | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | varies | wide string |
| `Unknown1 count` | 5 | unsigned |
| `Unknown1` | | array, counted by `Unknown1 count` |
| `Unknown1[].Unknown0` | 4 | unsigned; selects `Unknown1[].Unknown3` |
| `Unknown1[].Unknown1` | 16 | unsigned |
| `Unknown1[].Unknown2` | 16 | unsigned |
| `Unknown1[].Unknown3` | | union, selected by `Unknown1[].Unknown0` |
| `Unknown1[].Unknown3(0)` | | when `Unknown1[].Unknown0` is 0 |
| `Unknown1[].Unknown3(0).Unknown0` | 1 | unsigned |
| `Unknown1[].Unknown3(1)` | | when `Unknown1[].Unknown0` is 1 |
| `Unknown1[].Unknown3(1).Unknown0` | 32 | unsigned |
| `Unknown1[].Unknown3(2)` | | when `Unknown1[].Unknown0` is 2 |
| `Unknown1[].Unknown3(2).Unknown0` | 1 | unsigned |
| `Unknown1[].Unknown3(3)` | | when `Unknown1[].Unknown0` is 3 |
| `Unknown1[].Unknown3(3).Unknown0` | 1 | unsigned |
| `Unknown1[].Unknown3(4)` | | when `Unknown1[].Unknown0` is 4 |
| `Unknown1[].Unknown3(4).Unknown0` | 18 | unsigned |
| `Unknown1[].Unknown3(5)` | | when `Unknown1[].Unknown0` is 5 |
| `Unknown1[].Unknown3(5).Unknown0` | 15 | unsigned |
| `Unknown1[].Unknown3(6)` | | when `Unknown1[].Unknown0` is 6 |
| `Unknown1[].Unknown3(6).Unknown0` | 14 | unsigned |
| `Unknown1[].Unknown3(7)` | | when `Unknown1[].Unknown0` is 7 |
| `Unknown1[].Unknown3(7).Unknown0` | 32 | unsigned |
| `Unknown1[].Unknown3(8)` | | when `Unknown1[].Unknown0` is 8 |
| `Unknown1[].Unknown3(8).Unknown0` | 64 | unsigned |
| `Unknown1[].Unknown3(8).Unknown1` | 18 | unsigned |
| `Unknown1[].Unknown3(8).Unknown2` | 64 | unsigned |
| `Unknown1[].Unknown3(8).Unknown3` | 64 | unsigned |
| `Unknown1[].Unknown3(8).Unknown4` | 32 | unsigned |
| `Unknown1[].Unknown3(8).Unknown5` | 64 | unsigned |
| `Unknown1[].Unknown3(8).Unknown6` | 32 | unsigned |
| `Unknown1[].Unknown3(8).Unknown7` | 32 | unsigned |
| `Unknown1[].Unknown3(8).Unknown8` | 8 | unsigned |
| `Unknown1[].Unknown3(8).Unknown9` | 18 | unsigned |
| `Unknown1[].Unknown3(8).Unknown10 count` | 3 | unsigned |
| `Unknown1[].Unknown3(8).Unknown10` | | array, counted by `Unknown1[].Unknown3(8).Unknown10 count` |
| `Unknown1[].Unknown3(8).Unknown10[]` | 32 | unsigned |
| `Unknown1[].Unknown3(8).Unknown11 count` | 4 | unsigned |
| `Unknown1[].Unknown3(8).Unknown11` | | array, counted by `Unknown1[].Unknown3(8).Unknown11 count` |
| `Unknown1[].Unknown3(8).Unknown11[]` | 32 | unsigned |
| `Unknown1[].Unknown3(9)` | | when `Unknown1[].Unknown0` is 9 |
| `Unknown1[].Unknown3(9).Unknown0` | 64 | unsigned |
| `Unknown1[].Unknown3(10)` | | when `Unknown1[].Unknown0` is 10 |
| `Unknown1[].Unknown3(10).Unknown0` | 14 | unsigned |
| `Unknown1[].Unknown3(10).Unknown1` | 32 | unsigned |
| `Unknown1[].Unknown3(10).Unknown2` | 32 | unsigned |
| `Unknown1[].Unknown3(11)` | | when `Unknown1[].Unknown0` is 11 |
| `Unknown1[].Unknown3(11).Unknown0` | 32 | unsigned |
| `Unknown2` | 16 | unsigned |

## Where the code lives

| Piece | Path |
|---|---|
| Message declarations | `Source/NexusTomorrow.Network.World/Message/Model/Chat/` |
| This page's generator | `Tools/NexusTomorrow.ProtocolReference/` |
