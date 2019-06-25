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

TABLE INSERT HERE

* Providing a list of securities

The Security List message is used by the LP or by the System to return a list of securities that matches the criteria specified in the Security List Request. The intent is to inform the other party of the Instruments that will be supported for trading.

TABLE INSERT HERE

* Business Message Reject

The BusinessMessageReject message can reject an application-level message which fulfills session-level rules and cannot be rejected via any other means. If the message fails a session-level rule (e.g. body length is incorrect), a session-level Reject message will be issued by Crypto-RFQ.


Whenever possible, The System will describe the cause of the failure in the Text field (e.g. “Unknown Symbol: XYZ”).

INSERT TABLE HERE

