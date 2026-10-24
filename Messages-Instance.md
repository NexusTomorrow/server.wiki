![reference, committed](https://img.shields.io/badge/reference-committed-2ea44f) ![verified 2026-10-24](https://img.shields.io/badge/verified-2026--10--24-6e7781) [![dev 2c979ec](https://img.shields.io/badge/dev-2c979ec-6e7781)](https://github.com/NexusTomorrow/server/commit/2c979ec)

Every message in the Instance area: its opcode, direction, how far it is verified, and its fields.

> [!NOTE]
> Generated from the message declarations at dev `2c979ec` by `Tools/NexusTomorrow.ProtocolReference`. Don't edit it by hand: change the declaration's documentation and regenerate.

## Server to client

### `0x00D3` InstanceGameModeDialogHide

Closes the instance settings window.

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x00D3` | to client | fields | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `Unknown0` | 32 | unsigned | The client gives this value no meaning. Its handler never reads it. |

The client raises HideInstanceGameModeDialog with false, so the add-ons close the window and send nothing back. The client's own hides pass true, and then `InstanceSettingsClosed` follows: among them, when the portal interaction ends or another replaces it, and when the player answers a group invite.

### `0x0154` InstanceResetFailed

Reports that an instance reset failed: the client raises OnInstanceResetResult with false.

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x0154` | to client | fields | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `Unknown0` | 32 | unsigned | The client gives this value no meaning. Its handler never reads it. |

### `0x0155` InstanceResetResult

Reports an instance reset's result: the client raises OnInstanceResetResult with `Success`.

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x0155` | to client | fields | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `Unknown0` | 15 | unsigned | The client gives this value no meaning. Its handler reads only `Success`. |
| `Success` | 1 | unsigned | Whether the instance was reset. |

### `0x0158` InstanceRestrictedDialogShow

Opens the instance restricted window: the client raises ShowInstanceRestrictedDialog.

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x0158` | to client | fields | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `Unknown0` | 32 | unsigned | The client gives this value no meaning. Its handler never reads it. |

It leaves the client's kept portal as it was, so closing the window sends `InstanceSettingsClosed` with whatever portal the client holds.

### `0x0164` InstanceGameModeDialogShow

Opens the instance settings window for a portal.

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x0164` | to client | purpose | |

| Field | Bits | Encoding |
|---|---|---|
| `PortalUnitId` | 32 | unsigned |
| `AllowedDifficulties` | 2 | unsigned |
| `Flags` | 11 | unsigned |
| `ExistingDifficulty` | 2 | unsigned |
| `MaxPrimeLevelWorld` | 8 | unsigned |
| `MaxPrimeLevelGroup` | 8 | unsigned |
| `Unknown6` | 8 | unsigned |
| `ExistingScaling` | 1 | unsigned |
| `ExistingPrimeLevel` | 8 | unsigned |
| `IsRaid` | 1 | unsigned |
| `PrimeAllowed` | 1 | unsigned |

The client keeps the portal's id, starts interacting with the portal when its InstancePortal row is of type 1, and raises ShowInstanceGameModeDialog with the other fields.

### `0x0555` InstanceBusy

Marks the player's instance busy or not busy: the client raises InstanceSetBusy with `Busy`.

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x0555` | to client | fields | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `Busy` | 1 | unsigned | Whether the instance is busy. |

While busy, the client withholds its overhead anchor and quest callout markers on units, which it otherwise shows only under the world's resurrection-at-caster option.

## Client to server

### `0x00D2` InstanceSettingsClosed

Tells the server the instance settings window closed: the request GameLib.OnClosedInstanceSettings sends.

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x00D2` | to server | fields | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `PortalUnitId` | 32 | unsigned | The portal, by unit id: the one `InstanceGameModeDialogShow` gave, which the client keeps while the settings window is open. |

The client sends it only when the call's argument is true, and clears its kept portal either way. The shipped add-ons pass true when the player closes the window, and otherwise the flag HideInstanceGameModeDialog carries: false after `InstanceGameModeDialogHide`, true after the client's own hides.

### `0x0153` InstanceResetRequest

Asks to reset the instance behind the open settings window: the request GameLib.ResetSingleInstance sends.

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x0153` | to server | fields | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `PortalUnitId` | 32 | unsigned | The portal, by unit id: the one `InstanceGameModeDialogShow` gave, which the client keeps while the settings window is open. |

The client keeps its portal after sending it.

### `0x0163` InstanceSettingsSet

Chooses the settings for the instance behind the open settings window: the request GameLib.SetInstanceSettings sends.

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x0163` | to server | fields | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `PortalUnitId` | 32 | unsigned | The portal, by unit id: the one `InstanceGameModeDialogShow` gave, which the client keeps while the settings window is open. |
| `Difficulty` | 2 | unsigned | The difficulty chosen; the client sends nothing for a value of 2 or more. |
| `PrimeLevel` | 8 | unsigned | The prime level chosen, 0 when none. |
| `Flags` | 11 | unsigned | Bit 0 asks for level scaling, from the call's second argument. The client sends every other bit as 0. |

The client clears its kept portal after sending it.

### `0x057C` PendingRemovalInstanceLeave

Asks to leave an instance the player is about to be removed from: the request GameLib.LeavePendingRemovalInstance sends.

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x057C` | to server | fields | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| (none) | 0 | | |

The client sends it only while the removal warning's timer runs.

### `0x0719` RaidInfoRequest

Asks for the player's raid lockouts: the request a chat command sends.

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x0719` | to server | fields | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| (none) | 0 | | |

The server answers with `RaidLockouts`.

### `0x07B4` InstanceResetAll

Asks to reset the player's instances: the request a chat command sends.

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x07B4` | to server | fields | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| (none) | 0 | | |

## Where the code lives

| Piece | Path |
|---|---|
| Message declarations | `Source/NexusTomorrow.Network.World/Message/Model/Instance/` |
| This page's generator | `Tools/NexusTomorrow.ProtocolReference/` |
