![reference, committed](https://img.shields.io/badge/reference-committed-2ea44f) ![verified 2026-10-23](https://img.shields.io/badge/verified-2026--10--23-6e7781) [![dev 79db3c5](https://img.shields.io/badge/dev-79db3c5-6e7781)](https://github.com/NexusTomorrow/server/commit/79db3c5)

Every message in the Chat area: its opcode, direction, how far it is verified, and its fields.

> [!NOTE]
> Generated from the message declarations at dev `79db3c5` by `Tools/NexusTomorrow.ProtocolReference`. Don't edit it by hand: change the declaration's documentation and regenerate.

**Dormant**: the 16042 client never acts on the message. It never sends the message and does nothing with it when it arrives, so the server never sends or handles it either.

## Server to client

### `0x01B5` ChatChannelActionNotice

Reports an action taken in a chat channel.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x01B5` | server to client | fields | | |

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

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x01B7` | server to client | fields | | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `Channel` | | the fields below | The channel. |
| `Channel.Type` | 14 | unsigned | The channel's type, an id in the ChatChannel table. |
| `Channel.Id` | 64 | unsigned | The channel's id among the channels of its type. |
| `Flags` | 32 | unsigned | The player's standing in the channel: bit 0 owner, bit 1 moderator. |

The client raises ChatFlag.

### `0x01BB` ChatJoinChannelResult

Reports the result of joining a chat channel.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x01BB` | server to client | fields | | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `Unknown0` | 14 | unsigned | The client gives this value no meaning. |
| `ChannelName` | varies | wide string | The channel, by name. |
| `Result` | 5 | unsigned | The result, which the client passes to ChatJoinResult. |

The client raises ChatJoinResult with the name and the result.

### `0x01BC` ChatChannelJoined

Adds a chat channel the player has joined.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x01BC` | server to client | fields | | |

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

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x01BF` | server to client | fields | | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `Channel` | | the fields below | The channel. |
| `Channel.Type` | 14 | unsigned | The channel's type, an id in the ChatChannel table. |
| `Channel.Id` | 64 | unsigned | The channel's id among the channels of its type. |
| `Reason` | 2 | unsigned | Why, a ChatChannelLeaveReason value: 1 kicked, 2 banned. |

For a channel the player may leave, the client raises ChatLeave and drops the channel.

### `0x01C0` ChatChannelMembers

Lists a chat channel's members: the answer to `ChatChannelRequestMembers`.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x01C0` | server to client | fields | | |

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

### `0x01C2` ChatSendAccepted

Accepts a chat line the player sent: the client posts its own copy, as `ChatMessageReceived` would.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x01C2` | server to client | purpose | | |

| Field | Bits | Encoding |
|---|---|---|
| `ChatId` | 16 | unsigned |
| `IsGm` | 1 | unsigned |
| `Items count` | 5 | unsigned |
| `Items` | | array, counted by `Items count` |
| `Items[].Id` | 64 | unsigned |
| `Items[].ItemId` | 18 | unsigned |
| `Items[].Unknown2` | 64 | unsigned |
| `Items[].Unknown3` | 64 | unsigned |
| `Items[].Unknown4` | 32 | unsigned |
| `Items[].Unknown5` | 64 | unsigned |
| `Items[].Unknown6` | 32 | unsigned |
| `Items[].Unknown7` | 32 | unsigned |
| `Items[].Unknown8` | 8 | unsigned |
| `Items[].Unknown9` | 18 | unsigned |
| `Items[].Unknown10 count` | 3 | unsigned |
| `Items[].Unknown10` | | array, counted by `Items[].Unknown10 count` |
| `Items[].Unknown10[]` | 32 | unsigned |
| `Items[].Unknown11 count` | 4 | unsigned |
| `Items[].Unknown11` | | array, counted by `Items[].Unknown11 count` |
| `Items[].Unknown11[]` | 32 | unsigned |
| `SenderName` | varies | wide string |
| `RealmName` | varies | wide string |
| `UnitId` | 32 | unsigned |
| `Unknown6` | 8 | unsigned |

The client swaps in each item record for the inventory item link with the same id, and frees the line's slot.

### `0x01C6` ChatNpcSay

Posts a line of the game's own text on a chat channel.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x01C6` | server to client | purpose | | |

| Field | Bits | Encoding |
|---|---|---|
| `Channel` | | the fields below |
| `Channel.Type` | 14 | unsigned |
| `Channel.Id` | 64 | unsigned |
| `Unknown1` | 21 | unsigned |
| `Unknown2` | 21 | unsigned |

### `0x01C8` ChatMessageReceived

Delivers a chat line on a channel.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x01C8` | server to client | purpose | | |

| Field | Bits | Encoding |
|---|---|---|
| `Channel` | | the fields below |
| `Channel.Type` | 14 | unsigned |
| `Channel.Id` | 64 | unsigned |
| `IsGm` | 1 | unsigned |
| `IsSelf` | 1 | unsigned |
| `IsAutoResponse` | 1 | unsigned |
| `SenderId` | | the fields below |
| `SenderId.RealmId` | 14 | unsigned |
| `SenderId.Id` | 64 | unsigned |
| `SenderName` | varies | wide string |
| `RealmName` | varies | wide string |
| `PresenceState` | 3 | unsigned |
| `Text` | varies | wide string |
| `Links count` | 5 | unsigned |
| `Links` | | array, counted by `Links count` |
| `Links[].Type` | 4 | unsigned; selects `Links[].Payload` |
| `Links[].Start` | 16 | unsigned |
| `Links[].End` | 16 | unsigned |
| `Links[].Payload` | | union, selected by `Links[].Type` |
| `Links[].Payload(0)` | | when `Links[].Type` is 0 |
| `Links[].Payload(0).Unknown0` | 1 | unsigned |
| `Links[].Payload(1)` | | when `Links[].Type` is 1 |
| `Links[].Payload(1).Seed` | 32 | unsigned |
| `Links[].Payload(2)` | | when `Links[].Type` is 2 |
| `Links[].Payload(2).Unknown0` | 1 | unsigned |
| `Links[].Payload(3)` | | when `Links[].Type` is 3 |
| `Links[].Payload(3).Unknown0` | 1 | unsigned |
| `Links[].Payload(4)` | | when `Links[].Type` is 4 |
| `Links[].Payload(4).ItemId` | 18 | unsigned |
| `Links[].Payload(5)` | | when `Links[].Type` is 5 |
| `Links[].Payload(5).QuestId` | 15 | unsigned |
| `Links[].Payload(6)` | | when `Links[].Type` is 6 |
| `Links[].Payload(6).ArticleId` | 14 | unsigned |
| `Links[].Payload(7)` | | when `Links[].Type` is 7 |
| `Links[].Payload(7).Seed` | 32 | unsigned |
| `Links[].Payload(8)` | | when `Links[].Type` is 8 |
| `Links[].Payload(8).Item` | | the fields below |
| `Links[].Payload(8).Item.Id` | 64 | unsigned |
| `Links[].Payload(8).Item.ItemId` | 18 | unsigned |
| `Links[].Payload(8).Item.Unknown2` | 64 | unsigned |
| `Links[].Payload(8).Item.Unknown3` | 64 | unsigned |
| `Links[].Payload(8).Item.Unknown4` | 32 | unsigned |
| `Links[].Payload(8).Item.Unknown5` | 64 | unsigned |
| `Links[].Payload(8).Item.Unknown6` | 32 | unsigned |
| `Links[].Payload(8).Item.Unknown7` | 32 | unsigned |
| `Links[].Payload(8).Item.Unknown8` | 8 | unsigned |
| `Links[].Payload(8).Item.Unknown9` | 18 | unsigned |
| `Links[].Payload(8).Item.Unknown10 count` | 3 | unsigned |
| `Links[].Payload(8).Item.Unknown10` | | array, counted by `Links[].Payload(8).Item.Unknown10 count` |
| `Links[].Payload(8).Item.Unknown10[]` | 32 | unsigned |
| `Links[].Payload(8).Item.Unknown11 count` | 4 | unsigned |
| `Links[].Payload(8).Item.Unknown11` | | array, counted by `Links[].Payload(8).Item.Unknown11 count` |
| `Links[].Payload(8).Item.Unknown11[]` | 32 | unsigned |
| `Links[].Payload(9)` | | when `Links[].Type` is 9 |
| `Links[].Payload(9).ItemId` | 64 | unsigned |
| `Links[].Payload(10)` | | when `Links[].Type` is 10 |
| `Links[].Payload(10).MapZoneId` | 14 | unsigned |
| `Links[].Payload(10).X` | 32 | float |
| `Links[].Payload(10).Z` | 32 | float |
| `Links[].Payload(11)` | | when `Links[].Type` is 11 |
| `Links[].Payload(11).LootId` | 32 | unsigned |
| `CrossFaction` | 1 | unsigned |
| `Unknown11` | 16 | unsigned |
| `UnitId` | 32 | unsigned |
| `Unknown13` | 8 | unsigned |

The client drops a line from a sender it ignores, and an account whisper from someone not on its account friends list; it files the rest for reporting and raises ChatMessage.

### `0x01CA` ChatNpcSayCustom

Posts a line on a chat channel, part from the game's own text and part given.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x01CA` | server to client | purpose | | |

| Field | Bits | Encoding |
|---|---|---|
| `Channel` | | the fields below |
| `Channel.Type` | 14 | unsigned |
| `Channel.Id` | 64 | unsigned |
| `Unknown1` | 21 | unsigned |
| `Unknown2` | varies | wide string |

### `0x01D3` ChatSendResult

Reports the result of sending a chat line.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x01D3` | server to client | fields | | |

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

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x01D9` | server to client | fields | | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `TargetName` | varies | wide string | The player the whisper was for, by name. |
| `IsAccountWhisper` | 1 | unsigned | True for an account whisper. |
| `ChatId` | 16 | unsigned | The line the result is for, by the slot the client filed it under when it sent it; the client frees the slot. |

The client raises ChatTellFailed on the whisper channel, or on the account whisper channel.

### `0x01DA` ChatZoneChanged

Tells the client which zone the player is in, for its zone channels' names.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x01DA` | server to client | fields | | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `ZoneId` | 15 | unsigned | The zone, a WorldZone table id. |

The client renames every zone channel after the zone and raises ChatZoneChange.

## Client to server

### `0x01BA` ChatJoinChannel

Asks to join a chat channel: the request ChatSystemLib.JoinChannel sends, and its slash command.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x01BA` | client to server | fields | | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `ChannelType` | 14 | unsigned | The channel's type, an id in the ChatChannel table; 18 for a custom channel. |
| `Name` | varies | wide string | A custom channel's name. |
| `Password` | varies | wide string | A custom channel's password. |
| `Order` | 32 | unsigned | The number the client gives the channel, which `Order` sends back. |

### `0x01BD` ChatChannelKick

Kicks a player from a chat channel: the request a channel's Kick call sends, and its slash command.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x01BD` | client to server | fields | | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `Channel` | | the fields below | The channel. |
| `Channel.Type` | 14 | unsigned | The channel's type, an id in the ChatChannel table. |
| `Channel.Id` | 64 | unsigned | The channel's id among the channels of its type. |
| `PlayerName` | varies | wide string | The player to kick, by name. |

The client sends it only for a name that passes its name check.

### `0x01BE` ChatLeaveChannel

Leaves a chat channel: the request a channel's Leave call sends, and its slash command.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x01BE` | client to server | fields | | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `Channel` | | the fields below | The channel. |
| `Channel.Type` | 14 | unsigned | The channel's type, an id in the ChatChannel table. |
| `Channel.Id` | 64 | unsigned | The channel's id among the channels of its type. |

### `0x01C3` ChatSend

Sends a chat line on a channel: the request a channel's Send call and the chat input send, for every channel but whispers.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x01C3` | client to server | purpose | | |

| Field | Bits | Encoding |
|---|---|---|
| `Channel` | | the fields below |
| `Channel.Type` | 14 | unsigned |
| `Channel.Id` | 64 | unsigned |
| `Text` | varies | wide string |
| `Links count` | 5 | unsigned |
| `Links` | | array, counted by `Links count` |
| `Links[].Type` | 4 | unsigned; selects `Links[].Payload` |
| `Links[].Start` | 16 | unsigned |
| `Links[].End` | 16 | unsigned |
| `Links[].Payload` | | union, selected by `Links[].Type` |
| `Links[].Payload(0)` | | when `Links[].Type` is 0 |
| `Links[].Payload(0).Unknown0` | 1 | unsigned |
| `Links[].Payload(1)` | | when `Links[].Type` is 1 |
| `Links[].Payload(1).Seed` | 32 | unsigned |
| `Links[].Payload(2)` | | when `Links[].Type` is 2 |
| `Links[].Payload(2).Unknown0` | 1 | unsigned |
| `Links[].Payload(3)` | | when `Links[].Type` is 3 |
| `Links[].Payload(3).Unknown0` | 1 | unsigned |
| `Links[].Payload(4)` | | when `Links[].Type` is 4 |
| `Links[].Payload(4).ItemId` | 18 | unsigned |
| `Links[].Payload(5)` | | when `Links[].Type` is 5 |
| `Links[].Payload(5).QuestId` | 15 | unsigned |
| `Links[].Payload(6)` | | when `Links[].Type` is 6 |
| `Links[].Payload(6).ArticleId` | 14 | unsigned |
| `Links[].Payload(7)` | | when `Links[].Type` is 7 |
| `Links[].Payload(7).Seed` | 32 | unsigned |
| `Links[].Payload(8)` | | when `Links[].Type` is 8 |
| `Links[].Payload(8).Item` | | the fields below |
| `Links[].Payload(8).Item.Id` | 64 | unsigned |
| `Links[].Payload(8).Item.ItemId` | 18 | unsigned |
| `Links[].Payload(8).Item.Unknown2` | 64 | unsigned |
| `Links[].Payload(8).Item.Unknown3` | 64 | unsigned |
| `Links[].Payload(8).Item.Unknown4` | 32 | unsigned |
| `Links[].Payload(8).Item.Unknown5` | 64 | unsigned |
| `Links[].Payload(8).Item.Unknown6` | 32 | unsigned |
| `Links[].Payload(8).Item.Unknown7` | 32 | unsigned |
| `Links[].Payload(8).Item.Unknown8` | 8 | unsigned |
| `Links[].Payload(8).Item.Unknown9` | 18 | unsigned |
| `Links[].Payload(8).Item.Unknown10 count` | 3 | unsigned |
| `Links[].Payload(8).Item.Unknown10` | | array, counted by `Links[].Payload(8).Item.Unknown10 count` |
| `Links[].Payload(8).Item.Unknown10[]` | 32 | unsigned |
| `Links[].Payload(8).Item.Unknown11 count` | 4 | unsigned |
| `Links[].Payload(8).Item.Unknown11` | | array, counted by `Links[].Payload(8).Item.Unknown11 count` |
| `Links[].Payload(8).Item.Unknown11[]` | 32 | unsigned |
| `Links[].Payload(9)` | | when `Links[].Type` is 9 |
| `Links[].Payload(9).ItemId` | 64 | unsigned |
| `Links[].Payload(10)` | | when `Links[].Type` is 10 |
| `Links[].Payload(10).MapZoneId` | 14 | unsigned |
| `Links[].Payload(10).X` | 32 | float |
| `Links[].Payload(10).Z` | 32 | float |
| `Links[].Payload(11)` | | when `Links[].Type` is 11 |
| `Links[].Payload(11).LootId` | 32 | unsigned |
| `ChatId` | 16 | unsigned |

The server answers by the line's slot, with `ChatSendAccepted` or `ChatSendResult`.

### `0x01CD` ChatChannelSetModerator

Sets whether a player moderates a chat channel: the request a channel's SetModerator call sends, and its slash command.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x01CD` | client to server | fields | | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `Channel` | | the fields below | The channel. |
| `Channel.Type` | 14 | unsigned | The channel's type, an id in the ChatChannel table. |
| `Channel.Id` | 64 | unsigned | The channel's id among the channels of its type. |
| `PlayerName` | varies | wide string | The player, by name. |
| `IsModerator` | 1 | unsigned | True to make the player a moderator, false to remove them. |

### `0x01CE` ChatChannelSetMute

Mutes or unmutes a player in a chat channel: the request a channel's SetMute call sends, and its slash commands.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x01CE` | client to server | fields | | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `Channel` | | the fields below | The channel. |
| `Channel.Type` | 14 | unsigned | The channel's type, an id in the ChatChannel table. |
| `Channel.Id` | 64 | unsigned | The channel's id among the channels of its type. |
| `PlayerName` | varies | wide string | The player, by name. |
| `IsMuted` | 1 | unsigned | True to mute the player, false to unmute them. |

### `0x01CF` ChatChannelPassOwner

Passes a chat channel's ownership to another player: the request a channel's PassOwner call sends, and its slash command.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x01CF` | client to server | fields | | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `Channel` | | the fields below | The channel. |
| `Channel.Type` | 14 | unsigned | The channel's type, an id in the ChatChannel table. |
| `Channel.Id` | 64 | unsigned | The channel's id among the channels of its type. |
| `PlayerName` | varies | wide string | The new owner, by name. |

### `0x01D0` ChatChannelSetPassword

Sets a chat channel's password: the request a channel's SetPassword call sends, and its slash command.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x01D0` | client to server | fields | | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `Channel` | | the fields below | The channel. |
| `Channel.Type` | 14 | unsigned | The channel's type, an id in the ChatChannel table. |
| `Channel.Id` | 64 | unsigned | The channel's id among the channels of its type. |
| `Password` | varies | wide string | The new password; the slash command sends it empty when given none. |

### `0x01D2` ChatChannelRequestMembers

Asks for a chat channel's members: the request a channel's RequestMembers call sends, and its slash command.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x01D2` | client to server | fields | | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `Channel` | | the fields below | The channel. |
| `Channel.Type` | 14 | unsigned | The channel's type, an id in the ChatChannel table. |
| `Channel.Id` | 64 | unsigned | The channel's id among the channels of its type. |

The server answers with `ChatChannelMembers`.

### `0x01D4` ChatWhisper

Whispers a chat line to a player or, by the account whisper channel, to an account friend.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x01D4` | client to server | purpose | | |

| Field | Bits | Encoding |
|---|---|---|
| `TargetName` | varies | wide string |
| `Unknown1` | varies | wide string |
| `Text` | varies | wide string |
| `Links count` | 5 | unsigned |
| `Links` | | array, counted by `Links count` |
| `Links[].Type` | 4 | unsigned; selects `Links[].Payload` |
| `Links[].Start` | 16 | unsigned |
| `Links[].End` | 16 | unsigned |
| `Links[].Payload` | | union, selected by `Links[].Type` |
| `Links[].Payload(0)` | | when `Links[].Type` is 0 |
| `Links[].Payload(0).Unknown0` | 1 | unsigned |
| `Links[].Payload(1)` | | when `Links[].Type` is 1 |
| `Links[].Payload(1).Seed` | 32 | unsigned |
| `Links[].Payload(2)` | | when `Links[].Type` is 2 |
| `Links[].Payload(2).Unknown0` | 1 | unsigned |
| `Links[].Payload(3)` | | when `Links[].Type` is 3 |
| `Links[].Payload(3).Unknown0` | 1 | unsigned |
| `Links[].Payload(4)` | | when `Links[].Type` is 4 |
| `Links[].Payload(4).ItemId` | 18 | unsigned |
| `Links[].Payload(5)` | | when `Links[].Type` is 5 |
| `Links[].Payload(5).QuestId` | 15 | unsigned |
| `Links[].Payload(6)` | | when `Links[].Type` is 6 |
| `Links[].Payload(6).ArticleId` | 14 | unsigned |
| `Links[].Payload(7)` | | when `Links[].Type` is 7 |
| `Links[].Payload(7).Seed` | 32 | unsigned |
| `Links[].Payload(8)` | | when `Links[].Type` is 8 |
| `Links[].Payload(8).Item` | | the fields below |
| `Links[].Payload(8).Item.Id` | 64 | unsigned |
| `Links[].Payload(8).Item.ItemId` | 18 | unsigned |
| `Links[].Payload(8).Item.Unknown2` | 64 | unsigned |
| `Links[].Payload(8).Item.Unknown3` | 64 | unsigned |
| `Links[].Payload(8).Item.Unknown4` | 32 | unsigned |
| `Links[].Payload(8).Item.Unknown5` | 64 | unsigned |
| `Links[].Payload(8).Item.Unknown6` | 32 | unsigned |
| `Links[].Payload(8).Item.Unknown7` | 32 | unsigned |
| `Links[].Payload(8).Item.Unknown8` | 8 | unsigned |
| `Links[].Payload(8).Item.Unknown9` | 18 | unsigned |
| `Links[].Payload(8).Item.Unknown10 count` | 3 | unsigned |
| `Links[].Payload(8).Item.Unknown10` | | array, counted by `Links[].Payload(8).Item.Unknown10 count` |
| `Links[].Payload(8).Item.Unknown10[]` | 32 | unsigned |
| `Links[].Payload(8).Item.Unknown11 count` | 4 | unsigned |
| `Links[].Payload(8).Item.Unknown11` | | array, counted by `Links[].Payload(8).Item.Unknown11 count` |
| `Links[].Payload(8).Item.Unknown11[]` | 32 | unsigned |
| `Links[].Payload(9)` | | when `Links[].Type` is 9 |
| `Links[].Payload(9).ItemId` | 64 | unsigned |
| `Links[].Payload(10)` | | when `Links[].Type` is 10 |
| `Links[].Payload(10).MapZoneId` | 14 | unsigned |
| `Links[].Payload(10).X` | 32 | float |
| `Links[].Payload(10).Z` | 32 | float |
| `Links[].Payload(11)` | | when `Links[].Type` is 11 |
| `Links[].Payload(11).LootId` | 32 | unsigned |
| `ChatId` | 16 | unsigned |
| `IsAccountWhisper` | 1 | unsigned |

The server answers a failed whisper with `ChatWhisperFailed`, which returns the name and the bit.

## Both ways

### `0x01B6` ChatChannelKeyRecord

A chat channel key, which the client registers as a message of its own; nothing sends it.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x01B6` | both ways | fields | | yes |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `Type` | 14 | unsigned | The channel's type, an id in the ChatChannel table. |
| `Id` | 64 | unsigned | The channel's id among the channels of its type. |

### `0x01B8` ChatLinkRecord

A chat link, which the client registers as a message of its own; nothing sends it.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x01B8` | both ways | purpose | | yes |

| Field | Bits | Encoding |
|---|---|---|
| `Link` | | the fields below |
| `Link.Type` | 4 | unsigned; selects `Link.Payload` |
| `Link.Start` | 16 | unsigned |
| `Link.End` | 16 | unsigned |
| `Link.Payload` | | union, selected by `Link.Type` |
| `Link.Payload(0)` | | when `Link.Type` is 0 |
| `Link.Payload(0).Unknown0` | 1 | unsigned |
| `Link.Payload(1)` | | when `Link.Type` is 1 |
| `Link.Payload(1).Seed` | 32 | unsigned |
| `Link.Payload(2)` | | when `Link.Type` is 2 |
| `Link.Payload(2).Unknown0` | 1 | unsigned |
| `Link.Payload(3)` | | when `Link.Type` is 3 |
| `Link.Payload(3).Unknown0` | 1 | unsigned |
| `Link.Payload(4)` | | when `Link.Type` is 4 |
| `Link.Payload(4).ItemId` | 18 | unsigned |
| `Link.Payload(5)` | | when `Link.Type` is 5 |
| `Link.Payload(5).QuestId` | 15 | unsigned |
| `Link.Payload(6)` | | when `Link.Type` is 6 |
| `Link.Payload(6).ArticleId` | 14 | unsigned |
| `Link.Payload(7)` | | when `Link.Type` is 7 |
| `Link.Payload(7).Seed` | 32 | unsigned |
| `Link.Payload(8)` | | when `Link.Type` is 8 |
| `Link.Payload(8).Item` | | the fields below |
| `Link.Payload(8).Item.Id` | 64 | unsigned |
| `Link.Payload(8).Item.ItemId` | 18 | unsigned |
| `Link.Payload(8).Item.Unknown2` | 64 | unsigned |
| `Link.Payload(8).Item.Unknown3` | 64 | unsigned |
| `Link.Payload(8).Item.Unknown4` | 32 | unsigned |
| `Link.Payload(8).Item.Unknown5` | 64 | unsigned |
| `Link.Payload(8).Item.Unknown6` | 32 | unsigned |
| `Link.Payload(8).Item.Unknown7` | 32 | unsigned |
| `Link.Payload(8).Item.Unknown8` | 8 | unsigned |
| `Link.Payload(8).Item.Unknown9` | 18 | unsigned |
| `Link.Payload(8).Item.Unknown10 count` | 3 | unsigned |
| `Link.Payload(8).Item.Unknown10` | | array, counted by `Link.Payload(8).Item.Unknown10 count` |
| `Link.Payload(8).Item.Unknown10[]` | 32 | unsigned |
| `Link.Payload(8).Item.Unknown11 count` | 4 | unsigned |
| `Link.Payload(8).Item.Unknown11` | | array, counted by `Link.Payload(8).Item.Unknown11 count` |
| `Link.Payload(8).Item.Unknown11[]` | 32 | unsigned |
| `Link.Payload(9)` | | when `Link.Type` is 9 |
| `Link.Payload(9).ItemId` | 64 | unsigned |
| `Link.Payload(10)` | | when `Link.Type` is 10 |
| `Link.Payload(10).MapZoneId` | 14 | unsigned |
| `Link.Payload(10).X` | 32 | float |
| `Link.Payload(10).Z` | 32 | float |
| `Link.Payload(11)` | | when `Link.Type` is 11 |
| `Link.Payload(11).LootId` | 32 | unsigned |

### `0x01C1` ChatTextReceived

The text block of a chat line the client receives, which it registers as a message of its own; nothing sends it alone.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x01C1` | both ways | purpose | | yes |

| Field | Bits | Encoding |
|---|---|---|
| `Text` | varies | wide string |
| `Links count` | 5 | unsigned |
| `Links` | | array, counted by `Links count` |
| `Links[].Type` | 4 | unsigned; selects `Links[].Payload` |
| `Links[].Start` | 16 | unsigned |
| `Links[].End` | 16 | unsigned |
| `Links[].Payload` | | union, selected by `Links[].Type` |
| `Links[].Payload(0)` | | when `Links[].Type` is 0 |
| `Links[].Payload(0).Unknown0` | 1 | unsigned |
| `Links[].Payload(1)` | | when `Links[].Type` is 1 |
| `Links[].Payload(1).Seed` | 32 | unsigned |
| `Links[].Payload(2)` | | when `Links[].Type` is 2 |
| `Links[].Payload(2).Unknown0` | 1 | unsigned |
| `Links[].Payload(3)` | | when `Links[].Type` is 3 |
| `Links[].Payload(3).Unknown0` | 1 | unsigned |
| `Links[].Payload(4)` | | when `Links[].Type` is 4 |
| `Links[].Payload(4).ItemId` | 18 | unsigned |
| `Links[].Payload(5)` | | when `Links[].Type` is 5 |
| `Links[].Payload(5).QuestId` | 15 | unsigned |
| `Links[].Payload(6)` | | when `Links[].Type` is 6 |
| `Links[].Payload(6).ArticleId` | 14 | unsigned |
| `Links[].Payload(7)` | | when `Links[].Type` is 7 |
| `Links[].Payload(7).Seed` | 32 | unsigned |
| `Links[].Payload(8)` | | when `Links[].Type` is 8 |
| `Links[].Payload(8).Item` | | the fields below |
| `Links[].Payload(8).Item.Id` | 64 | unsigned |
| `Links[].Payload(8).Item.ItemId` | 18 | unsigned |
| `Links[].Payload(8).Item.Unknown2` | 64 | unsigned |
| `Links[].Payload(8).Item.Unknown3` | 64 | unsigned |
| `Links[].Payload(8).Item.Unknown4` | 32 | unsigned |
| `Links[].Payload(8).Item.Unknown5` | 64 | unsigned |
| `Links[].Payload(8).Item.Unknown6` | 32 | unsigned |
| `Links[].Payload(8).Item.Unknown7` | 32 | unsigned |
| `Links[].Payload(8).Item.Unknown8` | 8 | unsigned |
| `Links[].Payload(8).Item.Unknown9` | 18 | unsigned |
| `Links[].Payload(8).Item.Unknown10 count` | 3 | unsigned |
| `Links[].Payload(8).Item.Unknown10` | | array, counted by `Links[].Payload(8).Item.Unknown10 count` |
| `Links[].Payload(8).Item.Unknown10[]` | 32 | unsigned |
| `Links[].Payload(8).Item.Unknown11 count` | 4 | unsigned |
| `Links[].Payload(8).Item.Unknown11` | | array, counted by `Links[].Payload(8).Item.Unknown11 count` |
| `Links[].Payload(8).Item.Unknown11[]` | 32 | unsigned |
| `Links[].Payload(9)` | | when `Links[].Type` is 9 |
| `Links[].Payload(9).ItemId` | 64 | unsigned |
| `Links[].Payload(10)` | | when `Links[].Type` is 10 |
| `Links[].Payload(10).MapZoneId` | 14 | unsigned |
| `Links[].Payload(10).X` | 32 | float |
| `Links[].Payload(10).Z` | 32 | float |
| `Links[].Payload(11)` | | when `Links[].Type` is 11 |
| `Links[].Payload(11).LootId` | 32 | unsigned |
| `CrossFaction` | 1 | unsigned |
| `Unknown3` | 16 | unsigned |

### `0x01C4` ChatTextSent

The text block of a chat line the client sends, which it registers as a message of its own; nothing sends it alone.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x01C4` | both ways | purpose | | yes |

| Field | Bits | Encoding |
|---|---|---|
| `Text` | varies | wide string |
| `Links count` | 5 | unsigned |
| `Links` | | array, counted by `Links count` |
| `Links[].Type` | 4 | unsigned; selects `Links[].Payload` |
| `Links[].Start` | 16 | unsigned |
| `Links[].End` | 16 | unsigned |
| `Links[].Payload` | | union, selected by `Links[].Type` |
| `Links[].Payload(0)` | | when `Links[].Type` is 0 |
| `Links[].Payload(0).Unknown0` | 1 | unsigned |
| `Links[].Payload(1)` | | when `Links[].Type` is 1 |
| `Links[].Payload(1).Seed` | 32 | unsigned |
| `Links[].Payload(2)` | | when `Links[].Type` is 2 |
| `Links[].Payload(2).Unknown0` | 1 | unsigned |
| `Links[].Payload(3)` | | when `Links[].Type` is 3 |
| `Links[].Payload(3).Unknown0` | 1 | unsigned |
| `Links[].Payload(4)` | | when `Links[].Type` is 4 |
| `Links[].Payload(4).ItemId` | 18 | unsigned |
| `Links[].Payload(5)` | | when `Links[].Type` is 5 |
| `Links[].Payload(5).QuestId` | 15 | unsigned |
| `Links[].Payload(6)` | | when `Links[].Type` is 6 |
| `Links[].Payload(6).ArticleId` | 14 | unsigned |
| `Links[].Payload(7)` | | when `Links[].Type` is 7 |
| `Links[].Payload(7).Seed` | 32 | unsigned |
| `Links[].Payload(8)` | | when `Links[].Type` is 8 |
| `Links[].Payload(8).Item` | | the fields below |
| `Links[].Payload(8).Item.Id` | 64 | unsigned |
| `Links[].Payload(8).Item.ItemId` | 18 | unsigned |
| `Links[].Payload(8).Item.Unknown2` | 64 | unsigned |
| `Links[].Payload(8).Item.Unknown3` | 64 | unsigned |
| `Links[].Payload(8).Item.Unknown4` | 32 | unsigned |
| `Links[].Payload(8).Item.Unknown5` | 64 | unsigned |
| `Links[].Payload(8).Item.Unknown6` | 32 | unsigned |
| `Links[].Payload(8).Item.Unknown7` | 32 | unsigned |
| `Links[].Payload(8).Item.Unknown8` | 8 | unsigned |
| `Links[].Payload(8).Item.Unknown9` | 18 | unsigned |
| `Links[].Payload(8).Item.Unknown10 count` | 3 | unsigned |
| `Links[].Payload(8).Item.Unknown10` | | array, counted by `Links[].Payload(8).Item.Unknown10 count` |
| `Links[].Payload(8).Item.Unknown10[]` | 32 | unsigned |
| `Links[].Payload(8).Item.Unknown11 count` | 4 | unsigned |
| `Links[].Payload(8).Item.Unknown11` | | array, counted by `Links[].Payload(8).Item.Unknown11 count` |
| `Links[].Payload(8).Item.Unknown11[]` | 32 | unsigned |
| `Links[].Payload(9)` | | when `Links[].Type` is 9 |
| `Links[].Payload(9).ItemId` | 64 | unsigned |
| `Links[].Payload(10)` | | when `Links[].Type` is 10 |
| `Links[].Payload(10).MapZoneId` | 14 | unsigned |
| `Links[].Payload(10).X` | 32 | float |
| `Links[].Payload(10).Z` | 32 | float |
| `Links[].Payload(11)` | | when `Links[].Type` is 11 |
| `Links[].Payload(11).LootId` | 32 | unsigned |
| `ChatId` | 16 | unsigned |

## Where the code lives

| Piece | Path |
|---|---|
| Message declarations | `Source/NexusTomorrow.Network.World/Message/Model/Chat/` |
| This page's generator | `Tools/NexusTomorrow.ProtocolReference/` |
