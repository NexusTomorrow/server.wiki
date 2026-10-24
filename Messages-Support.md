![reference, committed](https://img.shields.io/badge/reference-committed-2ea44f) ![verified 2026-10-24](https://img.shields.io/badge/verified-2026--10--24-6e7781) [![dev 052911f](https://img.shields.io/badge/dev-052911f-6e7781)](https://github.com/NexusTomorrow/server/commit/052911f)

Every message in the Support area: its opcode, direction, how far it is verified, and its fields.

> [!NOTE]
> Generated from the message declarations at dev `052911f` by `Tools/NexusTomorrow.ProtocolReference`. Don't edit it by hand: change the declaration's documentation and regenerate.

## Server to client

### `0x033E` CustomerSurveyAdded

Offers the player a customer survey.

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x033E` | to client | fields | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `SurveyId` | 14 | unsigned | The survey, as a CustomerSurvey row id; CustomerSurveyLib.CodeEnumCustomerSurvey names 1 to 10. |
| `ObjectId` | 32 | unsigned | What the survey is about; the client resolves it by the survey's type for the survey's title. |

The client adds the survey and its object to its pending surveys unless that pair is already pending, keeps at most 50, and raises NewCustomerSurveyRequest with the count. The player answers with `CustomerSurveyResponse`.

### `0x0972` SupportTicketResult

Reports whether the player's support ticket went through; the client raises AccountSupportTicketResult, which the chat log shows.

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x0972` | to client | fields | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `Success` | 1 | unsigned | True when the ticket was submitted, false when it failed. |

## Client to server

### `0x033F` CustomerSurveyResponse

The player's answers to a pending customer survey; the client drops the survey from its pending surveys as it sends them.

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x033F` | to server | fields | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `SurveyId` | 14 | unsigned | The survey, as `SurveyId` gave it. |
| `ObjectId` | 32 | unsigned | What the survey is about, as `ObjectId` gave it. |
| `Responses[0]` | 8 | unsigned | Up to four answers, one per question. |
| `Responses[1]` | 8 | unsigned | |
| `Responses[2]` | 8 | unsigned | |
| `Responses[3]` | 8 | unsigned | |
| `Comment` | varies | wide string | The player's comment. |

The client writes this one layout whatever the survey.

### `0x06C5` PlayerReport

Reports a player: the ReportPlayer confirm action's request, sending the report a PrepareInfractionReport binding built.

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x06C5` | to server | purpose | |

| Field | Bits | Encoding |
|---|---|---|
| `PlayerId` | | the fields below |
| `PlayerId.RealmId` | 14 | unsigned |
| `PlayerId.Id` | 64 | unsigned |
| `Reason` | 3 | unsigned |
| `Source` | 4 | unsigned |
| `ReportedText` | varies | wide string |
| `SourceObjectId` | 64 | unsigned |
| `Unknown5` | 32 | float |
| `PermanentIgnore` | 1 | unsigned |

### `0x06D1` SupportTicketSubmit

Submits a support ticket: the SubmitSupportTicket confirm action's request, which the client sends only once both categories are set.

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x06D1` | to server | purpose | |

| Field | Bits | Encoding |
|---|---|---|
| `CategoryId` | 16 | unsigned |
| `SubcategoryId` | 16 | unsigned |
| `Position.X` | 32 | float |
| `Position.Y` | 32 | float |
| `Position.Z` | 32 | float |
| `Unknown3` | varies | wide string |
| `Unknown4` | varies | wide string |
| `Language` | 32 | unsigned |

### `0x0830` BugReport

Reports a bug: the GameLib.ReportBug request, with the bug's subcategory and the unit and quest the player picked for it.

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x0830` | to server | purpose | |

| Field | Bits | Encoding |
|---|---|---|
| `SubcategoryId` | 16 | unsigned |
| `UnitId` | 32 | unsigned |
| `QuestId` | 32 | unsigned |
| `Unknown3` | varies | wide string |

### `0x0831` SupportStuck

Asks for a stuck player's recall: the GameLib.SupportStuck request, which the client sends only once its check finds the action's recall can be cast.

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x0831` | to server | fields | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `Action` | 3 | unsigned | The recall the player chose. |
| `ClientCastId` | 32 | unsigned | The recall's cast, by the client's own id for it. |

### `0x0833` SuggestionSubmit

Sends the player's suggestion, the request one of the client's chat commands makes.

| Opcode | Direction | Verified to | Mark |
|---|---|---|---|
| `0x0833` | to server | purpose | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | varies | wide string |

## Where the code lives

| Piece | Path |
|---|---|
| Message declarations | `Source/NexusTomorrow.Network.World/Message/Model/Support/` |
| This page's generator | `Tools/NexusTomorrow.ProtocolReference/` |
