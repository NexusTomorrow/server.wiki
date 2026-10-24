![reference, committed](https://img.shields.io/badge/reference-committed-2ea44f) ![verified 2026-10-23](https://img.shields.io/badge/verified-2026--10--23-6e7781) [![dev c9e4f31](https://img.shields.io/badge/dev-c9e4f31-6e7781)](https://github.com/NexusTomorrow/server/commit/c9e4f31)

Every message in the AccountInventory area: its opcode, direction, how far it is verified, and its fields.

> [!NOTE]
> Generated from the message declarations at dev `c9e4f31` by `Tools/NexusTomorrow.ProtocolReference`. Don't edit it by hand: change the declaration's documentation and regenerate.

## Server to client

### `0x0918` CharacterEntitlementChanged

Sets one of the character's entitlements; the client raises CharacterEntitlementUpdate, and prints a chat line when the count rose.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0918` | server to client | fields | | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `EntitlementId` | 14 | unsigned | The entitlement, an Entitlement table id. |
| `Count` | 32 | unsigned | How many of the entitlement the character now holds. |

### `0x0966` AccountCurrencies

Sets the amounts of the account's currencies; the client raises AccountCurrencyChanged.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0966` | server to client | fields | | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `Currencies count` | 32 | unsigned | |
| `Currencies` | | array, counted by `Currencies count` | The currencies, each with the amount the account holds. |
| `Currencies[].CurrencyType` | 5 | unsigned | The currency. In `AccountCurrencies` a server sends only 0 and 4 to 18: the client keeps no currency above 18, and skips types 1 to 3, which it counts itself from the account items it holds. |
| `Currencies[].Amount` | 64 | unsigned | The amount of the currency. `AccountCurrencies` sets the account's amount of it to this value. |

### `0x0968` AccountEntitlements

Sets each listed entitlement; the client raises AccountEntitlementUpdate for each.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0968` | server to client | fields | | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `Entitlements count` | 32 | unsigned | |
| `Entitlements` | | array, counted by `Entitlements count` | The entitlements. |
| `Entitlements[].EntitlementId` | 32 | unsigned | The entitlement, an Entitlement table id. |
| `Entitlements[].Count` | 32 | unsigned | How many of the entitlement the account holds. |

### `0x0969` AccountItemCooldowns

Sets each listed cooldown; the client raises AccountInventoryUpdate.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0969` | server to client | fields | | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `Cooldowns count` | 32 | unsigned | |
| `Cooldowns` | | array, counted by `Cooldowns count` | The cooldowns, one per group. |
| `Cooldowns[].CooldownGroupId` | 32 | unsigned | The cooldown group, by the id an AccountItem row names in its accountItemCooldownGroupId; add-ons see the time left as the cooldown of each account item in the group. |
| `Cooldowns[].RemainingSeconds` | 32 | unsigned | The seconds left on the cooldown, which the client counts from the message's arrival. |

### `0x096A` AccountItemInProgressAdd

Adds an account item to the items in progress. While an item in progress has no currency in its AccountItem row, the client counts a CREDD redemption as in progress.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x096A` | server to client | fields | | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `Unknown0` | 32 | unsigned | The client gives this value no meaning. It discards it. |
| `Item` | | the fields below | The item. |
| `Item.Id` | 64 | unsigned | The item, by its own id: the key `AccountItemTake` sends back, and the one `AccountItemRemove` and `AccountItemInProgressRemove` remove by. The client drops an item whose id it already holds. |
| `Item.AccountItemId` | 32 | unsigned | What the item is, an AccountItem table id. |
| `Item.Unknown2` | 5 | unsigned | The client gives this value no meaning. It discards it. |
| `Item.Unknown3` | 1 | unsigned | The client gives this value no meaning. It discards it. |
| `Item.Unknown4` | | the fields below | The client gives this value no meaning. It discards it. |
| `Item.Unknown4.RealmId` | 14 | unsigned | The realm the id belongs to. |
| `Item.Unknown4.Id` | 64 | unsigned | The id within its realm. What it identifies, a character or a residence, depends on the member that holds it. |

### `0x096B` AccountItemsInProgress

Adds account items to the items in progress, as `AccountItemInProgressAdd` adds one.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x096B` | server to client | fields | | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `Unknown0` | 32 | unsigned | The client gives this value no meaning. It discards it. |
| `Items count` | 32 | unsigned | |
| `Items` | | array, counted by `Items count` | The items. |
| `Items[].Id` | 64 | unsigned | The item, by its own id: the key `AccountItemTake` sends back, and the one `AccountItemRemove` and `AccountItemInProgressRemove` remove by. The client drops an item whose id it already holds. |
| `Items[].AccountItemId` | 32 | unsigned | What the item is, an AccountItem table id. |
| `Items[].Unknown2` | 5 | unsigned | The client gives this value no meaning. It discards it. |
| `Items[].Unknown3` | 1 | unsigned | The client gives this value no meaning. It discards it. |
| `Items[].Unknown4` | | the fields below | The client gives this value no meaning. It discards it. |
| `Items[].Unknown4.RealmId` | 14 | unsigned | The realm the id belongs to. |
| `Items[].Unknown4.Id` | 64 | unsigned | The id within its realm. What it identifies, a character or a residence, depends on the member that holds it. |

### `0x096C` AccountItemInProgressRemove

Removes an account item from the items in progress.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x096C` | server to client | fields | | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `Unknown0` | 32 | unsigned | The client gives this value no meaning. It discards it. |
| `Id` | 64 | unsigned | The item, by `Id`. |

### `0x096D` AccountItems

Adds items to the account's inventory; the client raises AccountInventoryUpdate and AccountItemUpdate.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x096D` | server to client | fields | | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `Items count` | 32 | unsigned | |
| `Items` | | array, counted by `Items count` | The items. |
| `Items[].Id` | 64 | unsigned | The item, by its own id: the key `AccountItemTake` sends back, and the one `AccountItemRemove` and `AccountItemInProgressRemove` remove by. The client drops an item whose id it already holds. |
| `Items[].AccountItemId` | 32 | unsigned | What the item is, an AccountItem table id. |
| `Items[].Unknown2` | 5 | unsigned | The client gives this value no meaning. It discards it. |
| `Items[].Unknown3` | 1 | unsigned | The client gives this value no meaning. It discards it. |
| `Items[].Unknown4` | | the fields below | The client gives this value no meaning. It discards it. |
| `Items[].Unknown4.RealmId` | 14 | unsigned | The realm the id belongs to. |
| `Items[].Unknown4.Id` | 64 | unsigned | The id within its realm. What it identifies, a character or a residence, depends on the member that holds it. |

### `0x096E` DailyLoginStatus

Sets the account's login days, the rewards it has had and the premium lockbox key's state; the client raises DailyLoginUpdate.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x096E` | server to client | purpose | | |

| Field | Bits | Encoding |
|---|---|---|
| `LoginDaysTotal` | 32 | unsigned |
| `Unknown1` | 32 | unsigned |
| `LastRewardedLoginDay` | 32 | unsigned |
| `Unknown3` | 32 | unsigned |
| `NextDayDelayMs` | 32 | unsigned |
| `DaysUntilNextKey` | 32 | float |
| `KeyStatus` | 3 | unsigned |

### `0x096F` OmnibitsBonusEarned

Sets the Omnibits bonus the account has earned this week; the client raises AccountCurrencyChanged.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x096F` | server to client | fields | | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `WeeklyBonusEarned` | 32 | unsigned | The weekly Omnibits bonus earned so far, which GameLib.GetOmnibitsBonusInfo returns as nWeeklyBonusEarned. |

### `0x0970` AccountOperationResponse

Reports the result of an account operation; the client raises AccountOperationResults with both values.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0970` | server to client | fields | | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `Operation` | 32 | unsigned | The operation. |
| `Result` | 32 | unsigned | The result. |

### `0x0971` AccountPrivilegeRestrictionChanged

Restricts one of the account's privileges for a time; the client raises AccountPrivilegeRestrictionUpdate.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0971` | server to client | fields | | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `Privilege` | 3 | unsigned | The privilege restricted. |
| `Days` | 32 | float | How long the restriction lasts, in days, which the client counts from the message's arrival. |

### `0x0973` AccountEntitlementChanged

Sets one of the account's entitlements; the client raises AccountEntitlementUpdate, and prints a chat line when the count rose.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0973` | server to client | fields | | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `EntitlementId` | 32 | unsigned | The entitlement, an Entitlement table id. |
| `Count` | 32 | unsigned | How many of the entitlement the account now holds. |

### `0x0974` AccountItemCooldownChanged

Sets one account item cooldown; the client raises AccountInventoryUpdate.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0974` | server to client | fields | | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `Cooldown` | | the fields below | The cooldown. |
| `Cooldown.CooldownGroupId` | 32 | unsigned | The cooldown group, by the id an AccountItem row names in its accountItemCooldownGroupId; add-ons see the time left as the cooldown of each account item in the group. |
| `Cooldown.RemainingSeconds` | 32 | unsigned | The seconds left on the cooldown, which the client counts from the message's arrival. |

### `0x0975` AccountItemAdd

Adds one item to the account's inventory and marks it new; the client raises AccountInventoryUpdate and AccountItemUpdate.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0975` | server to client | fields | | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `Item` | | the fields below | The item. |
| `Item.Id` | 64 | unsigned | The item, by its own id: the key `AccountItemTake` sends back, and the one `AccountItemRemove` and `AccountItemInProgressRemove` remove by. The client drops an item whose id it already holds. |
| `Item.AccountItemId` | 32 | unsigned | What the item is, an AccountItem table id. |
| `Item.Unknown2` | 5 | unsigned | The client gives this value no meaning. It discards it. |
| `Item.Unknown3` | 1 | unsigned | The client gives this value no meaning. It discards it. |
| `Item.Unknown4` | | the fields below | The client gives this value no meaning. It discards it. |
| `Item.Unknown4.RealmId` | 14 | unsigned | The realm the id belongs to. |
| `Item.Unknown4.Id` | 64 | unsigned | The id within its realm. What it identifies, a character or a residence, depends on the member that holds it. |

### `0x0976` AccountPendingItemAdd

Adds one pending item and marks it new; the client raises AccountPendingItemsUpdate and AccountItemUpdate.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0976` | server to client | purpose | | |

| Field | Bits | Encoding |
|---|---|---|
| `Item` | | the fields below |
| `Item.Id` | 64 | unsigned |
| `Item.AccountItemId` | 32 | unsigned |
| `Item.Unknown2` | 64 | unsigned |
| `Item.GroupName` | varies | wide string |
| `Item.Unknown4` | 32 | unsigned |
| `Item.Unknown5` | | the fields below |
| `Item.Unknown5.RealmId` | 14 | unsigned |
| `Item.Unknown5.Id` | 64 | unsigned |
| `Item.Unknown6` | 64 | unsigned |
| `Item.Unknown7` | 5 | unsigned |
| `Item.GiftReturnTime` | 64 | unsigned |
| `Item.Unknown9` | | the fields below |
| `Item.Unknown9.RealmId` | 14 | unsigned |
| `Item.Unknown9.Id` | 64 | unsigned |

### `0x0977` AccountPendingItemsClear

Clears every pending item, grouped and ungrouped; the client raises no event.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0977` | server to client | fields | | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| (none) | 0 | | |

### `0x0979` AccountPendingItems

Replaces the pending items, grouped and ungrouped, with these; the client raises AccountPendingItemsUpdate and AccountItemUpdate.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0979` | server to client | purpose | | |

| Field | Bits | Encoding |
|---|---|---|
| `Items count` | 32 | unsigned |
| `Items` | | array, counted by `Items count` |
| `Items[].Id` | 64 | unsigned |
| `Items[].AccountItemId` | 32 | unsigned |
| `Items[].Unknown2` | 64 | unsigned |
| `Items[].GroupName` | varies | wide string |
| `Items[].Unknown4` | 32 | unsigned |
| `Items[].Unknown5` | | the fields below |
| `Items[].Unknown5.RealmId` | 14 | unsigned |
| `Items[].Unknown5.Id` | 64 | unsigned |
| `Items[].Unknown6` | 64 | unsigned |
| `Items[].Unknown7` | 5 | unsigned |
| `Items[].GiftReturnTime` | 64 | unsigned |
| `Items[].Unknown9` | | the fields below |
| `Items[].Unknown9.RealmId` | 14 | unsigned |
| `Items[].Unknown9.Id` | 64 | unsigned |

### `0x097C` AccountItemRemove

Removes an item from the account's inventory; the client raises AccountInventoryUpdate and AccountItemUpdate.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x097C` | server to client | fields | | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `Id` | 64 | unsigned | The item, by `Id`. |

### `0x097D` AccountPendingItemGroupRemove

Removes a pending item group.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x097D` | server to client | fields | | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `GroupName` | varies | wide string | The group, by `GroupName`. |
| `Unknown1` | 1 | unsigned | The client gives this value no meaning. It discards it. |

### `0x097E` AccountPendingItemRemove

Removes an ungrouped pending item.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x097E` | server to client | fields | | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `Id` | 64 | unsigned | The item, by `Id`; the client also clears its new mark. |
| `Unknown1` | 1 | unsigned | The client gives this value no meaning. It discards it. |

### `0x097F` AccountPremiumTier

Sets the account's premium tier; when the tier changes, the client raises PremiumTierChanged with it.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x097F` | server to client | fields | | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `Tier` | 5 | unsigned | The premium tier, as a number; PremiumTierChanged carries it as nTier. |

## Client to server

### `0x0233` AccountPendingItemGroupClaim

Asks to claim a pending item group.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0233` | client to server | fields | | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `GroupName` | varies | wide string | The group, by `GroupName`. |

### `0x0265` CreddExchangeBuy

Submits an order to buy CREDD on the CREDD exchange; the client raises CREDDExchangeOrderSubmitted as it sends it.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0265` | client to server | fields | | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `Price` | 64 | unsigned | The price, in credits. |
| `IsInstant` | 1 | unsigned | Set when the player chose the exchange's buy-now; clear when the player posts a buy order. |

### `0x026B` CreddExchangeSell

Submits an order to sell CREDD on the CREDD exchange; the client raises CREDDExchangeOrderSubmitted as it sends it.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x026B` | client to server | fields | | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `Unknown0` | | the fields below | The client gives this value no meaning. It always sends 0. |
| `Unknown0.RealmId` | 14 | unsigned | The realm the id belongs to. |
| `Unknown0.Id` | 64 | unsigned | The id within its realm. What it identifies, a character or a residence, depends on the member that holds it. |
| `Price` | 64 | unsigned | The price, in credits. |
| `IsInstant` | 1 | unsigned | Set when the player chose the exchange's sell-now; clear when the player posts a sell order. |

### `0x03F1` AccountPendingItemGroupGiftToAccount

Asks to give a pending item group to an account friend.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x03F1` | client to server | fields | | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `GroupName` | varies | wide string | The group, by `GroupName`. |
| `RecipientAccountId` | 64 | unsigned | The account friend, by account id. |
| `Unknown2` | 32 | unsigned | The client gives this value no meaning. It always sends 0. |
| `SenderId` | | the fields below | The player's own character, by realm-scoped character id. |
| `SenderId.RealmId` | 14 | unsigned | The realm the id belongs to. |
| `SenderId.Id` | 64 | unsigned | The id within its realm. What it identifies, a character or a residence, depends on the member that holds it. |

### `0x03F2` AccountPendingItemGroupGiftToCharacter

Asks to give a pending item group to a friend's character.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x03F2` | client to server | fields | | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `GroupName` | varies | wide string | The group, by `GroupName`. |
| `RecipientId` | | the fields below | The friend's character, by realm-scoped character id. |
| `RecipientId.RealmId` | 14 | unsigned | The realm the id belongs to. |
| `RecipientId.Id` | 64 | unsigned | The id within its realm. What it identifies, a character or a residence, depends on the member that holds it. |

### `0x0770` CreddRedeem

Asks to redeem a CREDD; the client sends it only while the account holds one.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0770` | client to server | fields | | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| (none) | 0 | | |

### `0x078F` DailyLoginRewardsRequest

Asks for the daily login rewards due; the client sends it only when a reward is due or the lockbox key's status is `Available`.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x078F` | client to server | fields | | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| (none) | 0 | | |

### `0x079E` PremiumLockboxKeyRequest

Asks for the premium lockbox key.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x079E` | client to server | fields | | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| (none) | 0 | | |

### `0x07C6` AccountPendingItemGroupReturn

Asks to return a pending item group.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x07C6` | client to server | fields | | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `GroupName` | varies | wide string | The group, by `GroupName`. |

### `0x0839` AccountItemTake

Asks to take an item from the account's inventory; the client sends only an id it holds.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0839` | client to server | fields | | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `Id` | 64 | unsigned | The item, by `Id`. |

## Where the code lives

| Piece | Path |
|---|---|
| Message declarations | `Source/NexusTomorrow.Network.World/Message/Model/AccountInventory/` |
| This page's generator | `Tools/NexusTomorrow.ProtocolReference/` |
