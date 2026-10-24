![reference, committed](https://img.shields.io/badge/reference-committed-2ea44f) ![verified 2026-10-24](https://img.shields.io/badge/verified-2026--10--24-6e7781) [![dev 4fe163d](https://img.shields.io/badge/dev-4fe163d-6e7781)](https://github.com/NexusTomorrow/server/commit/4fe163d)

Every message in the Abilities area: its opcode, direction, how far it is verified, and its fields.

> [!NOTE]
> Generated from the message declarations at dev `4fe163d` by `Tools/NexusTomorrow.ProtocolReference`. Don't edit it by hand: change the declaration's documentation and regenerate.

## Server to client

### `0x007E` Server007E

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x007E` | to client | unverified | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 64 | unsigned |
| `Unknown1 count` | 32 | unsigned |
| `Unknown1` | | array, counted by `Unknown1 count` |
| `Unknown1[].Unknown0` | 14 | unsigned |
| `Unknown1[].Unknown1` | 64 | unsigned |
| `Unknown2` | 32 | unsigned |

### `0x00B2` Server00B2

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x00B2` | to client | unverified | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 1 | unsigned |

### `0x014A` Server014A

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x014A` | to client | unverified | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | | the fields below |
| `Unknown0.Location` | 9 | unsigned |
| `Unknown0.Slot` | 32 | unsigned |

### `0x0152` Server0152

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x0152` | to client | unverified | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 7 | unsigned; counts `Unknown1`, `Unknown2` |
| `Unknown1` | | array, counted by `Unknown0` |
| `Unknown1[]` | 3 | unsigned |
| `Unknown2` | | array, counted by `Unknown0` |
| `Unknown2[]` | 3 | unsigned |

### `0x0169` AbilityPointsChanged

Sets the player's ability points.

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x0169` | to client | fields | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `AbilityPoints` | 32 | unsigned | The ability points the player has. |
| `TotalAbilityPoints` | 32 | unsigned | The most ability points the player can have. |

GameLib.GetTotalAbilityPoints reports `TotalAbilityPoints`, and GameLib.GetAbilityPoints reports `AbilityPoints`, or a working copy while tier changes are pending. AbilityBook.UpdateSpellTier limits a raise to what `AbilityPoints` pays for. The client raises AbilityBookChange.

### `0x0175` Server0175

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x0175` | to client | unverified | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 3 | unsigned |
| `Unknown1` | 32 | unsigned |

### `0x017B` Server017B

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x017B` | to client | unverified | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 18 | unsigned |
| `Unknown1` | 4 | unsigned |
| `Unknown2` | 3 | unsigned |
| `Unknown3` | 1 | unsigned |

### `0x019C` Server019C

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x019C` | to client | unverified | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0 count` | 7 | unsigned |
| `Unknown0` | | array, counted by `Unknown0 count` |
| `Unknown0[]` | 16 | unsigned |

### `0x019D` ActionSetChanged

Sets an action set's slots and flags, with the result of the last `ActionSetChangeRequest`.

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x019D` | to client | fields | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `ActionSetIndex` | 3 | unsigned | Which action set the slots and flags are for, counted from 0; 4 or more refuses the whole message. |
| `Flags` | 2 | unsigned | The action set's flags: bit 0 is `Unlocked`, and the client gives bit 1 (0x02) no meaning, since every reader tests bit 0 only. |
| `Result` | 6 | unsigned | The result of the last action set request, an ActionSetLib.CodeEnumLimitedActionSetResult value: Ok is 1. |
| `Shortcuts count` | 6 | unsigned | |
| `Shortcuts` | | array, counted by `Shortcuts count` | The slots to set, one shortcut each. |
| `Shortcuts[].ShortcutType` | 4 | unsigned | The shortcut's kind. 0 leaves the slot empty, and the client refuses 5, 8 and 9, which empty it too; each other kind looks `ObjectId` up in its own store. With kind 6 and the ability in the book, the slot holds that spell. |
| `Shortcuts[].Unknown1` | 9 | unsigned | The client gives this value no meaning. The shortcut builder reads only `Slot`. |
| `Shortcuts[].Slot` | 32 | unsigned | The action bar slot, 0 to 47. A slot of 48 or more stops the client's handler there: the shortcuts before it have landed, and the flags, result and event do not follow. ActionSetLib.GetCurrentActionSet reports slots 0 to 11, showing a class ability (Spell4 type 5) only in slots 0 to 7 and any other only in 8 to 11. |
| `Shortcuts[].ObjectId` | 32 | unsigned | What the shortcut points at, by kind. For kind 6, a spell the client already holds (the player's, after `AbilityBookChanged`), whose base id ActionSetLib.GetCurrentActionSet reports; other kinds' ids go to their own lookups. |

The client raises ActionSetError for any `Result` but 1.

### `0x01A0` AbilityBookChanged

Sets abilities' tiers in the player's ability book, each for one action set.

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x01A0` | to client | fields | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `Abilities count` | 32 | unsigned | |
| `Abilities` | | array, counted by `Abilities count` | The book's entries, each an ability's tier in one action set. |
| `Abilities[].Spell4BaseId` | 18 | unsigned | The ability, as a Spell4Base id. The client looks up the ability's tier spells by it, and leaves no entry for a base it cannot build. |
| `Abilities[].Tier` | 4 | unsigned | The ability's tier in that action set; 0 leaves it inactive. |
| `Abilities[].ActionSetIndex` | 3 | unsigned | Which action set the tier is for, counted from 0. The client ignores a record whose index is at or above the ability's own count of action sets, which is 1 for some spells. |

The client adds an entry for an ability the book lacks, then raises AbilityBookChange; AbilityBook.GetAbilitiesList lists the abilities the book holds.

### `0x01A1` Server01A1

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x01A1` | to client | unverified | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 16 | unsigned |

### `0x01A3` Server01A3

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x01A3` | to client | unverified | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 3 | unsigned |
| `Unknown1 count` | 7 | unsigned |
| `Unknown1` | | array, counted by `Unknown1 count` |
| `Unknown1[]` | 16 | unsigned |

### `0x0567` Server0567

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x0567` | to client | unverified | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 64 | unsigned |
| `Unknown1` | 8 | unsigned |

### `0x06DF` Server06DF

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x06DF` | to client | unverified | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned; counts `Unknown1`, `Unknown2` |
| `Unknown1` | | array, counted by `Unknown0` |
| `Unknown1[]` | 32 | unsigned |
| `Unknown2` | | array, counted by `Unknown0` |
| `Unknown2[]` | 8 | unsigned |
| `Unknown3` | 32 | unsigned |

## Client to server

### `0x00B1` ActionSetChangeRequest

Asks to change the current action set: the abilities on its bar, the pending tier changes and its AMPs.

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x00B1` | to server | fields | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `Spell4BaseIds count` | 4 | unsigned | |
| `Spell4BaseIds` | | array, counted by `Spell4BaseIds count` | The proposed action set: 12 Spell4Base ids, one per bar slot. The client refuses any other count (result 25), checks slots 0 to 7 for class abilities and the rest for other kinds (result 24), and always sends 12. |
| `Spell4BaseIds[]` | 32 | unsigned | |
| `ActionSetIndex` | 3 | unsigned | The action set the request is for: the current one. |
| `TierChanges count` | 5 | unsigned | |
| `TierChanges` | | array, counted by `TierChanges count` | The pending tier changes, one per ability changed. |
| `TierChanges[].Spell4BaseId` | 18 | unsigned | The ability whose tier changes, as a Spell4Base id. |
| `TierChanges[].Tier` | 8 | unsigned | The tier asked for; the client sends only tiers below 10. |
| `EldanAugmentationIds count` | 7 | unsigned | |
| `EldanAugmentationIds` | | array, counted by `EldanAugmentationIds count` | The current action set's AMPs, then the pending ones, by EldanAugmentation id. |
| `EldanAugmentationIds[]` | 16 | unsigned | |

The client sends it from ActionSetLib.RequestActionSetChanges, after checking the request itself.

### `0x0151` Client0151

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x0151` | to server | unverified | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 3 | unsigned |
| `Unknown1` | 3 | unsigned |
| `Unknown2` | 32 | unsigned |

### `0x016A` Client016A

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x016A` | to server | unverified | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 6 | unsigned |
| `Unknown1` | 4 | unsigned |
| `Unknown2` | 32 | unsigned |
| `Unknown3` | 3 | unsigned |

### `0x016F` Client016F

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x016F` | to server | unverified | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 8 | unsigned |

### `0x0174` Client0174

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x0174` | to server | unverified | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 3 | unsigned |

### `0x017A` Client017A

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x017A` | to server | unverified | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 18 | unsigned |
| `Unknown1` | 1 | unsigned |

### `0x01A2` Client01A2

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x01A2` | to server | unverified | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0 count` | 7 | unsigned |
| `Unknown0` | | array, counted by `Unknown0 count` |
| `Unknown0[]` | 16 | unsigned |

## Where the code lives

| Piece | Path |
|---|---|
| Message declarations | `Source/NexusTomorrow.Network.World/Message/Model/Abilities/` |
| This page's generator | `Tools/NexusTomorrow.ProtocolReference/` |
