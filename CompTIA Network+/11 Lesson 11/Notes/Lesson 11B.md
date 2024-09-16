# Email & Voice Services

## Simple Mail Transfer Protocol

Email uses separate mail transfer and mailbox access protocols.

![[Mail.png]]

The *Simple Mail Transfer Protocol (SMTP)* specifies how mail is delivered between systems. The sender's SMTP server discovers the IP of the recipient's SMTP server via the domain name part of the email address, which are registered in DNS with MX (Mail Exchange) and A/AAAA (host) records. SMTP will retry at regular intervals before timing out and returning a non-delivery report (NDR) to the sender that contains an error code. SMTP does not have a mechanism for persistent storage of messages. SMTP can be secured with TLS via:

- *`STARTTLS`*: command that upgrades an existing unsecure connection (explicit/opportunistic TLS); more widely used
- *SMTPS*: establishes secure connection before exchanging any commands (implicit TLS)
	- *Port 25*: message relay between servers (message transfer agents (MTAs)); `STARTTLS` can be used to setup the secure connection.
	- *Port 587*: used by mail clients (message submission agents (MSAs)) to submit messages for delivery by a server; with this port, `STARTTLS` should be used and require authentication before message submission

## Mailbox Access Protocols

A mailbox access protocol allows the user's client email software to operate the mailbox, which is where messages received by an SMTP server are delivered.

### Post Office Protocol

An early protocol is the *Post Office Protocol (POP)* which is currently on version 3. A POP client application (e.g. Outlook, Thunderbird) establishes a connection to the POP server on TCP 110. Once the user is authenticated, the mailbox contents are downloaded onto the local PC. In general, messages are deleted from the mailbox server once they are downloaded; it is primarily designed for dial-up access, where the client disconnects once messages are downloaded. POP can be secured via POP3S on port 995.

### Internet Message Access Protocol

Compared to POP, the *Internet Message Access Protocol (IMAP)* has mailbox management features. IMAP supports permanent connections to a server and connecting multiple clients to the same mailbox simultaneously. IMAP can allow a client to manage the mailbox directly on the server (e.g. putting messages in folders, deletion control) and to create multiple mailboxes. IMAP uses TCP 143, and IMAPS uses TCP 993.

On Windows, Microsoft Exchange uses the proprietary Messaging Application Programming Interface (MAPI) which uses HTTPS.

## Voice & Video Services

Web conferencing, video teleconferencing (VTC), and *Voice over IP (VoIP)* are standard methods for business and social communications. Many networks are upgrading from legacy voice services to IP-based solutions.

### Private Branch Exchange

Legacy voice services use the *public switched telephone network (PSTN)* or *plain old telephone service (POTS)* Each line in the analog interface provides a single channel for an ingoing/outgoing call. Businesses would need tens and hundreds of lines just for voice communications, not including data communications. Historically, this would involve using a digital trunk line (Time Division Multiplexing (TDM) circuit) which can separate voice and data channels for transmission on a single cable. TDM PBX is supplied as vendor-specific hardware.

A *private branch exchange (PBX)* is an automated switchboard that provides a single connection point for an organization's voice lines. A TDM-based PBX connects to the telco over the digital trunk link that supports multiple channels. The PBX allows for configuring the internal phone system to route calls to local extensions and other features like call waiting and voice mail.

### VoIP-Enabled PBX

TDM-based PBXes are being replaced by hybrid and fully IP/VoIP PBXes. For internal calls/conferences, a VoIP PBX establishes connections between local endpoints with data transmitted over the local Ethernet. A VoIP PBX can route calls to and from external networks (via internal/external endpoints or via voice telephone network), and supports all the same features legacy PBX can.

VoIP PBX can be implemented as software running on a Windows or Linux server (e.g. 3CX, Asterisk), or on router hardware (e.g. Cisco Unified Communications Manager). A VoIP PBX would typically be placed at the network edge and be protected by a firewall; internal clients then connect to the PBX via Ethernet cabling/switching and IP addressing. The organization's Internet link would be used to connect to a VoIP service provider to facilitate incoming/outgoing calls to voice-based telephone networks.

![[VoIPPBX.png]]

## VoIP Protocols

Protocols designed to support real-time services like VoIP and VTC cover functions that include:

- *Session control* - establish/manage/end communication sessions, user discovery, availability advertising, negotiating session parameters
- *Data transport* - delivering video and voice info
- *Quality of Service* - ensures that communications are free from problems (e.g. dropped packets, delays, jitter)

### Session Initiation Protocol

End-user devices (agents) use *Session Initiation Protocol (SIP)* that are assigned a SIP Uniform Resource Indicator (SIP URI), which uses schemes including `sip:`, `meet:`, and `tel:`. SIP uses UDP/TCP 5060 or 5061 as SIP-TLS. SIP has its own reliability/retransmission mechanisms are is therefore can benefit most from using UDP (lower overhead).

### Real-Time Transport Protocol & RTP Control Protocol

RTP is the most common protocol for delivery real-time data. RTP uses a media stream over UDP and reliability features over TCP. Each RTP stream has a corresponding RTCP (RTP Control Protocol) session to monitor connection quality and send reports to endpoints. These reports can be used by applications to modify codec parameters, or by network stacks to tune QoS parameters.

## VoIP Phones

As a dedicated hardware handset, *VoIP phones* use VLAN tagging to separate SIP control and RTP media protocols from other data traffic. In a typical VLAN configuration, the LAN port on the handset is connected to the wall port, while the PC is connected to the PC port on the handset. Traffic is distinguished through the use of separate VLAN IDs while on the same physical link. Handsets can use PoE (Power over Ethernet) and/or 802.11 Wi-Fi networks.

Secure SIP (SIPS) also uses certificates to establish a tunnel to keep VoIP secure. The secure connection established by SIPS can also be used generate a master key to use with secure version of the transport and control protocols.

When installing new handsets, the connection should be tested and the call quality should be checked; most service providers offer test numbers to verify connectivity and do an echo test call (to check voice quality).

## Voice Gateways

SIP endpoints can communicate peer-to-peer, but typically intermediary/directory servers are used; there can also be a need for on-premises integration between data and voice networks and equipment. A *voice gateway* translates between VoIP systems and legacy voice equipment and networks.

A Foreign Exchange Office (FXO) gateway uses hybrid or hardware based VoIP PBX with a plug-in/integrated VoIP gateway (or separate appliance) in order to connect to an analog telephone network. This would allow using VoIP internally and the telephone network externally.

![[FXOGateway.png]]

A VoIP gateway can also be deployed to allow a legacy analog or digital internal phone system to use a VoIP service provider, such as directly calling when call rates locally/nationally doesn't cost much, but international calls would be expensive.

![[LegacyGateway.png]]

A VoIP gateway/adapter can also be used to connect POTS handsets and fax machines to a VoIP PBX; this is referred to as a Foreign Exchange Subscriber (FXS) gateway.

![[FXSGateway.png]]
