###### Common to both the Quotation and Execution gateways are the Securities information messages, and one Business-related message.

#### Getting Instrument Information
* Requesting a list of tradeable "securities"

The Security List Request message is used by the Crypto-RFQ system to ask an LP for a list of securities that he supports and is able to quote.
Subscription for security list will always be a snapshot (263=0), specified in the SubscriptionRequestType[263] field on the message.
SecurityListRequestType[559] field can specify a filter criteria for the request. Valid values are:  
¤ 1 = SecurityType ~and/or CFICode~  
¤ 4 = All Securities  
The Currency(15) field can be used to request a list of all Securities including a certain currency e.g. JPY could return USD/JPY; BTC/JPY and ETH/JPY


The SecurityListRequest message is used to return a list of securities that match criteria provided on the request


