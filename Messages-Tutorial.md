![reference, committed](https://img.shields.io/badge/reference-committed-2ea44f) ![verified 2026-10-24](https://img.shields.io/badge/verified-2026--10--24-6e7781) [![dev 1ac55c2](https://img.shields.io/badge/dev-1ac55c2-6e7781)](https://github.com/NexusTomorrow/server/commit/1ac55c2)

Every message in the Tutorial area: its opcode, direction, how far it is verified, and its fields.

> [!NOTE]
> Generated from the message declarations at dev `1ac55c2` by `Tools/NexusTomorrow.ProtocolReference`. Don't edit it by hand: change the declaration's documentation and regenerate.

## Server to client

### `0x0179` TutorialShow

Offers a tutorial to the player. The client shows it only when the tutorial's Tutorial row allows it: its flags, level and prerequisite.

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x0179` | to client | fields | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `TutorialId` | 32 | unsigned | The tutorial, by id in the Tutorial table. |

## Where the code lives

| Piece | Path |
|---|---|
| Message declarations | `Source/NexusTomorrow.Network.World/Message/Model/Tutorial/` |
| This page's generator | `Tools/NexusTomorrow.ProtocolReference/` |
