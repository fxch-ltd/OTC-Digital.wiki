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