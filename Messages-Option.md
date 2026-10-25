![reference, committed](https://img.shields.io/badge/reference-committed-2ea44f) ![verified 2026-10-24](https://img.shields.io/badge/verified-2026--10--24-6e7781) [![dev dd9b230](https://img.shields.io/badge/dev-dd9b230-6e7781)](https://github.com/NexusTomorrow/server/commit/dd9b230)

Every message in the Option area: its opcode, direction, how far it is verified, and its fields.

> [!NOTE]
> Generated from the message declarations at dev `dd9b230` by `Tools/NexusTomorrow.ProtocolReference`. Don't edit it by hand: change the declaration's documentation and regenerate.

## Client to server

### `0x00D5` OptionsSync

Restates the player's options as the client enters a world: it sends one each time `WorldSettings` arrives, with its casting options and both combat log choices.

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x00D5` | to server | fields | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `InputFlags` | 4 | unsigned | The casting options, as `Value` carries them with `InputFlags`: the low four bits of the client's mask. |
| `CombatLogDisableOtherPlayers` | 1 | unsigned | Whether the combat log hides other players' entries, as `DisableOtherPlayers` carries it. |
| `CombatLogDisabledTypes` | 14 | unsigned | The hidden combat log entry types, as `DisabledTypes` carries them: bits 0 to 13. |

### `0x012B` OptionSet

Reports one of the player's options: the casting options each time one of their console variables changes, or the share preference for challenges each time the interface sets it.

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x012B` | to server | fields | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `Type` | 32 | unsigned | Which option `Value` carries. |
| `Value` | 32 | unsigned | The option. With `InputFlags`, the client's whole `InputFlags` mask after the change. With `SharedChallengePreference`, the `SharedChallengePreference` the interface passes to GameLib.SetSharedChallengePreference. |

### `0x0248` CombatLogOtherPlayersSet

Reports whether the player hides other players' combat log entries, each time the console variable cmbtlog.disableOtherPlayers changes. The client applies the choice to its own combat log.

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x0248` | to server | fields | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `DisableOtherPlayers` | 1 | unsigned | Whether cmbtlog.disableOtherPlayers is on. While it is, the client leaves other players' entries out of the combat log. |
| `Unknown1` | 31 | unsigned | The client gives this value no meaning. It always sends 0. |

### `0x0249` CombatLogTypesSet

Reports which combat log entry types the player hides, each time one of the console variables for a type changes. The client applies the mask to its own combat log.

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x0249` | to server | fields | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `DisabledTypes` | 32 | unsigned | The hidden entry types: bits 0 to 13, as `CombatLogType` names them, each set while its console variable is on. The client gives bits 14 to 31 no meaning, and always sends them as 0. |

### `0x0570` InputKeySetRequest

Asks for the stored bindings of one key binding set. The client sends it when it loads the account's or the character's set and holds no list for that owner. The server answers with `InputKeySet` for the owner, an empty list included: the key binding window waits for that answer.

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x0570` | to server | fields | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `CharacterId` | 64 | unsigned | The set's owner, as `CharacterId` names one: 0 for the account's set, or the character's id. |

### `0x0571` InputKeySetSelect

Reports the key binding set the player chose. On entering a world, the client takes the set in use from `InputKeySet`.

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x0571` | to server | fields | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `KeySet` | 32 | unsigned | The set now in use, as GameLib.SetCurrInputKeySet takes it. `Account` and `Character` are the sets whose bindings the server stores. |

## Both ways

### `0x056F` InputKeySet

The key bindings of one key binding set that differ from the client's base bindings. The client sends it when the player saves the set in use, and takes it from the server as that owner's stored bindings.

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x056F` | both ways | fields | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `Bindings count` | 32 | unsigned | |
| `Bindings` | | array, counted by `Bindings count` | The bindings, each for one input action. |
| `Bindings[].InputActionId` | 14 | unsigned | The input action, by id in the client's InputAction table. The client looks the action's binding up by it. |
| `Bindings[].Device1` | 32 | unsigned | The device of the action's first input. |
| `Bindings[].Device2` | 32 | unsigned | The device of the action's second input. |
| `Bindings[].Device3` | 32 | unsigned | The device of the action's third input. |
| `Bindings[].Code1` | 32 | unsigned | The code of the action's first input, by `Device1`: a keyboard scan code, or a mouse button as `InputMouse` numbers it. |
| `Bindings[].Code2` | 32 | unsigned | The code of the action's second input, by `Device2`, as `Code1` is by `Device1`. |
| `Bindings[].Code3` | 32 | unsigned | The code of the action's third input, by `Device3`, as `Code1` is by `Device1`. |
| `Bindings[].Modifier1` | 32 | unsigned | The modifier keys held with the action's first input. |
| `Bindings[].Modifier2` | 32 | unsigned | The modifier keys held with the action's second input. |
| `Bindings[].Modifier3` | 32 | unsigned | The modifier keys held with the action's third input. |
| `Bindings[].Unknown10` | 32 | unsigned | The client gives this value no meaning. It always sends 0, and keeps the value it takes without reading it. |
| `Bindings[].Unknown11` | 32 | unsigned | The client gives this value no meaning. It always sends 0, and keeps the value it takes without reading it. |
| `Bindings[].Unknown12` | 32 | unsigned | The client gives this value no meaning. It always sends 0, and keeps the value it takes without reading it. |
| `CharacterId` | 64 | unsigned | The set's owner: 0 for the account's set, or the character's id for that character's set. The client keys its stored lists by it. |

A save lists every binding that differs from the base, then the base binding of each action the owner's last list held and the new list lacks, which resets it. The client keeps the last list for each owner. On receipt it replaces that owner's list, and only when the list is the set in use's (`Account` with owner 0, or `Character` with the player's character id) does it apply the list over the base bindings and raise KeyBindingUpdated for its add-ons.

## Where the code lives

| Piece | Path |
|---|---|
| Message declarations | `Source/NexusTomorrow.Network.World/Message/Model/Option/` |
| This page's generator | `Tools/NexusTomorrow.ProtocolReference/` |
