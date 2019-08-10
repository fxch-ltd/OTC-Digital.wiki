__NOTOC__
=== Sessions handling ===
Connection to the system should be established over TCP/IP using SSL security.
Crypto-RFQ must be configured for individual Institutions and bespoke certificates must be exchanged to enable the use of SSL secured connections.

==== Session Protocol – FIXT1.1====
The Crypto-RFQ implementation uses the FIXT1.1 Session Protocol which is independent of the communication protocol used (TCP/IP).
The session level is concerned with the delivery of data while the application level defines business related data content. This implementation conforms to the “FIX Session Protocol”. Please refer to the appropriate version of the FIX Protocol Specification documentation set found on the FIX website https://www.fixtrading.org/standards/fixt/, we only outline here below the exclusions to the supported tags in FIXT1.1.

 The Gateway does not support routing to external systems (DeliverToCompID etc.)
 neither the SubID and LocationID specifiers. All other fields are supported.

One can use an XML Data Dictionary as a validator file with a QuickFIX implementation. Contact our technical support to request an up-to-date version of Data Dictionary for Crypto-RFQ.



==== Business Message Reject====

====== FIX: The Business Message Reject message can reject an application-level message which fulfills session-level rules and cannot be rejected via any other means. Note if the message fails a session-level rule (e.g. body length is incorrect), a session-level Reject message should be issued.======


Message flow

{|
! System
! ↔
! LP
|-
|BusinessMessageReject
|⇢
|
|-
|
|⇠
|BusinessMessageReject
|-
|}


The BusinessMessageReject message can reject an application-level message which fulfils session-level rules and cannot be rejected via any other means. If the message fails a session-level rule (e.g. body length is incorrect etc.), a session-level Reject message will be issued by Crypto-RFQ.


Whenever possible, The System will describe the cause of the failure in the Text field (e.g. “Unknown Symbol: XYZ”) to facilitate incident resolutions.

{| class="wikitable"
!colspan="5"|Business​Message​Reject
|-
! scope="col"; colspan="2"|Tag
! scope="col"|Name
! scope="col"|Req'd
! scope="col"|Decription
|-
|colspan="3"|StandardHeader
|Y
|MsgType = j
|-
|colspan="2"|45
|Ref​Seq​Num
|
|MsgSeqNum of rejected message
|-
|colspan="2"|372
|Ref​Msg​Type
|Y
|The MsgType of the FIX message being referenced. <br />
0 = Heartbeat <br />
1 = TestRequest <br />
2 = ResendRequest <br />
3 = Reject <br />
4 = SequenceReset <br />
5 = Logout <br />
8 = ExecutionReport <br />
A = Logon <br />
AG = QuoteRequestReject <br />
AI = QuoteStatusReport <br />
AJ = QuoteResponse <br />
BN = ExecutionAcknowledgement <br />
D = NewOrderSingle <br />
H = OrderStatusRequest <br />
Q = DontKnowTrade <br />
R = QuoteRequest <br />
S = Quote <br />
Z = QuoteCancel <br />
a = QuoteStatusRequest <br />
b = MassQuoteAcknowledgement <br />
i = MassQuote <br />
j = BusinessMessageReject <br />
x = SecurityListRequest <br />
|-
|colspan="2"|380
|Business​Reject​Reason
|Y
|Code to identify reason for a Business Message Reject message. <br />
0 = Other <br />
1 = Unknown ID <br />
2 = Unknown Security <br />
3 = Unsupported Message Type <br />
4 = Application not available <br />
5 = Conditionally required field missing <br />
18 = Invalid price increment <br />
|-
|colspan="3"|Standard​Trailer
|Y
|
|}



