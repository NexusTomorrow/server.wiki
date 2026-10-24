![reference, committed](https://img.shields.io/badge/reference-committed-2ea44f) ![verified 2026-10-23](https://img.shields.io/badge/verified-2026--10--23-6e7781) [![dev a23c11b](https://img.shields.io/badge/dev-a23c11b-6e7781)](https://github.com/NexusTomorrow/server/commit/a23c11b)

Every message in the Spell area: its opcode, direction, how far it is verified, and its fields.

> [!NOTE]
> Generated from the message declarations at dev `a23c11b` by `Tools/NexusTomorrow.ProtocolReference`. Don't edit it by hand: change the declaration's documentation and regenerate.

**Layout confirmed**: the client takes the message's layout as declared, every member's width and order, whatever rung its meaning has reached.

## Server to client

### `0x00B0` ItemCreatedFloater

Shows a floater that names an item in a fixed sentence.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x00B0` | server to client | fields | | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `ItemId` | 18 | unsigned | The item, an Item2 table id. |

The client raises GenericFloater.

### `0x00DF` DatacubesCleared

Empties the player's datacube library.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x00DF` | server to client | fields | | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| (none) | 0 | | |

The client raises DatacubeUpdated.

### `0x0100` ResurrectionState

Sets the resurrect dialog's options.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0100` | server to client | purpose | | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 1 | unsigned |
| `Options` | 8 | unsigned |

### `0x0101` ForceResurrect

Tells the client of a forced resurrection.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0101` | server to client | fields | | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| (none) | 0 | | |

The client raises ForceResurrect.

### `0x015B` CasterResurrectRequest

Offers the dead player a resurrection from a caster.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x015B` | server to client | fields | | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `CasterUnitId` | 32 | unsigned | The caster, by unit id. |
| `Unknown1` | 18 | unsigned | The client gives this value no meaning. |
| `Unknown2` | 32 | unsigned | The client gives this value no meaning. |
| `Unknown3` | 32 | float | The client gives this value no meaning. |
| `Unknown4` | 32 | float | The client gives this value no meaning. |
| `Unknown5.X` | 32 | float | The client gives this value no meaning. |
| `Unknown5.Y` | 32 | float | |
| `Unknown5.Z` | 32 | float | |
| `Unknown6` | 1 | unsigned | The client gives this value no meaning. |

The client marks the offer in the player's death state and raises CasterResurrectedPlayer with the caster's name.

### `0x0160` ScriptResurrect

Tells the client of a scripted resurrection.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0160` | server to client | fields | | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| (none) | 0 | | |

The client raises ScriptResurrect.

### `0x016B` ActionBarShortcutsSet

Fills an action bar's shortcuts.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x016B` | server to client | purpose | | |

| Field | Bits | Encoding |
|---|---|---|
| `Bar` | 4 | unsigned |
| `Unknown1` | 32 | unsigned |
| `Count` | 4 | unsigned; counts `ObjectIds`, `ShortcutTypes` |
| `ObjectIds` | | array, counted by `Count` |
| `ObjectIds[]` | 32 | unsigned |
| `ShortcutTypes` | | array, counted by `Count` |
| `ShortcutTypes[]` | 32 | unsigned |

The client marks the bar visible when any slot is set, and raises ShowActionBarShortcut.

### `0x016C` ActionBarShortcutSetShow

Shows an action bar's shortcut set.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x016C` | server to client | purpose | | |

| Field | Bits | Encoding |
|---|---|---|
| `Bar` | 4 | unsigned |
| `ShortcutSetId` | 14 | unsigned |
| `Unknown2` | 32 | unsigned |

The client fills the bar from the set's twelve slots and raises ShowActionBarShortcut.

### `0x019F` StanceChanged

Sets the player's stance, the index of the class's innate ability.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x019F` | server to client | fields | | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `Stance` | 2 | unsigned | The innate ability's index. |

The client raises StanceChanged.

### `0x01AB` ResurrectDialogUpdate

Updates the resurrect dialog's options.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x01AB` | server to client | fields | | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `Options` | 8 | unsigned | The ways the player may resurrect. |
| `HasCasterRezRequest` | 1 | unsigned | True when a caster has offered the player a resurrection. |

The client raises UpdateResurrectDialog while the player is dead.

### `0x01B3` ResurrectDialogShow

Sets the player's death state and shows the resurrect dialog.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x01B3` | server to client | fields | | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `UnitId` | 32 | unsigned | The unit the client controls while the player is dead, by unit id. |
| `RezCost` | 32 | unsigned | What a resurrection costs, in money. |
| `DeathPenalty` | 32 | unsigned | The time left on the death penalty, in milliseconds. |
| `IsDead` | 1 | unsigned | True when the player is dead. |
| `Options` | 8 | unsigned | The ways the player may resurrect. |
| `HasCasterRezRequest` | 1 | unsigned | True when a caster has offered the player a resurrection. |
| `WakeHereCooldown` | 32 | unsigned | The time until the player may wake here, in milliseconds. |
| `ForceRezTimer` | 32 | unsigned | The time until the player is released automatically, in milliseconds. |

While the player is dead the client controls the unit given; alive, control returns to the player. Then it raises ShowResurrectDialog.

### `0x0237` InteractionClosed

Ends the player's interaction with a unit.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0237` | server to client | fields | | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `UnitId` | 32 | unsigned | The unit, by unit id. |

The client ends the interaction only when it is with that unit, as UnitInteract began it.

### `0x0247` CombatLog

Reports one combat event to the combat log and the floaters.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0247` | server to client | purpose | | |

| Field | Bits | Encoding |
|---|---|---|
| `Type` | 6 | unsigned; selects `Payload` |
| `Payload` | | union, selected by `Type` |
| `Payload(0)` | | when `Type` is 0 |
| `Payload(0).Amount` | 32 | unsigned |
| `Payload(0).Action` | | the fields below |
| `Payload(0).Action.CasterId` | 32 | unsigned |
| `Payload(0).Action.TargetId` | 32 | unsigned |
| `Payload(0).Action.SpellId` | 18 | unsigned |
| `Payload(0).Action.CombatResult` | 4 | unsigned |
| `Payload(1)` | | when `Type` is 1 |
| `Payload(1).State` | 5 | unsigned |
| `Payload(1).Removed` | 1 | unsigned |
| `Payload(1).InterruptArmorHit` | 32 | unsigned |
| `Payload(1).Result` | 4 | unsigned |
| `Payload(1).TriggerCapCategory` | 14 | unsigned |
| `Payload(1).Action` | | the fields below |
| `Payload(1).Action.CasterId` | 32 | unsigned |
| `Payload(1).Action.TargetId` | 32 | unsigned |
| `Payload(1).Action.SpellId` | 18 | unsigned |
| `Payload(1).Action.CombatResult` | 4 | unsigned |
| `Payload(2)` | | when `Type` is 2 |
| `Payload(2).CasterId` | 32 | unsigned |
| `Payload(2).State` | 5 | unsigned |
| `Payload(3)` | | when `Type` is 3 |
| `Payload(3).DamageAmount` | 32 | unsigned |
| `Payload(3).Unknown1` | 32 | unsigned |
| `Payload(3).Shield` | 32 | unsigned |
| `Payload(3).Absorption` | 32 | unsigned |
| `Payload(3).Overkill` | 32 | unsigned |
| `Payload(3).GlanceAmount` | 32 | unsigned |
| `Payload(3).TargetVulnerable` | 1 | unsigned |
| `Payload(3).TargetKilled` | 1 | unsigned |
| `Payload(3).Periodic` | 1 | unsigned |
| `Payload(3).DamageType` | 3 | unsigned |
| `Payload(3).EffectType` | 8 | unsigned |
| `Payload(3).Action` | | the fields below |
| `Payload(3).Action.CasterId` | 32 | unsigned |
| `Payload(3).Action.TargetId` | 32 | unsigned |
| `Payload(3).Action.SpellId` | 18 | unsigned |
| `Payload(3).Action.CombatResult` | 4 | unsigned |
| `Payload(4)` | | when `Type` is 4 |
| `Payload(4).DamageAmount` | 32 | unsigned |
| `Payload(4).Unknown1` | 32 | unsigned |
| `Payload(4).Shield` | 32 | unsigned |
| `Payload(4).Absorption` | 32 | unsigned |
| `Payload(4).Overkill` | 32 | unsigned |
| `Payload(4).GlanceAmount` | 32 | unsigned |
| `Payload(4).TargetVulnerable` | 1 | unsigned |
| `Payload(4).TargetKilled` | 1 | unsigned |
| `Payload(4).Periodic` | 1 | unsigned |
| `Payload(4).DamageType` | 3 | unsigned |
| `Payload(4).EffectType` | 8 | unsigned |
| `Payload(4).Action` | | the fields below |
| `Payload(4).Action.CasterId` | 32 | unsigned |
| `Payload(4).Action.TargetId` | 32 | unsigned |
| `Payload(4).Action.SpellId` | 18 | unsigned |
| `Payload(4).Action.CombatResult` | 4 | unsigned |
| `Payload(5)` | | when `Type` is 5 |
| `Payload(5).DamageAmount` | 32 | unsigned |
| `Payload(5).Unknown1` | 32 | unsigned |
| `Payload(5).Shield` | 32 | unsigned |
| `Payload(5).Absorption` | 32 | unsigned |
| `Payload(5).Unknown4` | 32 | unsigned |
| `Payload(5).GlanceAmount` | 32 | unsigned |
| `Payload(5).TargetKilled` | 1 | unsigned |
| `Payload(5).Unknown7` | 1 | unsigned |
| `Payload(5).DamageType` | 3 | unsigned |
| `Payload(5).Unknown9` | 8 | unsigned |
| `Payload(5).Action` | | the fields below |
| `Payload(5).Action.CasterId` | 32 | unsigned |
| `Payload(5).Action.TargetId` | 32 | unsigned |
| `Payload(5).Action.SpellId` | 18 | unsigned |
| `Payload(5).Action.CombatResult` | 4 | unsigned |
| `Payload(6)` | | when `Type` is 6 |
| `Payload(6).DamageAmount` | 32 | unsigned |
| `Payload(6).Unknown1` | 32 | unsigned |
| `Payload(6).Shield` | 32 | unsigned |
| `Payload(6).Absorption` | 32 | unsigned |
| `Payload(6).Overkill` | 32 | unsigned |
| `Payload(6).GlanceAmount` | 32 | unsigned |
| `Payload(6).TargetVulnerable` | 1 | unsigned |
| `Payload(6).TargetKilled` | 1 | unsigned |
| `Payload(6).Periodic` | 1 | unsigned |
| `Payload(6).DamageType` | 3 | unsigned |
| `Payload(6).EffectType` | 8 | unsigned |
| `Payload(6).Action` | | the fields below |
| `Payload(6).Action.CasterId` | 32 | unsigned |
| `Payload(6).Action.TargetId` | 32 | unsigned |
| `Payload(6).Action.SpellId` | 18 | unsigned |
| `Payload(6).Action.CombatResult` | 4 | unsigned |
| `Payload(7)` | | when `Type` is 7 |
| `Payload(7).DamageAmount` | 32 | unsigned |
| `Payload(7).Unknown1` | 32 | unsigned |
| `Payload(7).Shield` | 32 | unsigned |
| `Payload(7).Absorption` | 32 | unsigned |
| `Payload(7).Overkill` | 32 | unsigned |
| `Payload(7).GlanceAmount` | 32 | unsigned |
| `Payload(7).TargetVulnerable` | 1 | unsigned |
| `Payload(7).TargetKilled` | 1 | unsigned |
| `Payload(7).Periodic` | 1 | unsigned |
| `Payload(7).DamageType` | 3 | unsigned |
| `Payload(7).EffectType` | 8 | unsigned |
| `Payload(7).Action` | | the fields below |
| `Payload(7).Action.CasterId` | 32 | unsigned |
| `Payload(7).Action.TargetId` | 32 | unsigned |
| `Payload(7).Action.SpellId` | 18 | unsigned |
| `Payload(7).Action.CombatResult` | 4 | unsigned |
| `Payload(8)` | | when `Type` is 8 |
| `Payload(8).CasterId` | 32 | unsigned |
| `Payload(8).DamageAmount` | 32 | unsigned |
| `Payload(9)` | | when `Type` is 9 |
| `Payload(9).CasterId` | 32 | unsigned |
| `Payload(9).HealthStolen` | 32 | unsigned |
| `Payload(9).Absorption` | 32 | unsigned |
| `Payload(10)` | | when `Type` is 10 |
| `Payload(10).Action` | | the fields below |
| `Payload(10).Action.CasterId` | 32 | unsigned |
| `Payload(10).Action.TargetId` | 32 | unsigned |
| `Payload(10).Action.SpellId` | 18 | unsigned |
| `Payload(10).Action.CombatResult` | 4 | unsigned |
| `Payload(11)` | | when `Type` is 11 |
| `Payload(11).RemovesSingleInstance` | 1 | unsigned |
| `Payload(11).InstancesRemoved` | 32 | unsigned |
| `Payload(11).RemovedSpellId` | 18 | unsigned |
| `Payload(11).Action` | | the fields below |
| `Payload(11).Action.CasterId` | 32 | unsigned |
| `Payload(11).Action.TargetId` | 32 | unsigned |
| `Payload(11).Action.SpellId` | 18 | unsigned |
| `Payload(11).Action.CombatResult` | 4 | unsigned |
| `Payload(12)` | | when `Type` is 12 |
| `Payload(12).HealAmount` | 32 | unsigned |
| `Payload(12).Overheal` | 32 | unsigned |
| `Payload(12).Absorption` | 32 | unsigned |
| `Payload(12).EffectType` | 8 | unsigned |
| `Payload(12).Action` | | the fields below |
| `Payload(12).Action.CasterId` | 32 | unsigned |
| `Payload(12).Action.TargetId` | 32 | unsigned |
| `Payload(12).Action.SpellId` | 18 | unsigned |
| `Payload(12).Action.CombatResult` | 4 | unsigned |
| `Payload(13)` | | when `Type` is 13 |
| `Payload(13).HealAmount` | 32 | unsigned |
| `Payload(13).Overheal` | 32 | unsigned |
| `Payload(13).Absorption` | 32 | unsigned |
| `Payload(13).EffectType` | 8 | unsigned |
| `Payload(13).Action` | | the fields below |
| `Payload(13).Action.CasterId` | 32 | unsigned |
| `Payload(13).Action.TargetId` | 32 | unsigned |
| `Payload(13).Action.SpellId` | 18 | unsigned |
| `Payload(13).Action.CombatResult` | 4 | unsigned |
| `Payload(14)` | | when `Type` is 14 |
| `Payload(14).Amount` | 32 | unsigned |
| `Payload(14).Action` | | the fields below |
| `Payload(14).Action.CasterId` | 32 | unsigned |
| `Payload(14).Action.TargetId` | 32 | unsigned |
| `Payload(14).Action.SpellId` | 18 | unsigned |
| `Payload(14).Action.CombatResult` | 4 | unsigned |
| `Payload(15)` | | when `Type` is 15 |
| `Payload(15).DamageAmount` | 32 | unsigned |
| `Payload(15).DamageType` | 3 | unsigned |
| `Payload(15).Shield` | 32 | unsigned |
| `Payload(15).Absorption` | 32 | unsigned |
| `Payload(15).Overkill` | 32 | unsigned |
| `Payload(15).GlanceAmount` | 32 | unsigned |
| `Payload(15).TargetVulnerable` | 1 | unsigned |
| `Payload(15).Heals count` | 32 | unsigned |
| `Payload(15).Heals` | | array, counted by `Payload(15).Heals count` |
| `Payload(15).Heals[].HealedUnitId` | 32 | unsigned |
| `Payload(15).Heals[].HealAmount` | 32 | unsigned |
| `Payload(15).Heals[].VitalType` | 5 | unsigned |
| `Payload(15).Heals[].Overheal` | 32 | unsigned |
| `Payload(15).Heals[].Absorption` | 32 | unsigned |
| `Payload(15).Action` | | the fields below |
| `Payload(15).Action.CasterId` | 32 | unsigned |
| `Payload(15).Action.TargetId` | 32 | unsigned |
| `Payload(15).Action.SpellId` | 18 | unsigned |
| `Payload(15).Action.CombatResult` | 4 | unsigned |
| `Payload(16)` | | when `Type` is 16 |
| `Payload(16).Amount` | 32 | float |
| `Payload(16).VitalType` | 5 | unsigned |
| `Payload(16).ShowCombatLog` | 1 | unsigned |
| `Payload(16).Action` | | the fields below |
| `Payload(16).Action.CasterId` | 32 | unsigned |
| `Payload(16).Action.TargetId` | 32 | unsigned |
| `Payload(16).Action.SpellId` | 18 | unsigned |
| `Payload(16).Action.CombatResult` | 4 | unsigned |
| `Payload(17)` | | when `Type` is 17 |
| `Payload(17).MultiHit` | 1 | unsigned |
| `Payload(17).Action` | | the fields below |
| `Payload(17).Action.CasterId` | 32 | unsigned |
| `Payload(17).Action.TargetId` | 32 | unsigned |
| `Payload(17).Action.SpellId` | 18 | unsigned |
| `Payload(17).Action.CombatResult` | 4 | unsigned |
| `Payload(18)` | | when `Type` is 18 |
| `Payload(18).Action` | | the fields below |
| `Payload(18).Action.CasterId` | 32 | unsigned |
| `Payload(18).Action.TargetId` | 32 | unsigned |
| `Payload(18).Action.SpellId` | 18 | unsigned |
| `Payload(18).Action.CombatResult` | 4 | unsigned |
| `Payload(19)` | | when `Type` is 19 |
| `Payload(19).InterruptingSpellId` | 18 | unsigned |
| `Payload(19).CastResult` | 9 | unsigned |
| `Payload(19).Action` | | the fields below |
| `Payload(19).Action.CasterId` | 32 | unsigned |
| `Payload(19).Action.TargetId` | 32 | unsigned |
| `Payload(19).Action.SpellId` | 18 | unsigned |
| `Payload(19).Action.CombatResult` | 4 | unsigned |
| `Payload(20)` | | when `Type` is 20 |
| `Payload(20).CasterId` | 32 | unsigned |
| `Payload(20).StatType` | 5 | unsigned |
| `Payload(20).StreakAmount` | 32 | unsigned |
| `Payload(21)` | | when `Type` is 21 |
| `Payload(21).Action` | | the fields below |
| `Payload(21).Action.CasterId` | 32 | unsigned |
| `Payload(21).Action.TargetId` | 32 | unsigned |
| `Payload(21).Action.SpellId` | 18 | unsigned |
| `Payload(21).Action.CombatResult` | 4 | unsigned |
| `Payload(22)` | | when `Type` is 22 |
| `Payload(22).CasterId` | 32 | unsigned |
| `Payload(23)` | | when `Type` is 23 |
| `Payload(23).CasterId` | 32 | unsigned |
| `Payload(24)` | | when `Type` is 24 |
| `Payload(24).CasterId` | 32 | unsigned |
| `Payload(24).Exiting` | 1 | unsigned |
| `Payload(25)` | | when `Type` is 25 |
| `Payload(25).Dismounted` | 1 | unsigned |
| `Payload(25).Action` | | the fields below |
| `Payload(25).Action.CasterId` | 32 | unsigned |
| `Payload(25).Action.TargetId` | 32 | unsigned |
| `Payload(25).Action.SpellId` | 18 | unsigned |
| `Payload(25).Action.CombatResult` | 4 | unsigned |
| `Payload(26)` | | when `Type` is 26 |
| `Payload(26).Dismissed` | 1 | unsigned |
| `Payload(26).Killed` | 1 | unsigned |
| `Payload(26).Action` | | the fields below |
| `Payload(26).Action.CasterId` | 32 | unsigned |
| `Payload(26).Action.TargetId` | 32 | unsigned |
| `Payload(26).Action.SpellId` | 18 | unsigned |
| `Payload(26).Action.CombatResult` | 4 | unsigned |
| `Payload(27)` | | when `Type` is 27 |
| `Payload(27).CasterId` | 32 | unsigned |
| `Payload(27).Xp` | 32 | unsigned |
| `Payload(27).RestXp` | 32 | unsigned |
| `Payload(27).ElderPoints` | 32 | unsigned |
| `Payload(27).RestElderPoints` | 32 | unsigned |
| `Payload(28)` | | when `Type` is 28 |
| `Payload(28).CasterId` | 32 | unsigned |
| `Payload(28).HostItemId` | 18 | unsigned |
| `Payload(28).AddedItemId` | 32 | unsigned |
| `Payload(28).RemovedItemId` | 32 | unsigned |
| `Payload(29)` | | when `Type` is 29 |
| `Payload(29).Unknown0` | 32 | unsigned |
| `Payload(29).Unknown1` | 32 | float |
| `Payload(30)` | | when `Type` is 30 |
| `Payload(30).CasterId` | 32 | unsigned |
| `Payload(30).ItemId` | 18 | unsigned |
| `Payload(31)` | | when `Type` is 31 |
| `Payload(31).CasterId` | 32 | unsigned |
| `Payload(32)` | | when `Type` is 32 |
| `Payload(32).CasterId` | 32 | unsigned |
| `Payload(32).NewSpecIndex` | 3 | unsigned |
| `Payload(33)` | | when `Type` is 33 |
| `Payload(33).CasterId` | 32 | unsigned |
| `Payload(33).DatacubeType` | 3 | unsigned |
| `Payload(33).HasPieces` | 1 | unsigned |
| `Payload(34)` | | when `Type` is 34 |
| `Payload(34).Unknown0` | 32 | unsigned |
| `Payload(35)` | | when `Type` is 35 |
| `Payload(35).Amount` | 32 | unsigned |
| `Payload(35).Action` | | the fields below |
| `Payload(35).Action.CasterId` | 32 | unsigned |
| `Payload(35).Action.TargetId` | 32 | unsigned |
| `Payload(35).Action.SpellId` | 18 | unsigned |
| `Payload(35).Action.CombatResult` | 4 | unsigned |

The client drops a kind the player's combat log settings hide, except kinds 4 to 7 and 13, which it passes on whatever the settings. For most kinds it raises the event the kind names (CombatLogDamage, CombatLogHeal and the rest) with the entry; `CombatLogItemDestroyed` and `Server0247Union0Arm22` say what becomes of theirs. A payload that names its caster in a CasterId, in place of a `CombatLogAction`, is shown only when the caster is a player or a unit a player owns.

### `0x025F` MissileAdded

Launches a missile from one unit to another.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x025F` | server to client | purpose | | |

| Field | Bits | Encoding |
|---|---|---|
| `Spell4ClientMissileId` | 16 | unsigned |
| `SourceUnitId` | 32 | unsigned |
| `Unknown2.X` | 32 | float |
| `Unknown2.Y` | 32 | float |
| `Unknown2.Z` | 32 | float |
| `TargetUnitId` | 32 | unsigned |
| `Unknown4.X` | 32 | float |
| `Unknown4.Y` | 32 | float |
| `Unknown4.Z` | 32 | float |
| `MissileId` | 32 | unsigned |
| `Unknown6` | 32 | unsigned |

### `0x0260` MissilesAdded

Launches missiles.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0260` | server to client | purpose | | |

| Field | Bits | Encoding |
|---|---|---|
| `Missiles count` | 32 | unsigned |
| `Missiles` | | array, counted by `Missiles count` |
| `Missiles[].Spell4ClientMissileId` | 16 | unsigned |
| `Missiles[].SourceUnitId` | 32 | unsigned |
| `Missiles[].Unknown2.X` | 32 | float |
| `Missiles[].Unknown2.Y` | 32 | float |
| `Missiles[].Unknown2.Z` | 32 | float |
| `Missiles[].TargetUnitId` | 32 | unsigned |
| `Missiles[].Unknown4.X` | 32 | float |
| `Missiles[].Unknown4.Y` | 32 | float |
| `Missiles[].Unknown4.Z` | 32 | float |
| `Missiles[].MissileId` | 32 | unsigned |
| `Missiles[].Unknown6` | 32 | unsigned |

### `0x0261` SpellVisualsAdded

Adds spell visuals.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0261` | server to client | purpose | | |

| Field | Bits | Encoding |
|---|---|---|
| `Visuals count` | 32 | unsigned |
| `Visuals` | | array, counted by `Visuals count` |
| `Visuals[].VisualId` | 32 | unsigned |
| `Visuals[].UnitId` | 32 | unsigned |
| `Visuals[].VisualEffectId` | 17 | unsigned |
| `Visuals[].Unknown3` | 17 | unsigned |
| `Visuals[].Spell4VisualId` | 17 | unsigned |
| `Visuals[].Unknown5` | 32 | unsigned |
| `Visuals[].Unknown6` | | the fields below |
| `Visuals[].Unknown6.Unknown0.X` | 32 | float |
| `Visuals[].Unknown6.Unknown0.Y` | 32 | float |
| `Visuals[].Unknown6.Unknown0.Z` | 32 | float |

### `0x0263` SpellVisualAdded

Adds a spell visual to a unit.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0263` | server to client | purpose | | |

| Field | Bits | Encoding |
|---|---|---|
| `VisualId` | 32 | unsigned |
| `UnitId` | 32 | unsigned |
| `VisualEffectId` | 17 | unsigned |
| `Unknown3` | 17 | unsigned |
| `Spell4VisualId` | 17 | unsigned |
| `Unknown5` | 32 | unsigned |
| `Unknown6` | | the fields below |
| `Unknown6.Unknown0.X` | 32 | float |
| `Unknown6.Unknown0.Y` | 32 | float |
| `Unknown6.Unknown0.Z` | 32 | float |

### `0x0264` SpellVisualGroupAdded

Adds a spell visual group to a unit.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0264` | server to client | purpose | | |

| Field | Bits | Encoding |
|---|---|---|
| `UnitId` | 32 | unsigned |
| `Spell4VisualGroupId` | 16 | unsigned |
| `Unknown2` | 32 | unsigned |
| `Unknown3 count` | 32 | unsigned |
| `Unknown3` | | array, counted by `Unknown3 count` |
| `Unknown3[]` | 32 | unsigned |

### `0x0551` PlayerSpells

Creates the player's spells.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0551` | server to client | purpose | | |

| Field | Bits | Encoding |
|---|---|---|
| `Spells count` | 32 | unsigned |
| `Spells` | | array, counted by `Spells count` |
| `Spells[].Unknown0` | 32 | unsigned |
| `Spells[].Unknown1` | 32 | unsigned |
| `Spells[].Unknown2` | 32 | unsigned |
| `Spells[].Unknown3` | 18 | unsigned |
| `Spells[].Unknown4` | 1 | unsigned |
| `Spells[].Unknown5 count` | 32 | unsigned |
| `Spells[].Unknown5` | | array, counted by `Spells[].Unknown5 count` |
| `Spells[].Unknown5[].Unknown0` | 32 | unsigned |
| `Spells[].Unknown5[].Unknown1` | 8 | unsigned |
| `Spells[].Unknown5[].Unknown2` | 8 | unsigned |
| `Spells[].Unknown5[].Unknown3` | 16 | unsigned |
| `Spells[].Unknown5[].Unknown4` | 4 | unsigned |
| `Spells[].Unknown5[].Unknown5 count` | 8 | unsigned |
| `Spells[].Unknown5[].Unknown5` | | array, counted by `Spells[].Unknown5[].Unknown5 count` |
| `Spells[].Unknown5[].Unknown5[].Unknown0` | 19 | unsigned |
| `Spells[].Unknown5[].Unknown5[].Unknown1` | 32 | unsigned |
| `Spells[].Unknown5[].Unknown5[].Unknown2` | 32 | unsigned |
| `Spells[].Unknown5[].Unknown5[].Unknown3` | 32 | unsigned |
| `Spells[].Unknown5[].Unknown5[].Unknown4` | 2 | unsigned; selects `Spells[].Unknown5[].Unknown5[].Unknown5` |
| `Spells[].Unknown5[].Unknown5[].Unknown5` | | union, selected by `Spells[].Unknown5[].Unknown5[].Unknown4` |
| `Spells[].Unknown5[].Unknown5[].Unknown5(0)` | | when `Spells[].Unknown5[].Unknown5[].Unknown4` is 0 |
| `Spells[].Unknown5[].Unknown5[].Unknown5(0).Unknown0` | 1 | unsigned |
| `Spells[].Unknown5[].Unknown5[].Unknown5(1)` | | when `Spells[].Unknown5[].Unknown5[].Unknown4` is 1 |
| `Spells[].Unknown5[].Unknown5[].Unknown5(1).Unknown0` | | the fields below |
| `Spells[].Unknown5[].Unknown5[].Unknown5(1).Unknown0.Unknown0` | 32 | unsigned |
| `Spells[].Unknown5[].Unknown5[].Unknown5(1).Unknown0.Unknown1` | 32 | unsigned |
| `Spells[].Unknown5[].Unknown5[].Unknown5(1).Unknown0.Unknown2` | 32 | unsigned |
| `Spells[].Unknown5[].Unknown5[].Unknown5(1).Unknown0.Unknown3` | 32 | unsigned |
| `Spells[].Unknown5[].Unknown5[].Unknown5(1).Unknown0.Unknown4` | 32 | unsigned |
| `Spells[].Unknown5[].Unknown5[].Unknown5(1).Unknown0.Unknown5` | 32 | unsigned |
| `Spells[].Unknown5[].Unknown5[].Unknown5(1).Unknown0.Unknown6` | 32 | unsigned |
| `Spells[].Unknown5[].Unknown5[].Unknown5(1).Unknown0.Unknown7` | 1 | unsigned |
| `Spells[].Unknown5[].Unknown5[].Unknown5(1).Unknown0.Unknown8` | 4 | unsigned |
| `Spells[].Unknown5[].Unknown5[].Unknown5(1).Unknown0.Unknown9` | 3 | unsigned |
| `Spells[].Unknown5[].Unknown5[].Unknown5(1).Unknown0.Unknown10 count` | 8 | unsigned |
| `Spells[].Unknown5[].Unknown5[].Unknown5(1).Unknown0.Unknown10` | | array, counted by `Spells[].Unknown5[].Unknown5[].Unknown5(1).Unknown0.Unknown10 count` |
| `Spells[].Unknown5[].Unknown5[].Unknown5(1).Unknown0.Unknown10[].Unknown0` | 32 | unsigned |
| `Spells[].Unknown5[].Unknown5[].Unknown5(1).Unknown0.Unknown10[].Unknown1` | 32 | unsigned |
| `Spells[].Unknown5[].Unknown5[].Unknown5(1).Unknown0.Unknown10[].Unknown2` | 32 | unsigned |
| `Spells[].Unknown5[].Unknown5[].Unknown5(1).Unknown0.Unknown10[].Unknown3` | 32 | unsigned |
| `Spells[].Unknown5[].Unknown5[].Unknown5(1).Unknown0.Unknown10[].Unknown4` | 32 | unsigned |
| `Spells[].Unknown5[].Unknown5[].Unknown5(1).Unknown0.Unknown10[].Unknown5` | 32 | unsigned |
| `Spells[].Unknown5[].Unknown5[].Unknown5(1).Unknown0.Unknown10[].Unknown6` | 32 | unsigned |
| `Spells[].Unknown5[].Unknown5[].Unknown5(1).Unknown0.Unknown10[].Unknown7` | 3 | unsigned |
| `Spells[].Unknown6 count` | 8 | unsigned |
| `Spells[].Unknown6` | | array, counted by `Spells[].Unknown6 count` |
| `Spells[].Unknown6[].Unknown0` | 32 | unsigned |
| `Spells[].Unknown6[].Unknown1` | 8 | unsigned |
| `Spells[].Unknown6[].Unknown2` | | the fields below |
| `Spells[].Unknown6[].Unknown2.Unknown0.X` | 32 | float |
| `Spells[].Unknown6[].Unknown2.Unknown0.Y` | 32 | float |
| `Spells[].Unknown6[].Unknown2.Unknown0.Z` | 32 | float |
| `Spells[].Unknown6[].Unknown3` | 32 | float |
| `Spells[].Unknown6[].Unknown4` | 32 | float |
| `Spells[].Unknown7 count` | 8 | unsigned |
| `Spells[].Unknown7` | | array, counted by `Spells[].Unknown7 count` |
| `Spells[].Unknown7[].Unknown0` | 16 | unsigned |
| `Spells[].Unknown7[].Unknown1` | 32 | unsigned |
| `Spells[].Unknown7[].Unknown2` | 8 | unsigned |
| `Spells[].Unknown7[].Unknown3` | | the fields below |
| `Spells[].Unknown7[].Unknown3.Unknown0.X` | 32 | float |
| `Spells[].Unknown7[].Unknown3.Unknown0.Y` | 32 | float |
| `Spells[].Unknown7[].Unknown3.Unknown0.Z` | 32 | float |
| `Spells[].Unknown7[].Unknown4` | 32 | float |
| `Spells[].Unknown7[].Unknown5` | 32 | float |

The client creates each spell on the player's unit and files it with the unit's spells, as it does for the spells a `UnitCreate` carries.

### `0x0723` GenericFloaterText

Shows a floater with a line of text.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0723` | server to client | fields | | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `TextId` | 32 | unsigned | The text, a localized text id. |

The client raises GenericFloater.

### `0x0738` GenericFloaterFormatted

Shows a floater with formatted text.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0738` | server to client | purpose | | |

| Field | Bits | Encoding |
|---|---|---|
| `Text` | | the fields below |
| `Text.Unknown0` | 32 | unsigned |
| `Text.Unknown1` | 32 | unsigned |
| `Text.Unknown2 count` | 8 | unsigned |
| `Text.Unknown2` | | array, counted by `Text.Unknown2 count` |
| `Text.Unknown2[].Unknown0` | 3 | unsigned; selects `Text.Unknown2[].Unknown1` |
| `Text.Unknown2[].Unknown1` | | union, selected by `Text.Unknown2[].Unknown0` |
| `Text.Unknown2[].Unknown1(0)` | | when `Text.Unknown2[].Unknown0` is 0 |
| `Text.Unknown2[].Unknown1(0).Unknown0` | 18 | unsigned |
| `Text.Unknown2[].Unknown1(0).Unknown1` | 32 | unsigned |
| `Text.Unknown2[].Unknown1(0).Unknown2` | varies | narrow string |
| `Text.Unknown2[].Unknown1(1)` | | when `Text.Unknown2[].Unknown0` is 1 |
| `Text.Unknown2[].Unknown1(1).Unknown0` | varies | wide string |
| `Text.Unknown2[].Unknown1(1).Unknown1` | 32 | unsigned |
| `Text.Unknown2[].Unknown1(1).Unknown2` | varies | narrow string |
| `Text.Unknown2[].Unknown1(2)` | | when `Text.Unknown2[].Unknown0` is 2 |
| `Text.Unknown2[].Unknown1(2).Unknown0` | 21 | unsigned |
| `Text.Unknown2[].Unknown1(2).Unknown1` | 32 | unsigned |
| `Text.Unknown2[].Unknown1(2).Unknown2` | varies | narrow string |
| `Text.Unknown2[].Unknown1(3)` | | when `Text.Unknown2[].Unknown0` is 3 |
| `Text.Unknown2[].Unknown1(3).Unknown0` | 32 | unsigned |
| `Text.Unknown2[].Unknown1(3).Unknown1` | varies | wide string |
| `Text.Unknown2[].Unknown1(3).Unknown2` | 32 | unsigned |
| `Text.Unknown2[].Unknown1(3).Unknown3` | 2 | unsigned |
| `Text.Unknown2[].Unknown1(3).Unknown4` | 5 | unsigned |
| `Text.Unknown2[].Unknown1(3).Unknown5` | 5 | unsigned |
| `Text.Unknown2[].Unknown1(3).Unknown6` | 14 | unsigned |
| `Text.Unknown2[].Unknown1(3).Unknown7` | 3 | unsigned |
| `Text.Unknown2[].Unknown1(3).Unknown8` | 14 | unsigned |
| `Text.Unknown2[].Unknown1(3).Unknown9` | 32 | unsigned |
| `Text.Unknown2[].Unknown1(3).Unknown10` | varies | narrow string |
| `Text.Unknown2[].Unknown1(4)` | | when `Text.Unknown2[].Unknown0` is 4 |
| `Text.Unknown2[].Unknown1(4).Unknown0` | 32 | unsigned |
| `Text.Unknown2[].Unknown1(4).Unknown1` | 18 | unsigned |
| `Text.Unknown2[].Unknown1(4).Unknown2` | 32 | unsigned |
| `Text.Unknown2[].Unknown1(4).Unknown3` | varies | narrow string |
| `Text.Unknown2[].Unknown1(5)` | | when `Text.Unknown2[].Unknown0` is 5 |
| `Text.Unknown2[].Unknown1(5).Unknown0` | 32 | unsigned |
| `Text.Unknown2[].Unknown1(5).Unknown1` | 32 | unsigned |
| `Text.Unknown2[].Unknown1(5).Unknown2` | varies | narrow string |

The client formats the text as it does a unit's speech, and raises GenericFloater.

### `0x077D` MissileRemoved

Removes a missile.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x077D` | server to client | fields | | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `MissileId` | 32 | unsigned | The missile, by the id `MissileAdded` gave it. |

### `0x077E` SpellVisualsRemoved

Removes spell visuals.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x077E` | server to client | fields | | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `VisualIds count` | 32 | unsigned | |
| `VisualIds` | | array, counted by `VisualIds count` | The visuals, by the ids `SpellVisualAdded` gave them. |
| `VisualIds[]` | 32 | unsigned | |

### `0x0784` SpellVisualRemoved

Removes a spell visual.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0784` | server to client | fields | | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `VisualId` | 32 | unsigned | The visual, by the id `SpellVisualAdded` gave it. |

### `0x0785` UnitSpellVisualsRemoved

Removes every spell visual on a unit.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0785` | server to client | fields | | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `UnitId` | 32 | unsigned | The unit, by unit id. |

### `0x07F4` SpellGo

Fires a cast.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x07F4` | server to client | purpose | | |

| Field | Bits | Encoding |
|---|---|---|
| `CastId` | 32 | unsigned |
| `Unknown1` | 1 | unsigned |
| `Unknown2` | | the fields below |
| `Unknown2.Unknown0.X` | 32 | float |
| `Unknown2.Unknown0.Y` | 32 | float |
| `Unknown2.Unknown0.Z` | 32 | float |
| `Unknown3 count` | 8 | unsigned |
| `Unknown3` | | array, counted by `Unknown3 count` |
| `Unknown3[].Unknown0` | 32 | unsigned |
| `Unknown3[].Unknown1` | 8 | unsigned |
| `Unknown3[].Unknown2` | 8 | unsigned |
| `Unknown3[].Unknown3` | 16 | unsigned |
| `Unknown3[].Unknown4` | 4 | unsigned |
| `Unknown3[].Unknown5 count` | 8 | unsigned |
| `Unknown3[].Unknown5` | | array, counted by `Unknown3[].Unknown5 count` |
| `Unknown3[].Unknown5[].Unknown0` | 19 | unsigned |
| `Unknown3[].Unknown5[].Unknown1` | 32 | unsigned |
| `Unknown3[].Unknown5[].Unknown2` | 32 | unsigned |
| `Unknown3[].Unknown5[].Unknown3` | 32 | unsigned |
| `Unknown3[].Unknown5[].Unknown4` | 2 | unsigned; selects `Unknown3[].Unknown5[].Unknown5` |
| `Unknown3[].Unknown5[].Unknown5` | | union, selected by `Unknown3[].Unknown5[].Unknown4` |
| `Unknown3[].Unknown5[].Unknown5(0)` | | when `Unknown3[].Unknown5[].Unknown4` is 0 |
| `Unknown3[].Unknown5[].Unknown5(0).Unknown0` | 1 | unsigned |
| `Unknown3[].Unknown5[].Unknown5(1)` | | when `Unknown3[].Unknown5[].Unknown4` is 1 |
| `Unknown3[].Unknown5[].Unknown5(1).Unknown0` | | the fields below |
| `Unknown3[].Unknown5[].Unknown5(1).Unknown0.Unknown0` | 32 | unsigned |
| `Unknown3[].Unknown5[].Unknown5(1).Unknown0.Unknown1` | 32 | unsigned |
| `Unknown3[].Unknown5[].Unknown5(1).Unknown0.Unknown2` | 32 | unsigned |
| `Unknown3[].Unknown5[].Unknown5(1).Unknown0.Unknown3` | 32 | unsigned |
| `Unknown3[].Unknown5[].Unknown5(1).Unknown0.Unknown4` | 32 | unsigned |
| `Unknown3[].Unknown5[].Unknown5(1).Unknown0.Unknown5` | 32 | unsigned |
| `Unknown3[].Unknown5[].Unknown5(1).Unknown0.Unknown6` | 32 | unsigned |
| `Unknown3[].Unknown5[].Unknown5(1).Unknown0.Unknown7` | 1 | unsigned |
| `Unknown3[].Unknown5[].Unknown5(1).Unknown0.Unknown8` | 4 | unsigned |
| `Unknown3[].Unknown5[].Unknown5(1).Unknown0.Unknown9` | 3 | unsigned |
| `Unknown3[].Unknown5[].Unknown5(1).Unknown0.Unknown10 count` | 8 | unsigned |
| `Unknown3[].Unknown5[].Unknown5(1).Unknown0.Unknown10` | | array, counted by `Unknown3[].Unknown5[].Unknown5(1).Unknown0.Unknown10 count` |
| `Unknown3[].Unknown5[].Unknown5(1).Unknown0.Unknown10[].Unknown0` | 32 | unsigned |
| `Unknown3[].Unknown5[].Unknown5(1).Unknown0.Unknown10[].Unknown1` | 32 | unsigned |
| `Unknown3[].Unknown5[].Unknown5(1).Unknown0.Unknown10[].Unknown2` | 32 | unsigned |
| `Unknown3[].Unknown5[].Unknown5(1).Unknown0.Unknown10[].Unknown3` | 32 | unsigned |
| `Unknown3[].Unknown5[].Unknown5(1).Unknown0.Unknown10[].Unknown4` | 32 | unsigned |
| `Unknown3[].Unknown5[].Unknown5(1).Unknown0.Unknown10[].Unknown5` | 32 | unsigned |
| `Unknown3[].Unknown5[].Unknown5(1).Unknown0.Unknown10[].Unknown6` | 32 | unsigned |
| `Unknown3[].Unknown5[].Unknown5(1).Unknown0.Unknown10[].Unknown7` | 3 | unsigned |
| `Unknown4 count` | 8 | unsigned |
| `Unknown4` | | array, counted by `Unknown4 count` |
| `Unknown4[].Unknown0` | 32 | unsigned |
| `Unknown4[].Unknown1` | 8 | unsigned |
| `Unknown4[].Unknown2` | | the fields below |
| `Unknown4[].Unknown2.Unknown0.X` | 32 | float |
| `Unknown4[].Unknown2.Unknown0.Y` | 32 | float |
| `Unknown4[].Unknown2.Unknown0.Z` | 32 | float |
| `Unknown4[].Unknown3` | 32 | float |
| `Unknown4[].Unknown4` | 32 | float |
| `Unknown5 count` | 8 | unsigned |
| `Unknown5` | | array, counted by `Unknown5 count` |
| `Unknown5[].Unknown0` | 16 | unsigned |
| `Unknown5[].Unknown1` | 32 | unsigned |
| `Unknown5[].Unknown2` | 8 | unsigned |
| `Unknown5[].Unknown3` | | the fields below |
| `Unknown5[].Unknown3.Unknown0.X` | 32 | float |
| `Unknown5[].Unknown3.Unknown0.Y` | 32 | float |
| `Unknown5[].Unknown3.Unknown0.Z` | 32 | float |
| `Unknown5[].Unknown4` | 32 | float |
| `Unknown5[].Unknown5` | 32 | float |
| `Unknown6 count` | 8 | unsigned |
| `Unknown6` | | array, counted by `Unknown6 count` |
| `Unknown6[].Unknown0` | | the fields below |
| `Unknown6[].Unknown0.Unknown0.X` | 32 | float |
| `Unknown6[].Unknown0.Unknown0.Y` | 32 | float |
| `Unknown6[].Unknown0.Unknown0.Z` | 32 | float |
| `Unknown6[].Unknown1` | 32 | unsigned |
| `Unknown6[].Unknown2` | 32 | unsigned |
| `Unknown6[].Unknown3` | | the fields below |
| `Unknown6[].Unknown3.Unknown0.X` | 32 | float |
| `Unknown6[].Unknown3.Unknown0.Y` | 32 | float |
| `Unknown6[].Unknown3.Unknown0.Z` | 32 | float |
| `Unknown6[].Unknown4` | 1 | unsigned |
| `Unknown7` | 8 | signed |

### `0x07F5` SpellEffectExecute

Runs one of a cast's effects on a target.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x07F5` | server to client | fields | | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `CastId` | 32 | unsigned | The cast, by the server's id for it. |
| `TargetUnitId` | 32 | unsigned | The target, by unit id. |
| `EffectId` | 32 | unsigned | The effect, by id. |

### `0x07F6` SpellReflect

Reflects a cast.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x07F6` | server to client | purpose | | |

| Field | Bits | Encoding |
|---|---|---|
| `CastId` | 32 | unsigned |
| `Unknown1` | 19 | unsigned |
| `Unknown2` | 32 | unsigned |
| `Unknown3` | 32 | unsigned |
| `Unknown4` | | the fields below |
| `Unknown4.Unknown0` | 32 | unsigned |
| `Unknown4.Unknown1` | 32 | unsigned |
| `Unknown4.Unknown2` | 32 | unsigned |
| `Unknown4.Unknown3` | 32 | unsigned |
| `Unknown4.Unknown4` | 32 | unsigned |
| `Unknown4.Unknown5` | 32 | unsigned |
| `Unknown4.Unknown6` | 32 | unsigned |
| `Unknown4.Unknown7` | 1 | unsigned |
| `Unknown4.Unknown8` | 4 | unsigned |
| `Unknown4.Unknown9` | 3 | unsigned |
| `Unknown4.Unknown10 count` | 8 | unsigned |
| `Unknown4.Unknown10` | | array, counted by `Unknown4.Unknown10 count` |
| `Unknown4.Unknown10[].Unknown0` | 32 | unsigned |
| `Unknown4.Unknown10[].Unknown1` | 32 | unsigned |
| `Unknown4.Unknown10[].Unknown2` | 32 | unsigned |
| `Unknown4.Unknown10[].Unknown3` | 32 | unsigned |
| `Unknown4.Unknown10[].Unknown4` | 32 | unsigned |
| `Unknown4.Unknown10[].Unknown5` | 32 | unsigned |
| `Unknown4.Unknown10[].Unknown6` | 32 | unsigned |
| `Unknown4.Unknown10[].Unknown7` | 3 | unsigned |

### `0x07F7` Server07F7

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x07F7` | server to client | unverified | yes | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned |
| `Unknown1` | 32 | unsigned |
| `Unknown2` | 32 | unsigned |

### `0x07F8` SpellEffectResults

Reports the results of a cast's effects on a target.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x07F8` | server to client | purpose | | |

| Field | Bits | Encoding |
|---|---|---|
| `CastId` | 32 | unsigned |
| `Unknown1` | 19 | unsigned |
| `TargetUnitId` | 32 | unsigned |
| `Unknown3 count` | 8 | unsigned |
| `Unknown3` | | array, counted by `Unknown3 count` |
| `Unknown3[].Unknown0` | 32 | unsigned |
| `Unknown3[].Unknown1` | 32 | unsigned |
| `Unknown3[].Unknown2` | 32 | unsigned |
| `Unknown3[].Unknown3` | 32 | unsigned |
| `Unknown3[].Unknown4` | 32 | unsigned |
| `Unknown3[].Unknown5` | 32 | unsigned |
| `Unknown3[].Unknown6` | 32 | unsigned |
| `Unknown3[].Unknown7` | 1 | unsigned |
| `Unknown3[].Unknown8` | 4 | unsigned |
| `Unknown3[].Unknown9` | 3 | unsigned |
| `Unknown3[].Unknown10 count` | 8 | unsigned |
| `Unknown3[].Unknown10` | | array, counted by `Unknown3[].Unknown10 count` |
| `Unknown3[].Unknown10[].Unknown0` | 32 | unsigned |
| `Unknown3[].Unknown10[].Unknown1` | 32 | unsigned |
| `Unknown3[].Unknown10[].Unknown2` | 32 | unsigned |
| `Unknown3[].Unknown10[].Unknown3` | 32 | unsigned |
| `Unknown3[].Unknown10[].Unknown4` | 32 | unsigned |
| `Unknown3[].Unknown10[].Unknown5` | 32 | unsigned |
| `Unknown3[].Unknown10[].Unknown6` | 32 | unsigned |
| `Unknown3[].Unknown10[].Unknown7` | 3 | unsigned |

### `0x07FB` SpellTargetResults

Ends a cast with a result for each target.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x07FB` | server to client | purpose | | |

| Field | Bits | Encoding |
|---|---|---|
| `CastId` | 32 | unsigned |
| `Unknown1 count` | 32 | unsigned |
| `Unknown1` | | array, counted by `Unknown1 count` |
| `Unknown1[].Unknown0` | 32 | unsigned |
| `Unknown1[].Unknown1` | 4 | unsigned |
| `Unknown1[].Unknown2` | 32 | unsigned |

The client marks the cast removed.

### `0x07FC` SpellCastResult

Reports why a cast the client started failed.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x07FC` | server to client | fields | | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `ClientCastId` | 32 | unsigned | The cast, by the client's own id for it. |
| `SpellId` | 18 | unsigned | The spell, a Spell4 table id. |
| `Result` | 9 | unsigned | The result, a Spell4CastResult table id. |

The client reports the failure as it does its own refusals, and raises SprintStateUpdated.

### `0x07FD` SpellConfirmCast

Confirms a cast the client started, and gives it the server's id.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x07FD` | server to client | purpose | | |

| Field | Bits | Encoding |
|---|---|---|
| `ClientCastId` | 32 | unsigned |
| `CastId` | 32 | unsigned |
| `TargetUnitId` | 32 | unsigned |
| `Unknown3` | | the fields below |
| `Unknown3.Unknown0.X` | 32 | float |
| `Unknown3.Unknown0.Y` | 32 | float |
| `Unknown3.Unknown0.Z` | 32 | float |
| `Unknown4` | 32 | float |
| `Unknown5 count` | 8 | unsigned |
| `Unknown5` | | array, counted by `Unknown5 count` |
| `Unknown5[].Unknown0` | 32 | unsigned |
| `Unknown5[].Unknown1` | 8 | unsigned |
| `Unknown5[].Unknown2` | | the fields below |
| `Unknown5[].Unknown2.Unknown0.X` | 32 | float |
| `Unknown5[].Unknown2.Unknown0.Y` | 32 | float |
| `Unknown5[].Unknown2.Unknown0.Z` | 32 | float |
| `Unknown5[].Unknown3` | 32 | float |
| `Unknown5[].Unknown4` | 32 | float |
| `Unknown6 count` | 8 | unsigned |
| `Unknown6` | | array, counted by `Unknown6 count` |
| `Unknown6[].Unknown0` | 16 | unsigned |
| `Unknown6[].Unknown1` | 32 | unsigned |
| `Unknown6[].Unknown2` | 8 | unsigned |
| `Unknown6[].Unknown3` | | the fields below |
| `Unknown6[].Unknown3.Unknown0.X` | 32 | float |
| `Unknown6[].Unknown3.Unknown0.Y` | 32 | float |
| `Unknown6[].Unknown3.Unknown0.Z` | 32 | float |
| `Unknown6[].Unknown4` | 32 | float |
| `Unknown6[].Unknown5` | 32 | float |

### `0x07FE` SpellFinish

Finishes a cast.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x07FE` | server to client | fields | | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `CastId` | 32 | unsigned | The cast, by the server's id for it. |

The client raises SprintStateUpdated.

### `0x07FF` SpellStart

Starts a cast the client did not ask for.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x07FF` | server to client | purpose | | |

| Field | Bits | Encoding |
|---|---|---|
| `CastId` | 32 | unsigned |
| `SpellId` | 18 | unsigned |
| `Unknown2` | 18 | unsigned |
| `Unknown3` | 18 | unsigned |
| `CasterUnitId` | 32 | unsigned |
| `Unknown5` | 16 | unsigned |
| `TargetUnitId` | 32 | unsigned |
| `Unknown7` | | the fields below |
| `Unknown7.Unknown0.X` | 32 | float |
| `Unknown7.Unknown0.Y` | 32 | float |
| `Unknown7.Unknown0.Z` | 32 | float |
| `Unknown8` | 32 | float |
| `Unknown9 count` | 8 | unsigned |
| `Unknown9` | | array, counted by `Unknown9 count` |
| `Unknown9[].Unknown0` | 32 | unsigned |
| `Unknown9[].Unknown1` | 8 | unsigned |
| `Unknown9[].Unknown2` | | the fields below |
| `Unknown9[].Unknown2.Unknown0.X` | 32 | float |
| `Unknown9[].Unknown2.Unknown0.Y` | 32 | float |
| `Unknown9[].Unknown2.Unknown0.Z` | 32 | float |
| `Unknown9[].Unknown3` | 32 | float |
| `Unknown9[].Unknown4` | 32 | float |
| `Unknown10 count` | 8 | unsigned |
| `Unknown10` | | array, counted by `Unknown10 count` |
| `Unknown10[].Unknown0` | 16 | unsigned |
| `Unknown10[].Unknown1` | 32 | unsigned |
| `Unknown10[].Unknown2` | 8 | unsigned |
| `Unknown10[].Unknown3` | | the fields below |
| `Unknown10[].Unknown3.Unknown0.X` | 32 | float |
| `Unknown10[].Unknown3.Unknown0.Y` | 32 | float |
| `Unknown10[].Unknown3.Unknown0.Z` | 32 | float |
| `Unknown10[].Unknown4` | 32 | float |
| `Unknown10[].Unknown5` | 32 | float |
| `Unknown11` | 1 | unsigned |
| `Unknown12` | 1 | unsigned |

The client creates the cast under the server's id; a cast it asked for arrives with `SpellConfirmCast`.

### `0x0804` SpellCooldownStart

Starts or updates one of the player's spell cooldowns.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0804` | server to client | purpose | | |

| Field | Bits | Encoding |
|---|---|---|
| `Cooldown` | | the fields below |
| `Cooldown.Kind` | 3 | unsigned |
| `Cooldown.SpellId` | 18 | unsigned |
| `Cooldown.Unknown2` | 32 | unsigned |
| `Cooldown.Duration` | 32 | unsigned |

### `0x080E` CooldownsDisabled

Turns the player's spell cooldowns off or on.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x080E` | server to client | fields | | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `Disabled` | 1 | unsigned | True when cooldowns are off. |

The client clears the player's cooldowns.

### `0x080F` SpellTargetsAdded

Adds targets to casts.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x080F` | server to client | purpose | | |

| Field | Bits | Encoding |
|---|---|---|
| `Targets count` | 32 | unsigned |
| `Targets` | | array, counted by `Targets count` |
| `Targets[].Unknown0` | 32 | unsigned |
| `Targets[].Unknown1` | 32 | unsigned |
| `Targets[].Unknown2` | 32 | unsigned |

### `0x0810` SpellTargetsUpdated

Updates casts' targets.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0810` | server to client | purpose | | |

| Field | Bits | Encoding |
|---|---|---|
| `Targets count` | 32 | unsigned |
| `Targets` | | array, counted by `Targets count` |
| `Targets[].Unknown0` | 32 | unsigned |
| `Targets[].Unknown1` | 32 | unsigned |
| `Targets[].Unknown2` | 32 | unsigned |

### `0x0811` SpellTargetsRemoved

Removes targets from a cast.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0811` | server to client | fields | | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `CastId` | 32 | unsigned | The cast, by the server's id for it. |
| `TargetUnitIds count` | 32 | unsigned | |
| `TargetUnitIds` | | array, counted by `TargetUnitIds count` | The targets removed, by unit id. |
| `TargetUnitIds[]` | 32 | unsigned | |

With no targets left, the client raises SprintStateUpdated.

### `0x0812` SpellEffectDurationChanged

Changes how long one of a cast's effects lasts on a target.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0812` | server to client | purpose | | |

| Field | Bits | Encoding |
|---|---|---|
| `CastId` | 32 | unsigned |
| `EffectId` | 32 | unsigned |
| `Unknown2` | 32 | unsigned |
| `TargetUnitId` | 32 | unsigned |

### `0x0813` SpellTargetStackRemoved

Takes one stack off a cast's target.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0813` | server to client | fields | | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `CastId` | 32 | unsigned | The cast, by the server's id for it. |
| `TargetUnitId` | 32 | unsigned | The target, by unit id. |

### `0x0814` SpellThresholdClear

Closes a spell's threshold.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0814` | server to client | purpose | | |

| Field | Bits | Encoding |
|---|---|---|
| `SpellId` | 18 | unsigned |
| `Unknown1` | 1 | unsigned |

The client raises ClearSpellThreshold.

### `0x0815` SpellThresholdCancel

Releases the threshold a spell opened with `SpellThresholdStart`.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0815` | server to client | fields | | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `SpellId` | 18 | unsigned | The spell, a Spell4 table id. |

### `0x0816` SpellThresholdStart

Opens a spell's threshold.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0816` | server to client | purpose | | |

| Field | Bits | Encoding |
|---|---|---|
| `SpellId` | 18 | unsigned |
| `Unknown1` | 18 | unsigned |
| `CooldownSpellId` | 18 | unsigned |
| `Unknown3` | 32 | unsigned |

The client raises StartSpellThreshold.

### `0x0817` SpellThresholdUpdate

Moves a spell's threshold to a new tier.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0817` | server to client | fields | | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `SpellId` | 18 | unsigned | The spell, a Spell4 table id. |
| `Tier` | 8 | unsigned | The tier, from 0. |

The client raises UpdateSpellThreshold with the tier plus one.

### `0x0818` Server0818

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0818` | server to client | unverified | | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned |
| `Unknown1` | | the fields below |
| `Unknown1.Unknown0` | 32 | unsigned |
| `Unknown1.Unknown1` | 8 | unsigned |
| `Unknown1.Unknown2` | 8 | unsigned |
| `Unknown1.Unknown3` | 16 | unsigned |
| `Unknown1.Unknown4` | 4 | unsigned |
| `Unknown1.Unknown5 count` | 8 | unsigned |
| `Unknown1.Unknown5` | | array, counted by `Unknown1.Unknown5 count` |
| `Unknown1.Unknown5[].Unknown0` | 19 | unsigned |
| `Unknown1.Unknown5[].Unknown1` | 32 | unsigned |
| `Unknown1.Unknown5[].Unknown2` | 32 | unsigned |
| `Unknown1.Unknown5[].Unknown3` | 32 | unsigned |
| `Unknown1.Unknown5[].Unknown4` | 2 | unsigned; selects `Unknown1.Unknown5[].Unknown5` |
| `Unknown1.Unknown5[].Unknown5` | | union, selected by `Unknown1.Unknown5[].Unknown4` |
| `Unknown1.Unknown5[].Unknown5(0)` | | when `Unknown1.Unknown5[].Unknown4` is 0 |
| `Unknown1.Unknown5[].Unknown5(0).Unknown0` | 1 | unsigned |
| `Unknown1.Unknown5[].Unknown5(1)` | | when `Unknown1.Unknown5[].Unknown4` is 1 |
| `Unknown1.Unknown5[].Unknown5(1).Unknown0` | | the fields below |
| `Unknown1.Unknown5[].Unknown5(1).Unknown0.Unknown0` | 32 | unsigned |
| `Unknown1.Unknown5[].Unknown5(1).Unknown0.Unknown1` | 32 | unsigned |
| `Unknown1.Unknown5[].Unknown5(1).Unknown0.Unknown2` | 32 | unsigned |
| `Unknown1.Unknown5[].Unknown5(1).Unknown0.Unknown3` | 32 | unsigned |
| `Unknown1.Unknown5[].Unknown5(1).Unknown0.Unknown4` | 32 | unsigned |
| `Unknown1.Unknown5[].Unknown5(1).Unknown0.Unknown5` | 32 | unsigned |
| `Unknown1.Unknown5[].Unknown5(1).Unknown0.Unknown6` | 32 | unsigned |
| `Unknown1.Unknown5[].Unknown5(1).Unknown0.Unknown7` | 1 | unsigned |
| `Unknown1.Unknown5[].Unknown5(1).Unknown0.Unknown8` | 4 | unsigned |
| `Unknown1.Unknown5[].Unknown5(1).Unknown0.Unknown9` | 3 | unsigned |
| `Unknown1.Unknown5[].Unknown5(1).Unknown0.Unknown10 count` | 8 | unsigned |
| `Unknown1.Unknown5[].Unknown5(1).Unknown0.Unknown10` | | array, counted by `Unknown1.Unknown5[].Unknown5(1).Unknown0.Unknown10 count` |
| `Unknown1.Unknown5[].Unknown5(1).Unknown0.Unknown10[].Unknown0` | 32 | unsigned |
| `Unknown1.Unknown5[].Unknown5(1).Unknown0.Unknown10[].Unknown1` | 32 | unsigned |
| `Unknown1.Unknown5[].Unknown5(1).Unknown0.Unknown10[].Unknown2` | 32 | unsigned |
| `Unknown1.Unknown5[].Unknown5(1).Unknown0.Unknown10[].Unknown3` | 32 | unsigned |
| `Unknown1.Unknown5[].Unknown5(1).Unknown0.Unknown10[].Unknown4` | 32 | unsigned |
| `Unknown1.Unknown5[].Unknown5(1).Unknown0.Unknown10[].Unknown5` | 32 | unsigned |
| `Unknown1.Unknown5[].Unknown5(1).Unknown0.Unknown10[].Unknown6` | 32 | unsigned |
| `Unknown1.Unknown5[].Unknown5(1).Unknown0.Unknown10[].Unknown7` | 3 | unsigned |

### `0x0819` SpellAuraCanceled

Cancels a cast's aura on a target.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0819` | server to client | fields | | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `TargetUnitId` | 32 | unsigned | The target, by unit id. |
| `CastId` | 32 | unsigned | The cast, by the server's id for it. |

### `0x0832` Server0832

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0832` | server to client | unverified | yes | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned |

### `0x0876` Server0876

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0876` | server to client | unverified | yes | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned |
| `Unknown1` | 32 | unsigned |

### `0x087F` CCStateApplied

Applies a CC state to a unit.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x087F` | server to client | fields | | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `UnitId` | 32 | unsigned | The unit, by unit id. |
| `State` | 5 | unsigned | The CC state. |
| `EffectId` | 32 | unsigned | The effect that carries the state, by id. |

When the unit already carries the effect the client applies the state and raises ApplyCCState; otherwise it files the effect under the state.

### `0x0880` CCStateRemoved

Removes a CC state from a unit.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0880` | server to client | purpose | | |

| Field | Bits | Encoding |
|---|---|---|
| `UnitId` | 32 | unsigned |
| `State` | 5 | unsigned |
| `Unknown2` | 32 | unsigned |
| `EffectId` | 32 | unsigned |
| `Unknown4` | 1 | unsigned |

The client raises RemoveCCState.

### `0x0897` UnitEvaded

Tells the player a unit evaded.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0897` | server to client | fields | | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `UnitId` | 32 | unsigned | The unit that evaded, by unit id. |
| `Reason` | 32 | unsigned | Why the unit evaded. |

The client raises UnitEvaded for reason 4.

### `0x08F4` Server08F4

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x08F4` | server to client | unverified | yes | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned |
| `Unknown1` | 5 | unsigned |
| `Unknown2` | 32 | unsigned |

### `0x0909` ThreatListChanged

Sets a unit's threat list: up to five units and their threat.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0909` | server to client | fields | | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `UnitId` | 32 | unsigned | The unit, by unit id. |
| `UnitIds[0]` | 32 | unsigned | The units on the list, by unit id, the unit's own target first. |
| `UnitIds[1]` | 32 | unsigned | |
| `UnitIds[2]` | 32 | unsigned | |
| `UnitIds[3]` | 32 | unsigned | |
| `UnitIds[4]` | 32 | unsigned | |
| `Threats[0]` | 32 | unsigned | Each listed unit's threat, in the same order. |
| `Threats[1]` | 32 | unsigned | |
| `Threats[2]` | 32 | unsigned | |
| `Threats[3]` | 32 | unsigned | |
| `Threats[4]` | 32 | unsigned | |

The client raises TargetThreatListUpdated.

### `0x0914` SpellCharges

Sets a spell's charges.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0914` | server to client | purpose | | |

| Field | Bits | Encoding |
|---|---|---|
| `SpellId` | 18 | unsigned |
| `Unknown1` | 32 | unsigned |

### `0x0919` PlayerValueChanged

Sets one of the player's values, by kind: a currency, the item proficiencies, combat momentum or the wake-here cooldown.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0919` | server to client | purpose | | |

| Field | Bits | Encoding |
|---|---|---|
| `Kind` | 5 | unsigned |
| `Value` | 64 | unsigned |
| `CombatRewardId` | 32 | unsigned |
| `Unknown3` | 32 | unsigned |

### `0x091B` CooldownList

Sets the player's spell cooldowns.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x091B` | server to client | purpose | | |

| Field | Bits | Encoding |
|---|---|---|
| `Cooldowns count` | 32 | unsigned |
| `Cooldowns` | | array, counted by `Cooldowns count` |
| `Cooldowns[].Kind` | 3 | unsigned |
| `Cooldowns[].SpellId` | 18 | unsigned |
| `Cooldowns[].Unknown2` | 32 | unsigned |
| `Cooldowns[].Duration` | 32 | unsigned |

The client stops at the first cooldown with no duration.

### `0x092F` PlayerHealthChanged

Sets the player's health.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x092F` | server to client | purpose | | |

| Field | Bits | Encoding |
|---|---|---|
| `UnitId` | 32 | unsigned |
| `Health` | 32 | unsigned |
| `Unknown2` | 18 | unsigned |

The client raises UI_HealthChanged.

### `0x0937` UnitHealthChanged

Sets the health of a unit other than the player.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0937` | server to client | fields | | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `UnitId` | 32 | unsigned | The unit, by unit id. |
| `Health` | 32 | unsigned | The unit's health. |
| `IsDead` | 1 | unsigned | True when the unit is dead; the client reads it only when the health is 0. |

The client raises RefreshHealthShieldBar.

### `0x093F` UnitHealthCeilingChanged

Sets a unit's health ceiling.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x093F` | server to client | fields | | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `UnitId` | 32 | unsigned | The unit, by unit id. |
| `HealthCeiling` | 32 | unsigned | The unit's health ceiling. |

The client raises RefreshHealthCeiling.

### `0x0940` UnitHealthFloorChanged

Sets a unit's health floor.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0940` | server to client | fields | | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `UnitId` | 32 | unsigned | The unit, by unit id. |
| `HealthFloor` | 32 | unsigned | The unit's health floor. |

The client raises RefreshHealthFloor.

### `0x0985` Server0985

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0985` | server to client | unverified | | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 3 | unsigned |

## Client to server

### `0x0096` SpellCast

Casts a spell on a target or at a point.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0096` | client to server | purpose | | |

| Field | Bits | Encoding |
|---|---|---|
| `ClientCastId` | 32 | unsigned |
| `Unknown1` | 4 | unsigned |
| `Unknown2` | 4 | unsigned |
| `TargetUnitId` | 32 | unsigned |
| `Position` | | the fields below |
| `Position.Unknown0.X` | 32 | float |
| `Position.Unknown0.Y` | 32 | float |
| `Position.Unknown0.Z` | 32 | float |

The client starts the cast itself; the server answers by its id with `SpellConfirmCast` or `SpellCastResult`.

### `0x0097` UnitActivationCast

Casts the activation spell of a unit the player activates.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0097` | client to server | fields | | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `ClientCastId` | 32 | unsigned | The cast, by the client's own id for it. |
| `TargetUnitId` | 32 | unsigned | The unit activated, by unit id. |

The client starts the cast itself; the server answers by its id with `SpellConfirmCast` or `SpellCastResult`.

### `0x0098` BindPointCast

Casts the bind spell on a unit that is a bind point.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0098` | client to server | fields | | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `ClientCastId` | 32 | unsigned | The cast, by the client's own id for it. |
| `TargetUnitId` | 32 | unsigned | The bind point, by unit id. |

The client starts the cast itself; the server answers by its id with `SpellConfirmCast` or `SpellCastResult`.

### `0x009A` SpellCastAtUnit

Casts a spell on its primary target.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x009A` | client to server | purpose | | |

| Field | Bits | Encoding |
|---|---|---|
| `ClientCastId` | 32 | unsigned |
| `Unknown1` | 16 | unsigned |
| `TargetUnitId` | 32 | unsigned |
| `Unknown3` | 1 | unsigned |

The client starts the cast itself; the server answers by its id with `SpellConfirmCast` or `SpellCastResult`.

### `0x009B` SpellCastAtPosition

Casts a spell at the ground point.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x009B` | client to server | purpose | | |

| Field | Bits | Encoding |
|---|---|---|
| `ClientCastId` | 32 | unsigned |
| `Unknown1` | 16 | unsigned |
| `Position` | | the fields below |
| `Position.Unknown0.X` | 32 | float |
| `Position.Unknown0.Y` | 32 | float |
| `Position.Unknown0.Z` | 32 | float |

The client sends it in place of `SpellCastAtUnit` when the spell's data asks for it. The client starts the cast itself; the server answers by its id with `SpellConfirmCast` or `SpellCastResult`.

### `0x009D` ObjectiveAbilityCast

Casts an objective's ability.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x009D` | client to server | purpose | | |

| Field | Bits | Encoding |
|---|---|---|
| `ClientCastId` | 32 | unsigned |
| `Unknown1` | 18 | unsigned |
| `TargetUnitId` | 32 | unsigned |
| `Position` | | the fields below |
| `Position.Unknown0.X` | 32 | float |
| `Position.Unknown0.Y` | 32 | float |
| `Position.Unknown0.Z` | 32 | float |

The client starts the cast itself; the server answers by its id with `SpellConfirmCast` or `SpellCastResult`.

### `0x00B3` UnitActivate

Activates a unit that has no activation spell.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x00B3` | client to server | fields | | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `UnitId` | 32 | unsigned | The unit, by unit id. |

For a unit that has one, the client sends `UnitActivationCast` instead.

### `0x00C2` ServiceTokenCast

Casts a spell paid for with service tokens.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x00C2` | client to server | fields | | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `SpellId` | 18 | unsigned | The spell, a Spell4 table id. |
| `ClientCastId` | 32 | unsigned | The cast, by the client's own id for it. |

The client refuses it when the player has too few tokens.

### `0x00E3` Client00E3

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x00E3` | client to server | unverified | | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 1 | unsigned |

### `0x00E4` ResurrectAbilityCast

Casts the player's class resurrection ability on the dead player targeted.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x00E4` | client to server | fields | | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| (none) | 0 | | |

The ability is the Class table's spell4IdResAbility for the player's class.

### `0x0177` WeaponsSheathe

Sheathes or draws the player's weapons.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0177` | client to server | fields | | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `Sheathe` | 1 | unsigned | True puts the weapons away, false draws them. |

### `0x04DB` Client04DB

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x04DB` | client to server | unverified | | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 16 | unsigned |
| `Unknown1` | 32 | unsigned |
| `Unknown2` | 1 | unsigned |

### `0x0801` SpellCastStop

Stops one of the player's casts, with a reason.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0801` | client to server | purpose | | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned |
| `Result` | 9 | unsigned |
| `Unknown2` | 1 | unsigned |

### `0x0802` SpellCancel

Cancels an aura the player owns.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0802` | client to server | fields | | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `CastId` | 32 | unsigned | The aura's cast, by the server's id for it. |

The client sends it only for an aura that can be canceled.

### `0x0805` SpellClientSideInteraction

Reports the player's side of an interaction a cast asks for.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0805` | client to server | purpose | | |

| Field | Bits | Encoding |
|---|---|---|
| `CastId` | 32 | unsigned |
| `Unknown1` | 3 | unsigned |
| `Unknown2` | 32 | unsigned |

### `0x094F` GuildBossTokenCast

Casts a guild boss token.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x094F` | client to server | purpose | | |

| Field | Bits | Encoding |
|---|---|---|
| `GuildId` | | the fields below |
| `GuildId.RealmId` | 14 | unsigned |
| `GuildId.Id` | 64 | unsigned |
| `Unknown1` | 18 | unsigned |
| `ClientCastId` | 32 | unsigned |

The client starts the cast itself; the server answers by its id with `SpellConfirmCast` or `SpellCastResult`.

## Where the code lives

| Piece | Path |
|---|---|
| Message declarations | `Source/NexusTomorrow.Network.World/Message/Model/Spell/` |
| This page's generator | `Tools/NexusTomorrow.ProtocolReference/` |
