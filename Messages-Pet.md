![reference, committed](https://img.shields.io/badge/reference-committed-2ea44f) ![verified 2026-10-24](https://img.shields.io/badge/verified-2026--10--24-6e7781) [![dev b271d02](https://img.shields.io/badge/dev-b271d02-6e7781)](https://github.com/NexusTomorrow/server/commit/b271d02)

Every message in the Pet area: its opcode, direction, how far it is verified, and its fields.

> [!NOTE]
> Generated from the message declarations at dev `b271d02` by `Tools/NexusTomorrow.ProtocolReference`. Don't edit it by hand: change the declaration's documentation and regenerate.

## Server to client

### `0x0068` PetSpawned

Adds a pet the player has summoned; the client keeps it under its unit and raises PetSpawned with the unit.

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x0068` | to client | purpose | |

| Field | Bits | Encoding |
|---|---|---|
| `Pet` | | the fields below |
| `Pet.UnitId` | 32 | unsigned |
| `Pet.SummonSpell4Id` | 18 | unsigned |
| `Pet.Unknown2` | 5 | unsigned |
| `Pet.Stance` | 5 | unsigned |

### `0x012E` PetCustomizationList

Sets the pet flair the player has unlocked and every pet customization the player has.

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x012E` | to client | fields | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `UnlockedFlair[0]` | 8 | unsigned | The flair the player has unlocked, one bit per unlock index, most significant bit first: index N is bit 0x80 >> (N % 8) of byte N / 8. Each index set unlocks the PetFlair entry that carries it in either of its UnlockBitIndex columns. |
| `UnlockedFlair[1]` | 8 | unsigned | |
| `UnlockedFlair[2]` | 8 | unsigned | |
| `UnlockedFlair[3]` | 8 | unsigned | |
| `UnlockedFlair[4]` | 8 | unsigned | |
| `UnlockedFlair[5]` | 8 | unsigned | |
| `UnlockedFlair[6]` | 8 | unsigned | |
| `UnlockedFlair[7]` | 8 | unsigned | |
| `UnlockedFlair[8]` | 8 | unsigned | |
| `UnlockedFlair[9]` | 8 | unsigned | |
| `UnlockedFlair[10]` | 8 | unsigned | |
| `UnlockedFlair[11]` | 8 | unsigned | |
| `UnlockedFlair[12]` | 8 | unsigned | |
| `UnlockedFlair[13]` | 8 | unsigned | |
| `UnlockedFlair[14]` | 8 | unsigned | |
| `UnlockedFlair[15]` | 8 | unsigned | |
| `UnlockedFlair[16]` | 8 | unsigned | |
| `UnlockedFlair[17]` | 8 | unsigned | |
| `UnlockedFlair[18]` | 8 | unsigned | |
| `UnlockedFlair[19]` | 8 | unsigned | |
| `UnlockedFlair[20]` | 8 | unsigned | |
| `UnlockedFlair[21]` | 8 | unsigned | |
| `UnlockedFlair[22]` | 8 | unsigned | |
| `UnlockedFlair[23]` | 8 | unsigned | |
| `UnlockedFlair[24]` | 8 | unsigned | |
| `UnlockedFlair[25]` | 8 | unsigned | |
| `UnlockedFlair[26]` | 8 | unsigned | |
| `UnlockedFlair[27]` | 8 | unsigned | |
| `UnlockedFlair[28]` | 8 | unsigned | |
| `UnlockedFlair[29]` | 8 | unsigned | |
| `UnlockedFlair[30]` | 8 | unsigned | |
| `UnlockedFlair[31]` | 8 | unsigned | |
| `UnlockedFlair[32]` | 8 | unsigned | |
| `UnlockedFlair[33]` | 8 | unsigned | |
| `UnlockedFlair[34]` | 8 | unsigned | |
| `UnlockedFlair[35]` | 8 | unsigned | |
| `UnlockedFlair[36]` | 8 | unsigned | |
| `UnlockedFlair[37]` | 8 | unsigned | |
| `UnlockedFlair[38]` | 8 | unsigned | |
| `UnlockedFlair[39]` | 8 | unsigned | |
| `UnlockedFlair[40]` | 8 | unsigned | |
| `UnlockedFlair[41]` | 8 | unsigned | |
| `UnlockedFlair[42]` | 8 | unsigned | |
| `UnlockedFlair[43]` | 8 | unsigned | |
| `UnlockedFlair[44]` | 8 | unsigned | |
| `UnlockedFlair[45]` | 8 | unsigned | |
| `UnlockedFlair[46]` | 8 | unsigned | |
| `UnlockedFlair[47]` | 8 | unsigned | |
| `UnlockedFlair[48]` | 8 | unsigned | |
| `UnlockedFlair[49]` | 8 | unsigned | |
| `UnlockedFlair[50]` | 8 | unsigned | |
| `UnlockedFlair[51]` | 8 | unsigned | |
| `UnlockedFlair[52]` | 8 | unsigned | |
| `UnlockedFlair[53]` | 8 | unsigned | |
| `UnlockedFlair[54]` | 8 | unsigned | |
| `UnlockedFlair[55]` | 8 | unsigned | |
| `UnlockedFlair[56]` | 8 | unsigned | |
| `UnlockedFlair[57]` | 8 | unsigned | |
| `UnlockedFlair[58]` | 8 | unsigned | |
| `UnlockedFlair[59]` | 8 | unsigned | |
| `UnlockedFlair[60]` | 8 | unsigned | |
| `UnlockedFlair[61]` | 8 | unsigned | |
| `UnlockedFlair[62]` | 8 | unsigned | |
| `UnlockedFlair[63]` | 8 | unsigned | |
| `Customizations count` | 32 | unsigned | |
| `Customizations` | | array, counted by `Customizations count` | Every pet customization the player has. |
| `Customizations[].PetType` | 2 | unsigned | The kind of pet customized: a scanbot, a ground mount or a hoverboard. |
| `Customizations[].ObjectId` | 32 | unsigned | The customized object, by id, which with `PetType` keys the customization. A scanbot's is its PathScientistScanBotProfile id. |
| `Customizations[].Name` | varies | wide string | The pet's name, which the client shows as the scanbot's name. It keeps the first 31 characters. |
| `Customizations[].PetFlairIds[0]` | 32 | unsigned | The flair in each of the pet's four slots, by PetFlair id, the index being the slot. The client keeps the low 16 bits of each. |
| `Customizations[].PetFlairIds[1]` | 32 | unsigned | |
| `Customizations[].PetFlairIds[2]` | 32 | unsigned | |
| `Customizations[].PetFlairIds[3]` | 32 | unsigned | |

### `0x012F` PetCustomizationUpdated

Adds or replaces one pet customization; the client raises PetCustomizationUpdated with it.

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x012F` | to client | fields | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `Customization` | | the fields below | The customization. The client replaces the one it holds under the same `PetType` and `ObjectId`, or adds it. |
| `Customization.PetType` | 2 | unsigned | The kind of pet customized: a scanbot, a ground mount or a hoverboard. |
| `Customization.ObjectId` | 32 | unsigned | The customized object, by id, which with `PetType` keys the customization. A scanbot's is its PathScientistScanBotProfile id. |
| `Customization.Name` | varies | wide string | The pet's name, which the client shows as the scanbot's name. It keeps the first 31 characters. |
| `Customization.PetFlairIds[0]` | 32 | unsigned | The flair in each of the pet's four slots, by PetFlair id, the index being the slot. The client keeps the low 16 bits of each. |
| `Customization.PetFlairIds[1]` | 32 | unsigned | |
| `Customization.PetFlairIds[2]` | 32 | unsigned | |
| `Customization.PetFlairIds[3]` | 32 | unsigned | |

### `0x01AE` VanityPetLearned

Tells the client the player learned a vanity pet; it shows a chat line naming the pet's spell.

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x01AE` | to client | fields | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `Spell4Id` | 18 | unsigned | The vanity pet's spell, as a Spell4 id the client looks up for the chat line's name. |

### `0x023B` PetFlairCleared

Clears every pet flair the player has unlocked; the client raises PetFlairCleared.

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x023B` | to client | fields | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| (none) | 0 | | |

### `0x068B` PetCustomizationFailed

Reports that a pet customization failed; the client raises PetCustomizationFailed with the result.

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x068B` | to client | purpose | |

| Field | Bits | Encoding |
|---|---|---|
| `Result` | 4 | unsigned |
| `Unknown1` | 2 | unsigned |
| `Unknown2` | 32 | unsigned |
| `Unknown3` | 16 | unsigned |
| `PetFlairId` | 14 | unsigned |

### `0x068D` PetFlairUnlocked

Unlocks one pet flair; the client adds it to the unlocked flair of its type, shows a chat line and raises PetFlairUnlocked.

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x068D` | to client | fields | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `PetFlairId` | 14 | unsigned | The flair, as an id the client looks up in its PetFlair table. |

### `0x068F` PetStanceChanged

Sets the stance of a pet the player has summoned; the client raises PetStanceChanged with the pet's unit.

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x068F` | to client | fields | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `UnitId` | 32 | unsigned | The pet's unit, by `UnitId`. |
| `Stance` | 5 | unsigned | The pet's new stance, as `Stance` holds it. |

### `0x077F` PetDespawned

Removes a pet the player has summoned; the client raises PetDespawned with the pet's unit when it held the pet.

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x077F` | to client | fields | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `UnitId` | 32 | unsigned | The pet's unit, by `UnitId`. |

## Client to server

### `0x068E` PetSetStance

Asks to set the stance of one of the player's pets, or of every pet the player has.

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x068E` | to server | fields | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `UnitId` | 32 | unsigned | The pet, by `UnitId`, or 0 for every pet the player has. |
| `Stance` | 5 | unsigned | The stance asked for, as one stance of the set. |

### `0x07ED` PetCustomize

Asks to put a flair in one of a pet's slots, or to clear the slot. The client sends it only once its own check that the flair may go in the slot passes.

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x07ED` | to server | fields | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `PetType` | 2 | unsigned | The kind of pet, by `PetType`. |
| `ObjectId` | 32 | unsigned | The customized object, by `ObjectId`. |
| `FlairSlotIndex` | 16 | unsigned | The slot, 0 to 3, an index into `PetFlairIds`. |
| `PetFlairId` | 14 | unsigned | The flair to put in the slot, by PetFlair id, or 0 to clear the slot. |

### `0x082F` SummonVanityPet

Asks to summon one of the player's vanity pets. The client sends it only for a vanity pet whose ability the player holds.

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x082F` | to server | fields | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `Spell4BaseId` | 18 | unsigned | The vanity pet, as the Spell4Base id of its spell: the id the collectibles list gives the pet, which the client resolves to the spell's tiers. |

## Where the code lives

| Piece | Path |
|---|---|
| Message declarations | `Source/NexusTomorrow.Network.World/Message/Model/Pet/` |
| This page's generator | `Tools/NexusTomorrow.ProtocolReference/` |
