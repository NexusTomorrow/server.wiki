![reference, committed](https://img.shields.io/badge/reference-committed-2ea44f) ![verified 2026-10-23](https://img.shields.io/badge/verified-2026--10--23-6e7781) [![dev 088145a](https://img.shields.io/badge/dev-088145a-6e7781)](https://github.com/NexusTomorrow/server/commit/088145a)

Every message in the Housing area: its opcode, direction, how far it is verified, and its fields.

> [!NOTE]
> Generated from the message declarations at dev `088145a` by `Tools/NexusTomorrow.ProtocolReference`. Don't edit it by hand: change the declaration's documentation and regenerate.

## Server to client

### `0x010E` HousingBasics

Tells the client which residence the player is in, and its privacy.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x010E` | server to client | purpose | | |

| Field | Bits | Encoding |
|---|---|---|
| `ResidenceId` | 64 | unsigned |
| `Unknown1` | 64 | unsigned |
| `PrivacyFlags` | 32 | unsigned |

The client raises HousingPrivacyUpdated with bit 0 of the privacy flags.

### `0x024D` HousingCommunityRenameResult

Reports the result of renaming a community: the answer to `HousingRenameCommunity`.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x024D` | server to client | fields | | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `Unknown0` | | the fields below | The client gives this value no meaning. |
| `Unknown0.RealmId` | 14 | unsigned | The realm the id belongs to. |
| `Unknown0.Id` | 64 | unsigned | The id within its realm. What it identifies, a character or a residence, depends on the member that holds it. |
| `Result` | 7 | unsigned | The result, which the client passes to CommunityRenameResult. |

The client raises CommunityRenameResult with the result, for results 0, 1, 14, 47, 56 and 65 only.

### `0x04DD` HousingCommunityPlacedResidences

Lists the residences placed in the player's community.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x04DD` | server to client | fields | | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `Residences count` | 32 | unsigned | |
| `Residences` | | array, counted by `Residences count` | The placed residences. |
| `Residences[].Unknown0` | | the fields below | The client gives this value no meaning. |
| `Residences[].Unknown0.RealmId` | 14 | unsigned | The realm the id belongs to. |
| `Residences[].Unknown0.Id` | 64 | unsigned | The id within its realm. What it identifies, a character or a residence, depends on the member that holds it. |
| `Residences[].PlayerName` | varies | wide string | The residence's owner, by name: the event's strPlayerName. |
| `Residences[].PropertyIndex` | 32 | unsigned | The plot it occupies, from 0: the event's nPropertyIndex. |

The client raises HousingCommunityPlacedResidencesListRecieved with each residence's owner and plot.

### `0x04DE` Server04DE

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x04DE` | server to client | unverified | | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned; counts `Unknown2` |
| `Unknown1` | 32 | unsigned |
| `Unknown2` | | array, counted by `Unknown0` |
| `Unknown2[].Unknown0` | | the fields below |
| `Unknown2[].Unknown0.RealmId` | 14 | unsigned |
| `Unknown2[].Unknown0.Id` | 64 | unsigned |
| `Unknown2[].Unknown1` | 64 | unsigned |
| `Unknown2[].Unknown2` | 32 | unsigned |
| `Unknown2[].Unknown3` | 32 | unsigned |
| `Unknown2[].Unknown4` | 32 | unsigned |
| `Unknown2[].Unknown5` | 32 | unsigned |
| `Unknown2[].Unknown6` | 32 | unsigned |
| `Unknown2[].Unknown7` | 32 | float |
| `Unknown2[].Unknown8.X` | 32 | float |
| `Unknown2[].Unknown8.Y` | 32 | float |
| `Unknown2[].Unknown8.Z` | 32 | float |
| `Unknown2[].Unknown9.X` | 32 | float |
| `Unknown2[].Unknown9.Y` | 32 | float |
| `Unknown2[].Unknown9.Z` | 32 | float |
| `Unknown2[].Unknown9.W` | 32 | float |
| `Unknown2[].Unknown10` | 32 | unsigned |
| `Unknown2[].Unknown11` | 32 | unsigned |
| `Unknown2[].Unknown12` | 64 | unsigned |
| `Unknown2[].Unknown13` | 14 | unsigned |

### `0x04DF` HousingResidences

Updates the residences the client holds: it adds or refreshes each residence listed, or removes it when the record says so.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x04DF` | server to client | purpose | | |

| Field | Bits | Encoding |
|---|---|---|
| `Residences count` | 32 | unsigned |
| `Residences` | | array, counted by `Residences count` |
| `Residences[].Id` | | the fields below |
| `Residences[].Id.RealmId` | 14 | unsigned |
| `Residences[].Id.Id` | 64 | unsigned |
| `Residences[].Unknown1` | 64 | unsigned |
| `Residences[].OwnerId` | 64 | unsigned |
| `Residences[].OwnerGuildId` | 64 | unsigned |
| `Residences[].Kind` | 14 | unsigned |
| `Residences[].Unknown5` | 32 | unsigned |
| `Residences[].PropertyName` | varies | wide string |
| `Residences[].PropertyInfoId` | 32 | unsigned |
| `Residences[].Unknown8` | 32 | unsigned |
| `Residences[].Unknown9` | 32 | unsigned |
| `Residences[].Unknown10` | 32 | unsigned |
| `Residences[].Unknown11` | 32 | unsigned |
| `Residences[].Unknown12` | 32 | unsigned |
| `Residences[].Unknown13` | 32 | unsigned |
| `Residences[].Unknown14` | 32 | unsigned |
| `Residences[].Unknown15` | 32 | unsigned |
| `Residences[].Flags` | 32 | unsigned |
| `Residences[].HarvestSplit` | 32 | unsigned |
| `Residences[].GardenSplit` | 32 | unsigned |
| `Residences[].Unknown19[0]` | 64 | unsigned |
| `Residences[].Unknown19[1]` | 64 | unsigned |
| `Residences[].Unknown19[2]` | 64 | unsigned |
| `Residences[].Unknown19[3]` | 64 | unsigned |
| `Residences[].Unknown19[4]` | 64 | unsigned |
| `Residences[].Unknown19[5]` | 64 | unsigned |
| `Residences[].Unknown19[6]` | 64 | unsigned |
| `Residences[].Unknown19[7]` | 64 | unsigned |
| `Residences[].Removed` | 1 | unsigned |

### `0x04E1` Server04E1

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x04E1` | server to client | unverified | | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | | the fields below |
| `Unknown0.RealmId` | 14 | unsigned |
| `Unknown0.Id` | 64 | unsigned |
| `Unknown1 count` | 32 | unsigned |
| `Unknown1` | | array, counted by `Unknown1 count` |
| `Unknown1[].Unknown0` | 32 | unsigned |
| `Unknown1[].Unknown1` | 32 | unsigned |
| `Unknown1[].Unknown2` | 32 | unsigned |
| `Unknown1[].Unknown3` | 32 | unsigned |
| `Unknown1[].Unknown4[0]` | 32 | unsigned |
| `Unknown1[].Unknown4[1]` | 32 | unsigned |
| `Unknown1[].Unknown4[2]` | 32 | unsigned |
| `Unknown1[].Unknown4[3]` | 32 | unsigned |
| `Unknown1[].Unknown4[4]` | 32 | unsigned |
| `Unknown1[].Unknown5[0]` | 32 | unsigned |
| `Unknown1[].Unknown5[1]` | 32 | unsigned |
| `Unknown1[].Unknown5[2]` | 32 | unsigned |
| `Unknown1[].Unknown5[3]` | 32 | unsigned |
| `Unknown1[].Unknown5[4]` | 32 | unsigned |
| `Unknown1[].Unknown6` | 32 | unsigned |
| `Unknown1[].Unknown7` | 32 | float |
| `Unknown1[].Unknown8` | 3 | unsigned |
| `Unknown1[].Unknown9` | 32 | unsigned |
| `Unknown1[].Unknown10` | 32 | float |
| `Unknown1[].Unknown11` | 32 | float |

### `0x0501` Server0501

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0501` | server to client | unverified | | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 64 | unsigned |
| `Unknown1` | 14 | unsigned |
| `Unknown2` | 14 | unsigned |
| `Unknown3` | 64 | unsigned |
| `Unknown4` | varies | wide string |
| `Unknown5` | 32 | unsigned |
| `Unknown6` | 32 | unsigned |
| `Unknown7` | 32 | unsigned |

### `0x0506` Server0506

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0506` | server to client | unverified | | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 14 | unsigned |
| `Unknown1 count` | 32 | unsigned |
| `Unknown1` | | array, counted by `Unknown1 count` |
| `Unknown1[].Unknown0` | 64 | unsigned |
| `Unknown1[].Unknown1` | 14 | unsigned |
| `Unknown1[].Unknown2` | 14 | unsigned |
| `Unknown1[].Unknown3` | 64 | unsigned |
| `Unknown1[].Unknown4` | varies | wide string |
| `Unknown1[].Unknown5` | 32 | unsigned |
| `Unknown1[].Unknown6` | 32 | unsigned |
| `Unknown1[].Unknown7` | 32 | unsigned |

### `0x0507` HousingNeighbors

Lists the player's neighbors.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0507` | server to client | purpose | | |

| Field | Bits | Encoding |
|---|---|---|
| `Neighbors count` | 32 | unsigned |
| `Neighbors` | | array, counted by `Neighbors count` |
| `Neighbors[].Unknown0` | 64 | unsigned |
| `Neighbors[].Unknown1` | 64 | unsigned |
| `Neighbors[].CharacterId` | | the fields below |
| `Neighbors[].CharacterId.RealmId` | 14 | unsigned |
| `Neighbors[].CharacterId.Id` | 64 | unsigned |
| `Neighbors[].Permission` | 32 | unsigned |

The client skips a record for the player's own character.

### `0x0508` HousingVendorList

Lists what a residence's vendor offers.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0508` | server to client | purpose | | |

| Field | Bits | Encoding |
|---|---|---|
| `Items count` | 32 | unsigned |
| `Items` | | array, counted by `Items count` |
| `Items[].Unknown0` | 64 | unsigned |
| `Items[].PlugItemId` | 32 | unsigned |
| `Items[].Unknown2` | 32 | unsigned |
| `Items[].Unknown3` | 32 | unsigned |
| `Unknown1` | 2 | unsigned |

### `0x0514` HousingNeighborInviteReceived

Tells the player of an invitation to be someone's neighbor.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0514` | server to client | purpose | | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | | the fields below |
| `Unknown0.RealmId` | 14 | unsigned |
| `Unknown0.Id` | 64 | unsigned |
| `InviterName` | varies | wide string |

The client keeps the invitation and raises HousingNeighborInviteRecieved with the inviter's name.

### `0x0519` HousingNeighborUpdate

Changes one of the player's neighbors.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0519` | server to client | purpose | | |

| Field | Bits | Encoding |
|---|---|---|
| `Neighbor` | | the fields below |
| `Neighbor.Unknown0` | 64 | unsigned |
| `Neighbor.Unknown1` | 64 | unsigned |
| `Neighbor.CharacterId` | | the fields below |
| `Neighbor.CharacterId.RealmId` | 14 | unsigned |
| `Neighbor.CharacterId.Id` | 64 | unsigned |
| `Neighbor.Permission` | 32 | unsigned |
| `Unknown1` | 3 | unsigned |

### `0x051F` HousingCrateAllDecorOnPlot

Crates the decor on one of a residence's plots.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x051F` | server to client | purpose | | |

| Field | Bits | Encoding |
|---|---|---|
| `ResidenceId` | | the fields below |
| `ResidenceId.RealmId` | 14 | unsigned |
| `ResidenceId.Id` | 64 | unsigned |
| `Unknown1` | 32 | unsigned |

### `0x0526` HousingRandomCommunityList

Lists communities the player can visit at random.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0526` | server to client | purpose | | |

| Field | Bits | Encoding |
|---|---|---|
| `Communities count` | 32 | unsigned |
| `Communities` | | array, counted by `Communities count` |
| `Communities[].CommunityId` | | the fields below |
| `Communities[].CommunityId.RealmId` | 14 | unsigned |
| `Communities[].CommunityId.Id` | 64 | unsigned |
| `Communities[].ResidenceName` | varies | wide string |
| `Communities[].LeaderName` | varies | wide string |

HousingLib.RequestRandomCommunityVisit sends a listed community's id back as `CommunityId`.

### `0x0527` HousingRandomResidenceList

Lists residences the player can visit at random.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0527` | server to client | purpose | | |

| Field | Bits | Encoding |
|---|---|---|
| `Residences count` | 32 | unsigned |
| `Residences` | | array, counted by `Residences count` |
| `Residences[].OwnerId` | | the fields below |
| `Residences[].OwnerId.RealmId` | 14 | unsigned |
| `Residences[].OwnerId.Id` | 64 | unsigned |
| `Residences[].OwnerName` | varies | wide string |
| `Residences[].ResidenceName` | varies | wide string |

HousingLib.RequestRandomVisit sends a listed owner's id back as `PlayerId`.

### `0x0533` HousingOwnership

Updates a residence's ownership state.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0533` | server to client | purpose | | |

| Field | Bits | Encoding |
|---|---|---|
| `ResidenceId` | | the fields below |
| `ResidenceId.RealmId` | 14 | unsigned |
| `ResidenceId.Id` | 64 | unsigned |
| `Unknown1` | 32 | unsigned |

For a value of 1 or 2 the client raises HousingOwnershipRecieved; for any other it closes the ownership panel when the residence is the current one.

### `0x0536` HousingOperationResult

Reports the result of a housing operation.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0536` | server to client | fields | | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `Unknown0` | | the fields below | The client gives this value no meaning. |
| `Unknown0.RealmId` | 14 | unsigned | The realm the id belongs to. |
| `Unknown0.Id` | 64 | unsigned | The id within its realm. What it identifies, a character or a residence, depends on the member that holds it. |
| `PlayerName` | varies | wide string | The player the result concerns, by name. |
| `Result` | 7 | unsigned | A HousingLib.HousingResult value. |

The client raises HousingResult with the name and the result; for results 12, 13 and 44 it also raises HousingNeighborInviteDeclined with the name, and for 16 HousingNeighborInviteAccepted.

### `0x053A` HousingAttachUnitToDecor

Attaches a unit to a piece of a residence's decor.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x053A` | server to client | purpose | | |

| Field | Bits | Encoding |
|---|---|---|
| `ResidenceId` | | the fields below |
| `ResidenceId.RealmId` | 14 | unsigned |
| `ResidenceId.Id` | 64 | unsigned |
| `Unknown1` | 64 | unsigned |
| `Unknown2` | 32 | unsigned |

### `0x053B` HousingBuildState

Updates the build on one of a residence's plots.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x053B` | server to client | purpose | | |

| Field | Bits | Encoding |
|---|---|---|
| `ResidenceId` | | the fields below |
| `ResidenceId.RealmId` | 14 | unsigned |
| `ResidenceId.Id` | 64 | unsigned |
| `Unknown1` | 32 | unsigned |
| `Unknown2` | 32 | unsigned |
| `Unknown3` | 3 | unsigned |

When a build starts, the client raises HousingBuildStarted with the plot's index plus one.

### `0x0958` Server0958

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0958` | server to client | unverified | | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 32 | unsigned |
| `Unknown1` | 16 | unsigned |
| `Unknown2` | 16 | unsigned |
| `Unknown3 count` | 8 | unsigned |
| `Unknown3` | | array, counted by `Unknown3 count` |
| `Unknown3[].Unknown0` | 8 | unsigned |
| `Unknown3[].Unknown1` | 32 | unsigned |
| `Unknown3[].Unknown2` | 32 | unsigned |
| `Unknown3[].Unknown3` | 2 | unsigned |

## Client to server

### `0x00C9` HousingSetResidencePrivacyLevel

Sets the residence's privacy level: the request Residence:SetResidencePrivacyLevel sends, among others.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x00C9` | client to server | fields | | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `PrivacyLevel` | 32 | unsigned | A HousingLib.ResidencePrivacyLevel value: the script call's second argument; the client's other senders send 0 (Public) and 3 (Private). |

It names no residence.

### `0x04E6` Client04E6

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x04E6` | client to server | unverified | | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | | the fields below |
| `Unknown0.RealmId` | 14 | unsigned |
| `Unknown0.Id` | 64 | unsigned |
| `Unknown1` | 64 | unsigned |
| `Unknown2` | 32 | unsigned |
| `Unknown3` | 3 | unsigned |
| `Unknown4.X` | 32 | float |
| `Unknown4.Y` | 32 | float |
| `Unknown4.Z` | 32 | float |
| `Unknown5.X` | 32 | float |
| `Unknown5.Y` | 32 | float |
| `Unknown5.Z` | 32 | float |
| `Unknown5.W` | 32 | float |

### `0x04E7` HousingAddItemToCrate

Puts an inventory item into the housing crate: the request HousingLib.AddItemToCrate sends.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x04E7` | client to server | fields | | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `ItemId` | 64 | unsigned | The item, by id. |

The client sends it only for an item with a HousingDecorInfo row.

### `0x04EA` HousingRequestCommunityRemoveResidence

Asks to remove the player's residence from its community: the request HousingLib.RequestCommunityRemoveResidence sends.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x04EA` | client to server | fields | | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `ResidenceId` | | the fields below | The player's own residence. |
| `ResidenceId.RealmId` | 14 | unsigned | The realm the id belongs to. |
| `ResidenceId.Id` | 64 | unsigned | The id within its realm. What it identifies, a character or a residence, depends on the member that holds it. |

The client sends it only while the player has a residence of its own and is in a guild of type 7.

### `0x04EC` HousingCrateAllDecor

Puts all decor of the player's current residence into the crate: the request HousingLib.CrateAllDecor sends.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x04EC` | client to server | fields | | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `ResidenceId` | | the fields below | The residence the player is on. |
| `ResidenceId.RealmId` | 14 | unsigned | The realm the id belongs to. |
| `ResidenceId.Id` | 64 | unsigned | The id within its realm. What it identifies, a character or a residence, depends on the member that holds it. |

### `0x04F5` Client04F5

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x04F5` | client to server | unverified | | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0 count` | 32 | unsigned |
| `Unknown0` | | array, counted by `Unknown0 count` |
| `Unknown0[].Unknown0` | | the fields below |
| `Unknown0[].Unknown0.RealmId` | 14 | unsigned |
| `Unknown0[].Unknown0.Id` | 64 | unsigned |
| `Unknown0[].Unknown1` | 64 | unsigned |
| `Unknown0[].Unknown2` | 32 | unsigned |
| `Unknown0[].Unknown3` | 16 | unsigned |
| `Unknown0[].Unknown4` | 16 | unsigned |
| `Unknown0[].Unknown5` | 32 | unsigned |
| `Unknown0[].Unknown6` | 32 | unsigned |
| `Unknown0[].Unknown7` | 32 | unsigned |
| `Unknown0[].Unknown8` | 32 | float |
| `Unknown0[].Unknown9.X` | 32 | float |
| `Unknown0[].Unknown9.Y` | 32 | float |
| `Unknown0[].Unknown9.Z` | 32 | float |
| `Unknown0[].Unknown10.X` | 32 | float |
| `Unknown0[].Unknown10.Y` | 32 | float |
| `Unknown0[].Unknown10.Z` | 32 | float |
| `Unknown0[].Unknown10.W` | 32 | float |
| `Unknown0[].Unknown11` | 32 | unsigned |
| `Unknown0[].Unknown12` | 32 | unsigned |
| `Unknown0[].Unknown13` | 64 | unsigned |
| `Unknown0[].Unknown14` | 14 | unsigned |

### `0x050A` Client050A

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x050A` | client to server | unverified | | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | | the fields below |
| `Unknown0.RealmId` | 14 | unsigned |
| `Unknown0.Id` | 64 | unsigned |
| `Unknown1` | 32 | unsigned |
| `Unknown2` | 32 | unsigned |
| `Unknown3` | 32 | unsigned |
| `Unknown4` | 32 | unsigned |
| `Unknown5` | 32 | unsigned |
| `Unknown6` | 32 | unsigned |
| `Unknown7` | 32 | unsigned |
| `Unknown8` | 3 | unsigned |

### `0x050B` Client050B

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x050B` | client to server | unverified | | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 3 | unsigned |
| `Unknown1` | 32 | unsigned; counts `Unknown2`, `Unknown3` |
| `Unknown2` | | array, counted by `Unknown1` |
| `Unknown2[].Unknown0` | | the fields below |
| `Unknown2[].Unknown0.Unknown0` | | the fields below |
| `Unknown2[].Unknown0.Unknown0.RealmId` | 14 | unsigned |
| `Unknown2[].Unknown0.Unknown0.Id` | 64 | unsigned |
| `Unknown2[].Unknown0.Unknown1` | 64 | unsigned |
| `Unknown2[].Unknown0.Unknown2` | 32 | unsigned |
| `Unknown2[].Unknown0.Unknown3` | 16 | unsigned |
| `Unknown2[].Unknown0.Unknown4` | 16 | unsigned |
| `Unknown2[].Unknown0.Unknown5` | 32 | unsigned |
| `Unknown2[].Unknown0.Unknown6` | 32 | unsigned |
| `Unknown2[].Unknown0.Unknown7` | 32 | unsigned |
| `Unknown2[].Unknown0.Unknown8` | 32 | float |
| `Unknown2[].Unknown0.Unknown9.X` | 32 | float |
| `Unknown2[].Unknown0.Unknown9.Y` | 32 | float |
| `Unknown2[].Unknown0.Unknown9.Z` | 32 | float |
| `Unknown2[].Unknown0.Unknown10.X` | 32 | float |
| `Unknown2[].Unknown0.Unknown10.Y` | 32 | float |
| `Unknown2[].Unknown0.Unknown10.Z` | 32 | float |
| `Unknown2[].Unknown0.Unknown10.W` | 32 | float |
| `Unknown2[].Unknown0.Unknown11` | 32 | unsigned |
| `Unknown2[].Unknown0.Unknown12` | 32 | unsigned |
| `Unknown2[].Unknown0.Unknown13` | 64 | unsigned |
| `Unknown2[].Unknown0.Unknown14` | 14 | unsigned |
| `Unknown3` | | array, counted by `Unknown1` |
| `Unknown3[]` | 1 | unsigned |

### `0x050D` Client050D

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x050D` | client to server | unverified | | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0[0]` | 32 | unsigned |
| `Unknown0[1]` | 32 | unsigned |
| `Unknown0[2]` | 32 | unsigned |
| `Unknown0[3]` | 32 | unsigned |
| `Unknown0[4]` | 32 | unsigned |
| `Unknown0[5]` | 32 | unsigned |
| `Unknown1[0]` | | the fields below |
| `Unknown1[0].Unknown0` | | the fields below |
| `Unknown1[0].Unknown0.RealmId` | 14 | unsigned |
| `Unknown1[0].Unknown0.Id` | 64 | unsigned |
| `Unknown1[0].Unknown1` | 64 | unsigned |
| `Unknown1[0].Unknown2` | 32 | unsigned |
| `Unknown1[0].Unknown3` | 16 | unsigned |
| `Unknown1[0].Unknown4` | 16 | unsigned |
| `Unknown1[0].Unknown5` | 32 | unsigned |
| `Unknown1[0].Unknown6` | 32 | unsigned |
| `Unknown1[0].Unknown7` | 32 | unsigned |
| `Unknown1[0].Unknown8` | 32 | float |
| `Unknown1[0].Unknown9.X` | 32 | float |
| `Unknown1[0].Unknown9.Y` | 32 | float |
| `Unknown1[0].Unknown9.Z` | 32 | float |
| `Unknown1[0].Unknown10.X` | 32 | float |
| `Unknown1[0].Unknown10.Y` | 32 | float |
| `Unknown1[0].Unknown10.Z` | 32 | float |
| `Unknown1[0].Unknown10.W` | 32 | float |
| `Unknown1[0].Unknown11` | 32 | unsigned |
| `Unknown1[0].Unknown12` | 32 | unsigned |
| `Unknown1[0].Unknown13` | 64 | unsigned |
| `Unknown1[0].Unknown14` | 14 | unsigned |
| `Unknown1[1]` | | the fields below |
| `Unknown1[1].Unknown0` | | the fields below |
| `Unknown1[1].Unknown0.RealmId` | 14 | unsigned |
| `Unknown1[1].Unknown0.Id` | 64 | unsigned |
| `Unknown1[1].Unknown1` | 64 | unsigned |
| `Unknown1[1].Unknown2` | 32 | unsigned |
| `Unknown1[1].Unknown3` | 16 | unsigned |
| `Unknown1[1].Unknown4` | 16 | unsigned |
| `Unknown1[1].Unknown5` | 32 | unsigned |
| `Unknown1[1].Unknown6` | 32 | unsigned |
| `Unknown1[1].Unknown7` | 32 | unsigned |
| `Unknown1[1].Unknown8` | 32 | float |
| `Unknown1[1].Unknown9.X` | 32 | float |
| `Unknown1[1].Unknown9.Y` | 32 | float |
| `Unknown1[1].Unknown9.Z` | 32 | float |
| `Unknown1[1].Unknown10.X` | 32 | float |
| `Unknown1[1].Unknown10.Y` | 32 | float |
| `Unknown1[1].Unknown10.Z` | 32 | float |
| `Unknown1[1].Unknown10.W` | 32 | float |
| `Unknown1[1].Unknown11` | 32 | unsigned |
| `Unknown1[1].Unknown12` | 32 | unsigned |
| `Unknown1[1].Unknown13` | 64 | unsigned |
| `Unknown1[1].Unknown14` | 14 | unsigned |
| `Unknown1[2]` | | the fields below |
| `Unknown1[2].Unknown0` | | the fields below |
| `Unknown1[2].Unknown0.RealmId` | 14 | unsigned |
| `Unknown1[2].Unknown0.Id` | 64 | unsigned |
| `Unknown1[2].Unknown1` | 64 | unsigned |
| `Unknown1[2].Unknown2` | 32 | unsigned |
| `Unknown1[2].Unknown3` | 16 | unsigned |
| `Unknown1[2].Unknown4` | 16 | unsigned |
| `Unknown1[2].Unknown5` | 32 | unsigned |
| `Unknown1[2].Unknown6` | 32 | unsigned |
| `Unknown1[2].Unknown7` | 32 | unsigned |
| `Unknown1[2].Unknown8` | 32 | float |
| `Unknown1[2].Unknown9.X` | 32 | float |
| `Unknown1[2].Unknown9.Y` | 32 | float |
| `Unknown1[2].Unknown9.Z` | 32 | float |
| `Unknown1[2].Unknown10.X` | 32 | float |
| `Unknown1[2].Unknown10.Y` | 32 | float |
| `Unknown1[2].Unknown10.Z` | 32 | float |
| `Unknown1[2].Unknown10.W` | 32 | float |
| `Unknown1[2].Unknown11` | 32 | unsigned |
| `Unknown1[2].Unknown12` | 32 | unsigned |
| `Unknown1[2].Unknown13` | 64 | unsigned |
| `Unknown1[2].Unknown14` | 14 | unsigned |
| `Unknown1[3]` | | the fields below |
| `Unknown1[3].Unknown0` | | the fields below |
| `Unknown1[3].Unknown0.RealmId` | 14 | unsigned |
| `Unknown1[3].Unknown0.Id` | 64 | unsigned |
| `Unknown1[3].Unknown1` | 64 | unsigned |
| `Unknown1[3].Unknown2` | 32 | unsigned |
| `Unknown1[3].Unknown3` | 16 | unsigned |
| `Unknown1[3].Unknown4` | 16 | unsigned |
| `Unknown1[3].Unknown5` | 32 | unsigned |
| `Unknown1[3].Unknown6` | 32 | unsigned |
| `Unknown1[3].Unknown7` | 32 | unsigned |
| `Unknown1[3].Unknown8` | 32 | float |
| `Unknown1[3].Unknown9.X` | 32 | float |
| `Unknown1[3].Unknown9.Y` | 32 | float |
| `Unknown1[3].Unknown9.Z` | 32 | float |
| `Unknown1[3].Unknown10.X` | 32 | float |
| `Unknown1[3].Unknown10.Y` | 32 | float |
| `Unknown1[3].Unknown10.Z` | 32 | float |
| `Unknown1[3].Unknown10.W` | 32 | float |
| `Unknown1[3].Unknown11` | 32 | unsigned |
| `Unknown1[3].Unknown12` | 32 | unsigned |
| `Unknown1[3].Unknown13` | 64 | unsigned |
| `Unknown1[3].Unknown14` | 14 | unsigned |
| `Unknown1[4]` | | the fields below |
| `Unknown1[4].Unknown0` | | the fields below |
| `Unknown1[4].Unknown0.RealmId` | 14 | unsigned |
| `Unknown1[4].Unknown0.Id` | 64 | unsigned |
| `Unknown1[4].Unknown1` | 64 | unsigned |
| `Unknown1[4].Unknown2` | 32 | unsigned |
| `Unknown1[4].Unknown3` | 16 | unsigned |
| `Unknown1[4].Unknown4` | 16 | unsigned |
| `Unknown1[4].Unknown5` | 32 | unsigned |
| `Unknown1[4].Unknown6` | 32 | unsigned |
| `Unknown1[4].Unknown7` | 32 | unsigned |
| `Unknown1[4].Unknown8` | 32 | float |
| `Unknown1[4].Unknown9.X` | 32 | float |
| `Unknown1[4].Unknown9.Y` | 32 | float |
| `Unknown1[4].Unknown9.Z` | 32 | float |
| `Unknown1[4].Unknown10.X` | 32 | float |
| `Unknown1[4].Unknown10.Y` | 32 | float |
| `Unknown1[4].Unknown10.Z` | 32 | float |
| `Unknown1[4].Unknown10.W` | 32 | float |
| `Unknown1[4].Unknown11` | 32 | unsigned |
| `Unknown1[4].Unknown12` | 32 | unsigned |
| `Unknown1[4].Unknown13` | 64 | unsigned |
| `Unknown1[4].Unknown14` | 14 | unsigned |
| `Unknown1[5]` | | the fields below |
| `Unknown1[5].Unknown0` | | the fields below |
| `Unknown1[5].Unknown0.RealmId` | 14 | unsigned |
| `Unknown1[5].Unknown0.Id` | 64 | unsigned |
| `Unknown1[5].Unknown1` | 64 | unsigned |
| `Unknown1[5].Unknown2` | 32 | unsigned |
| `Unknown1[5].Unknown3` | 16 | unsigned |
| `Unknown1[5].Unknown4` | 16 | unsigned |
| `Unknown1[5].Unknown5` | 32 | unsigned |
| `Unknown1[5].Unknown6` | 32 | unsigned |
| `Unknown1[5].Unknown7` | 32 | unsigned |
| `Unknown1[5].Unknown8` | 32 | float |
| `Unknown1[5].Unknown9.X` | 32 | float |
| `Unknown1[5].Unknown9.Y` | 32 | float |
| `Unknown1[5].Unknown9.Z` | 32 | float |
| `Unknown1[5].Unknown10.X` | 32 | float |
| `Unknown1[5].Unknown10.Y` | 32 | float |
| `Unknown1[5].Unknown10.Z` | 32 | float |
| `Unknown1[5].Unknown10.W` | 32 | float |
| `Unknown1[5].Unknown11` | 32 | unsigned |
| `Unknown1[5].Unknown12` | 32 | unsigned |
| `Unknown1[5].Unknown13` | 64 | unsigned |
| `Unknown1[5].Unknown14` | 14 | unsigned |

### `0x050E` HousingSetResidenceOptions

Sets the residence's options: the request Residence:SetGroundClutterHidden, Residence:SetSkyplotsHidden, Residence:SetNeighborHarvestSplit and Residence:SetNeighborGardenSplit send.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x050E` | client to server | fields | | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `ResidenceId` | | the fields below | The player's current residence. |
| `ResidenceId.RealmId` | 14 | unsigned | The realm the id belongs to. |
| `ResidenceId.Id` | 64 | unsigned | The id within its realm. What it identifies, a character or a residence, depends on the member that holds it. |
| `Flags` | 32 | unsigned | The residence's flags as the client asks for them: bit 0 hides the ground clutter, bit 1 the skyplots. |
| `HarvestSplit` | 3 | unsigned | How the residence's harvest is split with neighbors: Residence:SetNeighborHarvestSplit's argument, below 6. |
| `GardenSplit` | 3 | unsigned | How the residence's garden is split with neighbors: Residence:SetNeighborGardenSplit's argument, below 6. |

Each sends all four fields as the client holds them, with only its own option changed.

### `0x0510` Client0510

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0510` | client to server | unverified | | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | | the fields below |
| `Unknown0.RealmId` | 14 | unsigned |
| `Unknown0.Id` | 64 | unsigned |
| `Unknown1` | 32 | unsigned |
| `Unknown2` | 32 | unsigned |
| `Unknown3` | 32 | unsigned |
| `Unknown4` | 32 | unsigned |
| `Unknown5` | 3 | unsigned |
| `Unknown6[0]` | | the fields below |
| `Unknown6[0].Unknown0` | 32 | unsigned |
| `Unknown6[0].Unknown1` | 32 | unsigned |
| `Unknown6[0].Unknown2` | 32 | unsigned |
| `Unknown6[0].Unknown3` | 32 | unsigned |
| `Unknown6[0].Unknown4` | 32 | unsigned |
| `Unknown6[1]` | | the fields below |
| `Unknown6[1].Unknown0` | 32 | unsigned |
| `Unknown6[1].Unknown1` | 32 | unsigned |
| `Unknown6[1].Unknown2` | 32 | unsigned |
| `Unknown6[1].Unknown3` | 32 | unsigned |
| `Unknown6[1].Unknown4` | 32 | unsigned |
| `Unknown6[2]` | | the fields below |
| `Unknown6[2].Unknown0` | 32 | unsigned |
| `Unknown6[2].Unknown1` | 32 | unsigned |
| `Unknown6[2].Unknown2` | 32 | unsigned |
| `Unknown6[2].Unknown3` | 32 | unsigned |
| `Unknown6[2].Unknown4` | 32 | unsigned |
| `Unknown6[3]` | | the fields below |
| `Unknown6[3].Unknown0` | 32 | unsigned |
| `Unknown6[3].Unknown1` | 32 | unsigned |
| `Unknown6[3].Unknown2` | 32 | unsigned |
| `Unknown6[3].Unknown3` | 32 | unsigned |
| `Unknown6[3].Unknown4` | 32 | unsigned |
| `Unknown6[4]` | | the fields below |
| `Unknown6[4].Unknown0` | 32 | unsigned |
| `Unknown6[4].Unknown1` | 32 | unsigned |
| `Unknown6[4].Unknown2` | 32 | unsigned |
| `Unknown6[4].Unknown3` | 32 | unsigned |
| `Unknown6[4].Unknown4` | 32 | unsigned |

### `0x0512` HousingNeighborInvite

Invites a player to be a neighbor: the request HousingLib.NeighborInviteByName sends, among others.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0512` | client to server | fields | | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `PlayerId` | | the fields below | The player, by character id; zeros when the client names the player instead. |
| `PlayerId.RealmId` | 14 | unsigned | The realm the id belongs to. |
| `PlayerId.Id` | 64 | unsigned | The id within its realm. What it identifies, a character or a residence, depends on the member that holds it. |
| `PlayerName` | varies | wide string | The player, by name: HousingLib.NeighborInviteByName's argument; empty when the client sends an id instead. |

The client names the player by id or by name: FriendshipLib.NeighborInvite sends a friend's id and no name, HousingLib.NeighborInviteByName zeros and the name.

### `0x0513` HousingNeighborInviteAnswer

Answers a neighbor invitation: the request HousingLib.NeighborInviteAccept and HousingLib.NeighborInviteDecline send.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0513` | client to server | fields | | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `Accepted` | 1 | unsigned | True from HousingLib.NeighborInviteAccept, false from HousingLib.NeighborInviteDecline. |

### `0x0515` HousingNeighborEvict

Evicts a neighbor: the request HousingLib.NeighborEvict sends, among others.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0515` | client to server | purpose | | |

| Field | Bits | Encoding |
|---|---|---|
| `PlayerId` | | the fields below |
| `PlayerId.RealmId` | 14 | unsigned |
| `PlayerId.Id` | 64 | unsigned |
| `Unknown1` | varies | wide string |

### `0x0518` HousingNeighborSetPermissionLevel

Sets a neighbor's permission: the request HousingLib.NeighborSetPermission sends, among others.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0518` | client to server | purpose | | |

| Field | Bits | Encoding |
|---|---|---|
| `PlayerId` | | the fields below |
| `PlayerId.RealmId` | 14 | unsigned |
| `PlayerId.Id` | 64 | unsigned |
| `Unknown1` | varies | wide string |
| `Permission` | 32 | unsigned |

### `0x0525` HousingRequestVendorList

Asks for a residence's vendor list: the request HousingLib.RequestVendorList sends, among others.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0525` | client to server | purpose | | |

| Field | Bits | Encoding |
|---|---|---|
| `ResidenceId` | | the fields below |
| `ResidenceId.RealmId` | 14 | unsigned |
| `ResidenceId.Id` | 64 | unsigned |
| `Unknown1` | 2 | unsigned |

### `0x0529` HousingRenameProperty

Renames a residence: the request Residence:RenameProperty sends.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0529` | client to server | purpose | | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | | the fields below |
| `Unknown0.RealmId` | 14 | unsigned |
| `Unknown0.Id` | 64 | unsigned |
| `Unknown1` | varies | wide string |

### `0x052A` HousingRequestCommunityPlacedResidencesList

The request HousingLib.RequestCommunityPlacedResidencesList sends.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x052A` | client to server | fields | | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| (none) | 0 | | |

### `0x052B` HousingRequestCommunityPlacement

Asks to place a residence in a community: the request HousingLib.RequestCommunityPlacement sends.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x052B` | client to server | purpose | | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | | the fields below |
| `Unknown0.RealmId` | 14 | unsigned |
| `Unknown0.Id` | 64 | unsigned |
| `Unknown1` | 32 | unsigned |

### `0x052C` HousingRequestRandomCommunityList

The request HousingLib.RequestRandomCommunityList sends.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x052C` | client to server | fields | | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| (none) | 0 | | |

### `0x052D` HousingRequestRandomResidenceList

The request HousingLib.RequestRandomResidenceList sends.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x052D` | client to server | fields | | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| (none) | 0 | | |

### `0x052E` HousingRequestTakeMeHome

The request HousingLib.RequestTakeMeHome sends.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x052E` | client to server | fields | | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| (none) | 0 | | |

### `0x052F` Client052F

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x052F` | client to server | unverified | | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | | the fields below |
| `Unknown0.RealmId` | 14 | unsigned |
| `Unknown0.Id` | 64 | unsigned |

### `0x0531` HousingVisit

Asks to visit a residence or a community: the request FriendshipLib.VisitResidence, HousingLib.RequestRandomVisit, HousingLib.RequestCommunityVisit and the other visit calls send.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0531` | client to server | purpose | | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | 64 | unsigned |
| `PlayerId` | | the fields below |
| `PlayerId.RealmId` | 14 | unsigned |
| `PlayerId.Id` | 64 | unsigned |
| `Unknown2` | varies | wide string |
| `CommunityId` | | the fields below |
| `CommunityId.RealmId` | 14 | unsigned |
| `CommunityId.Id` | 64 | unsigned |
| `Unknown4` | varies | wide string |

### `0x0538` HousingSetCommunityPrivacyLevel

Sets the community's privacy level: the request HousingLib.SetCommunityPrivacyLevel sends.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0538` | client to server | purpose | | |

| Field | Bits | Encoding |
|---|---|---|
| `CommunityId` | | the fields below |
| `CommunityId.RealmId` | 14 | unsigned |
| `CommunityId.Id` | 64 | unsigned |
| `Unknown1` | 1 | unsigned |

### `0x053C` HousingSetEditMode

Turns decor edit mode on or off on the player's current residence: the request HousingLib.SetEditMode sends.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x053C` | client to server | fields | | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `ResidenceId` | | the fields below | The residence the player is on. |
| `ResidenceId.RealmId` | 14 | unsigned | The realm the id belongs to. |
| `ResidenceId.Id` | 64 | unsigned | The id within its realm. What it identifies, a character or a residence, depends on the member that holds it. |
| `EditMode` | 1 | unsigned | True to turn edit mode on, false to turn it off. |

The client sends it only when the mode changes.

### `0x0788` HousingRenameCommunity

Renames the community: the request the client sends when the player confirms the new name.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0788` | client to server | purpose | | |

| Field | Bits | Encoding |
|---|---|---|
| `CommunityId` | | the fields below |
| `CommunityId.RealmId` | 14 | unsigned |
| `CommunityId.Id` | 64 | unsigned |
| `Unknown1` | varies | wide string |
| `Unknown2` | 1 | unsigned |

## Where the code lives

| Piece | Path |
|---|---|
| Message declarations | `Source/NexusTomorrow.Network.World/Message/Model/Housing/` |
| This page's generator | `Tools/NexusTomorrow.ProtocolReference/` |
