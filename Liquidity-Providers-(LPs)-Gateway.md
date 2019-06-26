#### Quotation FIX session: This session is used for the Quotation dialogue (Requests and Quotes).

The LP Gateway supports two business models.

**1. No last look**  
The system will initiate a session at the beginning of each week or whenever a disconnect is detected. According to business preferences agreed off-line, Crypto-RFQ will issue a long lived, multi-instrument and multi-size QuoteRequest to the LP.

This QuoteRequest will have two very specific attributes that characterise this first business model, the continuous streaming of no last look quotes.
- QuoteType are "Tradeable" (meaning no last look)
- Quotes are not "Private" (meaning shown to ALL Users)



> No Orders or Executions should be sent on this link. Sequence numbers are initialized every time a new connection is initiated or if either side sends a sequence number reset request.

Accepted messages on this session are:

- SecurityListRequest System LP
- SecurityList System LP
- QuoteRequest System LP
- QuoteRequestReject System LP
- Quote System LP
- MassQuote System LP
- QuoteCancel System LP
- QuoteStatusReport System LP
- BusinessMessageReject System LP and System LP