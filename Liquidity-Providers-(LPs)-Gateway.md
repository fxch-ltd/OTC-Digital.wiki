###### This Gateway is used for Quotation and Trading dialogue between LPs and the System (Requests and Quotes). There are two business model supported...



**1. No last look**  
The system will initiate a session at the beginning of each week or whenever a disconnect is detected. According to business preferences agreed off-line, Crypto-RFQ will issue a long lived, multi-instrument and multi-size QuoteRequest to the LP.

This QuoteRequest will have two very specific attributes that characterise the business model of continuous streaming of no last look quotes generally in small quantities (e.g. for underlying retail business).
- QuoteType is "Tradeable" (meaning no last look is afforded to the LP when a trade is done)
- Quotes are not "Private" (meaning they are shown to ALL Users)

LPs | ↔ | Crypto-RFQ
----|:---:|-----------
 &nbsp; | ← | QuoteRequest (Tradable, Public)
QuoteRequestReject | → | 
Quote / MassQuote | → | 
 &nbsp; | ← | ****ExecutionReport****
****ExecutionAcknowledgement**** | → | 
DontKnowTrade | → | _! ! ! Offline resolution ! ! !_
 | | 
QuoteCancel | → | 
 &nbsp; | ← | QuoteStatusReport




**2. Last look**  
In this model, while ongoing long-lived Quotation are streamed in small quantities, a User may be interested to trade larger amounts (e.g. OTC Institutional business). A specific short-lived QuoteRequest will be forwarded to the LP in order to get prices that will be exclusively displayed to the requesting User.
The specific attributes of this type of Quotes are:
- QuoteType is "Indicative" (last look is afforded to the LP)
- Quotes are "Private" (only shown to ONE Users)
 

Message scenarios for this model:

LPs | ↔ | Crypto-RFQ
----|:---:|-----------
 &nbsp; | ← | QuoteRequest (Indicative, Private)
QuoteRequestReject | → | 
Quote | → | 
 &nbsp; | ← | ****NewOrderSingle****
 &nbsp; | ← | OrderStatusRequest
****ExecutionReport**** | → | 
_! ! ! Offline resolution ! ! !_ | ← | DontKnowTrade

