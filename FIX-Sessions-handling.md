#### Sessions handling
Connection to the system should be established over TCP/IP using SSL security.
Crypto-RFQ must be configured for individual Institutions and bespoke certificates must be exchanged to enable the use of SSL secured connections.

#### Session Protocol – FIXT1.1
The Crypto-RFQ implementation uses the FIXT1.1 Session Protocol which is independent of the communication protocol used (TCP/IP).
The session level is concerned with the delivery of data while the application level defines business related data content. This implementation conforms to the “FIX Session Protocol”. Please refer to the appropriate version of the FIX Protocol Specification documentation set found on the FIX website https://www.fixtrading.org/standards/fixt/), we will only outline below the exclusions to the supported tags in FIXT1.1.
> The Gateway does not support routing to external systems (DeliverToCompID etc.) neither the SubID and LocationID specifiers. All other fields are supported.

One can use an XML Data Dictionary as a validator file with a QuickFIX implementation. Contact our technical support to request an up-to-date version of Data Dictionary for Crypto-RFQ.
