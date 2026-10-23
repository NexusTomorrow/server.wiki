![reference, committed](https://img.shields.io/badge/reference-committed-2ea44f) ![verified 2026-10-23](https://img.shields.io/badge/verified-2026--10--23-6e7781) [![dev 1a27ee7](https://img.shields.io/badge/dev-1a27ee7-6e7781)](https://github.com/NexusTomorrow/server/commit/1a27ee7)

Every message in the Entity area: its opcode, direction, how far it is verified, and its fields.

> [!NOTE]
> Generated from the message declarations at dev `1a27ee7` by `Tools/NexusTomorrow.ProtocolReference`. Don't edit it by hand: change the declaration's documentation and regenerate.

## Server to client

### `0x00C4` StunBreakoutDirection

Starts a stun breakout: the direction the player presses to break free.

| Opcode | Direction | Verified to |
|---|---|---|
| `0x00C4` | server to client | fields |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `Direction` | 8 | unsigned | The direction to press. |

The client raises ActivateCCStateStun with the direction and starts its breakout progress over.

### `0x019B` PlayerUnit

Names the player's own unit: the client takes it as the player and as the unit it moves.

| Opcode | Direction | Verified to |
|---|---|---|
| `0x019B` | server to client | fields |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `UnitId` | 32 | unsigned | The player's unit, by the id its `UnitCreate` gave it. |
| `Unknown1` | 32 | unsigned | The client gives this value no meaning. |

Taken after `EnterWorld`. The client refuses it while it already has a player, when no unit has the id (the player's `UnitCreate` comes first), and when that unit has no base faction. It takes the unit as the player and as the unit it moves before it checks the base faction, and a refusal for the faction undoes neither, so the client keeps that player and goes on refusing `PlayerUnit` while it has it. The client needs it to finish entering the world; until it arrives the client ignores `MovementControl` and `PathState`, and refuses the player's own state (`PlayerState`).

### `0x01A6` GearScoreChanged

Sets the player's gear score.

| Opcode | Direction | Verified to |
|---|---|---|
| `0x01A6` | server to client | fields |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `GearScore` | 32 | float | The gear score. |

The client raises UpdateGearScore.

### `0x0262` UnitCreate

Creates a unit in the client's world under an id the client then knows it by: its type and the data that type carries, its stats and other values set by id, the commands applied to it, the spells created on it, its faction, and its display and outfit.

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0262` | server to client | purpose |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned |
| `Unknown1` | 6 | unsigned; selects `Unknown2` |
| `Unknown2` | | union, selected by `Unknown1` |
| `Unknown2(0)` | | when `Unknown1` is 0 |
| `Unknown2(0).Unknown0` | 18 | unsigned |
| `Unknown2(0).Unknown1` | 8 | unsigned |
| `Unknown2(1)` | | when `Unknown1` is 1 |
| `Unknown2(1).Unknown0` | 18 | unsigned |
| `Unknown2(2)` | | when `Unknown1` is 2 |
| `Unknown2(2).Unknown0` | 18 | unsigned |
| `Unknown2(3)` | | when `Unknown1` is 3 |
| `Unknown2(3).Unknown0` | 18 | unsigned |
| `Unknown2(3).Unknown1` | 14 | unsigned |
| `Unknown2(3).Unknown2 count` | 3 | unsigned |
| `Unknown2(3).Unknown2` | | array, counted by `Unknown2(3).Unknown2 count` |
| `Unknown2(3).Unknown2[].Unknown0` | 2 | unsigned |
| `Unknown2(3).Unknown2[].Unknown1` | 3 | unsigned |
| `Unknown2(3).Unknown2[].Unknown2` | 32 | unsigned |
| `Unknown2(4)` | | when `Unknown1` is 4 |
| `Unknown2(4).Unknown0` | 18 | unsigned |
| `Unknown2(5)` | | when `Unknown1` is 5 |
| `Unknown2(5).Unknown0` | 18 | unsigned |
| `Unknown2(6)` | | when `Unknown1` is 6 |
| `Unknown2(6).Unknown0` | 18 | unsigned |
| `Unknown2(7)` | | when `Unknown1` is 7 |
| `Unknown2(7).Unknown0` | 18 | unsigned |
| `Unknown2(7).Unknown1` | 14 | unsigned |
| `Unknown2(7).Unknown2` | 32 | unsigned |
| `Unknown2(7).Unknown3 count` | 3 | unsigned |
| `Unknown2(7).Unknown3` | | array, counted by `Unknown2(7).Unknown3 count` |
| `Unknown2(7).Unknown3[].Unknown0` | 2 | unsigned |
| `Unknown2(7).Unknown3[].Unknown1` | 3 | unsigned |
| `Unknown2(7).Unknown3[].Unknown2` | 32 | unsigned |
| `Unknown2(8)` | | when `Unknown1` is 8 |
| `Unknown2(8).Unknown0` | 18 | unsigned |
| `Unknown2(8).Unknown1` | 8 | unsigned |
| `Unknown2(9)` | | when `Unknown1` is 9 |
| `Unknown2(9).Unknown0` | 18 | unsigned |
| `Unknown2(9).Unknown1` | 14 | unsigned |
| `Unknown2(9).Unknown2 count` | 3 | unsigned |
| `Unknown2(9).Unknown2` | | array, counted by `Unknown2(9).Unknown2 count` |
| `Unknown2(9).Unknown2[].Unknown0` | 2 | unsigned |
| `Unknown2(9).Unknown2[].Unknown1` | 3 | unsigned |
| `Unknown2(9).Unknown2[].Unknown2` | 32 | unsigned |
| `Unknown2(10)` | | when `Unknown1` is 10 |
| `Unknown2(10).Unknown0` | 18 | unsigned |
| `Unknown2(10).Unknown1` | 8 | unsigned |
| `Unknown2(11)` | | when `Unknown1` is 11 |
| `Unknown2(11).Unknown0` | 18 | unsigned |
| `Unknown2(11).Unknown1` | 8 | unsigned |
| `Unknown2(12)` | | when `Unknown1` is 12 |
| `Unknown2(12).Unknown0` | 18 | unsigned |
| `Unknown2(13)` | | when `Unknown1` is 13 |
| `Unknown2(13).Unknown0` | 18 | unsigned |
| `Unknown2(13).Unknown1` | 8 | unsigned |
| `Unknown2(14)` | | when `Unknown1` is 14 |
| `Unknown2(14).Unknown0` | 18 | unsigned |
| `Unknown2(14).Unknown1` | 32 | unsigned |
| `Unknown2(15)` | | when `Unknown1` is 15 |
| `Unknown2(15).Unknown0` | 14 | unsigned |
| `Unknown2(15).Unknown1` | 15 | unsigned |
| `Unknown2(15).Unknown2` | 6 | unsigned |
| `Unknown2(16)` | | when `Unknown1` is 16 |
| `Unknown2(16).Unknown0` | 18 | unsigned |
| `Unknown2(17)` | | when `Unknown1` is 17 |
| `Unknown2(17).Unknown0` | 18 | unsigned |
| `Unknown2(17).Unknown1` | 2 | unsigned |
| `Unknown2(17).Unknown2` | 14 | unsigned |
| `Unknown2(18)` | | when `Unknown1` is 18 |
| `Unknown2(18).Unknown0` | 18 | unsigned |
| `Unknown2(18).Unknown1` | 32 | unsigned |
| `Unknown2(18).Unknown2` | 32 | unsigned |
| `Unknown2(18).Unknown3` | 4 | unsigned |
| `Unknown2(19)` | | when `Unknown1` is 19 |
| `Unknown2(19).Unknown0` | 18 | unsigned |
| `Unknown2(20)` | | when `Unknown1` is 20 |
| `Unknown2(20).Unknown0` | 64 | unsigned |
| `Unknown2(20).Unknown1` | 14 | unsigned |
| `Unknown2(20).Unknown2` | varies | wide string |
| `Unknown2(20).Unknown3` | 5 | unsigned |
| `Unknown2(20).Unknown4` | 5 | unsigned |
| `Unknown2(20).Unknown5` | 2 | unsigned |
| `Unknown2(20).Unknown6` | 64 | unsigned |
| `Unknown2(20).Unknown7 count` | 8 | unsigned |
| `Unknown2(20).Unknown7` | | array, counted by `Unknown2(20).Unknown7 count` |
| `Unknown2(20).Unknown7[]` | 32 | unsigned |
| `Unknown2(20).Unknown8` | varies | wide string |
| `Unknown2(20).Unknown9` | 4 | unsigned |
| `Unknown2(20).Unknown10 count` | 5 | unsigned |
| `Unknown2(20).Unknown10` | | array, counted by `Unknown2(20).Unknown10 count` |
| `Unknown2(20).Unknown10[]` | 64 | unsigned |
| `Unknown2(20).Unknown11 count` | 6 | unsigned |
| `Unknown2(20).Unknown11` | | array, counted by `Unknown2(20).Unknown11 count` |
| `Unknown2(20).Unknown11[]` | 32 | float |
| `Unknown2(20).Unknown12` | 3 | unsigned |
| `Unknown2(20).Unknown13` | 8 | unsigned |
| `Unknown2(20).Unknown14` | 14 | unsigned |
| `Unknown2(21)` | | when `Unknown1` is 21 |
| `Unknown2(21).Unknown0` | 18 | unsigned |
| `Unknown2(22)` | | when `Unknown1` is 22 |
| `Unknown2(22).Unknown0` | varies | wide string |
| `Unknown2(22).Unknown1 count` | 8 | unsigned |
| `Unknown2(22).Unknown1` | | array, counted by `Unknown2(22).Unknown1 count` |
| `Unknown2(22).Unknown1[].Unknown0` | 2 | unsigned |
| `Unknown2(22).Unknown1[].Unknown1` | | the fields below |
| `Unknown2(22).Unknown1[].Unknown1.Unknown0.X` | 32 | float |
| `Unknown2(22).Unknown1[].Unknown1.Unknown0.Y` | 32 | float |
| `Unknown2(22).Unknown1[].Unknown1.Unknown0.Z` | 32 | float |
| `Unknown2(22).Unknown1[].Unknown2` | | the fields below |
| `Unknown2(22).Unknown1[].Unknown2.Unknown0.X` | 32 | float |
| `Unknown2(22).Unknown1[].Unknown2.Unknown0.Y` | 32 | float |
| `Unknown2(22).Unknown1[].Unknown2.Unknown0.Z` | 32 | float |
| `Unknown2(22).Unknown1[].Unknown3` | 32 | float |
| `Unknown2(23)` | | when `Unknown1` is 23 |
| `Unknown2(23).Unknown0` | 64 | unsigned |
| `Unknown2(23).Unknown1` | 14 | unsigned |
| `Unknown2(23).Unknown2` | varies | wide string |
| `Unknown2(23).Unknown3` | 5 | unsigned |
| `Unknown2(23).Unknown4` | 5 | unsigned |
| `Unknown2(23).Unknown5` | 2 | unsigned |
| `Unknown2(23).Unknown6` | 64 | unsigned |
| `Unknown2(23).Unknown7` | varies | wide string |
| `Unknown2(23).Unknown8` | 4 | unsigned |
| `Unknown2(23).Unknown9 count` | 5 | unsigned |
| `Unknown2(23).Unknown9` | | array, counted by `Unknown2(23).Unknown9 count` |
| `Unknown2(23).Unknown9[]` | 64 | unsigned |
| `Unknown2(23).Unknown10 count` | 6 | unsigned |
| `Unknown2(23).Unknown10` | | array, counted by `Unknown2(23).Unknown10 count` |
| `Unknown2(23).Unknown10[]` | 32 | float |
| `Unknown2(23).Unknown11` | 14 | unsigned |
| `Unknown2(24)` | | when `Unknown1` is 24 |
| `Unknown2(24).Unknown0` | 18 | unsigned |
| `Unknown2(24).Unknown1` | 32 | unsigned |
| `Unknown2(24).Unknown2` | 15 | unsigned |
| `Unknown2(24).Unknown3` | varies | wide string |
| `Unknown2(25)` | | when `Unknown1` is 25 |
| `Unknown2(25).Unknown0` | 18 | unsigned |
| `Unknown2(25).Unknown1` | 32 | unsigned |
| `Unknown2(25).Unknown2` | 15 | unsigned |
| `Unknown2(26)` | | when `Unknown1` is 26 |
| `Unknown2(26).Unknown0` | 1 | unsigned |
| `Unknown2(27)` | | when `Unknown1` is 27 |
| `Unknown2(27).Unknown0` | 18 | unsigned |
| `Unknown2(27).Unknown1` | 32 | unsigned |
| `Unknown2(27).Unknown2` | varies | wide string |
| `Unknown2(28)` | | when `Unknown1` is 28 |
| `Unknown2(28).Unknown0` | 1 | unsigned |
| `Unknown2(29)` | | when `Unknown1` is 29 |
| `Unknown2(29).Unknown0` | 18 | unsigned |
| `Unknown2(29).Unknown1` | 32 | unsigned |
| `Unknown2(30)` | | when `Unknown1` is 30 |
| `Unknown2(30).Unknown0` | 18 | unsigned |
| `Unknown2(31)` | | when `Unknown1` is 31 |
| `Unknown2(31).Unknown0` | 18 | unsigned |
| `Unknown2(31).Unknown1` | 32 | unsigned |
| `Unknown2(31).Unknown2` | 32 | unsigned |
| `Unknown2(32)` | | when `Unknown1` is 32 |
| `Unknown2(32).Unknown0` | 18 | unsigned |
| `Unknown2(32).Unknown1` | 8 | unsigned |
| `Unknown2(33)` | | when `Unknown1` is 33 |
| `Unknown2(33).Unknown0` | 18 | unsigned |
| `Unknown2(34)` | | when `Unknown1` is 34 |
| `Unknown2(34).Unknown0` | 18 | unsigned |
| `Unknown2(34).Unknown1` | 14 | unsigned |
| `Unknown2(35)` | | when `Unknown1` is 35 |
| `Unknown2(35).Unknown0` | 18 | unsigned |
| `Unknown2(35).Unknown1` | 14 | unsigned |
| `Unknown2(36)` | | when `Unknown1` is 36 |
| `Unknown2(36).Unknown0` | 18 | unsigned |
| `Unknown2(36).Unknown1 count` | 16 | unsigned |
| `Unknown2(36).Unknown1` | | array, counted by `Unknown2(36).Unknown1 count` |
| `Unknown2(36).Unknown1[].Unknown0` | 32 | unsigned |
| `Unknown3` | 8 | unsigned |
| `Unknown4 count` | 5 | unsigned |
| `Unknown4` | | array, counted by `Unknown4 count` |
| `Unknown4[].Unknown0` | 5 | unsigned |
| `Unknown4[].Unknown1` | 2 | unsigned; selects `Unknown4[].Unknown2` |
| `Unknown4[].Unknown2` | | union, selected by `Unknown4[].Unknown1` |
| `Unknown4[].Unknown2(0)` | | when `Unknown4[].Unknown1` is 0 |
| `Unknown4[].Unknown2(0).Unknown0` | 32 | unsigned |
| `Unknown4[].Unknown2(1)` | | when `Unknown4[].Unknown1` is 1 |
| `Unknown4[].Unknown2(1).Unknown0` | 32 | float |
| `Unknown4[].Unknown2(2)` | | when `Unknown4[].Unknown1` is 2 |
| `Unknown4[].Unknown2(2).Unknown0` | 32 | unsigned |
| `Unknown4[].Unknown2(2).Unknown1` | 32 | unsigned |
| `Unknown5` | 32 | unsigned |
| `Unknown6 count` | 5 | unsigned |
| `Unknown6` | | array, counted by `Unknown6 count` |
| `Unknown6[].Unknown0` | 5 | unsigned; selects `Unknown6[].Unknown1` |
| `Unknown6[].Unknown1` | | union, selected by `Unknown6[].Unknown0` |
| `Unknown6[].Unknown1(0)` | | when `Unknown6[].Unknown0` is 0 |
| `Unknown6[].Unknown1(0).Unknown0` | 32 | unsigned |
| `Unknown6[].Unknown1(1)` | | when `Unknown6[].Unknown0` is 1 |
| `Unknown6[].Unknown1(1).Unknown0` | 32 | unsigned |
| `Unknown6[].Unknown1(2)` | | when `Unknown6[].Unknown0` is 2 |
| `Unknown6[].Unknown1(2).Unknown0.X` | 32 | float |
| `Unknown6[].Unknown1(2).Unknown0.Y` | 32 | float |
| `Unknown6[].Unknown1(2).Unknown0.Z` | 32 | float |
| `Unknown6[].Unknown1(2).Unknown1` | 1 | unsigned |
| `Unknown6[].Unknown1(3)` | | when `Unknown6[].Unknown0` is 3 |
| `Unknown6[].Unknown1(3).Unknown0` | 10 | unsigned; counts `Unknown6[].Unknown1(3).Unknown1`, `Unknown6[].Unknown1(3).Unknown2` |
| `Unknown6[].Unknown1(3).Unknown1` | | array, counted by `Unknown6[].Unknown1(3).Unknown0` |
| `Unknown6[].Unknown1(3).Unknown1[]` | 32 | unsigned |
| `Unknown6[].Unknown1(3).Unknown2` | | array, counted by `Unknown6[].Unknown1(3).Unknown0` |
| `Unknown6[].Unknown1(3).Unknown2[].X` | 32 | float |
| `Unknown6[].Unknown1(3).Unknown2[].Y` | 32 | float |
| `Unknown6[].Unknown1(3).Unknown2[].Z` | 32 | float |
| `Unknown6[].Unknown1(3).Unknown3` | 2 | unsigned |
| `Unknown6[].Unknown1(3).Unknown4` | 32 | unsigned |
| `Unknown6[].Unknown1(3).Unknown5` | 1 | unsigned |
| `Unknown6[].Unknown1(4)` | | when `Unknown6[].Unknown0` is 4 |
| `Unknown6[].Unknown1(4).Unknown0 count` | 10 | unsigned |
| `Unknown6[].Unknown1(4).Unknown0` | | array, counted by `Unknown6[].Unknown1(4).Unknown0 count` |
| `Unknown6[].Unknown1(4).Unknown0[].X` | 32 | float |
| `Unknown6[].Unknown1(4).Unknown0[].Y` | 32 | float |
| `Unknown6[].Unknown1(4).Unknown0[].Z` | 32 | float |
| `Unknown6[].Unknown1(4).Unknown1` | 16 | packed float |
| `Unknown6[].Unknown1(4).Unknown2` | 2 | unsigned |
| `Unknown6[].Unknown1(4).Unknown3` | 4 | unsigned |
| `Unknown6[].Unknown1(4).Unknown4` | 32 | unsigned |
| `Unknown6[].Unknown1(4).Unknown5` | 1 | unsigned |
| `Unknown6[].Unknown1(5)` | | when `Unknown6[].Unknown0` is 5 |
| `Unknown6[].Unknown1(5).Unknown0` | 32 | unsigned |
| `Unknown6[].Unknown1(5).Unknown1` | 32 | float |
| `Unknown6[].Unknown1(5).Unknown2` | 32 | float |
| `Unknown6[].Unknown1(5).Unknown3.X` | 16 | packed float |
| `Unknown6[].Unknown1(5).Unknown3.Y` | 16 | packed float |
| `Unknown6[].Unknown1(5).Unknown3.Z` | 16 | packed float |
| `Unknown6[].Unknown1(5).Unknown4` | 4 | unsigned |
| `Unknown6[].Unknown1(5).Unknown5` | 32 | unsigned |
| `Unknown6[].Unknown1(5).Unknown6` | 1 | unsigned |
| `Unknown6[].Unknown1(5).Unknown7` | 1 | unsigned |
| `Unknown6[].Unknown1(5).Unknown8` | 1 | unsigned |
| `Unknown6[].Unknown1(6)` | | when `Unknown6[].Unknown0` is 6 |
| `Unknown6[].Unknown1(6).Unknown0 count` | 10 | unsigned |
| `Unknown6[].Unknown1(6).Unknown0` | | array, counted by `Unknown6[].Unknown1(6).Unknown0 count` |
| `Unknown6[].Unknown1(6).Unknown0[]` | 32 | unsigned |
| `Unknown6[].Unknown1(6).Unknown1` | 16 | packed float |
| `Unknown6[].Unknown1(6).Unknown2` | 32 | float |
| `Unknown6[].Unknown1(6).Unknown3` | 32 | float |
| `Unknown6[].Unknown1(6).Unknown4` | 32 | float |
| `Unknown6[].Unknown1(6).Unknown5.X` | 16 | packed float |
| `Unknown6[].Unknown1(6).Unknown5.Y` | 16 | packed float |
| `Unknown6[].Unknown1(6).Unknown5.Z` | 16 | packed float |
| `Unknown6[].Unknown1(6).Unknown6` | 4 | unsigned |
| `Unknown6[].Unknown1(6).Unknown7` | 32 | unsigned |
| `Unknown6[].Unknown1(6).Unknown8` | 32 | unsigned |
| `Unknown6[].Unknown1(6).Unknown9` | 1 | unsigned |
| `Unknown6[].Unknown1(6).Unknown10` | 1 | unsigned |
| `Unknown6[].Unknown1(7)` | | when `Unknown6[].Unknown0` is 7 |
| `Unknown6[].Unknown1(7).Unknown0.X` | 32 | float |
| `Unknown6[].Unknown1(7).Unknown0.Y` | 32 | float |
| `Unknown6[].Unknown1(7).Unknown0.Z` | 32 | float |
| `Unknown6[].Unknown1(7).Unknown1.X` | 32 | float |
| `Unknown6[].Unknown1(7).Unknown1.Y` | 32 | float |
| `Unknown6[].Unknown1(7).Unknown1.Z` | 32 | float |
| `Unknown6[].Unknown1(7).Unknown2` | 32 | unsigned |
| `Unknown6[].Unknown1(7).Unknown3` | 32 | float |
| `Unknown6[].Unknown1(7).Unknown4` | 32 | unsigned |
| `Unknown6[].Unknown1(7).Unknown5` | 1 | unsigned |
| `Unknown6[].Unknown1(8)` | | when `Unknown6[].Unknown0` is 8 |
| `Unknown6[].Unknown1(8).Unknown0.X` | 16 | packed float |
| `Unknown6[].Unknown1(8).Unknown0.Y` | 16 | packed float |
| `Unknown6[].Unknown1(8).Unknown0.Z` | 16 | packed float |
| `Unknown6[].Unknown1(8).Unknown1` | 1 | unsigned |
| `Unknown6[].Unknown1(9)` | | when `Unknown6[].Unknown0` is 9 |
| `Unknown6[].Unknown1(9).Unknown0` | 10 | unsigned; counts `Unknown6[].Unknown1(9).Unknown1`, `Unknown6[].Unknown1(9).Unknown2` |
| `Unknown6[].Unknown1(9).Unknown1` | | array, counted by `Unknown6[].Unknown1(9).Unknown0` |
| `Unknown6[].Unknown1(9).Unknown1[]` | 32 | unsigned |
| `Unknown6[].Unknown1(9).Unknown2` | | array, counted by `Unknown6[].Unknown1(9).Unknown0` |
| `Unknown6[].Unknown1(9).Unknown2[].X` | 16 | packed float |
| `Unknown6[].Unknown1(9).Unknown2[].Y` | 16 | packed float |
| `Unknown6[].Unknown1(9).Unknown2[].Z` | 16 | packed float |
| `Unknown6[].Unknown1(9).Unknown3` | 2 | unsigned |
| `Unknown6[].Unknown1(9).Unknown4` | 32 | unsigned |
| `Unknown6[].Unknown1(9).Unknown5` | 1 | unsigned |
| `Unknown6[].Unknown1(10)` | | when `Unknown6[].Unknown0` is 10 |
| `Unknown6[].Unknown1(10).Unknown0` | 1 | unsigned |
| `Unknown6[].Unknown1(11)` | | when `Unknown6[].Unknown0` is 11 |
| `Unknown6[].Unknown1(11).Unknown0.X` | 16 | packed float |
| `Unknown6[].Unknown1(11).Unknown0.Y` | 16 | packed float |
| `Unknown6[].Unknown1(11).Unknown0.Z` | 16 | packed float |
| `Unknown6[].Unknown1(11).Unknown1` | 1 | unsigned |
| `Unknown6[].Unknown1(12)` | | when `Unknown6[].Unknown0` is 12 |
| `Unknown6[].Unknown1(12).Unknown0` | 10 | unsigned; counts `Unknown6[].Unknown1(12).Unknown1`, `Unknown6[].Unknown1(12).Unknown2` |
| `Unknown6[].Unknown1(12).Unknown1` | | array, counted by `Unknown6[].Unknown1(12).Unknown0` |
| `Unknown6[].Unknown1(12).Unknown1[]` | 32 | unsigned |
| `Unknown6[].Unknown1(12).Unknown2` | | array, counted by `Unknown6[].Unknown1(12).Unknown0` |
| `Unknown6[].Unknown1(12).Unknown2[].X` | 16 | packed float |
| `Unknown6[].Unknown1(12).Unknown2[].Y` | 16 | packed float |
| `Unknown6[].Unknown1(12).Unknown2[].Z` | 16 | packed float |
| `Unknown6[].Unknown1(12).Unknown3` | 2 | unsigned |
| `Unknown6[].Unknown1(12).Unknown4` | 32 | unsigned |
| `Unknown6[].Unknown1(12).Unknown5` | 1 | unsigned |
| `Unknown6[].Unknown1(13)` | | when `Unknown6[].Unknown0` is 13 |
| `Unknown6[].Unknown1(13).Unknown0` | 1 | unsigned |
| `Unknown6[].Unknown1(14)` | | when `Unknown6[].Unknown0` is 14 |
| `Unknown6[].Unknown1(14).Unknown0.X` | 32 | float |
| `Unknown6[].Unknown1(14).Unknown0.Y` | 32 | float |
| `Unknown6[].Unknown1(14).Unknown0.Z` | 32 | float |
| `Unknown6[].Unknown1(14).Unknown1` | 1 | unsigned |
| `Unknown6[].Unknown1(15)` | | when `Unknown6[].Unknown0` is 15 |
| `Unknown6[].Unknown1(15).Unknown0` | 10 | unsigned; counts `Unknown6[].Unknown1(15).Unknown1`, `Unknown6[].Unknown1(15).Unknown2` |
| `Unknown6[].Unknown1(15).Unknown1` | | array, counted by `Unknown6[].Unknown1(15).Unknown0` |
| `Unknown6[].Unknown1(15).Unknown1[]` | 32 | unsigned |
| `Unknown6[].Unknown1(15).Unknown2` | | array, counted by `Unknown6[].Unknown1(15).Unknown0` |
| `Unknown6[].Unknown1(15).Unknown2[].X` | 32 | float |
| `Unknown6[].Unknown1(15).Unknown2[].Y` | 32 | float |
| `Unknown6[].Unknown1(15).Unknown2[].Z` | 32 | float |
| `Unknown6[].Unknown1(15).Unknown3` | 2 | unsigned |
| `Unknown6[].Unknown1(15).Unknown4` | 32 | unsigned |
| `Unknown6[].Unknown1(15).Unknown5` | 1 | unsigned |
| `Unknown6[].Unknown1(16)` | | when `Unknown6[].Unknown0` is 16 |
| `Unknown6[].Unknown1(16).Unknown0` | 32 | unsigned |
| `Unknown6[].Unknown1(16).Unknown1` | 16 | unsigned |
| `Unknown6[].Unknown1(16).Unknown2` | 32 | float |
| `Unknown6[].Unknown1(16).Unknown3` | 4 | unsigned |
| `Unknown6[].Unknown1(16).Unknown4` | 32 | unsigned |
| `Unknown6[].Unknown1(16).Unknown5` | 1 | unsigned |
| `Unknown6[].Unknown1(16).Unknown6` | 1 | unsigned |
| `Unknown6[].Unknown1(17)` | | when `Unknown6[].Unknown0` is 17 |
| `Unknown6[].Unknown1(17).Unknown0 count` | 10 | unsigned |
| `Unknown6[].Unknown1(17).Unknown0` | | array, counted by `Unknown6[].Unknown1(17).Unknown0 count` |
| `Unknown6[].Unknown1(17).Unknown0[]` | 32 | unsigned |
| `Unknown6[].Unknown1(17).Unknown1` | 16 | packed float |
| `Unknown6[].Unknown1(17).Unknown2` | 32 | float |
| `Unknown6[].Unknown1(17).Unknown3` | 32 | float |
| `Unknown6[].Unknown1(17).Unknown4` | 32 | float |
| `Unknown6[].Unknown1(17).Unknown5` | 4 | unsigned |
| `Unknown6[].Unknown1(17).Unknown6` | 32 | unsigned |
| `Unknown6[].Unknown1(17).Unknown7` | 32 | unsigned |
| `Unknown6[].Unknown1(17).Unknown8` | 1 | unsigned |
| `Unknown6[].Unknown1(18)` | | when `Unknown6[].Unknown0` is 18 |
| `Unknown6[].Unknown1(18).Unknown0` | 32 | unsigned |
| `Unknown6[].Unknown1(18).Unknown1` | 1 | unsigned |
| `Unknown6[].Unknown1(19)` | | when `Unknown6[].Unknown0` is 19 |
| `Unknown6[].Unknown1(19).Unknown0.X` | 32 | float |
| `Unknown6[].Unknown1(19).Unknown0.Y` | 32 | float |
| `Unknown6[].Unknown1(19).Unknown0.Z` | 32 | float |
| `Unknown6[].Unknown1(19).Unknown1` | 1 | unsigned |
| `Unknown6[].Unknown1(20)` | | when `Unknown6[].Unknown0` is 20 |
| `Unknown6[].Unknown1(20).Unknown0.X` | 32 | float |
| `Unknown6[].Unknown1(20).Unknown0.Y` | 32 | float |
| `Unknown6[].Unknown1(20).Unknown0.Z` | 32 | float |
| `Unknown6[].Unknown1(20).Unknown1` | 32 | unsigned |
| `Unknown6[].Unknown1(20).Unknown2` | 16 | packed float |
| `Unknown6[].Unknown1(20).Unknown3` | 32 | unsigned |
| `Unknown6[].Unknown1(20).Unknown4` | 1 | unsigned |
| `Unknown6[].Unknown1(21)` | | when `Unknown6[].Unknown0` is 21 |
| `Unknown6[].Unknown1(21).Unknown0` | 1 | unsigned |
| `Unknown6[].Unknown1(22)` | | when `Unknown6[].Unknown0` is 22 |
| `Unknown6[].Unknown1(22).Unknown0` | 16 | packed float |
| `Unknown6[].Unknown1(22).Unknown1` | 1 | unsigned |
| `Unknown6[].Unknown1(23)` | | when `Unknown6[].Unknown0` is 23 |
| `Unknown6[].Unknown1(23).Unknown0` | 8 | unsigned; counts `Unknown6[].Unknown1(23).Unknown1`, `Unknown6[].Unknown1(23).Unknown2` |
| `Unknown6[].Unknown1(23).Unknown1` | | array, counted by `Unknown6[].Unknown1(23).Unknown0` |
| `Unknown6[].Unknown1(23).Unknown1[]` | 32 | unsigned |
| `Unknown6[].Unknown1(23).Unknown2` | | array, counted by `Unknown6[].Unknown1(23).Unknown0` |
| `Unknown6[].Unknown1(23).Unknown2[]` | 16 | packed float |
| `Unknown6[].Unknown1(23).Unknown3` | 2 | unsigned |
| `Unknown6[].Unknown1(23).Unknown4` | 32 | unsigned |
| `Unknown6[].Unknown1(23).Unknown5` | 1 | unsigned |
| `Unknown6[].Unknown1(24)` | | when `Unknown6[].Unknown0` is 24 |
| `Unknown6[].Unknown1(24).Unknown0` | 32 | unsigned |
| `Unknown6[].Unknown1(25)` | | when `Unknown6[].Unknown0` is 25 |
| `Unknown6[].Unknown1(25).Unknown0` | 8 | unsigned; counts `Unknown6[].Unknown1(25).Unknown1`, `Unknown6[].Unknown1(25).Unknown2` |
| `Unknown6[].Unknown1(25).Unknown1` | | array, counted by `Unknown6[].Unknown1(25).Unknown0` |
| `Unknown6[].Unknown1(25).Unknown1[]` | 32 | unsigned |
| `Unknown6[].Unknown1(25).Unknown2` | | array, counted by `Unknown6[].Unknown1(25).Unknown0` |
| `Unknown6[].Unknown1(25).Unknown2[]` | 32 | unsigned |
| `Unknown6[].Unknown1(25).Unknown3` | 32 | unsigned |
| `Unknown6[].Unknown1(26)` | | when `Unknown6[].Unknown0` is 26 |
| `Unknown6[].Unknown1(26).Unknown0` | 1 | unsigned |
| `Unknown6[].Unknown1(27)` | | when `Unknown6[].Unknown0` is 27 |
| `Unknown6[].Unknown1(27).Unknown0` | 32 | unsigned |
| `Unknown6[].Unknown1(28)` | | when `Unknown6[].Unknown0` is 28 |
| `Unknown6[].Unknown1(28).Unknown0` | 8 | unsigned; counts `Unknown6[].Unknown1(28).Unknown1`, `Unknown6[].Unknown1(28).Unknown2` |
| `Unknown6[].Unknown1(28).Unknown1` | | array, counted by `Unknown6[].Unknown1(28).Unknown0` |
| `Unknown6[].Unknown1(28).Unknown1[]` | 32 | unsigned |
| `Unknown6[].Unknown1(28).Unknown2` | | array, counted by `Unknown6[].Unknown1(28).Unknown0` |
| `Unknown6[].Unknown1(28).Unknown2[]` | 32 | unsigned |
| `Unknown6[].Unknown1(28).Unknown3` | 32 | unsigned |
| `Unknown6[].Unknown1(29)` | | when `Unknown6[].Unknown0` is 29 |
| `Unknown6[].Unknown1(29).Unknown0` | 1 | unsigned |
| `Unknown7 count` | 8 | unsigned |
| `Unknown7` | | array, counted by `Unknown7 count` |
| `Unknown7[].Unknown0` | 8 | unsigned |
| `Unknown7[].Unknown1` | 32 | float |
| `Unknown7[].Unknown2` | 32 | float |
| `Unknown8 count` | 7 | unsigned |
| `Unknown8` | | array, counted by `Unknown8 count` |
| `Unknown8[].Unknown0` | 7 | unsigned |
| `Unknown8[].Unknown1` | 15 | unsigned |
| `Unknown8[].Unknown2` | 14 | unsigned |
| `Unknown8[].Unknown3` | 32 | unsigned |
| `Unknown9 count` | 9 | unsigned |
| `Unknown9` | | array, counted by `Unknown9 count` |
| `Unknown9[].Unknown0` | 32 | unsigned |
| `Unknown9[].Unknown1` | 32 | unsigned |
| `Unknown9[].Unknown2` | 32 | unsigned |
| `Unknown9[].Unknown3` | 18 | unsigned |
| `Unknown9[].Unknown4` | 1 | unsigned |
| `Unknown9[].Unknown5 count` | 32 | unsigned |
| `Unknown9[].Unknown5` | | array, counted by `Unknown9[].Unknown5 count` |
| `Unknown9[].Unknown5[].Unknown0` | 32 | unsigned |
| `Unknown9[].Unknown5[].Unknown1` | 8 | unsigned |
| `Unknown9[].Unknown5[].Unknown2` | 8 | unsigned |
| `Unknown9[].Unknown5[].Unknown3` | 16 | unsigned |
| `Unknown9[].Unknown5[].Unknown4` | 4 | unsigned |
| `Unknown9[].Unknown5[].Unknown5 count` | 8 | unsigned |
| `Unknown9[].Unknown5[].Unknown5` | | array, counted by `Unknown9[].Unknown5[].Unknown5 count` |
| `Unknown9[].Unknown5[].Unknown5[].Unknown0` | 19 | unsigned |
| `Unknown9[].Unknown5[].Unknown5[].Unknown1` | 32 | unsigned |
| `Unknown9[].Unknown5[].Unknown5[].Unknown2` | 32 | unsigned |
| `Unknown9[].Unknown5[].Unknown5[].Unknown3` | 32 | unsigned |
| `Unknown9[].Unknown5[].Unknown5[].Unknown4` | 2 | unsigned; selects `Unknown9[].Unknown5[].Unknown5[].Unknown5` |
| `Unknown9[].Unknown5[].Unknown5[].Unknown5` | | union, selected by `Unknown9[].Unknown5[].Unknown5[].Unknown4` |
| `Unknown9[].Unknown5[].Unknown5[].Unknown5(0)` | | when `Unknown9[].Unknown5[].Unknown5[].Unknown4` is 0 |
| `Unknown9[].Unknown5[].Unknown5[].Unknown5(0).Unknown0` | 1 | unsigned |
| `Unknown9[].Unknown5[].Unknown5[].Unknown5(1)` | | when `Unknown9[].Unknown5[].Unknown5[].Unknown4` is 1 |
| `Unknown9[].Unknown5[].Unknown5[].Unknown5(1).Unknown0` | | the fields below |
| `Unknown9[].Unknown5[].Unknown5[].Unknown5(1).Unknown0.Unknown0` | 32 | unsigned |
| `Unknown9[].Unknown5[].Unknown5[].Unknown5(1).Unknown0.Unknown1` | 32 | unsigned |
| `Unknown9[].Unknown5[].Unknown5[].Unknown5(1).Unknown0.Unknown2` | 32 | unsigned |
| `Unknown9[].Unknown5[].Unknown5[].Unknown5(1).Unknown0.Unknown3` | 32 | unsigned |
| `Unknown9[].Unknown5[].Unknown5[].Unknown5(1).Unknown0.Unknown4` | 32 | unsigned |
| `Unknown9[].Unknown5[].Unknown5[].Unknown5(1).Unknown0.Unknown5` | 32 | unsigned |
| `Unknown9[].Unknown5[].Unknown5[].Unknown5(1).Unknown0.Unknown6` | 32 | unsigned |
| `Unknown9[].Unknown5[].Unknown5[].Unknown5(1).Unknown0.Unknown7` | 1 | unsigned |
| `Unknown9[].Unknown5[].Unknown5[].Unknown5(1).Unknown0.Unknown8` | 4 | unsigned |
| `Unknown9[].Unknown5[].Unknown5[].Unknown5(1).Unknown0.Unknown9` | 3 | unsigned |
| `Unknown9[].Unknown5[].Unknown5[].Unknown5(1).Unknown0.Unknown10 count` | 8 | unsigned |
| `Unknown9[].Unknown5[].Unknown5[].Unknown5(1).Unknown0.Unknown10` | | array, counted by `Unknown9[].Unknown5[].Unknown5[].Unknown5(1).Unknown0.Unknown10 count` |
| `Unknown9[].Unknown5[].Unknown5[].Unknown5(1).Unknown0.Unknown10[].Unknown0` | 32 | unsigned |
| `Unknown9[].Unknown5[].Unknown5[].Unknown5(1).Unknown0.Unknown10[].Unknown1` | 32 | unsigned |
| `Unknown9[].Unknown5[].Unknown5[].Unknown5(1).Unknown0.Unknown10[].Unknown2` | 32 | unsigned |
| `Unknown9[].Unknown5[].Unknown5[].Unknown5(1).Unknown0.Unknown10[].Unknown3` | 32 | unsigned |
| `Unknown9[].Unknown5[].Unknown5[].Unknown5(1).Unknown0.Unknown10[].Unknown4` | 32 | unsigned |
| `Unknown9[].Unknown5[].Unknown5[].Unknown5(1).Unknown0.Unknown10[].Unknown5` | 32 | unsigned |
| `Unknown9[].Unknown5[].Unknown5[].Unknown5(1).Unknown0.Unknown10[].Unknown6` | 32 | unsigned |
| `Unknown9[].Unknown5[].Unknown5[].Unknown5(1).Unknown0.Unknown10[].Unknown7` | 3 | unsigned |
| `Unknown9[].Unknown6 count` | 8 | unsigned |
| `Unknown9[].Unknown6` | | array, counted by `Unknown9[].Unknown6 count` |
| `Unknown9[].Unknown6[].Unknown0` | 32 | unsigned |
| `Unknown9[].Unknown6[].Unknown1` | 8 | unsigned |
| `Unknown9[].Unknown6[].Unknown2` | | the fields below |
| `Unknown9[].Unknown6[].Unknown2.Unknown0.X` | 32 | float |
| `Unknown9[].Unknown6[].Unknown2.Unknown0.Y` | 32 | float |
| `Unknown9[].Unknown6[].Unknown2.Unknown0.Z` | 32 | float |
| `Unknown9[].Unknown6[].Unknown3` | 32 | float |
| `Unknown9[].Unknown6[].Unknown4` | 32 | float |
| `Unknown9[].Unknown7 count` | 8 | unsigned |
| `Unknown9[].Unknown7` | | array, counted by `Unknown9[].Unknown7 count` |
| `Unknown9[].Unknown7[].Unknown0` | 16 | unsigned |
| `Unknown9[].Unknown7[].Unknown1` | 32 | unsigned |
| `Unknown9[].Unknown7[].Unknown2` | 8 | unsigned |
| `Unknown9[].Unknown7[].Unknown3` | | the fields below |
| `Unknown9[].Unknown7[].Unknown3.Unknown0.X` | 32 | float |
| `Unknown9[].Unknown7[].Unknown3.Unknown0.Y` | 32 | float |
| `Unknown9[].Unknown7[].Unknown3.Unknown0.Z` | 32 | float |
| `Unknown9[].Unknown7[].Unknown4` | 32 | float |
| `Unknown9[].Unknown7[].Unknown5` | 32 | float |
| `Unknown10` | 32 | unsigned |
| `Unknown11` | 14 | unsigned |
| `Unknown12` | 14 | unsigned |
| `Unknown13` | 32 | unsigned |
| `Unknown14` | 64 | unsigned |
| `Unknown15` | | the fields below |
| `Unknown15.Unknown0` | 2 | unsigned; selects `Unknown15.Unknown1` |
| `Unknown15.Unknown1` | | union, selected by `Unknown15.Unknown0` |
| `Unknown15.Unknown1(0)` | | when `Unknown15.Unknown0` is 0 |
| `Unknown15.Unknown1(0).Unknown0` | 1 | unsigned |
| `Unknown15.Unknown1(1)` | | when `Unknown15.Unknown0` is 1 |
| `Unknown15.Unknown1(1).Unknown0` | 17 | unsigned |
| `Unknown16` | | the fields below |
| `Unknown16.Unknown0` | 2 | unsigned; selects `Unknown16.Unknown1` |
| `Unknown16.Unknown1` | | union, selected by `Unknown16.Unknown0` |
| `Unknown16.Unknown1(0)` | | when `Unknown16.Unknown0` is 0 |
| `Unknown16.Unknown1(0).Unknown0` | 1 | unsigned |
| `Unknown16.Unknown1(1)` | | when `Unknown16.Unknown0` is 1 |
| `Unknown16.Unknown1(1).Unknown0` | 64 | unsigned |
| `Unknown16.Unknown1(1).Unknown1` | 14 | unsigned |
| `Unknown17` | | the fields below |
| `Unknown17.Unknown0` | 2 | unsigned; selects `Unknown17.Unknown1` |
| `Unknown17.Unknown1` | | union, selected by `Unknown17.Unknown0` |
| `Unknown17.Unknown1(0)` | | when `Unknown17.Unknown0` is 0 |
| `Unknown17.Unknown1(0).Unknown0` | 1 | unsigned |
| `Unknown17.Unknown1(1)` | | when `Unknown17.Unknown0` is 1 |
| `Unknown17.Unknown1(1).Unknown0` | 32 | unsigned |
| `Unknown17.Unknown1(1).Unknown1` | 18 | unsigned |
| `Unknown18` | 14 | unsigned |
| `Unknown19` | 17 | unsigned |
| `Unknown20` | 15 | unsigned |

The client ignores a create for an id it already has, and that unit keeps what it had. Among the units it refuses are a unit whose type (`Unknown1`) is 21, 26 or 28, a unit with a command it cannot apply, a unit that names a creature the client does not have unless its type is 10 or 16, a type-20 unit whose `Unknown0` or `Unknown1` is 0 or whose `Unknown3` is above 17, and a type-23 unit whose `Unknown3` is above 17. The player's unit comes from this message before `PlayerUnit` names it, and the client refuses that `PlayerUnit` unless `Unknown12` is an id in the client's Faction2 table. If `MovementControl` named the id before the unit existed, the client takes control of the unit as it creates it.

### `0x0355` UnitDestroyed

Destroys a unit.

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0355` | server to client | purpose |

| Field | Bits | Encoding |
|---|---|---|
| `UnitId` | 32 | unsigned |
| `Unknown1` | 1 | unsigned |

### `0x037F` UnitEmote

Plays an emote on another unit.

| Opcode | Direction | Verified to |
|---|---|---|
| `0x037F` | server to client | purpose |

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

| Opcode | Direction | Verified to |
|---|---|---|
| `0x04D4` | server to client | fields |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `UnitId` | 32 | unsigned | The unit, by unit id. |
| `GuildIds count` | 8 | unsigned | |
| `GuildIds` | | array, counted by `GuildIds count` | The unit's guilds, by their ids within the realm. |
| `GuildIds[]` | 64 | unsigned | |

The client raises UnitMemberOfGuildChange.

### `0x0553` InspectResponse

Answers an `InspectRequest` with a unit's equipped items.

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0553` | server to client | purpose |

| Field | Bits | Encoding |
|---|---|---|
| `UnitId` | 32 | unsigned |
| `Items count` | 5 | unsigned |
| `Items` | | array, counted by `Items count` |
| `Items[].Unknown0` | 64 | unsigned |
| `Items[].Unknown1` | 64 | unsigned |
| `Items[].Unknown2` | 18 | unsigned |
| `Items[].Unknown3` | | the fields below |
| `Items[].Unknown3.Location` | 9 | unsigned |
| `Items[].Unknown3.Slot` | 32 | unsigned |
| `Items[].Unknown4` | 32 | unsigned |
| `Items[].Unknown5` | 32 | unsigned |
| `Items[].Unknown6` | 64 | unsigned |
| `Items[].Unknown7` | 32 | unsigned |
| `Items[].Unknown8` | 64 | unsigned |
| `Items[].Unknown9` | 32 | float |
| `Items[].Unknown10` | 32 | unsigned |
| `Items[].Unknown11` | 8 | unsigned |
| `Items[].Unknown12` | 32 | unsigned |
| `Items[].Unknown13` | 32 | unsigned |
| `Items[].Unknown14` | 32 | unsigned |
| `Items[].Unknown15[0]` | | the fields below |
| `Items[].Unknown15[0].Unknown0` | 3 | unsigned |
| `Items[].Unknown15[0].Unknown1` | 32 | unsigned |
| `Items[].Unknown15[0].Unknown2` | 32 | unsigned |
| `Items[].Unknown15[1]` | | the fields below |
| `Items[].Unknown15[1].Unknown0` | 3 | unsigned |
| `Items[].Unknown15[1].Unknown1` | 32 | unsigned |
| `Items[].Unknown15[1].Unknown2` | 32 | unsigned |
| `Items[].Unknown16` | 18 | unsigned |
| `Items[].Unknown17 count` | 3 | unsigned |
| `Items[].Unknown17` | | array, counted by `Items[].Unknown17 count` |
| `Items[].Unknown17[]` | 32 | unsigned |
| `Items[].Unknown18 count` | 4 | unsigned |
| `Items[].Unknown18` | | array, counted by `Items[].Unknown18 count` |
| `Items[].Unknown18[]` | 32 | unsigned |
| `Items[].Unknown19 count` | 6 | unsigned |
| `Items[].Unknown19` | | array, counted by `Items[].Unknown19 count` |
| `Items[].Unknown19[].Unknown0` | 14 | unsigned |
| `Items[].Unknown19[].Unknown1` | 64 | unsigned |
| `Items[].Unknown20` | 32 | unsigned |

The client raises Inspect with the items, and averages their item levels into the unit's effective item level.

### `0x0568` ItemsSwapped

Swaps two items among the player's inventories.

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0568` | server to client | fields |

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

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0569` | server to client | fields |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `Placement` | | the fields below | The item and the slot it moves to. |
| `Placement.ItemId` | 64 | unsigned | The item, by id. |
| `Placement.Location` | 64 | unsigned | The slot: the inventory in bits 8 to 15, as `Location` holds it, and the slot within it in bits 0 to 7. |

The client raises PlayerEquippedItemChanged for an equipped slot the item leaves or enters.

### `0x0753` UnitSay

A unit says a line.

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0753` | server to client | purpose |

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

| Opcode | Direction | Verified to |
|---|---|---|
| `0x075C` | server to client | purpose |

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

| Opcode | Direction | Verified to |
|---|---|---|
| `0x086F` | server to client | purpose |

| Field | Bits | Encoding |
|---|---|---|
| `VehicleUnitId` | 32 | unsigned |
| `Unknown1` | 2 | unsigned |
| `Unknown2` | 3 | unsigned |
| `PassengerUnitId` | 32 | unsigned |

### `0x0881` Server0881

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0881` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned |

### `0x089B` UnitVehicleChanged

Sets the vehicle a unit is in.

| Opcode | Direction | Verified to |
|---|---|---|
| `0x089B` | server to client | purpose |

| Field | Bits | Encoding |
|---|---|---|
| `UnitId` | 32 | unsigned |
| `VehicleUnitId` | 32 | unsigned |
| `Unknown2` | 2 | unsigned |
| `Unknown3` | 3 | unsigned |

The client raises Mount when the unit is the player.

### `0x08A5` LootTaken

A unit takes an item from loot.

| Opcode | Direction | Verified to |
|---|---|---|
| `0x08A5` | server to client | purpose |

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

| Opcode | Direction | Verified to |
|---|---|---|
| `0x08A8` | server to client | purpose |

| Field | Bits | Encoding |
|---|---|---|
| `UnitId` | 32 | unsigned |
| `CreatureId` | 18 | unsigned |
| `DisplayInfoId` | 17 | unsigned |
| `Unknown3` | 1 | unsigned |
| `Unknown4` | 1 | unsigned |

### `0x08B8` UnitPathTypeChanged

Sets a player unit's path.

| Opcode | Direction | Verified to |
|---|---|---|
| `0x08B8` | server to client | fields |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `UnitId` | 32 | unsigned | The unit, by unit id. |
| `PathType` | 3 | unsigned | The path: Soldier 0, Settler 1, Scientist 2, Explorer 3. |

### `0x08C7` VehiclePassengerRemoved

Takes a passenger out of a vehicle.

| Opcode | Direction | Verified to |
|---|---|---|
| `0x08C7` | server to client | fields |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `VehicleUnitId` | 32 | unsigned | The vehicle, by unit id. |
| `PassengerUnitId` | 32 | unsigned | The passenger, by unit id. |

The client raises Mount for the passenger.

### `0x08CC` UnitNameChanged

Renames a unit.

| Opcode | Direction | Verified to |
|---|---|---|
| `0x08CC` | server to client | fields |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `UnitId` | 32 | unsigned | The unit, by unit id. |
| `Name` | varies | wide string | The unit's name; empty for its creature's name. |

The client raises UnitNameChanged.

### `0x08CF` Server08CF

| Opcode | Direction | Verified to |
|---|---|---|
| `0x08CF` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned |
| `Unknown1` | 32 | unsigned |
| `Unknown2` | 1 | unsigned |

### `0x0905` UnitVisualsChanged

Changes a unit's look: its race, gender, creature and display.

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0905` | server to client | purpose |

| Field | Bits | Encoding |
|---|---|---|
| `UnitId` | 32 | unsigned |
| `Race` | 5 | unsigned |
| `Gender` | 2 | unsigned |
| `CreatureId` | 18 | unsigned |
| `DisplayInfoId` | 17 | unsigned |
| `Unknown5` | 15 | unsigned |
| `Unknown6` | 32 | unsigned |
| `Unknown7` | 1 | unsigned |
| `Unknown8 count` | 32 | unsigned |
| `Unknown8` | | array, counted by `Unknown8 count` |
| `Unknown8[].Unknown0` | 7 | unsigned |
| `Unknown8[].Unknown1` | 15 | unsigned |
| `Unknown8[].Unknown2` | 14 | unsigned |
| `Unknown8[].Unknown3` | 32 | unsigned |

### `0x0908` UnitTargetChanged

Sets a unit's target.

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0908` | server to client | purpose |

| Field | Bits | Encoding |
|---|---|---|
| `UnitId` | 32 | unsigned |
| `TargetUnitId` | 32 | unsigned |
| `Unknown2` | 32 | unsigned |

The client raises TargetedByUnit or UnTargetedByUnit.

### `0x090A` Server090A

| Opcode | Direction | Verified to |
|---|---|---|
| `0x090A` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned |
| `Unknown1` | 32 | unsigned |
| `Unknown2` | 32 | unsigned |

### `0x0931` Server0931

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0931` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned |
| `Unknown1 count` | 32 | unsigned |
| `Unknown1` | | array, counted by `Unknown1 count` |
| `Unknown1[]` | 32 | float |

### `0x0934` UnitFactionChanged

Sets a unit's faction.

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0934` | server to client | fields |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `UnitId` | 32 | unsigned | The unit, by unit id. |
| `FactionId` | 14 | unsigned | The faction, a Faction2 table id. |

### `0x0935` UnitFloatStat

Sets one float stat on a unit, replacing its value.

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0935` | server to client | fields |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `UnitId` | 32 | unsigned | The unit's id. The client drops the message when it has no unit with this id. |
| `Stat` | | the fields below | The stat and its new value. |
| `Stat.Id` | 5 | unsigned | The stat, 0 to 31. The client keeps stats 1 to 9, 19 and 23 to 25 as floats (9 is dash energy, 2 endurance), and an integer stat sent here is set to 0. |
| `Stat.Value` | 32 | float | The stat's new value, which replaces the old one. |

For the player's dash energy (stat 9) or endurance (stat 2) the client also tells the add-ons. `UnitIntegerStat` is the same message with an integer value.

### `0x0938` UnitIntegerStat

Sets one integer stat on a unit, replacing its value.

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0938` | server to client | fields |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `UnitId` | 32 | unsigned | The unit's id. The client drops the message when it has no unit with this id. |
| `Stat` | | the fields below | The stat and its new value. |
| `Stat.Id` | 5 | unsigned | The stat, 0 to 31. The client keeps stats 10, 11, 15, 17, 20, 21, 22 and 26 as integers, and a float stat sent here is set to 0. |
| `Stat.Value` | 32 | unsigned | The stat's new value, which replaces the old one. |

A float stat sent here is set to 0. `UnitFloatStat` is the same message with a float value.

### `0x0939` UnitNameTitleChanged

Sets a unit's name and title.

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0939` | server to client | fields |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `UnitId` | 32 | unsigned | The unit, by unit id. |
| `TitleId` | 14 | unsigned | The title, a CharacterTitle table id. |
| `CreatureId` | 18 | unsigned | A creature whose name the unit takes in place of `Name`, a Creature2 table id; 0 for none. |
| `Name` | varies | wide string | The unit's name, unless a creature gives one. |

### `0x093A` Server093A

| Opcode | Direction | Verified to |
|---|---|---|
| `0x093A` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned |
| `Unknown1 count` | 8 | unsigned |
| `Unknown1` | | array, counted by `Unknown1 count` |
| `Unknown1[].Unknown0` | 8 | unsigned |
| `Unknown1[].Unknown1` | 32 | float |
| `Unknown1[].Unknown2` | 32 | float |

### `0x093B` Server093B

| Opcode | Direction | Verified to |
|---|---|---|
| `0x093B` | server to client | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned |
| `Unknown1` | 32 | unsigned |

### `0x093C` UnitStandStateChanged

Sets a unit's stand state.

| Opcode | Direction | Verified to |
|---|---|---|
| `0x093C` | server to client | fields |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `UnitId` | 32 | unsigned | The unit, by unit id. |
| `StandState` | 4 | unsigned | The stand state. |
| `EmoteId` | 14 | unsigned | The emote the stand state comes from, an Emotes table id. |

### `0x093D` UnitVitalMaxChanged

Sets the maximum of one of a unit's vitals.

| Opcode | Direction | Verified to |
|---|---|---|
| `0x093D` | server to client | purpose |

| Field | Bits | Encoding |
|---|---|---|
| `UnitId` | 32 | unsigned |
| `Unknown1` | 5 | unsigned |
| `Unknown2` | 32 | unsigned |
| `Max` | 32 | float |

## Client to server

### `0x00C3` StunBreakoutInput

Reports the direction keys pressed and held while the player breaks out of a stun.

| Opcode | Direction | Verified to |
|---|---|---|
| `0x00C3` | client to server | fields |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `Pressed` | 8 | unsigned | The direction keys pressed since the last report. |
| `Held` | 8 | unsigned | The direction keys held now. |

The client sends it when the keys held change or a key was pressed, and counts the input toward breaking out when it matches the direction `StunBreakoutDirection` gave.

### `0x014E` Client014E

| Opcode | Direction | Verified to |
|---|---|---|
| `0x014E` | client to server | unverified |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned |
| `Unknown1` | 1 | unsigned |

### `0x015A` Resurrect

Resurrects a unit, the player included, the way the player chose.

| Opcode | Direction | Verified to |
|---|---|---|
| `0x015A` | client to server | fields |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `UnitId` | 32 | unsigned | The unit, by unit id. |
| `RezType` | 7 | unsigned | The way the player chose to resurrect. |
| `RezData` | 32 | unsigned | The value the resurrection takes; the client sends 0 with `WakeHereServiceToken`. |

### `0x0185` TargetSelect

Sets the player's target.

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0185` | client to server | fields |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `UnitId` | 32 | unsigned | The target, by unit id; 0 clears the target. |

The client sets the target itself before sending, and raises TargetUnitChanged.

### `0x037E` Emote

Tells the server of an emote the player played.

| Opcode | Direction | Verified to |
|---|---|---|
| `0x037E` | client to server | purpose |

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

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0432` | client to server | fields |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `MarkerId` | 32 | unsigned | The marker, a TargetMarker table id. |
| `UnitId` | 32 | unsigned | The unit to mark, by unit id; 0 takes the marker off. |

The client sends it only when the player may mark targets in the group.

### `0x0552` InspectRequest

Asks for a unit's equipped items.

| Opcode | Direction | Verified to |
|---|---|---|
| `0x0552` | client to server | fields |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `UnitId` | 32 | unsigned | The unit, by unit id. |

The server answers with `InspectResponse`.

### `0x07EA` UnitInteract

Interacts with a unit, opening the window its interaction calls for, such as the bank, the taxi map or the barber.

| Opcode | Direction | Verified to |
|---|---|---|
| `0x07EA` | client to server | fields |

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
