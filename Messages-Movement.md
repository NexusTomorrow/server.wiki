![reference, committed](https://img.shields.io/badge/reference-committed-2ea44f) ![verified 2026-10-24](https://img.shields.io/badge/verified-2026--10--24-6e7781) [![dev 5159bb1](https://img.shields.io/badge/dev-5159bb1-6e7781)](https://github.com/NexusTomorrow/server/commit/5159bb1)

Every message in the Movement area: its opcode, direction, how far it is verified, and its fields.

> [!NOTE]
> Generated from the message declarations at dev `5159bb1` by `Tools/NexusTomorrow.ProtocolReference`. Don't edit it by hand: change the declaration's documentation and regenerate.

**Layout confirmed**: the client takes the message's layout as declared, every member's width and order, whatever rung its meaning has reached.

## Server to client

### `0x0070` MovementIntervalChanged

Changes the period of the client's movement timer.

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x0070` | to client | fields | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `MovementInterval` | 32 | unsigned | The period, in milliseconds, of the client's movement timer, the value `MovementInterval` also sets: the client sends the movement of the unit it moves (`ClientMovement`) on it, and fits a sender's clock by it (`Time`). The client clamps it to 25 to 1,000. |

The client takes the new period at once, as it takes `MovementInterval`.

### `0x0636` MovementControl

Gives the client control of a unit's movement.

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x0636` | to client | fields | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `Ticket` | 32 | unsigned | A value the client sends straight back in `MovementControlReceipt`. |
| `RebuildMovement` | 1 | unsigned | When set, the client restarts the movement of the unit it moves from that unit's current values, at the current time: a motion the server was playing on the unit, such as a turn, stops where it stood when the message arrived. When clear, such a motion carries on. |
| `UnitId` | 32 | unsigned | The unit to move. If it is not the unit the client moves, the client switches to it, or waits for that unit's `UnitCreate`. |

Taken only after `PlayerUnit`; before it the client ignores it. The client answers at once with `MovementControlReceipt`. Unless it already moves the unit, it then takes the unit over and starts sending its movement (`ClientMovement`) and its zone changes (`ZoneChange`). When the message names the player's own unit while the unit the client moves, or last moved, carries the mark `ServerMoved` describes, as on the client's first takeover of that unit and after a `MovementControlEnd`, the client also sends a `ZoneChange` at once. The client registers a writer for it as well.

### `0x0638` UnitMovement

Moves a unit the client does not move, by commands stamped with the sender's clock.

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x0638` | to client | purpose | layout confirmed |

| Field | Bits | Encoding |
|---|---|---|
| `UnitId` | 32 | unsigned |
| `Time` | 32 | unsigned |
| `Reset` | 1 | unsigned |
| `ServerMoved` | 1 | unsigned |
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

The client ignores the whole message for the unit it moves.

### `0x0639` MovementControlEnd

Takes the movement of the unit the client moves back from the client.

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x0639` | to client | fields | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| (none) | 0 | | |

The client stops moving the unit, drops the movement it has gathered but not yet sent, and sends no more `ClientMovement` until a `MovementControl` gives it a unit again. It then applies `UnitMovement` to the unit.

## Client to server

### `0x00DE` Dash

Tells the server the player has dashed.

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x00DE` | to server | fields | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `Direction` | 3 | unsigned | The direction of the dash. |

The client sends it once, when the dash starts, and moves the unit itself. It sends nothing when the dash spell's cast check fails, while a dash it sent is still running, in the client's normal dash state while the unit's `Mode` is not 0 or bit 0x100 of its `State` is clear, or for any unit but the one it moves. In its other dash state it sends only left and right. While the unit has a crowd-control state whose CCStates flags include 0x2 it sends `KnockdownDash` instead.

### `0x00FB` FallingDamage

Tells the server the unit the client moves has landed hard.

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x00FB` | to server | purpose | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | float |

The client sends it after a fall's landing, not after a small jump, and sends the unit's movement (`ClientMovement`) just before it.

### `0x0141` RapidTransportCast

Casts Rapid Transport to a taxi node, from the taxi map.

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x0141` | to server | fields | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `TaxiNodeId` | 14 | unsigned | The node to travel to, by its TaxiNode table id. |
| `ClientCastId` | 32 | unsigned | The cast, by the client's own id for it. |

The client looks the node up in its TaxiNode table before it sends.

### `0x015C` KnockdownDash

Tells the server the player has dashed while held by a crowd-control state whose CCStates flags include 0x2.

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x015C` | to server | fields | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `Direction` | 3 | unsigned | The direction of the dash, as `Direction` gives it. |

The client sends it instead of `Dash` while the unit has a crowd-control state whose CCStates flags include 0x2, knockdown among them, and the dash costs the same.

### `0x01AF` VehicleDisembark

Asks the server to take the player out of their vehicle. GameLib.Disembark sends it.

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x01AF` | to server | fields | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| (none) | 0 | | |

The client sends it only while the player is in a vehicle the client lets them leave, and at most once every 3 seconds.

### `0x0635` MovementControlReceipt

Answers a `MovementControl`: the client sends it as soon as it takes one, before it acts on it.

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x0635` | to server | fields | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `Ticket` | 32 | unsigned | The `Ticket` of the `MovementControl` it answers. |

The client registers a reader for it as well, but does nothing with one it receives.

### `0x0637` ClientMovement

The movement of the unit the client moves, as commands in batches the client stamps with its own clock. Every one opens with a `SetTimeCommand`, and the client puts no command in it other than `SetTimeCommand`, `SetPlatformCommand`, `SetPositionCommand`, `SetVelocityCommand`, `SetMoveCommand`, `SetRotationCommand`, `SetStateCommand`, `SetModeCommand` and commands 10, 13, 18 and 20. Walking forward brings a `SetPositionCommand`, a `SetVelocityCommand`, a `SetMoveCommand` and a `SetStateCommand`; walking back brings a `SetVelocityCommand`, a `SetMoveCommand` and a `SetStateCommand`; turning in place brings a `SetRotationCommand`.

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x0637` | to server | purpose | |

| Field | Bits | Encoding |
|---|---|---|
| `ClientTime` | 32 | unsigned |
| `Commands count` | 32 | unsigned |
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

The client sends it while it moves a unit: `MovementControl` starts it and `MovementControlEnd` stops it. The first one after the client takes a unit over carries only a `SetTimeCommand` and a `SetPositionCommand` whose `Blend` is clear. After that the client sends from its movement timer, whose period is `MovementInterval`, and also at once at some moments, such as just before `FallingDamage`. Each batch opens with a `SetTimeCommand` whose time is the client's clock when it gathered the batch, plus two periods of `MovementInterval`. After a `MovementControlEnd` has taken control away and a `MovementControl` grants it back, the first batch the client sends from its movement timer for that grant carries one `SetPlatformCommand` and one `SetModeCommand`.

### `0x063A` ZoneChange

Tells the server the zone of the unit the client moves when it changes, and on some takeovers of the player's own unit repeats the last one it reported.

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x063A` | to server | fields | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `PreviousZoneId` | 15 | unsigned | The zone id the client reported last, in `WorldReady` or an earlier `ZoneChange`; 0 when it has reported none since `EnterWorld`. |
| `ZoneId` | 15 | unsigned | The zone id of the unit the client moves when the client sends a change, the id `ZoneId` also carries. In the one the client sends at once on taking control it repeats `PreviousZoneId`, and so can be 0. |

The client checks for a change each time its movement timer runs while it moves a unit; the timer's period is `MovementInterval`. It also sends one at once, with both values the same, when a `MovementControl` names the player's own unit while the unit the client moves, or last moved, carries the mark `ServerMoved` describes, as on the client's first takeover of that unit and after a `MovementControlEnd`.

## Where the code lives

| Piece | Path |
|---|---|
| Message declarations | `Source/NexusTomorrow.Network.World/Message/Model/Movement/` |
| This page's generator | `Tools/NexusTomorrow.ProtocolReference/` |
