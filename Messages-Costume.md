![reference, committed](https://img.shields.io/badge/reference-committed-2ea44f) ![verified 2026-10-24](https://img.shields.io/badge/verified-2026--10--24-6e7781) [![dev 23cf849](https://img.shields.io/badge/dev-23cf849-6e7781)](https://github.com/NexusTomorrow/server/commit/23cf849)

Every message in the Costume area: its opcode, direction, how far it is verified, and its fields.

> [!NOTE]
> Generated from the message declarations at dev `23cf849` by `Tools/NexusTomorrow.ProtocolReference`. Don't edit it by hand: change the declaration's documentation and regenerate.

## Server to client

### `0x00D8` CostumeUpdate

Sets one of the player's costumes.

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x00D8` | to client | fields | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `Costume` | | the fields below | The costume. |
| `Costume.Index` | 32 | unsigned | The costume's index among those of its type: 0 to 11 for the character's, 0 to 4 for a mannequin's. The client drops a costume whose index is out of range for its type. |
| `Costume.VisibleSlots` | 32 | unsigned | Which slots show, bit i for `CostumeItemSlot` i, as Costume:IsSlotVisible reads it. |
| `Costume.Type` | 2 | unsigned | Whether the costume is the character's or a mannequin's. |
| `Costume.ItemIds[0]` | 32 | unsigned | The item in each slot, by Item2 id, indexed by `CostumeItemSlot`. |
| `Costume.ItemIds[1]` | 32 | unsigned | |
| `Costume.ItemIds[2]` | 32 | unsigned | |
| `Costume.ItemIds[3]` | 32 | unsigned | |
| `Costume.ItemIds[4]` | 32 | unsigned | |
| `Costume.ItemIds[5]` | 32 | unsigned | |
| `Costume.ItemIds[6]` | 32 | unsigned | |
| `Costume.Dyes[0]` | 32 | unsigned | Each slot's dyes as one packed word: bit 31 is set when the slot has dyes, and bits 0 to 9, 10 to 19 and 20 to 29 are three ramp indices, which the client maps to DyeColorRamp rows by the table's ramp index. |
| `Costume.Dyes[1]` | 32 | unsigned | |
| `Costume.Dyes[2]` | 32 | unsigned | |
| `Costume.Dyes[3]` | 32 | unsigned | |
| `Costume.Dyes[4]` | 32 | unsigned | |
| `Costume.Dyes[5]` | 32 | unsigned | |
| `Costume.Dyes[6]` | 32 | unsigned | |

The client files it by its type and index and raises no event.

### `0x00D9` CostumeList

Files a list of the player's costumes.

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x00D9` | to client | fields | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `Costumes count` | 32 | unsigned | |
| `Costumes` | | array, counted by `Costumes count` | The costumes. |
| `Costumes[].Index` | 32 | unsigned | The costume's index among those of its type: 0 to 11 for the character's, 0 to 4 for a mannequin's. The client drops a costume whose index is out of range for its type. |
| `Costumes[].VisibleSlots` | 32 | unsigned | Which slots show, bit i for `CostumeItemSlot` i, as Costume:IsSlotVisible reads it. |
| `Costumes[].Type` | 2 | unsigned | Whether the costume is the character's or a mannequin's. |
| `Costumes[].ItemIds[0]` | 32 | unsigned | The item in each slot, by Item2 id, indexed by `CostumeItemSlot`. |
| `Costumes[].ItemIds[1]` | 32 | unsigned | |
| `Costumes[].ItemIds[2]` | 32 | unsigned | |
| `Costumes[].ItemIds[3]` | 32 | unsigned | |
| `Costumes[].ItemIds[4]` | 32 | unsigned | |
| `Costumes[].ItemIds[5]` | 32 | unsigned | |
| `Costumes[].ItemIds[6]` | 32 | unsigned | |
| `Costumes[].Dyes[0]` | 32 | unsigned | Each slot's dyes as one packed word: bit 31 is set when the slot has dyes, and bits 0 to 9, 10 to 19 and 20 to 29 are three ramp indices, which the client maps to DyeColorRamp rows by the table's ramp index. |
| `Costumes[].Dyes[1]` | 32 | unsigned | |
| `Costumes[].Dyes[2]` | 32 | unsigned | |
| `Costumes[].Dyes[3]` | 32 | unsigned | |
| `Costumes[].Dyes[4]` | 32 | unsigned | |
| `Costumes[].Dyes[5]` | 32 | unsigned | |
| `Costumes[].Dyes[6]` | 32 | unsigned | |

The client files each by its type and index and raises no event.

### `0x0145` CharacterRecustomizationResult

Reports the result of a character appearance change: the client raises CharacterRecustomizationResult with `Unknown0`.

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x0145` | to client | purpose | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 3 | unsigned |

### `0x0257` CostumeSaveResponse

Reports a costume save's result: the client raises CostumeSaveResult with the type, the index and the result.

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x0257` | to client | fields | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `Index` | 32 | unsigned | The costume's index. |
| `Type` | 2 | unsigned | Whether the costume is the character's or a mannequin's. |
| `Result` | 4 | unsigned | The result. |

### `0x0258` CostumeItemResultList

Reports one result for several costume items, as `CostumeItemResult` does for one.

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x0258` | to client | fields | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `Result` | 32 | unsigned | The result, for every item. |
| `ItemIds count` | 32 | unsigned | |
| `ItemIds` | | array, counted by `ItemIds count` | The items, by Item2 id. |
| `ItemIds[]` | 32 | unsigned | |

### `0x0259` CostumeItemResult

Reports the result of unlocking or forgetting a costume item.

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x0259` | to client | fields | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `ItemId` | 18 | unsigned | The item, by Item2 id. |
| `Result` | 32 | unsigned | The result. |

`UnlockSuccess` adds the item to its slot's unlocked items and `ForgetItemSuccess` removes it. The client raises CostumeForgetResult for ForgetItemSuccess, ForgetItemFailed, ItemInUse and ItemNotKnown, and CostumeUnlockResult for UnlockSuccess, AlreadyKnown, OutOfSpace, UnknownFailure, FailedPrerequisites and InsufficientCredits.

### `0x025A` CostumeItemList

Sets the player's unlocked costume items.

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x025A` | to client | fields | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `ItemIds count` | 32 | unsigned | |
| `ItemIds` | | array, counted by `ItemIds count` | The unlocked items, by Item2 id. |
| `ItemIds[]` | 32 | unsigned | |

The client files each item under its slot and drops an id it does not know.

## Client to server

### `0x0144` CharacterCustomizationCommit

Commits a change to the character's appearance: the request the CommitCustomizationChanges confirm action sends.

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x0144` | to server | purpose | |

| Field | Bits | Encoding |
|---|---|---|
| `Race` | 5 | unsigned |
| `Sex` | 2 | unsigned |
| `LabelCount` | 32 | unsigned; counts `LabelIds`, `LabelValues` |
| `LabelIds` | | array, counted by `LabelCount` |
| `LabelIds[]` | 32 | unsigned |
| `LabelValues` | | array, counted by `LabelCount` |
| `LabelValues[]` | 32 | unsigned |
| `Unknown5` | 32 | unsigned; counts `Unknown6` |
| `Unknown6` | | array, counted by `Unknown5` |
| `Unknown6[]` | 32 | float |
| `UseServiceTokens` | 1 | unsigned |

The confirm action prices the change and sends it only when the player can pay.

### `0x0255` CostumeSave

Saves changes to a costume: the request the SaveCostumeChanges confirm action and Costume:SaveChanges send.

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x0255` | to server | purpose | |

| Field | Bits | Encoding |
|---|---|---|
| `Index` | 32 | signed |
| `Type` | 2 | unsigned |
| `Unknown2` | 64 | unsigned |
| `Slots[0]` | | the fields below |
| `Slots[0].ItemId` | 18 | unsigned |
| `Slots[0].DyeIds[0]` | 32 | unsigned |
| `Slots[0].DyeIds[1]` | 32 | unsigned |
| `Slots[0].DyeIds[2]` | 32 | unsigned |
| `Slots[1]` | | the fields below |
| `Slots[1].ItemId` | 18 | unsigned |
| `Slots[1].DyeIds[0]` | 32 | unsigned |
| `Slots[1].DyeIds[1]` | 32 | unsigned |
| `Slots[1].DyeIds[2]` | 32 | unsigned |
| `Slots[2]` | | the fields below |
| `Slots[2].ItemId` | 18 | unsigned |
| `Slots[2].DyeIds[0]` | 32 | unsigned |
| `Slots[2].DyeIds[1]` | 32 | unsigned |
| `Slots[2].DyeIds[2]` | 32 | unsigned |
| `Slots[3]` | | the fields below |
| `Slots[3].ItemId` | 18 | unsigned |
| `Slots[3].DyeIds[0]` | 32 | unsigned |
| `Slots[3].DyeIds[1]` | 32 | unsigned |
| `Slots[3].DyeIds[2]` | 32 | unsigned |
| `Slots[4]` | | the fields below |
| `Slots[4].ItemId` | 18 | unsigned |
| `Slots[4].DyeIds[0]` | 32 | unsigned |
| `Slots[4].DyeIds[1]` | 32 | unsigned |
| `Slots[4].DyeIds[2]` | 32 | unsigned |
| `Slots[5]` | | the fields below |
| `Slots[5].ItemId` | 18 | unsigned |
| `Slots[5].DyeIds[0]` | 32 | unsigned |
| `Slots[5].DyeIds[1]` | 32 | unsigned |
| `Slots[5].DyeIds[2]` | 32 | unsigned |
| `Slots[6]` | | the fields below |
| `Slots[6].ItemId` | 18 | unsigned |
| `Slots[6].DyeIds[0]` | 32 | unsigned |
| `Slots[6].DyeIds[1]` | 32 | unsigned |
| `Slots[6].DyeIds[2]` | 32 | unsigned |
| `VisibleSlots` | 32 | unsigned |
| `UseServiceTokens` | 1 | unsigned |

The confirm action prices the change, sends only when the player can pay, and then raises CostumeSaveResult with `Saving`. Costume:SaveChanges sends only a change that costs nothing.

### `0x0256` CostumeIndexSet

Wears one of the character's costumes, or none: the request CostumesLib.SetCostumeIndex sends.

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x0256` | to server | fields | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `Index` | 32 | signed | The costume's index, or -1 to wear none: the call's argument less one. |

The client sends it only when the index changes, is in range and below the number of costumes unlocked, the player is out of combat, and the 15-second cooldown has passed; it then starts the cooldown.

### `0x038B` CostumeItemForget

Forgets an unlocked costume item.

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x038B` | to server | fields | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `ItemId` | 18 | unsigned | The item, by Item2 id. |

The client does not send it for an item it does not know, one not unlocked, or one any of the character's costumes holds.

### `0x090F` CostumeItemUnlock

Unlocks the item at an inventory location as a costume item.

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x090F` | to server | fields | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `Location` | | the fields below | Where the item is. |
| `Location.Location` | 9 | unsigned | Which inventory holds the item, the public interface's EInventoryLocation: 0 the equipped items, 1 the bags. 300, with a slot of 0xFFFFFFFF, means no location. |
| `Location.Slot` | 32 | unsigned | The slot in that inventory. |

The client sends it only for an item of a costume slot's kind that is not already unlocked, and only when the player can pay the price.

## Where the code lives

| Piece | Path |
|---|---|
| Message declarations | `Source/NexusTomorrow.Network.World/Message/Model/Costume/` |
| This page's generator | `Tools/NexusTomorrow.ProtocolReference/` |
