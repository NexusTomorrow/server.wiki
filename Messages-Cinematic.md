![reference, committed](https://img.shields.io/badge/reference-committed-2ea44f) ![verified 2026-10-23](https://img.shields.io/badge/verified-2026--10--23-6e7781) [![dev 5d51533](https://img.shields.io/badge/dev-5d51533-6e7781)](https://github.com/NexusTomorrow/server/commit/5d51533)

Every message in the Cinematic area: its opcode, direction, how far it is verified, and its fields.

> [!NOTE]
> Generated from the message declarations at dev `5d51533` by `Tools/NexusTomorrow.ProtocolReference`. Don't edit it by hand: change the declaration's documentation and regenerate.

## Server to client

### `0x0091` GameCameraRotation

Sets the camera's rotation at once, outside a cinematic's command queue.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0091` | server to client | purpose | | |

| Field | Bits | Encoding |
|---|---|---|
| `Yaw` | 32 | float |
| `Pitch` | 32 | float |

### `0x0210` CinematicPlay

Starts playback of the announced cinematic: its commands run by their times from now, and its duration starts.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0210` | server to client | fields | | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| (none) | 0 | | |

While a screen fade or a sound the cinematic loads is still pending, the client defers the start.

### `0x0211` CinematicPlatformAttach

Puts a unit on a platform unit at the command's time.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0211` | server to client | purpose | | |

| Field | Bits | Encoding |
|---|---|---|
| `TimeMs` | 32 | unsigned |
| `UnitId` | 32 | unsigned |
| `PlatformUnitId` | 32 | unsigned |
| `AttachId` | 32 | unsigned |

### `0x0212` CinematicCameraSubjectPin

Pins the camera subject the client reports to a position: the client reports that position at once, with zero velocity, in `CinematicCameraSubjectPositionVelocity`, and stops its per-frame subject report until the cinematic state resets.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0212` | server to client | purpose | | |

| Field | Bits | Encoding |
|---|---|---|
| `TimeMs` | 32 | unsigned |
| `Position` | | the fields below |
| `Position.Unknown0.X` | 32 | float |
| `Position.Unknown0.Y` | 32 | float |
| `Position.Unknown0.Z` | 32 | float |

### `0x0213` CinematicCameraAttach

Attaches the cinematic camera's position to a unit, from the command's time.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0213` | server to client | purpose | | |

| Field | Bits | Encoding |
|---|---|---|
| `AttachKind` | 32 | unsigned |
| `AttachId` | 32 | unsigned |
| `TimeMs` | 32 | unsigned |
| `UnitId` | 32 | unsigned |
| `UseAttachFacing` | 1 | unsigned |

### `0x0214` CinematicCameraPositionVelocity

Moves the cinematic camera's position, or the point it looks at, from a position at a constant velocity, from the command's time.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0214` | server to client | purpose | | |

| Field | Bits | Encoding |
|---|---|---|
| `TimeMs` | 32 | unsigned |
| `Position` | | the fields below |
| `Position.Unknown0.X` | 32 | float |
| `Position.Unknown0.Y` | 32 | float |
| `Position.Unknown0.Z` | 32 | float |
| `Velocity.X` | 32 | float |
| `Velocity.Y` | 32 | float |
| `Velocity.Z` | 32 | float |
| `LookAt` | 1 | unsigned |

### `0x0215` CinematicCameraSpline

Moves the cinematic camera's position, or the point it looks at, along a spline, from the command's time.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0215` | server to client | purpose | | |

| Field | Bits | Encoding |
|---|---|---|
| `TimeMs` | 32 | unsigned |
| `SplineId` | 32 | unsigned |
| `SplineMode` | 32 | unsigned |
| `Speed` | 32 | float |
| `LookAt` | 1 | unsigned |
| `ReportSpline` | 1 | unsigned |

### `0x0216` CinematicCameraTransition

Runs a transition of the cinematic camera at the command's time, after reporting the camera's subject to the server.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0216` | server to client | purpose | | |

| Field | Bits | Encoding |
|---|---|---|
| `TimeMs` | 32 | unsigned |
| `Kind` | 32 | unsigned |
| `DurationMs` | 16 | unsigned |
| `HoldMs` | 16 | unsigned |
| `FadeInMs` | 16 | unsigned |

### `0x0217` CinematicCameraUnit

Puts the cinematic camera's position, or the point it looks at, on a unit, from the command's time.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0217` | server to client | purpose | | |

| Field | Bits | Encoding |
|---|---|---|
| `TimeMs` | 32 | unsigned |
| `UnitId` | 32 | unsigned |
| `LookAt` | 1 | unsigned |

### `0x0218` CinematicCamera

Begins or ends the cinematic camera at the command's time, with the transition it ends through.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0218` | server to client | purpose | | |

| Field | Bits | Encoding |
|---|---|---|
| `TimeMs` | 32 | unsigned |
| `Flags` | 32 | unsigned |
| `EndKind` | 32 | unsigned |
| `EndDurationMs` | 16 | unsigned |
| `EndHoldMs` | 16 | unsigned |
| `EndFadeInMs` | 16 | unsigned |

The client reports `CameraStarted` when the camera begins and `CameraEnded` when it ends, in `CinematicProgress`.

### `0x0219` CinematicPlayerControl

Gives the player movement control during the cinematic, or takes it away, from the command's time.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0219` | server to client | fields | | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `TimeMs` | 32 | unsigned | When the client runs the command, in milliseconds after the cinematic's start or after the last `CinematicTimeRebase` it ran. |
| `Enabled` | 1 | unsigned | Whether the player keeps control of movement while the cinematic plays. |

### `0x021A` CinematicFullScreenEffectAdd

Adds a full-screen effect at the command's time.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x021A` | server to client | fields | | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `FullScreenEffectId` | 32 | unsigned | The effect, a FullScreenEffect id. |
| `TimeMs` | 32 | unsigned | When the client runs the command, in milliseconds after the cinematic's start or after the last `CinematicTimeRebase` it ran. |

### `0x021B` CinematicMissileAdd

Launches a missile from one unit to another at the command's time.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x021B` | server to client | fields | | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `TimeMs` | 32 | unsigned | When the client runs the command, in milliseconds after the cinematic's start or after the last `CinematicTimeRebase` it ran. |
| `MissileHandle` | 32 | unsigned | The handle the client keeps the missile by, which `CinematicMissileRemove` names it with. |
| `CasterUnitId` | 32 | unsigned | The unit the missile starts from, by unit id; its position is the missile's start. |
| `TargetUnitId` | 32 | unsigned | The unit the missile flies to, by unit id; its position is the missile's end. |
| `ClientMissileId` | 32 | unsigned | The missile, a Spell4ClientMissile id. |

### `0x021C` CinematicVisualEffectAdd

Adds a visual effect on a unit or at a position, with its sounds, at the command's time.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x021C` | server to client | purpose | | |

| Field | Bits | Encoding |
|---|---|---|
| `TimeMs` | 32 | unsigned |
| `EffectHandle` | 32 | unsigned |
| `VisualEffectId` | 17 | unsigned |
| `UnitId` | 32 | unsigned |
| `Position` | | the fields below |
| `Position.Unknown0.X` | 32 | float |
| `Position.Unknown0.Y` | 32 | float |
| `Position.Unknown0.Z` | 32 | float |
| `EndsWithCamera` | 1 | unsigned |

### `0x021D` CinematicActorRemove

Removes a cinematic actor at the command's time.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x021D` | server to client | fields | | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `TimeMs` | 32 | unsigned | When the client runs the command, in milliseconds after the cinematic's start or after the last `CinematicTimeRebase` it ran. |
| `ActorUnitId` | 32 | unsigned | The actor, by the `ActorUnitId` that added it. |

### `0x021E` CinematicPlatformDetach

Takes a unit off the platform `CinematicPlatformAttach` put it on, at the command's time.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x021E` | server to client | fields | | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `TimeMs` | 32 | unsigned | When the client runs the command, in milliseconds after the cinematic's start or after the last `CinematicTimeRebase` it ran. |
| `UnitId` | 32 | unsigned | The unit, by unit id. |

### `0x021F` CinematicContinue

Continues a cinematic camera held after its fade-out by `AwaitContinue`, which then fades back in.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x021F` | server to client | fields | | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `Unknown0` | 8 | unsigned | The client gives this value no meaning. |

When the client answered a `CinematicWhiteOut` at once because the camera was holding, it keeps the continue until `CinematicWhiteOutEnd`.

### `0x0220` CinematicUnitVisibility

Sets which units are drawn during the cinematic, from the command's time.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0220` | server to client | fields | | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `TimeMs` | 32 | unsigned | When the client runs the command, in milliseconds after the cinematic's start or after the last `CinematicTimeRebase` it ran. |
| `UnitId` | 32 | unsigned | The unit, by unit id; 0 for every unit. |
| `Visible` | 1 | unsigned | Whether the units it names are shown during the cinematic. With `UnitId` 0 it applies to every unit, or to players only when `PlayersOnly` is set: set shows them, and clear hides every unit not kept visible. With a unit, set keeps that unit visible and clear stops keeping it; for a cinematic actor, it shows or hides the actor. |
| `PlayersOnly` | 1 | unsigned | With `UnitId` 0, limits `Visible` to players. |

### `0x0221` CinematicCameraRotation

Sets the camera's rotation at the command's time.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0221` | server to client | purpose | | |

| Field | Bits | Encoding |
|---|---|---|
| `TimeMs` | 32 | unsigned |
| `Yaw` | 32 | float |
| `Pitch` | 32 | float |

### `0x0222` CinematicScreenFade

Fades the screen out, holds the cinematic's commands until the fade-out and the hold have passed, and fades playback back in.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0222` | server to client | purpose | | |

| Field | Bits | Encoding |
|---|---|---|
| `Kind` | 32 | unsigned |
| `FadeOutMs` | 16 | unsigned |
| `HoldMs` | 16 | unsigned |
| `FadeInMs` | 16 | unsigned |

### `0x0223` CinematicFullScreenEffectRemove

Removes a full-screen effect at the command's time.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0223` | server to client | fields | | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `FullScreenEffectId` | 32 | unsigned | The effect, by the `FullScreenEffectId` that added it. |
| `TimeMs` | 32 | unsigned | When the client runs the command, in milliseconds after the cinematic's start or after the last `CinematicTimeRebase` it ran. |

### `0x0224` CinematicMissileRemove

Removes a missile at the command's time.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0224` | server to client | fields | | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `TimeMs` | 32 | unsigned | When the client runs the command, in milliseconds after the cinematic's start or after the last `CinematicTimeRebase` it ran. |
| `MissileHandle` | 32 | unsigned | The missile, by the `MissileHandle` that launched it. |

### `0x0225` CinematicVisualEffectRemove

Removes a visual effect at the command's time.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0225` | server to client | fields | | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `TimeMs` | 32 | unsigned | When the client runs the command, in milliseconds after the cinematic's start or after the last `CinematicTimeRebase` it ran. |
| `EffectHandle` | 32 | unsigned | The effect, by the `EffectHandle` that added it. |

### `0x0226` CinematicTimeRebase

Makes the times of the commands that follow count from when the client runs this one.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0226` | server to client | fields | | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `TimeMs` | 32 | unsigned | When the client runs the command, in milliseconds after the cinematic's start or after the last rebase it ran; later commands' times count from it. |

### `0x0227` CinematicSceneVisibility

Sets which parts of the scene are drawn while the cinematic camera runs, from the command's time.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0227` | server to client | purpose | | |

| Field | Bits | Encoding |
|---|---|---|
| `TimeMs` | 32 | unsigned |
| `SceneMask` | 32 | unsigned |

### `0x0228` CinematicActorAdd

Adds a cinematic actor, a unit the client makes for the cinematic, at the command's time.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0228` | server to client | purpose | | |

| Field | Bits | Encoding |
|---|---|---|
| `TimeMs` | 32 | unsigned |
| `Options` | 16 | unsigned |
| `HeightOffset` | 16 | signed |
| `ActorUnitId` | 32 | unsigned |
| `CreatureId` | 32 | unsigned |
| `Mode` | 32 | unsigned |
| `Position` | | the fields below |
| `Position.Unknown0.X` | 32 | float |
| `Position.Unknown0.Y` | 32 | float |
| `Position.Unknown0.Z` | 32 | float |
| `Unknown7` | 64 | unsigned |
| `Unknown8` | 32 | unsigned |

### `0x0229` CinematicStoryPanelHide

Hides the story panel at the command's time; the client raises StoryPanelDialog_Hide.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0229` | server to client | fields | | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `TimeMs` | 32 | unsigned | When the client runs the command, in milliseconds after the cinematic's start or after the last `CinematicTimeRebase` it ran. |

### `0x022A` CinematicSubtitle

Shows or clears the cinematic's subtitle at the command's time.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x022A` | server to client | fields | | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `TimeMs` | 32 | unsigned | When the client runs the command, in milliseconds after the cinematic's start or after the last `CinematicTimeRebase` it ran. |
| `TextId` | 21 | unsigned | The subtitle, a LocalizedText id: the client shows its text and plays its voice-over. 0 clears the subtitle. |
| `AlwaysShown` | 1 | unsigned | Shows the subtitle even with its display option off. |

### `0x022B` CinematicTextBubbles

Shows or hides units' text bubbles during the cinematic camera, from the command's time.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x022B` | server to client | fields | | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `TimeMs` | 32 | unsigned | When the client runs the command, in milliseconds after the cinematic's start or after the last `CinematicTimeRebase` it ran. |
| `Visible` | 1 | unsigned | Whether units' text bubbles show while the cinematic camera runs. |

### `0x022C` CinematicWhiteOutEnd

Ends the white-out `CinematicWhiteOut` began. When `ApplyRotation` is set it first sets the camera's rotation. After the white-out's time it fades the screen back in; if the client answered the white-out at once because the camera was holding, it instead releases a continue `CinematicContinue` deferred.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x022C` | server to client | purpose | | |

| Field | Bits | Encoding |
|---|---|---|
| `ApplyRotation` | 1 | unsigned |
| `Yaw` | 32 | float |
| `Pitch` | 32 | float |

### `0x022D` CinematicWhiteOut

Fades the screen out to white; the client answers `CinematicWhiteOutFinished` once the fade is done.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x022D` | server to client | fields | | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| (none) | 0 | | |

The client answers at once when the cinematic camera already holds after a `FadeColor` or `FadeWhite` transition.

### `0x022E` CinematicInterfaceMode

Enters or leaves the client's cinematic interface mode at the command's time.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x022E` | server to client | purpose | | |

| Field | Bits | Encoding |
|---|---|---|
| `TimeMs` | 32 | unsigned |
| `Entered` | 1 | unsigned |
| `Animated` | 1 | unsigned |

### `0x022F` CinematicActorSpline

Moves a cinematic actor along a spline from the command's time.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x022F` | server to client | purpose | | |

| Field | Bits | Encoding |
|---|---|---|
| `TimeMs` | 32 | unsigned |
| `ActorUnitId` | 32 | unsigned |
| `SplineId` | 32 | unsigned |
| `Speed` | 32 | float |
| `Unknown4` | 32 | unsigned |
| `Unknown5` | 1 | unsigned |
| `Unknown6` | 1 | unsigned |

### `0x0230` CinematicActorFacing

Turns a cinematic actor at the command's time.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0230` | server to client | purpose | | |

| Field | Bits | Encoding |
|---|---|---|
| `TimeMs` | 32 | unsigned |
| `ActorUnitId` | 32 | unsigned |
| `Facing` | 32 | float |

### `0x0231` CinematicActorMode

Changes a cinematic actor's mode at the command's time.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0231` | server to client | purpose | | |

| Field | Bits | Encoding |
|---|---|---|
| `TimeMs` | 32 | unsigned |
| `ActorUnitId` | 32 | unsigned |
| `Mode` | 32 | unsigned |

### `0x0232` CinematicNotify

Announces a cinematic, or queues the end of the one playing.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0232` | server to client | fields | | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `Flags` | 16 | unsigned | How the client takes the announcement: `Begin` begins a cinematic, and without it the client queues the cinematic's end at `DurationMs`; `PlayWithoutPrompt` plays it without the prompt. The client never reads `Unknown2`. |
| `SkipMode` | 16 | unsigned | What Escape, or a change of world, does while the cinematic plays: `EndTransition` ends the camera through its end transition, and `EndImmediate` ends the cinematic. |
| `DurationMs` | 32 | unsigned | How long the cinematic plays, in milliseconds: playback ends once it has passed. |
| `CinematicId` | 14 | unsigned | The cinematic, a CinematicRace cinematicId, which the client matches together with the unit's race. |

With `Begin` the client resets its cinematic state, keeps the announcement and raises CinematicsNotify, which offers the player the cinematic; with `PlayWithoutPrompt` as well, it plays the cinematic at once instead and reports `Accepted` in `CinematicProgress`.

## Client to server

### `0x071D` CinematicCameraSubjectPositionVelocity

Reports the cinematic camera's subject as a position and a velocity.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x071D` | client to server | purpose | | |

| Field | Bits | Encoding |
|---|---|---|
| `Position` | | the fields below |
| `Position.Unknown0.X` | 32 | float |
| `Position.Unknown0.Y` | 32 | float |
| `Position.Unknown0.Z` | 32 | float |
| `Velocity.X` | 32 | float |
| `Velocity.Y` | 32 | float |
| `Velocity.Z` | 32 | float |

### `0x071E` CinematicCameraSubjectSpline

Reports the cinematic camera's subject as a spline.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x071E` | client to server | purpose | | |

| Field | Bits | Encoding |
|---|---|---|
| `SplineId` | 32 | unsigned |
| `SplineMode` | 32 | unsigned |
| `Rate` | 32 | float |

### `0x071F` CinematicCameraSubjectUnit

Reports the cinematic camera's subject as a unit, when a `CinematicCameraTransition` runs.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x071F` | client to server | fields | | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `UnitId` | 32 | unsigned | The unit the cinematic camera looks at, by unit id. |

### `0x0720` CinematicProgress

Reports the cinematic's progress to the server.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0720` | client to server | purpose | | |

| Field | Bits | Encoding |
|---|---|---|
| `State` | 8 | unsigned |
| `Unknown1` | 1 | unsigned |

### `0x0721` CinematicWhiteOutFinished

Tells the server the screen has faded out after `CinematicWhiteOut`.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0721` | client to server | fields | | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| (none) | 0 | | |

## Where the code lives

| Piece | Path |
|---|---|
| Message declarations | `Source/NexusTomorrow.Network.World/Message/Model/Cinematic/` |
| This page's generator | `Tools/NexusTomorrow.ProtocolReference/` |
