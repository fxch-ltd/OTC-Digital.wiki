Requesting QUOTES
Via the Quoting Gateway, Crypto-RFQ allows LP to provide solicited and unsolicited Quotes to the market.
Two business models are available:
    • Tradeable quoting – Unconditionally tradable quotes. Quotes may be issued in response to a Quote Request or unsolicited. Used for streaming smaller size markets continuously.
    • Indicative quoting – Used to show a market as an intention to trade, but requiring the confirmation of the LP to complete a fill (in effect providing a “last look” opportunity). Used to stream quotes temporarily (1-3mn) and privately in larger sizes.
The quotation messages fall into two sub-categories – those used for quoting single or two-sided Quotes, and those used to quote multi laddered quotes (1 message carries multiple Bid/Ask prices and sizes) - ‘Mass quoting’.

Quote Request
The quote request message is used by the Trading System for initiating a stream of unconditionally tradeable Quotes (typically without ExpireTime i.e. all day+) or for getting a short-lived Indicative market in a size larger than the continuous stream. This message is commonly referred to as a Request For Quote or Request For Stream (RFQ/RFS).
Note: typically a Tradeable Quote Stream would be initiated at the start of a session for all Instruments available and in various sizes if the LP supports laddered quotes. In addition – and without interrupting the existing streams – single specific sized Private Indicative Quotes would be requested to accommodate OTC trades on short-lived requests.
A Quote Request message can be used to request Quotes on a single or multiple Instruments. The initial Quote Request message will generally contain all supported securities.
Quotes must be requested for a specific quantity (side is optional).  If OrderQty and Side are absent, a market-style quote (bid/size   X   offer/size) will be returned at the discretion of the LP.
System will indicate the time validity desired for the Quotes, but maximum validity for Indicative RFQs will be 3 minutes. Indicative RFQ’s are automatically cancelled passed that Validity, or when/if traded or “passed”.
The quote request message format is as follows:

In some markets it is the practice to request quotes from brokers prior to placement of an order. The quote request message is used for this purpose. This message is commonly referred to as an Request For Quote (RFQ)

The quote request message format is as follows:

{| class="wikitable"
!colspan="5"|QuoteRequest
|-
! scope="col"; colspan="2"|Tag
! scope="col"|Name
! scope="col"|Req'd
! scope="col"|Decription
|-
|colspan="3"|StandardHeader
|Y
|MsgType = R
|-
|colspan="2"|131
|Quote​Req​ID
|Y
|Unique identifier for quote request
|-
|colspan="2"|775
|Booking​Type
|
|Method for booking out this order. Used when notifying a broker that an order to be settled by that broker is to be booked out as an OTC derivative (e.g. CFD or similar). <br />
0 = Regular booking (Cash) <br />
1 = CFD (Contract for difference)
|-
|colspan="2"|1171
|Private​Quote
|
|Used to indicate whether a private negotiation is requested or if the response should be public. Only relevant in markets supporting both Private and Public quotes. If field is not provided in message, the model used must be bilaterally agreed. <br />
N = Public Quote (All Users) <br />
Y = Private Quote (1 Specific User)
|-
|colspan="3"|Component block <nowiki><Root​Parties></nowiki>
|
|
|-
|colspan="2"|1116
|No​Root​Party​IDs
|
|Repeating group below should contain unique combinations of RootPartyID, RootPartyIDSource, and RootPartyRole
|-
|>>
|1117
|Root​Party​ID
|
|Used to identify source of RootPartyID. Required if RootPartyIDSource is specified. Required if NoRootPartyIDs > 0.
|-
|>>
|1119
|Root​Party​Role
|
|Identifies the type of RootPartyID (e.g. Executing Broker). Required if NoRootPartyIDs > 0. <br />
1 = Executing Firm (formerly FIX 4.2 ExecBroker) <br />
3 = Client ID (formerly FIX 4.2 ClientID) <br />
4 = Clearing Firm (formerly FIX 4.2 ClearingFirm) <br />
16 = Executing System <br />
21 = Clearing Organization <br />
22 = Exchange <br />
28 = Custodian <br />
35 = Liquidity provider <br />
49 = Asset Manager <br />
56 = Acceptable Counterparty <br />
66 = Market Maker <br />
67 = Investment Firm <br />
73 = Execution Venue <br />
75 = Location ID <br />
76 = Desk ID <br />
79 = Prime Broker providing General Trade Services <br />
83 = Clearing Account <br />
84 = Acceptable Settling Counterparty
|-
|colspan="3"|Component block <nowiki><Quot​Req​Grp></nowiki>
|Y
|
|-
|colspan="2"|146
|No​Related​Sym
|Y
|Number of related symbols (instruments) in Request
|-
|colspan="3"|Component block <Instrument>
|Y
|
|-
|>>
|55
|Symbol
|
|Common, "human understood" representation of the security. SecurityID value can be specified if no symbol exists (e.g. non-exchange traded Collective Investment Vehicles)
Use "[N/A]" for products which do not have a symbol.
|-
|>>
|167
|Security​Type
|
|It is recommended that CFICode be used instead of SecurityType for non-Fixed Income instruments.
Required for Fixed Income. Refer to Volume 7 - Fixed Income
Futures and Options should be specified using the CFICode[461] field instead of SecurityType[167] (Refer to Volume 7 - Recommendations and Guidelines for Futures and Options Markets.) <br />
CASH = Cash <br />
FXFWD = FX Forward <br />
FXSPOT = FX Spot <br />
FXSWAP = FX Swap <br />
NONE = No Security Type
|-
|>>
|969
|Min​Price​Increment
|
|Minimum price increment for the instrument. Could also be used to represent tick value.
|-
|>>
|537
|Quote​Type
|
|Type of quote being requested from counterparty or market (e.g. Indicative, Firm, or Restricted Tradeable) <br />
0 = Indicative <br />
1 = Tradeable
|-
|>>
|54
|Side
|
|If OrdType = "Forex - Swap", should be the side of the future portion of a F/X swap. The absence of a side implies that a two-sided quote is being requested. <br />
For single instrument use. FX values, 1 = Buy, 2 = Sell; This is from the perspective of the Initiator. If absent then a two-sided quote is being requested for spot or forward. <br />
1 = Buy <br />
2 = Sell
|-
|Component block <nowiki><Order​Qty​Data></nowiki>
|Y
|
|-
|>>
|38
|Order​Qty
|Y
|One of CashOrderQty, OrderQty, or (for CIV only) OrderPercent is required. Note that unless otherwise specified, only one of CashOrderQty, OrderQty, or OrderPercent should be specified.
|-
|>>
|63
|Settl​Type
|
|For NDFs either SettlType (specifying the tenor) or SettlDate must be specified. <br />
0 = Regular / FX Spot settlement (T+1 or T+2 depending on currency) <br />
1 = Cash (TOD / T+0) <br />
2 = Next Day (TOM / T+1) <br />
B = Broken date - for FX expressing non-standard tenor, SettlDate (64) must be specified
|-
|>>
|64
|Settl​Date
|
|Can be used (e.g. with forex quotes) to specify the desired "value date".
For NDFs either SettlType (specifying the tenor) or SettlDate must be specified.
|-
|>>
|193
|Settl​Date2
|
|Can be used with OrdType = "Forex - Swap" to specify the "value date" for the future portion of a F/X swap.
|-
|>>
|192
|Order​Qty2
|
|Can be used with OrdType = "Forex - Swap" to specify the order quantity for the future portion of a F/X swap.
|-
|>>
|15
|Currency
|
|Can be used to specify the desired currency of the quoted price. May differ from the 'normal' trading currency of the instrument being quote requested.
|-
|>>
|1
|Account
|
|Account mnemonic as agreed between Clearing and institution.
|-
|colspan="3"|Component block <Quot​Qual​Grp>
|
|
|-
|>>
|735
|No​Quote​Qualifiers
|
|Number of repeating groups of QuoteQualifiers (695).
|-
|>>
|695
|Quote​Qualifier
|
|Required if NoQuoteQualifiers > 1 <br />
A = All or None (AON)
|-
|>>
|126
|Expire​Time
|
|The time when Quote Request will expire.
|-
|>>
|60
|Transact​Time
|Y
|Time transaction was entered
|-
|colspan="3"|Component block <nowiki><Parties></nowiki>
|
|
|-
|>>
|453
|No​Party​IDs
|
|Repeating group below should contain unique combinations of PartyID, PartyIDSource, and PartyRole
|-
|>>
|448
|Party​ID
|
|Used to identify source of PartyID. Required if PartyIDSource is specified. Required if NoPartyIDs > 0.
|-
|>>
|452
|Party​Role
|
|Identifies the type of PartyID (e.g. Executing Broker). Required if NoPartyIDs > 0. <br />
1 = Executing Firm (formerly FIX 4.2 ExecBroker) <br />
3 = Client ID (formerly FIX 4.2 ClientID) <br />
4 = Clearing Firm (formerly FIX 4.2 ClearingFirm) <br />
16 = Executing System <br />
21 = Clearing Organization <br />
22 = Exchange <br />
28 = Custodian <br />
35 = Liquidity provider <br />
49 = Asset Manager <br />
56 = Acceptable Counterparty <br />
66 = Market Maker <br />
67 = Investment Firm <br />
73 = Execution Venue <br />
75 = Location ID <br />
76 = Desk ID <br />
79 = Prime Broker providing General Trade Services <br />
83 = Clearing Account <br />
84 = Acceptable Settling Counterparty
|-
|colspan="3"|Component block <nowiki><Ptys​Sub​Grp></nowiki>
|
|
|-
|>>
|802
|No​Party​Sub​IDs
|
|Number of PartySubID (523)and PartySubIDType (803) entries
|-
|>>
|523
|Party​Sub​ID
|
|Sub-identifier (e.g. Clearing Account for PartyRole (452)=Clearing Firm, Locate ID # for PartyRole=Locate/Lending Firm, etc). Not required when using PartyID (448), PartyIDSource (447), and PartyRole.
|-
|>>
|803
|Party​Sub​IDType
|
|Type of PartySubID (523) value 4000+ = Reserved and available for bi-laterally agreed upon user defined values <br />
1 = Firm <br />
2 = Person <br />
3 = System <br />
5 = Full legal name of firm <br />
13 = Regulatory status (for confirmation purposes) <br />
28 = Market maker <br />
29 = Eligible counterparty <br />
30 = Professional client <br />
32 = Execution venue <br />
|-
|colspan="2"|58
|Text
|
|Free format text string <br />
Can be used to elaborate on the reject reason
|
|-
|colspan="3"|Standard​Trailer
|Y
|
|}
