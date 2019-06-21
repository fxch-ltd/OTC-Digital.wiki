**Liquidity Provider Integration**

Version: 1.0 DRAFT  
  
**Author:  
**Franck MIKULECZ and  
Zsolt VASMATICS

<span id="_Toc310938613" class="anchor"></span>Document Revision:

| Revision Number: | Date:      | Changes:       |
| ---------------- | ---------- | -------------- |
| 1.0              | 12/06/2019 | Inital version |
|                  |            |                |
|                  |            |                |
|                  |            |                |

<span id="_Toc310938614" class="anchor"></span>Document reviewers:

| Reviewer:                | Date of Review: | Approved: |
| ------------------------ | --------------- | --------- |
| Zsolt Vasmatics (DevOps) | ../06/2019      |           |
|                          |                 |           |

#### Contents

[Document Revision: 2](#_Toc310938613)

[Document reviewers: 2](#_Toc310938614)

[Introduction 4](#_Toc310938615)

[Support and technical help: 4](#_Toc310938616)

[2 System Description 5](#system-description)

[2.1 Business Concept: EMM 5](#business-concept-crypto-rfq)

[Offering liquidity: Quotes 5](#_Toc310938619)

[Taking Liquidity: Orders 6](#_Toc310938620)

[2.2 System capabilities & practical usage
6](#system-capabilities-practical-usage)

[2.3 Network connectivity to EMM and general session handling
7](#network-connectivity-to-crypto-rfq-and-general-session-handling)

[3 Session Protocol – Fixt1.1 9](#session-protocol-fixt1.1)

[4 Messages common to both Gateways
10](#messages-common-to-both-gateways)

[4.1 Trading Session messages 10](#_Toc310938625)

[Trading Session List Request 10](#_Toc310938626)

[Trading Session List 11](#_Toc310938627)

[Trading Session Status Request 11](#_Toc310938628)

[Trading Session Status 11](#_Toc310938629)

[4.2 Securities related messages 11](#_Toc310938630)

[Security List Request 11](#_Toc227923274)

[Security List 12](#_Toc310938632)

[Security Status Request 12](#_Toc310938633)

[Security Status 12](#_Toc310938634)

[4.3 Business Message 12](#business-message)

[Business Message Reject 12](#_Toc310938636)

[The business message reject format is as follows: 13](#_Toc298836192)

[5 MarketView Gateway 14](#_Toc310938638)

[Market Data Request 14](#_Toc310938639)

[Types of Market Data Requests 14](#_Toc310938640)

[Indicating an Empty Book 15](#_Toc310938641)

[Indicating a Crossed Book 15](#_Toc310938642)

[Market Data Request Reject 15](#_Toc310938643)

[Market Data - Snapshot / Full Refresh 15](#_Toc310938644)

[Refreshing Market Data in a Multicast Environment 15](#_Toc310938645)

[\[**Market Data - Snapshot / Full Refresh**\] 16](#_Toc310938646)

[Market Data - Incremental Refresh 16](#_Toc310938647)

[6 Orders and Quotes Handler Gateway (OQH) 17](#section)

[6.1 Single Orders handling 17](#single-orders-handling)

[New Order - Single 17](#_Toc298836175)

[Order Cancel/Replace Request 17](#_Toc310938651)

[ All of the application-level fields in the original order should be
retransmitted with the original values in the Order Cancel/Replace
Request, except the fields that are being changed. 17](#_Toc310938652)

[ Any field may be changed except those in the \<Instrument\> component
block and the Side field. 17](#_Toc310938653)

[Order Cancel Request 18](#_Toc310938654)

[Order Cancel Reject 18](#_Toc310938655)

[Order Status Request 18](#_Toc513372770)

[Execution Report 18](#_Toc310938657)

[Don’t Know Trade (DK) 19](#_Toc310938658)

[6.2 Mass Order Handling 20](#_Toc310938659)

[Order Mass Action Request 20](#_Toc310938660)

[Order Mass Action Report 20](#_Toc310938661)

[Order Mass Cancel Request 20](#_Toc310938662)

[Order Mass Cancel Report 20](#_Toc310938663)

[Order Mass Status Request 20](#_Toc310938664)

[6.3 Requesting QUOTES 21](#_Toc310938665)

[RFQ Request 21](#_Toc310938666)

[Quote Request 22](#_Toc227923178)

[QuoteRequestReject 22](#_Toc310938668)

[6.4 Single QUOTES Handling 22](#single-quotes-handling)

[Quote 22](#_Toc310938670)

[Tradeable Quote Model 23](#_Toc227923191)

[Using the Execution Report to report a trade on a Tradeable Quote
23](#_Toc227923193)

[Tradeable Quote Model - Quote on Demand Message Scenario
23](#_Toc227923194)

[Tradeable Quote Model Message Scenario - Continuous markets
24](#_Toc227923195)

[Indicative Quoting Model 25](#_Toc227923189)

[Indicative Quoting Model Message Scenario 25](#_Toc227923190)

[Quote Cancel 26](#_Toc310938677)

[Special usage: Cancel All Quote entries in a Mass Quote
26](#_Toc227923205)

[Quote Status Request 26](#_Toc310938679)

[Tradeable Quote Model - Querying for Quote Status 27](#_Toc227923196)

[Quote Status Report 27](#_Toc310938681)

[Tradeable Quote Model - Reporting Quote Status back to User
27](#_Toc310938682)

[Reporting Quote Status back to a Mass Quote Issuer 28](#_Toc227923207)

[6.5 Mass QUOTE Handling 28](#mass-quote-handling)

[Mass Quote 28](#_Toc310938685)

[Mass Quote Acknowledgement 29](#_Toc310938686)

[Execution Report Acknowledgement 29](#_Toc227923359)

[ANNEX 1 30](#_Toc310938688)

[1 Trade Component Blocks 31](#trade-component-blocks)

[1.1 ExecInstRules component block 31](#execinstrules-component-block)

[1.2 TimeInForceRules component block
31](#timeinforcerules-component-block)

[1.3 OrdTypeRules component block 31](#ordtyperules-component-block)

[2 Market Structure Reference Data Component Blocks
31](#market-structure-reference-data-component-blocks)

[2.1 TradingSessionRules component block
31](#tradingsessionrules-component-block)

[2.2 BaseTradingRules component block
31](#basetradingrules-component-block)

[3 Quotation / Negotiation Component Blocks
31](#quotation-negotiation-component-blocks)

[3.1 QuotCxlEntriesGrp component block
31](#quotcxlentriesgrp-component-block)

[3.2 QuotEntryGrp component block 31](#quotentrygrp-component-block)

[3.3 QuotQualGrp component block 32](#quotqualgrp-component-block)

[3.4 QuotReqGrp component block 32](#quotreqgrp-component-block)

[3.5 QuotReqRjctGrp component block 32](#quotreqrjctgrp-component-block)

[3.6 QuotSetAckGrp component block 32](#quotsetackgrp-component-block)

[3.7 QuotSetGrp component block 32](#quotsetgrp-component-block)

[3.8 RFQReqGrp component block 32](#rfqreqgrp-component-block)

<span id="_Toc310938615" class="anchor"></span>Introduction

**This document is a general implementation guide for Crypto OTC
Liquidity Providers wishing to integrate to BAXTER’s “Crypto-RFQ” system
via its standard FIX Gateway.**

We have thrived to fully adhere and comply with the FIX Protocol
specification. You can always refer to the original FIX Protocol
specifications on <https://www.fixtrading.org/standards/> where general
FIX documentation can be downloaded. A subset of the FIX specification
version 5.0\_SP2 and the FIXT 1.1 has been implemented to grant you
electronic access to Crypto-RFQ.

To outline essential business element of this implementation, we have
highlighted in color particular paragraphs. We recommend that you pay
special attention to these elements and discuss them with us if you wish
to obtain further clarifications.

<span id="_Toc310938616" class="anchor"></span>Support and technical
help:

For support issues and questions, please contact us on: +44 24/7 722 06
02. You can e-Mail non urgent requests to <support@baxter-it.com>

####   
System Description

This section gives a general business description of what Crypto-RFQ is,
how it works and proposes several examples of how to encode correct
messages to operate with it.

##### Business Concept: Crypto-RFQ

Crypto-RFQ is a trading system that consists of a high performance
Electronic Trading host based on the BAXTER Technologies Ltd.
battle-tested Foreign Exchange PriceEngine core technology. The first
version of this system was commissioned in 2000 to power an FX
Derivatives quoting system. Many versions upgrades of this initial
infrastructure have been in operation uninterrupted with Tier1 and Tier2
Banks around the world.

The Crypto-RFQ implementation extends the core functions - initially
designed for Foreign Exchange – to Crypto Currencies. It allows
Liquidity Providers (LP’s) to participate in a Streaming Quote (a.k.a.
RFS) model to serve Institutional market participants.  
Conscious of the same risks and difficulties of providing liquidity in
Crypto as in Foreign Exchange, we have enabled both unconditionally
tradeable Quoting (for smaller sizes e.g. Retail Broker flow) as well as
“last-look” (for larger sizes e.g. OTC bloc trades).

<span id="_Toc310938619" class="anchor"></span>Offering liquidity:
Quotes and Mass Quotes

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

##### System capabilities & practical usage

The FIX Gateway implementation of Crypto-RFQ is configured to use two
different FIX sessions (installed on different ports):

**Quotation FIX session**: This session is used for the Quotation
dialogue (Requests and Quotes). No Orders or Executions should be sent
on this link. Sequence numbers are initialized every time a new
connection is initiated or if either side sends a sequence number reset
request.

Accepted messages on this session are:

\- SecurityListRequest System LP  
\- SecurityList System LP  
\- QuoteRequest System LP  
\- QuoteRequestReject System LP  
\- Quote System LP  
\- MassQuote System LP  
\- QuoteCancel System LP  
\- QuoteStatusReport System LP  
\- BusinessMessageReject System LP and System LP

**Execution FIX session:** this session is for Orders and Execution
dialogue. Trades are always sent back as Execution Report messages.
Quotes and Requests cannot be sent using this session.

Sequence numbers are started from 1 – Resetting them is the
responsibility of the LP, but we suggest to do this between once a day
and once a week (maximum allowed). When the client reconnects, it should
not use the reset flag in the logon message because it can cause message
loss in some circumstances. The Client should initiate sequence reset
procedure only after establishing a new connection, as described in the
general FIX 5.0\_SP2 specification.  
The Gateway stores sent messages (until msg. seq. reset) and actual
sequence numbers to satisfy possible resend requests.

Accepted message on this session are:  
\- NewOrderSingle System LP  
\- ExecutionReport System LP and System LP  
\- OrderStatusRequest System LP  
\- DontKnowTrade System LP  
\- ExecutionAcknowledgement System LP  
\- BusinessMessageReject System LP and System LP

##### Network connectivity to Crypto-RFQ and general session handling

The following schema demonstrates the flow of messages between BAXTER
Crypto-RFQ FIX gateway system and your LP Client application. In order
to connect to the system, a BAXTER System Username and Password must be
setup and issued to you. Once that is complete the LP’s application
should try connecting to:

> Quotation Gateway: IP XXX.XXX.XXX.XXX, port: YYYY
> 
> Execution Gateway: IP XXX.XXX.XXX.XXX, port: ZZZZ
> 
> TargetCompID: CryptoTest

![20111123\_xcde\_illustration\_top](media/image1.png)

When the testing phase will be completed satisfactorily for both sides,
a production set of parameters will be exchanged to allow access to the
live production trading host.

The current system supports TCP/IP connections and SSL security.  
The system must be configured for individual Institutions and bespoke
certificates must be exchanged to enable the use of SSL secured
connections. Other encryption are not supported by default but can be
looked at on request.

####   
Session Protocol – Fixt1.1

BAXTER’s Crypto-RFQ implementation use the FIXT1.1 Session Protocol
which is independent of the communications protocol used (X.25, asynch,
TCP/IP, etc.).

The session level is concerned with the delivery of data while the
application level defines business related data content. This
implementation conforms to the “FIX Session Protocol”. Please refer to
the appropriate version of the FIX Protocol Specification documentation
set found on the FIX website
https://www.fixtrading.org/standards/fixt/), we will only outline below
the exclusions to the supported tags in Fixt1.1.

The Gateway does not support routing to external systems
(DeliverToCompID etc.) neither the SubID and LocationID specifier. All
other fields are supported.  
BAXTER can provide you with an XML Data Dictionary to use as a validator
file if you use a QuickFIX implementation. Please contact our technical
support to request an up-to-date version.

####   
Messages common to both Gateways

Common to both the Quotation and Execution gateways are the Securities
information messages, and one Business-related message.

##### Securities related messages

<span id="_Toc227923274" class="anchor"></span>Security List Request

The Security List Request message is used by the Crypto-RFQ system to
get a list of the securities that the LP supports and is able to quote.

Subscription for security status will always be a snapshot (263=0),
specified in the SubscriptionRequestType\[263\] field on the message.

SecurityListRequestType\[559\] field can specify a filter criteria for
the request. Valid values are:  
1 - SecurityType and/or CFICode  
4 - All Securities

Currency\[15\] field can be used to request a list of all Securities
including a certain currency e.g. JPY could return USD/JPY; BTC/JPY and
ETH/JPY

The Security List Request message is used to return a list of securities
from the counterparty that match criteria provided on the request

<table>
<thead>
<tr class="header">
<th>Security​List​Request</th>
<th></th>
<th></th>
<th></th>
<th></th>
<th></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><blockquote>
<p>Tag</p>
</blockquote></td>
<td><blockquote>
<p>Name</p>
</blockquote></td>
<td>Req FIX</td>
<td><blockquote>
<p>Description</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><em>Standard​Header</em></td>
<td>Y</td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td>320</td>
<td><blockquote>
<p>Security​Req​ID</p>
</blockquote></td>
<td>Y</td>
<td><blockquote>
<p>Unique ID of a Security Definition Request.</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td>559</td>
<td><blockquote>
<p>Security​List​Request​Type</p>
</blockquote></td>
<td>Y</td>
<td><blockquote>
<p>Type of Security List Request being made</p>
<p>1 = SecurityType and/or CFICode</p>
<p>4 = All Securities</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td>1470</td>
<td><blockquote>
<p>Security​List​Type</p>
</blockquote></td>
<td></td>
<td><blockquote>
<p>Indentifies a list type</p>
<p>2 = Trading List</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td>1301</td>
<td><blockquote>
<p>Market​ID</p>
</blockquote></td>
<td></td>
<td><blockquote>
<p>Identifies the market which lists and trades the instrument.</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td>15</td>
<td><blockquote>
<p>Currency</p>
</blockquote></td>
<td></td>
<td><blockquote>
<p>Identifies currency used for Qty. Absence of this field is interpreted as the default (base or left side of the pair). It is recommended that systems provide this currency value to avoid confusion.</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td>58</td>
<td><blockquote>
<p>Text</p>
</blockquote></td>
<td></td>
<td><blockquote>
<p>Comment, instructions, or other identifying information.</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td>263</td>
<td><blockquote>
<p>Subscription​Request​Type</p>
</blockquote></td>
<td></td>
<td><blockquote>
<p>Subscribe or unsubscribe for security status to security specified in request.</p>
<p>0 = Snapshot</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><em>Standard​Trailer</em></td>
<td>Y</td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td></td>
<td></td>
<td></td>
<td>Security​List​Request</td>
<td></td>
<td></td>
</tr>
</tbody>
</table>

<span id="_Toc310938632" class="anchor"></span>Security List

The Security List message is used by the LP to return a list of
securities that matches the criteria specified in the Security List
Request.

The Security List message is used to return a list of securities that
matches the criteria specified in a Security List Request.

<table>
<thead>
<tr class="header">
<th>Security​List</th>
<th></th>
<th></th>
<th></th>
<th></th>
<th></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><blockquote>
<p>Tag</p>
</blockquote></td>
<td><blockquote>
<p>Name</p>
</blockquote></td>
<td>Req FIX</td>
<td><blockquote>
<p>Description</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><em>Standard​Header</em></td>
<td>Y</td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td>964</td>
<td><blockquote>
<p>Security​Report​ID</p>
</blockquote></td>
<td></td>
<td><blockquote>
<p>Identifies a Security List message.</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td>1465</td>
<td><blockquote>
<p>Security​List​ID</p>
</blockquote></td>
<td></td>
<td><blockquote>
<p>Identifies a specific Security List Entry</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td>1470</td>
<td><blockquote>
<p>Security​List​Type</p>
</blockquote></td>
<td></td>
<td><blockquote>
<p>Identifies a list type</p>
<p>2 = Trading List</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td>560</td>
<td><blockquote>
<p>Security​Request​Result</p>
</blockquote></td>
<td></td>
<td><blockquote>
<p>Result of the Security Request identified by the SecurityReqID</p>
<p>1 = Invalid or unsupported request</p>
<p>2 = No instruments found that match selection criteria</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td>60</td>
<td><blockquote>
<p>Transact​Time</p>
</blockquote></td>
<td></td>
<td><blockquote>
<p>Timestamp when the business transaction represented by the message occurred.</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td>393</td>
<td><blockquote>
<p>Tot​No​Related​Sym</p>
</blockquote></td>
<td></td>
<td><blockquote>
<p>Used to indicate the total number of securities being returned for this request. Used in the event that message fragmentation is required.</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td>1301</td>
<td><blockquote>
<p>Market​ID</p>
</blockquote></td>
<td></td>
<td><blockquote>
<p>Identifies the market which lists and trades the instrument.</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td>146</td>
<td><blockquote>
<p>No​Related​Sym</p>
</blockquote></td>
<td></td>
<td><blockquote>
<p>Specifies the number of repeating symbols (instruments) specified</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td></td>
<td><blockquote>
<p>55</p>
</blockquote></td>
<td><blockquote>
<p>Symbol</p>
</blockquote></td>
<td></td>
<td><p>Common, "human understood" representation of the security. SecurityID value can be specified if no symbol exists (e.g. non-exchange traded Collective Investment Vehicles)</p>
<p>Use "[N/A]" for products which do not have a symbol.</p></td>
<td></td>
</tr>
<tr class="even">
<td></td>
<td><blockquote>
<p>167</p>
</blockquote></td>
<td><blockquote>
<p>Security​Type</p>
</blockquote></td>
<td></td>
<td><p>It is recommended that CFICode be used instead of SecurityType for non-Fixed Income instruments.</p>
<p>Required for Fixed Income. Refer to Volume 7 - Fixed Income</p>
<p>Futures and Options should be specified using the CFICode[461] field instead of SecurityType[167] (Refer to Volume 7 - Recommendations and Guidelines for Futures and Options Markets.)</p>
<p>CASH = Cash</p>
<p>FXFWD = FX Forward</p>
<p>FXSPOT = FX Spot</p>
<p>FXSWAP = FX Swap</p>
<p>NONE = No Security Type</p></td>
<td></td>
</tr>
<tr class="odd">
<td></td>
<td><blockquote>
<p>969</p>
</blockquote></td>
<td><blockquote>
<p>Min​Price​Increment</p>
</blockquote></td>
<td></td>
<td>Minimum price increment for the instrument. Could also be used to represent tick value.</td>
<td></td>
</tr>
<tr class="even">
<td></td>
<td><blockquote>
<p>15</p>
</blockquote></td>
<td><blockquote>
<p>Currency</p>
</blockquote></td>
<td></td>
<td>Identifies currency used for Qty. Absence of this field is interpreted as the default (base or left side of the pair). It is recommended that systems provide this currency value to avoid confusion.</td>
<td></td>
</tr>
<tr class="odd">
<td></td>
<td><blockquote>
<p>58</p>
</blockquote></td>
<td><blockquote>
<p>Text</p>
</blockquote></td>
<td></td>
<td>Comment, instructions, or other identifying information.</td>
<td></td>
</tr>
<tr class="even">
<td><em>Standard​Trailer</em></td>
<td>Y</td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td></td>
<td></td>
<td></td>
<td>Security​List</td>
<td></td>
<td></td>
</tr>
</tbody>
</table>

##### Business Message

<span id="_Toc310938636" class="anchor"></span>Business Message Reject

The Business Message Reject message can reject an application-level
message which fulfills session-level rules and cannot be rejected via
any other means. Note if the message fails a session-level rule (e.g.
body length is incorrect), a session-level Reject message will be issued
by Crypto-RFQ.

Scenarios for Business Message Reject:

Whenever possible, The System will describe the cause of the failure in
the Text field (e.g. “Unknown Symbol: XYZ”).

<span id="_Toc298836192" class="anchor"></span>The business message
reject format is as follows:

The Business Message Reject message can reject an application-level
message which fulfills session-level rules and cannot be rejected via
any other means. Note if the message fails a session-level rule (e.g.
body length is incorrect), a session-level Reject message should be
issued.

<table>
<thead>
<tr class="header">
<th>Business​Message​Reject</th>
<th></th>
<th></th>
<th></th>
<th></th>
<th></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><blockquote>
<p>Tag</p>
</blockquote></td>
<td><blockquote>
<p>Name</p>
</blockquote></td>
<td>Req FIX</td>
<td><blockquote>
<p>Description</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><em>Standard​Header</em></td>
<td>Y</td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td>45</td>
<td><blockquote>
<p>Ref​Seq​Num</p>
</blockquote></td>
<td></td>
<td><blockquote>
<p>MsgSeqNum of rejected message</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td>372</td>
<td><blockquote>
<p>Ref​Msg​Type</p>
</blockquote></td>
<td>Y</td>
<td><blockquote>
<p>The MsgType of the FIX message being referenced.</p>
<p>0 = Heartbeat</p>
<p>1 = TestRequest</p>
<p>2 = ResendRequest</p>
<p>3 = Reject</p>
<p>4 = SequenceReset</p>
<p>5 = Logout</p>
<p>8 = ExecutionReport</p>
<p>A = Logon</p>
<p>AG = QuoteRequestReject</p>
<p>AI = QuoteStatusReport</p>
<p>AJ = QuoteResponse</p>
<p>BN = ExecutionAcknowledgement</p>
<p>D = NewOrderSingle</p>
<p>Q = DontKnowTrade</p>
<p>R = QuoteRequest</p>
<p>S = Quote</p>
<p>Z = QuoteCancel</p>
<p>a = QuoteStatusRequest</p>
<p>b = MassQuoteAcknowledgement</p>
<p>i = MassQuote</p>
<p>j = BusinessMessageReject</p>
<p>x = SecurityListRequest</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td>380</td>
<td><blockquote>
<p>Business​Reject​Reason</p>
</blockquote></td>
<td>Y</td>
<td><blockquote>
<p>Code to identify reason for a Business Message Reject message.</p>
<p>0 = Other</p>
<p>1 = Unknown ID</p>
<p>2 = Unknown Security</p>
<p>3 = Unsupported Message Type</p>
<p>4 = Application not available</p>
<p>5 = Conditionally required field missing</p>
<p>18 = Invalid price increment</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><em>Standard​Trailer</em></td>
<td>Y</td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td></td>
<td></td>
<td></td>
<td>Business​Message​Reject</td>
<td></td>
<td></td>
</tr>
</tbody>
</table>

####   
 

#### Execution Gateway (EG)

This Gateway is intended for Orders and Execution Reports. It is kept
separate from the Quoting session to keep it with lower traffic and
lower latency.

Messages supported are:

##### Single Orders handling

<span id="_Toc298836175" class="anchor"></span>New Order – Single
Crypto-RFQ LP

The new order message type is used to electronically submit orders to
LPs for “Last-look” execution. Orders can be submitted with special
instructions. Execution instructions contain explicit directions as to
how the order can be executed (see ExecInst field).

The format for the new order message is as follows:

The new order message type is used by exchange, ECN or system to
transmit an Order to a Last-look LP.

<table>
<thead>
<tr class="header">
<th>New​Order​Single</th>
<th></th>
<th></th>
<th></th>
<th></th>
<th></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><blockquote>
<p>Tag</p>
</blockquote></td>
<td><blockquote>
<p>Name</p>
</blockquote></td>
<td>Req FIX</td>
<td><blockquote>
<p>Description</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><em>Standard​Header</em></td>
<td>Y</td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td>11</td>
<td><blockquote>
<p>Cl​Ord​ID</p>
</blockquote></td>
<td>Y</td>
<td><blockquote>
<p>Unique identifier of the order as assigned by institution or by the intermediary (CIV term, not a hub/service bureau) with closest association with the investor.</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td>453</td>
<td><blockquote>
<p>No​Party​IDs</p>
</blockquote></td>
<td></td>
<td><blockquote>
<p>Repeating group below should contain unique combinations of PartyID, PartyIDSource, and PartyRole</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td></td>
<td><blockquote>
<p>448</p>
</blockquote></td>
<td><blockquote>
<p>Party​ID</p>
</blockquote></td>
<td></td>
<td>Used to identify source of PartyID. Required if PartyIDSource is specified. Required if NoPartyIDs &gt; 0.</td>
<td></td>
</tr>
<tr class="even">
<td></td>
<td><blockquote>
<p>452</p>
</blockquote></td>
<td><blockquote>
<p>Party​Role</p>
</blockquote></td>
<td></td>
<td><p>Identifies the type of PartyID (e.g. Executing Broker). Required if NoPartyIDs &gt; 0.</p>
<p>1 = Executing Firm (formerly FIX 4.2 ExecBroker)</p>
<p>3 = Client ID (formerly FIX 4.2 ClientID)</p>
<p>4 = Clearing Firm (formerly FIX 4.2 ClearingFirm)</p>
<p>16 = Executing System</p>
<p>21 = Clearing Organization</p>
<p>22 = Exchange</p>
<p>28 = Custodian</p>
<p>35 = Liquidity provider</p>
<p>49 = Asset Manager</p>
<p>56 = Acceptable Counterparty</p>
<p>66 = Market Maker</p>
<p>67 = Investment Firm</p>
<p>73 = Execution Venue</p>
<p>75 = Location ID</p>
<p>76 = Desk ID</p>
<p>79 = Prime Broker providing General Trade Services</p>
<p>83 = Clearing Account</p>
<p>84 = Acceptable Settling Counterparty</p></td>
<td></td>
</tr>
<tr class="odd">
<td></td>
<td><blockquote>
<p>802</p>
</blockquote></td>
<td><blockquote>
<p>No​Party​Sub​IDs</p>
</blockquote></td>
<td></td>
<td>Number of PartySubID (523)and PartySubIDType (803) entries</td>
<td></td>
</tr>
<tr class="even">
<td></td>
<td><blockquote>
<p>523</p>
</blockquote></td>
<td><blockquote>
<p>Party​Sub​ID</p>
</blockquote></td>
<td></td>
<td>Sub-identifier (e.g. Clearing Account for PartyRole (452)=Clearing Firm, Locate ID # for PartyRole=Locate/Lending Firm, etc). Not required when using PartyID (448), PartyIDSource (447), and PartyRole.</td>
<td></td>
</tr>
<tr class="odd">
<td></td>
<td><blockquote>
<p>803</p>
</blockquote></td>
<td><blockquote>
<p>Party​Sub​IDType</p>
</blockquote></td>
<td></td>
<td><p>Type of PartySubID (523) value</p>
<p>4000+ = Reserved and available for bi-laterally agreed upon user defined values</p>
<p>1 = Firm</p>
<p>2 = Person</p>
<p>3 = System</p>
<p>5 = Full legal name of firm</p>
<p>13 = Regulatory status (for confirmation purposes)</p>
<p>28 = Market maker</p>
<p>29 = Eligible counterparty</p>
<p>30 = Professional client</p>
<p>32 = Execution venue</p></td>
<td></td>
</tr>
<tr class="even">
<td>75</td>
<td><blockquote>
<p>Trade​Date</p>
</blockquote></td>
<td>Y</td>
<td><blockquote>
<p>Indicates date of trade referenced in this message in YYYYMMDD format. Note that Dateline is 5pm New York (all year) local time.</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td>63</td>
<td><blockquote>
<p>Settl​Type</p>
</blockquote></td>
<td></td>
<td><blockquote>
<p>For NDFs either SettlType or SettlDate should be specified.</p>
<p>0 = Regular / FX Spot settlement (T+1 or T+2 depending on currency)</p>
<p>1 = Cash (TOD / T+0)</p>
<p>2 = Next Day (TOM / T+1)</p>
<p>B = Broken date - for FX expressing non-standard tenor, SettlDate (64) must be specified</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td>64</td>
<td><blockquote>
<p>Settl​Date</p>
</blockquote></td>
<td></td>
<td><blockquote>
<p>Takes precedence over SettlType value and conditionally required/omitted for specific SettlType values.</p>
<p>For NDFs either SettlType or SettlDate should be specified.</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td>544</td>
<td><blockquote>
<p>Cash​Margin</p>
</blockquote></td>
<td></td>
<td><blockquote>
<p>Identifies whether an order is a margin order or a non-margin order. This is primarily used when sending orders to Japanese exchanges to indicate sell margin or buy to cover. The same tag could be assigned also by buy-side to indicate the intent to sell or buy margin and the sell-side to accept or reject (base on some validation criteria) the margin request.</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td>18</td>
<td><blockquote>
<p>Exec​Inst</p>
</blockquote></td>
<td></td>
<td><blockquote>
<p>Can contain multiple instructions, space delimited. If OrdType=P, exactly one of the following values (ExecInst = L, R, M, P, O, T, W, a, d) must be specified.</p>
<p>G = All or none - AON</p>
<p>h = External Routing Not Allowed</p>
<p>j = Single execution requested for block trade</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td>110</td>
<td><blockquote>
<p>Min​Qty</p>
</blockquote></td>
<td></td>
<td><blockquote>
<p>Minimum quantity of an order to be executed.</p>
<p>(Prior to FIX 4.2 this field was of type int)</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td>55</td>
<td><blockquote>
<p>Symbol</p>
</blockquote></td>
<td></td>
<td><blockquote>
<p>Common, "human understood" representation of the security. SecurityID value can be specified if no symbol exists (e.g. non-exchange traded Collective Investment Vehicles)</p>
<p>Use "[N/A]" for products which do not have a symbol.</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td>167</td>
<td><blockquote>
<p>Security​Type</p>
</blockquote></td>
<td></td>
<td><blockquote>
<p>It is recommended that CFICode be used instead of SecurityType for non-Fixed Income instruments.</p>
<p>Required for Fixed Income. Refer to Volume 7 - Fixed Income</p>
<p>Futures and Options should be specified using the CFICode[461] field instead of SecurityType[167] (Refer to Volume 7 - Recommendations and Guidelines for Futures and Options Markets.)</p>
<p>CASH = Cash</p>
<p>FXFWD = FX Forward</p>
<p>FXSPOT = FX Spot</p>
<p>FXSWAP = FX Swap</p>
<p>NONE = No Security Type</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td>969</td>
<td><blockquote>
<p>Min​Price​Increment</p>
</blockquote></td>
<td></td>
<td><blockquote>
<p>Minimum price increment for the instrument. Could also be used to represent tick value.</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td>54</td>
<td><blockquote>
<p>Side</p>
</blockquote></td>
<td>Y</td>
<td><blockquote>
<p>Side of order (see Volume : "Glossary" for value definitions)</p>
<p>1 = Buy</p>
<p>2 = Sell</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td>60</td>
<td><blockquote>
<p>Transact​Time</p>
</blockquote></td>
<td>Y</td>
<td><blockquote>
<p>Time this order request was initiated/released by the trader, trading system, or intermediary.</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td>38</td>
<td><blockquote>
<p>Order​Qty</p>
</blockquote></td>
<td>Y</td>
<td><blockquote>
<p>One of CashOrderQty, OrderQty, or (for CIV only) OrderPercent is required. Note that unless otherwise specified, only one of CashOrderQty, OrderQty, or OrderPercent should be specified.</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td>40</td>
<td><blockquote>
<p>Ord​Type</p>
</blockquote></td>
<td>Y</td>
<td><blockquote>
<p>Type of Order that generated that fill.</p>
<p>1 = Market</p>
<p>2 = Limit</p>
<p>D = Previously Quoted</p>
<p>G = Forex Swap</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td>44</td>
<td><blockquote>
<p>Price</p>
</blockquote></td>
<td>Y</td>
<td><blockquote>
<p>Required for limit OrdTypes. For F/X orders, should be the "all-in" rate (spot rate adjusted for forward points). Can be used to specify a limit price for a pegged order, previously indicated, etc.</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td>15</td>
<td><blockquote>
<p>Currency</p>
</blockquote></td>
<td></td>
<td><blockquote>
<p>Identifies currency used for Qty. Absence of this field is interpreted as the default (base or left side of the pair). It is recommended that systems provide this currency value to avoid confusion.</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td>117</td>
<td><blockquote>
<p>Quote​ID</p>
</blockquote></td>
<td></td>
<td><blockquote>
<p>Required for Previously Quoted Orders (OrdType=D)</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td>59</td>
<td><blockquote>
<p>Time​In​Force</p>
</blockquote></td>
<td></td>
<td><blockquote>
<p>Absence of this field indicates Day order</p>
<p>3 = Immediate Or Cancel (IOC)</p>
<p>4 = Fill Or Kill (FOK)</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td>775</td>
<td><blockquote>
<p>Booking​Type</p>
</blockquote></td>
<td></td>
<td><blockquote>
<p>Method for booking out this order. Used when notifying a broker that an order to be settled by that broker is to be booked out as an OTC derivative (e.g. CFD or similar). Absence of this field implies regular booking.</p>
<p>0 = Regular booking (Cash)</p>
<p>1 = CFD (Contract for difference)</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td>58</td>
<td><blockquote>
<p>Text</p>
</blockquote></td>
<td></td>
<td><blockquote>
<p>Free format text string</p>
<p>Can be used to elaborate on the reject reason</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td>193</td>
<td><blockquote>
<p>Settl​Date2</p>
</blockquote></td>
<td></td>
<td><blockquote>
<p>Can be used with OrdType = "Forex - Swap" to specify the "value date" for the future portion of a F/X swap.</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td>1028</td>
<td><blockquote>
<p>Manual​Order​Indicator</p>
</blockquote></td>
<td></td>
<td><blockquote>
<p>Indicates if the order was initially received manually (as opposed to electronically)</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td>1029</td>
<td><blockquote>
<p>Cust​Directed​Order</p>
</blockquote></td>
<td></td>
<td><blockquote>
<p>Indicates if the customer directed this order to a specific execution venue "Y" or not "N".</p>
<p>A default of "N" customer did not direct this order should be used in the case where the information is both missing and essential.</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><em>Standard​Trailer</em></td>
<td>Y</td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td></td>
<td></td>
<td></td>
<td>New​Order​Single</td>
<td></td>
<td></td>
</tr>
</tbody>
</table>

<span id="_Toc513372770" class="anchor"></span>Order Status Request:
Crypto-RFQ LP

The order status request message is used by the System to ask the LP for
the status of an order previously sent to him. (See "[Order State Change
Matrices](#OrderStateChangeMatrices)" in the general FIX documentation
for examples of usage of this message.)

The format of the order status request message is:

The order status request message is used by the institution to generate
an order status message back from the broker.

<table>
<thead>
<tr class="header">
<th>Order​Status​Request</th>
<th></th>
<th></th>
<th></th>
<th></th>
<th></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><blockquote>
<p>Tag</p>
</blockquote></td>
<td><blockquote>
<p>Name</p>
</blockquote></td>
<td>Req FIX</td>
<td><blockquote>
<p>Description</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td></td>
<td></td>
<td></td>
<td>Order​Status​Request</td>
<td></td>
<td></td>
</tr>
</tbody>
</table>

<span id="_Toc310938657" class="anchor"></span>Execution Report: System
LP (for Tradeable Quotes), LP System (for Indicative Quotes)

The execution report message is used for:

  - LP to relay an Order status information in response to a request

  - LP to immediately relay fill or reject information on received
    Orders

  - System to notify LP of an execution on a tradeable quote

Each execution report contains two fields which are used to communicate
both the current state of the order (OrdStatus) and the purpose of this
specific message (ExecType).

The OrdStatus is used to convey the current state of the order. If an
order simultaneously exists in more than one state, the value with
highest precedence is the value that is reported in the OrdStatus field.
The order statuses are as follows (in highest to lowest precedence):

<table>
<thead>
<tr class="header">
<th>Precedence</th>
<th>OrdStatus</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>7</td>
<td>Filled</td>
<td>Order completely filled, no remaining quantity</td>
</tr>
<tr class="even">
<td>4</td>
<td>Canceled</td>
<td>Canceled order with or without executions</td>
</tr>
<tr class="odd">
<td>4</td>
<td>Expired</td>
<td>Order has been canceled in LP’s system due to time in force instructions.<br />
<span class="underline">Note</span>: Fill or Kill and IoC (Immediate or Cancel) orders have “canceled” as terminal order state.</td>
</tr>
<tr class="even">
<td>3</td>
<td>Partially Filled</td>
<td>Outstanding order with executions and remaining quantity</td>
</tr>
<tr class="odd">
<td>2</td>
<td>Rejected</td>
<td>Order has been rejected by LP.</td>
</tr>
</tbody>
</table>

<span class="underline">  
Note</span>: In FIX, the OrderQty, CumQty, LeavesQty, and AvgPx fields
are calculated to reflect the cumulative result of all versions of an
order, this rule does not apply for Quotes.

Communication of information about a new fill is via the Execution
report with ExecType = F (Trade - partial fill or fill).

The field ClOrdID is the identification number that the User has passed
to the Trading System. The OrderID field is populated with a Trading
System generated order identification number.

Executions on “Tradeable Quotes” are made by the Trading System and
communicated to the LP via an Execution Report. The message format is as
follows:

The execution report message is used to:

1\. confirm changes to an existing order (i.e. accept cancel and replace
requests)

2\. relay order status information

3\. relay fill information on working orders

4\. relay fill information on tradeable quotes

5\. reject orders

<table>
<thead>
<tr class="header">
<th>Execution​Report</th>
<th></th>
<th></th>
<th></th>
<th></th>
<th></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><blockquote>
<p>Tag</p>
</blockquote></td>
<td><blockquote>
<p>Name</p>
</blockquote></td>
<td>Req FIX</td>
<td><blockquote>
<p>Description</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><em>Standard​Header</em></td>
<td>Y</td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td>37</td>
<td><blockquote>
<p>Order​ID</p>
</blockquote></td>
<td>Y</td>
<td><blockquote>
<p>OrderID is required to be unique for each chain of orders.</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td>526</td>
<td><blockquote>
<p>Secondary​Cl​Ord​ID</p>
</blockquote></td>
<td>Y</td>
<td><blockquote>
<p>In the case of quotes can be mapped to:</p>
<p>- QuoteID(117) of a single Quote</p>
<p>- QuoteEntryID(299) of a Mass Quote.</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td>11</td>
<td><blockquote>
<p>Cl​Ord​ID</p>
</blockquote></td>
<td>Y</td>
<td><blockquote>
<p>Required when referring to orders that were electronically submitted over FIX or otherwise assigned a ClOrdID(11).</p>
<p>In the case of quotes can be mapped to:</p>
<p>- QuoteMsgID(1166) of a single Quote</p>
<p>- QuoteID(117) of a Mass Quote.</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td>17</td>
<td><blockquote>
<p>Exec​ID</p>
</blockquote></td>
<td>Y</td>
<td><blockquote>
<p>Unique identifier of execution message as assigned by sell-side (broker, exchange, ECN) (will be 0 (zero) forExecType=I (Order Status)).</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td>150</td>
<td><blockquote>
<p>Exec​Type</p>
</blockquote></td>
<td>Y</td>
<td><blockquote>
<p>Describes the purpose of the execution report.</p>
<p>4 = Canceled</p>
<p>8 = Rejected</p>
<p>F = Trade (partial fill or fill)</p>
<p>I = Order Status</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td>39</td>
<td><blockquote>
<p>Ord​Status</p>
</blockquote></td>
<td>Y</td>
<td><blockquote>
<p>Describes the current state of a CHAIN of orders, same scope as OrderQty, CumQty, LeavesQty, and AvgPx</p>
<p>1 = Partially filled</p>
<p>2 = Filled</p>
<p>4 = Canceled</p>
<p>8 = Rejected</p>
<p>C = Expired</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td>1</td>
<td><blockquote>
<p>Account</p>
</blockquote></td>
<td></td>
<td><blockquote>
<p>Required for executions against electronically submitted orders which were assigned an account by the institution or intermediary</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td>63</td>
<td><blockquote>
<p>Settl​Type</p>
</blockquote></td>
<td></td>
<td><blockquote>
<p>Indicates order settlement period. If present, SettlDate (64) overrides this field. If both SettlType (63) and SettDate (64) are omitted, the default for SettlType (63) is 0 (Regular)</p>
<p>Regular is defined as the default settlement period for the particular security.</p>
<p>Additionally the following patterns may be uses as well as enum values</p>
<p>Dx = FX tenor expression for "days", e.g. "D5", where "x" is any integer &gt; 0</p>
<p>Wx = FX tenor expression for "weeks", e.g. "W13", where "x" is any integer &gt; 0</p>
<p>Noted that tenors expressed using Dx, and Wx values do not denote business days, but calendar days.</p>
<p>0 = Regular / FX Spot settlement (T+1 or T+2 depending on currency)</p>
<p>1 = Cash (TOD / T+0)</p>
<p>2 = Next Day (TOM / T+1)</p>
<p>B = Broken date - for FX expressing non-standard tenor, SettlDate (64) must be specified</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td>64</td>
<td><blockquote>
<p>Settl​Date</p>
</blockquote></td>
<td></td>
<td><blockquote>
<p>Takes precedence over SettlType value and conditionally required/omitted for specific SettleType values.</p>
<p>Required for NDFs to specify the "value date".</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td>55</td>
<td><blockquote>
<p>Symbol</p>
</blockquote></td>
<td></td>
<td><blockquote>
<p>Common, "human understood" representation of the security. SecurityID value can be specified if no symbol exists (e.g. non-exchange traded Collective Investment Vehicles)</p>
<p>Use "[N/A]" for products which do not have a symbol.</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td>167</td>
<td><blockquote>
<p>Security​Type</p>
</blockquote></td>
<td></td>
<td><blockquote>
<p>It is recommended that CFICode be used instead of SecurityType for non-Fixed Income instruments.</p>
<p>Required for Fixed Income. Refer to Volume 7 - Fixed Income</p>
<p>Futures and Options should be specified using the CFICode[461] field instead of SecurityType[167] (Refer to Volume 7 - Recommendations and Guidelines for Futures and Options Markets.)</p>
<p>CASH = Cash</p>
<p>FXFWD = FX Forward</p>
<p>FXSPOT = FX Spot</p>
<p>FXSWAP = FX Swap</p>
<p>NONE = No Security Type</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td>969</td>
<td><blockquote>
<p>Min​Price​Increment</p>
</blockquote></td>
<td></td>
<td><blockquote>
<p>Minimum price increment for the instrument. Could also be used to represent tick value.</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td>54</td>
<td><blockquote>
<p>Side</p>
</blockquote></td>
<td>Y</td>
<td><blockquote>
<p>Side of order (see Volume : "Glossary" for value definitions)</p>
<p>1 = Buy</p>
<p>2 = Sell</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td>40</td>
<td><blockquote>
<p>Ord​Type</p>
</blockquote></td>
<td></td>
<td><blockquote>
<p>Type of Order that generated that fill.</p>
<p>1 = Market</p>
<p>2 = Limit</p>
<p>D = Previously Quoted</p>
<p>G = Forex Swap</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td>44</td>
<td><blockquote>
<p>Price</p>
</blockquote></td>
<td></td>
<td><blockquote>
<p>Required if specified on the order</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td>15</td>
<td><blockquote>
<p>Currency</p>
</blockquote></td>
<td></td>
<td><blockquote>
<p>Identifies currency used for Qty. Absence of this field is interpreted as the default (base or left side of the pair). It is recommended that systems provide this currency value to avoid confusion.</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td>18</td>
<td><blockquote>
<p>Exec​Inst</p>
</blockquote></td>
<td></td>
<td><blockquote>
<p>Can contain multiple instructions, space delimited.</p>
<p>G = All or none - AON</p>
<p>h = External Routing Not Allowed</p>
<p>j = Single execution requested for block trade</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td>32</td>
<td><blockquote>
<p>Last​Qty</p>
</blockquote></td>
<td>Y</td>
<td><blockquote>
<p>Quantity (e.g. shares) bought/sold on this (last) fill. Required if ExecType = Trade or Trade Correct.</p>
<p>If ExecType=Stopped, represents the quantity stopped/guaranteed/protected for.</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td>1071</td>
<td><blockquote>
<p>Last​Swap​Points</p>
</blockquote></td>
<td></td>
<td><blockquote>
<p>Optionally used when ExecType = Trade or Trade Correct and is a FX Swap trade. Used to express the swap points for the swap trade event.</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td>31</td>
<td><blockquote>
<p>Last​Px</p>
</blockquote></td>
<td>Y</td>
<td><blockquote>
<p>Price of this (last) fill. Required if ExecType = Trade or Trade Correct.</p>
<p>Should represent the "all-in" (LastSpotRate + LastForwardPoints) rate for F/X orders. ).</p>
<p>If ExecType=Stopped, represents the price stopped/guaranteed/protected at.</p>
<p>Not required for FX Swap when ExecType = Trade or Trade Correct as there is no "all-in" rate that applies to both legs of the FX Swap.</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td>194</td>
<td><blockquote>
<p>Last​Spot​Rate</p>
</blockquote></td>
<td></td>
<td><blockquote>
<p>Applicable for F/X orders</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td>195</td>
<td><blockquote>
<p>Last​Forward​Points</p>
</blockquote></td>
<td></td>
<td><blockquote>
<p>Applicable for F/X orders</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td>151</td>
<td><blockquote>
<p>Leaves​Qty</p>
</blockquote></td>
<td>Y</td>
<td><blockquote>
<p>Quantity open for further execution. If the OrdStatus is Canceled, DoneForTheDay, Expired, Calculated, or Rejected (in which case the order is no longer active) then LeavesQty could be 0, otherwise LeavesQty = OrderQty - CumQty.</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td>14</td>
<td><blockquote>
<p>Cum​Qty</p>
</blockquote></td>
<td>Y</td>
<td><blockquote>
<p>Currently executed quantity for chain of orders.</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td>6</td>
<td><blockquote>
<p>Avg​Px</p>
</blockquote></td>
<td></td>
<td><blockquote>
<p>Not required for markets where average price is not calculated by the market.</p>
<p>Conditionally required otherwise.</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td>75</td>
<td><blockquote>
<p>Trade​Date</p>
</blockquote></td>
<td>Y</td>
<td><blockquote>
<p>Used when reporting other than current day trades.</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td>60</td>
<td><blockquote>
<p>Transact​Time</p>
</blockquote></td>
<td>Y</td>
<td><blockquote>
<p>Time the transaction represented by this ExecutionReport occurred</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td>12</td>
<td><blockquote>
<p>Commission</p>
</blockquote></td>
<td></td>
<td><blockquote>
<p>Commission of exchange, ECN or system.</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td>479</td>
<td><blockquote>
<p>Comm​Currency</p>
</blockquote></td>
<td></td>
<td><blockquote>
<p>Specifies currency to be use for Commission (12) if the Commission currency is different from the Deal Currency - see "Appendix 6-A; Valid Currency Codes".</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td>775</td>
<td><blockquote>
<p>Booking​Type</p>
</blockquote></td>
<td></td>
<td><blockquote>
<p>Method for booking out this order. Used when notifying a broker that an order to be settled by that broker is to be booked out as an OTC derivative (e.g. CFD or similar). Absence of this field implies regular booking.</p>
<p>0 = Regular booking (Cash)</p>
<p>1 = CFD (Contract for difference)</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td>58</td>
<td><blockquote>
<p>Text</p>
</blockquote></td>
<td></td>
<td><blockquote>
<p>Free format text string</p>
<p>Can be used to elaborate on the reject reason</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td>193</td>
<td><blockquote>
<p>Settl​Date2</p>
</blockquote></td>
<td></td>
<td><blockquote>
<p>Can be used with OrdType = "Forex - Swap" to specify the "value date" for the future portion of a F/X swap.</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td>1028</td>
<td><blockquote>
<p>Manual​Order​Indicator</p>
</blockquote></td>
<td></td>
<td><blockquote>
<p>Indicates if the order was initially received manually (as opposed to electronically)</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><em>Standard​Trailer</em></td>
<td>Y</td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td></td>
<td></td>
<td></td>
<td>Execution​Report</td>
<td></td>
<td></td>
</tr>
</tbody>
</table>

<span id="_Toc310938658" class="anchor"></span>Executions on “Indicative
Quotes” are made by the LP and communicated back to the Trading System
(and forwarded to the User) via an Execution Report. The message format
is as follows:

\=\> To simplify understanding, we only show the fields that are
different from the above message…

Don’t Know Trade (DK): LP System and System LP

The Don’t Know Trade (DK) message notifies the other side that an
electronically received execution report is not recognised. In
Crypto-RFQ, this message CANNOT be used to reject executed trades:
Orders and Tradeable Quotes are unconditionally tradeable.  
If an Order Execution message (Execution Report with LastQty\>0 and
OrdStatus=1 or 2) does not match an existing order, this message is used
to notify of a potential problem that needs offline resolution.

The Don’t Know Trade (DK) format is as follows:

##### 

##### Requesting QUOTES

Via the Quoting Gateway, Crypto-RFQ allows LP to provide solicited and
unsolicited Quotes to the market.

Two business models are available:

  - Tradeable quoting – Unconditionally tradable quotes. Quotes may be
    issued in response to a Quote Request or unsolicited. Adapted for
    streaming smaller size markets continuously.

  - Indicative quoting – Used to show a market as an intention to trade,
    but requiring the confirmation of the LP to complete a fill (in
    effect providing a “last look” opportunity). Adapted to stream
    temporarily (1-3mn) markets privately in larger sizes.

The quotation messages fall into two sub-categories – those used for
quoting single or two-sided Quotes, and those used to quote multi
laddered quotes (1 message carries multiple Bid/Ask prices and sizes) -
‘Mass quoting’.

<span id="_Toc227923178" class="anchor"></span>

Quote Request

The quote request message is used by the Trading System for initiating a
stream of unconditionally tradeable Quotes (typically without ExpireTime
i.e. all day+) or for getting a short-lived Indicative market in a size
larger than the stream. This message is commonly referred to as a
Request For Quote or Request For Stream (RFQ/RFS).

<span class="underline">Note</span>: typically a Tradeable Quote Stream
would be initiated at the start of a session for all Instruments
available and in various sizes if the LP supports laddered quotes. In
addition – and without interrupting the existing streams – single
specific sized Private Indicative Quotes would be requested to
accommodate OTC trades on short-lived requests.

A Quote Request message can be used to request Quotes on a single or
multiple Instruments. The initial Quote Request message will generally
contain all supported securities.

Quotes must be requested for a specific quantity (side is optional). If
OrderQty and Side are absent, a market-style quote (bid/size X
offer/size) will be returned at the discretion of the LP.

System will indicate the time validity desired for the Quotes, but
maximum validity for <span class="underline">Indicative</span> RFQs will
be 3 minutes. Indicative RFQ’s are automatically cancelled passed that
Validity, or when/if traded or “passed”.

The quote request message format is as follows:

In some markets it is the practice to request quotes from brokers prior
to placement of an order. The quote request message is used for this
purpose. This message is commonly referred to as an Request For Quote
(RFQ)

<table>
<thead>
<tr class="header">
<th>Quote​Request</th>
<th></th>
<th></th>
<th></th>
<th></th>
<th></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><blockquote>
<p>Tag</p>
</blockquote></td>
<td><blockquote>
<p>Name</p>
</blockquote></td>
<td>Req FIX</td>
<td><blockquote>
<p>Description</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><em>Standard​Header</em></td>
<td>Y</td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td>131</td>
<td><blockquote>
<p>Quote​Req​ID</p>
</blockquote></td>
<td>Y</td>
<td><blockquote>
<p>Unique identifier for quote request</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td>775</td>
<td><blockquote>
<p>Booking​Type</p>
</blockquote></td>
<td></td>
<td><blockquote>
<p>Method for booking out this order. Used when notifying a broker that an order to be settled by that broker is to be booked out as an OTC derivative (e.g. CFD or similar).</p>
<p>0 = Regular booking (Cash)</p>
<p>1 = CFD (Contract for difference)</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td>1171</td>
<td><blockquote>
<p>Private​Quote</p>
</blockquote></td>
<td></td>
<td><blockquote>
<p>Used to indicate whether a private negotiation is requested or if the response should be public. Only relevant in markets supporting both Private and Public quotes. If field is not provided in message, the model used must be bilaterally agreed.</p>
<p>N = Public Quote (All Users)</p>
<p>Y = Private Quote (1 Specific User)</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td>1116</td>
<td><blockquote>
<p>No​Root​Party​IDs</p>
</blockquote></td>
<td></td>
<td><blockquote>
<p>Repeating group below should contain unique combinations of RootPartyID, RootPartyIDSource, and RootPartyRole</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td></td>
<td><blockquote>
<p>1117</p>
</blockquote></td>
<td><blockquote>
<p>Root​Party​ID</p>
</blockquote></td>
<td></td>
<td>Used to identify source of RootPartyID. Required if RootPartyIDSource is specified. Required if NoRootPartyIDs &gt; 0.</td>
<td></td>
</tr>
<tr class="even">
<td></td>
<td><blockquote>
<p>1119</p>
</blockquote></td>
<td><blockquote>
<p>Root​Party​Role</p>
</blockquote></td>
<td></td>
<td><p>Identifies the type of RootPartyID (e.g. Executing Broker). Required if NoRootPartyIDs &gt; 0.</p>
<p>1 = Executing Firm (formerly FIX 4.2 ExecBroker)</p>
<p>3 = Client ID (formerly FIX 4.2 ClientID)</p>
<p>4 = Clearing Firm (formerly FIX 4.2 ClearingFirm)</p>
<p>16 = Executing System</p>
<p>21 = Clearing Organization</p>
<p>22 = Exchange</p>
<p>28 = Custodian</p>
<p>35 = Liquidity provider</p>
<p>49 = Asset Manager</p>
<p>56 = Acceptable Counterparty</p>
<p>66 = Market Maker</p>
<p>67 = Investment Firm</p>
<p>73 = Execution Venue</p>
<p>75 = Location ID</p>
<p>76 = Desk ID</p>
<p>79 = Prime Broker providing General Trade Services</p>
<p>83 = Clearing Account</p>
<p>84 = Acceptable Settling Counterparty</p></td>
<td></td>
</tr>
<tr class="odd">
<td>146</td>
<td><blockquote>
<p>No​Related​Sym</p>
</blockquote></td>
<td>Y</td>
<td><blockquote>
<p>Number of related symbols (instruments) in Request</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td></td>
<td><blockquote>
<p>55</p>
</blockquote></td>
<td><blockquote>
<p>Symbol</p>
</blockquote></td>
<td></td>
<td><p>Common, "human understood" representation of the security. SecurityID value can be specified if no symbol exists (e.g. non-exchange traded Collective Investment Vehicles)</p>
<p>Use "[N/A]" for products which do not have a symbol.</p></td>
<td></td>
</tr>
<tr class="odd">
<td></td>
<td><blockquote>
<p>167</p>
</blockquote></td>
<td><blockquote>
<p>Security​Type</p>
</blockquote></td>
<td></td>
<td><p>It is recommended that CFICode be used instead of SecurityType for non-Fixed Income instruments.</p>
<p>Required for Fixed Income. Refer to Volume 7 - Fixed Income</p>
<p>Futures and Options should be specified using the CFICode[461] field instead of SecurityType[167] (Refer to Volume 7 - Recommendations and Guidelines for Futures and Options Markets.)</p>
<p>CASH = Cash</p>
<p>FXFWD = FX Forward</p>
<p>FXSPOT = FX Spot</p>
<p>FXSWAP = FX Swap</p>
<p>NONE = No Security Type</p></td>
<td></td>
</tr>
<tr class="even">
<td></td>
<td><blockquote>
<p>969</p>
</blockquote></td>
<td><blockquote>
<p>Min​Price​Increment</p>
</blockquote></td>
<td></td>
<td>Minimum price increment for the instrument. Could also be used to represent tick value.</td>
<td></td>
</tr>
<tr class="odd">
<td></td>
<td><blockquote>
<p>537</p>
</blockquote></td>
<td><blockquote>
<p>Quote​Type</p>
</blockquote></td>
<td></td>
<td><p>Type of quote being requested from counterparty or market (e.g. Indicative, Firm, or Restricted Tradeable)</p>
<p>0 = Indicative</p>
<p>1 = Tradeable</p></td>
<td></td>
</tr>
<tr class="even">
<td></td>
<td><blockquote>
<p>54</p>
</blockquote></td>
<td><blockquote>
<p>Side</p>
</blockquote></td>
<td></td>
<td><p>If OrdType = "Forex - Swap", should be the side of the future portion of a F/X swap. The absence of a side implies that a two-sided quote is being requested.</p>
<p>For single instrument use. FX values, 1 = Buy, 2 = Sell; This is from the perspective of the Initiator. If absent then a two-sided quote is being requested for spot or forward.</p>
<p>1 = Buy</p>
<p>2 = Sell</p></td>
<td></td>
</tr>
<tr class="odd">
<td></td>
<td><blockquote>
<p>38</p>
</blockquote></td>
<td><blockquote>
<p>Order​Qty</p>
</blockquote></td>
<td>Y</td>
<td>One of CashOrderQty, OrderQty, or (for CIV only) OrderPercent is required. Note that unless otherwise specified, only one of CashOrderQty, OrderQty, or OrderPercent should be specified.</td>
<td></td>
</tr>
<tr class="even">
<td></td>
<td><blockquote>
<p>63</p>
</blockquote></td>
<td><blockquote>
<p>Settl​Type</p>
</blockquote></td>
<td></td>
<td><p>For NDFs either SettlType (specifying the tenor) or SettlDate must be specified.</p>
<p>0 = Regular / FX Spot settlement (T+1 or T+2 depending on currency)</p>
<p>1 = Cash (TOD / T+0)</p>
<p>2 = Next Day (TOM / T+1)</p>
<p>B = Broken date - for FX expressing non-standard tenor, SettlDate (64) must be specified</p></td>
<td></td>
</tr>
<tr class="odd">
<td></td>
<td><blockquote>
<p>64</p>
</blockquote></td>
<td><blockquote>
<p>Settl​Date</p>
</blockquote></td>
<td></td>
<td><p>Can be used (e.g. with forex quotes) to specify the desired "value date".</p>
<p>For NDFs either SettlType (specifying the tenor) or SettlDate must be specified.</p></td>
<td></td>
</tr>
<tr class="even">
<td></td>
<td><blockquote>
<p>193</p>
</blockquote></td>
<td><blockquote>
<p>Settl​Date2</p>
</blockquote></td>
<td></td>
<td>Can be used with OrdType = "Forex - Swap" to specify the "value date" for the future portion of a F/X swap.</td>
<td></td>
</tr>
<tr class="odd">
<td></td>
<td><blockquote>
<p>192</p>
</blockquote></td>
<td><blockquote>
<p>Order​Qty2</p>
</blockquote></td>
<td></td>
<td>Can be used with OrdType = "Forex - Swap" to specify the order quantity for the future portion of a F/X swap.</td>
<td></td>
</tr>
<tr class="even">
<td></td>
<td><blockquote>
<p>15</p>
</blockquote></td>
<td><blockquote>
<p>Currency</p>
</blockquote></td>
<td></td>
<td>Can be used to specify the desired currency of the quoted price. May differ from the 'normal' trading currency of the instrument being quote requested.</td>
<td></td>
</tr>
<tr class="odd">
<td></td>
<td><blockquote>
<p>1</p>
</blockquote></td>
<td><blockquote>
<p>Account</p>
</blockquote></td>
<td></td>
<td>Account mnemonic as agreed between Clearing and institution.</td>
<td></td>
</tr>
<tr class="even">
<td></td>
<td><blockquote>
<p>735</p>
</blockquote></td>
<td><blockquote>
<p>No​Quote​Qualifiers</p>
</blockquote></td>
<td></td>
<td>Number of repeating groups of QuoteQualifiers (695).</td>
<td></td>
</tr>
<tr class="odd">
<td></td>
<td><blockquote>
<p>695</p>
</blockquote></td>
<td><blockquote>
<p>Quote​Qualifier</p>
</blockquote></td>
<td></td>
<td><p>Required if NoQuoteQualifiers &gt; 1</p>
<p>A = All or None (AON)</p></td>
<td></td>
</tr>
<tr class="even">
<td></td>
<td><blockquote>
<p>126</p>
</blockquote></td>
<td><blockquote>
<p>Expire​Time</p>
</blockquote></td>
<td></td>
<td>The time when Quote Request will expire.</td>
<td></td>
</tr>
<tr class="odd">
<td></td>
<td><blockquote>
<p>60</p>
</blockquote></td>
<td><blockquote>
<p>Transact​Time</p>
</blockquote></td>
<td>Y</td>
<td>Time transaction was entered</td>
<td></td>
</tr>
<tr class="even">
<td></td>
<td><blockquote>
<p>453</p>
</blockquote></td>
<td><blockquote>
<p>No​Party​IDs</p>
</blockquote></td>
<td></td>
<td>Repeating group below should contain unique combinations of PartyID, PartyIDSource, and PartyRole</td>
<td></td>
</tr>
<tr class="odd">
<td></td>
<td><blockquote>
<p>448</p>
</blockquote></td>
<td><blockquote>
<p>Party​ID</p>
</blockquote></td>
<td></td>
<td>Used to identify source of PartyID. Required if PartyIDSource is specified. Required if NoPartyIDs &gt; 0.</td>
<td></td>
</tr>
<tr class="even">
<td></td>
<td><blockquote>
<p>452</p>
</blockquote></td>
<td><blockquote>
<p>Party​Role</p>
</blockquote></td>
<td></td>
<td><p>Identifies the type of PartyID (e.g. Executing Broker). Required if NoPartyIDs &gt; 0.</p>
<p>1 = Executing Firm (formerly FIX 4.2 ExecBroker)</p>
<p>3 = Client ID (formerly FIX 4.2 ClientID)</p>
<p>4 = Clearing Firm (formerly FIX 4.2 ClearingFirm)</p>
<p>16 = Executing System</p>
<p>21 = Clearing Organization</p>
<p>22 = Exchange</p>
<p>28 = Custodian</p>
<p>35 = Liquidity provider</p>
<p>49 = Asset Manager</p>
<p>56 = Acceptable Counterparty</p>
<p>66 = Market Maker</p>
<p>67 = Investment Firm</p>
<p>73 = Execution Venue</p>
<p>75 = Location ID</p>
<p>76 = Desk ID</p>
<p>79 = Prime Broker providing General Trade Services</p>
<p>83 = Clearing Account</p>
<p>84 = Acceptable Settling Counterparty</p></td>
<td></td>
</tr>
<tr class="odd">
<td></td>
<td><blockquote>
<p>802</p>
</blockquote></td>
<td><blockquote>
<p>No​Party​Sub​IDs</p>
</blockquote></td>
<td></td>
<td>Number of PartySubID (523)and PartySubIDType (803) entries</td>
<td></td>
</tr>
<tr class="even">
<td></td>
<td><blockquote>
<p>523</p>
</blockquote></td>
<td><blockquote>
<p>Party​Sub​ID</p>
</blockquote></td>
<td></td>
<td>Sub-identifier (e.g. Clearing Account for PartyRole (452)=Clearing Firm, Locate ID # for PartyRole=Locate/Lending Firm, etc). Not required when using PartyID (448), PartyIDSource (447), and PartyRole.</td>
<td></td>
</tr>
<tr class="odd">
<td></td>
<td><blockquote>
<p>803</p>
</blockquote></td>
<td><blockquote>
<p>Party​Sub​IDType</p>
</blockquote></td>
<td></td>
<td><p>Type of PartySubID (523) value</p>
<p>4000+ = Reserved and available for bi-laterally agreed upon user defined values</p>
<p>1 = Firm</p>
<p>2 = Person</p>
<p>3 = System</p>
<p>5 = Full legal name of firm</p>
<p>13 = Regulatory status (for confirmation purposes)</p>
<p>28 = Market maker</p>
<p>29 = Eligible counterparty</p>
<p>30 = Professional client</p>
<p>32 = Execution venue</p></td>
<td></td>
</tr>
<tr class="even">
<td>58</td>
<td><blockquote>
<p>Text</p>
</blockquote></td>
<td></td>
<td><blockquote>
<p>Free format text string</p>
<p>Can be used to elaborate on the reject reason</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><em>Standard​Trailer</em></td>
<td>Y</td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td></td>
<td></td>
<td></td>
<td>Quote​Request</td>
<td></td>
<td></td>
</tr>
</tbody>
</table>

<span id="_Toc310938668" class="anchor"></span>QuoteRequestReject

The Quote Request Reject message is used to reject Quote Request
messages for various reasons that will be indicated in the
QuoteRequestRejectReason (658) field.

The quote request reject message format is as follows:

The Quote Request Reject message is used to reject Quote Request
messages for all quoting models.

<table>
<thead>
<tr class="header">
<th>Quote​Request​Reject</th>
<th></th>
<th></th>
<th></th>
<th></th>
<th></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><blockquote>
<p>Tag</p>
</blockquote></td>
<td><blockquote>
<p>Name</p>
</blockquote></td>
<td>Req FIX</td>
<td><blockquote>
<p>Description</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><em>Standard​Header</em></td>
<td>Y</td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td>131</td>
<td><blockquote>
<p>Quote​Req​ID</p>
</blockquote></td>
<td>Y</td>
<td><blockquote>
<p>Unique identifier for quote request</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td>658</td>
<td><blockquote>
<p>Quote​Request​Reject​Reason</p>
</blockquote></td>
<td>Y</td>
<td><blockquote>
<p>Reason Quote was rejected</p>
<p>1 = Unknown Symbol (Security)</p>
<p>2 = Exchange (Security) Closed</p>
<p>3 = Quote Request Exceeds Limit</p>
<p>8 = No Market For Instrument</p>
<p>10 = Pass</p>
<p>11 = Insufficient credit</p>
<p>99 = Other</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td>146</td>
<td><blockquote>
<p>No​Related​Sym</p>
</blockquote></td>
<td>Y</td>
<td><blockquote>
<p>Number of related symbols (instruments) in Request</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td></td>
<td><blockquote>
<p>55</p>
</blockquote></td>
<td><blockquote>
<p>Symbol</p>
</blockquote></td>
<td></td>
<td><p>Common, "human understood" representation of the security. SecurityID value can be specified if no symbol exists (e.g. non-exchange traded Collective Investment Vehicles)</p>
<p>Use "[N/A]" for products which do not have a symbol.</p></td>
<td></td>
</tr>
<tr class="odd">
<td></td>
<td><blockquote>
<p>167</p>
</blockquote></td>
<td><blockquote>
<p>Security​Type</p>
</blockquote></td>
<td></td>
<td><p>It is recommended that CFICode be used instead of SecurityType for non-Fixed Income instruments.</p>
<p>Required for Fixed Income. Refer to Volume 7 - Fixed Income</p>
<p>Futures and Options should be specified using the CFICode[461] field instead of SecurityType[167] (Refer to Volume 7 - Recommendations and Guidelines for Futures and Options Markets.)</p>
<p>CASH = Cash</p>
<p>FXFWD = FX Forward</p>
<p>FXSPOT = FX Spot</p>
<p>FXSWAP = FX Swap</p>
<p>NONE = No Security Type</p></td>
<td></td>
</tr>
<tr class="even">
<td></td>
<td><blockquote>
<p>969</p>
</blockquote></td>
<td><blockquote>
<p>Min​Price​Increment</p>
</blockquote></td>
<td></td>
<td>Minimum price increment for the instrument. Could also be used to represent tick value.</td>
<td></td>
</tr>
<tr class="odd">
<td>58</td>
<td><blockquote>
<p>Text</p>
</blockquote></td>
<td></td>
<td><blockquote>
<p>Free format text string</p>
<p>Can be used to elaborate on the reject reason</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><em>Standard​Trailer</em></td>
<td>Y</td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td></td>
<td></td>
<td></td>
<td>Quote​Request​Reject</td>
<td></td>
<td></td>
</tr>
</tbody>
</table>

##### Single QUOTES Handling

<span id="_Toc310938670" class="anchor"></span>Quote

The Quote message can be send by any User, either unsolicited or as the
response to a Quote Request, and can be in both indicative or tradeable
form.

The Users interested to make a market sends quotes into XCDE as opposed
to sending quotes directly to a specific counterparty.

Quote messages always contain information for a single product.

The value specified in the TransactTime field allows XCDE to determine
if the Quote is potentially "stale" (e.g. in the event that there have
been communication problems). Quote received with a TransactTime value
older than 200ms will be rejected and cause all existing Quotes of the
sending User to be cancelled by XCDE to avoid latency arbitrage. A
different latency tolerance value can be mutually agreed between XCDE
and each User.

Quotes are not broadcast to market participants. Market state changes
that result from quotes received in XCDE are broadcast via the market
data messages.

A quote can be canceled either using the Quote Cancel message or by
sending a quote message with bid and offer prices and sizes all set to
zero (BidPx, OfferPx, BidSize, OfferSize).

<span id="_Toc227923191" class="anchor"></span>Tradeable Quote Model

In XCDE a tradeable quote can be directly traded against Orders or other
Quotes. When orders match the markets created by the tradeable quotes –
trades are executed. Trades are reported to both parties with an
Execution Report.

Quotes can be sent continuously, once off or quoted on demand (RFQ).
Quotes are not required to be two sided, but must comply with XCDE
minimum quantity requirements set by
Instrument.<span id="_Toc227923193" class="anchor"></span>

Using the Execution Report to report a trade on a Tradeable Quote

The Execution Report is used to report trades on tradeable Quotes.
Because quotes are usually replaced or replenished – often with the same
QuoteID – it is not always possible or useful to keep track of the
detailed quantity information of the Quotes. Execution Reports for
trades against a tradeable quote will use the quantity fields in the
following manner:

| Tag\# | Field Name | Req’d | Usage in reporting trades on tradeable quotes                       |
| ----- | ---------- | ----- | ------------------------------------------------------------------- |
| 38    | OrderQty   | **N** | Quote quantity when the fill occurred.                              |
| 32    | LastQty    | **N** | Same as for a fill against an order, quantity of this reported fill |
| 31    | LastPx     | **N** | Same as for a fill against an order, price of this reported fill    |
| 151   | LeavesQty  | **Y** | Quantity remaining open in the market on the traded Quote           |
| 14    | CumQty     | **Y** | Total Qty traded on this quoteMsgID                                 |
| 6     | AvgPx      | **Y** | Average price traded on this quoteMsgID                             |

<span id="_Toc227923194" class="anchor"></span>Tradeable Quote Model -
Quote on Demand Message Scenario

In the quote on demand model – markets are not necessarily available
until someone interested in the market generates a request.

<table>
<thead>
<tr class="header">
<th>User</th>
<th></th>
<th>XCDE</th>
<th></th>
<th><p>User</p>
<p>(responding to Quotes)</p></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><span class="underline">Quote Request</span></td>
<td></td>
<td>XCDE checks validity of Quote Request and then sends it to subscribed participants</td>
<td><strong><br />
<br />
</strong></td>
<td><p>Accepts Quote Request</p>
<p>Generates a quote based upon request</p></td>
</tr>
<tr class="even">
<td>Receives Market Data<br />
Will use Market Data to make market participation and pricing decision</td>
<td><strong><br />
<br />
<br />
<br />
<br />
<br />
</strong></td>
<td><p>Interprets quotes and applies them to the market</p>
<p>Interprets QuoteResponse Level for optional QuoteStatusReport</p>
<p>Valid quote that changes market are disseminated</p>
<p>Sends Optional Quote Status Report</p></td>
<td><strong><br />
<br />
<br />
<br />
<br />
<br />
<br />
<br />
<br />
</strong></td>
<td><p>Quote</p>
<p>Quote is sent that complies with XCDE requirements.</p></td>
</tr>
<tr class="odd">
<td><p>Sends New Order – Single</p>
<p>Receives Execution Report – Pending New</p>
<p>Receives Execution Report – NEW Fill or Partial Fill</p></td>
<td></td>
<td>Order is matched against quotes according to XCDE rules.<br />
<br />
Execution Reports are sent to both sides of the trade</td>
<td><strong><span class="underline"><br />
<br />
<br />
</span><br />
<br />
<br />
<br />
</strong></td>
<td>Receipt of Execution Report reporting Fill against the previously submitted tradeable Quote.<br />
Sends a compulsory ExecutionAcknowledgement for traded Quotes</td>
</tr>
<tr class="even">
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
</tbody>
</table>

<span id="_Toc227923195" class="anchor"></span>Tradeable Quote Model
Message Scenario - Continuous markets

Optionally, parties can Quote in a non solicited continuously updating
fashion.

<table>
<thead>
<tr class="header">
<th>User</th>
<th></th>
<th>XCDE</th>
<th></th>
<th><p>User</p>
<p>(making continuous markets)</p></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>Uses market data to determine market participation and pricing</td>
<td></td>
<td>Market Data is disseminated</td>
<td></td>
<td>Uses market data to create subsequent quotes</td>
</tr>
<tr class="even">
<td></td>
<td></td>
<td><p>Interprets quotes and applies them to the market</p>
<p>Interprets QuoteResponse Level for optional Quote Status Report.</p>
<p>Market Data is generated to report book changed by the Quote</p></td>
<td><strong><br />
<br />
<br />
<br />
</strong></td>
<td><p>Quote</p>
<p>Single or two sided Quotes that comply with XCDE required minimum quantities</p></td>
</tr>
<tr class="odd">
<td><p>Receives Market Data</p>
<p>Use Market Data for pricing decision</p></td>
<td></td>
<td>If the Quote is valid and has an impact on the market Market Data is published</td>
<td></td>
<td><p>Receives Market Data</p>
<p>Used to create subsequent quotes</p></td>
</tr>
<tr class="even">
<td><p>Sends New Order – Single</p>
<p>Receives Execution Report – Pending New (optional)</p>
<p>Received Execution Report – NEW Fill or Partial Fill</p></td>
<td></td>
<td><p>Order is matched against quotes according to XCDE rules.</p>
<p>Sends Execution Reports to both sides</p></td>
<td><strong><span class="underline"><br />
<br />
<br />
</span><br />
<br />
<br />
<br />
</strong></td>
<td><span class="underline"><br />
<br />
</span>Receipt of Execution Report reporting Fill against the previously submitted tradeable Quote<br />
Sends compulsory ExecutionAcknowledgement for Traded Quotes.</td>
</tr>
<tr class="odd">
<td></td>
<td></td>
<td>Quote is processed as above – market data is generated – an optional Quote Status Report message is generated</td>
<td></td>
<td>Replenishes Quote – possibly changing prices and quantities</td>
</tr>
</tbody>
</table>

<span id="_Toc227923189" class="anchor"></span>Indicative Quoting Model

XCDE also supports an Indicative Quoting Model. In the Indicative
Quoting Model, Users interested in making indicative markets can submit
Indicative Quotes and benefit from a “last look” before XCDE commits
their trades.

Indicative Quotes will be identified in the Market Data feed with
MDQuoteType(1070) = 0 and will have a lower priority than Tradeable
Quote available for matching at the same price.

Match on Indicative Quotes will generate a “trade request” that XCDE
will sent to the Quoting User in the form of a “New Order Single”
message containing the QuoteID of the Indicative Quote being
provisionally hit. The issuer of the Indicative Quote has the option to
accept to execute the order. In turn, XCDE will commit the trade and
fill the other side if accepted or roll back and continue to work the
interest until it matches again with another quote if rejected.

<span id="_Toc227923190" class="anchor"></span>Indicative Quoting Model
Message Scenario

<table>
<thead>
<tr class="header">
<th>User</th>
<th></th>
<th>XCDE</th>
<th></th>
<th><p>User</p>
<p>(making indicative Quotes)</p></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>Uses market data for pricing orders/quotes</td>
<td></td>
<td><p>Market Data is disseminated</p>
<p>Optional Quote Status Report</p></td>
<td></td>
<td><span class="underline">Send Indicative Quote message (can be a one or two sided market).</span></td>
</tr>
<tr class="even">
<td>Sends New Order – Single or <span class="underline">Treadable</span> Quote<br />
(Indicative Quotes will NOT match with Indicative Quotes)</td>
<td></td>
<td><p>If Order/Quote can only match with an indicative quote…</p>
<p>Sends New Order Single with reference to QuoteID and OrdType set to previously quoted.</p></td>
<td><strong><span class="underline"><br />
</span><br />
</strong></td>
<td><p><span class="underline"><br />
Accepts the New Order message.</span></p>
<p><span class="underline">Acknowledged as New (Optional).</span></p></td>
</tr>
<tr class="odd">
<td>Receipt of Execution Report – Reporting Fill or Partial Fill</td>
<td></td>
<td>Commits or Partially commits trade and send Exec. Report<br />
Or<br />
Rollback and continues to work order</td>
<td><strong><br />
<br />
<br />
<br />
<br />
<br />
<br />
<br />
</strong></td>
<td><span class="underline">Sends Execution Report OrdStatus=FILL if the order is acceptable<br />
Or<br />
Send Execution Report OrdStatus=PARTIALLY FILLED<br />
Or<br />
Send Execution Report OrdStatus=REJECTED</span></td>
</tr>
</tbody>
</table>

<span class="underline">Note:</span> Indicative quotes can also be sent
out in response to an RFQ.

The quote message format is as follows:

The Quote message is used as the response to a Quote Request or a Quote
Response message in both indicative, tradeable, and restricted tradeable
quoting markets.

<table>
<thead>
<tr class="header">
<th>Quote</th>
<th></th>
<th></th>
<th></th>
<th></th>
<th></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><blockquote>
<p>Tag</p>
</blockquote></td>
<td><blockquote>
<p>Name</p>
</blockquote></td>
<td>Req FIX</td>
<td><blockquote>
<p>Description</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><em>Standard​Header</em></td>
<td>Y</td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td>131</td>
<td><blockquote>
<p>Quote​Req​ID</p>
</blockquote></td>
<td></td>
<td><blockquote>
<p>Required when quote is in response to a Quote Request message</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td>117</td>
<td><blockquote>
<p>Quote​ID</p>
</blockquote></td>
<td>Y</td>
<td><blockquote>
<p>Unique identifier for quote</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td>1166</td>
<td><blockquote>
<p>Quote​Msg​ID</p>
</blockquote></td>
<td>Y</td>
<td><blockquote>
<p>Optionally used to supply a message identifier for a quote.</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td>1171</td>
<td><blockquote>
<p>Private​Quote</p>
</blockquote></td>
<td></td>
<td><blockquote>
<p>Used to indicate whether a private negotiation is requested or if the response should be public. Only relevant in markets supporting both Private and Public quotes. If field is not provided in message, the model used must be bilaterally agreed.</p>
<p>N = Public Quote (All Users)</p>
<p>Y = Private Quote (1 Specific User)</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td>735</td>
<td><blockquote>
<p>No​Quote​Qualifiers</p>
</blockquote></td>
<td></td>
<td><blockquote>
<p>Number of repeating groups of QuoteQualifiers (695).</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td></td>
<td><blockquote>
<p>695</p>
</blockquote></td>
<td><blockquote>
<p>Quote​Qualifier</p>
</blockquote></td>
<td></td>
<td><p>Required if NoQuoteQualifiers &gt; 1</p>
<p>A = All or None (AON)</p></td>
<td></td>
</tr>
<tr class="odd">
<td>301</td>
<td><blockquote>
<p>Quote​Response​Level</p>
</blockquote></td>
<td></td>
<td><blockquote>
<p>Level of Response requested from receiver of quote messages.</p>
<p>0 = No Acknowledgement</p>
<p>1 = Acknowledge only negative or erroneous quotes</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td>453</td>
<td><blockquote>
<p>No​Party​IDs</p>
</blockquote></td>
<td></td>
<td><blockquote>
<p>Repeating group below should contain unique combinations of PartyID, PartyIDSource, and PartyRole</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td></td>
<td><blockquote>
<p>448</p>
</blockquote></td>
<td><blockquote>
<p>Party​ID</p>
</blockquote></td>
<td></td>
<td>Used to identify source of PartyID. Required if PartyIDSource is specified. Required if NoPartyIDs &gt; 0.</td>
<td></td>
</tr>
<tr class="even">
<td></td>
<td><blockquote>
<p>452</p>
</blockquote></td>
<td><blockquote>
<p>Party​Role</p>
</blockquote></td>
<td></td>
<td><p>Identifies the type of PartyID (e.g. Executing Broker). Required if NoPartyIDs &gt; 0.</p>
<p>1 = Executing Firm (formerly FIX 4.2 ExecBroker)</p>
<p>3 = Client ID (formerly FIX 4.2 ClientID)</p>
<p>4 = Clearing Firm (formerly FIX 4.2 ClearingFirm)</p>
<p>16 = Executing System</p>
<p>21 = Clearing Organization</p>
<p>22 = Exchange</p>
<p>28 = Custodian</p>
<p>35 = Liquidity provider</p>
<p>49 = Asset Manager</p>
<p>56 = Acceptable Counterparty</p>
<p>66 = Market Maker</p>
<p>67 = Investment Firm</p>
<p>73 = Execution Venue</p>
<p>75 = Location ID</p>
<p>76 = Desk ID</p>
<p>79 = Prime Broker providing General Trade Services</p>
<p>83 = Clearing Account</p>
<p>84 = Acceptable Settling Counterparty</p></td>
<td></td>
</tr>
<tr class="odd">
<td></td>
<td><blockquote>
<p>802</p>
</blockquote></td>
<td><blockquote>
<p>No​Party​Sub​IDs</p>
</blockquote></td>
<td></td>
<td>Number of PartySubID (523)and PartySubIDType (803) entries</td>
<td></td>
</tr>
<tr class="even">
<td></td>
<td><blockquote>
<p>523</p>
</blockquote></td>
<td><blockquote>
<p>Party​Sub​ID</p>
</blockquote></td>
<td></td>
<td>Sub-identifier (e.g. Clearing Account for PartyRole (452)=Clearing Firm, Locate ID # for PartyRole=Locate/Lending Firm, etc). Not required when using PartyID (448), PartyIDSource (447), and PartyRole.</td>
<td></td>
</tr>
<tr class="odd">
<td></td>
<td><blockquote>
<p>803</p>
</blockquote></td>
<td><blockquote>
<p>Party​Sub​IDType</p>
</blockquote></td>
<td></td>
<td><p>Type of PartySubID (523) value</p>
<p>4000+ = Reserved and available for bi-laterally agreed upon user defined values</p>
<p>1 = Firm</p>
<p>2 = Person</p>
<p>3 = System</p>
<p>5 = Full legal name of firm</p>
<p>13 = Regulatory status (for confirmation purposes)</p>
<p>28 = Market maker</p>
<p>29 = Eligible counterparty</p>
<p>30 = Professional client</p>
<p>32 = Execution venue</p></td>
<td></td>
</tr>
<tr class="even">
<td>55</td>
<td><blockquote>
<p>Symbol</p>
</blockquote></td>
<td></td>
<td><blockquote>
<p>Common, "human understood" representation of the security. SecurityID value can be specified if no symbol exists (e.g. non-exchange traded Collective Investment Vehicles)</p>
<p>Use "[N/A]" for products which do not have a symbol.</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td>167</td>
<td><blockquote>
<p>Security​Type</p>
</blockquote></td>
<td></td>
<td><blockquote>
<p>It is recommended that CFICode be used instead of SecurityType for non-Fixed Income instruments.</p>
<p>Required for Fixed Income. Refer to Volume 7 - Fixed Income</p>
<p>Futures and Options should be specified using the CFICode[461] field instead of SecurityType[167] (Refer to Volume 7 - Recommendations and Guidelines for Futures and Options Markets.)</p>
<p>CASH = Cash</p>
<p>FXFWD = FX Forward</p>
<p>FXSPOT = FX Spot</p>
<p>FXSWAP = FX Swap</p>
<p>NONE = No Security Type</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td>969</td>
<td><blockquote>
<p>Min​Price​Increment</p>
</blockquote></td>
<td></td>
<td><blockquote>
<p>Minimum price increment for the instrument. Could also be used to represent tick value.</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td>63</td>
<td><blockquote>
<p>Settl​Type</p>
</blockquote></td>
<td></td>
<td><blockquote>
<p>Indicates order settlement period. If present, SettlDate (64) overrides this field. If both SettlType (63) and SettDate (64) are omitted, the default for SettlType (63) is 0 (Regular)</p>
<p>Regular is defined as the default settlement period for the particular security.</p>
<p>Additionally the following patterns may be uses as well as enum values</p>
<p>Dx = FX tenor expression for "days", e.g. "D5", where "x" is any integer &gt; 0</p>
<p>Wx = FX tenor expression for "weeks", e.g. "W13", where "x" is any integer &gt; 0</p>
<p>Noted that tenors expressed using Dx, and Wx values do not denote business days, but calendar days.</p>
<p>0 = Regular / FX Spot settlement (T+1 or T+2 depending on currency)</p>
<p>1 = Cash (TOD / T+0)</p>
<p>2 = Next Day (TOM / T+1)</p>
<p>B = Broken date - for FX expressing non-standard tenor, SettlDate (64) must be specified</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td>64</td>
<td><blockquote>
<p>Settl​Date</p>
</blockquote></td>
<td></td>
<td><blockquote>
<p>Can be used with forex quotes to specify a specific "value date".</p>
<p>For NDFs this is required.</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td>193</td>
<td><blockquote>
<p>Settl​Date2</p>
</blockquote></td>
<td></td>
<td><blockquote>
<p>Can be used with OrdType = "Forex - Swap" to specify the "value date" for the future portion of a F/X swap.</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td>15</td>
<td><blockquote>
<p>Currency</p>
</blockquote></td>
<td></td>
<td><blockquote>
<p>Can be used to specify the currency of the quoted prices. May differ from the 'normal' trading currency of the instrument being quoted</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td>1</td>
<td><blockquote>
<p>Account</p>
</blockquote></td>
<td></td>
<td><blockquote>
<p>Account mnemonic as agreed between Clearing and institution.</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td>132</td>
<td><blockquote>
<p>Bid​Px</p>
</blockquote></td>
<td></td>
<td><blockquote>
<p>If F/X quote, should be the "all-in" rate (spot rate adjusted for forward points). Note that either BidPx, OfferPx or both must be specified.</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td>133</td>
<td><blockquote>
<p>Offer​Px</p>
</blockquote></td>
<td></td>
<td><blockquote>
<p>If F/X quote, should be the "all-in" rate (spot rate adjusted for forward points). Note that either BidPx, OfferPx or both must be specified.</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td>134</td>
<td><blockquote>
<p>Bid​Size</p>
</blockquote></td>
<td></td>
<td><blockquote>
<p>Specifies the bid size. If MinBidSize is specified, BidSize is interpreted to contain the maximum bid size.</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td>135</td>
<td><blockquote>
<p>Offer​Size</p>
</blockquote></td>
<td></td>
<td><blockquote>
<p>Specified the offer size. If MinOfferSize is specified, OfferSize is interpreted to contain the maximum offer size.</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td>110</td>
<td><blockquote>
<p>Min​Qty</p>
</blockquote></td>
<td></td>
<td><blockquote>
<p>For use in private/directed quote negotiations.</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td>62</td>
<td><blockquote>
<p>Valid​Until​Time</p>
</blockquote></td>
<td></td>
<td><blockquote>
<p>The time when the quote will expire</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td>188</td>
<td><blockquote>
<p>Bid​Spot​Rate</p>
</blockquote></td>
<td></td>
<td><blockquote>
<p>May be applicable for F/X quotes</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td>190</td>
<td><blockquote>
<p>Offer​Spot​Rate</p>
</blockquote></td>
<td></td>
<td><blockquote>
<p>May be applicable for F/X quotes</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td>189</td>
<td><blockquote>
<p>Bid​Forward​Points</p>
</blockquote></td>
<td></td>
<td><blockquote>
<p>May be applicable for F/X quotes</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td>191</td>
<td><blockquote>
<p>Offer​Forward​Points</p>
</blockquote></td>
<td></td>
<td><blockquote>
<p>May be applicable for F/X quotes</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td>1065</td>
<td><blockquote>
<p>Bid​Swap​Points</p>
</blockquote></td>
<td></td>
<td><blockquote>
<p>Bid swap points of an FX Swap quote.</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td>1066</td>
<td><blockquote>
<p>Offer​Swap​Points</p>
</blockquote></td>
<td></td>
<td><blockquote>
<p>The offer FX Swap points for an FX Swap. It is the "far offer forward points - near bid forward points". Value can be negative. Expressed in decimal form. For example, 61.99 points is expressed and sent as 0.006199</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td>631</td>
<td><blockquote>
<p>Mid​Px</p>
</blockquote></td>
<td></td>
<td><blockquote>
<p>Mid price/rate</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td>60</td>
<td><blockquote>
<p>Transact​Time</p>
</blockquote></td>
<td></td>
<td><blockquote>
<p>Timestamp when the business transaction represented by the message occurred.</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td>643</td>
<td><blockquote>
<p>Offer​Forward​Points2</p>
</blockquote></td>
<td></td>
<td><blockquote>
<p>Offer F/X forward points of the future portion of a F/X swap quote added to spot rate. May be a negative value</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td>656</td>
<td><blockquote>
<p>Settl​Curr​Bid​Fx​Rate</p>
</blockquote></td>
<td></td>
<td><blockquote>
<p>Can be used when the quote is provided in a currency other than the instrument's 'normal' trading currency. Applies to all bid prices contained in this quote message</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td>775</td>
<td><blockquote>
<p>Booking​Type</p>
</blockquote></td>
<td></td>
<td><blockquote>
<p>Method for booking out this order. Used when notifying a broker that an order to be settled by that broker is to be booked out as an OTC derivative (e.g. CFD or similar).</p>
<p>0 = Regular booking (Cash)</p>
<p>1 = CFD (Contract for difference)</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td>58</td>
<td><blockquote>
<p>Text</p>
</blockquote></td>
<td></td>
<td><blockquote>
<p>Free format text string</p>
<p>Can be used to elaborate on the reject reason</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><em>Standard​Trailer</em></td>
<td>Y</td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td></td>
<td></td>
<td></td>
<td>Quote</td>
<td></td>
<td></td>
</tr>
</tbody>
</table>

<span id="_Toc310938677" class="anchor"></span>Quote Cancel

The Quote Cancel message is used by a User wishing to cancel his
quote(s).

The Quote Cancel message supports cancelation of:

  - All quotes

  - Quotes for a specific symbol or security ID

Canceling a Quote is accomplished by indicating the type of cancelation
in the QuoteCancelType field.

All Cancel messages will be acknowledged by XCDE using the
QuoteStatusReport message.

<span id="_Toc227923205" class="anchor"></span>Special usage: Cancel All
Quote entries in a Mass Quote

The User can ask XCDE to cancel all quotes. Quotes with a quote status
are sent back in response to the Cancel All Quotes message of a Mass
Quote.

<table>
<thead>
<tr class="header">
<th>User sending Quotes</th>
<th></th>
<th>XCDE</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><span class="underline">Quote Cancel message<br />
QuoteCancelType = 4 (Cancel all quotes)</span></td>
<td></td>
<td>Interprets Quote Cancel message and cancels Mass Quotes.</td>
</tr>
<tr class="even">
<td>Interpret Mass Quote Acknowledgement</td>
<td></td>
<td>Mass <span class="underline">Quote Acknowledgement</span></td>
</tr>
</tbody>
</table>

The Quote Cancel message format is as follows:

The Quote Cancel message is used by an originator of quotes to cancel
quotes.

The Quote Cancel message supports cancellation of:

\- All quotes

\- Quotes for a specific symbol or security ID

\- All quotes for a security type

\- All quotes for an underlying

<table>
<thead>
<tr class="header">
<th>Quote​Cancel</th>
<th></th>
<th></th>
<th></th>
<th></th>
<th></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><blockquote>
<p>Tag</p>
</blockquote></td>
<td><blockquote>
<p>Name</p>
</blockquote></td>
<td>Req FIX</td>
<td><blockquote>
<p>Description</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><em>Standard​Header</em></td>
<td>Y</td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td>131</td>
<td><blockquote>
<p>Quote​Req​ID</p>
</blockquote></td>
<td></td>
<td><blockquote>
<p>Required when quote is in response to a Quote Request message</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td>117</td>
<td><blockquote>
<p>Quote​ID</p>
</blockquote></td>
<td></td>
<td><blockquote>
<p>Conditionally required when QuoteCancelType(298) = 5 (cancel quote specified in QuoteID). Maps to QuoteID(117) of a single Quote(MsgType=S) or QuoteEntryID(299) of a MassQuote(MsgType=i).</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td>1166</td>
<td><blockquote>
<p>Quote​Msg​ID</p>
</blockquote></td>
<td></td>
<td><blockquote>
<p>Optionally used to supply a message identifier for a quote cancel.</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td>298</td>
<td><blockquote>
<p>Quote​Cancel​Type</p>
</blockquote></td>
<td>Y</td>
<td><blockquote>
<p>Identifies the type of Quote Cancel request.</p>
<p>4 = Cancel All Quotes</p>
<p>5 = Cancel quote specified in QuoteID</p>
<p>6 = Cancel by QuoteType(537)</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td>537</td>
<td><blockquote>
<p>Quote​Type</p>
</blockquote></td>
<td></td>
<td><blockquote>
<p>Conditional Required when QuoteCancelType(298)=6[Cancel by QuoteType]</p>
<p>0 = Indicative</p>
<p>1 = Tradeable</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td>301</td>
<td><blockquote>
<p>Quote​Response​Level</p>
</blockquote></td>
<td></td>
<td><blockquote>
<p>Level of Response requested from receiver of quote messages.</p>
<p>0 = No Acknowledgement</p>
<p>1 = Acknowledge only negative or erroneous quotes</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td>1</td>
<td><blockquote>
<p>Account</p>
</blockquote></td>
<td></td>
<td><blockquote>
<p>Account mnemonic as agreed between Clearing and institution.</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td>295</td>
<td><blockquote>
<p>No​Quote​Entries</p>
</blockquote></td>
<td></td>
<td><blockquote>
<p>The number of securities (instruments) whose quotes are to be canceled</p>
<p>Not required when cancelling all quotes.</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td></td>
<td><blockquote>
<p>55</p>
</blockquote></td>
<td><blockquote>
<p>Symbol</p>
</blockquote></td>
<td></td>
<td><p>Common, "human understood" representation of the security. SecurityID value can be specified if no symbol exists (e.g. non-exchange traded Collective Investment Vehicles)</p>
<p>Use "[N/A]" for products which do not have a symbol.</p></td>
<td></td>
</tr>
<tr class="even">
<td></td>
<td><blockquote>
<p>167</p>
</blockquote></td>
<td><blockquote>
<p>Security​Type</p>
</blockquote></td>
<td></td>
<td><p>It is recommended that CFICode be used instead of SecurityType for non-Fixed Income instruments.</p>
<p>Required for Fixed Income. Refer to Volume 7 - Fixed Income</p>
<p>Futures and Options should be specified using the CFICode[461] field instead of SecurityType[167] (Refer to Volume 7 - Recommendations and Guidelines for Futures and Options Markets.)</p>
<p>CASH = Cash</p>
<p>FXFWD = FX Forward</p>
<p>FXSPOT = FX Spot</p>
<p>FXSWAP = FX Swap</p>
<p>NONE = No Security Type</p></td>
<td></td>
</tr>
<tr class="odd">
<td></td>
<td><blockquote>
<p>969</p>
</blockquote></td>
<td><blockquote>
<p>Min​Price​Increment</p>
</blockquote></td>
<td></td>
<td>Minimum price increment for the instrument. Could also be used to represent tick value.</td>
<td></td>
</tr>
<tr class="even">
<td><em>Standard​Trailer</em></td>
<td>Y</td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td></td>
<td></td>
<td></td>
<td>Quote​Cancel</td>
<td></td>
<td></td>
</tr>
</tbody>
</table>

<span id="_Toc310938679" class="anchor"></span>Quote Status Request

The quote status request message is used for the following purposes:

  - For the issuer of a Quote to query the status of that Quote (using
    the QuoteID to specify the target quote).

  - To subscribe and unsubscribe for Quote Status Report messages for
    one or more securities.

<span id="_Toc227923196" class="anchor"></span>Tradeable Quote Model -
Querying for Quote Status

Market participants may need to query the status of their current
quotes. XCDE may provide status in an unsolicited manner back to the
quote issuer. However, to support system or session recovery – the Quote
Status Request can be used to query the current state of quotes.

<table>
<thead>
<tr class="header">
<th>User (making Quotes)</th>
<th></th>
<th>XCDE</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><p><span class="underline">Quote Status Request</span></p>
<p><span class="underline">Contains information on the securities or the QuoteID of a previously submitted quote.</span></p></td>
<td></td>
<td>Accepts Quote Status Request</td>
</tr>
<tr class="even">
<td>Accepts Quote Status Report and updates trading system.</td>
<td></td>
<td><p><span class="underline">Sends Quote Status Report with QuoteStatus field set, bid and ask prices, and quantities for each quote that meet the criteria.</span></p>
<p><span class="underline">If there is a current quote in the market QuoteStatus = “Query”.</span></p>
<p><span class="underline">“Quote Not Found” if no quote currently exists.</span></p></td>
</tr>
</tbody>
</table>

The format of the quote status request message is:

The quote status request message is used for the following purposes in
markets that employ tradeable or restricted tradeable quotes:

\- For the issuer of a quote after a QuoteCancel for example to query
the status of that quote (using the QuoteID).

<table>
<thead>
<tr class="header">
<th>Quote​Status​Request</th>
<th></th>
<th></th>
<th></th>
<th></th>
<th></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><blockquote>
<p>Tag</p>
</blockquote></td>
<td><blockquote>
<p>Name</p>
</blockquote></td>
<td>Req FIX</td>
<td><blockquote>
<p>Description</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><em>Standard​Header</em></td>
<td>Y</td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td>649</td>
<td><blockquote>
<p>Quote​Status​Req​ID</p>
</blockquote></td>
<td></td>
<td><blockquote>
<p>Unique identifier for Quote Status Request.</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td>117</td>
<td><blockquote>
<p>Quote​ID</p>
</blockquote></td>
<td></td>
<td><blockquote>
<p>Maps to:</p>
<p>- QuoteID(117) of a single Quote</p>
<p>- QuoteEntryID(299) of a Mass Quote.</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td>55</td>
<td><blockquote>
<p>Symbol</p>
</blockquote></td>
<td></td>
<td><blockquote>
<p>Common, "human understood" representation of the security. SecurityID value can be specified if no symbol exists (e.g. non-exchange traded Collective Investment Vehicles)</p>
<p>Use "[N/A]" for products which do not have a symbol.</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td>167</td>
<td><blockquote>
<p>Security​Type</p>
</blockquote></td>
<td></td>
<td><blockquote>
<p>It is recommended that CFICode be used instead of SecurityType for non-Fixed Income instruments.</p>
<p>Required for Fixed Income. Refer to Volume 7 - Fixed Income</p>
<p>Futures and Options should be specified using the CFICode[461] field instead of SecurityType[167] (Refer to Volume 7 - Recommendations and Guidelines for Futures and Options Markets.)</p>
<p>CASH = Cash</p>
<p>FXFWD = FX Forward</p>
<p>FXSPOT = FX Spot</p>
<p>FXSWAP = FX Swap</p>
<p>NONE = No Security Type</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td>969</td>
<td><blockquote>
<p>Min​Price​Increment</p>
</blockquote></td>
<td></td>
<td><blockquote>
<p>Minimum price increment for the instrument. Could also be used to represent tick value.</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><em>Standard​Trailer</em></td>
<td>Y</td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td></td>
<td></td>
<td></td>
<td>Quote​Status​Request</td>
<td></td>
<td></td>
</tr>
</tbody>
</table>

<span id="_Toc310938681" class="anchor"></span>Quote Status Report

The quote status report message is used:

  - as the response to a Quote Status Request message

  - as a response to a Quote Cancel message

<span id="_Toc310938682" class="anchor"></span>Tradeable Quote Model -
Reporting Quote Status back to User

XCDE may provide unsolicited quote status back to the quote issuer if
the state of a quote changes with the exception of trades (fills):
trades are always reported using the Execution Report.

<table>
<thead>
<tr class="header">
<th>User sending Quotes</th>
<th></th>
<th>XCDE</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><p><span class="underline">Quote</span></p>
<p><span class="underline">Valid</span> tradeable <span class="underline">quote sent into EMM – either unsolicited or in reply to a Quote Request.</span></p></td>
<td></td>
<td>Accepts Quote and applies to the market</td>
</tr>
<tr class="even">
<td>Accepts Quote Status Report and updates own trading system</td>
<td></td>
<td><span class="underline">Based upon the QuoteResponseLevel<br />
Quote Status Report back (using the QuoteStatus field).</span></td>
</tr>
<tr class="odd">
<td></td>
<td></td>
<td><span class="underline">If a trade (fill) occurs against a tradeable quote an Execution Report (ExecType=Fill or Partial Fill) is sent.</span></td>
</tr>
</tbody>
</table>

<span id="_Toc227923207" class="anchor"></span>

Reporting Quote Status back to a Mass Quote Issuer

XCDE reports the status of quotes back to the quote issuer when the
state of one of the quotes in a Mass Quote changes. A Quote Status
Report messages is issued for each change in state of a quote entry. The
QuoteID of the original Mass Quote message is used as the QuoteID on the
Quote Status Report. XCDE appends the QuoteSetID and QuoteEntryID to
indicate the specific quote in a Mass Quote message referred to in the
Quote Status Report.

Note: Only the Execution Report is used to report fills against a quote.

The quote status report message is used:

\- as the response to a Quote Status Request message

\- as a response to a Quote Cancel message

\- as a response to a Quote Response message in a negotiation dialog
(see Volume 7 - PRODUCT: FIXED INCOME and USER GROUP: EXCHANGES AND
MARKETS)

<table>
<thead>
<tr class="header">
<th>Quote​Status​Report</th>
<th></th>
<th></th>
<th></th>
<th></th>
<th></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><blockquote>
<p>Tag</p>
</blockquote></td>
<td><blockquote>
<p>Name</p>
</blockquote></td>
<td>Req FIX</td>
<td><blockquote>
<p>Description</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><em>Standard​Header</em></td>
<td>Y</td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td>649</td>
<td><blockquote>
<p>Quote​Status​Req​ID</p>
</blockquote></td>
<td></td>
<td><blockquote>
<p>Unique identifier for Quote Status Request.</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td>131</td>
<td><blockquote>
<p>Quote​Req​ID</p>
</blockquote></td>
<td></td>
<td><blockquote>
<p>Required when quote is in response to a Quote Request message</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td>117</td>
<td><blockquote>
<p>Quote​ID</p>
</blockquote></td>
<td></td>
<td><blockquote>
<p>Maps to QuoteID(117) of a single Quote(MsgType=S) or QuoteEntryID(299) of a MassQuote(MsgType=i).</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td>1166</td>
<td><blockquote>
<p>Quote​Msg​ID</p>
</blockquote></td>
<td></td>
<td><blockquote>
<p>Maps to QuoteComponentID(1166) of a single Quote(MsgType=S) or QuoteID(117) of a MassQuote(MsgType=i).</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td>537</td>
<td><blockquote>
<p>Quote​Type</p>
</blockquote></td>
<td></td>
<td><blockquote>
<p>Quote Type</p>
<p>If not specified, the default is an indicative quote</p>
<p>0 = Indicative</p>
<p>1 = Tradeable</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td>55</td>
<td><blockquote>
<p>Symbol</p>
</blockquote></td>
<td></td>
<td><blockquote>
<p>Common, "human understood" representation of the security. SecurityID value can be specified if no symbol exists (e.g. non-exchange traded Collective Investment Vehicles)</p>
<p>Use "[N/A]" for products which do not have a symbol.</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td>167</td>
<td><blockquote>
<p>Security​Type</p>
</blockquote></td>
<td></td>
<td><blockquote>
<p>It is recommended that CFICode be used instead of SecurityType for non-Fixed Income instruments.</p>
<p>Required for Fixed Income. Refer to Volume 7 - Fixed Income</p>
<p>Futures and Options should be specified using the CFICode[461] field instead of SecurityType[167] (Refer to Volume 7 - Recommendations and Guidelines for Futures and Options Markets.)</p>
<p>CASH = Cash</p>
<p>FXFWD = FX Forward</p>
<p>FXSPOT = FX Spot</p>
<p>FXSWAP = FX Swap</p>
<p>NONE = No Security Type</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td>969</td>
<td><blockquote>
<p>Min​Price​Increment</p>
</blockquote></td>
<td></td>
<td><blockquote>
<p>Minimum price increment for the instrument. Could also be used to represent tick value.</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><em>Standard​Trailer</em></td>
<td>Y</td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td></td>
<td></td>
<td></td>
<td>Quote​Status​Report</td>
<td></td>
<td></td>
</tr>
</tbody>
</table>

##### Mass Quote Handling

<span id="_Toc310938685" class="anchor"></span>Mass Quote

The Mass Quote message can contain quotes for single or multiple layers
on single or multiple instruments. This makes sense for FX crosses
affected by the same currency pair. The repeating group minimizes the
amount of data required to submit a set of quotes.

A QuoteSet specifies the level of repeating fields for the Mass Quote
message. It represents a group of related bid/ask quotes with the same
currency pair. The UnderlyingInstrument component group is used to tie
the QuoteSet and avoid repeating the Instrument in the “Instrument”
component Group of the QuoteEntryGrp.

Each QuoteSet contains an optional repeating group of QuoteEntries which
can represent each size/layer of the same currency pair.

The grouping of quotes is as follows:

NoQuoteSets – specifies the number of sets of quotes contained in the
message  
QuoteSetID – Is a unique ID given to the quote set  
(Information regarding the security to which all of the quotes in this
QuoteSet will belong)  
TotNoQuoteEntries – defines the number of quotes for the QuoteSet  
NoQuoteEntries – defines the number of quotes contained within this
message for this quote set  
QuoteEntryID – Is a unique ID given to a specific quote entry  
(Information regarding the specific quote, bid/ask size and price)

In a scenario where EUR/GBP, EUR/JPY and EUR/CHF would be Quoted at the
same exact time, a User could bundle all prices in one Mass Quote
message. Each Instrument could offer multiple ladders.  
In this case, Quote Sets and Quote Entries would look like this:  
QuoteID = 245  
QuoteSetID 1 UnderlyingInstrument = EUR/GBP  
QuoteEntryID 1 BidPx = 1.2345 OfferPx = 1.2346 BidSize = 1,000,000
OfferSize = 1,000,000  
QuoteEntryID 2 BidPx = 1.2344 OfferPx = 1.2347 BidSize = 5,000,000
OfferSize = 5,000,000  
QuoteSetID 2 UnderlyingInstrument = EUR/JPY  
QuoteEntryID 1 BidPx = 123.45 OfferPx = 123.46 BidSize = 1,000,000
OfferSize = 1,000,000  
QuoteEntryID 2 BidPx = 123.44 OfferPx = 123.47 BidSize = 5,000,000
OfferSize = 5,000,000  
QuoteEntryID 3 BidPx = 123.43 OfferPx = 123.48 BidSize = 10,000,000
OfferSize = 10,000,000  
QuoteSetID 3 UnderlyingInstrument = EUR/CHF  
QuoteEntryID 1 BidPx = 1.2345 OfferPx = 1.2346 BidSize = 1,000,000
OfferSize = 1,000,000

Use of other Quote Messages in Mass Quoting:

Once the Mass Quote message is submitted to XCDE and after the initial
Mass Quote Acknowledgement – XCDE treats the Quote Entries as separate
quotes. Report of Quote Status is queried using the Quote Status Request
and responded to with the Quote Status Report. Fills are reported by
XCDE for each QuoteEntry using the Execution Report.

# Querying for Mass Quote Status:

Due to the volume of information that can be generated and the short
lived nature of quote status The use of a Quote Status Request for a
Mass Quote is not recommended/supported.

The Mass Quote message format is as follows:

The Mass Quote message can contain quotes for multiple sizes and
instruments to allow for mass quoting (e.g. multiple Stablecoins or
laddered pricing).

The two levels of repeating groups can be used for Instruments and
sizes.

<table>
<thead>
<tr class="header">
<th>Mass​Quote</th>
<th></th>
<th></th>
<th></th>
<th></th>
<th></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><blockquote>
<p>Tag</p>
</blockquote></td>
<td><blockquote>
<p>Name</p>
</blockquote></td>
<td>Req FIX</td>
<td><blockquote>
<p>Description</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><em>Standard​Header</em></td>
<td>Y</td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td>131</td>
<td><blockquote>
<p>Quote​Req​ID</p>
</blockquote></td>
<td></td>
<td><blockquote>
<p>Required when quote is in response to a Quote Request message</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td>117</td>
<td><blockquote>
<p>Quote​ID</p>
</blockquote></td>
<td>Y</td>
<td><blockquote>
<p>Unique identifier for quote</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td>537</td>
<td><blockquote>
<p>Quote​Type</p>
</blockquote></td>
<td>Y</td>
<td><blockquote>
<p>Type of Quote</p>
<p>Default is Indicative if not specified</p>
<p>0 = Indicative</p>
<p>1 = Tradeable</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td>301</td>
<td><blockquote>
<p>Quote​Response​Level</p>
</blockquote></td>
<td></td>
<td><blockquote>
<p>Level of Response requested from receiver of quote messages.</p>
<p>0 = No Acknowledgement</p>
<p>1 = Acknowledge only negative or erroneous quotes</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td>296</td>
<td><blockquote>
<p>No​Quote​Sets</p>
</blockquote></td>
<td>Y</td>
<td><blockquote>
<p>The number of sets of quotes in the message</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td></td>
<td><blockquote>
<p>302</p>
</blockquote></td>
<td><blockquote>
<p>Quote​Set​ID</p>
</blockquote></td>
<td>Y</td>
<td><p>Sequential number for the Quote Set. For a given QuoteID - assumed to start at 1.</p>
<p>Must be the first field in the repeating group.</p></td>
<td></td>
</tr>
<tr class="odd">
<td></td>
<td><blockquote>
<p>367</p>
</blockquote></td>
<td><blockquote>
<p>Quote​Set​Valid​Until​Time</p>
</blockquote></td>
<td></td>
<td>Indicates expiration time of this particular QuoteSet (always expressed in UTC (Universal Time Coordinated, also known as "GMT")</td>
<td></td>
</tr>
<tr class="even">
<td></td>
<td><blockquote>
<p>304</p>
</blockquote></td>
<td><blockquote>
<p>Tot​No​Quote​Entries</p>
</blockquote></td>
<td>Y</td>
<td>Total number of quotes for the quote set across all messages. Should be the sum of all NoQuoteEntries in each message that has repeating quotes that are part of the same quote set.</td>
<td></td>
</tr>
<tr class="odd">
<td></td>
<td><blockquote>
<p>295</p>
</blockquote></td>
<td><blockquote>
<p>No​Quote​Entries</p>
</blockquote></td>
<td>Y</td>
<td>The number of quotes for this Symbol (instrument) (QuoteSet) that follow in this message.</td>
<td></td>
</tr>
<tr class="even">
<td></td>
<td><blockquote>
<p>299</p>
</blockquote></td>
<td><blockquote>
<p>Quote​Entry​ID</p>
</blockquote></td>
<td>Y</td>
<td>Uniquely identifies the quote across the complete set of all quotes for a given quote provider.</td>
<td></td>
</tr>
<tr class="odd">
<td></td>
<td><blockquote>
<p>55</p>
</blockquote></td>
<td><blockquote>
<p>Symbol</p>
</blockquote></td>
<td></td>
<td><p>Common, "human understood" representation of the security. SecurityID value can be specified if no symbol exists (e.g. non-exchange traded Collective Investment Vehicles)</p>
<p>Use "[N/A]" for products which do not have a symbol.</p></td>
<td></td>
</tr>
<tr class="even">
<td></td>
<td><blockquote>
<p>167</p>
</blockquote></td>
<td><blockquote>
<p>Security​Type</p>
</blockquote></td>
<td></td>
<td><p>It is recommended that CFICode be used instead of SecurityType for non-Fixed Income instruments.</p>
<p>Required for Fixed Income. Refer to Volume 7 - Fixed Income</p>
<p>Futures and Options should be specified using the CFICode[461] field instead of SecurityType[167] (Refer to Volume 7 - Recommendations and Guidelines for Futures and Options Markets.)</p>
<p>CASH = Cash</p>
<p>FXFWD = FX Forward</p>
<p>FXSPOT = FX Spot</p>
<p>FXSWAP = FX Swap</p>
<p>NONE = No Security Type</p></td>
<td></td>
</tr>
<tr class="odd">
<td></td>
<td><blockquote>
<p>969</p>
</blockquote></td>
<td><blockquote>
<p>Min​Price​Increment</p>
</blockquote></td>
<td></td>
<td>Minimum price increment for the instrument. Could also be used to represent tick value.</td>
<td></td>
</tr>
<tr class="even">
<td></td>
<td><blockquote>
<p>132</p>
</blockquote></td>
<td><blockquote>
<p>Bid​Px</p>
</blockquote></td>
<td></td>
<td>If F/X quote, should be the "all-in" rate (spot rate adjusted for forward points). Note that either BidPx, OfferPx or both must be specified.</td>
<td></td>
</tr>
<tr class="odd">
<td></td>
<td><blockquote>
<p>133</p>
</blockquote></td>
<td><blockquote>
<p>Offer​Px</p>
</blockquote></td>
<td></td>
<td>If F/X quote, should be the "all-in" rate (spot rate adjusted for forward points). Note that either BidPx, OfferPx or both must be specified.</td>
<td></td>
</tr>
<tr class="even">
<td></td>
<td><blockquote>
<p>134</p>
</blockquote></td>
<td><blockquote>
<p>Bid​Size</p>
</blockquote></td>
<td></td>
<td><p>Quantity of bid</p>
<p>(Prior to FIX 4.2 this field was of type int)</p></td>
<td></td>
</tr>
<tr class="odd">
<td></td>
<td><blockquote>
<p>135</p>
</blockquote></td>
<td><blockquote>
<p>Offer​Size</p>
</blockquote></td>
<td></td>
<td><p>Quantity of offer</p>
<p>(Prior to FIX 4.2 this field was of type int)</p></td>
<td></td>
</tr>
<tr class="even">
<td></td>
<td><blockquote>
<p>60</p>
</blockquote></td>
<td><blockquote>
<p>Transact​Time</p>
</blockquote></td>
<td></td>
<td>Timestamp when the business transaction represented by the message occurred.</td>
<td></td>
</tr>
<tr class="odd">
<td></td>
<td><blockquote>
<p>64</p>
</blockquote></td>
<td><blockquote>
<p>Settl​Date</p>
</blockquote></td>
<td></td>
<td>Can be used with forex quotes to specify a specific "value date"</td>
<td></td>
</tr>
<tr class="even">
<td></td>
<td><blockquote>
<p>15</p>
</blockquote></td>
<td><blockquote>
<p>Currency</p>
</blockquote></td>
<td></td>
<td>Can be used to specify the currency of the quoted price.</td>
<td></td>
</tr>
<tr class="odd">
<td></td>
<td><blockquote>
<p>775</p>
</blockquote></td>
<td><blockquote>
<p>Booking​Type</p>
</blockquote></td>
<td></td>
<td><p>Method for booking out this order. Used when notifying a broker that an order to be settled by that broker is to be booked out as an OTC derivative (e.g. CFD or similar).</p>
<p>0 = Regular booking (Cash)</p>
<p>1 = CFD (Contract for difference)</p></td>
<td></td>
</tr>
<tr class="even">
<td><em>Standard​Trailer</em></td>
<td>Y</td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td></td>
<td></td>
<td></td>
<td>Mass​Quote</td>
<td></td>
<td></td>
</tr>
</tbody>
</table>

<span id="_Toc310938686" class="anchor"></span>Mass Quote
Acknowledgement

Mass Quote Acknowledgement is used in response to a Mass Quote message.
The Mass Quote Acknowledgement reports the reason an entire quote is
rejected with (QuoteRejectReason\[300\]), or in the event that one quote
entry is rejected, with (QuoteEntryRejectReason\[368\]).

Users can set the level of response to a Mass Quote message using the
QuoteResponseLevel\[301\] field.

The Mass Quote Acknowledgement message format is as follows:

Mass Quote Acknowledgement is used as the application level response to
a Mass Quote message.

<table>
<thead>
<tr class="header">
<th>Mass​Quote​Acknowledgement</th>
<th></th>
<th></th>
<th></th>
<th></th>
<th></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><blockquote>
<p>Tag</p>
</blockquote></td>
<td><blockquote>
<p>Name</p>
</blockquote></td>
<td>Req FIX</td>
<td><blockquote>
<p>Description</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><em>Standard​Header</em></td>
<td>Y</td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td>131</td>
<td><blockquote>
<p>Quote​Req​ID</p>
</blockquote></td>
<td></td>
<td><blockquote>
<p>Required when acknowledgment is in response to a Quote Request message</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td>117</td>
<td><blockquote>
<p>Quote​ID</p>
</blockquote></td>
<td></td>
<td><blockquote>
<p>Required when acknowledgment is in response to a Mass Quote, mass Quote Cancel or mass Quote Status Request message. Maps to:</p>
<p>- QuoteID(117) of a Mass Quote</p>
<p>- QuoteMsgID(1166) of Quote Cancel</p>
<p>- QuoteStatusReqID(649) of Quote Status Request</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td>297</td>
<td><blockquote>
<p>Quote​Status</p>
</blockquote></td>
<td>Y</td>
<td><blockquote>
<p>Status of the mass quote acknowledgement.</p>
<p>1 = Cancel for Symbol(s)</p>
<p>5 = Rejected</p>
<p>17 = Canceled</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td>300</td>
<td><blockquote>
<p>Quote​Reject​Reason</p>
</blockquote></td>
<td></td>
<td><blockquote>
<p>Reason Quote was rejected.</p>
<p>1 = Unknown Symbol (security)</p>
<p>5 = Unknown Quote</p>
<p>8 = Invalid price</p>
<p>99 = Other</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td>301</td>
<td><blockquote>
<p>Quote​Response​Level</p>
</blockquote></td>
<td></td>
<td><blockquote>
<p>Level of Response requested from receiver of quote messages. Is echoed back to the counterparty.</p>
<p>0 = No Acknowledgement</p>
<p>1 = Acknowledge only negative or erroneous quotes</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td>537</td>
<td><blockquote>
<p>Quote​Type</p>
</blockquote></td>
<td></td>
<td><blockquote>
<p>Type of Quote</p>
<p>0 = Indicative</p>
<p>1 = Tradeable</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td>298</td>
<td><blockquote>
<p>Quote​Cancel​Type</p>
</blockquote></td>
<td></td>
<td><blockquote>
<p>Identifies the type of quote cancel.</p>
<p>4 = Cancel All Quotes</p>
<p>5 = Cancel quote specified in QuoteID</p>
<p>6 = Cancel by QuoteType(537)</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td>58</td>
<td><blockquote>
<p>Text</p>
</blockquote></td>
<td></td>
<td><blockquote>
<p>Free format text string</p>
<p>Can be used to elaborate on the reject reason</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td>296</td>
<td><blockquote>
<p>No​Quote​Sets</p>
</blockquote></td>
<td></td>
<td><blockquote>
<p>The number of sets of quotes in the message</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td></td>
<td><blockquote>
<p>302</p>
</blockquote></td>
<td><blockquote>
<p>Quote​Set​ID</p>
</blockquote></td>
<td></td>
<td>First field in repeating group. Required if NoQuoteSets &gt; 0</td>
<td></td>
</tr>
<tr class="odd">
<td></td>
<td><blockquote>
<p>304</p>
</blockquote></td>
<td><blockquote>
<p>Tot​No​Quote​Entries</p>
</blockquote></td>
<td></td>
<td><p>Total number of quotes for the quote set across all messages. Should be the sum of all NoQuoteEntries in each message that has repeating quotes that are part of the same quote set.</p>
<p>Required if NoQuoteEntries &gt; 0</p></td>
<td></td>
</tr>
<tr class="even">
<td></td>
<td><blockquote>
<p>1168</p>
</blockquote></td>
<td><blockquote>
<p>Tot​No​Cxld​Quotes</p>
</blockquote></td>
<td></td>
<td>Total number of quotes canceled for the quote set across all messages.</td>
<td></td>
</tr>
<tr class="odd">
<td></td>
<td><blockquote>
<p>1169</p>
</blockquote></td>
<td><blockquote>
<p>Tot​No​Acc​Quotes</p>
</blockquote></td>
<td></td>
<td>Total number of quotes accepted for the quote set across all messages.</td>
<td></td>
</tr>
<tr class="even">
<td></td>
<td><blockquote>
<p>1170</p>
</blockquote></td>
<td><blockquote>
<p>Tot​No​Rej​Quotes</p>
</blockquote></td>
<td></td>
<td>Total number of quotes rejected for the quote set across all messages.</td>
<td></td>
</tr>
<tr class="odd">
<td></td>
<td><blockquote>
<p>295</p>
</blockquote></td>
<td><blockquote>
<p>No​Quote​Entries</p>
</blockquote></td>
<td></td>
<td>The number of quotes for this Symbol (QuoteSet) that follow in this message.</td>
<td></td>
</tr>
<tr class="even">
<td></td>
<td><blockquote>
<p>299</p>
</blockquote></td>
<td><blockquote>
<p>Quote​Entry​ID</p>
</blockquote></td>
<td></td>
<td><p>Uniquely identifies the quote across the complete set of all quotes for a given quote provider.</p>
<p>First field in repeating group. Required if NoQuoteEntries &gt; 0.</p></td>
<td></td>
</tr>
<tr class="odd">
<td></td>
<td><blockquote>
<p>55</p>
</blockquote></td>
<td><blockquote>
<p>Symbol</p>
</blockquote></td>
<td></td>
<td><p>Common, "human understood" representation of the security. SecurityID value can be specified if no symbol exists (e.g. non-exchange traded Collective Investment Vehicles)</p>
<p>Use "[N/A]" for products which do not have a symbol.</p></td>
<td></td>
</tr>
<tr class="even">
<td></td>
<td><blockquote>
<p>167</p>
</blockquote></td>
<td><blockquote>
<p>Security​Type</p>
</blockquote></td>
<td></td>
<td><p>It is recommended that CFICode be used instead of SecurityType for non-Fixed Income instruments.</p>
<p>Required for Fixed Income. Refer to Volume 7 - Fixed Income</p>
<p>Futures and Options should be specified using the CFICode[461] field instead of SecurityType[167] (Refer to Volume 7 - Recommendations and Guidelines for Futures and Options Markets.)</p>
<p>CASH = Cash</p>
<p>FXFWD = FX Forward</p>
<p>FXSPOT = FX Spot</p>
<p>FXSWAP = FX Swap</p>
<p>NONE = No Security Type</p></td>
<td></td>
</tr>
<tr class="odd">
<td></td>
<td><blockquote>
<p>969</p>
</blockquote></td>
<td><blockquote>
<p>Min​Price​Increment</p>
</blockquote></td>
<td></td>
<td>Minimum price increment for the instrument. Could also be used to represent tick value.</td>
<td></td>
</tr>
<tr class="even">
<td></td>
<td><blockquote>
<p>1167</p>
</blockquote></td>
<td><blockquote>
<p>Quote​Entry​Status</p>
</blockquote></td>
<td></td>
<td><p>Identifies the status of an individual quote. See also QuoteStatus(297) which is used for single Quotes.</p>
<p>0 = Accepted</p>
<p>5 = Rejected</p>
<p>6 = Removed from Market</p>
<p>7 = Expired</p></td>
<td></td>
</tr>
<tr class="odd">
<td></td>
<td><blockquote>
<p>368</p>
</blockquote></td>
<td><blockquote>
<p>Quote​Entry​Reject​Reason</p>
</blockquote></td>
<td></td>
<td><p>Reason Quote Entry was rejected.</p>
<p>1 = Unknown Symbol (security)</p>
<p>5 = Unknown Quote</p>
<p>8 = Invalid price</p>
<p>99 = Other</p></td>
<td></td>
</tr>
<tr class="even">
<td><em>Standard​Trailer</em></td>
<td>Y</td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td></td>
<td></td>
<td></td>
<td>Mass​Quote​Acknowledgement</td>
<td></td>
<td></td>
</tr>
</tbody>
</table>

<span id="_Toc227923359" class="anchor"></span>

Execution Report Acknowledgement

The Execution Report Acknowledgement message is required from every User
receiving a fill or partial fill from XCDE on a Quote message, to notify
XCDE that he received his execution report.

Failure to acknowledge an execution report on a quote within a
reasonable time (e.g. 5 sec.) will disable all quotes from that User and
prevent the User from making other quotes. An offline contingency
procedure from XCDE will ascertain that the User has received all his
fills before restarting normal operations.

Execution Report Acknowledgement

  
<span id="_Toc310938688" class="anchor"></span>ANNEX 1

The Execution Report Acknowledgement message is required to notify the
system, ECN that an electronically received execution has either been
accepted.

<table>
<thead>
<tr class="header">
<th>Execution​Acknowledgement</th>
<th></th>
<th></th>
<th></th>
<th></th>
<th></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><blockquote>
<p>Tag</p>
</blockquote></td>
<td><blockquote>
<p>Name</p>
</blockquote></td>
<td>Req FIX</td>
<td><blockquote>
<p>Description</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><em>Standard​Header</em></td>
<td>Y</td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td>37</td>
<td><blockquote>
<p>Order​ID</p>
</blockquote></td>
<td>Y</td>
<td><blockquote>
<p>Unique identifier for Order as assigned by system, ECN. Uniqueness must be guaranteed (best practice = embedding a date within the OrderID field to assure uniqueness across days).</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td>11</td>
<td><blockquote>
<p>Cl​Ord​ID</p>
</blockquote></td>
<td></td>
<td><blockquote>
<p>Conditionally required if the Execution Report message contains a ClOrdID.</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td>1036</td>
<td><blockquote>
<p>Exec​Ack​Status</p>
</blockquote></td>
<td>Y</td>
<td><blockquote>
<p>Indicates the status of the execution acknowledgement. The "received, not yet processed" is an optional intermediary status that can be used to notify the counterparty that the Execution Report has been received.</p>
<p>1 = Accepted</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td>17</td>
<td><blockquote>
<p>Exec​ID</p>
</blockquote></td>
<td>Y</td>
<td><blockquote>
<p>The ExecID of the Execution Report being acknowledged.</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td>55</td>
<td><blockquote>
<p>Symbol</p>
</blockquote></td>
<td></td>
<td><blockquote>
<p>Common, "human understood" representation of the security. SecurityID value can be specified if no symbol exists (e.g. non-exchange traded Collective Investment Vehicles)</p>
<p>Use "[N/A]" for products which do not have a symbol.</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td>167</td>
<td><blockquote>
<p>Security​Type</p>
</blockquote></td>
<td></td>
<td><blockquote>
<p>It is recommended that CFICode be used instead of SecurityType for non-Fixed Income instruments.</p>
<p>Required for Fixed Income. Refer to Volume 7 - Fixed Income</p>
<p>Futures and Options should be specified using the CFICode[461] field instead of SecurityType[167] (Refer to Volume 7 - Recommendations and Guidelines for Futures and Options Markets.)</p>
<p>CASH = Cash</p>
<p>FXFWD = FX Forward</p>
<p>FXSPOT = FX Spot</p>
<p>FXSWAP = FX Swap</p>
<p>NONE = No Security Type</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td>969</td>
<td><blockquote>
<p>Min​Price​Increment</p>
</blockquote></td>
<td></td>
<td><blockquote>
<p>Minimum price increment for the instrument. Could also be used to represent tick value.</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td>54</td>
<td><blockquote>
<p>Side</p>
</blockquote></td>
<td>Y</td>
<td><blockquote>
<p>Side of order (see Volume : "Glossary" for value definitions)</p>
<p>1 = Buy</p>
<p>2 = Sell</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td>38</td>
<td><blockquote>
<p>Order​Qty</p>
</blockquote></td>
<td>Y</td>
<td><blockquote>
<p>One of CashOrderQty, OrderQty, or (for CIV only) OrderPercent is required. Note that unless otherwise specified, only one of CashOrderQty, OrderQty, or OrderPercent should be specified.</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td>32</td>
<td><blockquote>
<p>Last​Qty</p>
</blockquote></td>
<td>Y</td>
<td><blockquote>
<p>Conditionally required if specified on the Execution Report</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td>31</td>
<td><blockquote>
<p>Last​Px</p>
</blockquote></td>
<td>Y</td>
<td><blockquote>
<p>Conditionally Required if specified on the Execution Report</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td>58</td>
<td><blockquote>
<p>Text</p>
</blockquote></td>
<td></td>
<td><blockquote>
<p>Conditionally required if DKReason = "other"</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><em>Standard​Trailer</em></td>
<td>Y</td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td></td>
<td></td>
<td></td>
<td>Execution​Acknowledgement</td>
<td></td>
<td></td>
</tr>
</tbody>
</table>

1.  #### Trade Component Blocks
    
    This section lists component blocks commonly used by trade messages
    defined in XCDE’s specification. Common Component block definitions
    can be found in Volume 1 of the specification.

##### ExecInstRules component block

<table>
<thead>
<tr class="header">
<th>Exec​Inst​Rules</th>
<th></th>
<th></th>
<th></th>
<th></th>
<th></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><blockquote>
<p>Tag</p>
</blockquote></td>
<td><blockquote>
<p>Name</p>
</blockquote></td>
<td>Req FIX</td>
<td><blockquote>
<p>Description</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td></td>
<td></td>
<td></td>
<td>Exec​Inst​Rules</td>
<td></td>
<td></td>
</tr>
</tbody>
</table>

##### TimeInForceRules component block

<table>
<thead>
<tr class="header">
<th>Time​In​Force​Rules</th>
<th></th>
<th></th>
<th></th>
<th></th>
<th></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><blockquote>
<p>Tag</p>
</blockquote></td>
<td><blockquote>
<p>Name</p>
</blockquote></td>
<td>Req FIX</td>
<td><blockquote>
<p>Description</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td></td>
<td></td>
<td></td>
<td>Time​In​Force​Rules</td>
<td></td>
<td></td>
</tr>
</tbody>
</table>

##### OrdTypeRules component block

<table>
<thead>
<tr class="header">
<th>Ord​Type​Rules</th>
<th></th>
<th></th>
<th></th>
<th></th>
<th></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><blockquote>
<p>Tag</p>
</blockquote></td>
<td><blockquote>
<p>Name</p>
</blockquote></td>
<td>Req FIX</td>
<td><blockquote>
<p>Description</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td></td>
<td></td>
<td></td>
<td>Ord​Type​Rules</td>
<td></td>
<td></td>
</tr>
</tbody>
</table>

#### Market Structure Reference Data Component Blocks

This section lists the component blocks used exclusively by the messages
defined for Market Structure Reference Data.

##### TradingSessionRules component block

<table>
<thead>
<tr class="header">
<th>Trading​Session​Rules</th>
<th></th>
<th></th>
<th></th>
<th></th>
<th></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><blockquote>
<p>Tag</p>
</blockquote></td>
<td><blockquote>
<p>Name</p>
</blockquote></td>
<td>Req FIX</td>
<td><blockquote>
<p>Description</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td></td>
<td></td>
<td></td>
<td>Trading​Session​Rules</td>
<td></td>
<td></td>
</tr>
</tbody>
</table>

##### BaseTradingRules component block

<table>
<thead>
<tr class="header">
<th>Base​Trading​Rules</th>
<th></th>
<th></th>
<th></th>
<th></th>
<th></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><blockquote>
<p>Tag</p>
</blockquote></td>
<td><blockquote>
<p>Name</p>
</blockquote></td>
<td>Req FIX</td>
<td><blockquote>
<p>Description</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td></td>
<td></td>
<td></td>
<td>Base​Trading​Rules</td>
<td></td>
<td></td>
</tr>
</tbody>
</table>

#### Quotation / Negotiation Component Blocks

This section lists the component blocks used exclusively by the messages
defined for Quotation / Negotiation.

##### QuotCxlEntriesGrp component block

<table>
<thead>
<tr class="header">
<th>Quot​Cxl​Entries​Grp</th>
<th></th>
<th></th>
<th></th>
<th></th>
<th></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><blockquote>
<p>Tag</p>
</blockquote></td>
<td><blockquote>
<p>Name</p>
</blockquote></td>
<td>Req FIX</td>
<td><blockquote>
<p>Description</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td>295</td>
<td><blockquote>
<p>No​Quote​Entries</p>
</blockquote></td>
<td></td>
<td><blockquote>
<p>The number of securities (instruments) whose quotes are to be canceled</p>
<p>Not required when cancelling all quotes.</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td></td>
<td><blockquote>
<p>55</p>
</blockquote></td>
<td><blockquote>
<p>Symbol</p>
</blockquote></td>
<td></td>
<td><p>Common, "human understood" representation of the security. SecurityID value can be specified if no symbol exists (e.g. non-exchange traded Collective Investment Vehicles)</p>
<p>Use "[N/A]" for products which do not have a symbol.</p></td>
<td></td>
</tr>
<tr class="even">
<td></td>
<td><blockquote>
<p>167</p>
</blockquote></td>
<td><blockquote>
<p>Security​Type</p>
</blockquote></td>
<td></td>
<td><p>It is recommended that CFICode be used instead of SecurityType for non-Fixed Income instruments.</p>
<p>Required for Fixed Income. Refer to Volume 7 - Fixed Income</p>
<p>Futures and Options should be specified using the CFICode[461] field instead of SecurityType[167] (Refer to Volume 7 - Recommendations and Guidelines for Futures and Options Markets.)</p>
<p>CASH = Cash</p>
<p>FXFWD = FX Forward</p>
<p>FXSPOT = FX Spot</p>
<p>FXSWAP = FX Swap</p>
<p>NONE = No Security Type</p></td>
<td></td>
</tr>
<tr class="odd">
<td></td>
<td><blockquote>
<p>969</p>
</blockquote></td>
<td><blockquote>
<p>Min​Price​Increment</p>
</blockquote></td>
<td></td>
<td>Minimum price increment for the instrument. Could also be used to represent tick value.</td>
<td></td>
</tr>
<tr class="even">
<td></td>
<td></td>
<td></td>
<td>Quot​Cxl​Entries​Grp</td>
<td></td>
<td></td>
</tr>
</tbody>
</table>

##### QuotEntryGrp component block

<table>
<thead>
<tr class="header">
<th>Quot​Entry​Grp</th>
<th></th>
<th></th>
<th></th>
<th></th>
<th></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><blockquote>
<p>Tag</p>
</blockquote></td>
<td><blockquote>
<p>Name</p>
</blockquote></td>
<td>Req FIX</td>
<td><blockquote>
<p>Description</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td>295</td>
<td><blockquote>
<p>No​Quote​Entries</p>
</blockquote></td>
<td>Y</td>
<td><blockquote>
<p>The number of quotes for this Symbol (instrument) (QuoteSet) that follow in this message.</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td></td>
<td><blockquote>
<p>299</p>
</blockquote></td>
<td><blockquote>
<p>Quote​Entry​ID</p>
</blockquote></td>
<td>Y</td>
<td>Uniquely identifies the quote across the complete set of all quotes for a given quote provider.</td>
<td></td>
</tr>
<tr class="even">
<td></td>
<td><blockquote>
<p>55</p>
</blockquote></td>
<td><blockquote>
<p>Symbol</p>
</blockquote></td>
<td></td>
<td><p>Common, "human understood" representation of the security. SecurityID value can be specified if no symbol exists (e.g. non-exchange traded Collective Investment Vehicles)</p>
<p>Use "[N/A]" for products which do not have a symbol.</p></td>
<td></td>
</tr>
<tr class="odd">
<td></td>
<td><blockquote>
<p>167</p>
</blockquote></td>
<td><blockquote>
<p>Security​Type</p>
</blockquote></td>
<td></td>
<td><p>It is recommended that CFICode be used instead of SecurityType for non-Fixed Income instruments.</p>
<p>Required for Fixed Income. Refer to Volume 7 - Fixed Income</p>
<p>Futures and Options should be specified using the CFICode[461] field instead of SecurityType[167] (Refer to Volume 7 - Recommendations and Guidelines for Futures and Options Markets.)</p>
<p>CASH = Cash</p>
<p>FXFWD = FX Forward</p>
<p>FXSPOT = FX Spot</p>
<p>FXSWAP = FX Swap</p>
<p>NONE = No Security Type</p></td>
<td></td>
</tr>
<tr class="even">
<td></td>
<td><blockquote>
<p>969</p>
</blockquote></td>
<td><blockquote>
<p>Min​Price​Increment</p>
</blockquote></td>
<td></td>
<td>Minimum price increment for the instrument. Could also be used to represent tick value.</td>
<td></td>
</tr>
<tr class="odd">
<td></td>
<td><blockquote>
<p>132</p>
</blockquote></td>
<td><blockquote>
<p>Bid​Px</p>
</blockquote></td>
<td></td>
<td>If F/X quote, should be the "all-in" rate (spot rate adjusted for forward points). Note that either BidPx, OfferPx or both must be specified.</td>
<td></td>
</tr>
<tr class="even">
<td></td>
<td><blockquote>
<p>133</p>
</blockquote></td>
<td><blockquote>
<p>Offer​Px</p>
</blockquote></td>
<td></td>
<td>If F/X quote, should be the "all-in" rate (spot rate adjusted for forward points). Note that either BidPx, OfferPx or both must be specified.</td>
<td></td>
</tr>
<tr class="odd">
<td></td>
<td><blockquote>
<p>134</p>
</blockquote></td>
<td><blockquote>
<p>Bid​Size</p>
</blockquote></td>
<td></td>
<td><p>Quantity of bid</p>
<p>(Prior to FIX 4.2 this field was of type int)</p></td>
<td></td>
</tr>
<tr class="even">
<td></td>
<td><blockquote>
<p>135</p>
</blockquote></td>
<td><blockquote>
<p>Offer​Size</p>
</blockquote></td>
<td></td>
<td><p>Quantity of offer</p>
<p>(Prior to FIX 4.2 this field was of type int)</p></td>
<td></td>
</tr>
<tr class="odd">
<td></td>
<td><blockquote>
<p>60</p>
</blockquote></td>
<td><blockquote>
<p>Transact​Time</p>
</blockquote></td>
<td></td>
<td>Timestamp when the business transaction represented by the message occurred.</td>
<td></td>
</tr>
<tr class="even">
<td></td>
<td><blockquote>
<p>64</p>
</blockquote></td>
<td><blockquote>
<p>Settl​Date</p>
</blockquote></td>
<td></td>
<td>Can be used with forex quotes to specify a specific "value date"</td>
<td></td>
</tr>
<tr class="odd">
<td></td>
<td><blockquote>
<p>15</p>
</blockquote></td>
<td><blockquote>
<p>Currency</p>
</blockquote></td>
<td></td>
<td>Can be used to specify the currency of the quoted price.</td>
<td></td>
</tr>
<tr class="even">
<td></td>
<td><blockquote>
<p>775</p>
</blockquote></td>
<td><blockquote>
<p>Booking​Type</p>
</blockquote></td>
<td></td>
<td><p>Method for booking out this order. Used when notifying a broker that an order to be settled by that broker is to be booked out as an OTC derivative (e.g. CFD or similar).</p>
<p>0 = Regular booking (Cash)</p>
<p>1 = CFD (Contract for difference)</p></td>
<td></td>
</tr>
<tr class="odd">
<td></td>
<td></td>
<td></td>
<td>Quot​Entry​Grp</td>
<td></td>
<td></td>
</tr>
</tbody>
</table>

##### QuotQualGrp component block

<table>
<thead>
<tr class="header">
<th>Quot​Qual​Grp</th>
<th></th>
<th></th>
<th></th>
<th></th>
<th></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><blockquote>
<p>Tag</p>
</blockquote></td>
<td><blockquote>
<p>Name</p>
</blockquote></td>
<td>Req FIX</td>
<td><blockquote>
<p>Description</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td>735</td>
<td><blockquote>
<p>No​Quote​Qualifiers</p>
</blockquote></td>
<td></td>
<td><blockquote>
<p>Number of repeating groups of QuoteQualifiers (695).</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td></td>
<td><blockquote>
<p>695</p>
</blockquote></td>
<td><blockquote>
<p>Quote​Qualifier</p>
</blockquote></td>
<td></td>
<td><p>Required if NoQuoteQualifiers &gt; 1</p>
<p>A = All or None (AON)</p></td>
<td></td>
</tr>
<tr class="even">
<td></td>
<td></td>
<td></td>
<td>Quot​Qual​Grp</td>
<td></td>
<td></td>
</tr>
</tbody>
</table>

##### QuotReqGrp component block

<table>
<thead>
<tr class="header">
<th>Quot​Req​Grp</th>
<th></th>
<th></th>
<th></th>
<th></th>
<th></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><blockquote>
<p>Tag</p>
</blockquote></td>
<td><blockquote>
<p>Name</p>
</blockquote></td>
<td>Req FIX</td>
<td><blockquote>
<p>Description</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td>146</td>
<td><blockquote>
<p>No​Related​Sym</p>
</blockquote></td>
<td>Y</td>
<td><blockquote>
<p>Number of related symbols (instruments) in Request</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td></td>
<td><blockquote>
<p>55</p>
</blockquote></td>
<td><blockquote>
<p>Symbol</p>
</blockquote></td>
<td></td>
<td><p>Common, "human understood" representation of the security. SecurityID value can be specified if no symbol exists (e.g. non-exchange traded Collective Investment Vehicles)</p>
<p>Use "[N/A]" for products which do not have a symbol.</p></td>
<td></td>
</tr>
<tr class="even">
<td></td>
<td><blockquote>
<p>167</p>
</blockquote></td>
<td><blockquote>
<p>Security​Type</p>
</blockquote></td>
<td></td>
<td><p>It is recommended that CFICode be used instead of SecurityType for non-Fixed Income instruments.</p>
<p>Required for Fixed Income. Refer to Volume 7 - Fixed Income</p>
<p>Futures and Options should be specified using the CFICode[461] field instead of SecurityType[167] (Refer to Volume 7 - Recommendations and Guidelines for Futures and Options Markets.)</p>
<p>CASH = Cash</p>
<p>FXFWD = FX Forward</p>
<p>FXSPOT = FX Spot</p>
<p>FXSWAP = FX Swap</p>
<p>NONE = No Security Type</p></td>
<td></td>
</tr>
<tr class="odd">
<td></td>
<td><blockquote>
<p>969</p>
</blockquote></td>
<td><blockquote>
<p>Min​Price​Increment</p>
</blockquote></td>
<td></td>
<td>Minimum price increment for the instrument. Could also be used to represent tick value.</td>
<td></td>
</tr>
<tr class="even">
<td></td>
<td><blockquote>
<p>537</p>
</blockquote></td>
<td><blockquote>
<p>Quote​Type</p>
</blockquote></td>
<td></td>
<td><p>Type of quote being requested from counterparty or market (e.g. Indicative, Firm, or Restricted Tradeable)</p>
<p>0 = Indicative</p>
<p>1 = Tradeable</p></td>
<td></td>
</tr>
<tr class="odd">
<td></td>
<td><blockquote>
<p>54</p>
</blockquote></td>
<td><blockquote>
<p>Side</p>
</blockquote></td>
<td></td>
<td><p>If OrdType = "Forex - Swap", should be the side of the future portion of a F/X swap. The absence of a side implies that a two-sided quote is being requested.</p>
<p>For single instrument use. FX values, 1 = Buy, 2 = Sell; This is from the perspective of the Initiator. If absent then a two-sided quote is being requested for spot or forward.</p>
<p>1 = Buy</p>
<p>2 = Sell</p></td>
<td></td>
</tr>
<tr class="even">
<td></td>
<td><blockquote>
<p>38</p>
</blockquote></td>
<td><blockquote>
<p>Order​Qty</p>
</blockquote></td>
<td>Y</td>
<td>One of CashOrderQty, OrderQty, or (for CIV only) OrderPercent is required. Note that unless otherwise specified, only one of CashOrderQty, OrderQty, or OrderPercent should be specified.</td>
<td></td>
</tr>
<tr class="odd">
<td></td>
<td><blockquote>
<p>63</p>
</blockquote></td>
<td><blockquote>
<p>Settl​Type</p>
</blockquote></td>
<td></td>
<td><p>For NDFs either SettlType (specifying the tenor) or SettlDate must be specified.</p>
<p>0 = Regular / FX Spot settlement (T+1 or T+2 depending on currency)</p>
<p>1 = Cash (TOD / T+0)</p>
<p>2 = Next Day (TOM / T+1)</p>
<p>B = Broken date - for FX expressing non-standard tenor, SettlDate (64) must be specified</p></td>
<td></td>
</tr>
<tr class="even">
<td></td>
<td><blockquote>
<p>64</p>
</blockquote></td>
<td><blockquote>
<p>Settl​Date</p>
</blockquote></td>
<td></td>
<td><p>Can be used (e.g. with forex quotes) to specify the desired "value date".</p>
<p>For NDFs either SettlType (specifying the tenor) or SettlDate must be specified.</p></td>
<td></td>
</tr>
<tr class="odd">
<td></td>
<td><blockquote>
<p>193</p>
</blockquote></td>
<td><blockquote>
<p>Settl​Date2</p>
</blockquote></td>
<td></td>
<td>Can be used with OrdType = "Forex - Swap" to specify the "value date" for the future portion of a F/X swap.</td>
<td></td>
</tr>
<tr class="even">
<td></td>
<td><blockquote>
<p>192</p>
</blockquote></td>
<td><blockquote>
<p>Order​Qty2</p>
</blockquote></td>
<td></td>
<td>Can be used with OrdType = "Forex - Swap" to specify the order quantity for the future portion of a F/X swap.</td>
<td></td>
</tr>
<tr class="odd">
<td></td>
<td><blockquote>
<p>15</p>
</blockquote></td>
<td><blockquote>
<p>Currency</p>
</blockquote></td>
<td></td>
<td>Can be used to specify the desired currency of the quoted price. May differ from the 'normal' trading currency of the instrument being quote requested.</td>
<td></td>
</tr>
<tr class="even">
<td></td>
<td><blockquote>
<p>1</p>
</blockquote></td>
<td><blockquote>
<p>Account</p>
</blockquote></td>
<td></td>
<td>Account mnemonic as agreed between Clearing and institution.</td>
<td></td>
</tr>
<tr class="odd">
<td></td>
<td><blockquote>
<p>735</p>
</blockquote></td>
<td><blockquote>
<p>No​Quote​Qualifiers</p>
</blockquote></td>
<td></td>
<td>Number of repeating groups of QuoteQualifiers (695).</td>
<td></td>
</tr>
<tr class="even">
<td></td>
<td><blockquote>
<p>695</p>
</blockquote></td>
<td><blockquote>
<p>Quote​Qualifier</p>
</blockquote></td>
<td></td>
<td><p>Required if NoQuoteQualifiers &gt; 1</p>
<p>A = All or None (AON)</p></td>
<td></td>
</tr>
<tr class="odd">
<td></td>
<td><blockquote>
<p>126</p>
</blockquote></td>
<td><blockquote>
<p>Expire​Time</p>
</blockquote></td>
<td></td>
<td>The time when Quote Request will expire.</td>
<td></td>
</tr>
<tr class="even">
<td></td>
<td><blockquote>
<p>60</p>
</blockquote></td>
<td><blockquote>
<p>Transact​Time</p>
</blockquote></td>
<td>Y</td>
<td>Time transaction was entered</td>
<td></td>
</tr>
<tr class="odd">
<td></td>
<td><blockquote>
<p>453</p>
</blockquote></td>
<td><blockquote>
<p>No​Party​IDs</p>
</blockquote></td>
<td></td>
<td>Repeating group below should contain unique combinations of PartyID, PartyIDSource, and PartyRole</td>
<td></td>
</tr>
<tr class="even">
<td></td>
<td><blockquote>
<p>448</p>
</blockquote></td>
<td><blockquote>
<p>Party​ID</p>
</blockquote></td>
<td></td>
<td>Used to identify source of PartyID. Required if PartyIDSource is specified. Required if NoPartyIDs &gt; 0.</td>
<td></td>
</tr>
<tr class="odd">
<td></td>
<td><blockquote>
<p>452</p>
</blockquote></td>
<td><blockquote>
<p>Party​Role</p>
</blockquote></td>
<td></td>
<td><p>Identifies the type of PartyID (e.g. Executing Broker). Required if NoPartyIDs &gt; 0.</p>
<p>1 = Executing Firm (formerly FIX 4.2 ExecBroker)</p>
<p>3 = Client ID (formerly FIX 4.2 ClientID)</p>
<p>4 = Clearing Firm (formerly FIX 4.2 ClearingFirm)</p>
<p>16 = Executing System</p>
<p>21 = Clearing Organization</p>
<p>22 = Exchange</p>
<p>28 = Custodian</p>
<p>35 = Liquidity provider</p>
<p>49 = Asset Manager</p>
<p>56 = Acceptable Counterparty</p>
<p>66 = Market Maker</p>
<p>67 = Investment Firm</p>
<p>73 = Execution Venue</p>
<p>75 = Location ID</p>
<p>76 = Desk ID</p>
<p>79 = Prime Broker providing General Trade Services</p>
<p>83 = Clearing Account</p>
<p>84 = Acceptable Settling Counterparty</p></td>
<td></td>
</tr>
<tr class="even">
<td></td>
<td><blockquote>
<p>802</p>
</blockquote></td>
<td><blockquote>
<p>No​Party​Sub​IDs</p>
</blockquote></td>
<td></td>
<td>Number of PartySubID (523)and PartySubIDType (803) entries</td>
<td></td>
</tr>
<tr class="odd">
<td></td>
<td><blockquote>
<p>523</p>
</blockquote></td>
<td><blockquote>
<p>Party​Sub​ID</p>
</blockquote></td>
<td></td>
<td>Sub-identifier (e.g. Clearing Account for PartyRole (452)=Clearing Firm, Locate ID # for PartyRole=Locate/Lending Firm, etc). Not required when using PartyID (448), PartyIDSource (447), and PartyRole.</td>
<td></td>
</tr>
<tr class="even">
<td></td>
<td><blockquote>
<p>803</p>
</blockquote></td>
<td><blockquote>
<p>Party​Sub​IDType</p>
</blockquote></td>
<td></td>
<td><p>Type of PartySubID (523) value</p>
<p>4000+ = Reserved and available for bi-laterally agreed upon user defined values</p>
<p>1 = Firm</p>
<p>2 = Person</p>
<p>3 = System</p>
<p>5 = Full legal name of firm</p>
<p>13 = Regulatory status (for confirmation purposes)</p>
<p>28 = Market maker</p>
<p>29 = Eligible counterparty</p>
<p>30 = Professional client</p>
<p>32 = Execution venue</p></td>
<td></td>
</tr>
<tr class="odd">
<td></td>
<td></td>
<td></td>
<td>Quot​Req​Grp</td>
<td></td>
<td></td>
</tr>
</tbody>
</table>

##### QuotReqRjctGrp component block

<table>
<thead>
<tr class="header">
<th>Quot​Req​Rjct​Grp</th>
<th></th>
<th></th>
<th></th>
<th></th>
<th></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><blockquote>
<p>Tag</p>
</blockquote></td>
<td><blockquote>
<p>Name</p>
</blockquote></td>
<td>Req FIX</td>
<td><blockquote>
<p>Description</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td>146</td>
<td><blockquote>
<p>No​Related​Sym</p>
</blockquote></td>
<td>Y</td>
<td><blockquote>
<p>Number of related symbols (instruments) in Request</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td></td>
<td><blockquote>
<p>55</p>
</blockquote></td>
<td><blockquote>
<p>Symbol</p>
</blockquote></td>
<td></td>
<td><p>Common, "human understood" representation of the security. SecurityID value can be specified if no symbol exists (e.g. non-exchange traded Collective Investment Vehicles)</p>
<p>Use "[N/A]" for products which do not have a symbol.</p></td>
<td></td>
</tr>
<tr class="even">
<td></td>
<td><blockquote>
<p>167</p>
</blockquote></td>
<td><blockquote>
<p>Security​Type</p>
</blockquote></td>
<td></td>
<td><p>It is recommended that CFICode be used instead of SecurityType for non-Fixed Income instruments.</p>
<p>Required for Fixed Income. Refer to Volume 7 - Fixed Income</p>
<p>Futures and Options should be specified using the CFICode[461] field instead of SecurityType[167] (Refer to Volume 7 - Recommendations and Guidelines for Futures and Options Markets.)</p>
<p>CASH = Cash</p>
<p>FXFWD = FX Forward</p>
<p>FXSPOT = FX Spot</p>
<p>FXSWAP = FX Swap</p>
<p>NONE = No Security Type</p></td>
<td></td>
</tr>
<tr class="odd">
<td></td>
<td><blockquote>
<p>969</p>
</blockquote></td>
<td><blockquote>
<p>Min​Price​Increment</p>
</blockquote></td>
<td></td>
<td>Minimum price increment for the instrument. Could also be used to represent tick value.</td>
<td></td>
</tr>
<tr class="even">
<td></td>
<td></td>
<td></td>
<td>Quot​Req​Rjct​Grp</td>
<td></td>
<td></td>
</tr>
</tbody>
</table>

##### QuotSetAckGrp component block

<table>
<thead>
<tr class="header">
<th>Quot​Set​Ack​Grp</th>
<th></th>
<th></th>
<th></th>
<th></th>
<th></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><blockquote>
<p>Tag</p>
</blockquote></td>
<td><blockquote>
<p>Name</p>
</blockquote></td>
<td>Req FIX</td>
<td><blockquote>
<p>Description</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td>296</td>
<td><blockquote>
<p>No​Quote​Sets</p>
</blockquote></td>
<td></td>
<td><blockquote>
<p>The number of sets of quotes in the message</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td></td>
<td><blockquote>
<p>302</p>
</blockquote></td>
<td><blockquote>
<p>Quote​Set​ID</p>
</blockquote></td>
<td></td>
<td>First field in repeating group. Required if NoQuoteSets &gt; 0</td>
<td></td>
</tr>
<tr class="even">
<td></td>
<td><blockquote>
<p>304</p>
</blockquote></td>
<td><blockquote>
<p>Tot​No​Quote​Entries</p>
</blockquote></td>
<td></td>
<td><p>Total number of quotes for the quote set across all messages. Should be the sum of all NoQuoteEntries in each message that has repeating quotes that are part of the same quote set.</p>
<p>Required if NoQuoteEntries &gt; 0</p></td>
<td></td>
</tr>
<tr class="odd">
<td></td>
<td><blockquote>
<p>1168</p>
</blockquote></td>
<td><blockquote>
<p>Tot​No​Cxld​Quotes</p>
</blockquote></td>
<td></td>
<td>Total number of quotes canceled for the quote set across all messages.</td>
<td></td>
</tr>
<tr class="even">
<td></td>
<td><blockquote>
<p>1169</p>
</blockquote></td>
<td><blockquote>
<p>Tot​No​Acc​Quotes</p>
</blockquote></td>
<td></td>
<td>Total number of quotes accepted for the quote set across all messages.</td>
<td></td>
</tr>
<tr class="odd">
<td></td>
<td><blockquote>
<p>1170</p>
</blockquote></td>
<td><blockquote>
<p>Tot​No​Rej​Quotes</p>
</blockquote></td>
<td></td>
<td>Total number of quotes rejected for the quote set across all messages.</td>
<td></td>
</tr>
<tr class="even">
<td></td>
<td><blockquote>
<p>295</p>
</blockquote></td>
<td><blockquote>
<p>No​Quote​Entries</p>
</blockquote></td>
<td></td>
<td>The number of quotes for this Symbol (QuoteSet) that follow in this message.</td>
<td></td>
</tr>
<tr class="odd">
<td></td>
<td><blockquote>
<p>299</p>
</blockquote></td>
<td><blockquote>
<p>Quote​Entry​ID</p>
</blockquote></td>
<td></td>
<td><p>Uniquely identifies the quote across the complete set of all quotes for a given quote provider.</p>
<p>First field in repeating group. Required if NoQuoteEntries &gt; 0.</p></td>
<td></td>
</tr>
<tr class="even">
<td></td>
<td><blockquote>
<p>55</p>
</blockquote></td>
<td><blockquote>
<p>Symbol</p>
</blockquote></td>
<td></td>
<td><p>Common, "human understood" representation of the security. SecurityID value can be specified if no symbol exists (e.g. non-exchange traded Collective Investment Vehicles)</p>
<p>Use "[N/A]" for products which do not have a symbol.</p></td>
<td></td>
</tr>
<tr class="odd">
<td></td>
<td><blockquote>
<p>167</p>
</blockquote></td>
<td><blockquote>
<p>Security​Type</p>
</blockquote></td>
<td></td>
<td><p>It is recommended that CFICode be used instead of SecurityType for non-Fixed Income instruments.</p>
<p>Required for Fixed Income. Refer to Volume 7 - Fixed Income</p>
<p>Futures and Options should be specified using the CFICode[461] field instead of SecurityType[167] (Refer to Volume 7 - Recommendations and Guidelines for Futures and Options Markets.)</p>
<p>CASH = Cash</p>
<p>FXFWD = FX Forward</p>
<p>FXSPOT = FX Spot</p>
<p>FXSWAP = FX Swap</p>
<p>NONE = No Security Type</p></td>
<td></td>
</tr>
<tr class="even">
<td></td>
<td><blockquote>
<p>969</p>
</blockquote></td>
<td><blockquote>
<p>Min​Price​Increment</p>
</blockquote></td>
<td></td>
<td>Minimum price increment for the instrument. Could also be used to represent tick value.</td>
<td></td>
</tr>
<tr class="odd">
<td></td>
<td><blockquote>
<p>1167</p>
</blockquote></td>
<td><blockquote>
<p>Quote​Entry​Status</p>
</blockquote></td>
<td></td>
<td><p>Identifies the status of an individual quote. See also QuoteStatus(297) which is used for single Quotes.</p>
<p>0 = Accepted</p>
<p>5 = Rejected</p>
<p>6 = Removed from Market</p>
<p>7 = Expired</p></td>
<td></td>
</tr>
<tr class="even">
<td></td>
<td><blockquote>
<p>368</p>
</blockquote></td>
<td><blockquote>
<p>Quote​Entry​Reject​Reason</p>
</blockquote></td>
<td></td>
<td><p>Reason Quote Entry was rejected.</p>
<p>1 = Unknown Symbol (security)</p>
<p>5 = Unknown Quote</p>
<p>8 = Invalid price</p>
<p>99 = Other</p></td>
<td></td>
</tr>
<tr class="odd">
<td></td>
<td></td>
<td></td>
<td>Quot​Set​Ack​Grp</td>
<td></td>
<td></td>
</tr>
</tbody>
</table>

##### QuotSetGrp component block

<table>
<thead>
<tr class="header">
<th>Quot​Set​Grp</th>
<th></th>
<th></th>
<th></th>
<th></th>
<th></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><blockquote>
<p>Tag</p>
</blockquote></td>
<td><blockquote>
<p>Name</p>
</blockquote></td>
<td>Req FIX</td>
<td><blockquote>
<p>Description</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td>296</td>
<td><blockquote>
<p>No​Quote​Sets</p>
</blockquote></td>
<td>Y</td>
<td><blockquote>
<p>The number of sets of quotes in the message</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td></td>
<td><blockquote>
<p>302</p>
</blockquote></td>
<td><blockquote>
<p>Quote​Set​ID</p>
</blockquote></td>
<td>Y</td>
<td><p>Sequential number for the Quote Set. For a given QuoteID - assumed to start at 1.</p>
<p>Must be the first field in the repeating group.</p></td>
<td></td>
</tr>
<tr class="even">
<td></td>
<td><blockquote>
<p>367</p>
</blockquote></td>
<td><blockquote>
<p>Quote​Set​Valid​Until​Time</p>
</blockquote></td>
<td></td>
<td>Indicates expiration time of this particular QuoteSet (always expressed in UTC (Universal Time Coordinated, also known as "GMT")</td>
<td></td>
</tr>
<tr class="odd">
<td></td>
<td><blockquote>
<p>304</p>
</blockquote></td>
<td><blockquote>
<p>Tot​No​Quote​Entries</p>
</blockquote></td>
<td>Y</td>
<td>Total number of quotes for the quote set across all messages. Should be the sum of all NoQuoteEntries in each message that has repeating quotes that are part of the same quote set.</td>
<td></td>
</tr>
<tr class="even">
<td></td>
<td><blockquote>
<p>295</p>
</blockquote></td>
<td><blockquote>
<p>No​Quote​Entries</p>
</blockquote></td>
<td>Y</td>
<td>The number of quotes for this Symbol (instrument) (QuoteSet) that follow in this message.</td>
<td></td>
</tr>
<tr class="odd">
<td></td>
<td><blockquote>
<p>299</p>
</blockquote></td>
<td><blockquote>
<p>Quote​Entry​ID</p>
</blockquote></td>
<td>Y</td>
<td>Uniquely identifies the quote across the complete set of all quotes for a given quote provider.</td>
<td></td>
</tr>
<tr class="even">
<td></td>
<td><blockquote>
<p>55</p>
</blockquote></td>
<td><blockquote>
<p>Symbol</p>
</blockquote></td>
<td></td>
<td><p>Common, "human understood" representation of the security. SecurityID value can be specified if no symbol exists (e.g. non-exchange traded Collective Investment Vehicles)</p>
<p>Use "[N/A]" for products which do not have a symbol.</p></td>
<td></td>
</tr>
<tr class="odd">
<td></td>
<td><blockquote>
<p>167</p>
</blockquote></td>
<td><blockquote>
<p>Security​Type</p>
</blockquote></td>
<td></td>
<td><p>It is recommended that CFICode be used instead of SecurityType for non-Fixed Income instruments.</p>
<p>Required for Fixed Income. Refer to Volume 7 - Fixed Income</p>
<p>Futures and Options should be specified using the CFICode[461] field instead of SecurityType[167] (Refer to Volume 7 - Recommendations and Guidelines for Futures and Options Markets.)</p>
<p>CASH = Cash</p>
<p>FXFWD = FX Forward</p>
<p>FXSPOT = FX Spot</p>
<p>FXSWAP = FX Swap</p>
<p>NONE = No Security Type</p></td>
<td></td>
</tr>
<tr class="even">
<td></td>
<td><blockquote>
<p>969</p>
</blockquote></td>
<td><blockquote>
<p>Min​Price​Increment</p>
</blockquote></td>
<td></td>
<td>Minimum price increment for the instrument. Could also be used to represent tick value.</td>
<td></td>
</tr>
<tr class="odd">
<td></td>
<td><blockquote>
<p>132</p>
</blockquote></td>
<td><blockquote>
<p>Bid​Px</p>
</blockquote></td>
<td></td>
<td>If F/X quote, should be the "all-in" rate (spot rate adjusted for forward points). Note that either BidPx, OfferPx or both must be specified.</td>
<td></td>
</tr>
<tr class="even">
<td></td>
<td><blockquote>
<p>133</p>
</blockquote></td>
<td><blockquote>
<p>Offer​Px</p>
</blockquote></td>
<td></td>
<td>If F/X quote, should be the "all-in" rate (spot rate adjusted for forward points). Note that either BidPx, OfferPx or both must be specified.</td>
<td></td>
</tr>
<tr class="odd">
<td></td>
<td><blockquote>
<p>134</p>
</blockquote></td>
<td><blockquote>
<p>Bid​Size</p>
</blockquote></td>
<td></td>
<td><p>Quantity of bid</p>
<p>(Prior to FIX 4.2 this field was of type int)</p></td>
<td></td>
</tr>
<tr class="even">
<td></td>
<td><blockquote>
<p>135</p>
</blockquote></td>
<td><blockquote>
<p>Offer​Size</p>
</blockquote></td>
<td></td>
<td><p>Quantity of offer</p>
<p>(Prior to FIX 4.2 this field was of type int)</p></td>
<td></td>
</tr>
<tr class="odd">
<td></td>
<td><blockquote>
<p>60</p>
</blockquote></td>
<td><blockquote>
<p>Transact​Time</p>
</blockquote></td>
<td></td>
<td>Timestamp when the business transaction represented by the message occurred.</td>
<td></td>
</tr>
<tr class="even">
<td></td>
<td><blockquote>
<p>64</p>
</blockquote></td>
<td><blockquote>
<p>Settl​Date</p>
</blockquote></td>
<td></td>
<td>Can be used with forex quotes to specify a specific "value date"</td>
<td></td>
</tr>
<tr class="odd">
<td></td>
<td><blockquote>
<p>15</p>
</blockquote></td>
<td><blockquote>
<p>Currency</p>
</blockquote></td>
<td></td>
<td>Can be used to specify the currency of the quoted price.</td>
<td></td>
</tr>
<tr class="even">
<td></td>
<td><blockquote>
<p>775</p>
</blockquote></td>
<td><blockquote>
<p>Booking​Type</p>
</blockquote></td>
<td></td>
<td><p>Method for booking out this order. Used when notifying a broker that an order to be settled by that broker is to be booked out as an OTC derivative (e.g. CFD or similar).</p>
<p>0 = Regular booking (Cash)</p>
<p>1 = CFD (Contract for difference)</p></td>
<td></td>
</tr>
<tr class="odd">
<td></td>
<td></td>
<td></td>
<td>Quot​Set​Grp</td>
<td></td>
<td></td>
</tr>
</tbody>
</table>

##### RFQReqGrp component block

<table>
<thead>
<tr class="header">
<th>RFQReq​Grp</th>
<th></th>
<th></th>
<th></th>
<th></th>
<th></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><blockquote>
<p>Tag</p>
</blockquote></td>
<td><blockquote>
<p>Name</p>
</blockquote></td>
<td>Req FIX</td>
<td><blockquote>
<p>Description</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td></td>
<td></td>
<td></td>
<td>RFQReq​Grp</td>
<td></td>
<td></td>
</tr>
</tbody>
</table>
