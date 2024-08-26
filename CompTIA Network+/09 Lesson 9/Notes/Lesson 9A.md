# Transport Layer Protocols

Protocols at the transport layer hand the delivery of multiplexed application data.

A TCP/IP host can be running multiple services and communicating with multiple servers/clients/peers simultaneously. Incoming packets need to be directed to the correct service/application, which is assigned a unique *port* number. Hosts can run multiple ports at the same time.

The Internet Assigned Numbers Authority (IANA)[^1] pre-assigns ports 0-1023 to well-known server applications. Server applications are registered in the range 1024-49151. The remaining ports up to 65535 are designated for private or dynamic use. Each client and server application must assign its own port number to track its requests/replies. Client ports are referred to as ephemeral/source ports.

Port numbers are used in conjunction with the source IP to form a *socket*. Each socket is bound to a software process, and only one process can operate a socket at any time. A connection is formed when a client sockets sends a request to the server socket; the connection has a unique identifier consisting of the server's and server's ports and IP addresses. A server socket can support multiple connections from a many client sockets.

![[MultiplexSockets.png]]

## Transmission Control Protocol

The *Transmission Control Protocol (TCP)* works at the transport layer to provide guaranteed communication using acknowledgements; missing packets can be retransmitted. TCP supports only unicast traffic.

TCP divides the data from the Application layer, as a byte stream, into segments each with a header, which become the payload of the IP datagrams. TCP requires many header fields to maintain info about sequence, acknowledgements, and retransmissions. The main header (20+ bytes) fields are:

- Source port: TCP port of sending host
- Destination port: TCP port of destination host
- Sequence number: ID of the current segment (sequence number of the last byte in the segment); this allows the receiver to rebuild the message if packets were received out-of-order
- Ack number: Sequence number of the next segment expected from the other host (sequence number of the last segment received + 1). If packets are out-of-order due to delays, the lack of acknowledgement triggers a retransmission; if it is due to damage, a Negative Acknowledgement (NAK/NACK) also triggers retransmission
- Data length: Length of TCP segment
- Flags: Segment content type (e.g. ACK, SYN, FIN, etc.)
- Window: Amount of data the host is willing to receive before sending another acknowledgement, which allows the receiver to request a slower send rate.
- Checksum: Calculated based on the TCP header and payload and both the source and destination addresses, to ensure the segment is valid. The mechanism is different between IPv6 (128 bit) and IPv4 (32 bit)
- Urgent Pointer: Specifies the end of urgent data in a segment
- Options: More configurable connection parameters, including Maximum Segment Size (the host specifies how large the segments it receives should be to limit fragmentation)

## TCP Handshake & Teardown

TCP connections are managed using *TCP flags* (header field representing connection state) in handshake transactions.

### TCP Three-Way Handshake

A connection is established using a three-way handshake:

1. The client sends a segment with the SYN flag set to the server with a randomly generate sequence number. The client enters the SYN-SENT state.
2. The server, in the LISTEN state if it is online, responds with a SYN/ACK segment with its own randomly generated sequence number. The server enters the SYN-RECEIVED state.
3. The client responds with an ACK segment. The client assumes the connection is ESTABLISHED.
4. The server opens a connection with the client and enters the ESTABLISHED state.

The sending machine expects regular acknowledgements for segments it sends; if an acknowledgement doesn't arrive, it assumes the information wasn't received and resends it. This overhead can make the system slow. Connection-oriented transmission is suitable when data integrity and reliability are important.

### TCP Connection Teardown

To close a connection (teardown):

1. The client sends a FIN segment to the server. The client enters the FIN-WAIT1 state.
2. The server responds with an ACK segment. The server enters the CLOSE-WAIT state.
3. The client receives the ACK segment and enters the FIN-WAIT2 state. The server sends its own FIN segment to the client. The server goes to the LACK-ACK state.
4. The client responds with an ACK. The client enters the TIME-WAIT state. After a define period of time, the client closes its connection.
5. The server closes the connection when it receives the ACK from the client.

A host can also end a session abruptly using a reset (RST) segment. However, some servers/security appliances may refuse connections that use RST; RST may be caused by a faulty application, or there maybe suspicious scanning occurring.

![[TCPConnection.png]]

## User Datagram Protocol

The *User Datagram Protocol (UDP)* is connectionless and nonguaranteed (no acknowledgements or flow control). An application using UDP must specify reliability mechanisms in the application layer headers or with software logic. UDP is suitable for sending small amounts of data in each packet and do not require acknowledgement of receipt. UDP is used for multicast and broadcast traffic, as well as for time-sensitive data that doesn't require complete reliability (e.g. voice and video). Smaller packets results in only minor glitches if there are lost/out-of-order packets, and the smaller overhead results in faster delivery.

UDP header fields (8 bytes) include:

- Source port: UDP port of sending host
- Destination port: UDP port of destination host
- Message length: Size of UDP packet
- Checksum: packet validation

## Common TCP & UDP Ports

| **Port Number** | **Transport Protocol** | **Service/Application** | **Description**                                                             |
| --------------- | ---------------------- | ----------------------- | --------------------------------------------------------------------------- |
| 7               | TCP/UDP                | echo                    | Testing reachability                                                        |
| 20              | TCP                    | ftp-data                | File Transfer Protocol-Data                                                 |
| 21              | TCP/UDP                | ftp                     | File Transfer Protocol-Control                                              |
| 22              | TCP/UDP                | ssh/sftp                | Secure Shell/FTP over SSH                                                   |
| 23              | TCP                    | telnet                  | Telnet                                                                      |
| 25              | TCP                    | smtp                    | Simple Mail Transfer Protocol                                               |
| 43              | TCP/UDP                | whois                   | "Who is responsible for a domain name/IP resource?"                         |
| 53              | TCP/UDP                | domain                  | Domain Name System                                                          |
| 67              | UDP                    | bootps                  | BOOTP/DHCP Server                                                           |
| 68              | UDP                    | bootpc                  | BOOTP/DHCP Client                                                           |
| 69              | UDP                    | tftp                    | Trivial File Transfer Protocol                                              |
| 79              | TCP                    | finger                  | Retrieving user information                                                 |
| 80              | TCP                    | http                    | HTTP                                                                        |
| 110             | TCP                    | pop                     | Post Office Protocol (version 3, POP3)                                      |
| 113             | TCP                    | ident                   | User identification for TCP connection                                      |
| 119             | TCP                    | nntp                    | Network News Transport Protocol (Usenet)                                    |
| 123             | UDP                    | ntp/sntp                | Network Time Protocol/Simple NTP                                            |
| 137             | TCP/UDP                | NetBIOS-ns              | NetBIOS Name Service (name registration/resolution)                         |
| 138             | TCP/UDP                | NetBIOS-dgm             | NetBIOS Datagram Service (access to shared resources)                       |
| 139             | TCP/UDP                | NetBIOS-ssn             | NetBIOS Session Service                                                     |
| 143             | TCP                    | imap                    | Internet Message Access Protocol                                            |
| 161             | UDP                    | snmp                    | Simple Network Management Protocol (communicating)                          |
| 162             | UDP                    | snmp-trap               | Simple Network Management Protocol Trap (listening)                         |
| 177             | UDP                    | xdmcp                   | X Display Manager Control Protocol                                          |
| 179             | TCP                    | bgp                     | Border Gateway Protocol                                                     |
| 194             | UDP                    | irc                     | Internet Relay Chat                                                         |
| 264             | TCP/UDP                | bgmp                    | Border Gateway Multicast Protocol                                           |
| 318             | TCP/UDP                | tsp                     | Time Stamp Protocol                                                         |
| 389             | TCP/UDP                | ldap                    | Lightweight Directory Access Protocol                                       |
| 443             | TCP/UDP                | https                   | HTTP-Secure using Secure Sockets Layer (SSL)/Transport Layer Security (TLS) |
| 445             | TCP                    | smb                     | Server Message Block over TCP/IP                                            |
| 520             | UDP                    | rip                     | Routing Information Protocol                                                |
| 521             | UDP                    | ripng                   | Routing Information Protocol next gen (IPv6)                                |
| 514             | UDP                    | syslog                  | Syslog                                                                      |
| 546             | UDP                    | dhcpv6-client           | DHCPv6 Client                                                               |
| 547             | UDP                    | dhcpv6-server           | DHCPv6 Server                                                               |
| 563             | TCP/UDP                | nntp-s                  | NNTP-Secure                                                                 |
| 587             | TCP                    | smtps                   | SMTP-Secure                                                                 |
| 636             | TCP                    | ldaps                   | LDAP-Secure                                                                 |
| 691             | TCP                    | msexchange              | Microsoft Exchange                                                          |
| 989             | TCP                    | ftps-data               | FTP-Secure (data)                                                           |
| 990             | TCP                    | ftps                    | FTP-Secure (control)                                                        |
| 993             | TCP                    | imaps                   | IMAP-Secure                                                                 |
| 995             | TCP                    | pop3s                   | POP3-Secure                                                                 |
| 1433            | TCP                    | sql-server              | MS Structure Query Language (SQL) Server                                    |
| 1521            | TCP                    | sqlnet                  | Oracle SQL*Net                                                              |
| 1812            | UDP                    | radius-auth             | RADIUS server authentication                                                |
| 1813            | UDP                    | radius                  | RADIUS server account                                                       |
| 2049            | UDP                    | nfs                     | Network File Sharing                                                        |
| 3306            | TCP                    | mysql                   | MySQL/MariaDB                                                               |
| 3389            | TCP                    | rdp                     | Remote Desktop Protocol (Windows)                                           |
| 5000            | TCP                    | upnp                    | Universal Plug and Play                                                     |
| 5004            | UDP                    | rtp                     | Real-Time Protocol                                                          |
| 5005            | UDP                    | rtcp                    | Real-Time Control Protocol                                                  |
| 5060            | TCP/UDP                | sip                     | Session Initiation Protocol                                                 |
| 5061            | TCP/UDP                | sips                    | SIP-Secure                                                                  |

***

[^1]: [Service Name and Transport Protocol Port Number Registry](https://www.iana.org/assignments/service-names-port-numbers/service-names-port-numbers.xhtml)
