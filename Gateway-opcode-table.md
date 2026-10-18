![reference, committed](https://img.shields.io/badge/reference-committed-2ea44f) ![verified 2026-10-18](https://img.shields.io/badge/verified-2026--10--18-6e7781) [![bootstrap 5aae370](https://img.shields.io/badge/bootstrap-5aae370-6e7781)](https://github.com/NexusTomorrow/server/commit/5aae370)

Every client message the gateway admits, with the owner it goes to and its limits.

> [!NOTE]
> Generated from the opcode table at bootstrap `5aae370` by `Tools/NexusTomorrow.ProtocolReference`. Don't edit it by hand: change the table and regenerate.

| Opcode | Message | Owner | Priority | Rate per second | Past the limit |
|---|---|---|---|---|---|
| `0x0241` | [PregameKeepAlive](Messages-Pregame#0x0241-pregamekeepalive) | Gateway | normal | 1 | drop |
| `0x025B` | [CharacterCreate](Messages-Pregame#0x025b-charactercreate) | Realm | normal | 1 | drop |
| `0x0352` | [CharacterDelete](Messages-Pregame#0x0352-characterdelete) | Realm | normal | 1 | drop |
| `0x058F` | [WorldHello](Messages-Pregame#0x058f-worldhello) | Account | normal | 1 | disconnect |
| `0x0592` | [LoginRequest](Messages-Pregame#0x0592-loginrequest) | Account | normal | 1 | disconnect |
| `0x0786` | [CharacterRename](Messages-Pregame#0x0786-characterrename) | Realm | normal | 1 | drop |
| `0x07DD` | [CharacterSelect](Messages-Pregame#0x07dd-characterselect) | Realm | normal | 1 | drop |
| `0x07E0` | [CharacterListRequest](Messages-Pregame#0x07e0-characterlistrequest) | Realm | normal | 2 | drop |

## Where the code lives

| Piece | Path |
|---|---|
| The opcode table | `Source/NexusTomorrow.Gateway/Catalog/OpcodeTable.cs` |
| This page's generator | `Tools/NexusTomorrow.ProtocolReference/` |
