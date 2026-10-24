![reference, committed](https://img.shields.io/badge/reference-committed-2ea44f) ![verified 2026-10-24](https://img.shields.io/badge/verified-2026--10--24-6e7781) [![dev 052911f](https://img.shields.io/badge/dev-052911f-6e7781)](https://github.com/NexusTomorrow/server/commit/052911f)

Every message in the Hazard area: its opcode, direction, how far it is verified, and its fields.

> [!NOTE]
> Generated from the message declarations at dev `052911f` by `Tools/NexusTomorrow.ProtocolReference`. Don't edit it by hand: change the declaration's documentation and regenerate.

## Server to client

### `0x0109` HazardAction

For some values of `Unknown1`, raises hazard events for the client's add-ons. Except for one value of `Unknown1`, which clears every hazard and ignores `HazardId`, the client needs the hazard's Hazard row and its `HazardState` first.

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x0109` | to client | purpose | |

| Field | Bits | Encoding |
|---|---|---|
| `HazardId` | 14 | unsigned |
| `Unknown1` | 3 | unsigned |

### `0x010A` HazardStates

Sets the state of hazards. The client copies each record into the one its hazard id keys, creating it when none exists, then raises HazardUpdated for its add-ons. HazardsLib builds each hazard it lists from these records.

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x010A` | to client | purpose | |

| Field | Bits | Encoding |
|---|---|---|
| `States count` | 32 | unsigned |
| `States` | | array, counted by `States count` |
| `States[].HazardId` | 14 | unsigned |
| `States[].Unknown1` | 3 | unsigned |
| `States[].MeterValue` | 32 | float |
| `States[].MeterMax` | 32 | float |
| `States[].Unknown4` | 32 | unsigned |
| `States[].Unknown5` | 18 | unsigned |
| `States[].MarkerUnitId` | 32 | unsigned |
| `States[].Unknown7` | 32 | unsigned |
| `States[].Unknown8` | 1 | unsigned |
| `States[].Unknown9` | 1 | unsigned |
| `States[].Unknown10` | 1 | unsigned |
| `States[].Unknown11` | 1 | unsigned |
| `States[].Unknown12` | 1 | unsigned |

### `0x010B` HazardMaxModifiers

Sets the modifiers the client applies to each hazard's maximum. The client works the maximum out itself from a hazard's `MeterMax` and these entries, and every multiplier it holds starts at 1 and every offset at 0.

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x010B` | to client | purpose | |

| Field | Bits | Encoding |
|---|---|---|
| `HazardModifiers count` | 32 | unsigned |
| `HazardModifiers` | | array, counted by `HazardModifiers count` |
| `HazardModifiers[].Multiplier` | 32 | float |
| `HazardModifiers[].Offset` | 32 | float |
| `HazardModifiers[].Unknown2` | 1 | unsigned |
| `Unknown1 count` | 32 | unsigned |
| `Unknown1` | | array, counted by `Unknown1 count` |
| `Unknown1[].Multiplier` | 32 | float |
| `Unknown1[].Offset` | 32 | float |
| `Unknown1[].Unknown2` | 1 | unsigned |

## Where the code lives

| Piece | Path |
|---|---|
| Message declarations | `Source/NexusTomorrow.Network.World/Message/Model/Hazard/` |
| This page's generator | `Tools/NexusTomorrow.ProtocolReference/` |
