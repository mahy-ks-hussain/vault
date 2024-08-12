# OSI Model Layers and Encapsulation

## Layer 1 - Physical

The Physical layer (layer 1) is responsible for the transmission and receipt of bits from one node to another node via some form of transmission or physical media linking these nodes.

A repeater (or a hub) is a layer 1 device that takes a signal and repeats it to the devices connected to it. Repeaters maintain signal integrity and amplitude.

## Layer 2 - Data Link

The Data Link layer (layer 2) transfers data between nodes on the same logical segment. Devices found at layer 2 include switches and bridges. This is also where ARP tables are located.

A bridge is a hardware appliance or software application that joins different network segments and treats them as a single network, while minimizing the performance reduction of having more nodes on the same network. The bridge creates a link between the physical segments so that hosts in segment A can send and receive messages to hosts in segment B.

In this layer, the Ethernet head encapsulates the payload from higher layer protocols within a protocol data unit (PDU) called a frame.

## Layer 3 - Network

The Network layer (layer 3) transfers information between networked nodes, or around a network of networks, known as an internetwork or the Internet, in real-time. Devices found at layer 3 include routers, firewalls, IDS/IPS, and multilayer switches.

A router is a hardware appliance or application that connects different networks for communication purposes but keeps them separate via the use of routing tables.

A firewall is a hardware device or application that is used to protect a network from another by implementing security zones, such as intranet, screened subnet topology, and Internet.

An IDS (intrusion detection system) detects malicious activity. An IPS (intrusion prevention system) is an inline security device, monitoring suspicious network and/or system traffic and reacts in real time to block it.

At the network layer, the Internet Protocol (IP) header wraps the TCP segment. The Internet Protocol (IP) stands at the heart of this protocol suite, providing logical addressing and packet forwarding between different networks.

A multilayer switch routes based on the contents of packets at layers 3 and up and more effectively in a VLAN environment.

## Layer 4 - Transport

The Transport layer (layer 4)--or Host-to-Host layer--establishes connections between the different applications that the source and destination hosts are communicating with. It identifies each type of network application by assigning it a port number. On the sending host, data from the upper layers is packaged as segments and tagged with the application's port number. There are no devices that operate at this layer.

This layer encapsulates packets in the TCP (Transport Control Protocol) or UDP (User Datagram Protocol) headers.

## Layer 5 - Session

The Session layer (layer 5) represents functions that administer the process of establishing a dialog, managing data transfer, and then ending (or tearing down) the session. There are no devices that operate at this layer.

This layer manages connections between applications and the exchange of messages between a client and server. Sessions can work in simplex, half-duplex, or duplex modes.

## Layer 6 - Presentation

The Presentation layer (layer 6) transforms data between the format required for the network and the format required for the application, such a character set conversion.

## Layer 7 - Application

The Application layer (layer 7) works at the user end to interact with user applications. QoS (Quality of Service), file transfer, and email are the major popular services of this layer. 

SMTP resides in this layer, and is where many TCP/IP services can run, including FTP and HTTP. However, this layer does not encapsulate any other protocols or provide services to any protocol.

## Packets and Payloads

Payload is the data the packet is carrying. A modified payload will increase the size of the packet, exceeding normal packet size.

The upper limit of the payload is also known as the maximum transmission unit (MTU). The official IEEE 802.3 standard defines a 2-byte field to specify the size of the data field or payload. The payload is between 46 and 1500 bytes.

Handshake transactions manage TCP connections, which make use of several TCP flags. The flags are SYN, ACK, FIN, RST, PSH, and URG. They do not change the packet's size.
