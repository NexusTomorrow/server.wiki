![reference, committed](https://img.shields.io/badge/reference-committed-2ea44f) ![verified 2026-10-24](https://img.shields.io/badge/verified-2026--10--24-6e7781) [![dev f2ad749](https://img.shields.io/badge/dev-f2ad749-6e7781)](https://github.com/NexusTomorrow/server/commit/f2ad749)

Every message in the Info area: its opcode, direction, how far it is verified, and its fields.

> [!NOTE]
> Generated from the message declarations at dev `f2ad749` by `Tools/NexusTomorrow.ProtocolReference`. Don't edit it by hand: change the declaration's documentation and regenerate.

## Server to client

### `0x0106` GenericErrorNotify

Reports an error to the player by its code.

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x0106` | to client | fields | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `Error` | 8 | unsigned | The error, a GameLib.CodeEnumGenericError code. |

The client looks up its text for the code and raises GenericError with the code and the text.

### `0x0366` GameplaySystemDisabledChanged

Adds a value to the client's list of disabled gameplay systems, or removes it.

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x0366` | to client | purpose | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 3 | unsigned |
| `Unknown1` | 32 | unsigned |
| `Disabled` | 1 | unsigned |

GameLib.GetDisabledGameplaySystems returns the list, and the client raises DisabledGameplaySystemNotification.

### `0x04DA` HealthyGamingUpdate

Sets the player's healthy gaming state: whether it is enforced, the status and the time played.

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x04DA` | to client | purpose | |

| Field | Bits | Encoding |
|---|---|---|
| `Enforced` | 1 | unsigned |
| `Status` | 2 | unsigned |
| `SessionStartTime` | 64 | unsigned |
| `PriorPlayedSeconds` | 32 | unsigned |
| `Unknown4` | 32 | unsigned |

GameLib.GetHealthyGamingStatus returns the state. The client notifies the player on a timer whose period `Status` chooses, and raises HealthyGamingUpdate with its notices.

### `0x0598` PlayerInfoResponse

Answers `PlayerInfoRequest` with a player's name and faction.

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x0598` | to client | purpose | |

| Field | Bits | Encoding |
|---|---|---|
| `Summary` | | the fields below |
| `Summary.Unknown0` | 3 | unsigned |
| `Summary.PlayerId` | | the fields below |
| `Summary.PlayerId.RealmId` | 14 | unsigned |
| `Summary.PlayerId.Id` | 64 | unsigned |
| `Summary.Name` | varies | terminated wide string |
| `Summary.FactionId` | 14 | unsigned |

Every name lookup for the player takes its answer from this message or from `PlayerInfoDetailsResponse`. Of the detail requests waiting on the player, the client hands the player's info only to those of type 0, 1, 5 and 8; the others take it from `PlayerInfoDetailsResponse`.

### `0x0599` PlayerInfoDetailsResponse

Answers `PlayerInfoRequest` with a player's name and faction, and their path, class, level and last-online time.

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x0599` | to client | purpose | |

| Field | Bits | Encoding |
|---|---|---|
| `Summary` | | the fields below |
| `Summary.Unknown0` | 3 | unsigned |
| `Summary.PlayerId` | | the fields below |
| `Summary.PlayerId.RealmId` | 14 | unsigned |
| `Summary.PlayerId.Id` | 64 | unsigned |
| `Summary.Name` | varies | terminated wide string |
| `Summary.FactionId` | 14 | unsigned |
| `HasClassAndPath` | 1 | unsigned |
| `Path` | 3 | unsigned |
| `ClassId` | 14 | unsigned |
| `Level` | 32 | unsigned |
| `IsOffline` | 1 | unsigned |
| `LastOnlineDays` | 32 | float |

The client takes it as a `PlayerInfoResponse` first, which answers every name lookup for the player, then hands the details to every detail request waiting on the player.

### `0x059D` RealmNameResponse

Answers `RealmNameRequest` with a realm's name.

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x059D` | to client | fields | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `RealmId` | 14 | unsigned | The realm, as `RealmId` gave it. |
| `Name` | varies | wide string | The realm's name, which the client keeps and hands to the waiting callers. |

For Unit.RequestRealmName the client raises PlayerRealmName with the name.

### `0x0845` TimeOfDayChanged

Sets the world's time of day and the length of its day.

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x0845` | to client | fields | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `TimeOfDaySeconds` | 32 | unsigned | The world's time of day in seconds, which the client advances between updates. |
| `Unknown1` | 32 | unsigned | The client gives this value no meaning. It stores it but never reads it. |
| `DayLengthSeconds` | 32 | unsigned | The length of a day in seconds. The client advances the time of day at a rate of 86400 divided by it, so it is never 0. |

The client advances the time of day between updates and wraps it at 86400 seconds; GameLib.GetWorldTimeOfDay returns it.

## Client to server

### `0x0597` PlayerInfoRequest

Asks for a player's info.

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x0597` | to server | fields | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `RequestType` | 4 | unsigned | The feature asking: 0 mail; 1, 2 and 3 the friends list (2 for a friend, 3 for a rival, 1 for the others); 4 housing neighbors and a residence's owner; 5 loot and guild event logs; 8 guild event logs; 9 items; 10 matching. The client never sends 6 or 7. |
| `PlayerId` | | the fields below | The player asked about, by realm-scoped id. |
| `PlayerId.RealmId` | 14 | unsigned | The realm the id belongs to. |
| `PlayerId.Id` | 64 | unsigned | The id within its realm. What it identifies, a character or a residence, depends on the member that holds it. |

The server answers with `PlayerInfoResponse`, or with `PlayerInfoDetailsResponse` for the player's path, class, level and last-online time.

### `0x059C` RealmNameRequest

Asks for a realm's name.

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x059C` | to server | fields | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `RealmId` | 14 | unsigned | The realm, by realm id. |

The client asks for a realm whose name it does not hold, for Unit.RequestRealmName and the friends list. The server answers with `RealmNameResponse`.

## Where the code lives

| Piece | Path |
|---|---|
| Message declarations | `Source/NexusTomorrow.Network.World/Message/Model/Info/` |
| This page's generator | `Tools/NexusTomorrow.ProtocolReference/` |
