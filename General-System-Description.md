
###### This section gives a general business description of what Crypto-RFQ is, how it works and how to encode messages to operate with it.

#### Business Concept: Crypto-RFQ

Crypto-RFQ is a reference trading system that consists of a high performance Electronic Trading host similar to those used in Foreign Exchange for many years. It allows to connect Users and Intermediaries wishing to trade or distribute access to trading on one side, and Liquidity Providers wishing to Quote these markets on the other.

Crypto-RFQ extends the core Quote-driven trading functions battle-tested in Foreign Exchange to Crypto Currencies. It allows Liquidity Providers (LP’s) to participate in a Streaming Quote (a.k.a. RFS) model to serve Institutional market participants.  
>Conscious of the same risks and difficulties of providing liquidity in Crypto as in Foreign Exchange, we have enabled both **unconditionally tradeable** Quoting (for smaller sizes e.g. Retail Broker flow) as well as
***Last-look*** (for larger sizes e.g. OTC bloc trades).


#### Quotes and Mass Quotes

Whether on a continuous basis, single-sided or two-sided, LPs can offer liquidity into Crypto-RFQ via sending “Quotes” or “Mass Quotes” (layered Quotes) via FIX into the Trading System.  
“Public” Quotes appear in the market data feed disseminated to all Users. Private Quotes are seen only by the User who requested them.  
"Tradeable" Quotes are matched with User Orders by the Trading System. An ExecutionReport is sent back directly and at the same time to both the LP (who provided that Quote) and to the User, without opportunity for ***Last-look***.

“Indicative” Quotes on the other hand allow liquidity provision in larger sizes on a ***Last look*** basis. The System will forward a User's IoC (Immediate-or-Cancel) NewOrderSingle to the LP who provided the Quote, expecting an ExecutionReport with Partial-Fill, Fill or Reject status in return. User Orders can be restricted for minimum tradeable size and other parameters.

