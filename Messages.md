![reference, committed](https://img.shields.io/badge/reference-committed-2ea44f) ![verified 2026-10-23](https://img.shields.io/badge/verified-2026--10--23-6e7781) [![dev c9e4f31](https://img.shields.io/badge/dev-c9e4f31-6e7781)](https://github.com/NexusTomorrow/server/commit/c9e4f31)

Every client message by opcode, with its direction, how far it is verified, and the page that describes it.

> [!NOTE]
> Generated from the message declarations at dev `c9e4f31` by `Tools/NexusTomorrow.ProtocolReference`. Don't edit it by hand: change the declaration's documentation and regenerate.

## Messages by opcode

| Opcode | Message | Direction | Verified to | Layout confirmed | Dormant | Area |
|---|---|---|---|---|---|---|
| `0x0003` | [ServerHello](Messages-Pregame#0x0003-serverhello) | both ways | fields | | | [Pregame](Messages-Pregame) |
| `0x0015` | [Server0015](Messages-Pregame#0x0015-server0015) | server to client | unverified | | yes | [Pregame](Messages-Pregame) |
| `0x0036` | [CreationLevelLimit](Messages-Pregame#0x0036-creationlevellimit) | server to client | fields | | | [Pregame](Messages-Pregame) |
| `0x003D` | [Message003D](Messages-Pregame#0x003d-message003d) | both ways | unverified | | yes | [Pregame](Messages-Pregame) |
| `0x0061` | [WorldEntryComplete](Messages-WorldEntry#0x0061-worldentrycomplete) | server to client | fields | | | [WorldEntry](Messages-WorldEntry) |
| `0x0068` | [Server0068](Messages-Pet#0x0068-server0068) | server to client | unverified | | | [Pet](Messages-Pet) |
| `0x0070` | [Server0070](Messages-Movement#0x0070-server0070) | server to client | unverified | | | [Movement](Messages-Movement) |
| `0x0072` | [Client0072](Messages-Unsettled#0x0072-client0072) | client to server | unverified | | | [Unsettled](Messages-Unsettled) |
| `0x0073` | [Client0073](Messages-Unsettled#0x0073-client0073) | client to server | unverified | | yes | [Unsettled](Messages-Unsettled) |
| `0x0076` | [LoginEnvelope](Messages-Pregame#0x0076-loginenvelope) | server to client | fields | | | [Pregame](Messages-Pregame) |
| `0x007E` | [Server007E](Messages-Abilities#0x007e-server007e) | server to client | unverified | | | [Abilities](Messages-Abilities) |
| `0x0091` | [GameCameraRotation](Messages-Cinematic#0x0091-gamecamerarotation) | server to client | purpose | | | [Cinematic](Messages-Cinematic) |
| `0x0092` | [LogoutCountdown](Messages-WorldEntry#0x0092-logoutcountdown) | server to client | purpose | | | [WorldEntry](Messages-WorldEntry) |
| `0x0093` | [CommodityOrderCancel](Messages-Marketplace#0x0093-commodityordercancel) | client to server | fields | | | [Marketplace](Messages-Marketplace) |
| `0x0094` | [ItemAuctionCancel](Messages-Marketplace#0x0094-itemauctioncancel) | client to server | fields | | | [Marketplace](Messages-Marketplace) |
| `0x0096` | [SpellCast](Messages-Spell#0x0096-spellcast) | client to server | purpose | | | [Spell](Messages-Spell) |
| `0x0097` | [UnitActivationCast](Messages-Spell#0x0097-unitactivationcast) | client to server | fields | | | [Spell](Messages-Spell) |
| `0x0098` | [BindPointCast](Messages-Spell#0x0098-bindpointcast) | client to server | fields | | | [Spell](Messages-Spell) |
| `0x0099` | [ExplorerSearchCast](Messages-PlayerPath#0x0099-explorersearchcast) | client to server | purpose | | | [PlayerPath](Messages-PlayerPath) |
| `0x009A` | [SpellCastAtUnit](Messages-Spell#0x009a-spellcastatunit) | client to server | purpose | | | [Spell](Messages-Spell) |
| `0x009B` | [SpellCastAtPosition](Messages-Spell#0x009b-spellcastatposition) | client to server | purpose | | | [Spell](Messages-Spell) |
| `0x009D` | [ObjectiveAbilityCast](Messages-Spell#0x009d-objectiveabilitycast) | client to server | purpose | | | [Spell](Messages-Spell) |
| `0x00A9` | [Server00A9](Messages-Challenges#0x00a9-server00a9) | server to client | unverified | | | [Challenges](Messages-Challenges) |
| `0x00AA` | [Server00AA](Messages-Challenges#0x00aa-server00aa) | server to client | unverified | | | [Challenges](Messages-Challenges) |
| `0x00AD` | [EnterWorld](Messages-Pregame#0x00ad-enterworld) | server to client | fields | | | [Pregame](Messages-Pregame) |
| `0x00AE` | [Server00AE](Messages-Achievement#0x00ae-server00ae) | server to client | unverified | | | [Achievement](Messages-Achievement) |
| `0x00AF` | [Server00AF](Messages-Crafting#0x00af-server00af) | server to client | unverified | | | [Crafting](Messages-Crafting) |
| `0x00B0` | [ItemCreatedFloater](Messages-Spell#0x00b0-itemcreatedfloater) | server to client | fields | | | [Spell](Messages-Spell) |
| `0x00B1` | [Client00B1](Messages-Abilities#0x00b1-client00b1) | client to server | unverified | | | [Abilities](Messages-Abilities) |
| `0x00B2` | [Server00B2](Messages-Abilities#0x00b2-server00b2) | server to client | unverified | | | [Abilities](Messages-Abilities) |
| `0x00B3` | [UnitActivate](Messages-Spell#0x00b3-unitactivate) | client to server | fields | | | [Spell](Messages-Spell) |
| `0x00B5` | [Client00B5](Messages-Loot#0x00b5-client00b5) | client to server | unverified | | | [Loot](Messages-Loot) |
| `0x00B6` | [Client00B6](Messages-Unsettled#0x00b6-client00b6) | client to server | unverified | | | [Unsettled](Messages-Unsettled) |
| `0x00B7` | [Server00B7](Messages-Unsettled#0x00b7-server00b7) | server to client | unverified | | | [Unsettled](Messages-Unsettled) |
| `0x00B8` | [FriendshipSetLock](Messages-Friendship#0x00b8-friendshipsetlock) | client to server | fields | | | [Friendship](Messages-Friendship) |
| `0x00B9` | [Client00B9](Messages-Unsettled#0x00b9-client00b9) | client to server | unverified | | yes | [Unsettled](Messages-Unsettled) |
| `0x00BA` | [BuybackItemUpdated](Messages-Inventory#0x00ba-buybackitemupdated) | server to client | purpose | | | [Inventory](Messages-Inventory) |
| `0x00BB` | [BuybackItemFromVendor](Messages-Inventory#0x00bb-buybackitemfromvendor) | client to server | fields | | | [Inventory](Messages-Inventory) |
| `0x00BC` | [BuybackItems](Messages-Inventory#0x00bc-buybackitems) | server to client | purpose | | | [Inventory](Messages-Inventory) |
| `0x00BD` | [BuybackItemRemoved](Messages-Inventory#0x00bd-buybackitemremoved) | server to client | fields | | | [Inventory](Messages-Inventory) |
| `0x00BE` | [BuyItemFromVendor](Messages-Inventory#0x00be-buyitemfromvendor) | client to server | fields | | | [Inventory](Messages-Inventory) |
| `0x00BF` | [LogoutRequest](Messages-WorldEntry#0x00bf-logoutrequest) | client to server | fields | | | [WorldEntry](Messages-WorldEntry) |
| `0x00C0` | [LogoutConfirm](Messages-WorldEntry#0x00c0-logoutconfirm) | client to server | fields | | | [WorldEntry](Messages-WorldEntry) |
| `0x00C1` | [Server00C1](Messages-Pvp#0x00c1-server00c1) | server to client | unverified | | | [Pvp](Messages-Pvp) |
| `0x00C2` | [ServiceTokenCast](Messages-Spell#0x00c2-servicetokencast) | client to server | fields | | | [Spell](Messages-Spell) |
| `0x00C3` | [StunBreakoutInput](Messages-Entity#0x00c3-stunbreakoutinput) | client to server | fields | | | [Entity](Messages-Entity) |
| `0x00C4` | [StunBreakoutDirection](Messages-Entity#0x00c4-stunbreakoutdirection) | server to client | fields | | | [Entity](Messages-Entity) |
| `0x00C5` | [Client00C5](Messages-Challenges#0x00c5-client00c5) | client to server | unverified | | | [Challenges](Messages-Challenges) |
| `0x00C6` | [Server00C6](Messages-Challenges#0x00c6-server00c6) | server to client | unverified | | | [Challenges](Messages-Challenges) |
| `0x00C7` | [Message00C7](Messages-Challenges#0x00c7-message00c7) | server to client | unverified | | | [Challenges](Messages-Challenges) |
| `0x00C8` | [Client00C8](Messages-Unsettled#0x00c8-client00c8) | client to server | unverified | | yes | [Unsettled](Messages-Unsettled) |
| `0x00C9` | [HousingSetResidencePrivacyLevel](Messages-Housing#0x00c9-housingsetresidenceprivacylevel) | client to server | fields | | | [Housing](Messages-Housing) |
| `0x00CA` | [Server00CA](Messages-Unsettled#0x00ca-server00ca) | server to client | unverified | | | [Unsettled](Messages-Unsettled) |
| `0x00CB` | [Server00CB](Messages-Unsettled#0x00cb-server00cb) | server to client | unverified | | yes | [Unsettled](Messages-Unsettled) |
| `0x00CC` | [Server00CC](Messages-Unsettled#0x00cc-server00cc) | server to client | unverified | | yes | [Unsettled](Messages-Unsettled) |
| `0x00CD` | [Server00CD](Messages-Unsettled#0x00cd-server00cd) | server to client | unverified | | yes | [Unsettled](Messages-Unsettled) |
| `0x00CE` | [Server00CE](Messages-Unsettled#0x00ce-server00ce) | server to client | unverified | | yes | [Unsettled](Messages-Unsettled) |
| `0x00D1` | [Server00D1](Messages-Unsettled#0x00d1-server00d1) | server to client | unverified | | yes | [Unsettled](Messages-Unsettled) |
| `0x00D2` | [Client00D2](Messages-Instance#0x00d2-client00d2) | client to server | unverified | | | [Instance](Messages-Instance) |
| `0x00D3` | [Server00D3](Messages-Instance#0x00d3-server00d3) | server to client | unverified | | | [Instance](Messages-Instance) |
| `0x00D5` | [Client00D5](Messages-Option#0x00d5-client00d5) | client to server | unverified | | | [Option](Messages-Option) |
| `0x00D6` | [Server00D6](Messages-PublicEvent#0x00d6-server00d6) | server to client | unverified | | | [PublicEvent](Messages-PublicEvent) |
| `0x00D7` | [Client00D7](Messages-Unsettled#0x00d7-client00d7) | client to server | unverified | | | [Unsettled](Messages-Unsettled) |
| `0x00D8` | [Server00D8](Messages-Costume#0x00d8-server00d8) | server to client | unverified | | | [Costume](Messages-Costume) |
| `0x00D9` | [Server00D9](Messages-Costume#0x00d9-server00d9) | server to client | unverified | | | [Costume](Messages-Costume) |
| `0x00DA` | [Client00DA](Messages-Unsettled#0x00da-client00da) | client to server | unverified | | yes | [Unsettled](Messages-Unsettled) |
| `0x00DC` | [CharacterCreateResult](Messages-Pregame#0x00dc-charactercreateresult) | server to client | fields | | | [Pregame](Messages-Pregame) |
| `0x00DD` | [Server00DD](Messages-Loot#0x00dd-server00dd) | server to client | unverified | | | [Loot](Messages-Loot) |
| `0x00DE` | [Dash](Messages-Movement#0x00de-dash) | client to server | fields | | | [Movement](Messages-Movement) |
| `0x00DF` | [DatacubesCleared](Messages-Spell#0x00df-datacubescleared) | server to client | fields | | | [Spell](Messages-Spell) |
| `0x00E0` | [Server00E0](Messages-Map#0x00e0-server00e0) | server to client | unverified | | | [Map](Messages-Map) |
| `0x00E1` | [Server00E1](Messages-Map#0x00e1-server00e1) | server to client | unverified | | | [Map](Messages-Map) |
| `0x00E2` | [Server00E2](Messages-Map#0x00e2-server00e2) | server to client | unverified | | | [Map](Messages-Map) |
| `0x00E3` | [Client00E3](Messages-Spell#0x00e3-client00e3) | client to server | unverified | | | [Spell](Messages-Spell) |
| `0x00E4` | [ResurrectAbilityCast](Messages-Spell#0x00e4-resurrectabilitycast) | client to server | fields | | | [Spell](Messages-Spell) |
| `0x00E6` | [CharacterDeleteResult](Messages-Pregame#0x00e6-characterdeleteresult) | server to client | fields | | | [Pregame](Messages-Pregame) |
| `0x00E7` | [CharacterDisabled](Messages-Pregame#0x00e7-characterdisabled) | server to client | fields | | | [Pregame](Messages-Pregame) |
| `0x00E8` | [Client00E8](Messages-Pvp#0x00e8-client00e8) | client to server | unverified | | | [Pvp](Messages-Pvp) |
| `0x00E9` | [Client00E9](Messages-Pvp#0x00e9-client00e9) | client to server | unverified | | | [Pvp](Messages-Pvp) |
| `0x00EA` | [Client00EA](Messages-Pvp#0x00ea-client00ea) | client to server | unverified | | | [Pvp](Messages-Pvp) |
| `0x00EB` | [Server00EB](Messages-Pvp#0x00eb-server00eb) | server to client | unverified | | | [Pvp](Messages-Pvp) |
| `0x00EC` | [Client00EC](Messages-Pvp#0x00ec-client00ec) | client to server | unverified | | | [Pvp](Messages-Pvp) |
| `0x00ED` | [Client00ED](Messages-Unsettled#0x00ed-client00ed) | client to server | unverified | | yes | [Unsettled](Messages-Unsettled) |
| `0x00EE` | [Server00EE](Messages-Trade#0x00ee-server00ee) | server to client | unverified | | | [Trade](Messages-Trade) |
| `0x00F0` | [ScanbotDismiss](Messages-PlayerPath#0x00f0-scanbotdismiss) | client to server | fields | | | [PlayerPath](Messages-PlayerPath) |
| `0x00F1` | [WorldSettings](Messages-WorldEntry#0x00f1-worldsettings) | server to client | fields | | | [WorldEntry](Messages-WorldEntry) |
| `0x00F2` | [WorldReady](Messages-WorldEntry#0x00f2-worldready) | client to server | fields | | | [WorldEntry](Messages-WorldEntry) |
| `0x00F3` | [ExplorerProgressReport](Messages-PlayerPath#0x00f3-explorerprogressreport) | client to server | purpose | | | [PlayerPath](Messages-PlayerPath) |
| `0x00F4` | [ExplorerPowerMapAdvanced](Messages-PlayerPath#0x00f4-explorerpowermapadvanced) | server to client | fields | | | [PlayerPath](Messages-PlayerPath) |
| `0x00F5` | [ExplorerPowerMapStarted](Messages-PlayerPath#0x00f5-explorerpowermapstarted) | server to client | fields | | | [PlayerPath](Messages-PlayerPath) |
| `0x00F6` | [ExplorerPowerMapEntered](Messages-PlayerPath#0x00f6-explorerpowermapentered) | server to client | fields | | | [PlayerPath](Messages-PlayerPath) |
| `0x00F7` | [ExplorerPowerMapExited](Messages-PlayerPath#0x00f7-explorerpowermapexited) | server to client | fields | | | [PlayerPath](Messages-PlayerPath) |
| `0x00F8` | [ExplorerPowerMapFailed](Messages-PlayerPath#0x00f8-explorerpowermapfailed) | server to client | fields | | | [PlayerPath](Messages-PlayerPath) |
| `0x00F9` | [ExplorerPowerMapProgress](Messages-PlayerPath#0x00f9-explorerpowermapprogress) | client to server | fields | | | [PlayerPath](Messages-PlayerPath) |
| `0x00FA` | [ExplorerPowerMapWaiting](Messages-PlayerPath#0x00fa-explorerpowermapwaiting) | server to client | fields | | | [PlayerPath](Messages-PlayerPath) |
| `0x00FB` | [Client00FB](Messages-Movement#0x00fb-client00fb) | client to server | unverified | | | [Movement](Messages-Movement) |
| `0x00FC` | [Client00FC](Messages-Unsettled#0x00fc-client00fc) | client to server | unverified | | | [Unsettled](Messages-Unsettled) |
| `0x00FD` | [Client00FD](Messages-Unsettled#0x00fd-client00fd) | client to server | unverified | | yes | [Unsettled](Messages-Unsettled) |
| `0x00FE` | [Server00FE](Messages-WorldEntry#0x00fe-server00fe) | server to client | unverified | | | [WorldEntry](Messages-WorldEntry) |
| `0x00FF` | [Client00FF](Messages-Unsettled#0x00ff-client00ff) | client to server | unverified | | | [Unsettled](Messages-Unsettled) |
| `0x0100` | [ResurrectionState](Messages-Spell#0x0100-resurrectionstate) | server to client | purpose | | | [Spell](Messages-Spell) |
| `0x0101` | [ForceResurrect](Messages-Spell#0x0101-forceresurrect) | server to client | fields | | | [Spell](Messages-Spell) |
| `0x0102` | [Server0102](Messages-GalacticArchive#0x0102-server0102) | server to client | unverified | | | [GalacticArchive](Messages-GalacticArchive) |
| `0x0103` | [Client0103](Messages-GalacticArchive#0x0103-client0103) | client to server | unverified | | | [GalacticArchive](Messages-GalacticArchive) |
| `0x0104` | [Server0104](Messages-GalacticArchive#0x0104-server0104) | server to client | unverified | | | [GalacticArchive](Messages-GalacticArchive) |
| `0x0105` | [Client0105](Messages-GalacticArchive#0x0105-client0105) | client to server | unverified | | | [GalacticArchive](Messages-GalacticArchive) |
| `0x0106` | [Server0106](Messages-Info#0x0106-server0106) | server to client | unverified | | | [Info](Messages-Info) |
| `0x0109` | [Server0109](Messages-Hazard#0x0109-server0109) | server to client | unverified | | | [Hazard](Messages-Hazard) |
| `0x010A` | [Message010A](Messages-Hazard#0x010a-message010a) | server to client | unverified | | | [Hazard](Messages-Hazard) |
| `0x010B` | [Message010B](Messages-Hazard#0x010b-message010b) | server to client | unverified | | | [Hazard](Messages-Hazard) |
| `0x010C` | [GuildSetHolomark](Messages-Guild#0x010c-guildsetholomark) | client to server | fields | | | [Guild](Messages-Guild) |
| `0x010D` | [Server010D](Messages-Unsettled#0x010d-server010d) | server to client | unverified | | | [Unsettled](Messages-Unsettled) |
| `0x010E` | [HousingBasics](Messages-Housing#0x010e-housingbasics) | server to client | purpose | | | [Housing](Messages-Housing) |
| `0x010F` | [Server010F](Messages-Unsettled#0x010f-server010f) | server to client | unverified | | yes | [Unsettled](Messages-Unsettled) |
| `0x0110` | [Server0110](Messages-Unsettled#0x0110-server0110) | server to client | unverified | | | [Unsettled](Messages-Unsettled) |
| `0x0111` | [ItemAdded](Messages-Inventory#0x0111-itemadded) | server to client | purpose | | | [Inventory](Messages-Inventory) |
| `0x0112` | [Server0112](Messages-PublicEvent#0x0112-server0112) | server to client | unverified | | | [PublicEvent](Messages-PublicEvent) |
| `0x0113` | [Server0113](Messages-PublicEvent#0x0113-server0113) | server to client | unverified | | | [PublicEvent](Messages-PublicEvent) |
| `0x0114` | [Server0114](Messages-Pvp#0x0114-server0114) | server to client | unverified | | | [Pvp](Messages-Pvp) |
| `0x0116` | [DeletedCharacterList](Messages-Pregame#0x0116-deletedcharacterlist) | server to client | fields | | | [Pregame](Messages-Pregame) |
| `0x0117` | [CharacterList](Messages-Pregame#0x0117-characterlist) | server to client | fields | | | [Pregame](Messages-Pregame) |
| `0x011B` | [Client011B](Messages-Unsettled#0x011b-client011b) | client to server | unverified | | yes | [Unsettled](Messages-Unsettled) |
| `0x011C` | [Server011C](Messages-Loot#0x011c-server011c) | server to client | unverified | | | [Loot](Messages-Loot) |
| `0x011D` | [Client011D](Messages-Unsettled#0x011d-client011d) | client to server | unverified | | yes | [Unsettled](Messages-Unsettled) |
| `0x011E` | [MailDeleteMessages](Messages-Mail#0x011e-maildeletemessages) | client to server | fields | | | [Mail](Messages-Mail) |
| `0x0122` | [MailMarkAsRead](Messages-Mail#0x0122-mailmarkasread) | client to server | fields | | | [Mail](Messages-Mail) |
| `0x0123` | [MailPayCod](Messages-Mail#0x0123-mailpaycod) | client to server | fields | | | [Mail](Messages-Mail) |
| `0x0124` | [MailReturnToSender](Messages-Mail#0x0124-mailreturntosender) | client to server | fields | | | [Mail](Messages-Mail) |
| `0x0125` | [MailTakeAllAttachments](Messages-Mail#0x0125-mailtakeallattachments) | client to server | fields | | | [Mail](Messages-Mail) |
| `0x0126` | [MailTakeAttachment](Messages-Mail#0x0126-mailtakeattachment) | client to server | fields | | | [Mail](Messages-Mail) |
| `0x0127` | [MailTakeMoney](Messages-Mail#0x0127-mailtakemoney) | client to server | fields | | | [Mail](Messages-Mail) |
| `0x0129` | [Server0129](Messages-GenericUnlock#0x0129-server0129) | server to client | unverified | | | [GenericUnlock](Messages-GenericUnlock) |
| `0x012A` | [ItemMoveToSupplySatchel](Messages-Inventory#0x012a-itemmovetosupplysatchel) | client to server | fields | | | [Inventory](Messages-Inventory) |
| `0x012B` | [Client012B](Messages-Option#0x012b-client012b) | client to server | unverified | | | [Option](Messages-Option) |
| `0x012C` | [Server012C](Messages-Quest#0x012c-server012c) | server to client | unverified | | | [Quest](Messages-Quest) |
| `0x012D` | [Client012D](Messages-Unsettled#0x012d-client012d) | client to server | unverified | | yes | [Unsettled](Messages-Unsettled) |
| `0x012E` | [Server012E](Messages-Pet#0x012e-server012e) | server to client | unverified | | | [Pet](Messages-Pet) |
| `0x012F` | [Server012F](Messages-Pet#0x012f-server012f) | server to client | unverified | | | [Pet](Messages-Pet) |
| `0x0130` | [Server0130](Messages-PublicEvent#0x0130-server0130) | server to client | unverified | | | [PublicEvent](Messages-PublicEvent) |
| `0x0131` | [Server0131](Messages-PublicEvent#0x0131-server0131) | server to client | unverified | | | [PublicEvent](Messages-PublicEvent) |
| `0x0132` | [Server0132](Messages-PublicEvent#0x0132-server0132) | server to client | unverified | | | [PublicEvent](Messages-PublicEvent) |
| `0x0133` | [Server0133](Messages-PublicEvent#0x0133-server0133) | server to client | unverified | | | [PublicEvent](Messages-PublicEvent) |
| `0x0134` | [Server0134](Messages-PublicEvent#0x0134-server0134) | server to client | unverified | | | [PublicEvent](Messages-PublicEvent) |
| `0x0135` | [Server0135](Messages-PublicEvent#0x0135-server0135) | server to client | unverified | | | [PublicEvent](Messages-PublicEvent) |
| `0x0136` | [Server0136](Messages-PublicEvent#0x0136-server0136) | server to client | unverified | | | [PublicEvent](Messages-PublicEvent) |
| `0x0137` | [Server0137](Messages-PublicEvent#0x0137-server0137) | server to client | unverified | | | [PublicEvent](Messages-PublicEvent) |
| `0x0138` | [Server0138](Messages-PublicEvent#0x0138-server0138) | server to client | unverified | | | [PublicEvent](Messages-PublicEvent) |
| `0x0139` | [Server0139](Messages-Unsettled#0x0139-server0139) | server to client | unverified | | yes | [Unsettled](Messages-Unsettled) |
| `0x013A` | [Server013A](Messages-PublicEvent#0x013a-server013a) | server to client | unverified | | | [PublicEvent](Messages-PublicEvent) |
| `0x013B` | [Server013B](Messages-PublicEvent#0x013b-server013b) | server to client | unverified | | | [PublicEvent](Messages-PublicEvent) |
| `0x013C` | [Server013C](Messages-Pvp#0x013c-server013c) | server to client | unverified | | | [Pvp](Messages-Pvp) |
| `0x013D` | [Server013D](Messages-Pvp#0x013d-server013d) | server to client | unverified | | | [Pvp](Messages-Pvp) |
| `0x013E` | [Server013E](Messages-Pvp#0x013e-server013e) | server to client | unverified | | | [Pvp](Messages-Pvp) |
| `0x0140` | [Server0140](Messages-Pvp#0x0140-server0140) | server to client | unverified | | | [Pvp](Messages-Pvp) |
| `0x0141` | [Client0141](Messages-Movement#0x0141-client0141) | client to server | unverified | | | [Movement](Messages-Movement) |
| `0x0142` | [Client0142](Messages-Unsettled#0x0142-client0142) | client to server | unverified | | | [Unsettled](Messages-Unsettled) |
| `0x0143` | [Server0143](Messages-Mail#0x0143-server0143) | server to client | unverified | | | [Mail](Messages-Mail) |
| `0x0144` | [Client0144](Messages-Costume#0x0144-client0144) | client to server | unverified | | | [Costume](Messages-Costume) |
| `0x0145` | [Server0145](Messages-Costume#0x0145-server0145) | server to client | unverified | | | [Costume](Messages-Costume) |
| `0x0148` | [ItemRemoved](Messages-Inventory#0x0148-itemremoved) | server to client | fields | | | [Inventory](Messages-Inventory) |
| `0x0149` | [ItemDelete](Messages-Inventory#0x0149-itemdelete) | client to server | fields | | | [Inventory](Messages-Inventory) |
| `0x014A` | [Server014A](Messages-Abilities#0x014a-server014a) | server to client | unverified | | | [Abilities](Messages-Abilities) |
| `0x014B` | [CharacterRenameResult](Messages-Pregame#0x014b-characterrenameresult) | server to client | fields | | | [Pregame](Messages-Pregame) |
| `0x014C` | [VendorRepair](Messages-Inventory#0x014c-vendorrepair) | client to server | purpose | | | [Inventory](Messages-Inventory) |
| `0x014D` | [RepairItemCompleted](Messages-Inventory#0x014d-repairitemcompleted) | server to client | fields | | | [Inventory](Messages-Inventory) |
| `0x014E` | [Client014E](Messages-Entity#0x014e-client014e) | client to server | unverified | | | [Entity](Messages-Entity) |
| `0x014F` | [Client014F](Messages-Loot#0x014f-client014f) | client to server | unverified | | | [Loot](Messages-Loot) |
| `0x0150` | [Client0150](Messages-Unsettled#0x0150-client0150) | client to server | unverified | | | [Unsettled](Messages-Unsettled) |
| `0x0151` | [Client0151](Messages-Abilities#0x0151-client0151) | client to server | unverified | | | [Abilities](Messages-Abilities) |
| `0x0152` | [Server0152](Messages-Abilities#0x0152-server0152) | server to client | unverified | | | [Abilities](Messages-Abilities) |
| `0x0153` | [Client0153](Messages-Instance#0x0153-client0153) | client to server | unverified | | | [Instance](Messages-Instance) |
| `0x0154` | [Server0154](Messages-Instance#0x0154-server0154) | server to client | unverified | | | [Instance](Messages-Instance) |
| `0x0155` | [Server0155](Messages-Instance#0x0155-server0155) | server to client | unverified | | | [Instance](Messages-Instance) |
| `0x0157` | [Server0157](Messages-Unsettled#0x0157-server0157) | server to client | unverified | | | [Unsettled](Messages-Unsettled) |
| `0x0158` | [Server0158](Messages-Instance#0x0158-server0158) | server to client | unverified | | | [Instance](Messages-Instance) |
| `0x015A` | [Resurrect](Messages-Entity#0x015a-resurrect) | client to server | fields | | | [Entity](Messages-Entity) |
| `0x015B` | [CasterResurrectRequest](Messages-Spell#0x015b-casterresurrectrequest) | server to client | fields | | | [Spell](Messages-Spell) |
| `0x015C` | [KnockdownDash](Messages-Movement#0x015c-knockdowndash) | client to server | fields | | | [Movement](Messages-Movement) |
| `0x015D` | [Client015D](Messages-Loot#0x015d-client015d) | client to server | unverified | | | [Loot](Messages-Loot) |
| `0x015E` | [ItemSalvage](Messages-Inventory#0x015e-itemsalvage) | client to server | fields | | | [Inventory](Messages-Inventory) |
| `0x015F` | [ScanbotDismissFromAction](Messages-PlayerPath#0x015f-scanbotdismissfromaction) | client to server | fields | | | [PlayerPath](Messages-PlayerPath) |
| `0x0160` | [ScriptResurrect](Messages-Spell#0x0160-scriptresurrect) | server to client | fields | | | [Spell](Messages-Spell) |
| `0x0162` | [CharacterSelectFailed](Messages-Pregame#0x0162-characterselectfailed) | server to client | fields | | | [Pregame](Messages-Pregame) |
| `0x0163` | [Client0163](Messages-Instance#0x0163-client0163) | client to server | unverified | | | [Instance](Messages-Instance) |
| `0x0164` | [Server0164](Messages-Instance#0x0164-server0164) | server to client | unverified | | | [Instance](Messages-Instance) |
| `0x0166` | [SellItemToVendor](Messages-Inventory#0x0166-sellitemtovendor) | client to server | fields | | | [Inventory](Messages-Inventory) |
| `0x0167` | [Client0167](Messages-Unsettled#0x0167-client0167) | client to server | unverified | | | [Unsettled](Messages-Unsettled) |
| `0x0168` | [Client0168](Messages-Mail#0x0168-client0168) | client to server | unverified | | | [Mail](Messages-Mail) |
| `0x0169` | [Server0169](Messages-Abilities#0x0169-server0169) | server to client | unverified | | | [Abilities](Messages-Abilities) |
| `0x016A` | [Client016A](Messages-Abilities#0x016a-client016a) | client to server | unverified | | | [Abilities](Messages-Abilities) |
| `0x016B` | [ActionBarShortcutsSet](Messages-Spell#0x016b-actionbarshortcutsset) | server to client | purpose | | | [Spell](Messages-Spell) |
| `0x016C` | [ActionBarShortcutSetShow](Messages-Spell#0x016c-actionbarshortcutsetshow) | server to client | purpose | | | [Spell](Messages-Spell) |
| `0x016D` | [Server016D](Messages-Unsettled#0x016d-server016d) | server to client | unverified | | | [Unsettled](Messages-Unsettled) |
| `0x016E` | [Server016E](Messages-Unsettled#0x016e-server016e) | server to client | unverified | | | [Unsettled](Messages-Unsettled) |
| `0x016F` | [Client016F](Messages-Abilities#0x016f-client016f) | client to server | unverified | | | [Abilities](Messages-Abilities) |
| `0x0170` | [Client0170](Messages-Pvp#0x0170-client0170) | client to server | unverified | | | [Pvp](Messages-Pvp) |
| `0x0171` | [Server0171](Messages-Map#0x0171-server0171) | server to client | unverified | | | [Map](Messages-Map) |
| `0x0172` | [Server0172](Messages-Map#0x0172-server0172) | server to client | unverified | | | [Map](Messages-Map) |
| `0x0173` | [Client0173](Messages-Pvp#0x0173-client0173) | client to server | unverified | | | [Pvp](Messages-Pvp) |
| `0x0174` | [Client0174](Messages-Abilities#0x0174-client0174) | client to server | unverified | | | [Abilities](Messages-Abilities) |
| `0x0175` | [Server0175](Messages-Abilities#0x0175-server0175) | server to client | unverified | | | [Abilities](Messages-Abilities) |
| `0x0176` | [Server0176](Messages-Quest#0x0176-server0176) | server to client | unverified | | | [Quest](Messages-Quest) |
| `0x0177` | [WeaponsSheathe](Messages-Spell#0x0177-weaponssheathe) | client to server | fields | | | [Spell](Messages-Spell) |
| `0x0178` | [Server0178](Messages-Reputation#0x0178-server0178) | server to client | unverified | | | [Reputation](Messages-Reputation) |
| `0x0179` | [Server0179](Messages-Hazard#0x0179-server0179) | server to client | unverified | | | [Hazard](Messages-Hazard) |
| `0x017A` | [Client017A](Messages-Abilities#0x017a-client017a) | client to server | unverified | | | [Abilities](Messages-Abilities) |
| `0x017B` | [Server017B](Messages-Abilities#0x017b-server017b) | server to client | unverified | | | [Abilities](Messages-Abilities) |
| `0x017C` | [Client017C](Messages-Unsettled#0x017c-client017c) | client to server | unverified | | | [Unsettled](Messages-Unsettled) |
| `0x017D` | [Client017D](Messages-Inventory#0x017d-client017d) | client to server | unverified | | | [Inventory](Messages-Inventory) |
| `0x017E` | [Client017E](Messages-Unsettled#0x017e-client017e) | client to server | unverified | | | [Unsettled](Messages-Unsettled) |
| `0x017F` | [ItemStackCountChanged](Messages-Inventory#0x017f-itemstackcountchanged) | server to client | fields | | | [Inventory](Messages-Inventory) |
| `0x0180` | [ScanbotSummon](Messages-PlayerPath#0x0180-scanbotsummon) | client to server | purpose | | | [PlayerPath](Messages-PlayerPath) |
| `0x0181` | [Server0181](Messages-Unsettled#0x0181-server0181) | server to client | unverified | | yes | [Unsettled](Messages-Unsettled) |
| `0x0182` | [ItemMove](Messages-Inventory#0x0182-itemmove) | client to server | fields | | | [Inventory](Messages-Inventory) |
| `0x0183` | [Server0183](Messages-Unsettled#0x0183-server0183) | server to client | unverified | | | [Unsettled](Messages-Unsettled) |
| `0x0184` | [ItemMoveFromSupplySatchel](Messages-Inventory#0x0184-itemmovefromsupplysatchel) | client to server | purpose | | | [Inventory](Messages-Inventory) |
| `0x0185` | [TargetSelect](Messages-Entity#0x0185-targetselect) | client to server | fields | | | [Entity](Messages-Entity) |
| `0x0186` | [Server0186](Messages-Map#0x0186-server0186) | server to client | unverified | | | [Map](Messages-Map) |
| `0x0187` | [Server0187](Messages-GalacticArchive#0x0187-server0187) | server to client | unverified | | | [GalacticArchive](Messages-GalacticArchive) |
| `0x0188` | [Server0188](Messages-Unsettled#0x0188-server0188) | server to client | unverified | | | [Unsettled](Messages-Unsettled) |
| `0x0189` | [Server0189](Messages-GenericUnlock#0x0189-server0189) | server to client | unverified | | | [GenericUnlock](Messages-GenericUnlock) |
| `0x018A` | [Server018A](Messages-GenericUnlock#0x018a-server018a) | server to client | unverified | | | [GenericUnlock](Messages-GenericUnlock) |
| `0x018B` | [Server018B](Messages-GenericUnlock#0x018b-server018b) | server to client | unverified | | | [GenericUnlock](Messages-GenericUnlock) |
| `0x018C` | [Client018C](Messages-Trade#0x018c-client018c) | client to server | unverified | | | [Trade](Messages-Trade) |
| `0x018D` | [Client018D](Messages-Trade#0x018d-client018d) | client to server | unverified | | | [Trade](Messages-Trade) |
| `0x018E` | [Message018E](Messages-Trade#0x018e-message018e) | server to client | unverified | | | [Trade](Messages-Trade) |
| `0x018F` | [Client018F](Messages-Trade#0x018f-client018f) | client to server | unverified | | | [Trade](Messages-Trade) |
| `0x0190` | [Client0190](Messages-Trade#0x0190-client0190) | client to server | unverified | | | [Trade](Messages-Trade) |
| `0x0191` | [Client0191](Messages-Trade#0x0191-client0191) | client to server | unverified | | | [Trade](Messages-Trade) |
| `0x0192` | [Client0192](Messages-Trade#0x0192-client0192) | client to server | unverified | | | [Trade](Messages-Trade) |
| `0x0193` | [Server0193](Messages-Trade#0x0193-server0193) | server to client | unverified | | | [Trade](Messages-Trade) |
| `0x0194` | [Client0194](Messages-Trade#0x0194-client0194) | client to server | unverified | | | [Trade](Messages-Trade) |
| `0x0195` | [Server0195](Messages-Trade#0x0195-server0195) | server to client | unverified | | | [Trade](Messages-Trade) |
| `0x0196` | [Server0196](Messages-Trade#0x0196-server0196) | server to client | unverified | | | [Trade](Messages-Trade) |
| `0x0197` | [Client0197](Messages-Trade#0x0197-client0197) | client to server | unverified | | | [Trade](Messages-Trade) |
| `0x0198` | [Message0198](Messages-Trade#0x0198-message0198) | server to client | unverified | | | [Trade](Messages-Trade) |
| `0x0199` | [Server0199](Messages-Loot#0x0199-server0199) | server to client | unverified | | | [Loot](Messages-Loot) |
| `0x019A` | [Server019A](Messages-Unsettled#0x019a-server019a) | server to client | unverified | | yes | [Unsettled](Messages-Unsettled) |
| `0x019B` | [PlayerUnit](Messages-Entity#0x019b-playerunit) | server to client | fields | | | [Entity](Messages-Entity) |
| `0x019C` | [Server019C](Messages-Abilities#0x019c-server019c) | server to client | unverified | | | [Abilities](Messages-Abilities) |
| `0x019D` | [Server019D](Messages-Abilities#0x019d-server019d) | server to client | unverified | | | [Abilities](Messages-Abilities) |
| `0x019E` | [Server019E](Messages-Inventory#0x019e-server019e) | server to client | unverified | | | [Inventory](Messages-Inventory) |
| `0x019F` | [StanceChanged](Messages-Spell#0x019f-stancechanged) | server to client | fields | | | [Spell](Messages-Spell) |
| `0x01A0` | [Server01A0](Messages-Abilities#0x01a0-server01a0) | server to client | unverified | | | [Abilities](Messages-Abilities) |
| `0x01A1` | [Server01A1](Messages-Abilities#0x01a1-server01a1) | server to client | unverified | | | [Abilities](Messages-Abilities) |
| `0x01A2` | [Client01A2](Messages-Abilities#0x01a2-client01a2) | client to server | unverified | | | [Abilities](Messages-Abilities) |
| `0x01A3` | [Server01A3](Messages-Abilities#0x01a3-server01a3) | server to client | unverified | | | [Abilities](Messages-Abilities) |
| `0x01A4` | [Server01A4](Messages-Progression#0x01a4-server01a4) | server to client | unverified | | | [Progression](Messages-Progression) |
| `0x01A5` | [Server01A5](Messages-Reputation#0x01a5-server01a5) | server to client | unverified | | | [Reputation](Messages-Reputation) |
| `0x01A6` | [GearScoreChanged](Messages-Entity#0x01a6-gearscorechanged) | server to client | fields | | | [Entity](Messages-Entity) |
| `0x01A7` | [ItemDurabilityUpdate](Messages-Inventory#0x01a7-itemdurabilityupdate) | server to client | fields | | | [Inventory](Messages-Inventory) |
| `0x01A8` | [Server01A8](Messages-Unsettled#0x01a8-server01a8) | server to client | unverified | | | [Unsettled](Messages-Unsettled) |
| `0x01A9` | [Server01A9](Messages-Unsettled#0x01a9-server01a9) | server to client | unverified | | yes | [Unsettled](Messages-Unsettled) |
| `0x01AA` | [PathXpChanged](Messages-PlayerPath#0x01aa-pathxpchanged) | server to client | fields | | | [PlayerPath](Messages-PlayerPath) |
| `0x01AB` | [ResurrectDialogUpdate](Messages-Spell#0x01ab-resurrectdialogupdate) | server to client | fields | | | [Spell](Messages-Spell) |
| `0x01AC` | [Server01AC](Messages-Progression#0x01ac-server01ac) | server to client | unverified | | | [Progression](Messages-Progression) |
| `0x01AD` | [Client01AD](Messages-Loot#0x01ad-client01ad) | client to server | unverified | | | [Loot](Messages-Loot) |
| `0x01AE` | [Server01AE](Messages-Pet#0x01ae-server01ae) | server to client | unverified | | | [Pet](Messages-Pet) |
| `0x01AF` | [Client01AF](Messages-Movement#0x01af-client01af) | client to server | unverified | | | [Movement](Messages-Movement) |
| `0x01B0` | [Client01B0](Messages-Unsettled#0x01b0-client01b0) | client to server | unverified | | | [Unsettled](Messages-Unsettled) |
| `0x01B2` | [Server01B2](Messages-Unsettled#0x01b2-server01b2) | server to client | unverified | | | [Unsettled](Messages-Unsettled) |
| `0x01B3` | [ResurrectDialogShow](Messages-Spell#0x01b3-resurrectdialogshow) | server to client | fields | | | [Spell](Messages-Spell) |
| `0x01B4` | [Server01B4](Messages-Map#0x01b4-server01b4) | server to client | unverified | | | [Map](Messages-Map) |
| `0x01B5` | [ChatChannelActionNotice](Messages-Chat#0x01b5-chatchannelactionnotice) | server to client | fields | | | [Chat](Messages-Chat) |
| `0x01B6` | [ChatChannelKeyRecord](Messages-Chat#0x01b6-chatchannelkeyrecord) | both ways | fields | | yes | [Chat](Messages-Chat) |
| `0x01B7` | [ChatChannelFlagsChanged](Messages-Chat#0x01b7-chatchannelflagschanged) | server to client | fields | | | [Chat](Messages-Chat) |
| `0x01B8` | [ChatLinkRecord](Messages-Chat#0x01b8-chatlinkrecord) | both ways | purpose | | yes | [Chat](Messages-Chat) |
| `0x01BA` | [ChatJoinChannel](Messages-Chat#0x01ba-chatjoinchannel) | client to server | fields | | | [Chat](Messages-Chat) |
| `0x01BB` | [ChatJoinChannelResult](Messages-Chat#0x01bb-chatjoinchannelresult) | server to client | fields | | | [Chat](Messages-Chat) |
| `0x01BC` | [ChatChannelJoined](Messages-Chat#0x01bc-chatchanneljoined) | server to client | fields | | | [Chat](Messages-Chat) |
| `0x01BD` | [ChatChannelKick](Messages-Chat#0x01bd-chatchannelkick) | client to server | fields | | | [Chat](Messages-Chat) |
| `0x01BE` | [ChatLeaveChannel](Messages-Chat#0x01be-chatleavechannel) | client to server | fields | | | [Chat](Messages-Chat) |
| `0x01BF` | [ChatChannelLeft](Messages-Chat#0x01bf-chatchannelleft) | server to client | fields | | | [Chat](Messages-Chat) |
| `0x01C0` | [ChatChannelMembers](Messages-Chat#0x01c0-chatchannelmembers) | server to client | fields | | | [Chat](Messages-Chat) |
| `0x01C1` | [ChatTextReceived](Messages-Chat#0x01c1-chattextreceived) | both ways | purpose | | yes | [Chat](Messages-Chat) |
| `0x01C2` | [ChatSendAccepted](Messages-Chat#0x01c2-chatsendaccepted) | server to client | purpose | | | [Chat](Messages-Chat) |
| `0x01C3` | [ChatSend](Messages-Chat#0x01c3-chatsend) | client to server | purpose | | | [Chat](Messages-Chat) |
| `0x01C4` | [ChatTextSent](Messages-Chat#0x01c4-chattextsent) | both ways | purpose | | yes | [Chat](Messages-Chat) |
| `0x01C6` | [ChatNpcSay](Messages-Chat#0x01c6-chatnpcsay) | server to client | purpose | | | [Chat](Messages-Chat) |
| `0x01C8` | [ChatMessageReceived](Messages-Chat#0x01c8-chatmessagereceived) | server to client | purpose | | | [Chat](Messages-Chat) |
| `0x01CA` | [ChatNpcSayCustom](Messages-Chat#0x01ca-chatnpcsaycustom) | server to client | purpose | | | [Chat](Messages-Chat) |
| `0x01CD` | [ChatChannelSetModerator](Messages-Chat#0x01cd-chatchannelsetmoderator) | client to server | fields | | | [Chat](Messages-Chat) |
| `0x01CE` | [ChatChannelSetMute](Messages-Chat#0x01ce-chatchannelsetmute) | client to server | fields | | | [Chat](Messages-Chat) |
| `0x01CF` | [ChatChannelPassOwner](Messages-Chat#0x01cf-chatchannelpassowner) | client to server | fields | | | [Chat](Messages-Chat) |
| `0x01D0` | [ChatChannelSetPassword](Messages-Chat#0x01d0-chatchannelsetpassword) | client to server | fields | | | [Chat](Messages-Chat) |
| `0x01D2` | [ChatChannelRequestMembers](Messages-Chat#0x01d2-chatchannelrequestmembers) | client to server | fields | | | [Chat](Messages-Chat) |
| `0x01D3` | [ChatSendResult](Messages-Chat#0x01d3-chatsendresult) | server to client | fields | | | [Chat](Messages-Chat) |
| `0x01D4` | [ChatWhisper](Messages-Chat#0x01d4-chatwhisper) | client to server | purpose | | | [Chat](Messages-Chat) |
| `0x01D9` | [ChatWhisperFailed](Messages-Chat#0x01d9-chatwhisperfailed) | server to client | fields | | | [Chat](Messages-Chat) |
| `0x01DA` | [ChatZoneChanged](Messages-Chat#0x01da-chatzonechanged) | server to client | fields | | | [Chat](Messages-Chat) |
| `0x01EF` | [Server01EF](Messages-Unsettled#0x01ef-server01ef) | server to client | unverified | | | [Unsettled](Messages-Unsettled) |
| `0x0210` | [CinematicPlay](Messages-Cinematic#0x0210-cinematicplay) | server to client | fields | | | [Cinematic](Messages-Cinematic) |
| `0x0211` | [CinematicPlatformAttach](Messages-Cinematic#0x0211-cinematicplatformattach) | server to client | purpose | | | [Cinematic](Messages-Cinematic) |
| `0x0212` | [CinematicCameraSubjectPin](Messages-Cinematic#0x0212-cinematiccamerasubjectpin) | server to client | purpose | | | [Cinematic](Messages-Cinematic) |
| `0x0213` | [CinematicCameraAttach](Messages-Cinematic#0x0213-cinematiccameraattach) | server to client | purpose | | | [Cinematic](Messages-Cinematic) |
| `0x0214` | [CinematicCameraPositionVelocity](Messages-Cinematic#0x0214-cinematiccamerapositionvelocity) | server to client | purpose | | | [Cinematic](Messages-Cinematic) |
| `0x0215` | [CinematicCameraSpline](Messages-Cinematic#0x0215-cinematiccameraspline) | server to client | purpose | | | [Cinematic](Messages-Cinematic) |
| `0x0216` | [CinematicCameraTransition](Messages-Cinematic#0x0216-cinematiccameratransition) | server to client | purpose | | | [Cinematic](Messages-Cinematic) |
| `0x0217` | [CinematicCameraUnit](Messages-Cinematic#0x0217-cinematiccameraunit) | server to client | purpose | | | [Cinematic](Messages-Cinematic) |
| `0x0218` | [CinematicCamera](Messages-Cinematic#0x0218-cinematiccamera) | server to client | purpose | | | [Cinematic](Messages-Cinematic) |
| `0x0219` | [CinematicPlayerControl](Messages-Cinematic#0x0219-cinematicplayercontrol) | server to client | fields | | | [Cinematic](Messages-Cinematic) |
| `0x021A` | [CinematicFullScreenEffectAdd](Messages-Cinematic#0x021a-cinematicfullscreeneffectadd) | server to client | fields | | | [Cinematic](Messages-Cinematic) |
| `0x021B` | [CinematicMissileAdd](Messages-Cinematic#0x021b-cinematicmissileadd) | server to client | fields | | | [Cinematic](Messages-Cinematic) |
| `0x021C` | [CinematicVisualEffectAdd](Messages-Cinematic#0x021c-cinematicvisualeffectadd) | server to client | purpose | | | [Cinematic](Messages-Cinematic) |
| `0x021D` | [CinematicActorRemove](Messages-Cinematic#0x021d-cinematicactorremove) | server to client | fields | | | [Cinematic](Messages-Cinematic) |
| `0x021E` | [CinematicPlatformDetach](Messages-Cinematic#0x021e-cinematicplatformdetach) | server to client | fields | | | [Cinematic](Messages-Cinematic) |
| `0x021F` | [CinematicContinue](Messages-Cinematic#0x021f-cinematiccontinue) | server to client | fields | | | [Cinematic](Messages-Cinematic) |
| `0x0220` | [CinematicUnitVisibility](Messages-Cinematic#0x0220-cinematicunitvisibility) | server to client | fields | | | [Cinematic](Messages-Cinematic) |
| `0x0221` | [CinematicCameraRotation](Messages-Cinematic#0x0221-cinematiccamerarotation) | server to client | purpose | | | [Cinematic](Messages-Cinematic) |
| `0x0222` | [CinematicScreenFade](Messages-Cinematic#0x0222-cinematicscreenfade) | server to client | purpose | | | [Cinematic](Messages-Cinematic) |
| `0x0223` | [CinematicFullScreenEffectRemove](Messages-Cinematic#0x0223-cinematicfullscreeneffectremove) | server to client | fields | | | [Cinematic](Messages-Cinematic) |
| `0x0224` | [CinematicMissileRemove](Messages-Cinematic#0x0224-cinematicmissileremove) | server to client | fields | | | [Cinematic](Messages-Cinematic) |
| `0x0225` | [CinematicVisualEffectRemove](Messages-Cinematic#0x0225-cinematicvisualeffectremove) | server to client | fields | | | [Cinematic](Messages-Cinematic) |
| `0x0226` | [CinematicTimeRebase](Messages-Cinematic#0x0226-cinematictimerebase) | server to client | fields | | | [Cinematic](Messages-Cinematic) |
| `0x0227` | [CinematicSceneVisibility](Messages-Cinematic#0x0227-cinematicscenevisibility) | server to client | purpose | | | [Cinematic](Messages-Cinematic) |
| `0x0228` | [CinematicActorAdd](Messages-Cinematic#0x0228-cinematicactoradd) | server to client | purpose | | | [Cinematic](Messages-Cinematic) |
| `0x0229` | [CinematicStoryPanelHide](Messages-Cinematic#0x0229-cinematicstorypanelhide) | server to client | fields | | | [Cinematic](Messages-Cinematic) |
| `0x022A` | [CinematicSubtitle](Messages-Cinematic#0x022a-cinematicsubtitle) | server to client | fields | | | [Cinematic](Messages-Cinematic) |
| `0x022B` | [CinematicTextBubbles](Messages-Cinematic#0x022b-cinematictextbubbles) | server to client | fields | | | [Cinematic](Messages-Cinematic) |
| `0x022C` | [CinematicWhiteOutEnd](Messages-Cinematic#0x022c-cinematicwhiteoutend) | server to client | purpose | | | [Cinematic](Messages-Cinematic) |
| `0x022D` | [CinematicWhiteOut](Messages-Cinematic#0x022d-cinematicwhiteout) | server to client | fields | | | [Cinematic](Messages-Cinematic) |
| `0x022E` | [CinematicInterfaceMode](Messages-Cinematic#0x022e-cinematicinterfacemode) | server to client | purpose | | | [Cinematic](Messages-Cinematic) |
| `0x022F` | [CinematicActorSpline](Messages-Cinematic#0x022f-cinematicactorspline) | server to client | purpose | | | [Cinematic](Messages-Cinematic) |
| `0x0230` | [CinematicActorFacing](Messages-Cinematic#0x0230-cinematicactorfacing) | server to client | purpose | | | [Cinematic](Messages-Cinematic) |
| `0x0231` | [CinematicActorMode](Messages-Cinematic#0x0231-cinematicactormode) | server to client | purpose | | | [Cinematic](Messages-Cinematic) |
| `0x0232` | [CinematicNotify](Messages-Cinematic#0x0232-cinematicnotify) | server to client | fields | | | [Cinematic](Messages-Cinematic) |
| `0x0233` | [AccountPendingItemGroupClaim](Messages-AccountInventory#0x0233-accountpendingitemgroupclaim) | client to server | fields | | | [AccountInventory](Messages-AccountInventory) |
| `0x0237` | [InteractionClosed](Messages-Spell#0x0237-interactionclosed) | server to client | fields | | | [Spell](Messages-Spell) |
| `0x023B` | [Server023B](Messages-Pet#0x023b-server023b) | server to client | unverified | | | [Pet](Messages-Pet) |
| `0x023C` | [Client023C](Messages-Connection#0x023c-client023c) | client to server | unverified | | | [Connection](Messages-Connection) |
| `0x023D` | [Client023D](Messages-Connection#0x023d-client023d) | client to server | unverified | | | [Connection](Messages-Connection) |
| `0x023E` | [Client023E](Messages-Connection#0x023e-client023e) | client to server | unverified | | | [Connection](Messages-Connection) |
| `0x023F` | [Client023F](Messages-Connection#0x023f-client023f) | client to server | unverified | | | [Connection](Messages-Connection) |
| `0x0240` | [FrameTimeReport](Messages-Connection#0x0240-frametimereport) | client to server | purpose | | | [Connection](Messages-Connection) |
| `0x0241` | [PregameKeepAlive](Messages-Pregame#0x0241-pregamekeepalive) | client to server | fields | | | [Pregame](Messages-Pregame) |
| `0x0244` | [ClientEnvelope](Messages-Pregame#0x0244-clientenvelope) | client to server | fields | | | [Pregame](Messages-Pregame) |
| `0x0247` | [CombatLog](Messages-Spell#0x0247-combatlog) | server to client | purpose | | | [Spell](Messages-Spell) |
| `0x0248` | [Client0248](Messages-Option#0x0248-client0248) | client to server | unverified | | | [Option](Messages-Option) |
| `0x0249` | [Client0249](Messages-Option#0x0249-client0249) | client to server | unverified | | | [Option](Messages-Option) |
| `0x024A` | [CommodityOrderFilledPartial](Messages-Marketplace#0x024a-commodityorderfilledpartial) | server to client | purpose | | | [Marketplace](Messages-Marketplace) |
| `0x024B` | [CommodityOrderRemoved](Messages-Marketplace#0x024b-commodityorderremoved) | server to client | purpose | | | [Marketplace](Messages-Marketplace) |
| `0x024C` | [CommodityInfoResults](Messages-Marketplace#0x024c-commodityinforesults) | server to client | purpose | | | [Marketplace](Messages-Marketplace) |
| `0x024D` | [HousingCommunityRenameResult](Messages-Housing#0x024d-housingcommunityrenameresult) | server to client | fields | | | [Housing](Messages-Housing) |
| `0x0252` | [Server0252](Messages-Contract#0x0252-server0252) | server to client | unverified | | | [Contract](Messages-Contract) |
| `0x0253` | [Client0253](Messages-Unsettled#0x0253-client0253) | client to server | unverified | | yes | [Unsettled](Messages-Unsettled) |
| `0x0255` | [Client0255](Messages-Costume#0x0255-client0255) | client to server | unverified | | | [Costume](Messages-Costume) |
| `0x0256` | [Client0256](Messages-Costume#0x0256-client0256) | client to server | unverified | | | [Costume](Messages-Costume) |
| `0x0257` | [Server0257](Messages-Costume#0x0257-server0257) | server to client | unverified | | | [Costume](Messages-Costume) |
| `0x0258` | [Server0258](Messages-Costume#0x0258-server0258) | server to client | unverified | | | [Costume](Messages-Costume) |
| `0x0259` | [Server0259](Messages-Costume#0x0259-server0259) | server to client | unverified | | | [Costume](Messages-Costume) |
| `0x025A` | [Server025A](Messages-Costume#0x025a-server025a) | server to client | unverified | | | [Costume](Messages-Costume) |
| `0x025B` | [CharacterCreate](Messages-Pregame#0x025b-charactercreate) | client to server | fields | | | [Pregame](Messages-Pregame) |
| `0x025C` | [NestedMessage](Messages-Pregame#0x025c-nestedmessage) | client to server | fields | | | [Pregame](Messages-Pregame) |
| `0x025E` | [PlayerState](Messages-WorldEntry#0x025e-playerstate) | server to client | purpose | | | [WorldEntry](Messages-WorldEntry) |
| `0x025F` | [MissileAdded](Messages-Spell#0x025f-missileadded) | server to client | purpose | | | [Spell](Messages-Spell) |
| `0x0260` | [MissilesAdded](Messages-Spell#0x0260-missilesadded) | server to client | purpose | | | [Spell](Messages-Spell) |
| `0x0261` | [SpellVisualsAdded](Messages-Spell#0x0261-spellvisualsadded) | server to client | purpose | | | [Spell](Messages-Spell) |
| `0x0262` | [UnitCreate](Messages-Entity#0x0262-unitcreate) | server to client | purpose | | | [Entity](Messages-Entity) |
| `0x0263` | [SpellVisualAdded](Messages-Spell#0x0263-spellvisualadded) | server to client | purpose | | | [Spell](Messages-Spell) |
| `0x0264` | [SpellVisualGroupAdded](Messages-Spell#0x0264-spellvisualgroupadded) | server to client | purpose | | | [Spell](Messages-Spell) |
| `0x0265` | [CreddExchangeBuy](Messages-AccountInventory#0x0265-creddexchangebuy) | client to server | fields | | | [AccountInventory](Messages-AccountInventory) |
| `0x0267` | [CreddExchangeOrderCancel](Messages-Marketplace#0x0267-creddexchangeordercancel) | client to server | purpose | | | [Marketplace](Messages-Marketplace) |
| `0x0269` | [CreddExchangeInfoRequest](Messages-Marketplace#0x0269-creddexchangeinforequest) | client to server | fields | | | [Marketplace](Messages-Marketplace) |
| `0x026A` | [CreddExchangeInfo](Messages-Marketplace#0x026a-creddexchangeinfo) | server to client | purpose | | | [Marketplace](Messages-Marketplace) |
| `0x026B` | [CreddExchangeSell](Messages-AccountInventory#0x026b-creddexchangesell) | client to server | fields | | | [AccountInventory](Messages-AccountInventory) |
| `0x033D` | [SubscriptionState](Messages-Pregame#0x033d-subscriptionstate) | server to client | fields | | | [Pregame](Messages-Pregame) |
| `0x033E` | [Server033E](Messages-Support#0x033e-server033e) | server to client | unverified | | | [Support](Messages-Support) |
| `0x033F` | [Client033F](Messages-Support#0x033f-client033f) | client to server | unverified | | | [Support](Messages-Support) |
| `0x0347` | [Server0347](Messages-Unsettled#0x0347-server0347) | server to client | unverified | | yes | [Unsettled](Messages-Unsettled) |
| `0x0348` | [Server0348](Messages-Unsettled#0x0348-server0348) | server to client | unverified | | yes | [Unsettled](Messages-Unsettled) |
| `0x0349` | [Server0349](Messages-Unsettled#0x0349-server0349) | server to client | unverified | | yes | [Unsettled](Messages-Unsettled) |
| `0x034A` | [Server034A](Messages-Unsettled#0x034a-server034a) | server to client | unverified | | yes | [Unsettled](Messages-Unsettled) |
| `0x034B` | [Server034B](Messages-Unsettled#0x034b-server034b) | server to client | unverified | | yes | [Unsettled](Messages-Unsettled) |
| `0x034C` | [Server034C](Messages-Unsettled#0x034c-server034c) | server to client | unverified | | yes | [Unsettled](Messages-Unsettled) |
| `0x034D` | [Server034D](Messages-Unsettled#0x034d-server034d) | server to client | unverified | | yes | [Unsettled](Messages-Unsettled) |
| `0x034E` | [Server034E](Messages-Unsettled#0x034e-server034e) | server to client | unverified | | | [Unsettled](Messages-Unsettled) |
| `0x034F` | [Server034F](Messages-Unsettled#0x034f-server034f) | server to client | unverified | | | [Unsettled](Messages-Unsettled) |
| `0x0350` | [Server0350](Messages-Unsettled#0x0350-server0350) | server to client | unverified | | | [Unsettled](Messages-Unsettled) |
| `0x0351` | [Server0351](Messages-Unsettled#0x0351-server0351) | server to client | unverified | | | [Unsettled](Messages-Unsettled) |
| `0x0352` | [CharacterDelete](Messages-Pregame#0x0352-characterdelete) | client to server | fields | | | [Pregame](Messages-Pregame) |
| `0x0355` | [UnitDestroyed](Messages-Entity#0x0355-unitdestroyed) | server to client | purpose | | | [Entity](Messages-Entity) |
| `0x0356` | [Client0356](Messages-Story#0x0356-client0356) | client to server | unverified | | | [Story](Messages-Story) |
| `0x0357` | [Server0357](Messages-Story#0x0357-server0357) | server to client | unverified | | | [Story](Messages-Story) |
| `0x0358` | [Server0358](Messages-Story#0x0358-server0358) | server to client | unverified | | | [Story](Messages-Story) |
| `0x0359` | [Server0359](Messages-Quest#0x0359-server0359) | server to client | unverified | | | [Quest](Messages-Quest) |
| `0x035A` | [QuestAbandon](Messages-Quest#0x035a-questabandon) | client to server | fields | | | [Quest](Messages-Quest) |
| `0x035B` | [QuestAccept](Messages-Quest#0x035b-questaccept) | client to server | purpose | | | [Quest](Messages-Quest) |
| `0x035C` | [QuestStateChanged](Messages-Quest#0x035c-queststatechanged) | server to client | purpose | | | [Quest](Messages-Quest) |
| `0x035D` | [Client035D](Messages-Contract#0x035d-client035d) | client to server | unverified | | | [Contract](Messages-Contract) |
| `0x035E` | [QuestSetIgnored](Messages-Quest#0x035e-questsetignored) | client to server | fields | | | [Quest](Messages-Quest) |
| `0x035F` | [Server035F](Messages-Quest#0x035f-server035f) | server to client | unverified | | | [Quest](Messages-Quest) |
| `0x0360` | [Client0360](Messages-Story#0x0360-client0360) | client to server | unverified | | | [Story](Messages-Story) |
| `0x0361` | [QuestObjectiveUpdated](Messages-Quest#0x0361-questobjectiveupdated) | server to client | fields | | | [Quest](Messages-Quest) |
| `0x0362` | [QuestPeriodicReset](Messages-Quest#0x0362-questperiodicreset) | server to client | purpose | | | [Quest](Messages-Quest) |
| `0x0363` | [DialogQuestShare](Messages-Quest#0x0363-dialogquestshare) | server to client | fields | | | [Quest](Messages-Quest) |
| `0x0364` | [QuestSetTracked](Messages-Quest#0x0364-questsettracked) | client to server | fields | | | [Quest](Messages-Quest) |
| `0x0365` | [QuestReaccept](Messages-Quest#0x0365-questreaccept) | client to server | fields | | | [Quest](Messages-Quest) |
| `0x0366` | [Server0366](Messages-Info#0x0366-server0366) | server to client | unverified | | | [Info](Messages-Info) |
| `0x036A` | [Kicked](Messages-Pregame#0x036a-kicked) | server to client | fields | | | [Pregame](Messages-Pregame) |
| `0x036F` | [Server036F](Messages-PublicEvent#0x036f-server036f) | server to client | unverified | | | [PublicEvent](Messages-PublicEvent) |
| `0x037E` | [Emote](Messages-Entity#0x037e-emote) | client to server | purpose | | | [Entity](Messages-Entity) |
| `0x037F` | [UnitEmote](Messages-Entity#0x037f-unitemote) | server to client | purpose | | | [Entity](Messages-Entity) |
| `0x038B` | [Client038B](Messages-Costume#0x038b-client038b) | client to server | unverified | | | [Costume](Messages-Costume) |
| `0x038C` | [TaggedMessage](Messages-Connection#0x038c-taggedmessage) | client to server | fields | | | [Connection](Messages-Connection) |
| `0x038F` | [Message038F](Messages-Unsettled#0x038f-message038f) | both ways | unverified | | yes | [Unsettled](Messages-Unsettled) |
| `0x0397` | [FriendshipAccountAddByEmail](Messages-Friendship#0x0397-friendshipaccountaddbyemail) | client to server | fields | | | [Friendship](Messages-Friendship) |
| `0x0398` | [FriendshipAccountUpgradeFromFriend](Messages-Friendship#0x0398-friendshipaccountupgradefromfriend) | client to server | fields | | | [Friendship](Messages-Friendship) |
| `0x0399` | [FriendshipAccountUpdate](Messages-Friendship#0x0399-friendshipaccountupdate) | server to client | fields | | | [Friendship](Messages-Friendship) |
| `0x039A` | [FriendshipAccountCharacterRemoved](Messages-Friendship#0x039a-friendshipaccountcharacterremoved) | server to client | fields | | | [Friendship](Messages-Friendship) |
| `0x039B` | [FriendshipSetPublicDisplayName](Messages-Friendship#0x039b-friendshipsetpublicdisplayname) | client to server | fields | | | [Friendship](Messages-Friendship) |
| `0x039C` | [FriendshipAccountDisplayName](Messages-Friendship#0x039c-friendshipaccountdisplayname) | server to client | fields | | | [Friendship](Messages-Friendship) |
| `0x039D` | [FriendshipAccountSetPrivateData](Messages-Friendship#0x039d-friendshipaccountsetprivatedata) | client to server | purpose | | | [Friendship](Messages-Friendship) |
| `0x039E` | [FriendshipSetIgnoreStrangers](Messages-Friendship#0x039e-friendshipsetignorestrangers) | client to server | fields | | | [Friendship](Messages-Friendship) |
| `0x039F` | [FriendshipAccountInviteList](Messages-Friendship#0x039f-friendshipaccountinvitelist) | server to client | purpose | | | [Friendship](Messages-Friendship) |
| `0x03A0` | [FriendshipAccountInviteRemove](Messages-Friendship#0x03a0-friendshipaccountinviteremove) | server to client | fields | | | [Friendship](Messages-Friendship) |
| `0x03A1` | [FriendshipAccountInviteResponse](Messages-Friendship#0x03a1-friendshipaccountinviteresponse) | client to server | fields | | | [Friendship](Messages-Friendship) |
| `0x03A2` | [FriendshipAccountInviteMarkSeen](Messages-Friendship#0x03a2-friendshipaccountinvitemarkseen) | client to server | fields | | | [Friendship](Messages-Friendship) |
| `0x03A3` | [FriendshipAccountList](Messages-Friendship#0x03a3-friendshipaccountlist) | server to client | purpose | | | [Friendship](Messages-Friendship) |
| `0x03A4` | [FriendshipAccountCharacterZones](Messages-Friendship#0x03a4-friendshipaccountcharacterzones) | server to client | fields | | | [Friendship](Messages-Friendship) |
| `0x03A5` | [FriendshipIgnoreStrangersState](Messages-Friendship#0x03a5-friendshipignorestrangersstate) | server to client | fields | | | [Friendship](Messages-Friendship) |
| `0x03A6` | [FriendshipPersonalStatus](Messages-Friendship#0x03a6-friendshippersonalstatus) | server to client | fields | | | [Friendship](Messages-Friendship) |
| `0x03A7` | [FriendshipPresenceChange](Messages-Friendship#0x03a7-friendshippresencechange) | client to server | fields | | | [Friendship](Messages-Friendship) |
| `0x03AA` | [FriendshipAccountPresence](Messages-Friendship#0x03aa-friendshipaccountpresence) | server to client | fields | | | [Friendship](Messages-Friendship) |
| `0x03AC` | [FriendshipSetPublicNote](Messages-Friendship#0x03ac-friendshipsetpublicnote) | client to server | fields | | | [Friendship](Messages-Friendship) |
| `0x03AD` | [FriendshipAccountPublicNote](Messages-Friendship#0x03ad-friendshipaccountpublicnote) | server to client | fields | | | [Friendship](Messages-Friendship) |
| `0x03AE` | [FriendshipAccountPrivateNote](Messages-Friendship#0x03ae-friendshipaccountprivatenote) | server to client | fields | | | [Friendship](Messages-Friendship) |
| `0x03AF` | [FriendshipAccountRemove](Messages-Friendship#0x03af-friendshipaccountremove) | client to server | fields | | | [Friendship](Messages-Friendship) |
| `0x03B0` | [FriendshipAccountRemoved](Messages-Friendship#0x03b0-friendshipaccountremoved) | server to client | fields | | | [Friendship](Messages-Friendship) |
| `0x03B1` | [FriendshipAccountLastOnline](Messages-Friendship#0x03b1-friendshipaccountlastonline) | server to client | purpose | | | [Friendship](Messages-Friendship) |
| `0x03B2` | [FriendshipAccountCharacterLevel](Messages-Friendship#0x03b2-friendshipaccountcharacterlevel) | server to client | fields | | | [Friendship](Messages-Friendship) |
| `0x03B3` | [FriendshipAddByIdentity](Messages-Friendship#0x03b3-friendshipaddbyidentity) | client to server | fields | | | [Friendship](Messages-Friendship) |
| `0x03B4` | [FriendshipAddByName](Messages-Friendship#0x03b4-friendshipaddbyname) | client to server | fields | | | [Friendship](Messages-Friendship) |
| `0x03B5` | [FriendshipAdd](Messages-Friendship#0x03b5-friendshipadd) | server to client | fields | | | [Friendship](Messages-Friendship) |
| `0x03B7` | [FriendshipSetAutoResponse](Messages-Friendship#0x03b7-friendshipsetautoresponse) | client to server | fields | | | [Friendship](Messages-Friendship) |
| `0x03BA` | [FriendshipInviteList](Messages-Friendship#0x03ba-friendshipinvitelist) | server to client | purpose | | | [Friendship](Messages-Friendship) |
| `0x03BB` | [FriendshipInviteRemove](Messages-Friendship#0x03bb-friendshipinviteremove) | server to client | fields | | | [Friendship](Messages-Friendship) |
| `0x03BC` | [FriendshipInviteResponse](Messages-Friendship#0x03bc-friendshipinviteresponse) | client to server | fields | | | [Friendship](Messages-Friendship) |
| `0x03BD` | [FriendshipInviteMarkSeen](Messages-Friendship#0x03bd-friendshipinvitemarkseen) | client to server | fields | | | [Friendship](Messages-Friendship) |
| `0x03BE` | [FriendshipList](Messages-Friendship#0x03be-friendshiplist) | server to client | fields | | | [Friendship](Messages-Friendship) |
| `0x03BF` | [FriendshipGetLocations](Messages-Friendship#0x03bf-friendshipgetlocations) | client to server | fields | | | [Friendship](Messages-Friendship) |
| `0x03C0` | [FriendshipLocations](Messages-Friendship#0x03c0-friendshiplocations) | server to client | fields | | | [Friendship](Messages-Friendship) |
| `0x03C1` | [FriendshipRemoveByIdentity](Messages-Friendship#0x03c1-friendshipremovebyidentity) | client to server | fields | | | [Friendship](Messages-Friendship) |
| `0x03C2` | [FriendshipRemoveByName](Messages-Friendship#0x03c2-friendshipremovebyname) | client to server | fields | | | [Friendship](Messages-Friendship) |
| `0x03C3` | [FriendshipRemove](Messages-Friendship#0x03c3-friendshipremove) | server to client | fields | | | [Friendship](Messages-Friendship) |
| `0x03C4` | [FriendshipOperationResult](Messages-Friendship#0x03c4-friendshipoperationresult) | server to client | purpose | | | [Friendship](Messages-Friendship) |
| `0x03C6` | [FriendshipLevelUpdate](Messages-Friendship#0x03c6-friendshiplevelupdate) | server to client | fields | | | [Friendship](Messages-Friendship) |
| `0x03C7` | [FriendshipSetNoteByIdentity](Messages-Friendship#0x03c7-friendshipsetnotebyidentity) | client to server | fields | | | [Friendship](Messages-Friendship) |
| `0x03C8` | [FriendshipSetNoteByName](Messages-Friendship#0x03c8-friendshipsetnotebyname) | client to server | fields | | | [Friendship](Messages-Friendship) |
| `0x03C9` | [FriendshipNoteUpdate](Messages-Friendship#0x03c9-friendshipnoteupdate) | server to client | fields | | | [Friendship](Messages-Friendship) |
| `0x03CA` | [FriendshipLastOnlineUpdate](Messages-Friendship#0x03ca-friendshiplastonlineupdate) | server to client | purpose | | | [Friendship](Messages-Friendship) |
| `0x03CB` | [FriendshipTypeUpdate](Messages-Friendship#0x03cb-friendshiptypeupdate) | server to client | fields | | | [Friendship](Messages-Friendship) |
| `0x03CD` | [Client03CD](Messages-Fortune#0x03cd-client03cd) | client to server | unverified | | | [Fortune](Messages-Fortune) |
| `0x03CF` | [Server03CF](Messages-Fortune#0x03cf-server03cf) | server to client | unverified | | | [Fortune](Messages-Fortune) |
| `0x03D0` | [Server03D0](Messages-Fortune#0x03d0-server03d0) | server to client | unverified | | | [Fortune](Messages-Fortune) |
| `0x03D1` | [Server03D1](Messages-Fortune#0x03d1-server03d1) | server to client | unverified | | | [Fortune](Messages-Fortune) |
| `0x03D2` | [Server03D2](Messages-Fortune#0x03d2-server03d2) | server to client | unverified | | | [Fortune](Messages-Fortune) |
| `0x03D3` | [Client03D3](Messages-Fortune#0x03d3-client03d3) | client to server | unverified | | | [Fortune](Messages-Fortune) |
| `0x03D4` | [Client03D4](Messages-Fortune#0x03d4-client03d4) | client to server | unverified | | | [Fortune](Messages-Fortune) |
| `0x03DB` | [RealmHandoff](Messages-Pregame#0x03db-realmhandoff) | server to client | fields | | | [Pregame](Messages-Pregame) |
| `0x03DC` | [WorldEnvelope](Messages-Pregame#0x03dc-worldenvelope) | server to client | fields | | | [Pregame](Messages-Pregame) |
| `0x03E0` | [Client03E0](Messages-Utility#0x03e0-client03e0) | client to server | unverified | | | [Utility](Messages-Utility) |
| `0x03E1` | [RealmAnnouncement](Messages-Pregame#0x03e1-realmannouncement) | server to client | fields | | | [Pregame](Messages-Pregame) |
| `0x03E6` | [CommodityInfoRequest](Messages-Marketplace#0x03e6-commodityinforequest) | client to server | fields | | | [Marketplace](Messages-Marketplace) |
| `0x03E7` | [CreddHistoryRequest](Messages-Marketplace#0x03e7-creddhistoryrequest) | client to server | fields | | | [Marketplace](Messages-Marketplace) |
| `0x03E8` | [Client03E8](Messages-Unsettled#0x03e8-client03e8) | client to server | unverified | | yes | [Unsettled](Messages-Unsettled) |
| `0x03EC` | [OwnedCommodityOrdersRequest](Messages-Marketplace#0x03ec-ownedcommodityordersrequest) | client to server | fields | | | [Marketplace](Messages-Marketplace) |
| `0x03ED` | [OwnedItemAuctionsRequest](Messages-Marketplace#0x03ed-owneditemauctionsrequest) | client to server | fields | | | [Marketplace](Messages-Marketplace) |
| `0x03EE` | [TransferDestinationsRequest](Messages-Pregame#0x03ee-transferdestinationsrequest) | client to server | fields | | | [Pregame](Messages-Pregame) |
| `0x03EF` | [Server03EF](Messages-Unsettled#0x03ef-server03ef) | server to client | unverified | | yes | [Unsettled](Messages-Unsettled) |
| `0x03F0` | [Client03F0](Messages-Unsettled#0x03f0-client03f0) | client to server | unverified | | yes | [Unsettled](Messages-Unsettled) |
| `0x03F1` | [AccountPendingItemGroupGiftToAccount](Messages-AccountInventory#0x03f1-accountpendingitemgroupgifttoaccount) | client to server | fields | | | [AccountInventory](Messages-AccountInventory) |
| `0x03F2` | [AccountPendingItemGroupGiftToCharacter](Messages-AccountInventory#0x03f2-accountpendingitemgroupgifttocharacter) | client to server | fields | | | [AccountInventory](Messages-AccountInventory) |
| `0x0400` | [Client0400](Messages-GenericUnlock#0x0400-client0400) | client to server | unverified | | | [GenericUnlock](Messages-GenericUnlock) |
| `0x0405` | [GroupAdd](Messages-Group#0x0405-groupadd) | server to client | purpose | | | [Group](Messages-Group) |
| `0x0406` | [GroupSetFlags](Messages-Group#0x0406-groupsetflags) | client to server | fields | | | [Group](Messages-Group) |
| `0x0408` | [GroupSetMemberFlags](Messages-Group#0x0408-groupsetmemberflags) | client to server | fields | | | [Group](Messages-Group) |
| `0x0410` | [GroupFlagsChanged](Messages-Group#0x0410-groupflagschanged) | server to client | fields | | | [Group](Messages-Group) |
| `0x0411` | [GroupGoToInstance](Messages-Group#0x0411-groupgotoinstance) | client to server | fields | | | [Group](Messages-Group) |
| `0x0412` | [GroupSetInstanceDifficulty](Messages-Group#0x0412-groupsetinstancedifficulty) | client to server | fields | | | [Group](Messages-Group) |
| `0x0414` | [GroupInstanceDifficultyChanged](Messages-Group#0x0414-groupinstancedifficultychanged) | server to client | fields | | | [Group](Messages-Group) |
| `0x0416` | [GroupInvite](Messages-Group#0x0416-groupinvite) | client to server | fields | | | [Group](Messages-Group) |
| `0x041A` | [GroupInviteAnswer](Messages-Group#0x041a-groupinviteanswer) | client to server | purpose | | | [Group](Messages-Group) |
| `0x041D` | [GroupInviteOutcome](Messages-Group#0x041d-groupinviteoutcome) | server to client | fields | | | [Group](Messages-Group) |
| `0x041F` | [GroupInvited](Messages-Group#0x041f-groupinvited) | server to client | purpose | | | [Group](Messages-Group) |
| `0x0422` | [GroupJoin](Messages-Group#0x0422-groupjoin) | client to server | fields | | | [Group](Messages-Group) |
| `0x0424` | [GroupJoinRequest](Messages-Group#0x0424-groupjoinrequest) | server to client | purpose | | | [Group](Messages-Group) |
| `0x0427` | [Server0427](Messages-Group#0x0427-server0427) | server to client | unverified | | | [Group](Messages-Group) |
| `0x0428` | [GroupKick](Messages-Group#0x0428-groupkick) | client to server | fields | | | [Group](Messages-Group) |
| `0x042A` | [GroupLeaderPhaseChanged](Messages-Group#0x042a-groupleaderphasechanged) | server to client | purpose | | | [Group](Messages-Group) |
| `0x042B` | [GroupLeave](Messages-Group#0x042b-groupleave) | client to server | fields | | | [Group](Messages-Group) |
| `0x042D` | [GroupLeft](Messages-Group#0x042d-groupleft) | server to client | fields | | | [Group](Messages-Group) |
| `0x042E` | [GroupSetLootRules](Messages-Group#0x042e-groupsetlootrules) | client to server | fields | | | [Group](Messages-Group) |
| `0x042F` | [GroupLootRulesChanged](Messages-Group#0x042f-grouplootruleschanged) | server to client | fields | | | [Group](Messages-Group) |
| `0x0431` | [Server0431](Messages-Group#0x0431-server0431) | server to client | unverified | | | [Group](Messages-Group) |
| `0x0432` | [GroupMarkUnit](Messages-Entity#0x0432-groupmarkunit) | client to server | fields | | | [Entity](Messages-Entity) |
| `0x0436` | [GroupMemberMatchingPenalties](Messages-MatchingGame#0x0436-groupmembermatchingpenalties) | server to client | fields | | | [MatchingGame](Messages-MatchingGame) |
| `0x0437` | [GroupMemberFlagsChanged](Messages-Group#0x0437-groupmemberflagschanged) | server to client | fields | | | [Group](Messages-Group) |
| `0x0438` | [GroupMemberOrderChanged](Messages-Group#0x0438-groupmemberorderchanged) | server to client | fields | | | [Group](Messages-Group) |
| `0x0439` | [GroupCloseMentoringRangeWarning](Messages-Group#0x0439-groupclosementoringrangewarning) | client to server | fields | | | [Group](Messages-Group) |
| `0x043A` | [GroupMentoringRangeWarning](Messages-Group#0x043a-groupmentoringrangewarning) | server to client | fields | | | [Group](Messages-Group) |
| `0x043B` | [GroupCancelMentoring](Messages-Group#0x043b-groupcancelmentoring) | client to server | fields | | | [Group](Messages-Group) |
| `0x043E` | [GroupAcceptMentoring](Messages-Group#0x043e-groupacceptmentoring) | client to server | fields | | | [Group](Messages-Group) |
| `0x0441` | [GroupMentoringChanged](Messages-Group#0x0441-groupmentoringchanged) | server to client | fields | | | [Group](Messages-Group) |
| `0x0443` | [GroupOperationResult](Messages-Group#0x0443-groupoperationresult) | server to client | fields | | | [Group](Messages-Group) |
| `0x0446` | [GroupPromote](Messages-Group#0x0446-grouppromote) | client to server | fields | | | [Group](Messages-Group) |
| `0x0447` | [GroupMemberPromoted](Messages-Group#0x0447-groupmemberpromoted) | server to client | fields | | | [Group](Messages-Group) |
| `0x044A` | [GroupStartReadyCheck](Messages-Group#0x044a-groupstartreadycheck) | client to server | fields | | | [Group](Messages-Group) |
| `0x044C` | [GroupReadyCheck](Messages-Group#0x044c-groupreadycheck) | server to client | fields | | | [Group](Messages-Group) |
| `0x044F` | [GroupReferral](Messages-Group#0x044f-groupreferral) | server to client | purpose | | | [Group](Messages-Group) |
| `0x0450` | [GroupRemove](Messages-Group#0x0450-groupremove) | server to client | fields | | | [Group](Messages-Group) |
| `0x0453` | [GroupRequestAnswer](Messages-Group#0x0453-grouprequestanswer) | client to server | fields | | | [Group](Messages-Group) |
| `0x0456` | [GroupRequestResult](Messages-Group#0x0456-grouprequestresult) | server to client | fields | | | [Group](Messages-Group) |
| `0x0459` | [Client0459](Messages-Unsettled#0x0459-client0459) | client to server | unverified | | | [Unsettled](Messages-Unsettled) |
| `0x045A` | [Server045A](Messages-Unsettled#0x045a-server045a) | server to client | unverified | | | [Unsettled](Messages-Unsettled) |
| `0x045B` | [GroupUnitMarked](Messages-Group#0x045b-groupunitmarked) | server to client | fields | | | [Group](Messages-Group) |
| `0x045C` | [Client045C](Messages-Unsettled#0x045c-client045c) | client to server | unverified | | | [Unsettled](Messages-Unsettled) |
| `0x045E` | [AcceptSharedQuest](Messages-Quest#0x045e-acceptsharedquest) | client to server | fields | | | [Quest](Messages-Quest) |
| `0x045F` | [QuestShare](Messages-Quest#0x045f-questshare) | client to server | fields | | | [Quest](Messages-Quest) |
| `0x0460` | [Client0460](Messages-Unsettled#0x0460-client0460) | client to server | unverified | | yes | [Unsettled](Messages-Unsettled) |
| `0x0461` | [Server0461](Messages-Unsettled#0x0461-server0461) | server to client | unverified | | | [Unsettled](Messages-Unsettled) |
| `0x0462` | [GroupMaxSizeChanged](Messages-Group#0x0462-groupmaxsizechanged) | server to client | fields | | | [Group](Messages-Group) |
| `0x0463` | [Client0463](Messages-Unsettled#0x0463-client0463) | client to server | unverified | | | [Unsettled](Messages-Unsettled) |
| `0x0466` | [GroupMemberStats](Messages-Group#0x0466-groupmemberstats) | server to client | purpose | | | [Group](Messages-Group) |
| `0x0467` | [GroupMemberLocation](Messages-Group#0x0467-groupmemberlocation) | server to client | purpose | | | [Group](Messages-Group) |
| `0x0468` | [Server0468](Messages-Unsettled#0x0468-server0468) | server to client | unverified | | | [Unsettled](Messages-Unsettled) |
| `0x0469` | [Server0469](Messages-Map#0x0469-server0469) | server to client | unverified | | | [Map](Messages-Map) |
| `0x046F` | [GuildBankItemAdded](Messages-Guild#0x046f-guildbankitemadded) | server to client | purpose | | | [Guild](Messages-Guild) |
| `0x0470` | [GuildBankItemRemoved](Messages-Guild#0x0470-guildbankitemremoved) | server to client | fields | | | [Guild](Messages-Guild) |
| `0x0471` | [GuildBankMoveItem](Messages-Guild#0x0471-guildbankmoveitem) | client to server | fields | | | [Guild](Messages-Guild) |
| `0x0473` | [GuildBankTransferItem](Messages-Guild#0x0473-guildbanktransferitem) | client to server | purpose | | | [Guild](Messages-Guild) |
| `0x0476` | [GuildBankItemStackCountChanged](Messages-Guild#0x0476-guildbankitemstackcountchanged) | server to client | fields | | | [Guild](Messages-Guild) |
| `0x0477` | [GuildOpenBankTab](Messages-Guild#0x0477-guildopenbanktab) | client to server | fields | | | [Guild](Messages-Guild) |
| `0x0478` | [GuildBankTabCount](Messages-Guild#0x0478-guildbanktabcount) | server to client | fields | | | [Guild](Messages-Guild) |
| `0x0479` | [GuildBankTabNames](Messages-Guild#0x0479-guildbanktabnames) | server to client | fields | | | [Guild](Messages-Guild) |
| `0x047A` | [GuildBankTabItems](Messages-Guild#0x047a-guildbanktabitems) | server to client | purpose | | | [Guild](Messages-Guild) |
| `0x0480` | [GuildClassificationChanged](Messages-Guild#0x0480-guildclassificationchanged) | server to client | fields | | | [Guild](Messages-Guild) |
| `0x0481` | [GuildCreate](Messages-Guild#0x0481-guildcreate) | client to server | fields | | | [Guild](Messages-Guild) |
| `0x0487` | [GuildEventLogUpdate](Messages-Guild#0x0487-guildeventlogupdate) | server to client | fields | | | [Guild](Messages-Guild) |
| `0x0489` | [GuildEventLog](Messages-Guild#0x0489-guildeventlog) | server to client | purpose | | | [Guild](Messages-Guild) |
| `0x048A` | [GuildEventLogEntryRemoved](Messages-Guild#0x048a-guildeventlogentryremoved) | server to client | fields | | | [Guild](Messages-Guild) |
| `0x048B` | [GuildFlags](Messages-Guild#0x048b-guildflags) | server to client | purpose | | | [Guild](Messages-Guild) |
| `0x048D` | [GuildInfluenceAndMoney](Messages-Guild#0x048d-guildinfluenceandmoney) | server to client | fields | | | [Guild](Messages-Guild) |
| `0x048F` | [GuildInfoMessageChanged](Messages-Guild#0x048f-guildinfomessagechanged) | server to client | fields | | | [Guild](Messages-Guild) |
| `0x0490` | [GuildInviteAnswer](Messages-Guild#0x0490-guildinviteanswer) | client to server | fields | | | [Guild](Messages-Guild) |
| `0x0491` | [GuildInviteReceived](Messages-Guild#0x0491-guildinvitereceived) | server to client | purpose | | | [Guild](Messages-Guild) |
| `0x0493` | [GuildJoined](Messages-Guild#0x0493-guildjoined) | server to client | fields | | | [Guild](Messages-Guild) |
| `0x0495` | [GuildRemoved](Messages-Guild#0x0495-guildremoved) | server to client | fields | | | [Guild](Messages-Guild) |
| `0x0497` | [GuildMemberships](Messages-Guild#0x0497-guildmemberships) | server to client | fields | | | [Guild](Messages-Guild) |
| `0x049F` | [GuildRecruitmentAvailabilityChanged](Messages-Guild#0x049f-guildrecruitmentavailabilitychanged) | server to client | fields | | | [Guild](Messages-Guild) |
| `0x04A0` | [GuildRoster](Messages-Guild#0x04a0-guildroster) | server to client | fields | | | [Guild](Messages-Guild) |
| `0x04A1` | [GuildBankWithdrawalsChanged](Messages-Guild#0x04a1-guildbankwithdrawalschanged) | server to client | fields | | | [Guild](Messages-Guild) |
| `0x04A2` | [GuildMemberRemove](Messages-Guild#0x04a2-guildmemberremove) | server to client | fields | | | [Guild](Messages-Guild) |
| `0x04A3` | [GuildMemberChange](Messages-Guild#0x04a3-guildmemberchange) | server to client | fields | | | [Guild](Messages-Guild) |
| `0x04A5` | [GuildMessageOfTheDayChanged](Messages-Guild#0x04a5-guildmessageofthedaychanged) | server to client | fields | | | [Guild](Messages-Guild) |
| `0x04A6` | [GuildModifyHolomark](Messages-Guild#0x04a6-guildmodifyholomark) | client to server | fields | | | [Guild](Messages-Guild) |
| `0x04A8` | [GuildBankMoneyTransfer](Messages-Guild#0x04a8-guildbankmoneytransfer) | client to server | fields | | | [Guild](Messages-Guild) |
| `0x04AC` | [GuildNameplateChanged](Messages-Guild#0x04ac-guildnameplatechanged) | server to client | fields | | | [Guild](Messages-Guild) |
| `0x04AE` | [UnitGuildNameplateChanged](Messages-Guild#0x04ae-unitguildnameplatechanged) | server to client | fields | | | [Guild](Messages-Guild) |
| `0x04AF` | [GuildRenamed](Messages-Guild#0x04af-guildrenamed) | server to client | fields | | | [Guild](Messages-Guild) |
| `0x04B1` | [GuildOperationRequest](Messages-Guild#0x04b1-guildoperationrequest) | client to server | fields | | | [Guild](Messages-Guild) |
| `0x04B2` | [GuildActivatePerk](Messages-Guild#0x04b2-guildactivateperk) | client to server | fields | | | [Guild](Messages-Guild) |
| `0x04B3` | [GuildRenameBankTab](Messages-Guild#0x04b3-guildrenamebanktab) | client to server | fields | | | [Guild](Messages-Guild) |
| `0x04B6` | [GuildPerkActivated](Messages-Guild#0x04b6-guildperkactivated) | server to client | fields | | | [Guild](Messages-Guild) |
| `0x04BA` | [GuildPerkDeactivated](Messages-Guild#0x04ba-guildperkdeactivated) | server to client | fields | | | [Guild](Messages-Guild) |
| `0x04BD` | [GuildPerkUnlocked](Messages-Guild#0x04bd-guildperkunlocked) | server to client | fields | | | [Guild](Messages-Guild) |
| `0x04C1` | [GuildPvpRatingChanged](Messages-Guild#0x04c1-guildpvpratingchanged) | server to client | fields | | | [Guild](Messages-Guild) |
| `0x04C3` | [GuildQueueStateChanged](Messages-Guild#0x04c3-guildqueuestatechanged) | server to client | fields | | | [Guild](Messages-Guild) |
| `0x04C5` | [GuildRanksChanged](Messages-Guild#0x04c5-guildrankschanged) | server to client | fields | | | [Guild](Messages-Guild) |
| `0x04C9` | [GuildOperationResult](Messages-Guild#0x04c9-guildoperationresult) | server to client | fields | | | [Guild](Messages-Guild) |
| `0x04CA` | [Server04CA](Messages-Guild#0x04ca-server04ca) | server to client | unverified | | | [Guild](Messages-Guild) |
| `0x04CF` | [GuildSetStandard](Messages-Guild#0x04cf-guildsetstandard) | client to server | purpose | | | [Guild](Messages-Guild) |
| `0x04D0` | [GuildStandardChanged](Messages-Guild#0x04d0-guildstandardchanged) | server to client | fields | | | [Guild](Messages-Guild) |
| `0x04D4` | [UnitGuildsChanged](Messages-Entity#0x04d4-unitguildschanged) | server to client | fields | | | [Entity](Messages-Entity) |
| `0x04DA` | [Server04DA](Messages-Info#0x04da-server04da) | server to client | unverified | | | [Info](Messages-Info) |
| `0x04DB` | [Client04DB](Messages-Spell#0x04db-client04db) | client to server | unverified | | | [Spell](Messages-Spell) |
| `0x04DD` | [HousingCommunityPlacedResidences](Messages-Housing#0x04dd-housingcommunityplacedresidences) | server to client | fields | | | [Housing](Messages-Housing) |
| `0x04DE` | [Server04DE](Messages-Housing#0x04de-server04de) | server to client | unverified | | | [Housing](Messages-Housing) |
| `0x04DF` | [HousingResidences](Messages-Housing#0x04df-housingresidences) | server to client | purpose | | | [Housing](Messages-Housing) |
| `0x04E1` | [Server04E1](Messages-Housing#0x04e1-server04e1) | server to client | unverified | | | [Housing](Messages-Housing) |
| `0x04E6` | [Client04E6](Messages-Housing#0x04e6-client04e6) | client to server | unverified | | | [Housing](Messages-Housing) |
| `0x04E7` | [HousingAddItemToCrate](Messages-Housing#0x04e7-housingadditemtocrate) | client to server | fields | | | [Housing](Messages-Housing) |
| `0x04EA` | [HousingRequestCommunityRemoveResidence](Messages-Housing#0x04ea-housingrequestcommunityremoveresidence) | client to server | fields | | | [Housing](Messages-Housing) |
| `0x04EC` | [HousingCrateAllDecor](Messages-Housing#0x04ec-housingcratealldecor) | client to server | fields | | | [Housing](Messages-Housing) |
| `0x04ED` | [Client04ED](Messages-Unsettled#0x04ed-client04ed) | client to server | unverified | | yes | [Unsettled](Messages-Unsettled) |
| `0x04F5` | [Client04F5](Messages-Housing#0x04f5-client04f5) | client to server | unverified | | | [Housing](Messages-Housing) |
| `0x04FE` | [Server04FE](Messages-Loot#0x04fe-server04fe) | server to client | unverified | | | [Loot](Messages-Loot) |
| `0x0501` | [Server0501](Messages-Housing#0x0501-server0501) | server to client | unverified | | | [Housing](Messages-Housing) |
| `0x0504` | [Client0504](Messages-Unsettled#0x0504-client0504) | client to server | unverified | | yes | [Unsettled](Messages-Unsettled) |
| `0x0506` | [Server0506](Messages-Housing#0x0506-server0506) | server to client | unverified | | | [Housing](Messages-Housing) |
| `0x0507` | [HousingNeighbors](Messages-Housing#0x0507-housingneighbors) | server to client | purpose | | | [Housing](Messages-Housing) |
| `0x0508` | [HousingVendorList](Messages-Housing#0x0508-housingvendorlist) | server to client | purpose | | | [Housing](Messages-Housing) |
| `0x050A` | [Client050A](Messages-Housing#0x050a-client050a) | client to server | unverified | | | [Housing](Messages-Housing) |
| `0x050B` | [Client050B](Messages-Housing#0x050b-client050b) | client to server | unverified | | | [Housing](Messages-Housing) |
| `0x050D` | [Client050D](Messages-Housing#0x050d-client050d) | client to server | unverified | | | [Housing](Messages-Housing) |
| `0x050E` | [HousingSetResidenceOptions](Messages-Housing#0x050e-housingsetresidenceoptions) | client to server | fields | | | [Housing](Messages-Housing) |
| `0x0510` | [Client0510](Messages-Housing#0x0510-client0510) | client to server | unverified | | | [Housing](Messages-Housing) |
| `0x0512` | [HousingNeighborInvite](Messages-Housing#0x0512-housingneighborinvite) | client to server | fields | | | [Housing](Messages-Housing) |
| `0x0513` | [HousingNeighborInviteAnswer](Messages-Housing#0x0513-housingneighborinviteanswer) | client to server | fields | | | [Housing](Messages-Housing) |
| `0x0514` | [HousingNeighborInviteReceived](Messages-Housing#0x0514-housingneighborinvitereceived) | server to client | purpose | | | [Housing](Messages-Housing) |
| `0x0515` | [HousingNeighborEvict](Messages-Housing#0x0515-housingneighborevict) | client to server | purpose | | | [Housing](Messages-Housing) |
| `0x0516` | [Server0516](Messages-Unsettled#0x0516-server0516) | server to client | unverified | | yes | [Unsettled](Messages-Unsettled) |
| `0x0518` | [HousingNeighborSetPermissionLevel](Messages-Housing#0x0518-housingneighborsetpermissionlevel) | client to server | purpose | | | [Housing](Messages-Housing) |
| `0x0519` | [HousingNeighborUpdate](Messages-Housing#0x0519-housingneighborupdate) | server to client | purpose | | | [Housing](Messages-Housing) |
| `0x051F` | [HousingCrateAllDecorOnPlot](Messages-Housing#0x051f-housingcratealldecoronplot) | server to client | purpose | | | [Housing](Messages-Housing) |
| `0x0522` | [Client0522](Messages-Unsettled#0x0522-client0522) | client to server | unverified | | yes | [Unsettled](Messages-Unsettled) |
| `0x0523` | [Client0523](Messages-Unsettled#0x0523-client0523) | client to server | unverified | | yes | [Unsettled](Messages-Unsettled) |
| `0x0525` | [HousingRequestVendorList](Messages-Housing#0x0525-housingrequestvendorlist) | client to server | purpose | | | [Housing](Messages-Housing) |
| `0x0526` | [HousingRandomCommunityList](Messages-Housing#0x0526-housingrandomcommunitylist) | server to client | purpose | | | [Housing](Messages-Housing) |
| `0x0527` | [HousingRandomResidenceList](Messages-Housing#0x0527-housingrandomresidencelist) | server to client | purpose | | | [Housing](Messages-Housing) |
| `0x0529` | [HousingRenameProperty](Messages-Housing#0x0529-housingrenameproperty) | client to server | purpose | | | [Housing](Messages-Housing) |
| `0x052A` | [HousingRequestCommunityPlacedResidencesList](Messages-Housing#0x052a-housingrequestcommunityplacedresidenceslist) | client to server | fields | | | [Housing](Messages-Housing) |
| `0x052B` | [HousingRequestCommunityPlacement](Messages-Housing#0x052b-housingrequestcommunityplacement) | client to server | purpose | | | [Housing](Messages-Housing) |
| `0x052C` | [HousingRequestRandomCommunityList](Messages-Housing#0x052c-housingrequestrandomcommunitylist) | client to server | fields | | | [Housing](Messages-Housing) |
| `0x052D` | [HousingRequestRandomResidenceList](Messages-Housing#0x052d-housingrequestrandomresidencelist) | client to server | fields | | | [Housing](Messages-Housing) |
| `0x052E` | [HousingRequestTakeMeHome](Messages-Housing#0x052e-housingrequesttakemehome) | client to server | fields | | | [Housing](Messages-Housing) |
| `0x052F` | [Client052F](Messages-Housing#0x052f-client052f) | client to server | unverified | | | [Housing](Messages-Housing) |
| `0x0531` | [HousingVisit](Messages-Housing#0x0531-housingvisit) | client to server | purpose | | | [Housing](Messages-Housing) |
| `0x0533` | [HousingOwnership](Messages-Housing#0x0533-housingownership) | server to client | purpose | | | [Housing](Messages-Housing) |
| `0x0536` | [HousingOperationResult](Messages-Housing#0x0536-housingoperationresult) | server to client | fields | | | [Housing](Messages-Housing) |
| `0x0538` | [HousingSetCommunityPrivacyLevel](Messages-Housing#0x0538-housingsetcommunityprivacylevel) | client to server | purpose | | | [Housing](Messages-Housing) |
| `0x053A` | [HousingAttachUnitToDecor](Messages-Housing#0x053a-housingattachunittodecor) | server to client | purpose | | | [Housing](Messages-Housing) |
| `0x053B` | [HousingBuildState](Messages-Housing#0x053b-housingbuildstate) | server to client | purpose | | | [Housing](Messages-Housing) |
| `0x053C` | [HousingSetEditMode](Messages-Housing#0x053c-housingseteditmode) | client to server | fields | | | [Housing](Messages-Housing) |
| `0x0546` | [Client0546](Messages-ICComm#0x0546-client0546) | client to server | unverified | | | [ICComm](Messages-ICComm) |
| `0x0547` | [Server0547](Messages-ICComm#0x0547-server0547) | server to client | unverified | | | [ICComm](Messages-ICComm) |
| `0x0548` | [Server0548](Messages-ICComm#0x0548-server0548) | server to client | unverified | | | [ICComm](Messages-ICComm) |
| `0x0549` | [Client0549](Messages-ICComm#0x0549-client0549) | client to server | unverified | | | [ICComm](Messages-ICComm) |
| `0x054A` | [Server054A](Messages-ICComm#0x054a-server054a) | server to client | unverified | | | [ICComm](Messages-ICComm) |
| `0x054B` | [Client054B](Messages-ICComm#0x054b-client054b) | client to server | unverified | | | [ICComm](Messages-ICComm) |
| `0x054C` | [Server054C](Messages-ICComm#0x054c-server054c) | server to client | unverified | | | [ICComm](Messages-ICComm) |
| `0x054D` | [Server054D](Messages-ICComm#0x054d-server054d) | server to client | unverified | | | [ICComm](Messages-ICComm) |
| `0x054E` | [Server054E](Messages-ICComm#0x054e-server054e) | server to client | unverified | | | [ICComm](Messages-ICComm) |
| `0x0550` | [Message0550](Messages-Unsettled#0x0550-message0550) | both ways | unverified | | yes | [Unsettled](Messages-Unsettled) |
| `0x0551` | [PlayerSpells](Messages-Spell#0x0551-playerspells) | server to client | purpose | | | [Spell](Messages-Spell) |
| `0x0552` | [InspectRequest](Messages-Entity#0x0552-inspectrequest) | client to server | fields | | | [Entity](Messages-Entity) |
| `0x0553` | [InspectResponse](Messages-Entity#0x0553-inspectresponse) | server to client | purpose | | | [Entity](Messages-Entity) |
| `0x0554` | [Server0554](Messages-Unsettled#0x0554-server0554) | server to client | unverified | | | [Unsettled](Messages-Unsettled) |
| `0x0555` | [Server0555](Messages-Instance#0x0555-server0555) | server to client | unverified | | | [Instance](Messages-Instance) |
| `0x055E` | [ItemAuctionBid](Messages-Marketplace#0x055e-itemauctionbid) | client to server | fields | | | [Marketplace](Messages-Marketplace) |
| `0x055F` | [ItemAuctionBidPosted](Messages-Marketplace#0x055f-itemauctionbidposted) | server to client | purpose | | | [Marketplace](Messages-Marketplace) |
| `0x0560` | [ItemAuctionBidResult](Messages-Marketplace#0x0560-itemauctionbidresult) | server to client | purpose | | | [Marketplace](Messages-Marketplace) |
| `0x0561` | [ItemAuctionExpired](Messages-Marketplace#0x0561-itemauctionexpired) | server to client | purpose | | | [Marketplace](Messages-Marketplace) |
| `0x0562` | [ItemAuctionOutbid](Messages-Marketplace#0x0562-itemauctionoutbid) | server to client | purpose | | | [Marketplace](Messages-Marketplace) |
| `0x0563` | [ItemAuctionSearchResults](Messages-Marketplace#0x0563-itemauctionsearchresults) | server to client | purpose | | | [Marketplace](Messages-Marketplace) |
| `0x0564` | [ItemAuctionWon](Messages-Marketplace#0x0564-itemauctionwon) | server to client | purpose | | | [Marketplace](Messages-Marketplace) |
| `0x0565` | [ItemAuctionCancelResult](Messages-Marketplace#0x0565-itemauctioncancelresult) | server to client | purpose | | | [Marketplace](Messages-Marketplace) |
| `0x0566` | [ItemDeprecationAlert](Messages-Mail#0x0566-itemdeprecationalert) | server to client | fields | | | [Mail](Messages-Mail) |
| `0x0567` | [Server0567](Messages-Abilities#0x0567-server0567) | server to client | unverified | | | [Abilities](Messages-Abilities) |
| `0x0568` | [ItemsSwapped](Messages-Entity#0x0568-itemsswapped) | server to client | fields | | | [Entity](Messages-Entity) |
| `0x0569` | [ItemMoved](Messages-Entity#0x0569-itemmoved) | server to client | fields | | | [Entity](Messages-Entity) |
| `0x056A` | [Server056A](Messages-Inventory#0x056a-server056a) | server to client | unverified | | | [Inventory](Messages-Inventory) |
| `0x056B` | [Server056B](Messages-Inventory#0x056b-server056b) | server to client | unverified | | | [Inventory](Messages-Inventory) |
| `0x056C` | [Server056C](Messages-Inventory#0x056c-server056c) | server to client | unverified | | | [Inventory](Messages-Inventory) |
| `0x056D` | [Server056D](Messages-Inventory#0x056d-server056d) | server to client | unverified | | | [Inventory](Messages-Inventory) |
| `0x056E` | [Client056E](Messages-Unsettled#0x056e-client056e) | client to server | unverified | | yes | [Unsettled](Messages-Unsettled) |
| `0x056F` | [Message056F](Messages-Option#0x056f-message056f) | both ways | unverified | | | [Option](Messages-Option) |
| `0x0570` | [Client0570](Messages-Option#0x0570-client0570) | client to server | unverified | | | [Option](Messages-Option) |
| `0x0571` | [Client0571](Messages-Option#0x0571-client0571) | client to server | unverified | | | [Option](Messages-Option) |
| `0x0579` | [Server0579](Messages-Leaderboard#0x0579-server0579) | server to client | unverified | | | [Leaderboard](Messages-Leaderboard) |
| `0x057A` | [Server057A](Messages-Leaderboard#0x057a-server057a) | server to client | unverified | | | [Leaderboard](Messages-Leaderboard) |
| `0x057B` | [Client057B](Messages-Unsettled#0x057b-client057b) | client to server | unverified | | yes | [Unsettled](Messages-Unsettled) |
| `0x057C` | [Client057C](Messages-Instance#0x057c-client057c) | client to server | unverified | | | [Instance](Messages-Instance) |
| `0x058C` | [Server058C](Messages-Unsettled#0x058c-server058c) | server to client | unverified | | yes | [Unsettled](Messages-Unsettled) |
| `0x058F` | [WorldHello](Messages-Pregame#0x058f-worldhello) | client to server | fields | | | [Pregame](Messages-Pregame) |
| `0x0591` | [LoginAccepted](Messages-Pregame#0x0591-loginaccepted) | server to client | fields | | | [Pregame](Messages-Pregame) |
| `0x0592` | [LoginRequest](Messages-Pregame#0x0592-loginrequest) | client to server | fields | | | [Pregame](Messages-Pregame) |
| `0x0594` | [WorldLogout](Messages-Pregame#0x0594-worldlogout) | server to client | fields | | | [Pregame](Messages-Pregame) |
| `0x0597` | [Client0597](Messages-Info#0x0597-client0597) | client to server | unverified | | | [Info](Messages-Info) |
| `0x0598` | [Server0598](Messages-Info#0x0598-server0598) | server to client | unverified | | | [Info](Messages-Info) |
| `0x0599` | [Server0599](Messages-Info#0x0599-server0599) | server to client | unverified | | | [Info](Messages-Info) |
| `0x059C` | [Client059C](Messages-Info#0x059c-client059c) | client to server | unverified | | | [Info](Messages-Info) |
| `0x059D` | [Server059D](Messages-Info#0x059d-server059d) | server to client | unverified | | | [Info](Messages-Info) |
| `0x059F` | [Client059F](Messages-Unsettled#0x059f-client059f) | client to server | unverified | | | [Unsettled](Messages-Unsettled) |
| `0x05A0` | [Server05A0](Messages-Unsettled#0x05a0-server05a0) | server to client | unverified | | | [Unsettled](Messages-Unsettled) |
| `0x05A1` | [Server05A1](Messages-Unsettled#0x05a1-server05a1) | server to client | unverified | | | [Unsettled](Messages-Unsettled) |
| `0x05A2` | [MailResult](Messages-Mail#0x05a2-mailresult) | server to client | purpose | | | [Mail](Messages-Mail) |
| `0x05A3` | [AvailableMail](Messages-Mail#0x05a3-availablemail) | server to client | purpose | | | [Mail](Messages-Mail) |
| `0x05A7` | [UnavailableMail](Messages-Mail#0x05a7-unavailablemail) | server to client | fields | | | [Mail](Messages-Mail) |
| `0x05A8` | [MailAttachmentResult](Messages-Mail#0x05a8-mailattachmentresult) | server to client | fields | | | [Mail](Messages-Mail) |
| `0x05B0` | [MatchingPartialGroupAllowedChanged](Messages-MatchingGame#0x05b0-matchingpartialgroupallowedchanged) | server to client | fields | | | [MatchingGame](Messages-MatchingGame) |
| `0x05B2` | [MatchingRoleCheckResponse](Messages-MatchingGame#0x05b2-matchingrolecheckresponse) | client to server | fields | | | [MatchingGame](Messages-MatchingGame) |
| `0x05B4` | [MatchingQueueLeaveAll](Messages-MatchingGame#0x05b4-matchingqueueleaveall) | client to server | fields | | | [MatchingGame](Messages-MatchingGame) |
| `0x05B5` | [MatchingQueueLeave](Messages-MatchingGame#0x05b5-matchingqueueleave) | client to server | fields | | | [MatchingGame](Messages-MatchingGame) |
| `0x05B6` | [MatchingQueueLeaveAsGroup](Messages-MatchingGame#0x05b6-matchingqueueleaveasgroup) | client to server | fields | | | [MatchingGame](Messages-MatchingGame) |
| `0x05B8` | [MatchingEligibilityChanged](Messages-MatchingGame#0x05b8-matchingeligibilitychanged) | server to client | fields | | | [MatchingGame](Messages-MatchingGame) |
| `0x05BC` | [MatchPendingCancelled](Messages-MatchingGame#0x05bc-matchpendingcancelled) | server to client | fields | | | [MatchingGame](Messages-MatchingGame) |
| `0x05BE` | [MatchFinished](Messages-MatchingGame#0x05be-matchfinished) | server to client | fields | | | [MatchingGame](Messages-MatchingGame) |
| `0x05BF` | [MatchEntered](Messages-MatchingGame#0x05bf-matchentered) | server to client | fields | | | [MatchingGame](Messages-MatchingGame) |
| `0x05C0` | [MatchExited](Messages-MatchingGame#0x05c0-matchexited) | server to client | fields | | | [MatchingGame](Messages-MatchingGame) |
| `0x05C4` | [MatchReadyInProgress](Messages-MatchingGame#0x05c4-matchreadyinprogress) | server to client | fields | | | [MatchingGame](Messages-MatchingGame) |
| `0x05C6` | [MatchJoined](Messages-MatchingGame#0x05c6-matchjoined) | server to client | fields | | | [MatchingGame](Messages-MatchingGame) |
| `0x05C8` | [MatchReadyResponse](Messages-MatchingGame#0x05c8-matchreadyresponse) | client to server | fields | | | [MatchingGame](Messages-MatchingGame) |
| `0x05CA` | [MatchReady](Messages-MatchingGame#0x05ca-matchready) | server to client | fields | | | [MatchingGame](Messages-MatchingGame) |
| `0x05CC` | [MatchPendingAccepted](Messages-MatchingGame#0x05cc-matchpendingaccepted) | server to client | fields | | | [MatchingGame](Messages-MatchingGame) |
| `0x05CF` | [Server05CF](Messages-Unsettled#0x05cf-server05cf) | server to client | unverified | | yes | [Unsettled](Messages-Unsettled) |
| `0x05D1` | [MatchVoteKickInitiate](Messages-MatchingGame#0x05d1-matchvotekickinitiate) | client to server | fields | | | [MatchingGame](Messages-MatchingGame) |
| `0x05D3` | [MatchVoteSurrenderInitiate](Messages-MatchingGame#0x05d3-matchvotesurrenderinitiate) | client to server | fields | | | [MatchingGame](Messages-MatchingGame) |
| `0x05D5` | [MatchLookForReplacements](Messages-MatchingGame#0x05d5-matchlookforreplacements) | client to server | fields | | | [MatchingGame](Messages-MatchingGame) |
| `0x05D9` | [MatchingPenalties](Messages-MatchingGame#0x05d9-matchingpenalties) | server to client | fields | | | [MatchingGame](Messages-MatchingGame) |
| `0x05DA` | [MatchLeave](Messages-MatchingGame#0x05da-matchleave) | client to server | fields | | | [MatchingGame](Messages-MatchingGame) |
| `0x05DC` | [MatchLeft](Messages-MatchingGame#0x05dc-matchleft) | server to client | fields | | | [MatchingGame](Messages-MatchingGame) |
| `0x05DF` | [MatchingQueueJoined](Messages-MatchingGame#0x05df-matchingqueuejoined) | server to client | fields | | | [MatchingGame](Messages-MatchingGame) |
| `0x05E1` | [MatchingQueueOperationResult](Messages-MatchingGame#0x05e1-matchingqueueoperationresult) | server to client | purpose | | | [MatchingGame](Messages-MatchingGame) |
| `0x05E3` | [MatchingQueueStatusChanged](Messages-MatchingGame#0x05e3-matchingqueuestatuschanged) | server to client | purpose | | | [MatchingGame](Messages-MatchingGame) |
| `0x05E5` | [Server05E5](Messages-Pvp#0x05e5-server05e5) | server to client | unverified | | | [Pvp](Messages-Pvp) |
| `0x05E6` | [MatchPvpInactivityAlert](Messages-MatchingGame#0x05e6-matchpvpinactivityalert) | server to client | fields | | | [MatchingGame](Messages-MatchingGame) |
| `0x05E7` | [PvpKillNotification](Messages-MatchingGame#0x05e7-pvpkillnotification) | server to client | fields | | | [MatchingGame](Messages-MatchingGame) |
| `0x05E8` | [Server05E8](Messages-Pvp#0x05e8-server05e8) | server to client | unverified | | | [Pvp](Messages-Pvp) |
| `0x05E9` | [Server05E9](Messages-Pvp#0x05e9-server05e9) | server to client | unverified | | | [Pvp](Messages-Pvp) |
| `0x05EA` | [Server05EA](Messages-Pvp#0x05ea-server05ea) | server to client | unverified | | | [Pvp](Messages-Pvp) |
| `0x05ED` | [Server05ED](Messages-Pvp#0x05ed-server05ed) | server to client | unverified | | | [Pvp](Messages-Pvp) |
| `0x05EE` | [Server05EE](Messages-Pvp#0x05ee-server05ee) | server to client | unverified | | | [Pvp](Messages-Pvp) |
| `0x05EF` | [MatchingQueueJoin](Messages-MatchingGame#0x05ef-matchingqueuejoin) | client to server | fields | | | [MatchingGame](Messages-MatchingGame) |
| `0x05F1` | [MatchingRoleCheckStarted](Messages-MatchingGame#0x05f1-matchingrolecheckstarted) | server to client | fields | | | [MatchingGame](Messages-MatchingGame) |
| `0x05F2` | [MatchLookingForReplacements](Messages-MatchingGame#0x05f2-matchlookingforreplacements) | server to client | fields | | | [MatchingGame](Messages-MatchingGame) |
| `0x05F3` | [MatchingQueueJoinAsGroup](Messages-MatchingGame#0x05f3-matchingqueuejoinasgroup) | client to server | fields | | | [MatchingGame](Messages-MatchingGame) |
| `0x05F8` | [MatchingQueueRandom](Messages-MatchingGame#0x05f8-matchingqueuerandom) | client to server | fields | | | [MatchingGame](Messages-MatchingGame) |
| `0x05F9` | [MatchingQueueRandomAsGroup](Messages-MatchingGame#0x05f9-matchingqueuerandomasgroup) | client to server | fields | | | [MatchingGame](Messages-MatchingGame) |
| `0x0600` | [Server0600](Messages-Group#0x0600-server0600) | server to client | unverified | | | [Group](Messages-Group) |
| `0x0602` | [MatchStopLookingForReplacements](Messages-MatchingGame#0x0602-matchstoplookingforreplacements) | client to server | fields | | | [MatchingGame](Messages-MatchingGame) |
| `0x0604` | [MatchStoppedLookingForReplacements](Messages-MatchingGame#0x0604-matchstoppedlookingforreplacements) | server to client | fields | | | [MatchingGame](Messages-MatchingGame) |
| `0x0606` | [MatchTransferIn](Messages-MatchingGame#0x0606-matchtransferin) | client to server | fields | | | [MatchingGame](Messages-MatchingGame) |
| `0x060A` | [MatchingQueuedPlayers](Messages-MatchingGame#0x060a-matchingqueuedplayers) | server to client | purpose | | | [MatchingGame](Messages-MatchingGame) |
| `0x060D` | [MatchVoteKickCancelled](Messages-MatchingGame#0x060d-matchvotekickcancelled) | server to client | fields | | | [MatchingGame](Messages-MatchingGame) |
| `0x0612` | [MatchVoteKickFailed](Messages-MatchingGame#0x0612-matchvotekickfailed) | server to client | fields | | | [MatchingGame](Messages-MatchingGame) |
| `0x0614` | [MatchVoteKickBegin](Messages-MatchingGame#0x0614-matchvotekickbegin) | server to client | purpose | | | [MatchingGame](Messages-MatchingGame) |
| `0x0616` | [MatchVoteKickCooldown](Messages-MatchingGame#0x0616-matchvotekickcooldown) | server to client | purpose | | | [MatchingGame](Messages-MatchingGame) |
| `0x0617` | [MatchVoteKickCast](Messages-MatchingGame#0x0617-matchvotekickcast) | client to server | fields | | | [MatchingGame](Messages-MatchingGame) |
| `0x061A` | [MatchVoteKickSucceeded](Messages-MatchingGame#0x061a-matchvotekicksucceeded) | server to client | fields | | | [MatchingGame](Messages-MatchingGame) |
| `0x061F` | [MatchVoteSurrenderFailed](Messages-MatchingGame#0x061f-matchvotesurrenderfailed) | server to client | fields | | | [MatchingGame](Messages-MatchingGame) |
| `0x0621` | [MatchVoteSurrenderBegin](Messages-MatchingGame#0x0621-matchvotesurrenderbegin) | server to client | fields | | | [MatchingGame](Messages-MatchingGame) |
| `0x0623` | [MatchOperationResult](Messages-MatchingGame#0x0623-matchoperationresult) | server to client | fields | | | [MatchingGame](Messages-MatchingGame) |
| `0x0624` | [MatchVoteSurrenderCast](Messages-MatchingGame#0x0624-matchvotesurrendercast) | client to server | fields | | | [MatchingGame](Messages-MatchingGame) |
| `0x0628` | [MatchingAverageWaitTime](Messages-MatchingGame#0x0628-matchingaveragewaittime) | server to client | fields | | | [MatchingGame](Messages-MatchingGame) |
| `0x062A` | [Message062A](Messages-Unsettled#0x062a-message062a) | both ways | unverified | | yes | [Unsettled](Messages-Unsettled) |
| `0x0634` | [Message0634](Messages-WorldEntry#0x0634-message0634) | both ways | unverified | | | [WorldEntry](Messages-WorldEntry) |
| `0x0635` | [MovementControlReceipt](Messages-Movement#0x0635-movementcontrolreceipt) | client to server | fields | | | [Movement](Messages-Movement) |
| `0x0636` | [MovementControl](Messages-Movement#0x0636-movementcontrol) | server to client | fields | | | [Movement](Messages-Movement) |
| `0x0637` | [ClientMovement](Messages-Movement#0x0637-clientmovement) | client to server | purpose | | | [Movement](Messages-Movement) |
| `0x0638` | [UnitMovement](Messages-Movement#0x0638-unitmovement) | server to client | purpose | | | [Movement](Messages-Movement) |
| `0x0639` | [MovementControlEnd](Messages-Movement#0x0639-movementcontrolend) | server to client | fields | | | [Movement](Messages-Movement) |
| `0x063A` | [ZoneChange](Messages-Movement#0x063a-zonechange) | client to server | fields | | | [Movement](Messages-Movement) |
| `0x063B` | [Client063B](Messages-Unsettled#0x063b-client063b) | client to server | unverified | | | [Unsettled](Messages-Unsettled) |
| `0x063D` | [LoginDenied](Messages-Pregame#0x063d-logindenied) | server to client | fields | | | [Pregame](Messages-Pregame) |
| `0x063E` | [Message063E](Messages-Unsettled#0x063e-message063e) | both ways | unverified | | yes | [Unsettled](Messages-Unsettled) |
| `0x063F` | [Server063F](Messages-Unsettled#0x063f-server063f) | server to client | unverified | | | [Unsettled](Messages-Unsettled) |
| `0x0640` | [MarketplaceStatusChanged](Messages-Marketplace#0x0640-marketplacestatuschanged) | server to client | fields | | | [Marketplace](Messages-Marketplace) |
| `0x0642` | [Server0642](Messages-Crafting#0x0642-server0642) | server to client | unverified | | | [Crafting](Messages-Crafting) |
| `0x064C` | [OwnedCommodityOrders](Messages-Marketplace#0x064c-ownedcommodityorders) | server to client | purpose | | | [Marketplace](Messages-Marketplace) |
| `0x064D` | [OwnedItemAuctions](Messages-Marketplace#0x064d-owneditemauctions) | server to client | purpose | | | [Marketplace](Messages-Marketplace) |
| `0x0667` | [ScientistExperimentationStarted](Messages-PlayerPath#0x0667-scientistexperimentationstarted) | server to client | fields | | | [PlayerPath](Messages-PlayerPath) |
| `0x0669` | [ScanbotState](Messages-PlayerPath#0x0669-scanbotstate) | server to client | purpose | | | [PlayerPath](Messages-PlayerPath) |
| `0x066A` | [ScientistExperimentationAttempt](Messages-PlayerPath#0x066a-scientistexperimentationattempt) | client to server | fields | | | [PlayerPath](Messages-PlayerPath) |
| `0x066C` | [SettlerBuildResult](Messages-PlayerPath#0x066c-settlerbuildresult) | server to client | purpose | | | [PlayerPath](Messages-PlayerPath) |
| `0x066D` | [SettlerBuildInvoke](Messages-PlayerPath#0x066d-settlerbuildinvoke) | server to client | fields | | | [PlayerPath](Messages-PlayerPath) |
| `0x066E` | [SettlerBuildStatusList](Messages-PlayerPath#0x066e-settlerbuildstatuslist) | server to client | purpose | | | [PlayerPath](Messages-PlayerPath) |
| `0x066F` | [SettlerHubReward](Messages-PlayerPath#0x066f-settlerhubreward) | server to client | fields | | | [PlayerPath](Messages-PlayerPath) |
| `0x0670` | [SettlerImprovementBuildTier](Messages-PlayerPath#0x0670-settlerimprovementbuildtier) | client to server | fields | | | [PlayerPath](Messages-PlayerPath) |
| `0x0671` | [SettlerBuildStatus](Messages-PlayerPath#0x0671-settlerbuildstatus) | server to client | purpose | | | [PlayerPath](Messages-PlayerPath) |
| `0x0672` | [SettlerNotifyUse](Messages-PlayerPath#0x0672-settlernotifyuse) | server to client | purpose | | | [PlayerPath](Messages-PlayerPath) |
| `0x0673` | [SettlerInfrastructureComplete](Messages-PlayerPath#0x0673-settlerinfrastructurecomplete) | server to client | fields | | | [PlayerPath](Messages-PlayerPath) |
| `0x0674` | [SettlerInfrastructureUpdated](Messages-PlayerPath#0x0674-settlerinfrastructureupdated) | server to client | fields | | | [PlayerPath](Messages-PlayerPath) |
| `0x0675` | [SettlerInfrastructureStarted](Messages-PlayerPath#0x0675-settlerinfrastructurestarted) | server to client | fields | | | [PlayerPath](Messages-PlayerPath) |
| `0x0676` | [SoldierBuildInvoke](Messages-PlayerPath#0x0676-soldierbuildinvoke) | server to client | fields | | | [PlayerPath](Messages-PlayerPath) |
| `0x0677` | [SoldierOrdersText](Messages-PlayerPath#0x0677-soldierorderstext) | server to client | fields | | | [PlayerPath](Messages-PlayerPath) |
| `0x0678` | [SoldierEventUnitUpdate](Messages-PlayerPath#0x0678-soldiereventunitupdate) | server to client | fields | | | [PlayerPath](Messages-PlayerPath) |
| `0x0679` | [SoldierHoldoutNextWave](Messages-PlayerPath#0x0679-soldierholdoutnextwave) | server to client | fields | | | [PlayerPath](Messages-PlayerPath) |
| `0x067A` | [SoldierEventUnitRemove](Messages-PlayerPath#0x067a-soldiereventunitremove) | server to client | fields | | | [PlayerPath](Messages-PlayerPath) |
| `0x067B` | [SoldierHoldoutStatus](Messages-PlayerPath#0x067b-soldierholdoutstatus) | server to client | fields | | | [PlayerPath](Messages-PlayerPath) |
| `0x067C` | [SoldierHoldoutEnd](Messages-PlayerPath#0x067c-soldierholdoutend) | server to client | fields | | | [PlayerPath](Messages-PlayerPath) |
| `0x067D` | [SoldierImprovementBuild](Messages-PlayerPath#0x067d-soldierimprovementbuild) | client to server | fields | | | [PlayerPath](Messages-PlayerPath) |
| `0x067E` | [SoldierWhackAMoleBurrows](Messages-PlayerPath#0x067e-soldierwhackamoleburrows) | server to client | fields | | | [PlayerPath](Messages-PlayerPath) |
| `0x067F` | [SoldierHoldoutDeath](Messages-PlayerPath#0x067f-soldierholdoutdeath) | server to client | fields | | | [PlayerPath](Messages-PlayerPath) |
| `0x0680` | [SoldierBuildCredits](Messages-PlayerPath#0x0680-soldierbuildcredits) | server to client | fields | | | [PlayerPath](Messages-PlayerPath) |
| `0x0681` | [SoldierImprovementBuilt](Messages-PlayerPath#0x0681-soldierimprovementbuilt) | server to client | fields | | | [PlayerPath](Messages-PlayerPath) |
| `0x0687` | [Server0687](Messages-Marketplace#0x0687-server0687) | server to client | unverified | | | [Marketplace](Messages-Marketplace) |
| `0x0688` | [Server0688](Messages-Marketplace#0x0688-server0688) | server to client | unverified | | | [Marketplace](Messages-Marketplace) |
| `0x0689` | [Server0689](Messages-WorldEntry#0x0689-server0689) | server to client | unverified | | | [WorldEntry](Messages-WorldEntry) |
| `0x068A` | [Client068A](Messages-Unsettled#0x068a-client068a) | client to server | unverified | | | [Unsettled](Messages-Unsettled) |
| `0x068B` | [Server068B](Messages-Pet#0x068b-server068b) | server to client | unverified | | | [Pet](Messages-Pet) |
| `0x068C` | [ScanbotRename](Messages-PlayerPath#0x068c-scanbotrename) | client to server | purpose | | | [PlayerPath](Messages-PlayerPath) |
| `0x068D` | [Server068D](Messages-Pet#0x068d-server068d) | server to client | unverified | | | [Pet](Messages-Pet) |
| `0x068E` | [Client068E](Messages-Pet#0x068e-client068e) | client to server | unverified | | | [Pet](Messages-Pet) |
| `0x068F` | [Server068F](Messages-Pet#0x068f-server068f) | server to client | unverified | | | [Pet](Messages-Pet) |
| `0x0693` | [Client0693](Messages-Utility#0x0693-client0693) | client to server | unverified | | | [Utility](Messages-Utility) |
| `0x0694` | [Server0694](Messages-Utility#0x0694-server0694) | server to client | unverified | | | [Utility](Messages-Utility) |
| `0x06B2` | [PathChangeRequest](Messages-PlayerPath#0x06b2-pathchangerequest) | client to server | purpose | | | [PlayerPath](Messages-PlayerPath) |
| `0x06B3` | [PathChangeResult](Messages-PlayerPath#0x06b3-pathchangeresult) | server to client | fields | | | [PlayerPath](Messages-PlayerPath) |
| `0x06B4` | [PathRefresh](Messages-PlayerPath#0x06b4-pathrefresh) | server to client | fields | | | [PlayerPath](Messages-PlayerPath) |
| `0x06B5` | [PathEpisodeProgress](Messages-PlayerPath#0x06b5-pathepisodeprogress) | server to client | fields | | | [PlayerPath](Messages-PlayerPath) |
| `0x06B6` | [ExplorerClueUnitRemoved](Messages-PlayerPath#0x06b6-explorerclueunitremoved) | server to client | fields | | | [PlayerPath](Messages-PlayerPath) |
| `0x06B7` | [ExplorerClueRemoved](Messages-PlayerPath#0x06b7-explorerclueremoved) | server to client | fields | | | [PlayerPath](Messages-PlayerPath) |
| `0x06B8` | [ExplorerClueLocationSet](Messages-PlayerPath#0x06b8-explorercluelocationset) | server to client | fields | | | [PlayerPath](Messages-PlayerPath) |
| `0x06B9` | [ExplorerClueUnitsAdded](Messages-PlayerPath#0x06b9-explorerclueunitsadded) | server to client | fields | | | [PlayerPath](Messages-PlayerPath) |
| `0x06BA` | [PathMissionsActivated](Messages-PlayerPath#0x06ba-pathmissionsactivated) | server to client | purpose | | | [PlayerPath](Messages-PlayerPath) |
| `0x06BB` | [PathMissionUpdate](Messages-PlayerPath#0x06bb-pathmissionupdate) | server to client | fields | | | [PlayerPath](Messages-PlayerPath) |
| `0x06BC` | [PathState](Messages-PlayerPath#0x06bc-pathstate) | server to client | fields | | | [PlayerPath](Messages-PlayerPath) |
| `0x06BD` | [PathUnlockRequest](Messages-PlayerPath#0x06bd-pathunlockrequest) | client to server | fields | | | [PlayerPath](Messages-PlayerPath) |
| `0x06BE` | [PathUnlockResult](Messages-PlayerPath#0x06be-pathunlockresult) | server to client | purpose | | | [PlayerPath](Messages-PlayerPath) |
| `0x06BF` | [PathCurrentEpisodeSet](Messages-PlayerPath#0x06bf-pathcurrentepisodeset) | server to client | fields | | | [PlayerPath](Messages-PlayerPath) |
| `0x06C5` | [Client06C5](Messages-Support#0x06c5-client06c5) | client to server | unverified | | | [Support](Messages-Support) |
| `0x06D1` | [Client06D1](Messages-Support#0x06d1-client06d1) | client to server | unverified | | | [Support](Messages-Support) |
| `0x06DA` | [CommodityOrderSubmit](Messages-Marketplace#0x06da-commodityordersubmit) | client to server | purpose | | | [Marketplace](Messages-Marketplace) |
| `0x06DB` | [CommodityOrderResult](Messages-Marketplace#0x06db-commodityorderresult) | server to client | purpose | | | [Marketplace](Messages-Marketplace) |
| `0x06DC` | [ItemAuctionPost](Messages-Marketplace#0x06dc-itemauctionpost) | client to server | fields | | | [Marketplace](Messages-Marketplace) |
| `0x06DD` | [ItemAuctionPostResult](Messages-Marketplace#0x06dd-itemauctionpostresult) | server to client | purpose | | | [Marketplace](Messages-Marketplace) |
| `0x06DE` | [Server06DE](Messages-Unsettled#0x06de-server06de) | server to client | unverified | | yes | [Unsettled](Messages-Unsettled) |
| `0x06DF` | [Server06DF](Messages-Abilities#0x06df-server06df) | server to client | unverified | | | [Abilities](Messages-Abilities) |
| `0x06E7` | [Client06E7](Messages-Unsettled#0x06e7-client06e7) | client to server | unverified | | | [Unsettled](Messages-Unsettled) |
| `0x06E8` | [PtrCopyCurrentCharacter](Messages-Pregame#0x06e8-ptrcopycurrentcharacter) | client to server | fields | | | [Pregame](Messages-Pregame) |
| `0x06EA` | [PtrCopyQueued](Messages-Pregame#0x06ea-ptrcopyqueued) | server to client | fields | | | [Pregame](Messages-Pregame) |
| `0x06EE` | [Client06EE](Messages-PublicEvent#0x06ee-client06ee) | client to server | unverified | | | [PublicEvent](Messages-PublicEvent) |
| `0x06F1` | [Server06F1](Messages-PublicEvent#0x06f1-server06f1) | server to client | unverified | | | [PublicEvent](Messages-PublicEvent) |
| `0x06F5` | [Server06F5](Messages-PublicEvent#0x06f5-server06f5) | server to client | unverified | | | [PublicEvent](Messages-PublicEvent) |
| `0x06F6` | [Server06F6](Messages-PublicEvent#0x06f6-server06f6) | server to client | unverified | | | [PublicEvent](Messages-PublicEvent) |
| `0x06F7` | [Server06F7](Messages-Unsettled#0x06f7-server06f7) | server to client | unverified | | yes | [Unsettled](Messages-Unsettled) |
| `0x06F9` | [Server06F9](Messages-PublicEvent#0x06f9-server06f9) | server to client | unverified | | | [PublicEvent](Messages-PublicEvent) |
| `0x06FA` | [Client06FA](Messages-PublicEvent#0x06fa-client06fa) | client to server | unverified | | | [PublicEvent](Messages-PublicEvent) |
| `0x06FB` | [Server06FB](Messages-Unsettled#0x06fb-server06fb) | server to client | unverified | | yes | [Unsettled](Messages-Unsettled) |
| `0x06FD` | [Server06FD](Messages-PublicEvent#0x06fd-server06fd) | server to client | unverified | | | [PublicEvent](Messages-PublicEvent) |
| `0x06FE` | [Server06FE](Messages-PublicEvent#0x06fe-server06fe) | server to client | unverified | | | [PublicEvent](Messages-PublicEvent) |
| `0x06FF` | [Server06FF](Messages-PublicEvent#0x06ff-server06ff) | server to client | unverified | | | [PublicEvent](Messages-PublicEvent) |
| `0x0700` | [Server0700](Messages-PublicEvent#0x0700-server0700) | server to client | unverified | | | [PublicEvent](Messages-PublicEvent) |
| `0x0701` | [Client0701](Messages-Unsettled#0x0701-client0701) | client to server | unverified | | yes | [Unsettled](Messages-Unsettled) |
| `0x0715` | [LoginQueueFinished](Messages-Pregame#0x0715-loginqueuefinished) | server to client | fields | | | [Pregame](Messages-Pregame) |
| `0x0717` | [LoginQueueStatus](Messages-Pregame#0x0717-loginqueuestatus) | server to client | fields | | | [Pregame](Messages-Pregame) |
| `0x0718` | [Server0718](Messages-Unsettled#0x0718-server0718) | server to client | unverified | | yes | [Unsettled](Messages-Unsettled) |
| `0x0719` | [Client0719](Messages-Instance#0x0719-client0719) | client to server | unverified | | | [Instance](Messages-Instance) |
| `0x071A` | [RaidLockouts](Messages-Group#0x071a-raidlockouts) | server to client | fields | | | [Group](Messages-Group) |
| `0x071B` | [Client071B](Messages-Utility#0x071b-client071b) | client to server | unverified | | | [Utility](Messages-Utility) |
| `0x071C` | [Message071C](Messages-Utility#0x071c-message071c) | server to client | unverified | | | [Utility](Messages-Utility) |
| `0x071D` | [CinematicCameraSubjectPositionVelocity](Messages-Cinematic#0x071d-cinematiccamerasubjectpositionvelocity) | client to server | purpose | | | [Cinematic](Messages-Cinematic) |
| `0x071E` | [CinematicCameraSubjectSpline](Messages-Cinematic#0x071e-cinematiccamerasubjectspline) | client to server | purpose | | | [Cinematic](Messages-Cinematic) |
| `0x071F` | [CinematicCameraSubjectUnit](Messages-Cinematic#0x071f-cinematiccamerasubjectunit) | client to server | fields | | | [Cinematic](Messages-Cinematic) |
| `0x0720` | [CinematicProgress](Messages-Cinematic#0x0720-cinematicprogress) | client to server | purpose | | | [Cinematic](Messages-Cinematic) |
| `0x0721` | [CinematicWhiteOutFinished](Messages-Cinematic#0x0721-cinematicwhiteoutfinished) | client to server | fields | | | [Cinematic](Messages-Cinematic) |
| `0x0723` | [GenericFloaterText](Messages-Spell#0x0723-genericfloatertext) | server to client | fields | | | [Spell](Messages-Spell) |
| `0x0724` | [Server0724](Messages-Story#0x0724-server0724) | server to client | unverified | | | [Story](Messages-Story) |
| `0x0737` | [Server0737](Messages-Map#0x0737-server0737) | server to client | unverified | | | [Map](Messages-Map) |
| `0x0738` | [GenericFloaterFormatted](Messages-Spell#0x0738-genericfloaterformatted) | server to client | purpose | | | [Spell](Messages-Spell) |
| `0x073A` | [Server073A](Messages-Story#0x073a-server073a) | server to client | unverified | | | [Story](Messages-Story) |
| `0x074A` | [Server074A](Messages-Unsettled#0x074a-server074a) | server to client | unverified | | | [Unsettled](Messages-Unsettled) |
| `0x0753` | [UnitSay](Messages-Entity#0x0753-unitsay) | server to client | purpose | | | [Entity](Messages-Entity) |
| `0x0754` | [Client0754](Messages-Map#0x0754-client0754) | client to server | unverified | | | [Map](Messages-Map) |
| `0x0755` | [Server0755](Messages-Story#0x0755-server0755) | server to client | unverified | | | [Story](Messages-Story) |
| `0x0757` | [Server0757](Messages-Story#0x0757-server0757) | server to client | unverified | | | [Story](Messages-Story) |
| `0x0758` | [Server0758](Messages-Map#0x0758-server0758) | server to client | unverified | | | [Map](Messages-Map) |
| `0x0759` | [Server0759](Messages-Map#0x0759-server0759) | server to client | unverified | | | [Map](Messages-Map) |
| `0x075A` | [Server075A](Messages-Story#0x075a-server075a) | server to client | unverified | | | [Story](Messages-Story) |
| `0x075B` | [Server075B](Messages-Story#0x075b-server075b) | server to client | unverified | | | [Story](Messages-Story) |
| `0x075C` | [UnitYell](Messages-Entity#0x075c-unityell) | server to client | purpose | | | [Entity](Messages-Entity) |
| `0x075F` | [Server075F](Messages-Achievement#0x075f-server075f) | server to client | unverified | | | [Achievement](Messages-Achievement) |
| `0x0760` | [Message0760](Messages-Unsettled#0x0760-message0760) | both ways | unverified | | yes | [Unsettled](Messages-Unsettled) |
| `0x0761` | [RealmList](Messages-Pregame#0x0761-realmlist) | both ways | fields | | | [Pregame](Messages-Pregame) |
| `0x0762` | [Message0762](Messages-Unsettled#0x0762-message0762) | both ways | unverified | | yes | [Unsettled](Messages-Unsettled) |
| `0x0763` | [RealmNotices](Messages-Pregame#0x0763-realmnotices) | server to client | fields | | | [Pregame](Messages-Pregame) |
| `0x0765` | [RealmTransferResult](Messages-Pregame#0x0765-realmtransferresult) | server to client | fields | | | [Pregame](Messages-Pregame) |
| `0x0767` | [GuildRecruitmentList](Messages-Guild#0x0767-guildrecruitmentlist) | server to client | fields | | | [Guild](Messages-Guild) |
| `0x0768` | [GuildRecruitmentDemandsChanged](Messages-Guild#0x0768-guildrecruitmentdemandschanged) | server to client | fields | | | [Guild](Messages-Guild) |
| `0x0769` | [GuildRecruitmentDescriptionChanged](Messages-Guild#0x0769-guildrecruitmentdescriptionchanged) | server to client | fields | | | [Guild](Messages-Guild) |
| `0x076A` | [GuildRecruitmentDetails](Messages-Guild#0x076a-guildrecruitmentdetails) | server to client | fields | | | [Guild](Messages-Guild) |
| `0x076B` | [GuildRecruitmentListUpdate](Messages-Guild#0x076b-guildrecruitmentlistupdate) | server to client | fields | | | [Guild](Messages-Guild) |
| `0x076C` | [GuildRecruitmentMinLevelChanged](Messages-Guild#0x076c-guildrecruitmentminlevelchanged) | server to client | fields | | | [Guild](Messages-Guild) |
| `0x076D` | [GuildRecruitmentRecruiters](Messages-Guild#0x076d-guildrecruitmentrecruiters) | server to client | purpose | | | [Guild](Messages-Guild) |
| `0x076E` | [GuildRecruitmentRequestDetails](Messages-Guild#0x076e-guildrecruitmentrequestdetails) | client to server | purpose | | | [Guild](Messages-Guild) |
| `0x076F` | [GuildRecruitmentSubscribe](Messages-Guild#0x076f-guildrecruitmentsubscribe) | client to server | fields | | | [Guild](Messages-Guild) |
| `0x0770` | [CreddRedeem](Messages-AccountInventory#0x0770-creddredeem) | client to server | fields | | | [AccountInventory](Messages-AccountInventory) |
| `0x0775` | [Server0775](Messages-Unsettled#0x0775-server0775) | server to client | unverified | | yes | [Unsettled](Messages-Unsettled) |
| `0x077D` | [MissileRemoved](Messages-Spell#0x077d-missileremoved) | server to client | fields | | | [Spell](Messages-Spell) |
| `0x077E` | [SpellVisualsRemoved](Messages-Spell#0x077e-spellvisualsremoved) | server to client | fields | | | [Spell](Messages-Spell) |
| `0x077F` | [Server077F](Messages-Pet#0x077f-server077f) | server to client | unverified | | | [Pet](Messages-Pet) |
| `0x0784` | [SpellVisualRemoved](Messages-Spell#0x0784-spellvisualremoved) | server to client | fields | | | [Spell](Messages-Spell) |
| `0x0785` | [UnitSpellVisualsRemoved](Messages-Spell#0x0785-unitspellvisualsremoved) | server to client | fields | | | [Spell](Messages-Spell) |
| `0x0786` | [CharacterRename](Messages-Pregame#0x0786-characterrename) | client to server | fields | | | [Pregame](Messages-Pregame) |
| `0x0788` | [HousingRenameCommunity](Messages-Housing#0x0788-housingrenamecommunity) | client to server | purpose | | | [Housing](Messages-Housing) |
| `0x078C` | [Server078C](Messages-Unsettled#0x078c-server078c) | server to client | unverified | | | [Unsettled](Messages-Unsettled) |
| `0x078E` | [Client078E](Messages-GenericUnlock#0x078e-client078e) | client to server | unverified | | | [GenericUnlock](Messages-GenericUnlock) |
| `0x078F` | [DailyLoginRewardsRequest](Messages-AccountInventory#0x078f-dailyloginrewardsrequest) | client to server | fields | | | [AccountInventory](Messages-AccountInventory) |
| `0x0793` | [Client0793](Messages-Fortune#0x0793-client0793) | client to server | unverified | | | [Fortune](Messages-Fortune) |
| `0x0795` | [Client0795](Messages-Unsettled#0x0795-client0795) | client to server | unverified | | yes | [Unsettled](Messages-Unsettled) |
| `0x0799` | [Client0799](Messages-Leaderboard#0x0799-client0799) | client to server | unverified | | | [Leaderboard](Messages-Leaderboard) |
| `0x079A` | [Client079A](Messages-Leaderboard#0x079a-client079a) | client to server | unverified | | | [Leaderboard](Messages-Leaderboard) |
| `0x079E` | [PremiumLockboxKeyRequest](Messages-AccountInventory#0x079e-premiumlockboxkeyrequest) | client to server | fields | | | [AccountInventory](Messages-AccountInventory) |
| `0x07A1` | [RealmRedirect](Messages-Pregame#0x07a1-realmredirect) | server to client | fields | | | [Pregame](Messages-Pregame) |
| `0x07A4` | [RealmListRequest](Messages-Pregame#0x07a4-realmlistrequest) | client to server | fields | | | [Pregame](Messages-Pregame) |
| `0x07A5` | [Client07A5](Messages-Quest#0x07a5-client07a5) | client to server | unverified | | | [Quest](Messages-Quest) |
| `0x07B4` | [Client07B4](Messages-Instance#0x07b4-client07b4) | client to server | unverified | | | [Instance](Messages-Instance) |
| `0x07B6` | [Client07B6](Messages-Unsettled#0x07b6-client07b6) | client to server | unverified | | | [Unsettled](Messages-Unsettled) |
| `0x07C6` | [AccountPendingItemGroupReturn](Messages-AccountInventory#0x07c6-accountpendingitemgroupreturn) | client to server | fields | | | [AccountInventory](Messages-AccountInventory) |
| `0x07C7` | [Server07C7](Messages-Reward#0x07c7-server07c7) | server to client | unverified | | | [Reward](Messages-Reward) |
| `0x07C8` | [Server07C8](Messages-Reward#0x07c8-server07c8) | server to client | unverified | | | [Reward](Messages-Reward) |
| `0x07C9` | [Server07C9](Messages-Reward#0x07c9-server07c9) | server to client | unverified | | | [Reward](Messages-Reward) |
| `0x07CA` | [Server07CA](Messages-Reward#0x07ca-server07ca) | server to client | unverified | | | [Reward](Messages-Reward) |
| `0x07CB` | [Server07CB](Messages-Reward#0x07cb-server07cb) | server to client | unverified | | | [Reward](Messages-Reward) |
| `0x07CC` | [Client07CC](Messages-Reward#0x07cc-client07cc) | client to server | unverified | | | [Reward](Messages-Reward) |
| `0x07CD` | [Server07CD](Messages-Reward#0x07cd-server07cd) | server to client | unverified | | | [Reward](Messages-Reward) |
| `0x07CE` | [Client07CE](Messages-Reward#0x07ce-client07ce) | client to server | unverified | | | [Reward](Messages-Reward) |
| `0x07CF` | [Client07CF](Messages-Reward#0x07cf-client07cf) | client to server | unverified | | | [Reward](Messages-Reward) |
| `0x07D0` | [Server07D0](Messages-Reward#0x07d0-server07d0) | server to client | unverified | | | [Reward](Messages-Reward) |
| `0x07D3` | [Server07D3](Messages-Reward#0x07d3-server07d3) | server to client | unverified | | | [Reward](Messages-Reward) |
| `0x07D5` | [Server07D5](Messages-Reward#0x07d5-server07d5) | server to client | unverified | | | [Reward](Messages-Reward) |
| `0x07DB` | [Server07DB](Messages-Unsettled#0x07db-server07db) | server to client | unverified | | yes | [Unsettled](Messages-Unsettled) |
| `0x07DC` | [ItemAuctionSearch](Messages-Marketplace#0x07dc-itemauctionsearch) | client to server | purpose | | | [Marketplace](Messages-Marketplace) |
| `0x07DD` | [CharacterSelect](Messages-Pregame#0x07dd-characterselect) | client to server | fields | | | [Pregame](Messages-Pregame) |
| `0x07DF` | [RealmChoice](Messages-Pregame#0x07df-realmchoice) | client to server | fields | | | [Pregame](Messages-Pregame) |
| `0x07E0` | [CharacterListRequest](Messages-Pregame#0x07e0-characterlistrequest) | client to server | fields | | | [Pregame](Messages-Pregame) |
| `0x07E3` | [Message07E3](Messages-Unsettled#0x07e3-message07e3) | both ways | unverified | | yes | [Unsettled](Messages-Unsettled) |
| `0x07E4` | [DestinationMarkerCleared](Messages-Map#0x07e4-destinationmarkercleared) | server to client | fields | | | [Map](Messages-Map) |
| `0x07E5` | [Server07E5](Messages-Map#0x07e5-server07e5) | server to client | unverified | | | [Map](Messages-Map) |
| `0x07EA` | [UnitInteract](Messages-Entity#0x07ea-unitinteract) | client to server | fields | | | [Entity](Messages-Entity) |
| `0x07ED` | [Client07ED](Messages-Pet#0x07ed-client07ed) | client to server | unverified | | | [Pet](Messages-Pet) |
| `0x07F2` | [Server07F2](Messages-Loot#0x07f2-server07f2) | server to client | unverified | | | [Loot](Messages-Loot) |
| `0x07F4` | [SpellGo](Messages-Spell#0x07f4-spellgo) | server to client | purpose | | | [Spell](Messages-Spell) |
| `0x07F5` | [SpellEffectExecute](Messages-Spell#0x07f5-spelleffectexecute) | server to client | fields | | | [Spell](Messages-Spell) |
| `0x07F6` | [SpellReflect](Messages-Spell#0x07f6-spellreflect) | server to client | purpose | | | [Spell](Messages-Spell) |
| `0x07F7` | [Server07F7](Messages-Spell#0x07f7-server07f7) | server to client | unverified | yes | | [Spell](Messages-Spell) |
| `0x07F8` | [SpellEffectResults](Messages-Spell#0x07f8-spelleffectresults) | server to client | purpose | | | [Spell](Messages-Spell) |
| `0x07F9` | [Server07F9](Messages-Crafting#0x07f9-server07f9) | server to client | unverified | | | [Crafting](Messages-Crafting) |
| `0x07FA` | [Server07FA](Messages-Crafting#0x07fa-server07fa) | server to client | unverified | | | [Crafting](Messages-Crafting) |
| `0x07FB` | [SpellTargetResults](Messages-Spell#0x07fb-spelltargetresults) | server to client | purpose | | | [Spell](Messages-Spell) |
| `0x07FC` | [SpellCastResult](Messages-Spell#0x07fc-spellcastresult) | server to client | fields | | | [Spell](Messages-Spell) |
| `0x07FD` | [SpellConfirmCast](Messages-Spell#0x07fd-spellconfirmcast) | server to client | purpose | | | [Spell](Messages-Spell) |
| `0x07FE` | [SpellFinish](Messages-Spell#0x07fe-spellfinish) | server to client | fields | | | [Spell](Messages-Spell) |
| `0x07FF` | [SpellStart](Messages-Spell#0x07ff-spellstart) | server to client | purpose | | | [Spell](Messages-Spell) |
| `0x0801` | [SpellCastStop](Messages-Spell#0x0801-spellcaststop) | client to server | purpose | | | [Spell](Messages-Spell) |
| `0x0802` | [SpellCancel](Messages-Spell#0x0802-spellcancel) | client to server | fields | | | [Spell](Messages-Spell) |
| `0x0804` | [SpellCooldownStart](Messages-Spell#0x0804-spellcooldownstart) | server to client | purpose | | | [Spell](Messages-Spell) |
| `0x0805` | [SpellClientSideInteraction](Messages-Spell#0x0805-spellclientsideinteraction) | client to server | purpose | | | [Spell](Messages-Spell) |
| `0x080E` | [CooldownsDisabled](Messages-Spell#0x080e-cooldownsdisabled) | server to client | fields | | | [Spell](Messages-Spell) |
| `0x080F` | [SpellTargetsAdded](Messages-Spell#0x080f-spelltargetsadded) | server to client | purpose | | | [Spell](Messages-Spell) |
| `0x0810` | [SpellTargetsUpdated](Messages-Spell#0x0810-spelltargetsupdated) | server to client | purpose | | | [Spell](Messages-Spell) |
| `0x0811` | [SpellTargetsRemoved](Messages-Spell#0x0811-spelltargetsremoved) | server to client | fields | | | [Spell](Messages-Spell) |
| `0x0812` | [SpellEffectDurationChanged](Messages-Spell#0x0812-spelleffectdurationchanged) | server to client | purpose | | | [Spell](Messages-Spell) |
| `0x0813` | [SpellTargetStackRemoved](Messages-Spell#0x0813-spelltargetstackremoved) | server to client | fields | | | [Spell](Messages-Spell) |
| `0x0814` | [SpellThresholdClear](Messages-Spell#0x0814-spellthresholdclear) | server to client | purpose | | | [Spell](Messages-Spell) |
| `0x0815` | [SpellThresholdCancel](Messages-Spell#0x0815-spellthresholdcancel) | server to client | fields | | | [Spell](Messages-Spell) |
| `0x0816` | [SpellThresholdStart](Messages-Spell#0x0816-spellthresholdstart) | server to client | purpose | | | [Spell](Messages-Spell) |
| `0x0817` | [SpellThresholdUpdate](Messages-Spell#0x0817-spellthresholdupdate) | server to client | fields | | | [Spell](Messages-Spell) |
| `0x0818` | [Server0818](Messages-Spell#0x0818-server0818) | server to client | unverified | | | [Spell](Messages-Spell) |
| `0x0819` | [SpellAuraCanceled](Messages-Spell#0x0819-spellauracanceled) | server to client | fields | | | [Spell](Messages-Spell) |
| `0x081A` | [Message081A](Messages-Unsettled#0x081a-message081a) | both ways | unverified | | | [Unsettled](Messages-Unsettled) |
| `0x081B` | [Message081B](Messages-Unsettled#0x081b-message081b) | both ways | unverified | | | [Unsettled](Messages-Unsettled) |
| `0x081C` | [Message081C](Messages-Unsettled#0x081c-message081c) | both ways | unverified | | | [Unsettled](Messages-Unsettled) |
| `0x081D` | [Message081D](Messages-Unsettled#0x081d-message081d) | both ways | unverified | | | [Unsettled](Messages-Unsettled) |
| `0x0823` | [Client0823](Messages-Achievement#0x0823-client0823) | client to server | unverified | | | [Achievement](Messages-Achievement) |
| `0x0825` | [Client0825](Messages-Unsettled#0x0825-client0825) | client to server | unverified | | | [Unsettled](Messages-Unsettled) |
| `0x0828` | [Client0828](Messages-Store#0x0828-client0828) | client to server | unverified | | | [Store](Messages-Store) |
| `0x082A` | [Client082A](Messages-Store#0x082a-client082a) | client to server | unverified | | | [Store](Messages-Store) |
| `0x082C` | [Client082C](Messages-Unsettled#0x082c-client082c) | client to server | unverified | | | [Unsettled](Messages-Unsettled) |
| `0x082D` | [Client082D](Messages-Store#0x082d-client082d) | client to server | unverified | | | [Store](Messages-Store) |
| `0x082E` | [Client082E](Messages-Unsettled#0x082e-client082e) | client to server | unverified | | | [Unsettled](Messages-Unsettled) |
| `0x082F` | [Client082F](Messages-Pet#0x082f-client082f) | client to server | unverified | | | [Pet](Messages-Pet) |
| `0x0830` | [Client0830](Messages-Support#0x0830-client0830) | client to server | unverified | | | [Support](Messages-Support) |
| `0x0831` | [Client0831](Messages-Support#0x0831-client0831) | client to server | unverified | | | [Support](Messages-Support) |
| `0x0832` | [Server0832](Messages-Spell#0x0832-server0832) | server to client | unverified | yes | | [Spell](Messages-Spell) |
| `0x0833` | [Client0833](Messages-Support#0x0833-client0833) | client to server | unverified | | | [Support](Messages-Support) |
| `0x0839` | [AccountItemTake](Messages-AccountInventory#0x0839-accountitemtake) | client to server | fields | | | [AccountInventory](Messages-AccountInventory) |
| `0x083A` | [Server083A](Messages-Unsettled#0x083a-server083a) | server to client | unverified | | | [Unsettled](Messages-Unsettled) |
| `0x083C` | [Server083C](Messages-Crafting#0x083c-server083c) | server to client | unverified | | | [Crafting](Messages-Crafting) |
| `0x0845` | [Server0845](Messages-Info#0x0845-server0845) | server to client | unverified | | | [Info](Messages-Info) |
| `0x0846` | [Server0846](Messages-Unsettled#0x0846-server0846) | server to client | unverified | | yes | [Unsettled](Messages-Unsettled) |
| `0x0848` | [Server0848](Messages-Map#0x0848-server0848) | server to client | unverified | | | [Map](Messages-Map) |
| `0x0849` | [Server0849](Messages-Map#0x0849-server0849) | server to client | unverified | | | [Map](Messages-Map) |
| `0x084A` | [Client084A](Messages-Crafting#0x084a-client084a) | client to server | unverified | | | [Crafting](Messages-Crafting) |
| `0x084B` | [Server084B](Messages-Crafting#0x084b-server084b) | server to client | unverified | | yes | [Crafting](Messages-Crafting) |
| `0x084C` | [Server084C](Messages-Crafting#0x084c-server084c) | server to client | unverified | | | [Crafting](Messages-Crafting) |
| `0x084D` | [Client084D](Messages-Crafting#0x084d-client084d) | client to server | unverified | | | [Crafting](Messages-Crafting) |
| `0x084E` | [Client084E](Messages-Crafting#0x084e-client084e) | client to server | unverified | | | [Crafting](Messages-Crafting) |
| `0x084F` | [Client084F](Messages-Crafting#0x084f-client084f) | client to server | unverified | | | [Crafting](Messages-Crafting) |
| `0x0850` | [Client0850](Messages-Crafting#0x0850-client0850) | client to server | unverified | | | [Crafting](Messages-Crafting) |
| `0x0851` | [Client0851](Messages-Crafting#0x0851-client0851) | client to server | unverified | | | [Crafting](Messages-Crafting) |
| `0x0852` | [Client0852](Messages-Crafting#0x0852-client0852) | client to server | unverified | | | [Crafting](Messages-Crafting) |
| `0x0853` | [Server0853](Messages-Crafting#0x0853-server0853) | server to client | unverified | | | [Crafting](Messages-Crafting) |
| `0x0854` | [Server0854](Messages-Crafting#0x0854-server0854) | server to client | unverified | | | [Crafting](Messages-Crafting) |
| `0x0855` | [Server0855](Messages-Crafting#0x0855-server0855) | server to client | unverified | | yes | [Crafting](Messages-Crafting) |
| `0x0856` | [Server0856](Messages-Crafting#0x0856-server0856) | server to client | unverified | | | [Crafting](Messages-Crafting) |
| `0x0857` | [Client0857](Messages-Crafting#0x0857-client0857) | client to server | unverified | | | [Crafting](Messages-Crafting) |
| `0x0858` | [Client0858](Messages-Crafting#0x0858-client0858) | client to server | unverified | | | [Crafting](Messages-Crafting) |
| `0x0859` | [Client0859](Messages-Crafting#0x0859-client0859) | client to server | unverified | | | [Crafting](Messages-Crafting) |
| `0x085A` | [Client085A](Messages-Crafting#0x085a-client085a) | client to server | unverified | | | [Crafting](Messages-Crafting) |
| `0x085B` | [Client085B](Messages-Crafting#0x085b-client085b) | client to server | unverified | | | [Crafting](Messages-Crafting) |
| `0x085C` | [Client085C](Messages-Crafting#0x085c-client085c) | client to server | unverified | | | [Crafting](Messages-Crafting) |
| `0x085D` | [Server085D](Messages-Crafting#0x085d-server085d) | server to client | unverified | | | [Crafting](Messages-Crafting) |
| `0x085E` | [Server085E](Messages-Crafting#0x085e-server085e) | server to client | unverified | | | [Crafting](Messages-Crafting) |
| `0x085F` | [Server085F](Messages-Crafting#0x085f-server085f) | server to client | unverified | | | [Crafting](Messages-Crafting) |
| `0x0860` | [Server0860](Messages-Crafting#0x0860-server0860) | server to client | unverified | | | [Crafting](Messages-Crafting) |
| `0x0861` | [Server0861](Messages-Crafting#0x0861-server0861) | server to client | unverified | | | [Crafting](Messages-Crafting) |
| `0x0862` | [TransferDestinationList](Messages-Pregame#0x0862-transferdestinationlist) | both ways | fields | | | [Pregame](Messages-Pregame) |
| `0x0865` | [Client0865](Messages-Unsettled#0x0865-client0865) | client to server | unverified | | yes | [Unsettled](Messages-Unsettled) |
| `0x086F` | [VehiclePassengerAdded](Messages-Entity#0x086f-vehiclepassengeradded) | server to client | purpose | | | [Entity](Messages-Entity) |
| `0x0876` | [Server0876](Messages-Spell#0x0876-server0876) | server to client | unverified | yes | | [Spell](Messages-Spell) |
| `0x0879` | [Server0879](Messages-Unsettled#0x0879-server0879) | server to client | unverified | | | [Unsettled](Messages-Unsettled) |
| `0x087F` | [CCStateApplied](Messages-Spell#0x087f-ccstateapplied) | server to client | fields | | | [Spell](Messages-Spell) |
| `0x0880` | [CCStateRemoved](Messages-Spell#0x0880-ccstateremoved) | server to client | purpose | | | [Spell](Messages-Spell) |
| `0x0881` | [TetherUnitChanged](Messages-Entity#0x0881-tetherunitchanged) | server to client | fields | yes | | [Entity](Messages-Entity) |
| `0x0885` | [Server0885](Messages-Reputation#0x0885-server0885) | server to client | unverified | | | [Reputation](Messages-Reputation) |
| `0x0889` | [Server0889](Messages-Unsettled#0x0889-server0889) | server to client | unverified | | | [Unsettled](Messages-Unsettled) |
| `0x088A` | [UnitMiniMapMarkerChanged](Messages-Entity#0x088a-unitminimapmarkerchanged) | server to client | fields | | | [Entity](Messages-Entity) |
| `0x088C` | [Server088C](Messages-Group#0x088c-server088c) | server to client | unverified | | | [Group](Messages-Group) |
| `0x0892` | [Server0892](Messages-Unsettled#0x0892-server0892) | server to client | unverified | | | [Unsettled](Messages-Unsettled) |
| `0x0893` | [Server0893](Messages-Pvp#0x0893-server0893) | server to client | unverified | | | [Pvp](Messages-Pvp) |
| `0x0894` | [Server0894](Messages-Pvp#0x0894-server0894) | server to client | unverified | | | [Pvp](Messages-Pvp) |
| `0x0895` | [Server0895](Messages-Pvp#0x0895-server0895) | server to client | unverified | | | [Pvp](Messages-Pvp) |
| `0x0896` | [Server0896](Messages-Pvp#0x0896-server0896) | server to client | unverified | | | [Pvp](Messages-Pvp) |
| `0x0897` | [UnitEvaded](Messages-Spell#0x0897-unitevaded) | server to client | fields | | | [Spell](Messages-Spell) |
| `0x089A` | [Server089A](Messages-Inventory#0x089a-server089a) | server to client | unverified | | | [Inventory](Messages-Inventory) |
| `0x089B` | [UnitVehicleChanged](Messages-Entity#0x089b-unitvehiclechanged) | server to client | purpose | | | [Entity](Messages-Entity) |
| `0x089F` | [Server089F](Messages-Loot#0x089f-server089f) | server to client | unverified | | | [Loot](Messages-Loot) |
| `0x08A0` | [Server08A0](Messages-Unsettled#0x08a0-server08a0) | server to client | unverified | | yes | [Unsettled](Messages-Unsettled) |
| `0x08A1` | [Server08A1](Messages-Loot#0x08a1-server08a1) | server to client | unverified | | | [Loot](Messages-Loot) |
| `0x08A2` | [Server08A2](Messages-Loot#0x08a2-server08a2) | server to client | unverified | | | [Loot](Messages-Loot) |
| `0x08A3` | [Server08A3](Messages-Loot#0x08a3-server08a3) | server to client | unverified | | | [Loot](Messages-Loot) |
| `0x08A4` | [Server08A4](Messages-Unsettled#0x08a4-server08a4) | server to client | unverified | | yes | [Unsettled](Messages-Unsettled) |
| `0x08A5` | [LootTaken](Messages-Entity#0x08a5-loottaken) | server to client | purpose | | | [Entity](Messages-Entity) |
| `0x08A6` | [Server08A6](Messages-Loot#0x08a6-server08a6) | server to client | unverified | | | [Loot](Messages-Loot) |
| `0x08A8` | [UnitCreatureChanged](Messages-Entity#0x08a8-unitcreaturechanged) | server to client | purpose | | | [Entity](Messages-Entity) |
| `0x08AC` | [Server08AC](Messages-Unsettled#0x08ac-server08ac) | server to client | unverified | | | [Unsettled](Messages-Unsettled) |
| `0x08B2` | [ScientistCreatureInfoAdded](Messages-PlayerPath#0x08b2-scientistcreatureinfoadded) | server to client | fields | | | [PlayerPath](Messages-PlayerPath) |
| `0x08B3` | [UnitScanRewardsChanged](Messages-PlayerPath#0x08b3-unitscanrewardschanged) | server to client | fields | | | [PlayerPath](Messages-PlayerPath) |
| `0x08B4` | [ScientistSpecimenSurveyAdded](Messages-PlayerPath#0x08b4-scientistspecimensurveyadded) | server to client | purpose | | | [PlayerPath](Messages-PlayerPath) |
| `0x08B5` | [ScientistFieldStudyAdded](Messages-PlayerPath#0x08b5-scientistfieldstudyadded) | server to client | fields | | | [PlayerPath](Messages-PlayerPath) |
| `0x08B6` | [UnitSettlerImprovement](Messages-PlayerPath#0x08b6-unitsettlerimprovement) | server to client | purpose | | | [PlayerPath](Messages-PlayerPath) |
| `0x08B7` | [SettlerHubUpdated](Messages-PlayerPath#0x08b7-settlerhubupdated) | server to client | purpose | | | [PlayerPath](Messages-PlayerPath) |
| `0x08B8` | [UnitPathTypeChanged](Messages-Entity#0x08b8-unitpathtypechanged) | server to client | fields | | | [Entity](Messages-Entity) |
| `0x08BB` | [Server08BB](Messages-PublicEvent#0x08bb-server08bb) | server to client | unverified | | | [PublicEvent](Messages-PublicEvent) |
| `0x08BC` | [Server08BC](Messages-PublicEvent#0x08bc-server08bc) | server to client | unverified | | | [PublicEvent](Messages-PublicEvent) |
| `0x08BD` | [Server08BD](Messages-Pvp#0x08bd-server08bd) | server to client | unverified | | | [Pvp](Messages-Pvp) |
| `0x08C7` | [VehiclePassengerRemoved](Messages-Entity#0x08c7-vehiclepassengerremoved) | server to client | fields | | | [Entity](Messages-Entity) |
| `0x08CC` | [UnitNameChanged](Messages-Entity#0x08cc-unitnamechanged) | server to client | fields | | | [Entity](Messages-Entity) |
| `0x08CF` | [Server08CF](Messages-Entity#0x08cf-server08cf) | server to client | unverified | yes | | [Entity](Messages-Entity) |
| `0x08D3` | [Server08D3](Messages-Unsettled#0x08d3-server08d3) | server to client | unverified | | | [Unsettled](Messages-Unsettled) |
| `0x08D7` | [Server08D7](Messages-Reputation#0x08d7-server08d7) | server to client | unverified | | | [Reputation](Messages-Reputation) |
| `0x08F4` | [Server08F4](Messages-Spell#0x08f4-server08f4) | server to client | unverified | yes | | [Spell](Messages-Spell) |
| `0x08F5` | [Server08F5](Messages-Unsettled#0x08f5-server08f5) | server to client | unverified | | | [Unsettled](Messages-Unsettled) |
| `0x08F6` | [Server08F6](Messages-Unsettled#0x08f6-server08f6) | server to client | unverified | | | [Unsettled](Messages-Unsettled) |
| `0x0902` | [Server0902](Messages-Unsettled#0x0902-server0902) | server to client | unverified | | | [Unsettled](Messages-Unsettled) |
| `0x0905` | [UnitVisualsChanged](Messages-Entity#0x0905-unitvisualschanged) | server to client | purpose | | | [Entity](Messages-Entity) |
| `0x0908` | [UnitTargetChanged](Messages-Entity#0x0908-unittargetchanged) | server to client | purpose | | | [Entity](Messages-Entity) |
| `0x0909` | [ThreatListChanged](Messages-Spell#0x0909-threatlistchanged) | server to client | fields | | | [Spell](Messages-Spell) |
| `0x090A` | [Server090A](Messages-Entity#0x090a-server090a) | server to client | unverified | yes | | [Entity](Messages-Entity) |
| `0x090B` | [Server090B](Messages-Inventory#0x090b-server090b) | server to client | unverified | | | [Inventory](Messages-Inventory) |
| `0x090F` | [Client090F](Messages-Costume#0x090f-client090f) | client to server | unverified | | | [Costume](Messages-Costume) |
| `0x0914` | [SpellCharges](Messages-Spell#0x0914-spellcharges) | server to client | purpose | | | [Spell](Messages-Spell) |
| `0x0918` | [CharacterEntitlementChanged](Messages-AccountInventory#0x0918-characterentitlementchanged) | server to client | fields | | | [AccountInventory](Messages-AccountInventory) |
| `0x0919` | [PlayerValueChanged](Messages-Spell#0x0919-playervaluechanged) | server to client | purpose | | | [Spell](Messages-Spell) |
| `0x091B` | [CooldownList](Messages-Spell#0x091b-cooldownlist) | server to client | purpose | | | [Spell](Messages-Spell) |
| `0x0928` | [Message0928](Messages-Unsettled#0x0928-message0928) | both ways | unverified | | yes | [Unsettled](Messages-Unsettled) |
| `0x092C` | [Server092C](Messages-Reward#0x092c-server092c) | server to client | unverified | | | [Reward](Messages-Reward) |
| `0x092F` | [PlayerHealthChanged](Messages-Spell#0x092f-playerhealthchanged) | server to client | purpose | | | [Spell](Messages-Spell) |
| `0x0931` | [Server0931](Messages-Entity#0x0931-server0931) | server to client | unverified | yes | | [Entity](Messages-Entity) |
| `0x0932` | [Server0932](Messages-Unsettled#0x0932-server0932) | server to client | unverified | | | [Unsettled](Messages-Unsettled) |
| `0x0933` | [UnitItemVisualsChanged](Messages-Entity#0x0933-unititemvisualschanged) | server to client | fields | | | [Entity](Messages-Entity) |
| `0x0934` | [UnitFactionChanged](Messages-Entity#0x0934-unitfactionchanged) | server to client | fields | | | [Entity](Messages-Entity) |
| `0x0935` | [UnitFloatStat](Messages-Entity#0x0935-unitfloatstat) | server to client | fields | | | [Entity](Messages-Entity) |
| `0x0936` | [UnitGroupChanged](Messages-Group#0x0936-unitgroupchanged) | server to client | fields | | | [Group](Messages-Group) |
| `0x0937` | [UnitHealthChanged](Messages-Spell#0x0937-unithealthchanged) | server to client | fields | | | [Spell](Messages-Spell) |
| `0x0938` | [UnitIntegerStat](Messages-Entity#0x0938-unitintegerstat) | server to client | fields | | | [Entity](Messages-Entity) |
| `0x0939` | [UnitNameTitleChanged](Messages-Entity#0x0939-unitnametitlechanged) | server to client | fields | | | [Entity](Messages-Entity) |
| `0x093A` | [UnitPropertiesChanged](Messages-Entity#0x093a-unitpropertieschanged) | server to client | fields | | | [Entity](Messages-Entity) |
| `0x093B` | [Server093B](Messages-Entity#0x093b-server093b) | server to client | unverified | yes | | [Entity](Messages-Entity) |
| `0x093C` | [UnitStandStateChanged](Messages-Entity#0x093c-unitstandstatechanged) | server to client | fields | | | [Entity](Messages-Entity) |
| `0x093D` | [UnitVitalMaxChanged](Messages-Entity#0x093d-unitvitalmaxchanged) | server to client | purpose | | | [Entity](Messages-Entity) |
| `0x093E` | [Server093E](Messages-Unsettled#0x093e-server093e) | server to client | unverified | | | [Unsettled](Messages-Unsettled) |
| `0x093F` | [UnitHealthCeilingChanged](Messages-Spell#0x093f-unithealthceilingchanged) | server to client | fields | | | [Spell](Messages-Spell) |
| `0x0940` | [UnitHealthFloorChanged](Messages-Spell#0x0940-unithealthfloorchanged) | server to client | fields | | | [Spell](Messages-Spell) |
| `0x0942` | [Client0942](Messages-Unsettled#0x0942-client0942) | client to server | unverified | | yes | [Unsettled](Messages-Unsettled) |
| `0x0943` | [Client0943](Messages-Inventory#0x0943-client0943) | client to server | unverified | | | [Inventory](Messages-Inventory) |
| `0x094F` | [GuildBossTokenCast](Messages-Spell#0x094f-guildbosstokencast) | client to server | purpose | | | [Spell](Messages-Spell) |
| `0x0951` | [WarPartyBossTokens](Messages-Guild#0x0951-warpartybosstokens) | server to client | fields | | | [Guild](Messages-Guild) |
| `0x0954` | [WarPartyMatchResults](Messages-Guild#0x0954-warpartymatchresults) | server to client | fields | | | [Guild](Messages-Guild) |
| `0x0956` | [GuildListBossTokens](Messages-Guild#0x0956-guildlistbosstokens) | client to server | fields | | | [Guild](Messages-Guild) |
| `0x0958` | [Server0958](Messages-Housing#0x0958-server0958) | server to client | unverified | | | [Housing](Messages-Housing) |
| `0x0959` | [Client0959](Messages-Who#0x0959-client0959) | client to server | unverified | | | [Who](Messages-Who) |
| `0x095A` | [Server095A](Messages-Who#0x095a-server095a) | server to client | unverified | | | [Who](Messages-Who) |
| `0x0965` | [Server0965](Messages-Map#0x0965-server0965) | server to client | unverified | | | [Map](Messages-Map) |
| `0x0966` | [AccountCurrencies](Messages-AccountInventory#0x0966-accountcurrencies) | server to client | fields | | | [AccountInventory](Messages-AccountInventory) |
| `0x0967` | [Server0967](Messages-Loot#0x0967-server0967) | server to client | unverified | | | [Loot](Messages-Loot) |
| `0x0968` | [AccountEntitlements](Messages-AccountInventory#0x0968-accountentitlements) | server to client | fields | | | [AccountInventory](Messages-AccountInventory) |
| `0x0969` | [AccountItemCooldowns](Messages-AccountInventory#0x0969-accountitemcooldowns) | server to client | fields | | | [AccountInventory](Messages-AccountInventory) |
| `0x096A` | [AccountItemInProgressAdd](Messages-AccountInventory#0x096a-accountiteminprogressadd) | server to client | fields | | | [AccountInventory](Messages-AccountInventory) |
| `0x096B` | [AccountItemsInProgress](Messages-AccountInventory#0x096b-accountitemsinprogress) | server to client | fields | | | [AccountInventory](Messages-AccountInventory) |
| `0x096C` | [AccountItemInProgressRemove](Messages-AccountInventory#0x096c-accountiteminprogressremove) | server to client | fields | | | [AccountInventory](Messages-AccountInventory) |
| `0x096D` | [AccountItems](Messages-AccountInventory#0x096d-accountitems) | server to client | fields | | | [AccountInventory](Messages-AccountInventory) |
| `0x096E` | [DailyLoginStatus](Messages-AccountInventory#0x096e-dailyloginstatus) | server to client | purpose | | | [AccountInventory](Messages-AccountInventory) |
| `0x096F` | [OmnibitsBonusEarned](Messages-AccountInventory#0x096f-omnibitsbonusearned) | server to client | fields | | | [AccountInventory](Messages-AccountInventory) |
| `0x0970` | [AccountOperationResponse](Messages-AccountInventory#0x0970-accountoperationresponse) | server to client | fields | | | [AccountInventory](Messages-AccountInventory) |
| `0x0971` | [AccountPrivilegeRestrictionChanged](Messages-AccountInventory#0x0971-accountprivilegerestrictionchanged) | server to client | fields | | | [AccountInventory](Messages-AccountInventory) |
| `0x0972` | [Server0972](Messages-Support#0x0972-server0972) | server to client | unverified | | | [Support](Messages-Support) |
| `0x0973` | [AccountEntitlementChanged](Messages-AccountInventory#0x0973-accountentitlementchanged) | server to client | fields | | | [AccountInventory](Messages-AccountInventory) |
| `0x0974` | [AccountItemCooldownChanged](Messages-AccountInventory#0x0974-accountitemcooldownchanged) | server to client | fields | | | [AccountInventory](Messages-AccountInventory) |
| `0x0975` | [AccountItemAdd](Messages-AccountInventory#0x0975-accountitemadd) | server to client | fields | | | [AccountInventory](Messages-AccountInventory) |
| `0x0976` | [AccountPendingItemAdd](Messages-AccountInventory#0x0976-accountpendingitemadd) | server to client | purpose | | | [AccountInventory](Messages-AccountInventory) |
| `0x0977` | [AccountPendingItemsClear](Messages-AccountInventory#0x0977-accountpendingitemsclear) | server to client | fields | | | [AccountInventory](Messages-AccountInventory) |
| `0x0978` | [CreddOperationHistory](Messages-Marketplace#0x0978-creddoperationhistory) | server to client | purpose | | | [Marketplace](Messages-Marketplace) |
| `0x0979` | [AccountPendingItems](Messages-AccountInventory#0x0979-accountpendingitems) | server to client | purpose | | | [AccountInventory](Messages-AccountInventory) |
| `0x097A` | [Server097A](Messages-Unsettled#0x097a-server097a) | server to client | unverified | | | [Unsettled](Messages-Unsettled) |
| `0x097B` | [CreddRedeemResult](Messages-Marketplace#0x097b-creddredeemresult) | server to client | fields | | | [Marketplace](Messages-Marketplace) |
| `0x097C` | [AccountItemRemove](Messages-AccountInventory#0x097c-accountitemremove) | server to client | fields | | | [AccountInventory](Messages-AccountInventory) |
| `0x097D` | [AccountPendingItemGroupRemove](Messages-AccountInventory#0x097d-accountpendingitemgroupremove) | server to client | fields | | | [AccountInventory](Messages-AccountInventory) |
| `0x097E` | [AccountPendingItemRemove](Messages-AccountInventory#0x097e-accountpendingitemremove) | server to client | fields | | | [AccountInventory](Messages-AccountInventory) |
| `0x097F` | [AccountPremiumTier](Messages-AccountInventory#0x097f-accountpremiumtier) | server to client | fields | | | [AccountInventory](Messages-AccountInventory) |
| `0x0980` | [Server0980](Messages-Inventory#0x0980-server0980) | server to client | unverified | | | [Inventory](Messages-Inventory) |
| `0x0981` | [Server0981](Messages-GenericUnlock#0x0981-server0981) | server to client | unverified | | | [GenericUnlock](Messages-GenericUnlock) |
| `0x0982` | [Server0982](Messages-GenericUnlock#0x0982-server0982) | server to client | unverified | | | [GenericUnlock](Messages-GenericUnlock) |
| `0x0983` | [Server0983](Messages-GenericUnlock#0x0983-server0983) | server to client | unverified | | | [GenericUnlock](Messages-GenericUnlock) |
| `0x0984` | [Server0984](Messages-GenericUnlock#0x0984-server0984) | server to client | unverified | | | [GenericUnlock](Messages-GenericUnlock) |
| `0x0985` | [Server0985](Messages-Spell#0x0985-server0985) | server to client | unverified | | | [Spell](Messages-Spell) |
| `0x0986` | [Server0986](Messages-Unsettled#0x0986-server0986) | server to client | unverified | | yes | [Unsettled](Messages-Unsettled) |
| `0x0987` | [Server0987](Messages-Store#0x0987-server0987) | server to client | unverified | | | [Store](Messages-Store) |
| `0x0988` | [Server0988](Messages-Store#0x0988-server0988) | server to client | unverified | | | [Store](Messages-Store) |
| `0x0989` | [Server0989](Messages-Store#0x0989-server0989) | server to client | unverified | | | [Store](Messages-Store) |
| `0x098A` | [Server098A](Messages-Store#0x098a-server098a) | server to client | unverified | | | [Store](Messages-Store) |
| `0x098B` | [Server098B](Messages-Store#0x098b-server098b) | server to client | unverified | | | [Store](Messages-Store) |
| `0x098C` | [Server098C](Messages-Store#0x098c-server098c) | server to client | unverified | | | [Store](Messages-Store) |
| `0x098D` | [Server098D](Messages-Store#0x098d-server098d) | server to client | unverified | | | [Store](Messages-Store) |
| `0x098E` | [Server098E](Messages-Store#0x098e-server098e) | server to client | unverified | | | [Store](Messages-Store) |
| `0x098F` | [Server098F](Messages-Unsettled#0x098f-server098f) | server to client | unverified | | yes | [Unsettled](Messages-Unsettled) |
| `0x0990` | [Server0990](Messages-Store#0x0990-server0990) | server to client | unverified | | | [Store](Messages-Store) |
| `0x0991` | [Server0991](Messages-Store#0x0991-server0991) | server to client | unverified | | | [Store](Messages-Store) |

**Layout confirmed**: the client takes the message's layout as declared, every member's width and order, whatever rung its meaning has reached.

**Dormant**: the 16042 client never acts on the message. It never sends the message and does nothing with it when it arrives, so the server never sends or handles it either.

## Areas

| Area | Messages | At fields or above |
|---|---|---|
| [Abilities](Messages-Abilities) | 21 | 0 |
| [AccountInventory](Messages-AccountInventory) | 32 | 29 |
| [Achievement](Messages-Achievement) | 3 | 0 |
| [Challenges](Messages-Challenges) | 5 | 0 |
| [Chat](Messages-Chat) | 27 | 18 |
| [Cinematic](Messages-Cinematic) | 41 | 19 |
| [Connection](Messages-Connection) | 6 | 1 |
| [Contract](Messages-Contract) | 2 | 0 |
| [Costume](Messages-Costume) | 12 | 0 |
| [Crafting](Messages-Crafting) | 29 | 0 |
| [Entity](Messages-Entity) | 43 | 24 |
| [Fortune](Messages-Fortune) | 8 | 0 |
| [Friendship](Messages-Friendship) | 47 | 40 |
| [GalacticArchive](Messages-GalacticArchive) | 5 | 0 |
| [GenericUnlock](Messages-GenericUnlock) | 10 | 0 |
| [Group](Messages-Group) | 45 | 33 |
| [Guild](Messages-Guild) | 59 | 49 |
| [Hazard](Messages-Hazard) | 4 | 0 |
| [Housing](Messages-Housing) | 47 | 15 |
| [ICComm](Messages-ICComm) | 9 | 0 |
| [Info](Messages-Info) | 9 | 0 |
| [Instance](Messages-Instance) | 12 | 0 |
| [Inventory](Messages-Inventory) | 27 | 12 |
| [Leaderboard](Messages-Leaderboard) | 4 | 0 |
| [Loot](Messages-Loot) | 15 | 0 |
| [Mail](Messages-Mail) | 14 | 10 |
| [Map](Messages-Map) | 17 | 1 |
| [Marketplace](Messages-Marketplace) | 32 | 11 |
| [MatchingGame](Messages-MatchingGame) | 48 | 43 |
| [Movement](Messages-Movement) | 12 | 6 |
| [Option](Messages-Option) | 7 | 0 |
| [Pet](Messages-Pet) | 12 | 0 |
| [PlayerPath](Messages-PlayerPath) | 59 | 44 |
| [Pregame](Messages-Pregame) | 43 | 41 |
| [Progression](Messages-Progression) | 2 | 0 |
| [PublicEvent](Messages-PublicEvent) | 27 | 0 |
| [Pvp](Messages-Pvp) | 24 | 0 |
| [Quest](Messages-Quest) | 16 | 8 |
| [Reputation](Messages-Reputation) | 4 | 0 |
| [Reward](Messages-Reward) | 13 | 0 |
| [Spell](Messages-Spell) | 79 | 36 |
| [Store](Messages-Store) | 13 | 0 |
| [Story](Messages-Story) | 10 | 0 |
| [Support](Messages-Support) | 8 | 0 |
| [Trade](Messages-Trade) | 14 | 0 |
| [Unsettled](Messages-Unsettled) | 126 | 0 |
| [Utility](Messages-Utility) | 5 | 0 |
| [Who](Messages-Who) | 2 | 0 |
| [WorldEntry](Messages-WorldEntry) | 10 | 5 |

## Where the code lives

| Piece | Path |
|---|---|
| Network messages | `Source/NexusTomorrow.Network/Message/Model/` |
| Login messages | `Source/NexusTomorrow.Network.Auth/Message/Model/` |
| World messages | `Source/NexusTomorrow.Network.World/Message/Model/` |
| The verification rungs | `Source/NexusTomorrow.Network/Message/VerifiedAttribute.cs` |
| This page's generator | `Tools/NexusTomorrow.ProtocolReference/` |
