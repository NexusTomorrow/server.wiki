![reference, committed](https://img.shields.io/badge/reference-committed-2ea44f) ![verified 2026-10-23](https://img.shields.io/badge/verified-2026--10--23-6e7781) [![dev 5d51533](https://img.shields.io/badge/dev-5d51533-6e7781)](https://github.com/NexusTomorrow/server/commit/5d51533)

Every message in the Marketplace area: its opcode, direction, how far it is verified, and its fields.

> [!NOTE]
> Generated from the message declarations at dev `5d51533` by `Tools/NexusTomorrow.ProtocolReference`. Don't edit it by hand: change the declaration's documentation and regenerate.

## Server to client

### `0x024A` CommodityOrderFilledPartial

Reports a commodity order partly filled; the client raises CommodityAuctionFilledPartial from it.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x024A` | server to client | purpose | | |

| Field | Bits | Encoding |
|---|---|---|
| `Order` | | the fields below |
| `Order.OrderId` | 64 | unsigned |
| `Order.ItemId` | 18 | unsigned |
| `Order.Count` | 32 | unsigned |
| `Order.PricePerUnit` | 64 | unsigned |
| `Order.Unknown4` | 64 | unsigned |
| `Order.IsBuy` | 1 | unsigned |
| `Order.IsForceImmediate` | 1 | unsigned |
| `Order.ListTime` | 64 | unsigned |
| `Order.ExpirationTime` | 64 | unsigned |
| `Unknown1` | 32 | unsigned |

### `0x024B` CommodityOrderRemoved

Reports a commodity order removed; the client raises CommodityAuctionRemoved from it.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x024B` | server to client | purpose | | |

| Field | Bits | Encoding |
|---|---|---|
| `Order` | | the fields below |
| `Order.OrderId` | 64 | unsigned |
| `Order.ItemId` | 18 | unsigned |
| `Order.Count` | 32 | unsigned |
| `Order.PricePerUnit` | 64 | unsigned |
| `Order.Unknown4` | 64 | unsigned |
| `Order.IsBuy` | 1 | unsigned |
| `Order.IsForceImmediate` | 1 | unsigned |
| `Order.ListTime` | 64 | unsigned |
| `Order.ExpirationTime` | 64 | unsigned |
| `Unknown1` | 32 | unsigned |

### `0x024C` CommodityInfoResults

One item's commodity market: its order counts, its average prices and its orders. The client raises CommodityInfoResults with the item, the counts and prices, and the orders.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x024C` | server to client | purpose | | |

| Field | Bits | Encoding |
|---|---|---|
| `ItemId` | 18 | unsigned |
| `BuyOrderCount` | 32 | unsigned |
| `BuyOrderPrices[0]` | 64 | unsigned |
| `BuyOrderPrices[1]` | 64 | unsigned |
| `BuyOrderPrices[2]` | 64 | unsigned |
| `SellOrderCount` | 32 | unsigned |
| `SellOrderPrices[0]` | 64 | unsigned |
| `SellOrderPrices[1]` | 64 | unsigned |
| `SellOrderPrices[2]` | 64 | unsigned |
| `Orders count` | 32 | unsigned |
| `Orders` | | array, counted by `Orders count` |
| `Orders[].OrderId` | 64 | unsigned |
| `Orders[].ItemId` | 18 | unsigned |
| `Orders[].Count` | 32 | unsigned |
| `Orders[].PricePerUnit` | 64 | unsigned |
| `Orders[].Unknown4` | 64 | unsigned |
| `Orders[].IsBuy` | 1 | unsigned |
| `Orders[].IsForceImmediate` | 1 | unsigned |
| `Orders[].ListTime` | 64 | unsigned |
| `Orders[].ExpirationTime` | 64 | unsigned |

### `0x026A` CreddExchangeInfo

The CREDD exchange's order counts and average prices, and CREDD orders; the client raises CREDDExchangeInfoResults with them.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x026A` | server to client | purpose | | |

| Field | Bits | Encoding |
|---|---|---|
| `BuyOrderCount` | 32 | unsigned |
| `BuyOrderPrices[0]` | 64 | unsigned |
| `BuyOrderPrices[1]` | 64 | unsigned |
| `BuyOrderPrices[2]` | 64 | unsigned |
| `SellOrderCount` | 32 | unsigned |
| `SellOrderPrices[0]` | 64 | unsigned |
| `SellOrderPrices[1]` | 64 | unsigned |
| `SellOrderPrices[2]` | 64 | unsigned |
| `Orders count` | 32 | unsigned |
| `Orders` | | array, counted by `Orders count` |
| `Orders[].OrderId` | 64 | unsigned |
| `Orders[].Price` | 64 | unsigned |
| `Orders[].IsBuy` | 1 | unsigned |
| `Orders[].ListTime` | 64 | unsigned |
| `Orders[].ExpirationTime` | 64 | unsigned |

### `0x055F` ItemAuctionBidPosted

Reports a bid posted on an item auction; the client raises ItemAuctionBidPosted with the auction.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x055F` | server to client | purpose | | |

| Field | Bits | Encoding |
|---|---|---|
| `Auction` | | the fields below |
| `Auction.AuctionId` | 64 | unsigned |
| `Auction.OwnerCharacterId` | 64 | unsigned |
| `Auction.MinimumBid` | 64 | unsigned |
| `Auction.BuyoutPrice` | 64 | unsigned |
| `Auction.CurrentBid` | 64 | unsigned |
| `Auction.TopBidderCharacterId` | 64 | unsigned |
| `Auction.SecondsRemaining` | 64 | unsigned |
| `Auction.ItemId` | 18 | unsigned |
| `Auction.Count` | 32 | unsigned |
| `Auction.Unknown9` | 18 | unsigned |
| `Auction.Unknown10 count` | 3 | unsigned |
| `Auction.Unknown10` | | array, counted by `Auction.Unknown10 count` |
| `Auction.Unknown10[]` | 32 | unsigned |
| `Auction.Unknown11` | 64 | unsigned |
| `Auction.Unknown12` | 32 | unsigned |
| `Auction.Unknown13` | 64 | unsigned |
| `Auction.Unknown14` | 32 | unsigned |

### `0x0560` ItemAuctionBidResult

The result of a bid on an item auction; the client raises ItemAuctionBidResult with the result and the auction.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0560` | server to client | purpose | | |

| Field | Bits | Encoding |
|---|---|---|
| `Result` | 8 | unsigned |
| `Auction` | | the fields below |
| `Auction.AuctionId` | 64 | unsigned |
| `Auction.OwnerCharacterId` | 64 | unsigned |
| `Auction.MinimumBid` | 64 | unsigned |
| `Auction.BuyoutPrice` | 64 | unsigned |
| `Auction.CurrentBid` | 64 | unsigned |
| `Auction.TopBidderCharacterId` | 64 | unsigned |
| `Auction.SecondsRemaining` | 64 | unsigned |
| `Auction.ItemId` | 18 | unsigned |
| `Auction.Count` | 32 | unsigned |
| `Auction.Unknown9` | 18 | unsigned |
| `Auction.Unknown10 count` | 3 | unsigned |
| `Auction.Unknown10` | | array, counted by `Auction.Unknown10 count` |
| `Auction.Unknown10[]` | 32 | unsigned |
| `Auction.Unknown11` | 64 | unsigned |
| `Auction.Unknown12` | 32 | unsigned |
| `Auction.Unknown13` | 64 | unsigned |
| `Auction.Unknown14` | 32 | unsigned |

### `0x0561` ItemAuctionExpired

Reports an item auction expired; the client raises ItemAuctionExpired with the auction.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0561` | server to client | purpose | | |

| Field | Bits | Encoding |
|---|---|---|
| `Auction` | | the fields below |
| `Auction.AuctionId` | 64 | unsigned |
| `Auction.OwnerCharacterId` | 64 | unsigned |
| `Auction.MinimumBid` | 64 | unsigned |
| `Auction.BuyoutPrice` | 64 | unsigned |
| `Auction.CurrentBid` | 64 | unsigned |
| `Auction.TopBidderCharacterId` | 64 | unsigned |
| `Auction.SecondsRemaining` | 64 | unsigned |
| `Auction.ItemId` | 18 | unsigned |
| `Auction.Count` | 32 | unsigned |
| `Auction.Unknown9` | 18 | unsigned |
| `Auction.Unknown10 count` | 3 | unsigned |
| `Auction.Unknown10` | | array, counted by `Auction.Unknown10 count` |
| `Auction.Unknown10[]` | 32 | unsigned |
| `Auction.Unknown11` | 64 | unsigned |
| `Auction.Unknown12` | 32 | unsigned |
| `Auction.Unknown13` | 64 | unsigned |
| `Auction.Unknown14` | 32 | unsigned |

### `0x0562` ItemAuctionOutbid

Reports an item auction outbid; the client raises ItemAuctionOutbid with the auction.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0562` | server to client | purpose | | |

| Field | Bits | Encoding |
|---|---|---|
| `Auction` | | the fields below |
| `Auction.AuctionId` | 64 | unsigned |
| `Auction.OwnerCharacterId` | 64 | unsigned |
| `Auction.MinimumBid` | 64 | unsigned |
| `Auction.BuyoutPrice` | 64 | unsigned |
| `Auction.CurrentBid` | 64 | unsigned |
| `Auction.TopBidderCharacterId` | 64 | unsigned |
| `Auction.SecondsRemaining` | 64 | unsigned |
| `Auction.ItemId` | 18 | unsigned |
| `Auction.Count` | 32 | unsigned |
| `Auction.Unknown9` | 18 | unsigned |
| `Auction.Unknown10 count` | 3 | unsigned |
| `Auction.Unknown10` | | array, counted by `Auction.Unknown10 count` |
| `Auction.Unknown10[]` | 32 | unsigned |
| `Auction.Unknown11` | 64 | unsigned |
| `Auction.Unknown12` | 32 | unsigned |
| `Auction.Unknown13` | 64 | unsigned |
| `Auction.Unknown14` | 32 | unsigned |

### `0x0563` ItemAuctionSearchResults

One page of auction search results; the client raises ItemAuctionSearchResults with the page, the total and the auctions.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0563` | server to client | purpose | | |

| Field | Bits | Encoding |
|---|---|---|
| `TotalResults` | 32 | unsigned |
| `Page` | 32 | unsigned |
| `Auctions count` | 32 | unsigned |
| `Auctions` | | array, counted by `Auctions count` |
| `Auctions[].AuctionId` | 64 | unsigned |
| `Auctions[].OwnerCharacterId` | 64 | unsigned |
| `Auctions[].MinimumBid` | 64 | unsigned |
| `Auctions[].BuyoutPrice` | 64 | unsigned |
| `Auctions[].CurrentBid` | 64 | unsigned |
| `Auctions[].TopBidderCharacterId` | 64 | unsigned |
| `Auctions[].SecondsRemaining` | 64 | unsigned |
| `Auctions[].ItemId` | 18 | unsigned |
| `Auctions[].Count` | 32 | unsigned |
| `Auctions[].Unknown9` | 18 | unsigned |
| `Auctions[].Unknown10 count` | 3 | unsigned |
| `Auctions[].Unknown10` | | array, counted by `Auctions[].Unknown10 count` |
| `Auctions[].Unknown10[]` | 32 | unsigned |
| `Auctions[].Unknown11` | 64 | unsigned |
| `Auctions[].Unknown12` | 32 | unsigned |
| `Auctions[].Unknown13` | 64 | unsigned |
| `Auctions[].Unknown14` | 32 | unsigned |

### `0x0564` ItemAuctionWon

Reports an item auction won; the client raises ItemAuctionWon with the auction.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0564` | server to client | purpose | | |

| Field | Bits | Encoding |
|---|---|---|
| `Auction` | | the fields below |
| `Auction.AuctionId` | 64 | unsigned |
| `Auction.OwnerCharacterId` | 64 | unsigned |
| `Auction.MinimumBid` | 64 | unsigned |
| `Auction.BuyoutPrice` | 64 | unsigned |
| `Auction.CurrentBid` | 64 | unsigned |
| `Auction.TopBidderCharacterId` | 64 | unsigned |
| `Auction.SecondsRemaining` | 64 | unsigned |
| `Auction.ItemId` | 18 | unsigned |
| `Auction.Count` | 32 | unsigned |
| `Auction.Unknown9` | 18 | unsigned |
| `Auction.Unknown10 count` | 3 | unsigned |
| `Auction.Unknown10` | | array, counted by `Auction.Unknown10 count` |
| `Auction.Unknown10[]` | 32 | unsigned |
| `Auction.Unknown11` | 64 | unsigned |
| `Auction.Unknown12` | 32 | unsigned |
| `Auction.Unknown13` | 64 | unsigned |
| `Auction.Unknown14` | 32 | unsigned |

### `0x0565` ItemAuctionCancelResult

The result of cancelling an item auction; the client raises ItemCancelResult with the result and the auction.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0565` | server to client | purpose | | |

| Field | Bits | Encoding |
|---|---|---|
| `Auction` | | the fields below |
| `Auction.AuctionId` | 64 | unsigned |
| `Auction.OwnerCharacterId` | 64 | unsigned |
| `Auction.MinimumBid` | 64 | unsigned |
| `Auction.BuyoutPrice` | 64 | unsigned |
| `Auction.CurrentBid` | 64 | unsigned |
| `Auction.TopBidderCharacterId` | 64 | unsigned |
| `Auction.SecondsRemaining` | 64 | unsigned |
| `Auction.ItemId` | 18 | unsigned |
| `Auction.Count` | 32 | unsigned |
| `Auction.Unknown9` | 18 | unsigned |
| `Auction.Unknown10 count` | 3 | unsigned |
| `Auction.Unknown10` | | array, counted by `Auction.Unknown10 count` |
| `Auction.Unknown10[]` | 32 | unsigned |
| `Auction.Unknown11` | 64 | unsigned |
| `Auction.Unknown12` | 32 | unsigned |
| `Auction.Unknown13` | 64 | unsigned |
| `Auction.Unknown14` | 32 | unsigned |
| `Result` | 8 | unsigned |

### `0x0640` MarketplaceStatusChanged

Which marketplaces are disabled; the client keeps the status, raising ItemAuctionsDisabled or CommodityAuctionsDisabled as a bit changes.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0640` | server to client | fields | | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `Status` | 32 | unsigned | The marketplaces disabled: `AuctionsDisabled` the auction house, `CommoditiesDisabled` the commodities exchange. |

While a bit is set the client offers no interaction with that kind of terminal, and closes it for a player using one.

### `0x064C` OwnedCommodityOrders

The player's own commodity orders; the client raises OwnedCommodityOrders with them.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x064C` | server to client | purpose | | |

| Field | Bits | Encoding |
|---|---|---|
| `Orders count` | 32 | unsigned |
| `Orders` | | array, counted by `Orders count` |
| `Orders[].OrderId` | 64 | unsigned |
| `Orders[].ItemId` | 18 | unsigned |
| `Orders[].Count` | 32 | unsigned |
| `Orders[].PricePerUnit` | 64 | unsigned |
| `Orders[].Unknown4` | 64 | unsigned |
| `Orders[].IsBuy` | 1 | unsigned |
| `Orders[].IsForceImmediate` | 1 | unsigned |
| `Orders[].ListTime` | 64 | unsigned |
| `Orders[].ExpirationTime` | 64 | unsigned |

### `0x064D` OwnedItemAuctions

The player's own item auctions; the client raises OwnedItemAuctions with them.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x064D` | server to client | purpose | | |

| Field | Bits | Encoding |
|---|---|---|
| `Auctions count` | 32 | unsigned |
| `Auctions` | | array, counted by `Auctions count` |
| `Auctions[].AuctionId` | 64 | unsigned |
| `Auctions[].OwnerCharacterId` | 64 | unsigned |
| `Auctions[].MinimumBid` | 64 | unsigned |
| `Auctions[].BuyoutPrice` | 64 | unsigned |
| `Auctions[].CurrentBid` | 64 | unsigned |
| `Auctions[].TopBidderCharacterId` | 64 | unsigned |
| `Auctions[].SecondsRemaining` | 64 | unsigned |
| `Auctions[].ItemId` | 18 | unsigned |
| `Auctions[].Count` | 32 | unsigned |
| `Auctions[].Unknown9` | 18 | unsigned |
| `Auctions[].Unknown10 count` | 3 | unsigned |
| `Auctions[].Unknown10` | | array, counted by `Auctions[].Unknown10 count` |
| `Auctions[].Unknown10[]` | 32 | unsigned |
| `Auctions[].Unknown11` | 64 | unsigned |
| `Auctions[].Unknown12` | 32 | unsigned |
| `Auctions[].Unknown13` | 64 | unsigned |
| `Auctions[].Unknown14` | 32 | unsigned |

### `0x0687` Server0687

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0687` | server to client | unverified | | |

| Field | Bits | Encoding |
|---|---|---|
| (none) | 0 | |

### `0x0688` Server0688

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0688` | server to client | unverified | | |

| Field | Bits | Encoding |
|---|---|---|
| (none) | 0 | |

### `0x06DB` CommodityOrderResult

The result of posting a commodity order; the client raises PostCommodityOrderResult from it.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x06DB` | server to client | purpose | | |

| Field | Bits | Encoding |
|---|---|---|
| `Result` | 8 | unsigned |
| `Order` | | the fields below |
| `Order.OrderId` | 64 | unsigned |
| `Order.ItemId` | 18 | unsigned |
| `Order.Count` | 32 | unsigned |
| `Order.PricePerUnit` | 64 | unsigned |
| `Order.Unknown4` | 64 | unsigned |
| `Order.IsBuy` | 1 | unsigned |
| `Order.IsForceImmediate` | 1 | unsigned |
| `Order.ListTime` | 64 | unsigned |
| `Order.ExpirationTime` | 64 | unsigned |
| `Unknown2` | 64 | unsigned |

### `0x06DD` ItemAuctionPostResult

The result of posting an item auction; the client raises PostItemAuctionResult with the result and the auction.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x06DD` | server to client | purpose | | |

| Field | Bits | Encoding |
|---|---|---|
| `Result` | 8 | unsigned |
| `Auction` | | the fields below |
| `Auction.AuctionId` | 64 | unsigned |
| `Auction.OwnerCharacterId` | 64 | unsigned |
| `Auction.MinimumBid` | 64 | unsigned |
| `Auction.BuyoutPrice` | 64 | unsigned |
| `Auction.CurrentBid` | 64 | unsigned |
| `Auction.TopBidderCharacterId` | 64 | unsigned |
| `Auction.SecondsRemaining` | 64 | unsigned |
| `Auction.ItemId` | 18 | unsigned |
| `Auction.Count` | 32 | unsigned |
| `Auction.Unknown9` | 18 | unsigned |
| `Auction.Unknown10 count` | 3 | unsigned |
| `Auction.Unknown10` | | array, counted by `Auction.Unknown10 count` |
| `Auction.Unknown10[]` | 32 | unsigned |
| `Auction.Unknown11` | 64 | unsigned |
| `Auction.Unknown12` | 32 | unsigned |
| `Auction.Unknown13` | 64 | unsigned |
| `Auction.Unknown14` | 32 | unsigned |

### `0x0978` CreddOperationHistory

The account's CREDD history; the client keeps its entries and raises CREDDOperationHistoryResults from them.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0978` | server to client | purpose | | |

| Field | Bits | Encoding |
|---|---|---|
| `Entries count` | 32 | unsigned |
| `Entries` | | array, counted by `Entries count` |
| `Entries[].Operation` | 32 | unsigned |
| `Entries[].IsInitiator` | 1 | unsigned |
| `Entries[].AgeMinutes` | 32 | unsigned |
| `Entries[].Unknown3` | | the fields below |
| `Entries[].Unknown3.RealmId` | 14 | unsigned |
| `Entries[].Unknown3.Id` | 64 | unsigned |
| `Entries[].Unknown4` | | the fields below |
| `Entries[].Unknown4.RealmId` | 14 | unsigned |
| `Entries[].Unknown4.Id` | 64 | unsigned |
| `Entries[].OtherAccountId` | 64 | unsigned |
| `Entries[].Amount` | 64 | unsigned |

### `0x097B` CreddRedeemResult

The result of redeeming CREDD; the client raises CREDDRedeemResult with it, in the world or on the character screen.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x097B` | server to client | fields | | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `Result` | 6 | unsigned | The result, a PreGameLib.CodeEnumCharacterModifyResults code; its add-ons compare it with RedeemCREDDOk. |

## Client to server

### `0x0093` CommodityOrderCancel

Cancels a commodity order.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0093` | client to server | fields | | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `OrderId` | 64 | unsigned | The order, by `OrderId`. |
| `ItemId` | 18 | unsigned | The order's item, an Item2 table id. |
| `IsBuy` | 1 | unsigned | Whether the order buys, as `IsBuy`. |

The client refuses to send it for an order that is not posted, and copies each field from the order.

### `0x0094` ItemAuctionCancel

Cancels one of the player's item auctions.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0094` | client to server | fields | | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `ItemId` | 18 | unsigned | The auction's item, an Item2 table id. |
| `AuctionId` | 64 | unsigned | The auction, by `AuctionId`. |

The client refuses to send it for an auction the player does not own, and copies each field from the auction.

### `0x0267` CreddExchangeOrderCancel

Cancels a CREDD exchange order.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0267` | client to server | purpose | | |

| Field | Bits | Encoding |
|---|---|---|
| `Unknown0` | | the fields below |
| `Unknown0.RealmId` | 14 | unsigned |
| `Unknown0.Id` | 64 | unsigned |
| `OrderId` | 64 | unsigned |

### `0x0269` CreddExchangeInfoRequest

Asks for the CREDD exchange's order counts, prices and orders, which `CreddExchangeInfo` answers.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x0269` | client to server | fields | | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| (none) | 0 | | |

### `0x03E6` CommodityInfoRequest

Asks for one item's commodity market, which `CommodityInfoResults` answers.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x03E6` | client to server | fields | | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `ItemId` | 18 | unsigned | The item, an Item2 table id; `ItemId` echoes it. |

MarketplaceLib.RequestCommodityInfo sends it, and sends nothing for item 0.

### `0x03E7` CreddHistoryRequest

Asks for the account's CREDD history, which `CreddOperationHistory` answers.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x03E7` | client to server | fields | | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| (none) | 0 | | |

### `0x03EC` OwnedCommodityOrdersRequest

Asks for the player's own commodity orders, which `OwnedCommodityOrders` answers.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x03EC` | client to server | fields | | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| (none) | 0 | | |

### `0x03ED` OwnedItemAuctionsRequest

Asks for the player's own item auctions, which `OwnedItemAuctions` answers.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x03ED` | client to server | fields | | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| (none) | 0 | | |

### `0x055E` ItemAuctionBid

Bids on an item auction. A buyout is a bid of the auction's buyout price.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x055E` | client to server | fields | | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `ItemId` | 18 | unsigned | The auction's item, an Item2 table id. |
| `AuctionId` | 64 | unsigned | The auction, by `AuctionId`. |
| `Amount` | 64 | unsigned | The amount bid: the add-on's bid price, or the auction's `BuyoutPrice` for a buyout. |

The client refuses to send it for the player's own auction.

### `0x06DA` CommodityOrderSubmit

Posts a commodity order, to buy or to sell by `IsBuy`.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x06DA` | client to server | purpose | | |

| Field | Bits | Encoding |
|---|---|---|
| `Order` | | the fields below |
| `Order.OrderId` | 64 | unsigned |
| `Order.ItemId` | 18 | unsigned |
| `Order.Count` | 32 | unsigned |
| `Order.PricePerUnit` | 64 | unsigned |
| `Order.Unknown4` | 64 | unsigned |
| `Order.IsBuy` | 1 | unsigned |
| `Order.IsForceImmediate` | 1 | unsigned |
| `Order.ListTime` | 64 | unsigned |
| `Order.ExpirationTime` | 64 | unsigned |

The client sends it only for an order it can post, with the whole order as the add-on built it.

### `0x06DC` ItemAuctionPost

Posts an item from the player's inventory for auction.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x06DC` | client to server | fields | | |

| Field | Bits | Encoding | Meaning |
|---|---|---|---|
| `ItemGuid` | 64 | unsigned | The item to auction, by id, from the player's inventory. |
| `MinimumBid` | 64 | unsigned | The minimum bid, in credits, above zero. |
| `BuyoutPrice` | 64 | unsigned | The buyout price: 0, or not below `MinimumBid`. |

The client sends it only for an item that can be auctioned, with a minimum bid above zero and a buyout of 0 or not below the bid.

### `0x07DC` ItemAuctionSearch

Searches the auction house by item family, category, type or a list of items, with filters, a sort and a page.

| Opcode | Direction | Verified to | Layout confirmed | Dormant |
|---|---|---|---|---|
| `0x07DC` | client to server | purpose | | |

| Field | Bits | Encoding |
|---|---|---|
| `FamilyId` | 14 | unsigned |
| `CategoryId` | 14 | unsigned |
| `TypeId` | 14 | unsigned |
| `ItemIds count` | 32 | unsigned |
| `ItemIds` | | array, counted by `ItemIds count` |
| `ItemIds[]` | 32 | unsigned |
| `Filters count` | 32 | unsigned |
| `Filters` | | array, counted by `Filters count` |
| `Filters[].Type` | 3 | unsigned; selects `Filters[].Payload` |
| `Filters[].Payload` | | union, selected by `Filters[].Type` |
| `Filters[].Payload(0)` | | when `Filters[].Type` is 0 |
| `Filters[].Payload(0).Property` | 8 | unsigned |
| `Filters[].Payload(0).Min` | 32 | float |
| `Filters[].Payload(1)` | | when `Filters[].Type` is 1 |
| `Filters[].Payload(1).Property` | 8 | unsigned |
| `Filters[].Payload(1).Unknown1` | 32 | float |
| `Filters[].Payload(2)` | | when `Filters[].Type` is 2 |
| `Filters[].Payload(2).Min` | 32 | unsigned |
| `Filters[].Payload(2).Max` | 32 | unsigned |
| `Filters[].Payload(3)` | | when `Filters[].Type` is 3 |
| `Filters[].Payload(3).Min` | 4 | unsigned |
| `Filters[].Payload(3).Max` | 4 | unsigned |
| `Filters[].Payload(4)` | | when `Filters[].Type` is 4 |
| `Filters[].Payload(4).MicrochipType` | 5 | unsigned |
| `Filters[].Payload(4).Min` | 32 | unsigned |
| `Filters[].Payload(5)` | | when `Filters[].Type` is 5 |
| `Filters[].Payload(5).Max` | 64 | unsigned |
| `Filters[].Payload(6)` | | when `Filters[].Type` is 6 |
| `Filters[].Payload(6).Unknown0` | 14 | unsigned |
| `Filters[].Payload(6).Unknown1` | 14 | unsigned |
| `Filters[].Payload(6).Unknown2` | 14 | unsigned |
| `Filters[].Payload(6).Unknown3` | 32 | unsigned |
| `Flags` | 32 | unsigned |
| `Sort` | 3 | unsigned |
| `SortProperty` | 8 | unsigned |
| `Page` | 32 | unsigned |

MarketplaceLib.RequestItemAuctionsByFamily, ByCategory, ByType and ByItems each set one of `FamilyId`, `CategoryId`, `TypeId` and `ItemIds` and leave the others empty; the client sends nothing when all four are empty.

## Where the code lives

| Piece | Path |
|---|---|
| Message declarations | `Source/NexusTomorrow.Network.World/Message/Model/Marketplace/` |
| This page's generator | `Tools/NexusTomorrow.ProtocolReference/` |
