![reference, committed](https://img.shields.io/badge/reference-committed-2ea44f) ![verified 2026-10-24](https://img.shields.io/badge/verified-2026--10--24-6e7781) [![dev 23cf849](https://img.shields.io/badge/dev-23cf849-6e7781)](https://github.com/NexusTomorrow/server/commit/23cf849)

Every message in the Entity area: its opcode, direction, how far it is verified, and its fields.

> [!NOTE]
> Generated from the message declarations at dev `23cf849` by `Tools/NexusTomorrow.ProtocolReference`. Don't edit it by hand: change the declaration's documentation and regenerate.

**Layout confirmed**: the client takes the message's layout as declared, every member's width and order, whatever rung its meaning has reached.

## Server to client

### `0x00C4` StunBreakoutDirection

Starts a stun breakout: the direction the player presses to break free.

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x00C4` | to client | fields | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `Direction` | 8 | unsigned | The direction to press. |

The client raises ActivateCCStateStun with the direction and starts its breakout progress over.

### `0x019B` PlayerUnit

Names the player's own unit: the client takes it as the player and as the unit it moves.

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x019B` | to client | fields | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `UnitId` | 32 | unsigned | The player's unit, by the id its `UnitCreate` gave it. |
| `Unknown1` | 32 | unsigned | The client gives this value no meaning. |

Taken after `EnterWorld`. The client refuses it while it already has a player, when no unit has the id (the player's `UnitCreate` comes first), and when that unit has no base faction. It takes the unit as the player and as the unit it moves before it checks the base faction, and a refusal for the faction undoes neither, so the client keeps that player and goes on refusing `PlayerUnit` while it has it. The client needs it to finish entering the world; until it arrives the client ignores `MovementControl` and `PathState`, and refuses the player's own state (`PlayerState`).

### `0x01A6` GearScoreChanged

Sets the player's gear score.

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x01A6` | to client | fields | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `GearScore` | 32 | float | The gear score. |

The client raises UpdateGearScore.

### `0x0262` UnitCreate

Creates a unit in the client's world under an id the client then knows it by: its type and the data that type carries, its stats and other values set by id, the commands applied to it, the spells created on it, its faction, and its display and outfit.

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x0262` | to client | purpose | |

| Field | Bits | Encoding |
|---|---|---|
| `UnitId` | 32 | unsigned |
| `UnitType` | 6 | unsigned; selects `TypeData` |
| `TypeData` | | union, selected by `UnitType` |
| `TypeData(0)` | | when `UnitType` is 0 |
| `TypeData(0).CreatureId` | 18 | unsigned |
| `TypeData(0).ObjectiveIndex` | 8 | unsigned |
| `TypeData(1)` | | when `UnitType` is 1 |
| `TypeData(1).CreatureId` | 18 | unsigned |
| `TypeData(2)` | | when `UnitType` is 2 |
| `TypeData(2).CreatureId` | 18 | unsigned |
| `TypeData(3)` | | when `UnitType` is 3 |
| `TypeData(3).CreatureId` | 18 | unsigned |
| `TypeData(3).UnitVehicleId` | 14 | unsigned |
| `TypeData(3).Passengers count` | 3 | unsigned |
| `TypeData(3).Passengers` | | array, counted by `TypeData(3).Passengers count` |
| `TypeData(3).Passengers[].SeatType` | 2 | unsigned |
| `TypeData(3).Passengers[].Unknown1` | 3 | unsigned |
| `TypeData(3).Passengers[].UnitId` | 32 | unsigned |
| `TypeData(4)` | | when `UnitType` is 4 |
| `TypeData(4).CreatureId` | 18 | unsigned |
| `TypeData(5)` | | when `UnitType` is 5 |
| `TypeData(5).CreatureId` | 18 | unsigned |
| `TypeData(6)` | | when `UnitType` is 6 |
| `TypeData(6).CreatureId` | 18 | unsigned |
| `TypeData(7)` | | when `UnitType` is 7 |
| `TypeData(7).CreatureId` | 18 | unsigned |
| `TypeData(7).UnitVehicleId` | 14 | unsigned |
| `TypeData(7).OwnerUnitId` | 32 | unsigned |
| `TypeData(7).Passengers count` | 3 | unsigned |
| `TypeData(7).Passengers` | | array, counted by `TypeData(7).Passengers count` |
| `TypeData(7).Passengers[].SeatType` | 2 | unsigned |
| `TypeData(7).Passengers[].Unknown1` | 3 | unsigned |
| `TypeData(7).Passengers[].UnitId` | 32 | unsigned |
| `TypeData(8)` | | when `UnitType` is 8 |
| `TypeData(8).CreatureId` | 18 | unsigned |
| `TypeData(8).ObjectiveIndex` | 8 | unsigned |
| `TypeData(9)` | | when `UnitType` is 9 |
| `TypeData(9).CreatureId` | 18 | unsigned |
| `TypeData(9).UnitVehicleId` | 14 | unsigned |
| `TypeData(9).Passengers count` | 3 | unsigned |
| `TypeData(9).Passengers` | | array, counted by `TypeData(9).Passengers count` |
| `TypeData(9).Passengers[].SeatType` | 2 | unsigned |
| `TypeData(9).Passengers[].Unknown1` | 3 | unsigned |
| `TypeData(9).Passengers[].UnitId` | 32 | unsigned |
| `TypeData(10)` | | when `UnitType` is 10 |
| `TypeData(10).CreatureId` | 18 | unsigned |
| `TypeData(10).ObjectiveIndex` | 8 | unsigned |
| `TypeData(11)` | | when `UnitType` is 11 |
| `TypeData(11).CreatureId` | 18 | unsigned |
| `TypeData(11).ObjectiveIndex` | 8 | unsigned |
| `TypeData(12)` | | when `UnitType` is 12 |
| `TypeData(12).CreatureId` | 18 | unsigned |
| `TypeData(13)` | | when `UnitType` is 13 |
| `TypeData(13).CreatureId` | 18 | unsigned |
| `TypeData(13).ObjectiveIndex` | 8 | unsigned |
| `TypeData(14)` | | when `UnitType` is 14 |
| `TypeData(14).CreatureId` | 18 | unsigned |
| `TypeData(14).Unknown1` | 32 | unsigned |
| `TypeData(15)` | | when `UnitType` is 15 |
| `TypeData(15).WorldSocketId` | 14 | unsigned |
| `TypeData(15).PlugWorldId` | 15 | unsigned |
| `TypeData(15).Unknown2` | 6 | unsigned |
| `TypeData(16)` | | when `UnitType` is 16 |
| `TypeData(16).CreatureId` | 18 | unsigned |
| `TypeData(17)` | | when `UnitType` is 17 |
| `TypeData(17).CreatureId` | 18 | unsigned |
| `TypeData(17).WarplotTier` | 2 | unsigned |
| `TypeData(17).WarplotPlugInfoId` | 14 | unsigned |
| `TypeData(18)` | | when `UnitType` is 18 |
| `TypeData(18).CreatureId` | 18 | unsigned |
| `TypeData(18).LootObjectId` | 32 | unsigned |
| `TypeData(18).Unknown2` | 32 | unsigned |
| `TypeData(18).Unknown3` | 4 | unsigned |
| `TypeData(19)` | | when `UnitType` is 19 |
| `TypeData(19).CreatureId` | 18 | unsigned |
| `TypeData(20)` | | when `UnitType` is 20 |
| `TypeData(20).CharacterId` | 64 | unsigned |
| `TypeData(20).RealmId` | 14 | unsigned |
| `TypeData(20).Name` | varies | wide string |
| `TypeData(20).RaceId` | 5 | unsigned |
| `TypeData(20).ClassId` | 5 | unsigned |
| `TypeData(20).Gender` | 2 | unsigned |
| `TypeData(20).GroupId` | 64 | unsigned |
| `TypeData(20).Unknown7 count` | 8 | unsigned |
| `TypeData(20).Unknown7` | | array, counted by `TypeData(20).Unknown7 count` |
| `TypeData(20).Unknown7[]` | 32 | unsigned |
| `TypeData(20).GuildName` | varies | wide string |
| `TypeData(20).GuildType` | 4 | unsigned |
| `TypeData(20).GuildIds count` | 5 | unsigned |
| `TypeData(20).GuildIds` | | array, counted by `TypeData(20).GuildIds count` |
| `TypeData(20).GuildIds[]` | 64 | unsigned |
| `TypeData(20).ModelValues count` | 6 | unsigned |
| `TypeData(20).ModelValues` | | array, counted by `TypeData(20).ModelValues count` |
| `TypeData(20).ModelValues[]` | 32 | float |
| `TypeData(20).PvpFlags` | 3 | unsigned |
| `TypeData(20).PremiumTier` | 8 | unsigned |
| `TypeData(20).TitleId` | 14 | unsigned |
| `TypeData(21)` | | when `UnitType` is 21 |
| `TypeData(21).Unknown0` | 18 | unsigned |
| `TypeData(22)` | | when `UnitType` is 22 |
| `TypeData(22).Name` | varies | wide string |
| `TypeData(22).Unknown1 count` | 8 | unsigned |
| `TypeData(22).Unknown1` | | array, counted by `TypeData(22).Unknown1 count` |
| `TypeData(22).Unknown1[].Unknown0` | 2 | unsigned |
| `TypeData(22).Unknown1[].Unknown1` | | the fields below |
| `TypeData(22).Unknown1[].Unknown1.Unknown0.X` | 32 | float |
| `TypeData(22).Unknown1[].Unknown1.Unknown0.Y` | 32 | float |
| `TypeData(22).Unknown1[].Unknown1.Unknown0.Z` | 32 | float |
| `TypeData(22).Unknown1[].Unknown2` | | the fields below |
| `TypeData(22).Unknown1[].Unknown2.Unknown0.X` | 32 | float |
| `TypeData(22).Unknown1[].Unknown2.Unknown0.Y` | 32 | float |
| `TypeData(22).Unknown1[].Unknown2.Unknown0.Z` | 32 | float |
| `TypeData(22).Unknown1[].Unknown3` | 32 | float |
| `TypeData(23)` | | when `UnitType` is 23 |
| `TypeData(23).Unknown0` | 64 | unsigned |
| `TypeData(23).Unknown1` | 14 | unsigned |
| `TypeData(23).Name` | varies | wide string |
| `TypeData(23).RaceId` | 5 | unsigned |
| `TypeData(23).ClassId` | 5 | unsigned |
| `TypeData(23).Gender` | 2 | unsigned |
| `TypeData(23).GroupId` | 64 | unsigned |
| `TypeData(23).GuildName` | varies | wide string |
| `TypeData(23).GuildType` | 4 | unsigned |
| `TypeData(23).GuildIds count` | 5 | unsigned |
| `TypeData(23).GuildIds` | | array, counted by `TypeData(23).GuildIds count` |
| `TypeData(23).GuildIds[]` | 64 | unsigned |
| `TypeData(23).BoneValues count` | 6 | unsigned |
| `TypeData(23).BoneValues` | | array, counted by `TypeData(23).BoneValues count` |
| `TypeData(23).BoneValues[]` | 32 | float |
| `TypeData(23).TitleId` | 14 | unsigned |
| `TypeData(24)` | | when `UnitType` is 24 |
| `TypeData(24).CreatureId` | 18 | unsigned |
| `TypeData(24).OwnerUnitId` | 32 | unsigned |
| `TypeData(24).Unknown2` | 15 | unsigned |
| `TypeData(24).FallbackName` | varies | wide string |
| `TypeData(25)` | | when `UnitType` is 25 |
| `TypeData(25).CreatureId` | 18 | unsigned |
| `TypeData(25).OwnerUnitId` | 32 | unsigned |
| `TypeData(25).Unknown2` | 15 | unsigned |
| `TypeData(26)` | | when `UnitType` is 26 |
| `TypeData(26).Unknown0` | 1 | unsigned |
| `TypeData(27)` | | when `UnitType` is 27 |
| `TypeData(27).CreatureId` | 18 | unsigned |
| `TypeData(27).OwnerUnitId` | 32 | unsigned |
| `TypeData(27).Name` | varies | wide string |
| `TypeData(28)` | | when `UnitType` is 28 |
| `TypeData(28).Unknown0` | 1 | unsigned |
| `TypeData(29)` | | when `UnitType` is 29 |
| `TypeData(29).CreatureId` | 18 | unsigned |
| `TypeData(29).OwnerUnitId` | 32 | unsigned |
| `TypeData(30)` | | when `UnitType` is 30 |
| `TypeData(30).CreatureId` | 18 | unsigned |
| `TypeData(31)` | | when `UnitType` is 31 |
| `TypeData(31).CreatureId` | 18 | unsigned |
| `TypeData(31).OwnerUnitId` | 32 | unsigned |
| `TypeData(31).AttachmentItemDisplayId` | 32 | unsigned |
| `TypeData(32)` | | when `UnitType` is 32 |
| `TypeData(32).CreatureId` | 18 | unsigned |
| `TypeData(32).ObjectiveIndex` | 8 | unsigned |
| `TypeData(33)` | | when `UnitType` is 33 |
| `TypeData(33).CreatureId` | 18 | unsigned |
| `TypeData(34)` | | when `UnitType` is 34 |
| `TypeData(34).CreatureId` | 18 | unsigned |
| `TypeData(34).PlotWorldSocketId` | 14 | unsigned |
| `TypeData(35)` | | when `UnitType` is 35 |
| `TypeData(35).CreatureId` | 18 | unsigned |
| `TypeData(35).PlotWorldSocketId` | 14 | unsigned |
| `TypeData(36)` | | when `UnitType` is 36 |
| `TypeData(36).CreatureId` | 18 | unsigned |
| `TypeData(36).TaggerUnitIds count` | 16 | unsigned |
| `TypeData(36).TaggerUnitIds` | | array, counted by `TypeData(36).TaggerUnitIds count` |
| `TypeData(36).TaggerUnitIds[].UnitId` | 32 | unsigned |
| `Unknown3Bit0` | 1 | unsigned |
| `Unknown3Bit1` | 1 | unsigned |
| `IsVendor` | 1 | unsigned |
| `Unknown3Bit3` | 1 | unsigned |
| `Unknown3Bit4` | 1 | unsigned |
| `Unknown3Bit5` | 1 | unsigned |
| `Unknown3Bit6` | 1 | unsigned |
| `Unknown3Bit7` | 1 | unsigned |
| `Stats count` | 5 | unsigned |
| `Stats` | | array, counted by `Stats count` |
| `Stats[].Unknown0` | 5 | unsigned |
| `Stats[].Unknown1` | 2 | unsigned; selects `Stats[].Unknown2` |
| `Stats[].Unknown2` | | union, selected by `Stats[].Unknown1` |
| `Stats[].Unknown2(0)` | | when `Stats[].Unknown1` is 0 |
| `Stats[].Unknown2(0).Unknown0` | 32 | unsigned |
| `Stats[].Unknown2(1)` | | when `Stats[].Unknown1` is 1 |
| `Stats[].Unknown2(1).Unknown0` | 32 | float |
| `Stats[].Unknown2(2)` | | when `Stats[].Unknown1` is 2 |
| `Stats[].Unknown2(2).Unknown0` | 32 | unsigned |
| `Stats[].Unknown2(2).Unknown1` | 32 | unsigned |
| `SenderTime` | 32 | unsigned |
| `Commands count` | 5 | unsigned |
| `Commands` | | array, counted by `Commands count` |
| `Commands[].Unknown0` | 5 | unsigned; selects `Commands[].Unknown1` |
| `Commands[].Unknown1` | | union, selected by `Commands[].Unknown0` |
| `Commands[].Unknown1(0)` | | when `Commands[].Unknown0` is 0 |
| `Commands[].Unknown1(0).Time` | 32 | unsigned |
| `Commands[].Unknown1(1)` | | when `Commands[].Unknown0` is 1 |
| `Commands[].Unknown1(1).PlatformUnitId` | 32 | unsigned |
| `Commands[].Unknown1(2)` | | when `Commands[].Unknown0` is 2 |
| `Commands[].Unknown1(2).Position.X` | 32 | float |
| `Commands[].Unknown1(2).Position.Y` | 32 | float |
| `Commands[].Unknown1(2).Position.Z` | 32 | float |
| `Commands[].Unknown1(2).Blend` | 1 | unsigned |
| `Commands[].Unknown1(3)` | | when `Commands[].Unknown0` is 3 |
| `Commands[].Unknown1(3).Count` | 10 | unsigned; counts `Commands[].Unknown1(3).Times`, `Commands[].Unknown1(3).Positions` |
| `Commands[].Unknown1(3).Times` | | array, counted by `Commands[].Unknown1(3).Count` |
| `Commands[].Unknown1(3).Times[]` | 32 | unsigned |
| `Commands[].Unknown1(3).Positions` | | array, counted by `Commands[].Unknown1(3).Count` |
| `Commands[].Unknown1(3).Positions[].X` | 32 | float |
| `Commands[].Unknown1(3).Positions[].Y` | 32 | float |
| `Commands[].Unknown1(3).Positions[].Z` | 32 | float |
| `Commands[].Unknown1(3).Interpolation` | 2 | unsigned |
| `Commands[].Unknown1(3).Offset` | 32 | unsigned |
| `Commands[].Unknown1(3).Blend` | 1 | unsigned |
| `Commands[].Unknown1(4)` | | when `Commands[].Unknown0` is 4 |
| `Commands[].Unknown1(4).Points count` | 10 | unsigned |
| `Commands[].Unknown1(4).Points` | | array, counted by `Commands[].Unknown1(4).Points count` |
| `Commands[].Unknown1(4).Points[].X` | 32 | float |
| `Commands[].Unknown1(4).Points[].Y` | 32 | float |
| `Commands[].Unknown1(4).Points[].Z` | 32 | float |
| `Commands[].Unknown1(4).Speed` | 16 | packed float |
| `Commands[].Unknown1(4).Interpolation` | 2 | unsigned |
| `Commands[].Unknown1(4).PlaybackMode` | 4 | unsigned |
| `Commands[].Unknown1(4).Offset` | 32 | unsigned |
| `Commands[].Unknown1(4).Blend` | 1 | unsigned |
| `Commands[].Unknown1(5)` | | when `Commands[].Unknown0` is 5 |
| `Commands[].Unknown1(5).SplineId` | 32 | unsigned |
| `Commands[].Unknown1(5).Unknown1` | 32 | float |
| `Commands[].Unknown1(5).Unknown2` | 32 | float |
| `Commands[].Unknown1(5).Unknown3.X` | 16 | packed float |
| `Commands[].Unknown1(5).Unknown3.Y` | 16 | packed float |
| `Commands[].Unknown1(5).Unknown3.Z` | 16 | packed float |
| `Commands[].Unknown1(5).Unknown4` | 4 | unsigned |
| `Commands[].Unknown1(5).Unknown5` | 32 | unsigned |
| `Commands[].Unknown1(5).Blend` | 1 | unsigned |
| `Commands[].Unknown1(5).Unknown7` | 1 | unsigned |
| `Commands[].Unknown1(5).Unknown8` | 1 | unsigned |
| `Commands[].Unknown1(6)` | | when `Commands[].Unknown0` is 6 |
| `Commands[].Unknown1(6).SplineIds count` | 10 | unsigned |
| `Commands[].Unknown1(6).SplineIds` | | array, counted by `Commands[].Unknown1(6).SplineIds count` |
| `Commands[].Unknown1(6).SplineIds[]` | 32 | unsigned |
| `Commands[].Unknown1(6).Unknown1` | 16 | packed float |
| `Commands[].Unknown1(6).Unknown2` | 32 | float |
| `Commands[].Unknown1(6).Unknown3` | 32 | float |
| `Commands[].Unknown1(6).Unknown4` | 32 | float |
| `Commands[].Unknown1(6).Unknown5.X` | 16 | packed float |
| `Commands[].Unknown1(6).Unknown5.Y` | 16 | packed float |
| `Commands[].Unknown1(6).Unknown5.Z` | 16 | packed float |
| `Commands[].Unknown1(6).Unknown6` | 4 | unsigned |
| `Commands[].Unknown1(6).Unknown7` | 32 | unsigned |
| `Commands[].Unknown1(6).Unknown8` | 32 | unsigned |
| `Commands[].Unknown1(6).Blend` | 1 | unsigned |
| `Commands[].Unknown1(6).Unknown10` | 1 | unsigned |
| `Commands[].Unknown1(7)` | | when `Commands[].Unknown0` is 7 |
| `Commands[].Unknown1(7).TargetPosition.X` | 32 | float |
| `Commands[].Unknown1(7).TargetPosition.Y` | 32 | float |
| `Commands[].Unknown1(7).TargetPosition.Z` | 32 | float |
| `Commands[].Unknown1(7).StartPosition.X` | 32 | float |
| `Commands[].Unknown1(7).StartPosition.Y` | 32 | float |
| `Commands[].Unknown1(7).StartPosition.Z` | 32 | float |
| `Commands[].Unknown1(7).FlightTime` | 32 | unsigned |
| `Commands[].Unknown1(7).Gravity` | 32 | float |
| `Commands[].Unknown1(7).Offset` | 32 | unsigned |
| `Commands[].Unknown1(7).Blend` | 1 | unsigned |
| `Commands[].Unknown1(8)` | | when `Commands[].Unknown0` is 8 |
| `Commands[].Unknown1(8).Velocity.X` | 16 | packed float |
| `Commands[].Unknown1(8).Velocity.Y` | 16 | packed float |
| `Commands[].Unknown1(8).Velocity.Z` | 16 | packed float |
| `Commands[].Unknown1(8).Blend` | 1 | unsigned |
| `Commands[].Unknown1(9)` | | when `Commands[].Unknown0` is 9 |
| `Commands[].Unknown1(9).Count` | 10 | unsigned; counts `Commands[].Unknown1(9).Unknown1`, `Commands[].Unknown1(9).Velocities` |
| `Commands[].Unknown1(9).Unknown1` | | array, counted by `Commands[].Unknown1(9).Count` |
| `Commands[].Unknown1(9).Unknown1[]` | 32 | unsigned |
| `Commands[].Unknown1(9).Velocities` | | array, counted by `Commands[].Unknown1(9).Count` |
| `Commands[].Unknown1(9).Velocities[].X` | 16 | packed float |
| `Commands[].Unknown1(9).Velocities[].Y` | 16 | packed float |
| `Commands[].Unknown1(9).Velocities[].Z` | 16 | packed float |
| `Commands[].Unknown1(9).Unknown3` | 2 | unsigned |
| `Commands[].Unknown1(9).Unknown4` | 32 | unsigned |
| `Commands[].Unknown1(9).Blend` | 1 | unsigned |
| `Commands[].Unknown1(10)` | | when `Commands[].Unknown0` is 10 |
| `Commands[].Unknown1(10).Blend` | 1 | unsigned |
| `Commands[].Unknown1(11)` | | when `Commands[].Unknown0` is 11 |
| `Commands[].Unknown1(11).CommandedVelocity.X` | 16 | packed float |
| `Commands[].Unknown1(11).CommandedVelocity.Y` | 16 | packed float |
| `Commands[].Unknown1(11).CommandedVelocity.Z` | 16 | packed float |
| `Commands[].Unknown1(11).Blend` | 1 | unsigned |
| `Commands[].Unknown1(12)` | | when `Commands[].Unknown0` is 12 |
| `Commands[].Unknown1(12).Count` | 10 | unsigned; counts `Commands[].Unknown1(12).Unknown1`, `Commands[].Unknown1(12).CommandedVelocities` |
| `Commands[].Unknown1(12).Unknown1` | | array, counted by `Commands[].Unknown1(12).Count` |
| `Commands[].Unknown1(12).Unknown1[]` | 32 | unsigned |
| `Commands[].Unknown1(12).CommandedVelocities` | | array, counted by `Commands[].Unknown1(12).Count` |
| `Commands[].Unknown1(12).CommandedVelocities[].X` | 16 | packed float |
| `Commands[].Unknown1(12).CommandedVelocities[].Y` | 16 | packed float |
| `Commands[].Unknown1(12).CommandedVelocities[].Z` | 16 | packed float |
| `Commands[].Unknown1(12).Unknown3` | 2 | unsigned |
| `Commands[].Unknown1(12).Unknown4` | 32 | unsigned |
| `Commands[].Unknown1(12).Blend` | 1 | unsigned |
| `Commands[].Unknown1(13)` | | when `Commands[].Unknown0` is 13 |
| `Commands[].Unknown1(13).Blend` | 1 | unsigned |
| `Commands[].Unknown1(14)` | | when `Commands[].Unknown0` is 14 |
| `Commands[].Unknown1(14).Rotation.X` | 32 | float |
| `Commands[].Unknown1(14).Rotation.Y` | 32 | float |
| `Commands[].Unknown1(14).Rotation.Z` | 32 | float |
| `Commands[].Unknown1(14).Blend` | 1 | unsigned |
| `Commands[].Unknown1(15)` | | when `Commands[].Unknown0` is 15 |
| `Commands[].Unknown1(15).Count` | 10 | unsigned; counts `Commands[].Unknown1(15).Times`, `Commands[].Unknown1(15).Rotations` |
| `Commands[].Unknown1(15).Times` | | array, counted by `Commands[].Unknown1(15).Count` |
| `Commands[].Unknown1(15).Times[]` | 32 | unsigned |
| `Commands[].Unknown1(15).Rotations` | | array, counted by `Commands[].Unknown1(15).Count` |
| `Commands[].Unknown1(15).Rotations[].X` | 32 | float |
| `Commands[].Unknown1(15).Rotations[].Y` | 32 | float |
| `Commands[].Unknown1(15).Rotations[].Z` | 32 | float |
| `Commands[].Unknown1(15).Unknown3` | 2 | unsigned |
| `Commands[].Unknown1(15).Offset` | 32 | unsigned |
| `Commands[].Unknown1(15).Blend` | 1 | unsigned |
| `Commands[].Unknown1(16)` | | when `Commands[].Unknown0` is 16 |
| `Commands[].Unknown1(16).SplineId` | 32 | unsigned |
| `Commands[].Unknown1(16).Unknown1` | 16 | packed float |
| `Commands[].Unknown1(16).Unknown2` | 32 | float |
| `Commands[].Unknown1(16).Unknown3` | 4 | unsigned |
| `Commands[].Unknown1(16).Unknown4` | 32 | unsigned |
| `Commands[].Unknown1(16).Blend` | 1 | unsigned |
| `Commands[].Unknown1(16).Unknown6` | 1 | unsigned |
| `Commands[].Unknown1(17)` | | when `Commands[].Unknown0` is 17 |
| `Commands[].Unknown1(17).SplineIds count` | 10 | unsigned |
| `Commands[].Unknown1(17).SplineIds` | | array, counted by `Commands[].Unknown1(17).SplineIds count` |
| `Commands[].Unknown1(17).SplineIds[]` | 32 | unsigned |
| `Commands[].Unknown1(17).Unknown1` | 16 | packed float |
| `Commands[].Unknown1(17).Unknown2` | 32 | float |
| `Commands[].Unknown1(17).Unknown3` | 32 | float |
| `Commands[].Unknown1(17).Unknown4` | 32 | float |
| `Commands[].Unknown1(17).Unknown5` | 4 | unsigned |
| `Commands[].Unknown1(17).Unknown6` | 32 | unsigned |
| `Commands[].Unknown1(17).Unknown7` | 32 | unsigned |
| `Commands[].Unknown1(17).Blend` | 1 | unsigned |
| `Commands[].Unknown1(18)` | | when `Commands[].Unknown0` is 18 |
| `Commands[].Unknown1(18).UnitId` | 32 | unsigned |
| `Commands[].Unknown1(18).Blend` | 1 | unsigned |
| `Commands[].Unknown1(19)` | | when `Commands[].Unknown0` is 19 |
| `Commands[].Unknown1(19).Position.X` | 32 | float |
| `Commands[].Unknown1(19).Position.Y` | 32 | float |
| `Commands[].Unknown1(19).Position.Z` | 32 | float |
| `Commands[].Unknown1(19).Blend` | 1 | unsigned |
| `Commands[].Unknown1(20)` | | when `Commands[].Unknown0` is 20 |
| `Commands[].Unknown1(20).Rotation.X` | 32 | float |
| `Commands[].Unknown1(20).Rotation.Y` | 32 | float |
| `Commands[].Unknown1(20).Rotation.Z` | 32 | float |
| `Commands[].Unknown1(20).Duration` | 32 | unsigned |
| `Commands[].Unknown1(20).SpinRate` | 16 | packed float |
| `Commands[].Unknown1(20).Offset` | 32 | unsigned |
| `Commands[].Unknown1(20).Blend` | 1 | unsigned |
| `Commands[].Unknown1(21)` | | when `Commands[].Unknown0` is 21 |
| `Commands[].Unknown1(21).Blend` | 1 | unsigned |
| `Commands[].Unknown1(22)` | | when `Commands[].Unknown0` is 22 |
| `Commands[].Unknown1(22).Unknown0` | 16 | packed float |
| `Commands[].Unknown1(22).Blend` | 1 | unsigned |
| `Commands[].Unknown1(23)` | | when `Commands[].Unknown0` is 23 |
| `Commands[].Unknown1(23).Count` | 8 | unsigned; counts `Commands[].Unknown1(23).Unknown1`, `Commands[].Unknown1(23).Unknown2` |
| `Commands[].Unknown1(23).Unknown1` | | array, counted by `Commands[].Unknown1(23).Count` |
| `Commands[].Unknown1(23).Unknown1[]` | 32 | unsigned |
| `Commands[].Unknown1(23).Unknown2` | | array, counted by `Commands[].Unknown1(23).Count` |
| `Commands[].Unknown1(23).Unknown2[]` | 16 | packed float |
| `Commands[].Unknown1(23).Unknown3` | 2 | unsigned |
| `Commands[].Unknown1(23).Unknown4` | 32 | unsigned |
| `Commands[].Unknown1(23).Blend` | 1 | unsigned |
| `Commands[].Unknown1(24)` | | when `Commands[].Unknown0` is 24 |
| `Commands[].Unknown1(24).State` | 32 | unsigned |
| `Commands[].Unknown1(25)` | | when `Commands[].Unknown0` is 25 |
| `Commands[].Unknown1(25).Count` | 8 | unsigned; counts `Commands[].Unknown1(25).Unknown1`, `Commands[].Unknown1(25).States` |
| `Commands[].Unknown1(25).Unknown1` | | array, counted by `Commands[].Unknown1(25).Count` |
| `Commands[].Unknown1(25).Unknown1[]` | 32 | unsigned |
| `Commands[].Unknown1(25).States` | | array, counted by `Commands[].Unknown1(25).Count` |
| `Commands[].Unknown1(25).States[]` | 32 | unsigned |
| `Commands[].Unknown1(25).Unknown3` | 32 | unsigned |
| `Commands[].Unknown1(26)` | | when `Commands[].Unknown0` is 26 |
| `Commands[].Unknown1(26).Unknown0` | 1 | unsigned |
| `Commands[].Unknown1(27)` | | when `Commands[].Unknown0` is 27 |
| `Commands[].Unknown1(27).Mode` | 32 | unsigned |
| `Commands[].Unknown1(28)` | | when `Commands[].Unknown0` is 28 |
| `Commands[].Unknown1(28).Count` | 8 | unsigned; counts `Commands[].Unknown1(28).Unknown1`, `Commands[].Unknown1(28).Modes` |
| `Commands[].Unknown1(28).Unknown1` | | array, counted by `Commands[].Unknown1(28).Count` |
| `Commands[].Unknown1(28).Unknown1[]` | 32 | unsigned |
| `Commands[].Unknown1(28).Modes` | | array, counted by `Commands[].Unknown1(28).Count` |
| `Commands[].Unknown1(28).Modes[]` | 32 | unsigned |
| `Commands[].Unknown1(28).Unknown3` | 32 | unsigned |
| `Commands[].Unknown1(29)` | | when `Commands[].Unknown0` is 29 |
| `Commands[].Unknown1(29).Unknown0` | 1 | unsigned |
| `Properties count` | 8 | unsigned |
| `Properties` | | array, counted by `Properties count` |
| `Properties[].Id` | 8 | unsigned |
| `Properties[].Unknown1` | 32 | float |
| `Properties[].Value` | 32 | float |
| `Items count` | 7 | unsigned |
| `Items` | | array, counted by `Items count` |
| `Items[].Slot` | 7 | unsigned |
| `Items[].DisplayId` | 15 | unsigned |
| `Items[].ColorSetId` | 14 | unsigned |
| `Items[].Color` | 32 | unsigned |
| `Spells count` | 9 | unsigned |
| `Spells` | | array, counted by `Spells count` |
| `Spells[].CasterUnitId` | 32 | unsigned |
| `Spells[].SecondUnitId` | 32 | unsigned |
| `Spells[].CastId` | 32 | unsigned |
| `Spells[].Spell4Id` | 18 | unsigned |
| `Spells[].Unknown4` | 1 | unsigned |
| `Spells[].Targets count` | 32 | unsigned |
| `Spells[].Targets` | | array, counted by `Spells[].Targets count` |
| `Spells[].Targets[].UnitId` | 32 | unsigned |
| `Spells[].Targets[].Unknown1` | 8 | unsigned |
| `Spells[].Targets[].Unknown2` | 8 | unsigned |
| `Spells[].Targets[].StackCount` | 16 | unsigned |
| `Spells[].Targets[].Unknown4` | 4 | unsigned |
| `Spells[].Targets[].Effects count` | 8 | unsigned |
| `Spells[].Targets[].Effects` | | array, counted by `Spells[].Targets[].Effects count` |
| `Spells[].Targets[].Effects[].Spell4EffectId` | 19 | unsigned |
| `Spells[].Targets[].Effects[].EffectUniqueId` | 32 | unsigned |
| `Spells[].Targets[].Effects[].Delay` | 32 | unsigned |
| `Spells[].Targets[].Effects[].Unknown3` | 32 | unsigned |
| `Spells[].Targets[].Effects[].Unknown4` | 2 | unsigned; selects `Spells[].Targets[].Effects[].Unknown5` |
| `Spells[].Targets[].Effects[].Unknown5` | | union, selected by `Spells[].Targets[].Effects[].Unknown4` |
| `Spells[].Targets[].Effects[].Unknown5(0)` | | when `Spells[].Targets[].Effects[].Unknown4` is 0 |
| `Spells[].Targets[].Effects[].Unknown5(0).Unknown0` | 1 | unsigned |
| `Spells[].Targets[].Effects[].Unknown5(1)` | | when `Spells[].Targets[].Effects[].Unknown4` is 1 |
| `Spells[].Targets[].Effects[].Unknown5(1).Unknown0` | | the fields below |
| `Spells[].Targets[].Effects[].Unknown5(1).Unknown0.Unknown0` | 32 | unsigned |
| `Spells[].Targets[].Effects[].Unknown5(1).Unknown0.Unknown1` | 32 | unsigned |
| `Spells[].Targets[].Effects[].Unknown5(1).Unknown0.Unknown2` | 32 | unsigned |
| `Spells[].Targets[].Effects[].Unknown5(1).Unknown0.Unknown3` | 32 | unsigned |
| `Spells[].Targets[].Effects[].Unknown5(1).Unknown0.Amount` | 32 | unsigned |
| `Spells[].Targets[].Effects[].Unknown5(1).Unknown0.Unknown5` | 32 | unsigned |
| `Spells[].Targets[].Effects[].Unknown5(1).Unknown0.Unknown6` | 32 | unsigned |
| `Spells[].Targets[].Effects[].Unknown5(1).Unknown0.TargetKilled` | 1 | unsigned |
| `Spells[].Targets[].Effects[].Unknown5(1).Unknown0.CombatResult` | 4 | unsigned |
| `Spells[].Targets[].Effects[].Unknown5(1).Unknown0.Unknown9` | 3 | unsigned |
| `Spells[].Targets[].Effects[].Unknown5(1).Unknown0.MultiHits count` | 8 | unsigned |
| `Spells[].Targets[].Effects[].Unknown5(1).Unknown0.MultiHits` | | array, counted by `Spells[].Targets[].Effects[].Unknown5(1).Unknown0.MultiHits count` |
| `Spells[].Targets[].Effects[].Unknown5(1).Unknown0.MultiHits[].Unknown0` | 32 | unsigned |
| `Spells[].Targets[].Effects[].Unknown5(1).Unknown0.MultiHits[].Unknown1` | 32 | unsigned |
| `Spells[].Targets[].Effects[].Unknown5(1).Unknown0.MultiHits[].Unknown2` | 32 | unsigned |
| `Spells[].Targets[].Effects[].Unknown5(1).Unknown0.MultiHits[].Unknown3` | 32 | unsigned |
| `Spells[].Targets[].Effects[].Unknown5(1).Unknown0.MultiHits[].Unknown4` | 32 | unsigned |
| `Spells[].Targets[].Effects[].Unknown5(1).Unknown0.MultiHits[].Unknown5` | 32 | unsigned |
| `Spells[].Targets[].Effects[].Unknown5(1).Unknown0.MultiHits[].Unknown6` | 32 | unsigned |
| `Spells[].Targets[].Effects[].Unknown5(1).Unknown0.MultiHits[].Unknown7` | 3 | unsigned |
| `Spells[].Unknown6 count` | 8 | unsigned |
| `Spells[].Unknown6` | | array, counted by `Spells[].Unknown6 count` |
| `Spells[].Unknown6[].Unknown0` | 32 | unsigned |
| `Spells[].Unknown6[].Unknown1` | 8 | unsigned |
| `Spells[].Unknown6[].Unknown2` | | the fields below |
| `Spells[].Unknown6[].Unknown2.Unknown0.X` | 32 | float |
| `Spells[].Unknown6[].Unknown2.Unknown0.Y` | 32 | float |
| `Spells[].Unknown6[].Unknown2.Unknown0.Z` | 32 | float |
| `Spells[].Unknown6[].Unknown3` | 32 | float |
| `Spells[].Unknown6[].Unknown4` | 32 | unsigned |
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
| `Spells[].Unknown7[].Unknown5` | 32 | unsigned |
| `SpellId` | 32 | unsigned |
| `FactionId` | 14 | unsigned |
| `BaseFactionId` | 14 | unsigned |
| `TaggedByUnitId` | 32 | unsigned |
| `TaggedByGroupId` | 64 | unsigned |
| `VendorPrerequisite` | | the fields below |
| `VendorPrerequisite.Unknown0` | 2 | unsigned; selects `VendorPrerequisite.Unknown1` |
| `VendorPrerequisite.Unknown1` | | union, selected by `VendorPrerequisite.Unknown0` |
| `VendorPrerequisite.Unknown1(0)` | | when `VendorPrerequisite.Unknown0` is 0 |
| `VendorPrerequisite.Unknown1(0).Unknown0` | 1 | unsigned |
| `VendorPrerequisite.Unknown1(1)` | | when `VendorPrerequisite.Unknown0` is 1 |
| `VendorPrerequisite.Unknown1(1).PrerequisiteId` | 17 | unsigned |
| `DecorIdentity` | | the fields below |
| `DecorIdentity.Unknown0` | 2 | unsigned; selects `DecorIdentity.Unknown1` |
| `DecorIdentity.Unknown1` | | union, selected by `DecorIdentity.Unknown0` |
| `DecorIdentity.Unknown1(0)` | | when `DecorIdentity.Unknown0` is 0 |
| `DecorIdentity.Unknown1(0).Unknown0` | 1 | unsigned |
| `DecorIdentity.Unknown1(1)` | | when `DecorIdentity.Unknown0` is 1 |
| `DecorIdentity.Unknown1(1).Unknown0` | 64 | unsigned |
| `DecorIdentity.Unknown1(1).PlotWorldSocketId` | 14 | unsigned |
| `Cluster` | | the fields below |
| `Cluster.Unknown0` | 2 | unsigned; selects `Cluster.Unknown1` |
| `Cluster.Unknown1` | | union, selected by `Cluster.Unknown0` |
| `Cluster.Unknown1(0)` | | when `Cluster.Unknown0` is 0 |
| `Cluster.Unknown1(0).Unknown0` | 1 | unsigned |
| `Cluster.Unknown1(1)` | | when `Cluster.Unknown0` is 1 |
| `Cluster.Unknown1(1).ClusterId` | 32 | unsigned |
| `Cluster.Unknown1(1).Unknown1` | 18 | unsigned |
| `Unknown18` | 14 | unsigned |
| `DisplayInfoId` | 17 | unsigned |
| `OutfitInfoId` | 15 | unsigned |

The client ignores a create for an id it already has, and that unit keeps what it had. Among the units it refuses are a unit whose type (`UnitType`) is 21, 26 or 28, a unit with a command it cannot apply, a unit that names a creature the client does not have unless its type is 10 or 16, a type-20 unit whose `CharacterId` or `RealmId` is 0 or whose `RaceId` is above 17, and a type-23 unit whose `RaceId` is above 17. The player's unit comes from this message before `PlayerUnit` names it, and the client refuses that `PlayerUnit` unless `BaseFactionId` is an id in the client's Faction2 table. If `MovementControl` named the id before the unit existed, the client takes control of the unit as it creates it.

### `0x0355` UnitDestroyed

Destroys a unit.

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x0355` | to client | purpose | |

| Field | Bits | Encoding |
|---|---|---|
| `UnitId` | 32 | unsigned |
| `Unknown1` | 1 | unsigned |

### `0x037F` UnitEmote

Plays an emote on another unit.

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x037F` | to client | purpose | |

| Field | Bits | Encoding |
|---|---|---|
| `EmoteId` | 14 | unsigned |
| `Seed` | 32 | unsigned |
| `UnitId` | 32 | unsigned |
| `TargetUnitId` | 32 | unsigned |
| `HasTarget` | 1 | unsigned |
| `Unknown5` | 1 | unsigned |

### `0x04D4` UnitGuildsChanged

Sets the guilds a unit belongs to.

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x04D4` | to client | fields | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `UnitId` | 32 | unsigned | The unit, by unit id. |
| `GuildIds count` | 8 | unsigned | |
| `GuildIds` | | array, counted by `GuildIds count` | The unit's guilds, by their ids within the realm. |
| `GuildIds[]` | 64 | unsigned | |

The client raises UnitMemberOfGuildChange.

### `0x0553` InspectResponse

Answers an `InspectRequest` with a unit's equipped items.

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x0553` | to client | purpose | |

| Field | Bits | Encoding |
|---|---|---|
| `UnitId` | 32 | unsigned |
| `Items count` | 5 | unsigned |
| `Items` | | array, counted by `Items count` |
| `Items[].ItemId` | 64 | unsigned |
| `Items[].MakerCharacterId` | 64 | unsigned |
| `Items[].Item2Id` | 18 | unsigned |
| `Items[].Location` | | the fields below |
| `Items[].Location.Location` | 9 | unsigned |
| `Items[].Location.Slot` | 32 | unsigned |
| `Items[].StackCount` | 32 | unsigned |
| `Items[].Charges` | 32 | unsigned |
| `Items[].Unknown6` | 64 | unsigned |
| `Items[].Unknown7Bits0To2` | 3 | unsigned |
| `Items[].Unknown7Bits3To5` | 3 | unsigned |
| `Items[].Unknown7Bit6` | 1 | unsigned |
| `Items[].RuneSlotElements[0]` | 3 | unsigned |
| `Items[].RuneSlotElements[1]` | 3 | unsigned |
| `Items[].RuneSlotElements[2]` | 3 | unsigned |
| `Items[].RuneSlotElements[3]` | 3 | unsigned |
| `Items[].RuneSlotElements[4]` | 3 | unsigned |
| `Items[].RuneSlotElements[5]` | 3 | unsigned |
| `Items[].RuneSlotElements[6]` | 3 | unsigned |
| `Items[].RuneSlotElements[7]` | 3 | unsigned |
| `Items[].Unknown7Bit31` | 1 | unsigned |
| `Items[].CompletedImbuements` | 4 | unsigned |
| `Items[].Unknown8Bits4To13` | 10 | unsigned |
| `Items[].Unknown8Bits14To23` | 10 | unsigned |
| `Items[].Unknown8Bits24To33` | 10 | unsigned |
| `Items[].Unknown8Bits34To63` | 30 | unsigned |
| `Items[].Durability` | 32 | float |
| `Items[].Unknown10` | 32 | unsigned |
| `Items[].Flags` | 8 | unsigned |
| `Items[].ReturnTimeRemainingMs` | 32 | unsigned |
| `Items[].DurationRemainingMs` | 32 | unsigned |
| `Items[].SoulboundTradeTimeRemainingMs` | 32 | unsigned |
| `Items[].ReturnPrices[0]` | | the fields below |
| `Items[].ReturnPrices[0].Unknown0` | 3 | unsigned |
| `Items[].ReturnPrices[0].Amount` | 32 | unsigned |
| `Items[].ReturnPrices[0].Unknown2` | 32 | unsigned |
| `Items[].ReturnPrices[1]` | | the fields below |
| `Items[].ReturnPrices[1].Unknown0` | 3 | unsigned |
| `Items[].ReturnPrices[1].Amount` | 32 | unsigned |
| `Items[].ReturnPrices[1].Unknown2` | 32 | unsigned |
| `Items[].PowerCoreItem2Id` | 18 | unsigned |
| `Items[].Unknown17 count` | 3 | unsigned |
| `Items[].Unknown17` | | array, counted by `Items[].Unknown17 count` |
| `Items[].Unknown17[]` | 32 | unsigned |
| `Items[].RuneItemIds count` | 4 | unsigned |
| `Items[].RuneItemIds` | | array, counted by `Items[].RuneItemIds count` |
| `Items[].RuneItemIds[]` | 32 | unsigned |
| `Items[].SoulboundTradeAllowedTo count` | 6 | unsigned |
| `Items[].SoulboundTradeAllowedTo` | | array, counted by `Items[].SoulboundTradeAllowedTo count` |
| `Items[].SoulboundTradeAllowedTo[].RealmId` | 14 | unsigned |
| `Items[].SoulboundTradeAllowedTo[].Id` | 64 | unsigned |
| `Items[].ItemLevel` | 16 | unsigned |
| `Items[].Quality` | 8 | unsigned |
| `Items[].PrimeTier` | 8 | unsigned |

The client raises Inspect with the items, and averages their item levels into the unit's effective item level.

### `0x0568` ItemsSwapped

Swaps two items among the player's inventories.

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x0568` | to client | fields | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `First` | | the fields below | The first item and its slot. |
| `First.ItemId` | 64 | unsigned | The item, by id. |
| `First.Location` | 64 | unsigned | The slot: the inventory in bits 8 to 15, as `Location` holds it, and the slot within it in bits 0 to 7. |
| `Second` | | the fields below | The second item and its slot. |
| `Second.ItemId` | 64 | unsigned | The item, by id. |
| `Second.Location` | 64 | unsigned | The slot: the inventory in bits 8 to 15, as `Location` holds it, and the slot within it in bits 0 to 7. |

The client raises PlayerEquippedItemChanged for each equipped slot involved.

### `0x0569` ItemMoved

Moves an item among the player's inventories.

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x0569` | to client | fields | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `Placement` | | the fields below | The item and the slot it moves to. |
| `Placement.ItemId` | 64 | unsigned | The item, by id. |
| `Placement.Location` | 64 | unsigned | The slot: the inventory in bits 8 to 15, as `Location` holds it, and the slot within it in bits 0 to 7. |

The client raises PlayerEquippedItemChanged for an equipped slot the item leaves or enters.

### `0x0753` UnitSay

A unit says a line.

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x0753` | to client | purpose | |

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
| `UnitId` | 32 | unsigned |
| `Unknown2` | 1 | unsigned |
| `Unknown3` | 1 | unsigned |
| `Range` | 32 | float |

The client shows the line in a speech bubble and posts it on the NPCSay channel, or posts it on the Emote channel alone.

### `0x075C` UnitYell

A unit yells a line.

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x075C` | to client | purpose | |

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
| `UnitId` | 32 | unsigned |
| `CreatureId` | 18 | unsigned |
| `Range` | 32 | float |

The client posts the line on the NPCYell channel with a speech bubble, or under the creature's name when the unit is gone.

### `0x086F` VehiclePassengerAdded

Seats a passenger in a vehicle.

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x086F` | to client | purpose | |

| Field | Bits | Encoding |
|---|---|---|
| `VehicleUnitId` | 32 | unsigned |
| `Unknown1` | 2 | unsigned |
| `Unknown2` | 3 | unsigned |
| `PassengerUnitId` | 32 | unsigned |

### `0x0881` TetherUnitChanged

Sets the tether of the unit the client moves, or last moved: the unit it is tethered to.

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x0881` | to client | fields | layout confirmed |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `TetherUnitId` | 32 | unsigned | The unit tethered to, by unit id. |

The client keeps the id on the unit it moves, or last moved, and ignores the message while it has neither. That unit's controller looks the tethered unit up by this id and uses the unit it finds. When `MovementControl` hands control to another unit, the client carries the id over to it.

### `0x088A` UnitMiniMapMarkerChanged

Sets a unit's minimap marker.

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x088A` | to client | fields | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `UnitId` | 32 | unsigned | The unit, by unit id. |
| `MiniMapMarkerId` | 14 | unsigned | The unit's minimap marker, by id. Unit:GetMiniMapMarkers returns it, or else the minimap marker of the creature's TradeskillHarvestingInfo row for a tier the player knows. |

The client keeps the marker where it keeps `Unknown18` and raises UnitMiniMapMarkerChanged.

### `0x088C` UnitDeathStateChanged

Sets whether a unit is dead.

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x088C` | to client | fields | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `UnitId` | 32 | unsigned | The unit, by unit id. |
| `IsDead` | 1 | unsigned | Whether the unit is dead, as Unit:IsDead reports. |
| `Unknown2` | 5 | unsigned | The client gives this value no meaning. Its handler never reads it. |
| `Health` | 32 | unsigned | The health a unit the client controls takes on revival. The client applies it only when it is nonzero and the unit is alive and controlled, through the unit's health setter, whose value Unit:GetHealth reports. |

For a unit the client controls, a revival with a nonzero `Health` also sets the unit's health.

### `0x089B` UnitVehicleChanged

Sets the vehicle a unit is in.

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x089B` | to client | purpose | |

| Field | Bits | Encoding |
|---|---|---|
| `UnitId` | 32 | unsigned |
| `VehicleUnitId` | 32 | unsigned |
| `Unknown2` | 2 | unsigned |
| `Unknown3` | 3 | unsigned |

The client raises Mount when the unit is the player.

### `0x08A5` LootTaken

A unit takes an item from loot.

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x08A5` | to client | purpose | |

| Field | Bits | Encoding |
|---|---|---|
| `SourceUnitId` | 32 | unsigned |
| `LooterUnitId` | 32 | unsigned |
| `Unknown2` | | the fields below |
| `Unknown2.Unknown0` | 32 | unsigned |
| `Unknown2.Unknown1` | 32 | unsigned |
| `Unknown2.Unknown2` | 32 | unsigned |
| `Unknown2.Unknown3` | 32 | unsigned |
| `Unknown2.Unknown4` | 1 | unsigned |
| `Unknown2.Unknown5` | 1 | unsigned |
| `Unknown2.Unknown6` | 1 | unsigned |
| `Unknown2.Unknown7` | 1 | unsigned |
| `Unknown2.Unknown8` | 32 | unsigned |
| `Unknown2.Unknown9` | 64 | unsigned |
| `Unknown2.Unknown10` | 32 | unsigned |
| `Unknown2.Unknown11` | 32 | unsigned |
| `Unknown2.Unknown12 count` | 32 | unsigned |
| `Unknown2.Unknown12` | | array, counted by `Unknown2.Unknown12 count` |
| `Unknown2.Unknown12[].RealmId` | 14 | unsigned |
| `Unknown2.Unknown12[].Id` | 64 | unsigned |

The client raises LootTakenBy, and flies the item from the loot to the looter.

### `0x08A8` UnitCreatureChanged

Changes the creature a unit is, and its look.

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x08A8` | to client | purpose | |

| Field | Bits | Encoding |
|---|---|---|
| `UnitId` | 32 | unsigned |
| `CreatureId` | 18 | unsigned |
| `DisplayInfoId` | 17 | unsigned |
| `Unknown3` | 1 | unsigned |
| `Unknown4` | 1 | unsigned |

### `0x08B8` UnitPathTypeChanged

Sets a player unit's path.

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x08B8` | to client | fields | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `UnitId` | 32 | unsigned | The unit, by unit id. |
| `PathType` | 3 | unsigned | The path: Soldier 0, Settler 1, Scientist 2, Explorer 3. |

### `0x08C7` VehiclePassengerRemoved

Takes a passenger out of a vehicle.

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x08C7` | to client | fields | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `VehicleUnitId` | 32 | unsigned | The vehicle, by unit id. |
| `PassengerUnitId` | 32 | unsigned | The passenger, by unit id. |

The client raises Mount for the passenger.

### `0x08CC` UnitNameChanged

Renames a unit.

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x08CC` | to client | fields | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `UnitId` | 32 | unsigned | The unit, by unit id. |
| `Name` | varies | wide string | The unit's name; empty for its creature's name. |

The client raises UnitNameChanged.

### `0x08CF` Server08CF

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x08CF` | to client | unverified | layout confirmed |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned |
| `Unknown1` | 32 | unsigned |
| `Unknown2` | 1 | unsigned |

### `0x0905` UnitVisualsChanged

Changes a unit's look: its race, gender, creature, display, outfit and the items it shows.

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x0905` | to client | fields | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `UnitId` | 32 | unsigned | The unit, by unit id. |
| `Race` | 5 | unsigned | The unit's race. |
| `Gender` | 2 | unsigned | The unit's gender. |
| `CreatureId` | 18 | unsigned | The creature, a Creature2 table id. |
| `DisplayInfoId` | 17 | unsigned | The unit's look, a Creature2DisplayInfo table id. |
| `OutfitInfoId` | 15 | unsigned | The unit's outfit, as an id in the client's Creature2OutfitInfo table, or 0 for none. The client ignores an id the table lacks. |
| `Unknown6` | 32 | float | The client gives this value no meaning. |
| `IsTemporaryAppearance` | 1 | unsigned | Whether this look is laid over the unit's own. Set, the unit keeps its own race and gender, its own bone values stop applying, and a cinematic copy of the unit carries the look. Clear, the race and gender also become the unit's own. |
| `Items count` | 32 | unsigned | |
| `Items` | | array, counted by `Items count` | The items the unit shows, each giving one slot of its model its look and colour as `Items` does. |
| `Items[].Slot` | 7 | unsigned | The item slot, 0 to 71. |
| `Items[].DisplayId` | 15 | unsigned | The look to show in the slot, as an id in the ItemDisplay table. |
| `Items[].ColorSetId` | 14 | unsigned | A colour set, as an id in the ItemColorSet table. |
| `Items[].Color` | 32 | unsigned | The slot's colour: a top bit and three 10-bit channels below it, ramp indices which the client maps to DyeColorRamp rows by the table's ramp index. In the character list, 0 takes the whole colour from `ColorSetId`'s set and any other value is used as sent. On a unit, a colour with the top bit clear takes the whole colour from the set, or 0 when there is no set; with the top bit set, each channel left at 0 takes the set's when `ColorSetId` is not 0. On a unit, nothing reads bit 30. |

When the unit is the player, the client also raises AppearanceChanged.

### `0x0908` UnitTargetChanged

Sets a unit's target.

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x0908` | to client | purpose | |

| Field | Bits | Encoding |
|---|---|---|
| `UnitId` | 32 | unsigned |
| `TargetUnitId` | 32 | unsigned |
| `Unknown2` | 32 | unsigned |

The client raises TargetedByUnit or UnTargetedByUnit.

### `0x090A` Server090A

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x090A` | to client | unverified | layout confirmed |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned |
| `Unknown1` | 32 | unsigned |
| `Unknown2` | 32 | unsigned |

### `0x0931` UnitBonesChanged

Replaces a unit's bone values.

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x0931` | to client | fields | layout confirmed |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `UnitId` | 32 | unsigned | The unit, by unit id. |
| `BoneValues count` | 32 | unsigned | |
| `BoneValues` | | array, counted by `BoneValues count` | The unit's bone values, which replace its own. While the unit shows its own look, the client applies them to its model with the bone set of its race and gender, whose count they must match; the costume preview takes them too. |
| `BoneValues[]` | 32 | float | |

The client applies them to the unit's model while the unit shows its own look (`IsTemporaryAppearance` clear), the costume preview takes them, and a cinematic copy of the unit carries them. It raises no event.

### `0x0933` UnitItemVisualsChanged

Sets the look and colour of items a unit shows, slot by slot.

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x0933` | to client | fields | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `UnitId` | 32 | unsigned | The unit, by unit id. |
| `Items count` | 32 | unsigned | |
| `Items` | | array, counted by `Items count` | The items, each giving one slot of the unit's model its look and colour. |
| `Items[].Slot` | 7 | unsigned | The item slot, 0 to 71. |
| `Items[].DisplayId` | 15 | unsigned | The look to show in the slot, as an id in the ItemDisplay table. |
| `Items[].ColorSetId` | 14 | unsigned | A colour set, as an id in the ItemColorSet table. |
| `Items[].Color` | 32 | unsigned | The slot's colour: a top bit and three 10-bit channels below it, ramp indices which the client maps to DyeColorRamp rows by the table's ramp index. In the character list, 0 takes the whole colour from `ColorSetId`'s set and any other value is used as sent. On a unit, a colour with the top bit clear takes the whole colour from the set, or 0 when there is no set; with the top bit set, each channel left at 0 takes the set's when `ColorSetId` is not 0. On a unit, nothing reads bit 30. |

### `0x0934` UnitFactionChanged

Sets a unit's faction.

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x0934` | to client | fields | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `UnitId` | 32 | unsigned | The unit, by unit id. |
| `FactionId` | 14 | unsigned | The faction, a Faction2 table id. |

### `0x0935` UnitFloatStat

Sets one float stat on a unit, replacing its value.

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x0935` | to client | fields | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `UnitId` | 32 | unsigned | The unit's id. The client drops the message when it has no unit with this id. |
| `Stat` | | the fields below | The stat and its new value. |
| `Stat.Id` | 5 | unsigned | The stat, 0 to 31. The client keeps stats 1 to 9, 19 and 23 to 25 as floats (9 is dash energy, 2 endurance), and an integer stat sent here is set to 0. |
| `Stat.Value` | 32 | float | The stat's new value, which replaces the old one. |

For the player's dash energy (stat 9) or endurance (stat 2) the client also tells the add-ons. `UnitIntegerStat` is the same message with an integer value.

### `0x0938` UnitIntegerStat

Sets one integer stat on a unit, replacing its value.

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x0938` | to client | fields | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `UnitId` | 32 | unsigned | The unit's id. The client drops the message when it has no unit with this id. |
| `Stat` | | the fields below | The stat and its new value. |
| `Stat.Id` | 5 | unsigned | The stat, 0 to 31. The client keeps stats 10, 11, 15, 17, 20, 21, 22 and 26 as integers, and a float stat sent here is set to 0. Stat 10 is the level: the client raises UnitLevelChanged for any unit, and PlayerLevelChange for the player's unit. For stat 20 the client raises RefreshHealthShieldBar for the player's unit. Stat 21 is the interrupt armor. |
| `Stat.Value` | 32 | unsigned | The stat's new value, which replaces the old one. |

A float stat sent here is set to 0. `UnitFloatStat` is the same message with a float value.

### `0x0939` UnitNameTitleChanged

Sets a unit's name and title.

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x0939` | to client | fields | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `UnitId` | 32 | unsigned | The unit, by unit id. |
| `TitleId` | 14 | unsigned | The title, a CharacterTitle table id. |
| `CreatureId` | 18 | unsigned | A creature whose name the unit takes in place of `Name`, a Creature2 table id; 0 for none. |
| `Name` | varies | wide string | The unit's name, unless a creature gives one. |

### `0x093A` UnitPropertiesChanged

Sets values on a unit, each a base and a current value under a property id.

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x093A` | to client | purpose | |

| Field | Bits | Encoding |
|---|---|---|
| `UnitId` | 32 | unsigned |
| `Properties count` | 8 | unsigned |
| `Properties` | | array, counted by `Properties count` |
| `Properties[].Id` | 8 | unsigned |
| `Properties[].Unknown1` | 32 | float |
| `Properties[].Value` | 32 | float |

The client sets each entry as it sets those of `Properties`, and for the player's unit it then recomputes its property hash. An id above 196 ends the message there: the client sets no later entry and skips the recompute.

### `0x093B` Server093B

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x093B` | to client | unverified | layout confirmed |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned |
| `Unknown1` | 32 | unsigned |

### `0x093C` UnitStandStateChanged

Sets a unit's stand state.

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x093C` | to client | fields | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `UnitId` | 32 | unsigned | The unit, by unit id. |
| `StandState` | 4 | unsigned | The stand state. |
| `EmoteId` | 14 | unsigned | The emote the stand state comes from, an Emotes table id. |

### `0x093D` UnitVitalMaxChanged

Sets the maximum of one of a unit's vitals.

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x093D` | to client | purpose | |

| Field | Bits | Encoding |
|---|---|---|
| `UnitId` | 32 | unsigned |
| `Unknown1` | 5 | unsigned |
| `Unknown2` | 32 | float |
| `Max` | 32 | float |

## Client to server

### `0x00C3` StunBreakoutInput

Reports the direction keys pressed and held while the player breaks out of a stun.

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x00C3` | to server | fields | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `Pressed` | 8 | unsigned | The direction keys pressed since the last report. |
| `Held` | 8 | unsigned | The direction keys held now. |

The client sends it when the keys held change or a key was pressed, and counts the input toward breaking out when it matches the direction `StunBreakoutDirection` gave.

### `0x014E` Client014E

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x014E` | to server | unverified | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned |
| `Unknown1` | 1 | unsigned |

### `0x015A` Resurrect

Resurrects a unit, the player included, the way the player chose.

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x015A` | to server | fields | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `UnitId` | 32 | unsigned | The unit, by unit id. |
| `RezType` | 7 | unsigned | The way the player chose to resurrect. |
| `Unknown2` | 32 | unsigned | The client gives this value no meaning. Every caller the client ships passes 0, and the wake-here sender writes 0. |

### `0x0185` TargetSelect

Sets the player's target.

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x0185` | to server | fields | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `UnitId` | 32 | unsigned | The target, by unit id; 0 clears the target. |

The client sets the target itself before sending, and raises TargetUnitChanged.

### `0x037E` Emote

Tells the server of an emote the player played.

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x037E` | to server | purpose | |

| Field | Bits | Encoding |
|---|---|---|
| `EmoteId` | 14 | unsigned |
| `Seed` | 32 | unsigned |
| `TargetUnitId` | 32 | unsigned |
| `HasTarget` | 1 | unsigned |
| `Unknown4` | 1 | unsigned |

The client plays the emote before sending it.

### `0x0432` GroupMarkUnit

Places one of the group's target markers on a unit, or takes one off.

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x0432` | to server | fields | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `MarkerId` | 32 | unsigned | The marker, a TargetMarker table id. |
| `UnitId` | 32 | unsigned | The unit to mark, by unit id; 0 takes the marker off. |

The client sends it only when the player may mark targets in the group.

### `0x0552` InspectRequest

Asks for a unit's equipped items.

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x0552` | to server | fields | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `UnitId` | 32 | unsigned | The unit, by unit id. |

The server answers with `InspectResponse`.

### `0x07EA` UnitInteract

Interacts with a unit, opening the window its interaction calls for, such as the bank, the taxi map or the barber.

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x07EA` | to server | fields | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `UnitId` | 32 | unsigned | The unit, by unit id. |
| `Interaction` | 7 | unsigned | The kind of interaction, which picks the window the client opens. |

The client keeps the unit and the interaction, and closes the previous interaction's window.

## Where the code lives

| Piece | Path |
|---|---|
| Message declarations | `Source/NexusTomorrow.Network.World/Message/Model/Entity/` |
| This page's generator | `Tools/NexusTomorrow.ProtocolReference/` |
