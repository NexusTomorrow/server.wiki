![reference, committed](https://img.shields.io/badge/reference-committed-2ea44f) ![verified 2026-10-23](https://img.shields.io/badge/verified-2026--10--23-6e7781) [![dev 7c40919](https://img.shields.io/badge/dev-7c40919-6e7781)](https://github.com/NexusTomorrow/server/commit/7c40919)

Every message in the Guild area: its opcode, direction, how far it is verified, and its fields.

> [!NOTE]
> Generated from the message declarations at dev `7c40919` by `Tools/NexusTomorrow.ProtocolReference`. Don't edit it by hand: change the declaration's documentation and regenerate.

## Server to client

### `0x046F` GuildBankItemAdded

Adds an item to a guild bank tab.

| Opcode | Direction | Verified to |
|---|---|---|
| `0x046F` | server to client | purpose |

| Field | Bits | Encoding |
|---|---|---|
| `GuildId` | | the fields below |
| `GuildId.RealmId` | 14 | unsigned |
| `GuildId.Id` | 64 | unsigned |
| `Item` | | the fields below |
| `Item.Unknown0` | | the fields below |
| `Item.Unknown0.Unknown0` | 64 | unsigned |
| `Item.Unknown0.Unknown1` | 64 | unsigned |
| `Item.Unknown0.Unknown2` | 18 | unsigned |
| `Item.Unknown0.Unknown3` | | the fields below |
| `Item.Unknown0.Unknown3.Location` | 9 | unsigned |
| `Item.Unknown0.Unknown3.Slot` | 32 | unsigned |
| `Item.Unknown0.Unknown4` | 32 | unsigned |
| `Item.Unknown0.Unknown5` | 32 | unsigned |
| `Item.Unknown0.Unknown6` | 64 | unsigned |
| `Item.Unknown0.Unknown7` | 32 | unsigned |
| `Item.Unknown0.Unknown8` | 64 | unsigned |
| `Item.Unknown0.Unknown9` | 32 | float |
| `Item.Unknown0.Unknown10` | 32 | unsigned |
| `Item.Unknown0.Unknown11` | 8 | unsigned |
| `Item.Unknown0.Unknown12` | 32 | unsigned |
| `Item.Unknown0.Unknown13` | 32 | unsigned |
| `Item.Unknown0.Unknown14` | 32 | unsigned |
| `Item.Unknown0.Unknown15[0]` | | the fields below |
| `Item.Unknown0.Unknown15[0].Unknown0` | 3 | unsigned |
| `Item.Unknown0.Unknown15[0].Unknown1` | 32 | unsigned |
| `Item.Unknown0.Unknown15[0].Unknown2` | 32 | unsigned |
| `Item.Unknown0.Unknown15[1]` | | the fields below |
| `Item.Unknown0.Unknown15[1].Unknown0` | 3 | unsigned |
| `Item.Unknown0.Unknown15[1].Unknown1` | 32 | unsigned |
| `Item.Unknown0.Unknown15[1].Unknown2` | 32 | unsigned |
| `Item.Unknown0.Unknown16` | 18 | unsigned |
| `Item.Unknown0.Unknown17 count` | 3 | unsigned |
| `Item.Unknown0.Unknown17` | | array, counted by `Item.Unknown0.Unknown17 count` |
| `Item.Unknown0.Unknown17[]` | 32 | unsigned |
| `Item.Unknown0.Unknown18 count` | 4 | unsigned |
| `Item.Unknown0.Unknown18` | | array, counted by `Item.Unknown0.Unknown18 count` |
| `Item.Unknown0.Unknown18[]` | 32 | unsigned |
| `Item.Unknown0.Unknown19 count` | 6 | unsigned |
| `Item.Unknown0.Unknown19` | | array, counted by `Item.Unknown0.Unknown19 count` |
| `Item.Unknown0.Unknown19[].Unknown0` | 14 | unsigned |
| `Item.Unknown0.Unknown19[].Unknown1` | 64 | unsigned |
| `Item.Unknown0.Unknown20` | 32 | unsigned |
| `Item.Unknown1` | 6 | unsigned |

The client puts the item in its tab's slot and raises GuildBankItem.

### `0x0470` GuildBankItemRemoved

Removes an item from a guild bank tab.

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0470` | server to client | fields |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `GuildId` | | the fields below | The guild, by id. |
| `GuildId.RealmId` | 14 | unsigned | The realm the id belongs to. |
| `GuildId.Id` | 64 | unsigned | The id within its realm. What it identifies, a character or a residence, depends on the member that holds it. |
| `ItemId` | 64 | unsigned | The item, by id. |

The client clears the item's slot and raises GuildBankItem.

### `0x0476` GuildBankItemStackCountChanged

Changes the stack count of an item in a guild bank tab.

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0476` | server to client | fields |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `GuildId` | | the fields below | The guild, by id. |
| `GuildId.RealmId` | 14 | unsigned | The realm the id belongs to. |
| `GuildId.Id` | 64 | unsigned | The id within its realm. What it identifies, a character or a residence, depends on the member that holds it. |
| `ItemId` | 64 | unsigned | The item, by id. |
| `StackCount` | 32 | unsigned | The item's new stack count. |

### `0x0478` GuildBankTabCount

Sets how many bank tabs a guild has.

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0478` | server to client | fields |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `GuildId` | | the fields below | The guild, by id. |
| `GuildId.RealmId` | 14 | unsigned | The realm the id belongs to. |
| `GuildId.Id` | 64 | unsigned | The id within its realm. What it identifies, a character or a residence, depends on the member that holds it. |
| `TabCount` | 32 | unsigned | How many bank tabs the guild has. |

GuildTypeLib's GetBankTabCount returns it; the client raises GuildBankTabCount when it changes.

### `0x0479` GuildBankTabNames

Names a guild's bank tabs.

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0479` | server to client | fields |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `GuildId` | | the fields below | The guild, by id. |
| `GuildId.RealmId` | 14 | unsigned | The realm the id belongs to. |
| `GuildId.Id` | 64 | unsigned | The id within its realm. What it identifies, a character or a residence, depends on the member that holds it. |
| `TabNames[0]` | varies | wide string | Each bank tab's name, in tab order. |
| `TabNames[1]` | varies | wide string | |
| `TabNames[2]` | varies | wide string | |
| `TabNames[3]` | varies | wide string | |
| `TabNames[4]` | varies | wide string | |
| `TabNames[5]` | varies | wide string | |
| `TabNames[6]` | varies | wide string | |
| `TabNames[7]` | varies | wide string | |
| `TabNames[8]` | varies | wide string | |
| `TabNames[9]` | varies | wide string | |

GuildTypeLib's GetBankTabName returns each; the client raises GuildBankTabRename.

### `0x047A` GuildBankTabItems

Fills a guild bank tab with its items.

| Opcode | Direction | Verified to |
|---|---|---|
| `0x047A` | server to client | purpose |

| Field | Bits | Encoding |
|---|---|---|
| `GuildId` | | the fields below |
| `GuildId.RealmId` | 14 | unsigned |
| `GuildId.Id` | 64 | unsigned |
| `Location` | 9 | unsigned |
| `Items count` | 32 | unsigned |
| `Items` | | array, counted by `Items count` |
| `Items[].Unknown0` | | the fields below |
| `Items[].Unknown0.Unknown0` | 64 | unsigned |
| `Items[].Unknown0.Unknown1` | 64 | unsigned |
| `Items[].Unknown0.Unknown2` | 18 | unsigned |
| `Items[].Unknown0.Unknown3` | | the fields below |
| `Items[].Unknown0.Unknown3.Location` | 9 | unsigned |
| `Items[].Unknown0.Unknown3.Slot` | 32 | unsigned |
| `Items[].Unknown0.Unknown4` | 32 | unsigned |
| `Items[].Unknown0.Unknown5` | 32 | unsigned |
| `Items[].Unknown0.Unknown6` | 64 | unsigned |
| `Items[].Unknown0.Unknown7` | 32 | unsigned |
| `Items[].Unknown0.Unknown8` | 64 | unsigned |
| `Items[].Unknown0.Unknown9` | 32 | float |
| `Items[].Unknown0.Unknown10` | 32 | unsigned |
| `Items[].Unknown0.Unknown11` | 8 | unsigned |
| `Items[].Unknown0.Unknown12` | 32 | unsigned |
| `Items[].Unknown0.Unknown13` | 32 | unsigned |
| `Items[].Unknown0.Unknown14` | 32 | unsigned |
| `Items[].Unknown0.Unknown15[0]` | | the fields below |
| `Items[].Unknown0.Unknown15[0].Unknown0` | 3 | unsigned |
| `Items[].Unknown0.Unknown15[0].Unknown1` | 32 | unsigned |
| `Items[].Unknown0.Unknown15[0].Unknown2` | 32 | unsigned |
| `Items[].Unknown0.Unknown15[1]` | | the fields below |
| `Items[].Unknown0.Unknown15[1].Unknown0` | 3 | unsigned |
| `Items[].Unknown0.Unknown15[1].Unknown1` | 32 | unsigned |
| `Items[].Unknown0.Unknown15[1].Unknown2` | 32 | unsigned |
| `Items[].Unknown0.Unknown16` | 18 | unsigned |
| `Items[].Unknown0.Unknown17 count` | 3 | unsigned |
| `Items[].Unknown0.Unknown17` | | array, counted by `Items[].Unknown0.Unknown17 count` |
| `Items[].Unknown0.Unknown17[]` | 32 | unsigned |
| `Items[].Unknown0.Unknown18 count` | 4 | unsigned |
| `Items[].Unknown0.Unknown18` | | array, counted by `Items[].Unknown0.Unknown18 count` |
| `Items[].Unknown0.Unknown18[]` | 32 | unsigned |
| `Items[].Unknown0.Unknown19 count` | 6 | unsigned |
| `Items[].Unknown0.Unknown19` | | array, counted by `Items[].Unknown0.Unknown19 count` |
| `Items[].Unknown0.Unknown19[].Unknown0` | 14 | unsigned |
| `Items[].Unknown0.Unknown19[].Unknown1` | 64 | unsigned |
| `Items[].Unknown0.Unknown20` | 32 | unsigned |
| `Items[].Unknown1` | 6 | unsigned |

The client marks the tab loaded and raises GuildBankTab with the tab's 1-based index.

### `0x0480` GuildClassificationChanged

Sets a guild's classification.

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0480` | server to client | fields |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `GuildId` | | the fields below | The guild, by id. |
| `GuildId.RealmId` | 14 | unsigned | The realm the id belongs to. |
| `GuildId.Id` | 64 | unsigned | The id within its realm. What it identifies, a character or a residence, depends on the member that holds it. |
| `Classification` | 3 | unsigned | The guild's classification, a GuildClassification value. |

GuildTypeLib's GetGuildClassification returns it.

### `0x0487` GuildEventLogUpdate

Adds an entry to a guild's event log, or replaces the entry with its id.

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0487` | server to client | fields |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `GuildId` | | the fields below | The guild, by id. |
| `GuildId.RealmId` | 14 | unsigned | The realm the id belongs to. |
| `GuildId.Id` | 64 | unsigned | The id within its realm. What it identifies, a character or a residence, depends on the member that holds it. |
| `Entry` | | the fields below | The entry. |
| `Entry.Id` | 64 | unsigned | The entry's id, which the client files it under. |
| `Entry.Type` | 17 | unsigned | What happened, a GuildEventType value. In the bank log, 1000 is a money deposit, 1001 a withdrawal and 2000 a repair, and 100000 plus a tab times 1000 an item deposited in that tab (plus 0) or withdrawn (plus 1). |
| `Entry.SubjectId` | 64 | unsigned | Whom or what the entry is about, by type: a member's character id, an achievement or a perk. |
| `Entry.Value1` | 64 | unsigned | The entry's first value, by type: an item's id, an amount of money, or the old rank of a rank change. |
| `Entry.Value2` | 64 | unsigned | The entry's second value, by type: an item's stack count, or the new rank of a rank change. |
| `Entry.Unknown5` | 64 | unsigned | The client gives this value no meaning. |
| `Entry.Time` | 32 | float | When it happened, in days from now: negative in the past. |

The client files the entry by its id and raises GuildEventLogChange.

### `0x0489` GuildEventLog

Sends a guild's event log or its bank log.

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0489` | server to client | purpose |

| Field | Bits | Encoding |
|---|---|---|
| `GuildId` | | the fields below |
| `GuildId.RealmId` | 14 | unsigned |
| `GuildId.Id` | 64 | unsigned |
| `Unknown1` | 1 | unsigned |
| `Entries count` | 32 | unsigned |
| `Entries` | | array, counted by `Entries count` |
| `Entries[].Id` | 64 | unsigned |
| `Entries[].Type` | 17 | unsigned |
| `Entries[].SubjectId` | 64 | unsigned |
| `Entries[].Value1` | 64 | unsigned |
| `Entries[].Value2` | 64 | unsigned |
| `Entries[].Unknown5` | 64 | unsigned |
| `Entries[].Time` | 32 | float |

### `0x048A` GuildEventLogEntryRemoved

Removes an entry from a guild's event log.

| Opcode | Direction | Verified to |
|---|---|---|
| `0x048A` | server to client | fields |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `GuildId` | | the fields below | The guild, by id. |
| `GuildId.RealmId` | 14 | unsigned | The realm the id belongs to. |
| `GuildId.Id` | 64 | unsigned | The id within its realm. What it identifies, a character or a residence, depends on the member that holds it. |
| `EntryId` | 64 | unsigned | The entry, by its id in the log. |

### `0x048B` GuildFlags

Sets a guild's flags.

| Opcode | Direction | Verified to |
|---|---|---|
| `0x048B` | server to client | purpose |

| Field | Bits | Encoding |
|---|---|---|
| `GuildId` | | the fields below |
| `GuildId.RealmId` | 14 | unsigned |
| `GuildId.Id` | 64 | unsigned |
| `Flags` | 32 | unsigned |

The client then raises GuildFlags.

### `0x048D` GuildInfluenceAndMoney

Sets a guild's influence, money and war coins.

| Opcode | Direction | Verified to |
|---|---|---|
| `0x048D` | server to client | fields |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `GuildId` | | the fields below | The guild, by id. |
| `GuildId.RealmId` | 14 | unsigned | The realm the id belongs to. |
| `GuildId.Id` | 64 | unsigned | The id within its realm. What it identifies, a character or a residence, depends on the member that holds it. |
| `Influence` | 32 | unsigned | The guild's influence, the event's nInfluence. |
| `BonusInfluenceRemaining` | 32 | unsigned | The bonus influence remaining, the event's nBonusInfluenceRemaining. |
| `Money` | 64 | unsigned | The guild's money, the event's monUpdated. |
| `WarCoins` | 32 | unsigned | The guild's war coins. |

The client raises GuildInfluenceAndMoney with the guild, the influence, the money and the bonus influence remaining, and GuildWarCoinsChanged with the difference when the war coins changed.

### `0x048F` GuildInfoMessageChanged

Sets a guild's info message.

| Opcode | Direction | Verified to |
|---|---|---|
| `0x048F` | server to client | fields |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `GuildId` | | the fields below | The guild, by id. |
| `GuildId.RealmId` | 14 | unsigned | The realm the id belongs to. |
| `GuildId.Id` | 64 | unsigned | The id within its realm. What it identifies, a character or a residence, depends on the member that holds it. |
| `InfoMessage` | varies | wide string | The guild's info message. |

GuildTypeLib's GetInfoMessage returns it; the client raises GuildInfoMessage.

### `0x0491` GuildInviteReceived

Invites the player to a guild.

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0491` | server to client | purpose |

| Field | Bits | Encoding |
|---|---|---|
| `InviterName` | varies | wide string |
| `GuildName` | varies | wide string |
| `GuildFlags` | 32 | unsigned |
| `GuildType` | 4 | unsigned |
| `Unknown4` | 64 | unsigned |

The client raises GuildInvite with the guild's name, the inviter's, the type and the flags.

### `0x0493` Server0493

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0493` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | | the fields below |
| `Unknown0.Unknown0` | 64 | unsigned |
| `Unknown0.Unknown1` | varies | wide string |
| `Unknown0.Unknown2` | 32 | unsigned |
| `Unknown0.Unknown3` | 4 | unsigned |
| `Unknown0.Unknown4[0]` | | the fields below |
| `Unknown0.Unknown4[0].Name` | varies | wide string |
| `Unknown0.Unknown4[0].Permissions` | 32 | unsigned |
| `Unknown0.Unknown4[0].BankTabPermissions` | 64 | unsigned |
| `Unknown0.Unknown4[0].MoneyWithdrawLimit` | 64 | unsigned |
| `Unknown0.Unknown4[0].RepairLimit` | 64 | unsigned |
| `Unknown0.Unknown4[1]` | | the fields below |
| `Unknown0.Unknown4[1].Name` | varies | wide string |
| `Unknown0.Unknown4[1].Permissions` | 32 | unsigned |
| `Unknown0.Unknown4[1].BankTabPermissions` | 64 | unsigned |
| `Unknown0.Unknown4[1].MoneyWithdrawLimit` | 64 | unsigned |
| `Unknown0.Unknown4[1].RepairLimit` | 64 | unsigned |
| `Unknown0.Unknown4[2]` | | the fields below |
| `Unknown0.Unknown4[2].Name` | varies | wide string |
| `Unknown0.Unknown4[2].Permissions` | 32 | unsigned |
| `Unknown0.Unknown4[2].BankTabPermissions` | 64 | unsigned |
| `Unknown0.Unknown4[2].MoneyWithdrawLimit` | 64 | unsigned |
| `Unknown0.Unknown4[2].RepairLimit` | 64 | unsigned |
| `Unknown0.Unknown4[3]` | | the fields below |
| `Unknown0.Unknown4[3].Name` | varies | wide string |
| `Unknown0.Unknown4[3].Permissions` | 32 | unsigned |
| `Unknown0.Unknown4[3].BankTabPermissions` | 64 | unsigned |
| `Unknown0.Unknown4[3].MoneyWithdrawLimit` | 64 | unsigned |
| `Unknown0.Unknown4[3].RepairLimit` | 64 | unsigned |
| `Unknown0.Unknown4[4]` | | the fields below |
| `Unknown0.Unknown4[4].Name` | varies | wide string |
| `Unknown0.Unknown4[4].Permissions` | 32 | unsigned |
| `Unknown0.Unknown4[4].BankTabPermissions` | 64 | unsigned |
| `Unknown0.Unknown4[4].MoneyWithdrawLimit` | 64 | unsigned |
| `Unknown0.Unknown4[4].RepairLimit` | 64 | unsigned |
| `Unknown0.Unknown4[5]` | | the fields below |
| `Unknown0.Unknown4[5].Name` | varies | wide string |
| `Unknown0.Unknown4[5].Permissions` | 32 | unsigned |
| `Unknown0.Unknown4[5].BankTabPermissions` | 64 | unsigned |
| `Unknown0.Unknown4[5].MoneyWithdrawLimit` | 64 | unsigned |
| `Unknown0.Unknown4[5].RepairLimit` | 64 | unsigned |
| `Unknown0.Unknown4[6]` | | the fields below |
| `Unknown0.Unknown4[6].Name` | varies | wide string |
| `Unknown0.Unknown4[6].Permissions` | 32 | unsigned |
| `Unknown0.Unknown4[6].BankTabPermissions` | 64 | unsigned |
| `Unknown0.Unknown4[6].MoneyWithdrawLimit` | 64 | unsigned |
| `Unknown0.Unknown4[6].RepairLimit` | 64 | unsigned |
| `Unknown0.Unknown4[7]` | | the fields below |
| `Unknown0.Unknown4[7].Name` | varies | wide string |
| `Unknown0.Unknown4[7].Permissions` | 32 | unsigned |
| `Unknown0.Unknown4[7].BankTabPermissions` | 64 | unsigned |
| `Unknown0.Unknown4[7].MoneyWithdrawLimit` | 64 | unsigned |
| `Unknown0.Unknown4[7].RepairLimit` | 64 | unsigned |
| `Unknown0.Unknown4[8]` | | the fields below |
| `Unknown0.Unknown4[8].Name` | varies | wide string |
| `Unknown0.Unknown4[8].Permissions` | 32 | unsigned |
| `Unknown0.Unknown4[8].BankTabPermissions` | 64 | unsigned |
| `Unknown0.Unknown4[8].MoneyWithdrawLimit` | 64 | unsigned |
| `Unknown0.Unknown4[8].RepairLimit` | 64 | unsigned |
| `Unknown0.Unknown4[9]` | | the fields below |
| `Unknown0.Unknown4[9].Name` | varies | wide string |
| `Unknown0.Unknown4[9].Permissions` | 32 | unsigned |
| `Unknown0.Unknown4[9].BankTabPermissions` | 64 | unsigned |
| `Unknown0.Unknown4[9].MoneyWithdrawLimit` | 64 | unsigned |
| `Unknown0.Unknown4[9].RepairLimit` | 64 | unsigned |
| `Unknown0.Unknown5` | | the fields below |
| `Unknown0.Unknown5.Background` | | the fields below |
| `Unknown0.Unknown5.Background.PartId` | 14 | unsigned |
| `Unknown0.Unknown5.Background.Color1` | 14 | unsigned |
| `Unknown0.Unknown5.Background.Color2` | 14 | unsigned |
| `Unknown0.Unknown5.Background.Color3` | 14 | unsigned |
| `Unknown0.Unknown5.Foreground` | | the fields below |
| `Unknown0.Unknown5.Foreground.PartId` | 14 | unsigned |
| `Unknown0.Unknown5.Foreground.Color1` | 14 | unsigned |
| `Unknown0.Unknown5.Foreground.Color2` | 14 | unsigned |
| `Unknown0.Unknown5.Foreground.Color3` | 14 | unsigned |
| `Unknown0.Unknown5.ScanLines` | | the fields below |
| `Unknown0.Unknown5.ScanLines.PartId` | 14 | unsigned |
| `Unknown0.Unknown5.ScanLines.Color1` | 14 | unsigned |
| `Unknown0.Unknown5.ScanLines.Color2` | 14 | unsigned |
| `Unknown0.Unknown5.ScanLines.Color3` | 14 | unsigned |
| `Unknown0.Unknown6` | 32 | unsigned |
| `Unknown0.Unknown7` | 32 | unsigned |
| `Unknown0.Unknown8` | 32 | unsigned |
| `Unknown0.Unknown9` | 32 | unsigned |
| `Unknown0.Unknown10` | 64 | unsigned |
| `Unknown0.Unknown11` | 32 | unsigned |
| `Unknown0.Unknown12` | 32 | unsigned |
| `Unknown0.Unknown13[0]` | varies | wide string |
| `Unknown0.Unknown13[1]` | varies | wide string |
| `Unknown0.Unknown13[2]` | varies | wide string |
| `Unknown0.Unknown13[3]` | varies | wide string |
| `Unknown0.Unknown13[4]` | varies | wide string |
| `Unknown0.Unknown13[5]` | varies | wide string |
| `Unknown0.Unknown13[6]` | varies | wide string |
| `Unknown0.Unknown13[7]` | varies | wide string |
| `Unknown0.Unknown13[8]` | varies | wide string |
| `Unknown0.Unknown13[9]` | varies | wide string |
| `Unknown0.Unknown14[0]` | 8 | unsigned |
| `Unknown0.Unknown14[1]` | 8 | unsigned |
| `Unknown0.Unknown14[2]` | 8 | unsigned |
| `Unknown0.Unknown14[3]` | 8 | unsigned |
| `Unknown0.Unknown14[4]` | 8 | unsigned |
| `Unknown0.Unknown14[5]` | 8 | unsigned |
| `Unknown0.Unknown14[6]` | 8 | unsigned |
| `Unknown0.Unknown14[7]` | 8 | unsigned |
| `Unknown0.Unknown14[8]` | 8 | unsigned |
| `Unknown0.Unknown14[9]` | 8 | unsigned |
| `Unknown0.Unknown14[10]` | 8 | unsigned |
| `Unknown0.Unknown14[11]` | 8 | unsigned |
| `Unknown0.Unknown14[12]` | 8 | unsigned |
| `Unknown0.Unknown14[13]` | 8 | unsigned |
| `Unknown0.Unknown14[14]` | 8 | unsigned |
| `Unknown0.Unknown14[15]` | 8 | unsigned |
| `Unknown0.Unknown15 count` | 32 | unsigned |
| `Unknown0.Unknown15` | | array, counted by `Unknown0.Unknown15 count` |
| `Unknown0.Unknown15[].Unknown0` | 14 | unsigned |
| `Unknown0.Unknown15[].Unknown1` | 32 | float |
| `Unknown0.Unknown16` | | the fields below |
| `Unknown0.Unknown16.Unknown0` | varies | wide string |
| `Unknown0.Unknown16.Unknown1` | varies | wide string |
| `Unknown0.Unknown16.Unknown2` | 3 | unsigned |
| `Unknown0.Unknown16.Unknown3` | | the fields below |
| `Unknown0.Unknown16.Unknown3.Unknown0` | 32 | unsigned |
| `Unknown0.Unknown16.Unknown3.Unknown1` | 32 | unsigned |
| `Unknown0.Unknown16.Unknown3.Unknown2` | 32 | unsigned |
| `Unknown0.Unknown16.Unknown3.Unknown3` | 32 | unsigned |
| `Unknown0.Unknown16.Unknown3.Unknown4` | 32 | unsigned |
| `Unknown0.Unknown16.Unknown3.Unknown5` | 32 | unsigned |
| `Unknown0.Unknown16.Unknown4` | 32 | float |
| `Unknown1` | | the fields below |
| `Unknown1.Unknown0` | | the fields below |
| `Unknown1.Unknown0.RealmId` | 14 | unsigned |
| `Unknown1.Unknown0.Id` | 64 | unsigned |
| `Unknown1.Unknown1` | 32 | unsigned |
| `Unknown1.Unknown2` | varies | wide string |
| `Unknown1.Unknown3` | 2 | unsigned |
| `Unknown1.Unknown4` | 8 | unsigned |
| `Unknown1.Unknown5` | 24 | unsigned |
| `Unknown1.Unknown6` | 8 | unsigned |
| `Unknown1.Unknown7` | 24 | unsigned |
| `Unknown1.Unknown8` | 32 | unsigned |
| `Unknown1.Unknown9` | 32 | float |
| `Unknown1.Unknown10` | 32 | unsigned |
| `Unknown1.Unknown11` | 32 | unsigned |
| `Unknown1.Unknown12` | 32 | unsigned |
| `Unknown1.Unknown13` | varies | wide string |
| `Unknown1.Unknown14` | 32 | unsigned |
| `Unknown1.Unknown15` | 32 | unsigned |
| `Unknown2` | | the fields below |
| `Unknown2.MoneyToday` | 64 | unsigned |
| `Unknown2.ItemsToday[0]` | 32 | unsigned |
| `Unknown2.ItemsToday[1]` | 32 | unsigned |
| `Unknown2.ItemsToday[2]` | 32 | unsigned |
| `Unknown2.ItemsToday[3]` | 32 | unsigned |
| `Unknown2.ItemsToday[4]` | 32 | unsigned |
| `Unknown2.ItemsToday[5]` | 32 | unsigned |
| `Unknown2.ItemsToday[6]` | 32 | unsigned |
| `Unknown2.ItemsToday[7]` | 32 | unsigned |
| `Unknown2.ItemsToday[8]` | 32 | unsigned |
| `Unknown2.ItemsToday[9]` | 32 | unsigned |
| `Unknown2.RepairToday` | 64 | unsigned |
| `Unknown3` | 1 | unsigned |

### `0x0495` GuildRemoved

Takes the player out of a guild.

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0495` | server to client | fields |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `GuildId` | | the fields below | The guild, by id. |
| `GuildId.RealmId` | 14 | unsigned | The realm the id belongs to. |
| `GuildId.Id` | 64 | unsigned | The id within its realm. What it identifies, a character or a residence, depends on the member that holds it. |

The client leaves the guild's chat and drops the guild.

### `0x0497` Server0497

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0497` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned; counts `Unknown2`, `Unknown3`, `Unknown4` |
| `Unknown1` | 32 | unsigned |
| `Unknown2` | | array, counted by `Unknown0` |
| `Unknown2[].Unknown0` | 64 | unsigned |
| `Unknown2[].Unknown1` | varies | wide string |
| `Unknown2[].Unknown2` | 32 | unsigned |
| `Unknown2[].Unknown3` | 4 | unsigned |
| `Unknown2[].Unknown4[0]` | | the fields below |
| `Unknown2[].Unknown4[0].Name` | varies | wide string |
| `Unknown2[].Unknown4[0].Permissions` | 32 | unsigned |
| `Unknown2[].Unknown4[0].BankTabPermissions` | 64 | unsigned |
| `Unknown2[].Unknown4[0].MoneyWithdrawLimit` | 64 | unsigned |
| `Unknown2[].Unknown4[0].RepairLimit` | 64 | unsigned |
| `Unknown2[].Unknown4[1]` | | the fields below |
| `Unknown2[].Unknown4[1].Name` | varies | wide string |
| `Unknown2[].Unknown4[1].Permissions` | 32 | unsigned |
| `Unknown2[].Unknown4[1].BankTabPermissions` | 64 | unsigned |
| `Unknown2[].Unknown4[1].MoneyWithdrawLimit` | 64 | unsigned |
| `Unknown2[].Unknown4[1].RepairLimit` | 64 | unsigned |
| `Unknown2[].Unknown4[2]` | | the fields below |
| `Unknown2[].Unknown4[2].Name` | varies | wide string |
| `Unknown2[].Unknown4[2].Permissions` | 32 | unsigned |
| `Unknown2[].Unknown4[2].BankTabPermissions` | 64 | unsigned |
| `Unknown2[].Unknown4[2].MoneyWithdrawLimit` | 64 | unsigned |
| `Unknown2[].Unknown4[2].RepairLimit` | 64 | unsigned |
| `Unknown2[].Unknown4[3]` | | the fields below |
| `Unknown2[].Unknown4[3].Name` | varies | wide string |
| `Unknown2[].Unknown4[3].Permissions` | 32 | unsigned |
| `Unknown2[].Unknown4[3].BankTabPermissions` | 64 | unsigned |
| `Unknown2[].Unknown4[3].MoneyWithdrawLimit` | 64 | unsigned |
| `Unknown2[].Unknown4[3].RepairLimit` | 64 | unsigned |
| `Unknown2[].Unknown4[4]` | | the fields below |
| `Unknown2[].Unknown4[4].Name` | varies | wide string |
| `Unknown2[].Unknown4[4].Permissions` | 32 | unsigned |
| `Unknown2[].Unknown4[4].BankTabPermissions` | 64 | unsigned |
| `Unknown2[].Unknown4[4].MoneyWithdrawLimit` | 64 | unsigned |
| `Unknown2[].Unknown4[4].RepairLimit` | 64 | unsigned |
| `Unknown2[].Unknown4[5]` | | the fields below |
| `Unknown2[].Unknown4[5].Name` | varies | wide string |
| `Unknown2[].Unknown4[5].Permissions` | 32 | unsigned |
| `Unknown2[].Unknown4[5].BankTabPermissions` | 64 | unsigned |
| `Unknown2[].Unknown4[5].MoneyWithdrawLimit` | 64 | unsigned |
| `Unknown2[].Unknown4[5].RepairLimit` | 64 | unsigned |
| `Unknown2[].Unknown4[6]` | | the fields below |
| `Unknown2[].Unknown4[6].Name` | varies | wide string |
| `Unknown2[].Unknown4[6].Permissions` | 32 | unsigned |
| `Unknown2[].Unknown4[6].BankTabPermissions` | 64 | unsigned |
| `Unknown2[].Unknown4[6].MoneyWithdrawLimit` | 64 | unsigned |
| `Unknown2[].Unknown4[6].RepairLimit` | 64 | unsigned |
| `Unknown2[].Unknown4[7]` | | the fields below |
| `Unknown2[].Unknown4[7].Name` | varies | wide string |
| `Unknown2[].Unknown4[7].Permissions` | 32 | unsigned |
| `Unknown2[].Unknown4[7].BankTabPermissions` | 64 | unsigned |
| `Unknown2[].Unknown4[7].MoneyWithdrawLimit` | 64 | unsigned |
| `Unknown2[].Unknown4[7].RepairLimit` | 64 | unsigned |
| `Unknown2[].Unknown4[8]` | | the fields below |
| `Unknown2[].Unknown4[8].Name` | varies | wide string |
| `Unknown2[].Unknown4[8].Permissions` | 32 | unsigned |
| `Unknown2[].Unknown4[8].BankTabPermissions` | 64 | unsigned |
| `Unknown2[].Unknown4[8].MoneyWithdrawLimit` | 64 | unsigned |
| `Unknown2[].Unknown4[8].RepairLimit` | 64 | unsigned |
| `Unknown2[].Unknown4[9]` | | the fields below |
| `Unknown2[].Unknown4[9].Name` | varies | wide string |
| `Unknown2[].Unknown4[9].Permissions` | 32 | unsigned |
| `Unknown2[].Unknown4[9].BankTabPermissions` | 64 | unsigned |
| `Unknown2[].Unknown4[9].MoneyWithdrawLimit` | 64 | unsigned |
| `Unknown2[].Unknown4[9].RepairLimit` | 64 | unsigned |
| `Unknown2[].Unknown5` | | the fields below |
| `Unknown2[].Unknown5.Background` | | the fields below |
| `Unknown2[].Unknown5.Background.PartId` | 14 | unsigned |
| `Unknown2[].Unknown5.Background.Color1` | 14 | unsigned |
| `Unknown2[].Unknown5.Background.Color2` | 14 | unsigned |
| `Unknown2[].Unknown5.Background.Color3` | 14 | unsigned |
| `Unknown2[].Unknown5.Foreground` | | the fields below |
| `Unknown2[].Unknown5.Foreground.PartId` | 14 | unsigned |
| `Unknown2[].Unknown5.Foreground.Color1` | 14 | unsigned |
| `Unknown2[].Unknown5.Foreground.Color2` | 14 | unsigned |
| `Unknown2[].Unknown5.Foreground.Color3` | 14 | unsigned |
| `Unknown2[].Unknown5.ScanLines` | | the fields below |
| `Unknown2[].Unknown5.ScanLines.PartId` | 14 | unsigned |
| `Unknown2[].Unknown5.ScanLines.Color1` | 14 | unsigned |
| `Unknown2[].Unknown5.ScanLines.Color2` | 14 | unsigned |
| `Unknown2[].Unknown5.ScanLines.Color3` | 14 | unsigned |
| `Unknown2[].Unknown6` | 32 | unsigned |
| `Unknown2[].Unknown7` | 32 | unsigned |
| `Unknown2[].Unknown8` | 32 | unsigned |
| `Unknown2[].Unknown9` | 32 | unsigned |
| `Unknown2[].Unknown10` | 64 | unsigned |
| `Unknown2[].Unknown11` | 32 | unsigned |
| `Unknown2[].Unknown12` | 32 | unsigned |
| `Unknown2[].Unknown13[0]` | varies | wide string |
| `Unknown2[].Unknown13[1]` | varies | wide string |
| `Unknown2[].Unknown13[2]` | varies | wide string |
| `Unknown2[].Unknown13[3]` | varies | wide string |
| `Unknown2[].Unknown13[4]` | varies | wide string |
| `Unknown2[].Unknown13[5]` | varies | wide string |
| `Unknown2[].Unknown13[6]` | varies | wide string |
| `Unknown2[].Unknown13[7]` | varies | wide string |
| `Unknown2[].Unknown13[8]` | varies | wide string |
| `Unknown2[].Unknown13[9]` | varies | wide string |
| `Unknown2[].Unknown14[0]` | 8 | unsigned |
| `Unknown2[].Unknown14[1]` | 8 | unsigned |
| `Unknown2[].Unknown14[2]` | 8 | unsigned |
| `Unknown2[].Unknown14[3]` | 8 | unsigned |
| `Unknown2[].Unknown14[4]` | 8 | unsigned |
| `Unknown2[].Unknown14[5]` | 8 | unsigned |
| `Unknown2[].Unknown14[6]` | 8 | unsigned |
| `Unknown2[].Unknown14[7]` | 8 | unsigned |
| `Unknown2[].Unknown14[8]` | 8 | unsigned |
| `Unknown2[].Unknown14[9]` | 8 | unsigned |
| `Unknown2[].Unknown14[10]` | 8 | unsigned |
| `Unknown2[].Unknown14[11]` | 8 | unsigned |
| `Unknown2[].Unknown14[12]` | 8 | unsigned |
| `Unknown2[].Unknown14[13]` | 8 | unsigned |
| `Unknown2[].Unknown14[14]` | 8 | unsigned |
| `Unknown2[].Unknown14[15]` | 8 | unsigned |
| `Unknown2[].Unknown15 count` | 32 | unsigned |
| `Unknown2[].Unknown15` | | array, counted by `Unknown2[].Unknown15 count` |
| `Unknown2[].Unknown15[].Unknown0` | 14 | unsigned |
| `Unknown2[].Unknown15[].Unknown1` | 32 | float |
| `Unknown2[].Unknown16` | | the fields below |
| `Unknown2[].Unknown16.Unknown0` | varies | wide string |
| `Unknown2[].Unknown16.Unknown1` | varies | wide string |
| `Unknown2[].Unknown16.Unknown2` | 3 | unsigned |
| `Unknown2[].Unknown16.Unknown3` | | the fields below |
| `Unknown2[].Unknown16.Unknown3.Unknown0` | 32 | unsigned |
| `Unknown2[].Unknown16.Unknown3.Unknown1` | 32 | unsigned |
| `Unknown2[].Unknown16.Unknown3.Unknown2` | 32 | unsigned |
| `Unknown2[].Unknown16.Unknown3.Unknown3` | 32 | unsigned |
| `Unknown2[].Unknown16.Unknown3.Unknown4` | 32 | unsigned |
| `Unknown2[].Unknown16.Unknown3.Unknown5` | 32 | unsigned |
| `Unknown2[].Unknown16.Unknown4` | 32 | float |
| `Unknown3` | | array, counted by `Unknown0` |
| `Unknown3[].Unknown0` | | the fields below |
| `Unknown3[].Unknown0.RealmId` | 14 | unsigned |
| `Unknown3[].Unknown0.Id` | 64 | unsigned |
| `Unknown3[].Unknown1` | 32 | unsigned |
| `Unknown3[].Unknown2` | varies | wide string |
| `Unknown3[].Unknown3` | 2 | unsigned |
| `Unknown3[].Unknown4` | 8 | unsigned |
| `Unknown3[].Unknown5` | 24 | unsigned |
| `Unknown3[].Unknown6` | 8 | unsigned |
| `Unknown3[].Unknown7` | 24 | unsigned |
| `Unknown3[].Unknown8` | 32 | unsigned |
| `Unknown3[].Unknown9` | 32 | float |
| `Unknown3[].Unknown10` | 32 | unsigned |
| `Unknown3[].Unknown11` | 32 | unsigned |
| `Unknown3[].Unknown12` | 32 | unsigned |
| `Unknown3[].Unknown13` | varies | wide string |
| `Unknown3[].Unknown14` | 32 | unsigned |
| `Unknown3[].Unknown15` | 32 | unsigned |
| `Unknown4` | | array, counted by `Unknown0` |
| `Unknown4[].MoneyToday` | 64 | unsigned |
| `Unknown4[].ItemsToday[0]` | 32 | unsigned |
| `Unknown4[].ItemsToday[1]` | 32 | unsigned |
| `Unknown4[].ItemsToday[2]` | 32 | unsigned |
| `Unknown4[].ItemsToday[3]` | 32 | unsigned |
| `Unknown4[].ItemsToday[4]` | 32 | unsigned |
| `Unknown4[].ItemsToday[5]` | 32 | unsigned |
| `Unknown4[].ItemsToday[6]` | 32 | unsigned |
| `Unknown4[].ItemsToday[7]` | 32 | unsigned |
| `Unknown4[].ItemsToday[8]` | 32 | unsigned |
| `Unknown4[].ItemsToday[9]` | 32 | unsigned |
| `Unknown4[].RepairToday` | 64 | unsigned |

### `0x04A0` Server04A0

| Opcode | Direction | Verified to |
|---|---|---|
| `0x04A0` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | | the fields below |
| `Unknown0.RealmId` | 14 | unsigned |
| `Unknown0.Id` | 64 | unsigned |
| `Unknown1 count` | 32 | unsigned |
| `Unknown1` | | array, counted by `Unknown1 count` |
| `Unknown1[].Unknown0` | | the fields below |
| `Unknown1[].Unknown0.RealmId` | 14 | unsigned |
| `Unknown1[].Unknown0.Id` | 64 | unsigned |
| `Unknown1[].Unknown1` | 32 | unsigned |
| `Unknown1[].Unknown2` | varies | wide string |
| `Unknown1[].Unknown3` | 2 | unsigned |
| `Unknown1[].Unknown4` | 8 | unsigned |
| `Unknown1[].Unknown5` | 24 | unsigned |
| `Unknown1[].Unknown6` | 8 | unsigned |
| `Unknown1[].Unknown7` | 24 | unsigned |
| `Unknown1[].Unknown8` | 32 | unsigned |
| `Unknown1[].Unknown9` | 32 | float |
| `Unknown1[].Unknown10` | 32 | unsigned |
| `Unknown1[].Unknown11` | 32 | unsigned |
| `Unknown1[].Unknown12` | 32 | unsigned |
| `Unknown1[].Unknown13` | varies | wide string |
| `Unknown1[].Unknown14` | 32 | unsigned |
| `Unknown1[].Unknown15` | 32 | unsigned |
| `Unknown2` | 1 | unsigned |

### `0x04A1` GuildBankWithdrawalsChanged

Updates what the player has withdrawn from the guild bank today.

| Opcode | Direction | Verified to |
|---|---|---|
| `0x04A1` | server to client | fields |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `GuildId` | | the fields below | The guild, by id. |
| `GuildId.RealmId` | 14 | unsigned | The realm the id belongs to. |
| `GuildId.Id` | 64 | unsigned | The id within its realm. What it identifies, a character or a residence, depends on the member that holds it. |
| `Withdrawals` | | the fields below | What the player has withdrawn today. |
| `Withdrawals.MoneyToday` | 64 | unsigned | The money withdrawn today. |
| `Withdrawals.ItemsToday[0]` | 32 | unsigned | The items withdrawn today, a count for each tab in tab order. |
| `Withdrawals.ItemsToday[1]` | 32 | unsigned | |
| `Withdrawals.ItemsToday[2]` | 32 | unsigned | |
| `Withdrawals.ItemsToday[3]` | 32 | unsigned | |
| `Withdrawals.ItemsToday[4]` | 32 | unsigned | |
| `Withdrawals.ItemsToday[5]` | 32 | unsigned | |
| `Withdrawals.ItemsToday[6]` | 32 | unsigned | |
| `Withdrawals.ItemsToday[7]` | 32 | unsigned | |
| `Withdrawals.ItemsToday[8]` | 32 | unsigned | |
| `Withdrawals.ItemsToday[9]` | 32 | unsigned | |
| `Withdrawals.RepairToday` | 64 | unsigned | The money spent on repairs today; GuildTypeLib's GetBankMoneyRepairRemaining is the rank's repair limit less this. |

The client raises GuildBankWithdraw.

### `0x04A2` GuildMemberRemove

Removes a member from a guild and sets its member counts.

| Opcode | Direction | Verified to |
|---|---|---|
| `0x04A2` | server to client | purpose |

| Field | Bits | Encoding |
|---|---|---|
| `GuildId` | | the fields below |
| `GuildId.RealmId` | 14 | unsigned |
| `GuildId.Id` | 64 | unsigned |
| `MemberId` | | the fields below |
| `MemberId.RealmId` | 14 | unsigned |
| `MemberId.Id` | 64 | unsigned |
| `MemberCount` | 16 | unsigned |
| `OnlineMemberCount` | 16 | unsigned |

The client then raises GuildMemberChange.

### `0x04A3` GuildMemberChange

Updates one member of a guild and sets its member counts.

| Opcode | Direction | Verified to |
|---|---|---|
| `0x04A3` | server to client | purpose |

| Field | Bits | Encoding |
|---|---|---|
| `GuildId` | | the fields below |
| `GuildId.RealmId` | 14 | unsigned |
| `GuildId.Id` | 64 | unsigned |
| `Member` | | the fields below |
| `Member.Unknown0` | | the fields below |
| `Member.Unknown0.RealmId` | 14 | unsigned |
| `Member.Unknown0.Id` | 64 | unsigned |
| `Member.Unknown1` | 32 | unsigned |
| `Member.Unknown2` | varies | wide string |
| `Member.Unknown3` | 2 | unsigned |
| `Member.Unknown4` | 8 | unsigned |
| `Member.Unknown5` | 24 | unsigned |
| `Member.Unknown6` | 8 | unsigned |
| `Member.Unknown7` | 24 | unsigned |
| `Member.Unknown8` | 32 | unsigned |
| `Member.Unknown9` | 32 | float |
| `Member.Unknown10` | 32 | unsigned |
| `Member.Unknown11` | 32 | unsigned |
| `Member.Unknown12` | 32 | unsigned |
| `Member.Unknown13` | varies | wide string |
| `Member.Unknown14` | 32 | unsigned |
| `Member.Unknown15` | 32 | unsigned |
| `MemberCount` | 16 | unsigned |
| `OnlineMemberCount` | 16 | unsigned |

The client then raises GuildMemberChange.

### `0x04A5` GuildMessageOfTheDayChanged

Sets a guild's message of the day.

| Opcode | Direction | Verified to |
|---|---|---|
| `0x04A5` | server to client | fields |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `GuildId` | | the fields below | The guild, by id. |
| `GuildId.RealmId` | 14 | unsigned | The realm the id belongs to. |
| `GuildId.Id` | 64 | unsigned | The id within its realm. What it identifies, a character or a residence, depends on the member that holds it. |
| `MessageOfTheDay` | varies | wide string | The guild's message of the day. |

GuildTypeLib's GetMessageOfTheDay returns it; the client raises GuildMessageOfTheDay.

### `0x04AC` GuildNameplateChanged

Sets the guild the player shows on their nameplate.

| Opcode | Direction | Verified to |
|---|---|---|
| `0x04AC` | server to client | fields |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `GuildId` | | the fields below | The guild, by id. |
| `GuildId.RealmId` | 14 | unsigned | The realm the id belongs to. |
| `GuildId.Id` | 64 | unsigned | The id within its realm. What it identifies, a character or a residence, depends on the member that holds it. |

GuildTypeLib's IsNameplate is true for that guild alone; the client raises GuildNameplateChange.

### `0x04AE` Server04AE

| Opcode | Direction | Verified to |
|---|---|---|
| `0x04AE` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned |
| `Unknown1` | varies | wide string |
| `Unknown2` | 4 | unsigned |

### `0x04AF` GuildRenamed

Renames a guild.

| Opcode | Direction | Verified to |
|---|---|---|
| `0x04AF` | server to client | fields |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `GuildId` | | the fields below | The guild, by id. |
| `GuildId.RealmId` | 14 | unsigned | The realm the id belongs to. |
| `GuildId.Id` | 64 | unsigned | The id within its realm. What it identifies, a character or a residence, depends on the member that holds it. |
| `Name` | varies | wide string | The guild's new name. |

GuildTypeLib's GetName returns the name; the client raises GuildName.

### `0x04B6` GuildPerkActivated

Activates one of a guild's perks.

| Opcode | Direction | Verified to |
|---|---|---|
| `0x04B6` | server to client | purpose |

| Field | Bits | Encoding |
|---|---|---|
| `GuildId` | | the fields below |
| `GuildId.RealmId` | 14 | unsigned |
| `GuildId.Id` | 64 | unsigned |
| `PerkId` | 14 | unsigned |
| `Unknown2` | 32 | float |

The client files the perk among the active ones and raises GuildPerkActivated.

### `0x04BA` GuildPerkDeactivated

Deactivates one of a guild's perks.

| Opcode | Direction | Verified to |
|---|---|---|
| `0x04BA` | server to client | fields |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `GuildId` | | the fields below | The guild, by id. |
| `GuildId.RealmId` | 14 | unsigned | The realm the id belongs to. |
| `GuildId.Id` | 64 | unsigned | The id within its realm. What it identifies, a character or a residence, depends on the member that holds it. |
| `PerkId` | 14 | unsigned | The perk, by id. |

The client removes the perk from the active ones and raises GuildPerkDeactivated.

### `0x04BD` GuildPerkUnlocked

Unlocks one of a guild's perks.

| Opcode | Direction | Verified to |
|---|---|---|
| `0x04BD` | server to client | fields |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `GuildId` | | the fields below | The guild, by id. |
| `GuildId.RealmId` | 14 | unsigned | The realm the id belongs to. |
| `GuildId.Id` | 64 | unsigned | The id within its realm. What it identifies, a character or a residence, depends on the member that holds it. |
| `PerkId` | 14 | unsigned | The perk, by id. |

The client raises GuildPerkUnlocked.

### `0x04C1` GuildPvpRatingChanged

Updates a guild's PvP record.

| Opcode | Direction | Verified to |
|---|---|---|
| `0x04C1` | server to client | fields |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `GuildId` | | the fields below | The guild, by id. |
| `GuildId.RealmId` | 14 | unsigned | The realm the id belongs to. |
| `GuildId.Id` | 64 | unsigned | The id within its realm. What it identifies, a character or a residence, depends on the member that holds it. |
| `Wins` | 32 | unsigned | The guild's wins. |
| `Losses` | 32 | unsigned | The guild's losses. |
| `Draws` | 32 | unsigned | The guild's draws. |
| `Rating` | 32 | unsigned | The guild's rating. |

GuildTypeLib's GetPvpRatings reports the four values as nWins, nLosses, nDraws and nRating.

### `0x04C3` GuildQueueStateChanged

Sets a guild's queue state.

| Opcode | Direction | Verified to |
|---|---|---|
| `0x04C3` | server to client | fields |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `GuildId` | | the fields below | The guild, by id. |
| `GuildId.RealmId` | 14 | unsigned | The realm the id belongs to. |
| `GuildId.Id` | 64 | unsigned | The id within its realm. What it identifies, a character or a residence, depends on the member that holds it. |
| `State` | 3 | unsigned | The guild's queue state, a GuildQueueState value. |

GuildTypeLib's GetQueueState returns it; on a change the client raises GuildQueueStateChanged with the old and the new state.

### `0x04C5` GuildRanksChanged

Sets a guild's ranks.

| Opcode | Direction | Verified to |
|---|---|---|
| `0x04C5` | server to client | fields |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `GuildId` | | the fields below | The guild, by id. |
| `GuildId.RealmId` | 14 | unsigned | The realm the id belongs to. |
| `GuildId.Id` | 64 | unsigned | The id within its realm. What it identifies, a character or a residence, depends on the member that holds it. |
| `Ranks[0]` | | the fields below | The guild's ten ranks, in rank order. |
| `Ranks[0].Name` | varies | wide string | The rank's name. |
| `Ranks[0].Permissions` | 32 | unsigned | The rank's permissions, a bit each in the order GuildLib.GetPermissions lists them; GetRanks reports bit 0 inverted. |
| `Ranks[0].BankTabPermissions` | 64 | unsigned | The rank's permissions on each bank tab, six bits a tab: whether it sees the tab, may deposit and needs the authenticator, and its withdrawal limit. |
| `Ranks[0].MoneyWithdrawLimit` | 64 | unsigned | How much money the rank may withdraw a day; 0x7FFFFFFFFFFFFFFF is no limit. |
| `Ranks[0].RepairLimit` | 64 | unsigned | How much the rank may spend on repairs a day; 0x7FFFFFFFFFFFFFFF is no limit. |
| `Ranks[1]` | | the fields below | |
| `Ranks[1].Name` | varies | wide string | The rank's name. |
| `Ranks[1].Permissions` | 32 | unsigned | The rank's permissions, a bit each in the order GuildLib.GetPermissions lists them; GetRanks reports bit 0 inverted. |
| `Ranks[1].BankTabPermissions` | 64 | unsigned | The rank's permissions on each bank tab, six bits a tab: whether it sees the tab, may deposit and needs the authenticator, and its withdrawal limit. |
| `Ranks[1].MoneyWithdrawLimit` | 64 | unsigned | How much money the rank may withdraw a day; 0x7FFFFFFFFFFFFFFF is no limit. |
| `Ranks[1].RepairLimit` | 64 | unsigned | How much the rank may spend on repairs a day; 0x7FFFFFFFFFFFFFFF is no limit. |
| `Ranks[2]` | | the fields below | |
| `Ranks[2].Name` | varies | wide string | The rank's name. |
| `Ranks[2].Permissions` | 32 | unsigned | The rank's permissions, a bit each in the order GuildLib.GetPermissions lists them; GetRanks reports bit 0 inverted. |
| `Ranks[2].BankTabPermissions` | 64 | unsigned | The rank's permissions on each bank tab, six bits a tab: whether it sees the tab, may deposit and needs the authenticator, and its withdrawal limit. |
| `Ranks[2].MoneyWithdrawLimit` | 64 | unsigned | How much money the rank may withdraw a day; 0x7FFFFFFFFFFFFFFF is no limit. |
| `Ranks[2].RepairLimit` | 64 | unsigned | How much the rank may spend on repairs a day; 0x7FFFFFFFFFFFFFFF is no limit. |
| `Ranks[3]` | | the fields below | |
| `Ranks[3].Name` | varies | wide string | The rank's name. |
| `Ranks[3].Permissions` | 32 | unsigned | The rank's permissions, a bit each in the order GuildLib.GetPermissions lists them; GetRanks reports bit 0 inverted. |
| `Ranks[3].BankTabPermissions` | 64 | unsigned | The rank's permissions on each bank tab, six bits a tab: whether it sees the tab, may deposit and needs the authenticator, and its withdrawal limit. |
| `Ranks[3].MoneyWithdrawLimit` | 64 | unsigned | How much money the rank may withdraw a day; 0x7FFFFFFFFFFFFFFF is no limit. |
| `Ranks[3].RepairLimit` | 64 | unsigned | How much the rank may spend on repairs a day; 0x7FFFFFFFFFFFFFFF is no limit. |
| `Ranks[4]` | | the fields below | |
| `Ranks[4].Name` | varies | wide string | The rank's name. |
| `Ranks[4].Permissions` | 32 | unsigned | The rank's permissions, a bit each in the order GuildLib.GetPermissions lists them; GetRanks reports bit 0 inverted. |
| `Ranks[4].BankTabPermissions` | 64 | unsigned | The rank's permissions on each bank tab, six bits a tab: whether it sees the tab, may deposit and needs the authenticator, and its withdrawal limit. |
| `Ranks[4].MoneyWithdrawLimit` | 64 | unsigned | How much money the rank may withdraw a day; 0x7FFFFFFFFFFFFFFF is no limit. |
| `Ranks[4].RepairLimit` | 64 | unsigned | How much the rank may spend on repairs a day; 0x7FFFFFFFFFFFFFFF is no limit. |
| `Ranks[5]` | | the fields below | |
| `Ranks[5].Name` | varies | wide string | The rank's name. |
| `Ranks[5].Permissions` | 32 | unsigned | The rank's permissions, a bit each in the order GuildLib.GetPermissions lists them; GetRanks reports bit 0 inverted. |
| `Ranks[5].BankTabPermissions` | 64 | unsigned | The rank's permissions on each bank tab, six bits a tab: whether it sees the tab, may deposit and needs the authenticator, and its withdrawal limit. |
| `Ranks[5].MoneyWithdrawLimit` | 64 | unsigned | How much money the rank may withdraw a day; 0x7FFFFFFFFFFFFFFF is no limit. |
| `Ranks[5].RepairLimit` | 64 | unsigned | How much the rank may spend on repairs a day; 0x7FFFFFFFFFFFFFFF is no limit. |
| `Ranks[6]` | | the fields below | |
| `Ranks[6].Name` | varies | wide string | The rank's name. |
| `Ranks[6].Permissions` | 32 | unsigned | The rank's permissions, a bit each in the order GuildLib.GetPermissions lists them; GetRanks reports bit 0 inverted. |
| `Ranks[6].BankTabPermissions` | 64 | unsigned | The rank's permissions on each bank tab, six bits a tab: whether it sees the tab, may deposit and needs the authenticator, and its withdrawal limit. |
| `Ranks[6].MoneyWithdrawLimit` | 64 | unsigned | How much money the rank may withdraw a day; 0x7FFFFFFFFFFFFFFF is no limit. |
| `Ranks[6].RepairLimit` | 64 | unsigned | How much the rank may spend on repairs a day; 0x7FFFFFFFFFFFFFFF is no limit. |
| `Ranks[7]` | | the fields below | |
| `Ranks[7].Name` | varies | wide string | The rank's name. |
| `Ranks[7].Permissions` | 32 | unsigned | The rank's permissions, a bit each in the order GuildLib.GetPermissions lists them; GetRanks reports bit 0 inverted. |
| `Ranks[7].BankTabPermissions` | 64 | unsigned | The rank's permissions on each bank tab, six bits a tab: whether it sees the tab, may deposit and needs the authenticator, and its withdrawal limit. |
| `Ranks[7].MoneyWithdrawLimit` | 64 | unsigned | How much money the rank may withdraw a day; 0x7FFFFFFFFFFFFFFF is no limit. |
| `Ranks[7].RepairLimit` | 64 | unsigned | How much the rank may spend on repairs a day; 0x7FFFFFFFFFFFFFFF is no limit. |
| `Ranks[8]` | | the fields below | |
| `Ranks[8].Name` | varies | wide string | The rank's name. |
| `Ranks[8].Permissions` | 32 | unsigned | The rank's permissions, a bit each in the order GuildLib.GetPermissions lists them; GetRanks reports bit 0 inverted. |
| `Ranks[8].BankTabPermissions` | 64 | unsigned | The rank's permissions on each bank tab, six bits a tab: whether it sees the tab, may deposit and needs the authenticator, and its withdrawal limit. |
| `Ranks[8].MoneyWithdrawLimit` | 64 | unsigned | How much money the rank may withdraw a day; 0x7FFFFFFFFFFFFFFF is no limit. |
| `Ranks[8].RepairLimit` | 64 | unsigned | How much the rank may spend on repairs a day; 0x7FFFFFFFFFFFFFFF is no limit. |
| `Ranks[9]` | | the fields below | |
| `Ranks[9].Name` | varies | wide string | The rank's name. |
| `Ranks[9].Permissions` | 32 | unsigned | The rank's permissions, a bit each in the order GuildLib.GetPermissions lists them; GetRanks reports bit 0 inverted. |
| `Ranks[9].BankTabPermissions` | 64 | unsigned | The rank's permissions on each bank tab, six bits a tab: whether it sees the tab, may deposit and needs the authenticator, and its withdrawal limit. |
| `Ranks[9].MoneyWithdrawLimit` | 64 | unsigned | How much money the rank may withdraw a day; 0x7FFFFFFFFFFFFFFF is no limit. |
| `Ranks[9].RepairLimit` | 64 | unsigned | How much the rank may spend on repairs a day; 0x7FFFFFFFFFFFFFFF is no limit. |

The client raises GuildRankChange.

### `0x04C9` GuildOperationResult

The result of a guild operation.

| Opcode | Direction | Verified to |
|---|---|---|
| `0x04C9` | server to client | fields |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `GuildId` | | the fields below | The guild, by id. |
| `GuildId.RealmId` | 14 | unsigned | The realm the id belongs to. |
| `GuildId.Id` | 64 | unsigned | The id within its realm. What it identifies, a character or a residence, depends on the member that holds it. |
| `RankIndex` | 32 | unsigned | A rank, from 0; the event passes it plus one as nRank. |
| `TargetName` | varies | wide string | The name the event passes as strTarget. |
| `Result` | 8 | unsigned | The code the event passes as eResult. |

The client raises GuildResult with the guild it holds under `GuildId`, if any, and the three other fields.

### `0x04CA` Server04CA

| Opcode | Direction | Verified to |
|---|---|---|
| `0x04CA` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `GuildId` | | the fields below |
| `GuildId.RealmId` | 14 | unsigned |
| `GuildId.Id` | 64 | unsigned |
| `RankIndex` | 32 | unsigned |
| `TargetName` | varies | wide string |
| `Result` | 8 | unsigned |

### `0x04D0` GuildStandardChanged

Sets a guild's standard.

| Opcode | Direction | Verified to |
|---|---|---|
| `0x04D0` | server to client | fields |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `GuildId` | | the fields below | The guild, by id. |
| `GuildId.RealmId` | 14 | unsigned | The realm the id belongs to. |
| `GuildId.Id` | 64 | unsigned | The id within its realm. What it identifies, a character or a residence, depends on the member that holds it. |
| `Holomark` | | the fields below | The guild's standard, laid out as a holomark. |
| `Holomark.Background` | | the fields below | The background layer. |
| `Holomark.Background.PartId` | 14 | unsigned | The part, a GuildStandardPart table id. |
| `Holomark.Background.Color1` | 14 | unsigned | The part's first color, by id. |
| `Holomark.Background.Color2` | 14 | unsigned | The part's second color, by id. |
| `Holomark.Background.Color3` | 14 | unsigned | The part's third color, by id. |
| `Holomark.Foreground` | | the fields below | The foreground layer. |
| `Holomark.Foreground.PartId` | 14 | unsigned | The part, a GuildStandardPart table id. |
| `Holomark.Foreground.Color1` | 14 | unsigned | The part's first color, by id. |
| `Holomark.Foreground.Color2` | 14 | unsigned | The part's second color, by id. |
| `Holomark.Foreground.Color3` | 14 | unsigned | The part's third color, by id. |
| `Holomark.ScanLines` | | the fields below | The scan lines layer. |
| `Holomark.ScanLines.PartId` | 14 | unsigned | The part, a GuildStandardPart table id. |
| `Holomark.ScanLines.Color1` | 14 | unsigned | The part's first color, by id. |
| `Holomark.ScanLines.Color2` | 14 | unsigned | The part's second color, by id. |
| `Holomark.ScanLines.Color3` | 14 | unsigned | The part's third color, by id. |

GuildTypeLib's GetStandard returns it; the client raises GuildStandard.

### `0x0767` Server0767

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0767` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0 count` | 32 | unsigned |
| `Unknown0` | | array, counted by `Unknown0 count` |
| `Unknown0[].Unknown0` | 64 | unsigned |
| `Unknown0[].Unknown1` | varies | wide string |
| `Unknown0[].Unknown2` | varies | wide string |
| `Unknown0[].Unknown3` | | the fields below |
| `Unknown0[].Unknown3.Unknown0` | 16 | unsigned |
| `Unknown0[].Unknown3.Unknown1` | 16 | unsigned |
| `Unknown0[].Unknown3.Unknown2` | 3 | unsigned |
| `Unknown0[].Unknown4 count` | 32 | unsigned |
| `Unknown0[].Unknown4` | | array, counted by `Unknown0[].Unknown4 count` |
| `Unknown0[].Unknown4[]` | varies | wide string |

### `0x0768` GuildRecruitmentDemandsChanged

Sets what a recruiting guild asks for.

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0768` | server to client | fields |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `GuildId` | | the fields below | The guild, by id. |
| `GuildId.RealmId` | 14 | unsigned | The realm the id belongs to. |
| `GuildId.Id` | 64 | unsigned | The id within its realm. What it identifies, a character or a residence, depends on the member that holds it. |
| `Demands` | | the fields below | What the guild asks for. |
| `Demands.WarriorAssault` | 8 | unsigned | The guild's demand for assault warriors. |
| `Demands.WarriorSupport` | 8 | unsigned | The guild's demand for support warriors. |
| `Demands.EngineerAssault` | 8 | unsigned | The guild's demand for assault engineers. |
| `Demands.EngineerSupport` | 8 | unsigned | The guild's demand for support engineers. |
| `Demands.EsperAssault` | 8 | unsigned | The guild's demand for assault espers. |
| `Demands.EsperSupport` | 8 | unsigned | The guild's demand for support espers. |
| `Demands.MedicAssault` | 8 | unsigned | The guild's demand for assault medics. |
| `Demands.MedicSupport` | 8 | unsigned | The guild's demand for support medics. |
| `Demands.StalkerAssault` | 8 | unsigned | The guild's demand for assault stalkers. |
| `Demands.StalkerSupport` | 8 | unsigned | The guild's demand for support stalkers. |
| `Demands.SpellslingerAssault` | 8 | unsigned | The guild's demand for assault spellslingers. |
| `Demands.SpellslingerSupport` | 8 | unsigned | The guild's demand for support spellslingers. |

The client raises RecruitmentDemands.

### `0x0769` GuildRecruitmentDescriptionChanged

Sets a recruiting guild's description.

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0769` | server to client | fields |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `GuildId` | | the fields below | The guild, by id. |
| `GuildId.RealmId` | 14 | unsigned | The realm the id belongs to. |
| `GuildId.Id` | 64 | unsigned | The id within its realm. What it identifies, a character or a residence, depends on the member that holds it. |
| `Description` | varies | wide string | The guild's recruitment description. |

GuildTypeLib's GetRecruitmentDescription returns it; the client raises RecruitmentDescription.

### `0x076A` Server076A

| Opcode | Direction | Verified to |
|---|---|---|
| `0x076A` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | | the fields below |
| `Unknown0.RealmId` | 14 | unsigned |
| `Unknown0.Id` | 64 | unsigned |
| `Unknown1` | varies | wide string |
| `Unknown2` | 32 | float |
| `Unknown3` | 1 | unsigned |
| `Unknown4` | 32 | unsigned |
| `Unknown5` | | the fields below |
| `Unknown5.WarriorAssault` | 8 | unsigned |
| `Unknown5.WarriorSupport` | 8 | unsigned |
| `Unknown5.EngineerAssault` | 8 | unsigned |
| `Unknown5.EngineerSupport` | 8 | unsigned |
| `Unknown5.EsperAssault` | 8 | unsigned |
| `Unknown5.EsperSupport` | 8 | unsigned |
| `Unknown5.MedicAssault` | 8 | unsigned |
| `Unknown5.MedicSupport` | 8 | unsigned |
| `Unknown5.StalkerAssault` | 8 | unsigned |
| `Unknown5.StalkerSupport` | 8 | unsigned |
| `Unknown5.SpellslingerAssault` | 8 | unsigned |
| `Unknown5.SpellslingerSupport` | 8 | unsigned |

### `0x076B` Server076B

| Opcode | Direction | Verified to |
|---|---|---|
| `0x076B` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0 count` | 32 | unsigned |
| `Unknown0` | | array, counted by `Unknown0 count` |
| `Unknown0[].Unknown0` | 64 | unsigned |
| `Unknown0[].Unknown1` | varies | wide string |
| `Unknown0[].Unknown2` | varies | wide string |
| `Unknown0[].Unknown3` | | the fields below |
| `Unknown0[].Unknown3.Unknown0` | 16 | unsigned |
| `Unknown0[].Unknown3.Unknown1` | 16 | unsigned |
| `Unknown0[].Unknown3.Unknown2` | 3 | unsigned |

### `0x076C` GuildRecruitmentMinLevelChanged

Sets the lowest level a recruiting guild takes.

| Opcode | Direction | Verified to |
|---|---|---|
| `0x076C` | server to client | fields |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `GuildId` | | the fields below | The guild, by id. |
| `GuildId.RealmId` | 14 | unsigned | The realm the id belongs to. |
| `GuildId.Id` | 64 | unsigned | The id within its realm. What it identifies, a character or a residence, depends on the member that holds it. |
| `MinLevel` | 32 | unsigned | The lowest level the guild recruits. |

GuildTypeLib's GetRecruitmentMinLevel returns it; the client raises RecruitmentMinLevel.

### `0x076D` Server076D

| Opcode | Direction | Verified to |
|---|---|---|
| `0x076D` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0 count` | 32 | unsigned |
| `Unknown0` | | array, counted by `Unknown0 count` |
| `Unknown0[].Unknown0` | 64 | unsigned |
| `Unknown0[].Unknown1` | 1 | unsigned |
| `Unknown0[].Unknown2` | 32 | unsigned; counts `Unknown0[].Unknown3`, `Unknown0[].Unknown4` |
| `Unknown0[].Unknown3` | | array, counted by `Unknown0[].Unknown2` |
| `Unknown0[].Unknown3[]` | varies | wide string |
| `Unknown0[].Unknown4` | | array, counted by `Unknown0[].Unknown2` |
| `Unknown0[].Unknown4[]` | 1 | unsigned |

### `0x0951` WarPartyBossTokens

Lists a war party's boss tokens.

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0951` | server to client | fields |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `GuildId` | | the fields below | The war party, by id. |
| `GuildId.RealmId` | 14 | unsigned | The realm the id belongs to. |
| `GuildId.Id` | 64 | unsigned | The id within its realm. What it identifies, a character or a residence, depends on the member that holds it. |
| `Tokens count` | 32 | unsigned | |
| `Tokens` | | array, counted by `Tokens count` | The war party's boss tokens. |
| `Tokens[].ItemId` | 18 | unsigned | The token, by item id. |
| `Tokens[].Count` | 32 | unsigned | How many the war party holds. |

The client replaces the tokens it holds and raises WarPartyBossTokensUpdated.

### `0x0954` WarPartyMatchResults

Reports a war plot match's results for both sides.

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0954` | server to client | fields |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `Sides[0]` | | the fields below | Each side's results. |
| `Sides[0].Rating` | 32 | unsigned | The side's rating. |
| `Sides[0].RepairCost` | 32 | unsigned | What the side's repairs cost. |
| `Sides[0].DestroyedPlugs` | 32 | unsigned | How many of its plugs were destroyed. |
| `Sides[0].WarCoinsEarned` | 32 | unsigned | The war coins it earned. |
| `Sides[1]` | | the fields below | |
| `Sides[1].Rating` | 32 | unsigned | The side's rating. |
| `Sides[1].RepairCost` | 32 | unsigned | What the side's repairs cost. |
| `Sides[1].DestroyedPlugs` | 32 | unsigned | How many of its plugs were destroyed. |
| `Sides[1].WarCoinsEarned` | 32 | unsigned | The war coins it earned. |

The client raises WarPartyMatchResults with each side's rating, repair cost, destroyed plugs and war coins earned.

## Client to server

### `0x010C` GuildSetHolomark

Sets how the player's guild holomark shows: the request GameLib.ShowGuildHolomark sends.

| Opcode | Direction | Verified to |
|---|---|---|
| `0x010C` | client to server | fields |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `HideLeft` | 1 | unsigned | True to hide the left holomark: the call's bVisibleLeft negated. |
| `HideRight` | 1 | unsigned | True to hide the right holomark: the call's bVisibleRight negated. |
| `HideBack` | 1 | unsigned | True to hide the back holomark: the call's bVisibleBack negated. |
| `DisplayNear` | 1 | unsigned | The call's bDisplayNear. |

The shipped add-ons call it as GameLib.ShowGuildHolomark(bVisibleLeft, bVisibleRight, bVisibleBack, bDisplayNear); the client sends it only when the setting changes.

### `0x0471` GuildBankMoveItem

Moves an item within the guild bank: the request GuildTypeLib's EndBankItemTransfer sends when both slots are in the bank.

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0471` | client to server | fields |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `GuildId` | | the fields below | The guild, by id. |
| `GuildId.RealmId` | 14 | unsigned | The realm the id belongs to. |
| `GuildId.Id` | 64 | unsigned | The id within its realm. What it identifies, a character or a residence, depends on the member that holds it. |
| `ItemId` | 64 | unsigned | The item to move, by id. |
| `DestinationItemId` | 64 | unsigned | The item in the destination slot, by id; 0 for an empty slot. |
| `Source` | | the fields below | Where the item is. |
| `Source.Location` | 9 | unsigned | Which inventory holds the item, the public interface's EInventoryLocation: 0 the equipped items, 1 the bags. 300, with a slot of 0xFFFFFFFF, means no location. |
| `Source.Slot` | 32 | unsigned | The slot in that inventory. |
| `Destination` | | the fields below | Where it goes. |
| `Destination.Location` | 9 | unsigned | Which inventory holds the item, the public interface's EInventoryLocation: 0 the equipped items, 1 the bags. 300, with a slot of 0xFFFFFFFF, means no location. |
| `Destination.Slot` | 32 | unsigned | The slot in that inventory. |
| `Quantity` | 32 | unsigned | How many to move. |

GuildTypeLib's BeginBankItemTransfer picks the item and the count.

### `0x0473` GuildBankTransferItem

Moves an item between the guild bank and the player's bags: the request GuildTypeLib's MoveBankItemToInventory and EndBankItemTransfer send.

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0473` | client to server | purpose |

| Field | Bits | Encoding |
|---|---|---|
| `GuildId` | | the fields below |
| `GuildId.RealmId` | 14 | unsigned |
| `GuildId.Id` | 64 | unsigned |
| `BankItemId` | 64 | unsigned |
| `Unknown2` | 64 | unsigned |
| `Unknown3` | 18 | unsigned |
| `Destination` | | the fields below |
| `Destination.Location` | 9 | unsigned |
| `Destination.Slot` | 32 | unsigned |
| `Source` | | the fields below |
| `Source.Location` | 9 | unsigned |
| `Source.Slot` | 32 | unsigned |
| `Unknown6` | 1 | unsigned |
| `Quantity` | 32 | unsigned |

### `0x0477` GuildOpenBankTab

Opens a guild bank tab: the request GuildTypeLib's OpenBankTab sends, among others.

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0477` | client to server | fields |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `GuildId` | | the fields below | The guild, by id. |
| `GuildId.RealmId` | 14 | unsigned | The realm the id belongs to. |
| `GuildId.Id` | 64 | unsigned | The id within its realm. What it identifies, a character or a residence, depends on the member that holds it. |
| `Location` | 9 | unsigned | The tab, as an inventory location: 100 to 109 a guild's tabs, 200 to 209 a war party's. |

The client sends it only for a tab it does not hold already.

### `0x0481` GuildCreate

Creates a guild: the request GuildLib.Create sends, among others.

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0481` | client to server | fields |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `RegistrarUnitId` | 32 | unsigned | The registrar the player is talking to, by unit id; 0 when the player is not at the registrar for this kind of guild. |
| `Type` | 4 | unsigned | The kind of guild, a GuildType value. |
| `Name` | varies | wide string | The guild's name. |
| `MasterRankName` | varies | wide string | The name of the guild master's rank. |
| `CouncilRankName` | varies | wide string | The name of the council's rank. |
| `MemberRankName` | varies | wide string | The name of the members' rank. |
| `Holomark` | | the fields below | The guild's holomark; empty when the sender gives none. |
| `Holomark.Background` | | the fields below | The background layer. |
| `Holomark.Background.PartId` | 14 | unsigned | The part, a GuildStandardPart table id. |
| `Holomark.Background.Color1` | 14 | unsigned | The part's first color, by id. |
| `Holomark.Background.Color2` | 14 | unsigned | The part's second color, by id. |
| `Holomark.Background.Color3` | 14 | unsigned | The part's third color, by id. |
| `Holomark.Foreground` | | the fields below | The foreground layer. |
| `Holomark.Foreground.PartId` | 14 | unsigned | The part, a GuildStandardPart table id. |
| `Holomark.Foreground.Color1` | 14 | unsigned | The part's first color, by id. |
| `Holomark.Foreground.Color2` | 14 | unsigned | The part's second color, by id. |
| `Holomark.Foreground.Color3` | 14 | unsigned | The part's third color, by id. |
| `Holomark.ScanLines` | | the fields below | The scan lines layer. |
| `Holomark.ScanLines.PartId` | 14 | unsigned | The part, a GuildStandardPart table id. |
| `Holomark.ScanLines.Color1` | 14 | unsigned | The part's first color, by id. |
| `Holomark.ScanLines.Color2` | 14 | unsigned | The part's second color, by id. |
| `Holomark.ScanLines.Color3` | 14 | unsigned | The part's third color, by id. |
| `UseAlternateCost` | 1 | unsigned | True to pay the alternate cost: buying a community with service tokens. |

Buying a community sends type 7 with the default rank names and no holomark.

### `0x0490` GuildInviteAnswer

Answers a guild invitation: the request GuildLib.Accept and GuildLib.Decline send.

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0490` | client to server | fields |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `Accepted` | 1 | unsigned | True from GuildLib.Accept, false from GuildLib.Decline. |

### `0x04A6` GuildModifyHolomark

Changes the guild's holomark: the request GuildTypeLib's Modify sends.

| Opcode | Direction | Verified to |
|---|---|---|
| `0x04A6` | client to server | fields |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `GuildId` | | the fields below | The guild, by id. |
| `GuildId.RealmId` | 14 | unsigned | The realm the id belongs to. |
| `GuildId.Id` | 64 | unsigned | The id within its realm. What it identifies, a character or a residence, depends on the member that holds it. |
| `Holomark` | | the fields below | The new holomark. |
| `Holomark.Background` | | the fields below | The background layer. |
| `Holomark.Background.PartId` | 14 | unsigned | The part, a GuildStandardPart table id. |
| `Holomark.Background.Color1` | 14 | unsigned | The part's first color, by id. |
| `Holomark.Background.Color2` | 14 | unsigned | The part's second color, by id. |
| `Holomark.Background.Color3` | 14 | unsigned | The part's third color, by id. |
| `Holomark.Foreground` | | the fields below | The foreground layer. |
| `Holomark.Foreground.PartId` | 14 | unsigned | The part, a GuildStandardPart table id. |
| `Holomark.Foreground.Color1` | 14 | unsigned | The part's first color, by id. |
| `Holomark.Foreground.Color2` | 14 | unsigned | The part's second color, by id. |
| `Holomark.Foreground.Color3` | 14 | unsigned | The part's third color, by id. |
| `Holomark.ScanLines` | | the fields below | The scan lines layer. |
| `Holomark.ScanLines.PartId` | 14 | unsigned | The part, a GuildStandardPart table id. |
| `Holomark.ScanLines.Color1` | 14 | unsigned | The part's first color, by id. |
| `Holomark.ScanLines.Color2` | 14 | unsigned | The part's second color, by id. |
| `Holomark.ScanLines.Color3` | 14 | unsigned | The part's third color, by id. |

### `0x04A8` GuildBankMoneyTransfer

Moves money into or out of the guild bank: the request GuildTypeLib's DepositMoney and WithdrawMoney send.

| Opcode | Direction | Verified to |
|---|---|---|
| `0x04A8` | client to server | fields |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `GuildId` | | the fields below | The guild, by id. |
| `GuildId.RealmId` | 14 | unsigned | The realm the id belongs to. |
| `GuildId.Id` | 64 | unsigned | The id within its realm. What it identifies, a character or a residence, depends on the member that holds it. |
| `Amount` | 64 | signed | The amount: positive withdraws it, negative deposits it. |

### `0x04B1` GuildOperationRequest

Asks for an operation on a guild: the request most GuildLib and GuildTypeLib calls send, each with its own operation.

| Opcode | Direction | Verified to |
|---|---|---|
| `0x04B1` | client to server | fields |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `GuildId` | | the fields below | The guild, by id. |
| `GuildId.RealmId` | 14 | unsigned | The realm the id belongs to. |
| `GuildId.Id` | 64 | unsigned | The id within its realm. What it identifies, a character or a residence, depends on the member that holds it. |
| `Rank` | 32 | unsigned | A rank, from 0: the script call's rank less one, for the rank operations and the bank limits. |
| `Value` | 64 | unsigned | A value whose meaning depends on the operation: a perk's id, a bank limit, the bits of a rank's permissions or of the guild's flags, among others. |
| `Text` | varies | wide string | A member's name for the operations on a member, or a text: a message, a note or a name. |
| `Operation` | 6 | unsigned | The operation, a GuildOperation value. |

Each operation fills the rank, the value and the text it needs and leaves the others 0 or empty.

### `0x04B2` GuildActivatePerk

Activates a guild perk: the request GuildTypeLib's ActivatePerk sends, laid out as `GuildOperationRequest`.

| Opcode | Direction | Verified to |
|---|---|---|
| `0x04B2` | client to server | fields |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `GuildId` | | the fields below | The guild, by id. |
| `GuildId.RealmId` | 14 | unsigned | The realm the id belongs to. |
| `GuildId.Id` | 64 | unsigned | The id within its realm. What it identifies, a character or a residence, depends on the member that holds it. |
| `Rank` | 32 | unsigned | A rank, from 0: the script call's rank less one, for the rank operations and the bank limits. |
| `Value` | 64 | unsigned | A value whose meaning depends on the operation: a perk's id, a bank limit, the bits of a rank's permissions or of the guild's flags, among others. |
| `Text` | varies | wide string | A member's name for the operations on a member, or a text: a message, a note or a name. |
| `Operation` | 6 | unsigned | The operation, a GuildOperation value. |

`Value` is the perk's id and `Operation` is 26; the rank and the text are left empty.

### `0x04B3` GuildRenameBankTab

Renames a guild bank tab: the request GuildTypeLib's RenameBankTab sends, laid out as `GuildOperationRequest`.

| Opcode | Direction | Verified to |
|---|---|---|
| `0x04B3` | client to server | fields |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `GuildId` | | the fields below | The guild, by id. |
| `GuildId.RealmId` | 14 | unsigned | The realm the id belongs to. |
| `GuildId.Id` | 64 | unsigned | The id within its realm. What it identifies, a character or a residence, depends on the member that holds it. |
| `Rank` | 32 | unsigned | A rank, from 0: the script call's rank less one, for the rank operations and the bank limits. |
| `Value` | 64 | unsigned | A value whose meaning depends on the operation: a perk's id, a bank limit, the bits of a rank's permissions or of the guild's flags, among others. |
| `Text` | varies | wide string | A member's name for the operations on a member, or a text: a message, a note or a name. |
| `Operation` | 6 | unsigned | The operation, a GuildOperation value. |

`Value` is the tab's inventory location, `Text` the new name and `Operation` 22; the rank is left empty.

### `0x04CF` GuildSetStandard

Sets the guild's standard: the request GuildTypeLib's SetStandard sends.

| Opcode | Direction | Verified to |
|---|---|---|
| `0x04CF` | client to server | purpose |

| Field | Bits | Encoding |
|---|---|---|
| `GuildId` | | the fields below |
| `GuildId.RealmId` | 14 | unsigned |
| `GuildId.Id` | 64 | unsigned |
| `Holomark` | | the fields below |
| `Holomark.Background` | | the fields below |
| `Holomark.Background.PartId` | 14 | unsigned |
| `Holomark.Background.Color1` | 14 | unsigned |
| `Holomark.Background.Color2` | 14 | unsigned |
| `Holomark.Background.Color3` | 14 | unsigned |
| `Holomark.Foreground` | | the fields below |
| `Holomark.Foreground.PartId` | 14 | unsigned |
| `Holomark.Foreground.Color1` | 14 | unsigned |
| `Holomark.Foreground.Color2` | 14 | unsigned |
| `Holomark.Foreground.Color3` | 14 | unsigned |
| `Holomark.ScanLines` | | the fields below |
| `Holomark.ScanLines.PartId` | 14 | unsigned |
| `Holomark.ScanLines.Color1` | 14 | unsigned |
| `Holomark.ScanLines.Color2` | 14 | unsigned |
| `Holomark.ScanLines.Color3` | 14 | unsigned |

### `0x076E` GuildRecruitmentRequestDetails

Asks for a recruiting guild's details.

| Opcode | Direction | Verified to |
|---|---|---|
| `0x076E` | client to server | purpose |

| Field | Bits | Encoding |
|---|---|---|
| `GuildId` | | the fields below |
| `GuildId.RealmId` | 14 | unsigned |
| `GuildId.Id` | 64 | unsigned |

The client sends it at most once a second.

### `0x076F` GuildRecruitmentSubscribe

Subscribes to guild recruitment, or unsubscribes: the request GuildLib.RecruitmentSubscribe and GuildLib.RecruitmentUnsubscribe send.

| Opcode | Direction | Verified to |
|---|---|---|
| `0x076F` | client to server | fields |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `Subscribed` | 1 | unsigned | True from GuildLib.RecruitmentSubscribe, false from GuildLib.RecruitmentUnsubscribe. |

Subscribing also starts a 120000 ms timer.

### `0x0956` GuildListBossTokens

Asks for a war party's boss tokens: the request GuildTypeLib's ListBossTokens sends.

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0956` | client to server | fields |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `GuildId` | | the fields below | The war party, by id. |
| `GuildId.RealmId` | 14 | unsigned | The realm the id belongs to. |
| `GuildId.Id` | 64 | unsigned | The id within its realm. What it identifies, a character or a residence, depends on the member that holds it. |

The client sends it only for a war party whose tokens it does not hold already.

## Where the code lives

| Piece | Path |
|---|---|
| Message declarations | `Source/NexusTomorrow.Network.World/Message/Model/Guild/` |
| This page's generator | `Tools/NexusTomorrow.ProtocolReference/` |
