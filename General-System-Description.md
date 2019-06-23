
##### This section gives a general business description of what Crypto-RFQ is, how it works and proposes several examples of how to encode correct messages to operate with it.

#### Business Concept: Crypto-RFQ

Crypto-RFQ is a trading system that consists of a high performance Electronic Trading host based on the BAXTER Technologies Ltd. battle-tested Foreign Exchange PriceEngine core technology. The first version of this system was commissioned in 2000 to power an FX Derivatives quoting system. Many versions upgrades of this initial infrastructure have been in operation uninterrupted with Tier1 and Tier2 Banks around the world.

The Crypto-RFQ implementation extends the core functions - initially designed for Foreign Exchange – to Crypto Currencies. It allows Liquidity Providers (LP’s) to participate in a Streaming Quote (a.k.a. RFS) model to serve Institutional market participants.
Conscious of the same risks and difficulties of providing liquidity in Crypto as in Foreign Exchange, we have enabled both unconditionally tradeable Quoting (for smaller sizes e.g. Retail Broker flow) as well as
“last-look” (for larger sizes e.g. OTC bloc trades).


#### Quotes and Mass Quotes

Whether on a continuous basis, single-sided or two-sided, LPs can offer
liquidity into Crypto-RFQ via sending “Quotes” or “Mass Quotes” (layered
Quotes) via FIX into the Trading System.  
“Public” Quotes will appear in the market data feed disseminated to all
Users. Private Quotes will be seen only by the User who requested
them.  
Tradeable Quotes are matched with User Orders by the Trading System. An
ExecutionReport is sent to the LP who provided the Quote.

“Indicative” Quotes allow liquidity provision in large sizes on a “last
look” basis. An IoC (Immediate-or-Cancel) NewOrderSingle with is sent to
the LP who provided the Quote, expecting an ExecutionReport with
Partial-Fill, Fill or Reject status in return. Orders can be restricted
for minimum tradeable size.

