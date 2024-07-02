# Comparing OSI Model Network Functions

## What is a Network?

→ when 2+ computer systems, linked with a transmission medium and share at least one protocol, exchange data. 

- **Nodes**: devices that send/receive/forward data
- **Links**: communication pathways between nodes

## The OSI Model

→ the **Open Systems Interconnection**[^1] model divides network technologies into 7 discrete hardware and software layers.

![[OSILayers.png]]

> [!info]
> Mnemonic to remember the 7 OSI layers: All People Seem To Need Data Processing

### Data Encapsulation and Decapsulation

Network protocols define a set of rules for exchanging data (*payloads*) in a structured format, and have:

- Addressing: describes where data should go. Every layer has different ways of identifying nodes and rules for sending/receiving messages.
- Encapsulation: describes how to package data for transmission. Each layer requires its own encapsulation and must add its own header fields (*protocol data unit - PDU*) to the data.

At each layer, for any two nodes to communicate, they must be both using the same protocol, and the protocol communicates at the equivalent/peer layer at the other node (*same layer interaction*).

For every node, a layer will provide services for the layer above and use the services of the layer below (*adjacent layer interaction*).

On the sender node, a message travels down the layer stack, creating the data's PDU to be sent on the transmission medium (*encapsulation*).

On the receiving node, a message travels up the layer stack, decoding the data's PDU (*decapsulation*).

> [!example]
> - HTTP (HyperText Transfer Protocol) is on the application layer
> - TCP (Transmission Control Protocol) is on the transport layer
> - IP (Internet Protocol) is on the network layer
> - Ethernet frame is on the data link layer
> - Bit stream is on the physical layer

![[EncapDecap.png]]

> [!warning]
> Not all "real world" protocols conform exactly to the OSI model.

### OSI Layer 1 - Physical (PHY)

→ transmission and receipt of signal data (raw bit stream) between nodes over a medium. 

The medium can be:

- **Cabled**: bounded media, physical conductor between nodes (e.g. fiber optic)
- **Wireless**: unbounded media, free space between nodes (e.g. microwave)

PHY layer specifies:

- **Physical topology**: layout of nodes and links
	- Networks are usually divided into **segments**, where all nodes share access, due to physical restrictions of transmission media, performance, or security.
- **Physical interface**: mechanical specifications of media, such as
	- Cable specifications
	- Connector and pin-out
	- Radio transceiver specifications
- **Signaling**: process of sending and receiving encoded data, including
	- Modulation schemes
	- Timing and synchronization

PHY layer devices include:

- **Transceiver**: sends and receives signals
- **Repeater**: amplifies signals to extended maximum distances
- **Hub**: multiport repeated deployed as central point of connection for nodes
- **Media converter**: converts one signal type to another
- **Modem**: handles signal modulation and demodulation (e.g. digital data over analog line)

### OSI Layer 2 - Data Link

→ transfers data between nodes on the same logical segment using *local/hardware addresses*. Layer 2 segments can be made of several physical segments(*logical topology*).

Instead of connecting hosts directly together, most networks connect *host nodes* to an *intermediate/infrastructure node* (e.g. switch, wireless access point) that handles forwarding of data between hosts.

The raw bitstream from the physical layer is organized into *frames*, which each have a network layer packet. The data link header includes source/destination hardware addresses and a basic error check to test if the frame is received correctly.

![[Layer2Comms.png]]

Data link devices include:

- **Network adapter/network interface card (NIC)**: joins host to network media and enables communication by assembling and dissembling frames.
- **Bridge**: intermediate system that joins physical segments while maintaining performance, has multiple ports that each function as an interface.
- **Switch**: bridge with many ports, links many nodes together
- **Wireless access point (AP)**: allows nodes with wireless network cards to communicate, creates bridge between wireless and wired networks

### OSI Layer 3 - Network

→ moves data in a network of networks (i.e. Internet) using logical networks (heterogeneous with various physical/data link layer protocols) and host IDs.

The main device used in the network layer is the router.

![[Layer3Comms.png]]

Network layer packets are forwarded based on the network/logical address, and can be sent through multiple routers until the destination network is reached, where the hardware address is used to deliver the packet to the specific node.

Traffic between networks should be filtered using a firewall to enforce an **access control list (ACL)** of allowed and permitted addresses and traffic types.

## OSI Layer 4 - Transport

→ end-to-end/host-to-host communication where data link and network traffic is tagged and sorted by port numbers to identify the type of traffic. 

Different hosts can be simultaneously sending multiple packets of the same type at the same time, so the packets are multiplexed using the source/destination network addresses and the port number.

![[Layer4Comms.png]]

Port numbers are ignored in the network and data link layers as it is considered part of the data frames and packets.

Once the segments are decapsulated at the transport layer, the data is de-multiplexed and passed to the corresponding application layer based on the port number.

Transport layer devices include:

- Multilayer switches (as load balancers)
- Security appliances
	- Advanced firewall
	- Intrusion detection systems

## Upper Layers

### Layer 5 - Session

→ handles exchanging multiple messages between client and server (*session or dialog*), including establishing/tearing down sessions and data transfer.

### Layer 6 - Presentation

→ transforms data from network format to application format (e.g. ASCII ←→ Unicode), can support data compression and encryption

### Layer 7 - Application

→ user-interaction layer that uses the network services. Protocols don't provide services to or encapsulate other protocols, and instead have an interface for software on networked hosts to communicate via lower-level protocols.

***

[^1]:[ISO/IEC 7498-1:1994 - Information technology — Open Systems Interconnection — Basic Reference Model: The Basic Model](https://www.iso.org/standard/20269.html)
