![reference, committed](https://img.shields.io/badge/reference-committed-2ea44f) ![verified 2026-10-23](https://img.shields.io/badge/verified-2026--10--23-6e7781) [![dev c0cf87f](https://img.shields.io/badge/dev-c0cf87f-6e7781)](https://github.com/NexusTomorrow/server/commit/c0cf87f)

Every message in the Mail area: its opcode, direction, how far it is verified, and its fields.

> [!NOTE]
> Generated from the message declarations at dev `c0cf87f` by `Tools/NexusTomorrow.ProtocolReference`. Don't edit it by hand: change the declaration's documentation and regenerate.

## Server to client

### `0x0143` Server0143

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0143` | server to client | unverified | | |

| Field | Bits | Encoding |
|---|---|---|
| (none) | 0 | |

### `0x0566` ItemDeprecationAlert

Mails for which the client raises its ItemDeprecationAlert event, passing the mail.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0566` | server to client | fields | | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `MailIds count` | 32 | unsigned | |
| `MailIds` | | array, counted by `MailIds count` | The mails, by id. |
| `MailIds[]` | 64 | unsigned | |

For a listed mail it holds the client raises the event at once; it keeps the other ids and raises the event when that mail arrives.

### `0x05A2` MailResult

The result of a mail action on one mail.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x05A2` | server to client | purpose | | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned |
| `MailId` | 64 | unsigned |
| `Result` | 8 | unsigned |

Any result but 0 the client raises as its MailResult event. On 0 with `Unknown0` 2 or 3, for a mail it holds, it clears the mail's gift and CoD amounts and marks it read and not returnable.

### `0x05A3` AvailableMail

Adds mails to the client's mailbox; a mail it already holds is left as it is. If it added any, the client raises its AvailableMail event.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x05A3` | server to client | purpose | | |

| Field | Bits | Encoding |
|---|---|---|
| `IsNewMail` | 1 | unsigned |
| `Mails count` | 32 | unsigned |
| `Mails` | | array, counted by `Mails count` |
| `Mails[].MailId` | 64 | unsigned |
| `Mails[].SenderType` | 32 | unsigned |
| `Mails[].Unknown2` | 14 | unsigned |
| `Mails[].Unknown3` | varies | wide string |
| `Mails[].Unknown4` | varies | wide string |
| `Mails[].Unknown5` | 21 | unsigned |
| `Mails[].Unknown6` | 21 | unsigned |
| `Mails[].Unknown7` | 18 | unsigned |
| `Mails[].Unknown8` | 4 | unsigned |
| `Mails[].GiftAmount` | 64 | unsigned |
| `Mails[].CodAmount` | 64 | unsigned |
| `Mails[].Expiration` | 32 | float |
| `Mails[].Flags` | 32 | unsigned |
| `Mails[].Unknown13` | | the fields below |
| `Mails[].Unknown13.RealmId` | 14 | unsigned |
| `Mails[].Unknown13.Id` | 64 | unsigned |
| `Mails[].Unknown14 count` | 32 | unsigned |
| `Mails[].Unknown14` | | array, counted by `Mails[].Unknown14 count` |
| `Mails[].Unknown14[].Unknown0` | 18 | unsigned |
| `Mails[].Unknown14[].Unknown1` | 32 | unsigned |
| `Mails[].Unknown14[].Unknown2` | 32 | unsigned |
| `Mails[].Unknown14[].Unknown3` | 64 | unsigned |
| `Mails[].Unknown14[].Unknown4` | 32 | unsigned |
| `Mails[].Unknown14[].Unknown5` | 64 | unsigned |
| `Mails[].Unknown14[].Unknown6` | 18 | unsigned |
| `Mails[].Unknown14[].Unknown7[0]` | 32 | unsigned |
| `Mails[].Unknown14[].Unknown7[1]` | 32 | unsigned |
| `Mails[].Unknown14[].Unknown7[2]` | 32 | unsigned |
| `Mails[].Unknown14[].Unknown7[3]` | 32 | unsigned |
| `Mails[].Unknown14[].Unknown7[4]` | 32 | unsigned |
| `Mails[].Unknown14[].Unknown8[0]` | 32 | unsigned |
| `Mails[].Unknown14[].Unknown8[1]` | 32 | unsigned |
| `Mails[].Unknown14[].Unknown8[2]` | 32 | unsigned |
| `Mails[].Unknown14[].Unknown8[3]` | 32 | unsigned |
| `Mails[].Unknown14[].Unknown8[4]` | 32 | unsigned |
| `Mails[].Unknown14[].Unknown8[5]` | 32 | unsigned |
| `Mails[].Unknown14[].Unknown8[6]` | 32 | unsigned |
| `Mails[].Unknown14[].Unknown8[7]` | 32 | unsigned |

### `0x05A7` UnavailableMail

Removes one mail from the client's mailbox.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x05A7` | server to client | fields | | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `MailId` | 64 | unsigned | The mail. |

The client then raises its UnavailableMail event with the mail's id.

### `0x05A8` MailAttachmentResult

Removes one attachment from a mail the client holds when `Result` is 0, and marks the mail read and not returnable.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x05A8` | server to client | fields | | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `MailId` | 64 | unsigned | The mail. |
| `Result` | 8 | unsigned | 0 to remove the attachment; any other value is a GameLib.CodeEnumGenericError code. |
| `AttachmentIndex` | 32 | unsigned | The attachment's position among the mail's attachments; the client ignores a position past the last. |

Any other result the client raises as its MailResult event, changing nothing.

## Client to server

### `0x011E` MailDeleteMessages

Deletes mails: the request the script calls MailSystemLib DeleteMessage and DeleteMultipleMessages send.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x011E` | client to server | fields | | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `MailIds count` | 32 | unsigned | |
| `MailIds` | | array, counted by `MailIds count` | The mails, by id. |
| `MailIds[]` | 64 | unsigned | |

The client sends only mails it holds, each once.

### `0x0122` MailMarkAsRead

Marks mails read: the request the script calls MailSystemLib MarkAsRead and MarkMultipleMessagesAsRead send.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0122` | client to server | fields | | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `MailIds count` | 32 | unsigned | |
| `MailIds` | | array, counted by `MailIds count` | The mails, by id. |
| `MailIds[]` | 64 | unsigned | |

The client marks the mails read itself as it sends, and sends only mails it holds that were unread, each once.

### `0x0123` MailPayCod

Pays a mail's CoD: the request the script call MailSystemLib PayCoD sends.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0123` | client to server | fields | | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `MailId` | 64 | unsigned | The mail. |
| `MailboxUnitId` | 32 | unsigned | The mailbox, as a unit id. |

### `0x0124` MailReturnToSender

Returns a mail to its sender: the request the script call MailSystemLib ReturnToSender sends.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0124` | client to server | fields | | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `MailId` | 64 | unsigned | The mail. |

The client sends it only for a mail it holds whose flags lack 0x8; otherwise it raises GameLib.CodeEnumGenericError.Mail_DoesNotExist or Mail_CannotReturn as its MailResult event.

### `0x0125` MailTakeAllAttachments

Takes all attachments from one or more mails: the request the script calls MailSystemLib TakeAllAttachments and TakeAllAttachmentsFromMultipleMessages send.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0125` | client to server | fields | | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `MailIds count` | 32 | unsigned | |
| `MailIds` | | array, counted by `MailIds count` | The mails, by id. |
| `MailIds[]` | 64 | unsigned | |
| `MailboxUnitId` | 32 | unsigned | The mailbox, as a unit id. |

The client sends only mails it holds, each once.

### `0x0126` MailTakeAttachment

Takes one attachment from a mail: the request the script call MailSystemLib TakeAttachment sends.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0126` | client to server | fields | | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `MailId` | 64 | unsigned | The mail. |
| `AttachmentIndex` | 32 | unsigned | The attachment's position among the mail's attachments. |
| `MailboxUnitId` | 32 | unsigned | The mailbox, as a unit id. |

### `0x0127` MailTakeMoney

Takes a mail's money: the request the script call MailSystemLib TakeMoney sends.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0127` | client to server | fields | | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `MailId` | 64 | unsigned | The mail. |
| `MailboxUnitId` | 32 | unsigned | The mailbox, as a unit id. |

### `0x0168` Client0168

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0168` | client to server | unverified | | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | varies | wide string |
| `Unknown1` | varies | wide string |
| `Unknown2` | varies | wide string |
| `Unknown3` | varies | wide string |
| `Unknown4` | 64 | unsigned |
| `Unknown5` | 64 | unsigned |
| `Unknown6` | 2 | unsigned |
| `Unknown7` | 32 | unsigned |
| `Unknown8[0]` | 64 | unsigned |
| `Unknown8[1]` | 64 | unsigned |
| `Unknown8[2]` | 64 | unsigned |
| `Unknown8[3]` | 64 | unsigned |
| `Unknown8[4]` | 64 | unsigned |
| `Unknown8[5]` | 64 | unsigned |
| `Unknown8[6]` | 64 | unsigned |
| `Unknown8[7]` | 64 | unsigned |
| `Unknown8[8]` | 64 | unsigned |
| `Unknown8[9]` | 64 | unsigned |

## Where the code lives

| Piece | Path |
|---|---|
| Message declarations | `Source/NexusTomorrow.Network.World/Message/Model/Mail/` |
| This page's generator | `Tools/NexusTomorrow.ProtocolReference/` |
