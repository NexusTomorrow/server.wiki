![reference, committed](https://img.shields.io/badge/reference-committed-2ea44f) ![verified 2026-10-24](https://img.shields.io/badge/verified-2026--10--24-6e7781) [![dev dd9b230](https://img.shields.io/badge/dev-dd9b230-6e7781)](https://github.com/NexusTomorrow/server/commit/dd9b230)

Every client message the gateway admits, with the owner it goes to and its limits.

> [!NOTE]
> Generated from the opcode table at dev `dd9b230` by `Tools/NexusTomorrow.ProtocolReference`. Don't edit it by hand: change the table and regenerate.

| Opcode | Message | Owner | Tag | Priority | Rate per second | Past the limit | Largest body | Admitted at |
|---|---|---|---|---|---|---|---|---|
| `0x00BF` | [LogoutRequest](Messages-WorldEntry#0x00bf-logoutrequest) | Map | `0x03` | normal | 2 | drop | the frame limit | fields |
| `0x00C0` | [LogoutConfirm](Messages-WorldEntry#0x00c0-logoutconfirm) | Map | `0x03` | normal | 2 | drop | the frame limit | fields |
| `0x00F2` | [WorldReady](Messages-WorldEntry#0x00f2-worldready) | Map | `0x03` | normal | 2 | drop | the frame limit | fields |
| `0x01C3` | [ChatSend](Messages-Chat#0x01c3-chatsend) | Realm | `0x0B` | normal | 4 | drop | 4,096 bytes | purpose |
| `0x0241` | [PregameKeepAlive](Messages-Pregame#0x0241-pregamekeepalive) | Gateway | untagged | normal | 1 | drop | the frame limit | fields |
| `0x025B` | [CharacterCreate](Messages-Pregame#0x025b-charactercreate) | Realm | untagged | normal | 1 | drop | the frame limit | fields |
| `0x0352` | [CharacterDelete](Messages-Pregame#0x0352-characterdelete) | Realm | untagged | normal | 1 | drop | the frame limit | fields |
| `0x058F` | [WorldHello](Messages-Pregame#0x058f-worldhello) | Account | untagged | normal | 1 | disconnect | the frame limit | fields |
| `0x0592` | [LoginRequest](Messages-Pregame#0x0592-loginrequest) | Account | untagged | normal | 1 | disconnect | the frame limit | fields |
| `0x0635` | [MovementControlReceipt](Messages-Movement#0x0635-movementcontrolreceipt) | Map | `0x03` | normal | 4 | drop | the frame limit | fields |
| `0x0637` | [ClientMovement](Messages-Movement#0x0637-clientmovement) | Map | `0x03` | high | 60 | drop | 2,048 bytes | purpose |
| `0x063A` | [ZoneChange](Messages-Movement#0x063a-zonechange) | Map | `0x03` | normal | 10 | drop | the frame limit | fields |
| `0x0786` | [CharacterRename](Messages-Pregame#0x0786-characterrename) | Realm | untagged | normal | 1 | drop | the frame limit | fields |
| `0x07DD` | [CharacterSelect](Messages-Pregame#0x07dd-characterselect) | Realm | untagged | normal | 1 | drop | the frame limit | fields |
| `0x07E0` | [CharacterListRequest](Messages-Pregame#0x07e0-characterlistrequest) | Realm | untagged | normal | 2 | drop | the frame limit | fields |

A message whose body is larger than its row's largest body ends the session before the body is read.

A row admitted at `purpose` is handled before its whole message reaches `fields`: every member its handler reads is verified.

## Where the code lives

| Piece | Path |
|---|---|
| The opcode table | `Source/NexusTomorrow.Gateway/Catalog/OpcodeTable.cs` |
| This page's generator | `Tools/NexusTomorrow.ProtocolReference/` |
