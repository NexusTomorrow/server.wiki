![reference, committed](https://img.shields.io/badge/reference-committed-2ea44f) ![verified 2026-10-24](https://img.shields.io/badge/verified-2026--10--24-6e7781) [![dev 6f2136a](https://img.shields.io/badge/dev-6f2136a-6e7781)](https://github.com/NexusTomorrow/server/commit/6f2136a)

Every message in the WorldEntry area: its opcode, direction, how far it is verified, and its fields.

> [!NOTE]
> Generated from the message declarations at dev `6f2136a` by `Tools/NexusTomorrow.ProtocolReference`. Don't edit it by hand: change the declaration's documentation and regenerate.

## Server to client

### `0x0061` WorldEntryComplete

Tells the client it has finished entering the world.

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x0061` | to client | fields | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| (none) | 0 | | |

The client completes its world-entry checklist, which the loading screen waits on, and tells its interface the player has entered the world. No other message completes it, so the client needs this one to leave the loading screen. It reads the player's unit without checking it, so it comes after `PlayerUnit`; and it uses the zone id `WorldReady` carries, which the client works out just before sending that, so it follows `WorldReady`.

### `0x0092` LogoutCountdown

Starts the countdown before a logout completes.

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x0092` | to client | purpose | |

| Field | Bits | Encoding |
|---|---|---|
| `Duration` | 32 | unsigned |
| `Unknown1` | 1 | unsigned |
| `SignatureBonuses` | | the fields below |
| `SignatureBonuses.Experience` | 32 | unsigned |
| `SignatureBonuses.ElderPoints` | 32 | unsigned |
| `SignatureBonuses.Currencies[0]` | 64 | unsigned |
| `SignatureBonuses.Currencies[1]` | 64 | unsigned |
| `SignatureBonuses.Currencies[2]` | 64 | unsigned |
| `SignatureBonuses.Currencies[3]` | 64 | unsigned |
| `SignatureBonuses.Currencies[4]` | 64 | unsigned |
| `SignatureBonuses.Currencies[5]` | 64 | unsigned |
| `SignatureBonuses.Currencies[6]` | 64 | unsigned |
| `SignatureBonuses.Currencies[7]` | 64 | unsigned |
| `SignatureBonuses.Currencies[8]` | 64 | unsigned |
| `SignatureBonuses.Currencies[9]` | 64 | unsigned |
| `SignatureBonuses.Currencies[10]` | 64 | unsigned |
| `SignatureBonuses.Currencies[11]` | 64 | unsigned |
| `SignatureBonuses.Currencies[12]` | 64 | unsigned |
| `SignatureBonuses.Currencies[13]` | 64 | unsigned |
| `SignatureBonuses.Currencies[14]` | 64 | unsigned |
| `SignatureBonuses.AccountCurrencies[0]` | 64 | unsigned |
| `SignatureBonuses.AccountCurrencies[1]` | 64 | unsigned |
| `SignatureBonuses.AccountCurrencies[2]` | 64 | unsigned |
| `SignatureBonuses.AccountCurrencies[3]` | 64 | unsigned |
| `SignatureBonuses.AccountCurrencies[4]` | 64 | unsigned |
| `SignatureBonuses.AccountCurrencies[5]` | 64 | unsigned |
| `SignatureBonuses.AccountCurrencies[6]` | 64 | unsigned |
| `SignatureBonuses.AccountCurrencies[7]` | 64 | unsigned |
| `SignatureBonuses.AccountCurrencies[8]` | 64 | unsigned |
| `SignatureBonuses.AccountCurrencies[9]` | 64 | unsigned |
| `SignatureBonuses.AccountCurrencies[10]` | 64 | unsigned |
| `SignatureBonuses.AccountCurrencies[11]` | 64 | unsigned |
| `SignatureBonuses.AccountCurrencies[12]` | 64 | unsigned |
| `SignatureBonuses.AccountCurrencies[13]` | 64 | unsigned |
| `SignatureBonuses.AccountCurrencies[14]` | 64 | unsigned |
| `SignatureBonuses.AccountCurrencies[15]` | 64 | unsigned |
| `SignatureBonuses.AccountCurrencies[16]` | 64 | unsigned |
| `SignatureBonuses.AccountCurrencies[17]` | 64 | unsigned |
| `SignatureBonuses.AccountCurrencies[18]` | 64 | unsigned |

### `0x00F1` WorldSettings

The settings of the world the client is entering.

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x00F1` | to client | purpose | |

| Field | Bits | Encoding |
|---|---|---|
| `Difficulty` | 2 | unsigned |
| `PrimeLevel` | 32 | unsigned |
| `ForcesLevelScaling` | 1 | unsigned |
| `Unknown2Bit1` | 1 | unsigned |
| `Unknown2Bit2` | 1 | unsigned |
| `Unknown2Bit3` | 1 | unsigned |
| `Unknown2Bit4` | 1 | unsigned |
| `Unknown2Bit5` | 1 | unsigned |
| `Unknown2Bit6` | 1 | unsigned |
| `Unknown2Bit7` | 1 | unsigned |
| `MovementInterval` | 32 | unsigned |

Taken in any state, after `EnterWorld`, which clears the difficulty and the readiness this message grants. On arrival the client sends `OptionsSync` and `0x063B`. The client needs it to finish entering the world: it sends `WorldReady` only after it.

### `0x00FE` CharacterFlagsUpdated

The character's settings for the friendship block, ignoring duel requests and the guild holomark's display, as the server keeps them. The client keeps the mask and raises CharacterFlagsUpdated for its add-ons. Its setters for these settings test the mask before they ask the server for a change.

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x00FE` | to client | fields | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `Flags` | 32 | unsigned | The settings, a `CharacterFlag` mask. The client reads no bit that `CharacterFlag` does not name. |

### `0x025E` PlayerState

The player's own state: the amount of each currency, experience, item proficiencies, entitlements and other values the client keeps for the player.

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x025E` | to client | purpose | |

| Field | Bits | Encoding |
|---|---|---|
| `Items count` | 32 | unsigned |
| `Items` | | array, counted by `Items count` |
| `Items[].Item` | | the fields below |
| `Items[].Item.ItemId` | 64 | unsigned |
| `Items[].Item.MakerCharacterId` | 64 | unsigned |
| `Items[].Item.Item2Id` | 18 | unsigned |
| `Items[].Item.Location` | | the fields below |
| `Items[].Item.Location.Location` | 9 | unsigned |
| `Items[].Item.Location.Slot` | 32 | unsigned |
| `Items[].Item.StackCount` | 32 | unsigned |
| `Items[].Item.Charges` | 32 | unsigned |
| `Items[].Item.Unknown6` | 64 | unsigned |
| `Items[].Item.Unknown7Bits0To2` | 3 | unsigned |
| `Items[].Item.Unknown7Bits3To5` | 3 | unsigned |
| `Items[].Item.Unknown7Bit6` | 1 | unsigned |
| `Items[].Item.RuneSlotElements[0]` | 3 | unsigned |
| `Items[].Item.RuneSlotElements[1]` | 3 | unsigned |
| `Items[].Item.RuneSlotElements[2]` | 3 | unsigned |
| `Items[].Item.RuneSlotElements[3]` | 3 | unsigned |
| `Items[].Item.RuneSlotElements[4]` | 3 | unsigned |
| `Items[].Item.RuneSlotElements[5]` | 3 | unsigned |
| `Items[].Item.RuneSlotElements[6]` | 3 | unsigned |
| `Items[].Item.RuneSlotElements[7]` | 3 | unsigned |
| `Items[].Item.Unknown7Bit31` | 1 | unsigned |
| `Items[].Item.CompletedImbuements` | 4 | unsigned |
| `Items[].Item.Unknown8Bits4To13` | 10 | unsigned |
| `Items[].Item.Unknown8Bits14To23` | 10 | unsigned |
| `Items[].Item.Unknown8Bits24To33` | 10 | unsigned |
| `Items[].Item.Unknown8Bits34To63` | 30 | unsigned |
| `Items[].Item.Durability` | 32 | float |
| `Items[].Item.Unknown10` | 32 | unsigned |
| `Items[].Item.Flags` | 8 | unsigned |
| `Items[].Item.ReturnTimeRemainingMs` | 32 | unsigned |
| `Items[].Item.DurationRemainingMs` | 32 | unsigned |
| `Items[].Item.SoulboundTradeTimeRemainingMs` | 32 | unsigned |
| `Items[].Item.ReturnPrices[0]` | | the fields below |
| `Items[].Item.ReturnPrices[0].Unknown0` | 3 | unsigned |
| `Items[].Item.ReturnPrices[0].Amount` | 32 | unsigned |
| `Items[].Item.ReturnPrices[0].Unknown2` | 32 | unsigned |
| `Items[].Item.ReturnPrices[1]` | | the fields below |
| `Items[].Item.ReturnPrices[1].Unknown0` | 3 | unsigned |
| `Items[].Item.ReturnPrices[1].Amount` | 32 | unsigned |
| `Items[].Item.ReturnPrices[1].Unknown2` | 32 | unsigned |
| `Items[].Item.PowerCoreItem2Id` | 18 | unsigned |
| `Items[].Item.Unknown17 count` | 3 | unsigned |
| `Items[].Item.Unknown17` | | array, counted by `Items[].Item.Unknown17 count` |
| `Items[].Item.Unknown17[]` | 32 | unsigned |
| `Items[].Item.RuneItemIds count` | 4 | unsigned |
| `Items[].Item.RuneItemIds` | | array, counted by `Items[].Item.RuneItemIds count` |
| `Items[].Item.RuneItemIds[]` | 32 | unsigned |
| `Items[].Item.SoulboundTradeAllowedTo count` | 6 | unsigned |
| `Items[].Item.SoulboundTradeAllowedTo` | | array, counted by `Items[].Item.SoulboundTradeAllowedTo count` |
| `Items[].Item.SoulboundTradeAllowedTo[].RealmId` | 14 | unsigned |
| `Items[].Item.SoulboundTradeAllowedTo[].Id` | 64 | unsigned |
| `Items[].Item.ItemLevel` | 16 | unsigned |
| `Items[].Item.Quality` | 8 | unsigned |
| `Items[].Item.PrimeTier` | 8 | unsigned |
| `Items[].Reason` | 6 | unsigned |
| `Currencies[0]` | 64 | unsigned |
| `Currencies[1]` | 64 | unsigned |
| `Currencies[2]` | 64 | unsigned |
| `Currencies[3]` | 64 | unsigned |
| `Currencies[4]` | 64 | unsigned |
| `Currencies[5]` | 64 | unsigned |
| `Currencies[6]` | 64 | unsigned |
| `Currencies[7]` | 64 | unsigned |
| `Currencies[8]` | 64 | unsigned |
| `Currencies[9]` | 64 | unsigned |
| `Currencies[10]` | 64 | unsigned |
| `Currencies[11]` | 64 | unsigned |
| `Currencies[12]` | 64 | unsigned |
| `Currencies[13]` | 64 | unsigned |
| `Currencies[14]` | 64 | unsigned |
| `MoneyTradeLimit` | 64 | unsigned |
| `Experience` | 32 | unsigned |
| `RestExperience` | 32 | unsigned |
| `ItemProficiencies` | 32 | unsigned |
| `ElderPoints` | 32 | unsigned |
| `PeriodicElderPoints` | 32 | unsigned |
| `ActiveActionSet` | 3 | unsigned |
| `AugmentationPointBonus` | 16 | signed |
| `Unknown9` | 32 | unsigned |
| `Reputations` | | the fields below |
| `Reputations.Unknown0` | 14 | unsigned |
| `Reputations.Factions count` | 16 | unsigned |
| `Reputations.Factions` | | array, counted by `Reputations.Factions count` |
| `Reputations.Factions[].FactionId` | 14 | unsigned |
| `Reputations.Factions[].Value` | 32 | float |
| `Pets count` | 32 | unsigned |
| `Pets` | | array, counted by `Pets count` |
| `Pets[].UnitId` | 32 | unsigned |
| `Pets[].SummonSpell4Id` | 18 | unsigned |
| `Pets[].Unknown2` | 5 | unsigned |
| `Pets[].Stance` | 5 | unsigned |
| `InputKeySet` | 32 | unsigned |
| `BindPointId` | 16 | unsigned |
| `CostumeIndex` | 32 | unsigned |
| `AttributePoints` | 32 | unsigned |
| `PvpFlagCooldown` | 32 | unsigned |
| `CachedAugments count` | 6 | unsigned |
| `CachedAugments` | | array, counted by `CachedAugments count` |
| `CachedAugments[]` | 16 | unsigned |
| `SupplySatchel[0]` | 16 | unsigned |
| `SupplySatchel[1]` | 16 | unsigned |
| `SupplySatchel[2]` | 16 | unsigned |
| `SupplySatchel[3]` | 16 | unsigned |
| `SupplySatchel[4]` | 16 | unsigned |
| `SupplySatchel[5]` | 16 | unsigned |
| `SupplySatchel[6]` | 16 | unsigned |
| `SupplySatchel[7]` | 16 | unsigned |
| `SupplySatchel[8]` | 16 | unsigned |
| `SupplySatchel[9]` | 16 | unsigned |
| `SupplySatchel[10]` | 16 | unsigned |
| `SupplySatchel[11]` | 16 | unsigned |
| `SupplySatchel[12]` | 16 | unsigned |
| `SupplySatchel[13]` | 16 | unsigned |
| `SupplySatchel[14]` | 16 | unsigned |
| `SupplySatchel[15]` | 16 | unsigned |
| `SupplySatchel[16]` | 16 | unsigned |
| `SupplySatchel[17]` | 16 | unsigned |
| `SupplySatchel[18]` | 16 | unsigned |
| `SupplySatchel[19]` | 16 | unsigned |
| `SupplySatchel[20]` | 16 | unsigned |
| `SupplySatchel[21]` | 16 | unsigned |
| `SupplySatchel[22]` | 16 | unsigned |
| `SupplySatchel[23]` | 16 | unsigned |
| `SupplySatchel[24]` | 16 | unsigned |
| `SupplySatchel[25]` | 16 | unsigned |
| `SupplySatchel[26]` | 16 | unsigned |
| `SupplySatchel[27]` | 16 | unsigned |
| `SupplySatchel[28]` | 16 | unsigned |
| `SupplySatchel[29]` | 16 | unsigned |
| `SupplySatchel[30]` | 16 | unsigned |
| `SupplySatchel[31]` | 16 | unsigned |
| `SupplySatchel[32]` | 16 | unsigned |
| `SupplySatchel[33]` | 16 | unsigned |
| `SupplySatchel[34]` | 16 | unsigned |
| `SupplySatchel[35]` | 16 | unsigned |
| `SupplySatchel[36]` | 16 | unsigned |
| `SupplySatchel[37]` | 16 | unsigned |
| `SupplySatchel[38]` | 16 | unsigned |
| `SupplySatchel[39]` | 16 | unsigned |
| `SupplySatchel[40]` | 16 | unsigned |
| `SupplySatchel[41]` | 16 | unsigned |
| `SupplySatchel[42]` | 16 | unsigned |
| `SupplySatchel[43]` | 16 | unsigned |
| `SupplySatchel[44]` | 16 | unsigned |
| `SupplySatchel[45]` | 16 | unsigned |
| `SupplySatchel[46]` | 16 | unsigned |
| `SupplySatchel[47]` | 16 | unsigned |
| `SupplySatchel[48]` | 16 | unsigned |
| `SupplySatchel[49]` | 16 | unsigned |
| `SupplySatchel[50]` | 16 | unsigned |
| `SupplySatchel[51]` | 16 | unsigned |
| `SupplySatchel[52]` | 16 | unsigned |
| `SupplySatchel[53]` | 16 | unsigned |
| `SupplySatchel[54]` | 16 | unsigned |
| `SupplySatchel[55]` | 16 | unsigned |
| `SupplySatchel[56]` | 16 | unsigned |
| `SupplySatchel[57]` | 16 | unsigned |
| `SupplySatchel[58]` | 16 | unsigned |
| `SupplySatchel[59]` | 16 | unsigned |
| `SupplySatchel[60]` | 16 | unsigned |
| `SupplySatchel[61]` | 16 | unsigned |
| `SupplySatchel[62]` | 16 | unsigned |
| `SupplySatchel[63]` | 16 | unsigned |
| `SupplySatchel[64]` | 16 | unsigned |
| `SupplySatchel[65]` | 16 | unsigned |
| `SupplySatchel[66]` | 16 | unsigned |
| `SupplySatchel[67]` | 16 | unsigned |
| `SupplySatchel[68]` | 16 | unsigned |
| `SupplySatchel[69]` | 16 | unsigned |
| `SupplySatchel[70]` | 16 | unsigned |
| `SupplySatchel[71]` | 16 | unsigned |
| `SupplySatchel[72]` | 16 | unsigned |
| `SupplySatchel[73]` | 16 | unsigned |
| `SupplySatchel[74]` | 16 | unsigned |
| `SupplySatchel[75]` | 16 | unsigned |
| `SupplySatchel[76]` | 16 | unsigned |
| `SupplySatchel[77]` | 16 | unsigned |
| `SupplySatchel[78]` | 16 | unsigned |
| `SupplySatchel[79]` | 16 | unsigned |
| `SupplySatchel[80]` | 16 | unsigned |
| `SupplySatchel[81]` | 16 | unsigned |
| `SupplySatchel[82]` | 16 | unsigned |
| `SupplySatchel[83]` | 16 | unsigned |
| `SupplySatchel[84]` | 16 | unsigned |
| `SupplySatchel[85]` | 16 | unsigned |
| `SupplySatchel[86]` | 16 | unsigned |
| `SupplySatchel[87]` | 16 | unsigned |
| `SupplySatchel[88]` | 16 | unsigned |
| `SupplySatchel[89]` | 16 | unsigned |
| `SupplySatchel[90]` | 16 | unsigned |
| `SupplySatchel[91]` | 16 | unsigned |
| `SupplySatchel[92]` | 16 | unsigned |
| `SupplySatchel[93]` | 16 | unsigned |
| `SupplySatchel[94]` | 16 | unsigned |
| `SupplySatchel[95]` | 16 | unsigned |
| `SupplySatchel[96]` | 16 | unsigned |
| `SupplySatchel[97]` | 16 | unsigned |
| `SupplySatchel[98]` | 16 | unsigned |
| `SupplySatchel[99]` | 16 | unsigned |
| `SupplySatchel[100]` | 16 | unsigned |
| `SupplySatchel[101]` | 16 | unsigned |
| `SupplySatchel[102]` | 16 | unsigned |
| `SupplySatchel[103]` | 16 | unsigned |
| `SupplySatchel[104]` | 16 | unsigned |
| `SupplySatchel[105]` | 16 | unsigned |
| `SupplySatchel[106]` | 16 | unsigned |
| `SupplySatchel[107]` | 16 | unsigned |
| `SupplySatchel[108]` | 16 | unsigned |
| `SupplySatchel[109]` | 16 | unsigned |
| `SupplySatchel[110]` | 16 | unsigned |
| `SupplySatchel[111]` | 16 | unsigned |
| `SupplySatchel[112]` | 16 | unsigned |
| `SupplySatchel[113]` | 16 | unsigned |
| `SupplySatchel[114]` | 16 | unsigned |
| `SupplySatchel[115]` | 16 | unsigned |
| `SupplySatchel[116]` | 16 | unsigned |
| `SupplySatchel[117]` | 16 | unsigned |
| `SupplySatchel[118]` | 16 | unsigned |
| `SupplySatchel[119]` | 16 | unsigned |
| `SupplySatchel[120]` | 16 | unsigned |
| `SupplySatchel[121]` | 16 | unsigned |
| `SupplySatchel[122]` | 16 | unsigned |
| `SupplySatchel[123]` | 16 | unsigned |
| `SupplySatchel[124]` | 16 | unsigned |
| `SupplySatchel[125]` | 16 | unsigned |
| `SupplySatchel[126]` | 16 | unsigned |
| `SupplySatchel[127]` | 16 | unsigned |
| `SupplySatchel[128]` | 16 | unsigned |
| `SupplySatchel[129]` | 16 | unsigned |
| `SupplySatchel[130]` | 16 | unsigned |
| `SupplySatchel[131]` | 16 | unsigned |
| `SupplySatchel[132]` | 16 | unsigned |
| `SupplySatchel[133]` | 16 | unsigned |
| `SupplySatchel[134]` | 16 | unsigned |
| `SupplySatchel[135]` | 16 | unsigned |
| `SupplySatchel[136]` | 16 | unsigned |
| `SupplySatchel[137]` | 16 | unsigned |
| `SupplySatchel[138]` | 16 | unsigned |
| `SupplySatchel[139]` | 16 | unsigned |
| `SupplySatchel[140]` | 16 | unsigned |
| `SupplySatchel[141]` | 16 | unsigned |
| `SupplySatchel[142]` | 16 | unsigned |
| `SupplySatchel[143]` | 16 | unsigned |
| `SupplySatchel[144]` | 16 | unsigned |
| `SupplySatchel[145]` | 16 | unsigned |
| `SupplySatchel[146]` | 16 | unsigned |
| `SupplySatchel[147]` | 16 | unsigned |
| `SupplySatchel[148]` | 16 | unsigned |
| `SupplySatchel[149]` | 16 | unsigned |
| `SupplySatchel[150]` | 16 | unsigned |
| `SupplySatchel[151]` | 16 | unsigned |
| `SupplySatchel[152]` | 16 | unsigned |
| `SupplySatchel[153]` | 16 | unsigned |
| `SupplySatchel[154]` | 16 | unsigned |
| `SupplySatchel[155]` | 16 | unsigned |
| `SupplySatchel[156]` | 16 | unsigned |
| `SupplySatchel[157]` | 16 | unsigned |
| `SupplySatchel[158]` | 16 | unsigned |
| `SupplySatchel[159]` | 16 | unsigned |
| `SupplySatchel[160]` | 16 | unsigned |
| `SupplySatchel[161]` | 16 | unsigned |
| `SupplySatchel[162]` | 16 | unsigned |
| `SupplySatchel[163]` | 16 | unsigned |
| `SupplySatchel[164]` | 16 | unsigned |
| `SupplySatchel[165]` | 16 | unsigned |
| `SupplySatchel[166]` | 16 | unsigned |
| `SupplySatchel[167]` | 16 | unsigned |
| `SupplySatchel[168]` | 16 | unsigned |
| `SupplySatchel[169]` | 16 | unsigned |
| `SupplySatchel[170]` | 16 | unsigned |
| `SupplySatchel[171]` | 16 | unsigned |
| `SupplySatchel[172]` | 16 | unsigned |
| `SupplySatchel[173]` | 16 | unsigned |
| `SupplySatchel[174]` | 16 | unsigned |
| `SupplySatchel[175]` | 16 | unsigned |
| `SupplySatchel[176]` | 16 | unsigned |
| `SupplySatchel[177]` | 16 | unsigned |
| `SupplySatchel[178]` | 16 | unsigned |
| `SupplySatchel[179]` | 16 | unsigned |
| `SupplySatchel[180]` | 16 | unsigned |
| `SupplySatchel[181]` | 16 | unsigned |
| `SupplySatchel[182]` | 16 | unsigned |
| `SupplySatchel[183]` | 16 | unsigned |
| `SupplySatchel[184]` | 16 | unsigned |
| `SupplySatchel[185]` | 16 | unsigned |
| `SupplySatchel[186]` | 16 | unsigned |
| `SupplySatchel[187]` | 16 | unsigned |
| `SupplySatchel[188]` | 16 | unsigned |
| `SupplySatchel[189]` | 16 | unsigned |
| `SupplySatchel[190]` | 16 | unsigned |
| `SupplySatchel[191]` | 16 | unsigned |
| `SupplySatchel[192]` | 16 | unsigned |
| `SupplySatchel[193]` | 16 | unsigned |
| `SupplySatchel[194]` | 16 | unsigned |
| `SupplySatchel[195]` | 16 | unsigned |
| `SupplySatchel[196]` | 16 | unsigned |
| `SupplySatchel[197]` | 16 | unsigned |
| `SupplySatchel[198]` | 16 | unsigned |
| `SupplySatchel[199]` | 16 | unsigned |
| `SupplySatchel[200]` | 16 | unsigned |
| `SupplySatchel[201]` | 16 | unsigned |
| `SupplySatchel[202]` | 16 | unsigned |
| `SupplySatchel[203]` | 16 | unsigned |
| `SupplySatchel[204]` | 16 | unsigned |
| `SupplySatchel[205]` | 16 | unsigned |
| `SupplySatchel[206]` | 16 | unsigned |
| `SupplySatchel[207]` | 16 | unsigned |
| `SupplySatchel[208]` | 16 | unsigned |
| `SupplySatchel[209]` | 16 | unsigned |
| `SupplySatchel[210]` | 16 | unsigned |
| `SupplySatchel[211]` | 16 | unsigned |
| `SupplySatchel[212]` | 16 | unsigned |
| `SupplySatchel[213]` | 16 | unsigned |
| `SupplySatchel[214]` | 16 | unsigned |
| `SupplySatchel[215]` | 16 | unsigned |
| `SupplySatchel[216]` | 16 | unsigned |
| `SupplySatchel[217]` | 16 | unsigned |
| `SupplySatchel[218]` | 16 | unsigned |
| `SupplySatchel[219]` | 16 | unsigned |
| `SupplySatchel[220]` | 16 | unsigned |
| `SupplySatchel[221]` | 16 | unsigned |
| `SupplySatchel[222]` | 16 | unsigned |
| `SupplySatchel[223]` | 16 | unsigned |
| `SupplySatchel[224]` | 16 | unsigned |
| `SupplySatchel[225]` | 16 | unsigned |
| `SupplySatchel[226]` | 16 | unsigned |
| `SupplySatchel[227]` | 16 | unsigned |
| `SupplySatchel[228]` | 16 | unsigned |
| `SupplySatchel[229]` | 16 | unsigned |
| `SupplySatchel[230]` | 16 | unsigned |
| `SupplySatchel[231]` | 16 | unsigned |
| `SupplySatchel[232]` | 16 | unsigned |
| `SupplySatchel[233]` | 16 | unsigned |
| `SupplySatchel[234]` | 16 | unsigned |
| `SupplySatchel[235]` | 16 | unsigned |
| `SupplySatchel[236]` | 16 | unsigned |
| `SupplySatchel[237]` | 16 | unsigned |
| `SupplySatchel[238]` | 16 | unsigned |
| `SupplySatchel[239]` | 16 | unsigned |
| `SupplySatchel[240]` | 16 | unsigned |
| `SupplySatchel[241]` | 16 | unsigned |
| `SupplySatchel[242]` | 16 | unsigned |
| `SupplySatchel[243]` | 16 | unsigned |
| `SupplySatchel[244]` | 16 | unsigned |
| `SupplySatchel[245]` | 16 | unsigned |
| `SupplySatchel[246]` | 16 | unsigned |
| `SupplySatchel[247]` | 16 | unsigned |
| `SupplySatchel[248]` | 16 | unsigned |
| `SupplySatchel[249]` | 16 | unsigned |
| `SupplySatchel[250]` | 16 | unsigned |
| `SupplySatchel[251]` | 16 | unsigned |
| `SupplySatchel[252]` | 16 | unsigned |
| `SupplySatchel[253]` | 16 | unsigned |
| `SupplySatchel[254]` | 16 | unsigned |
| `SupplySatchel[255]` | 16 | unsigned |
| `SupplySatchel[256]` | 16 | unsigned |
| `SupplySatchel[257]` | 16 | unsigned |
| `SupplySatchel[258]` | 16 | unsigned |
| `SupplySatchel[259]` | 16 | unsigned |
| `SupplySatchel[260]` | 16 | unsigned |
| `SupplySatchel[261]` | 16 | unsigned |
| `SupplySatchel[262]` | 16 | unsigned |
| `SupplySatchel[263]` | 16 | unsigned |
| `SupplySatchel[264]` | 16 | unsigned |
| `SupplySatchel[265]` | 16 | unsigned |
| `SupplySatchel[266]` | 16 | unsigned |
| `SupplySatchel[267]` | 16 | unsigned |
| `SupplySatchel[268]` | 16 | unsigned |
| `SupplySatchel[269]` | 16 | unsigned |
| `SupplySatchel[270]` | 16 | unsigned |
| `SupplySatchel[271]` | 16 | unsigned |
| `SupplySatchel[272]` | 16 | unsigned |
| `SupplySatchel[273]` | 16 | unsigned |
| `SupplySatchel[274]` | 16 | unsigned |
| `SupplySatchel[275]` | 16 | unsigned |
| `SupplySatchel[276]` | 16 | unsigned |
| `SupplySatchel[277]` | 16 | unsigned |
| `SupplySatchel[278]` | 16 | unsigned |
| `SupplySatchel[279]` | 16 | unsigned |
| `SupplySatchel[280]` | 16 | unsigned |
| `SupplySatchel[281]` | 16 | unsigned |
| `SupplySatchel[282]` | 16 | unsigned |
| `SupplySatchel[283]` | 16 | unsigned |
| `SupplySatchel[284]` | 16 | unsigned |
| `SupplySatchel[285]` | 16 | unsigned |
| `SupplySatchel[286]` | 16 | unsigned |
| `SupplySatchel[287]` | 16 | unsigned |
| `SupplySatchel[288]` | 16 | unsigned |
| `SupplySatchel[289]` | 16 | unsigned |
| `SupplySatchel[290]` | 16 | unsigned |
| `SupplySatchel[291]` | 16 | unsigned |
| `SupplySatchel[292]` | 16 | unsigned |
| `SupplySatchel[293]` | 16 | unsigned |
| `SupplySatchel[294]` | 16 | unsigned |
| `SupplySatchel[295]` | 16 | unsigned |
| `SupplySatchel[296]` | 16 | unsigned |
| `SupplySatchel[297]` | 16 | unsigned |
| `SupplySatchel[298]` | 16 | unsigned |
| `SupplySatchel[299]` | 16 | unsigned |
| `SupplySatchel[300]` | 16 | unsigned |
| `SupplySatchel[301]` | 16 | unsigned |
| `SupplySatchel[302]` | 16 | unsigned |
| `SupplySatchel[303]` | 16 | unsigned |
| `SupplySatchel[304]` | 16 | unsigned |
| `SupplySatchel[305]` | 16 | unsigned |
| `SupplySatchel[306]` | 16 | unsigned |
| `SupplySatchel[307]` | 16 | unsigned |
| `SupplySatchel[308]` | 16 | unsigned |
| `SupplySatchel[309]` | 16 | unsigned |
| `SupplySatchel[310]` | 16 | unsigned |
| `SupplySatchel[311]` | 16 | unsigned |
| `SupplySatchel[312]` | 16 | unsigned |
| `SupplySatchel[313]` | 16 | unsigned |
| `SupplySatchel[314]` | 16 | unsigned |
| `SupplySatchel[315]` | 16 | unsigned |
| `SupplySatchel[316]` | 16 | unsigned |
| `SupplySatchel[317]` | 16 | unsigned |
| `SupplySatchel[318]` | 16 | unsigned |
| `SupplySatchel[319]` | 16 | unsigned |
| `SupplySatchel[320]` | 16 | unsigned |
| `SupplySatchel[321]` | 16 | unsigned |
| `SupplySatchel[322]` | 16 | unsigned |
| `SupplySatchel[323]` | 16 | unsigned |
| `SupplySatchel[324]` | 16 | unsigned |
| `SupplySatchel[325]` | 16 | unsigned |
| `SupplySatchel[326]` | 16 | unsigned |
| `SupplySatchel[327]` | 16 | unsigned |
| `SupplySatchel[328]` | 16 | unsigned |
| `SupplySatchel[329]` | 16 | unsigned |
| `SupplySatchel[330]` | 16 | unsigned |
| `SupplySatchel[331]` | 16 | unsigned |
| `SupplySatchel[332]` | 16 | unsigned |
| `SupplySatchel[333]` | 16 | unsigned |
| `SupplySatchel[334]` | 16 | unsigned |
| `SupplySatchel[335]` | 16 | unsigned |
| `SupplySatchel[336]` | 16 | unsigned |
| `SupplySatchel[337]` | 16 | unsigned |
| `SupplySatchel[338]` | 16 | unsigned |
| `SupplySatchel[339]` | 16 | unsigned |
| `SupplySatchel[340]` | 16 | unsigned |
| `SupplySatchel[341]` | 16 | unsigned |
| `SupplySatchel[342]` | 16 | unsigned |
| `SupplySatchel[343]` | 16 | unsigned |
| `SupplySatchel[344]` | 16 | unsigned |
| `SupplySatchel[345]` | 16 | unsigned |
| `SupplySatchel[346]` | 16 | unsigned |
| `SupplySatchel[347]` | 16 | unsigned |
| `SupplySatchel[348]` | 16 | unsigned |
| `SupplySatchel[349]` | 16 | unsigned |
| `SupplySatchel[350]` | 16 | unsigned |
| `SupplySatchel[351]` | 16 | unsigned |
| `SupplySatchel[352]` | 16 | unsigned |
| `SupplySatchel[353]` | 16 | unsigned |
| `SupplySatchel[354]` | 16 | unsigned |
| `SupplySatchel[355]` | 16 | unsigned |
| `SupplySatchel[356]` | 16 | unsigned |
| `SupplySatchel[357]` | 16 | unsigned |
| `SupplySatchel[358]` | 16 | unsigned |
| `SupplySatchel[359]` | 16 | unsigned |
| `SupplySatchel[360]` | 16 | unsigned |
| `SupplySatchel[361]` | 16 | unsigned |
| `SupplySatchel[362]` | 16 | unsigned |
| `SupplySatchel[363]` | 16 | unsigned |
| `SupplySatchel[364]` | 16 | unsigned |
| `SupplySatchel[365]` | 16 | unsigned |
| `SupplySatchel[366]` | 16 | unsigned |
| `SupplySatchel[367]` | 16 | unsigned |
| `SupplySatchel[368]` | 16 | unsigned |
| `SupplySatchel[369]` | 16 | unsigned |
| `SupplySatchel[370]` | 16 | unsigned |
| `SupplySatchel[371]` | 16 | unsigned |
| `SupplySatchel[372]` | 16 | unsigned |
| `SupplySatchel[373]` | 16 | unsigned |
| `SupplySatchel[374]` | 16 | unsigned |
| `SupplySatchel[375]` | 16 | unsigned |
| `SupplySatchel[376]` | 16 | unsigned |
| `SupplySatchel[377]` | 16 | unsigned |
| `SupplySatchel[378]` | 16 | unsigned |
| `SupplySatchel[379]` | 16 | unsigned |
| `SupplySatchel[380]` | 16 | unsigned |
| `SupplySatchel[381]` | 16 | unsigned |
| `SupplySatchel[382]` | 16 | unsigned |
| `SupplySatchel[383]` | 16 | unsigned |
| `SupplySatchel[384]` | 16 | unsigned |
| `SupplySatchel[385]` | 16 | unsigned |
| `SupplySatchel[386]` | 16 | unsigned |
| `SupplySatchel[387]` | 16 | unsigned |
| `SupplySatchel[388]` | 16 | unsigned |
| `SupplySatchel[389]` | 16 | unsigned |
| `SupplySatchel[390]` | 16 | unsigned |
| `SupplySatchel[391]` | 16 | unsigned |
| `SupplySatchel[392]` | 16 | unsigned |
| `SupplySatchel[393]` | 16 | unsigned |
| `SupplySatchel[394]` | 16 | unsigned |
| `SupplySatchel[395]` | 16 | unsigned |
| `SupplySatchel[396]` | 16 | unsigned |
| `SupplySatchel[397]` | 16 | unsigned |
| `SupplySatchel[398]` | 16 | unsigned |
| `SupplySatchel[399]` | 16 | unsigned |
| `SupplySatchel[400]` | 16 | unsigned |
| `SupplySatchel[401]` | 16 | unsigned |
| `SupplySatchel[402]` | 16 | unsigned |
| `SupplySatchel[403]` | 16 | unsigned |
| `SupplySatchel[404]` | 16 | unsigned |
| `SupplySatchel[405]` | 16 | unsigned |
| `SupplySatchel[406]` | 16 | unsigned |
| `SupplySatchel[407]` | 16 | unsigned |
| `SupplySatchel[408]` | 16 | unsigned |
| `SupplySatchel[409]` | 16 | unsigned |
| `SupplySatchel[410]` | 16 | unsigned |
| `SupplySatchel[411]` | 16 | unsigned |
| `SupplySatchel[412]` | 16 | unsigned |
| `SupplySatchel[413]` | 16 | unsigned |
| `SupplySatchel[414]` | 16 | unsigned |
| `SupplySatchel[415]` | 16 | unsigned |
| `SupplySatchel[416]` | 16 | unsigned |
| `SupplySatchel[417]` | 16 | unsigned |
| `SupplySatchel[418]` | 16 | unsigned |
| `SupplySatchel[419]` | 16 | unsigned |
| `SupplySatchel[420]` | 16 | unsigned |
| `SupplySatchel[421]` | 16 | unsigned |
| `SupplySatchel[422]` | 16 | unsigned |
| `SupplySatchel[423]` | 16 | unsigned |
| `SupplySatchel[424]` | 16 | unsigned |
| `SupplySatchel[425]` | 16 | unsigned |
| `SupplySatchel[426]` | 16 | unsigned |
| `SupplySatchel[427]` | 16 | unsigned |
| `SupplySatchel[428]` | 16 | unsigned |
| `SupplySatchel[429]` | 16 | unsigned |
| `SupplySatchel[430]` | 16 | unsigned |
| `SupplySatchel[431]` | 16 | unsigned |
| `SupplySatchel[432]` | 16 | unsigned |
| `SupplySatchel[433]` | 16 | unsigned |
| `SupplySatchel[434]` | 16 | unsigned |
| `SupplySatchel[435]` | 16 | unsigned |
| `SupplySatchel[436]` | 16 | unsigned |
| `SupplySatchel[437]` | 16 | unsigned |
| `SupplySatchel[438]` | 16 | unsigned |
| `SupplySatchel[439]` | 16 | unsigned |
| `SupplySatchel[440]` | 16 | unsigned |
| `SupplySatchel[441]` | 16 | unsigned |
| `SupplySatchel[442]` | 16 | unsigned |
| `SupplySatchel[443]` | 16 | unsigned |
| `SupplySatchel[444]` | 16 | unsigned |
| `SupplySatchel[445]` | 16 | unsigned |
| `SupplySatchel[446]` | 16 | unsigned |
| `SupplySatchel[447]` | 16 | unsigned |
| `SupplySatchel[448]` | 16 | unsigned |
| `SupplySatchel[449]` | 16 | unsigned |
| `SupplySatchel[450]` | 16 | unsigned |
| `SupplySatchel[451]` | 16 | unsigned |
| `SupplySatchel[452]` | 16 | unsigned |
| `SupplySatchel[453]` | 16 | unsigned |
| `SupplySatchel[454]` | 16 | unsigned |
| `SupplySatchel[455]` | 16 | unsigned |
| `SupplySatchel[456]` | 16 | unsigned |
| `SupplySatchel[457]` | 16 | unsigned |
| `SupplySatchel[458]` | 16 | unsigned |
| `SupplySatchel[459]` | 16 | unsigned |
| `SupplySatchel[460]` | 16 | unsigned |
| `SupplySatchel[461]` | 16 | unsigned |
| `SupplySatchel[462]` | 16 | unsigned |
| `SupplySatchel[463]` | 16 | unsigned |
| `SupplySatchel[464]` | 16 | unsigned |
| `SupplySatchel[465]` | 16 | unsigned |
| `SupplySatchel[466]` | 16 | unsigned |
| `SupplySatchel[467]` | 16 | unsigned |
| `SupplySatchel[468]` | 16 | unsigned |
| `SupplySatchel[469]` | 16 | unsigned |
| `SupplySatchel[470]` | 16 | unsigned |
| `SupplySatchel[471]` | 16 | unsigned |
| `SupplySatchel[472]` | 16 | unsigned |
| `SupplySatchel[473]` | 16 | unsigned |
| `SupplySatchel[474]` | 16 | unsigned |
| `SupplySatchel[475]` | 16 | unsigned |
| `SupplySatchel[476]` | 16 | unsigned |
| `SupplySatchel[477]` | 16 | unsigned |
| `SupplySatchel[478]` | 16 | unsigned |
| `SupplySatchel[479]` | 16 | unsigned |
| `SupplySatchel[480]` | 16 | unsigned |
| `SupplySatchel[481]` | 16 | unsigned |
| `SupplySatchel[482]` | 16 | unsigned |
| `SupplySatchel[483]` | 16 | unsigned |
| `SupplySatchel[484]` | 16 | unsigned |
| `SupplySatchel[485]` | 16 | unsigned |
| `SupplySatchel[486]` | 16 | unsigned |
| `SupplySatchel[487]` | 16 | unsigned |
| `SupplySatchel[488]` | 16 | unsigned |
| `SupplySatchel[489]` | 16 | unsigned |
| `SupplySatchel[490]` | 16 | unsigned |
| `SupplySatchel[491]` | 16 | unsigned |
| `SupplySatchel[492]` | 16 | unsigned |
| `SupplySatchel[493]` | 16 | unsigned |
| `SupplySatchel[494]` | 16 | unsigned |
| `SupplySatchel[495]` | 16 | unsigned |
| `SupplySatchel[496]` | 16 | unsigned |
| `SupplySatchel[497]` | 16 | unsigned |
| `SupplySatchel[498]` | 16 | unsigned |
| `SupplySatchel[499]` | 16 | unsigned |
| `SupplySatchel[500]` | 16 | unsigned |
| `SupplySatchel[501]` | 16 | unsigned |
| `SupplySatchel[502]` | 16 | unsigned |
| `SupplySatchel[503]` | 16 | unsigned |
| `SupplySatchel[504]` | 16 | unsigned |
| `SupplySatchel[505]` | 16 | unsigned |
| `SupplySatchel[506]` | 16 | unsigned |
| `SupplySatchel[507]` | 16 | unsigned |
| `SupplySatchel[508]` | 16 | unsigned |
| `SupplySatchel[509]` | 16 | unsigned |
| `SupplySatchel[510]` | 16 | unsigned |
| `SupplySatchel[511]` | 16 | unsigned |
| `GearScore` | 32 | float |
| `IsPvpServer` | 1 | unsigned |
| `MatchingPrivileges` | 32 | unsigned |
| `Entitlements count` | 32 | unsigned |
| `Entitlements` | | array, counted by `Entitlements count` |
| `Entitlements[].EntitlementId` | 14 | unsigned |
| `Entitlements[].Count` | 32 | unsigned |

Taken only after `PlayerUnit`; before it the client refuses it and keeps none of it. The client sends nothing in reply, and does not need it to finish entering the world.

### `0x0687` WorldRemovalWarningCleared

Takes down the warning `WorldRemovalWarning` put up. The client stops the warning's countdown and raises PendingWorldRemovalCancel, on which its interface closes the warning.

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x0687` | to client | fields | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| (none) | 0 | | |

The client handles it exactly as it handles `WorldRemovalCancelled`; the two names keep apart what the server means by each.

### `0x0688` WorldRemovalCancelled

Calls off the removal from the world that `WorldRemovalWarning` announced. The client stops the warning's countdown and raises PendingWorldRemovalCancel, on which its interface closes the warning.

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x0688` | to client | fields | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| (none) | 0 | | |

The client handles it exactly as it handles `WorldRemovalWarningCleared`; the two names keep apart what the server means by each.

### `0x0689` WorldRemovalWarning

Warns the player of a coming removal from the world. The client starts a countdown of its own and raises PendingWorldRemovalWarning for its add-ons, whose interface shows the time left; when the countdown ends, the client takes the warning down.

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x0689` | to client | purpose | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 3 | unsigned |

The client removes no one itself: the removal is the server's to make when its own time runs out, and `WorldRemovalCancelled` calls it off.

## Client to server

### `0x00BF` LogoutRequest

Asks to leave the world, or cancels a request still waiting.

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x00BF` | to server | fields | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `Begin` | 1 | unsigned | True asks to leave the world; false cancels a request still counting down. |

The request is the same however the player chose to leave. The client sends `LogoutConfirm` when the countdown from `LogoutCountdown` ends.

### `0x00C0` LogoutConfirm

Confirms the player is leaving the world.

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x00C0` | to server | fields | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| (none) | 0 | | |

The client sends it once while a request is pending: when the countdown from `LogoutCountdown` ends, or at once when the player confirms.

### `0x00F2` WorldReady

Tells the server the client has loaded the world and its player.

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x00F2` | to server | fields | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `ZoneId` | 15 | unsigned | A zone id the client takes from the unit it moves: its zone lookups use it with the world and the player's position, and it reports changes of it in `ZoneChange`. |

Sent once per world by the client's world-entry checklist, once the world is loaded, `PlayerUnit` has named the player and `WorldSettings` has arrived. The client then stays on the loading screen until `WorldEntryComplete`.

## Both ways

### `0x0634` Message0634

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x0634` | both ways | unverified | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned |

## Where the code lives

| Piece | Path |
|---|---|
| Message declarations | `Source/NexusTomorrow.Network.World/Message/Model/WorldEntry/` |
| This page's generator | `Tools/NexusTomorrow.ProtocolReference/` |
