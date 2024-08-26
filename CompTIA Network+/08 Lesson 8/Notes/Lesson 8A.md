# Network Types & Characteristics

## Client-Server Vs Peer-to-Peer Networks

Intermediate nodes only forward, while end system nodes send and receive data:

- Server nodes make network applications and resources available to other hosts
- Client nodes consume services provided by servers

In a *client-server* network, some nodes act mostly as clients, used by end-users, and servers, where application services/resources are centrally provisioned/managed/secured.

In a *peer-to-peer* network, each end system is both the client and server. It is a decentralized model where provision/management/security of services and data is distributed around the network.

Business/enterprise networks are typically client-server and residential networks are typically peer-to-peer/workgroup.

However, even in client-server, nodes are often both the client and server (e.g. a computer hosting a web application is a server to browser clients but is a client of the database services on another server); the difference is that client-server networks are centrally administered.

## Network Types

The size of a network is the number of nodes, and the scope is the area the nodes are sharing.

### Local Area Networks

A LAN is a network confined to a single geographical location. All nodes and segments are directly connected with cable or short-range wirelessly; leased telecommunication is not needed. Most LAN infrastructure would be owned and managed by a single entity. LANs can be:

- Home/residential networks - Internet router with some computers and other devices
- Small office/home office networks - business-oriented with possible central server and several user devices but with one router/switch/access point
- Small and Medium-Sized Enterprise (SME) networks - supports dozens of users, uses structured cabling and multiple switches/routers
- Enterprise LANs - 100s/1000s of servers and clients, requiring enterprise-grade switch/router appliances. 
	- Campus area network (CAN) - LAN spanning multiple nearby buildings
- Datacenters - only hosts servers and storage, no end user client devices
- Wireless local area network (WLAN) - LANs using Wi-Fi
	- Hotspots - public WLANs

### Wide Area Networks

A WAN is a network of networks connected by long-distance links. A typical enterprise WAN has a main office site with multiple branch office sites, even in other countries. A WAN can link multiple large LANS, or used for remote workers connecting to an enterprise network via a public network (e.g. Internet). WANs are likely to use leased network devices and links that are owned and managed by a service provider.

A metropolitan area network (MAN) is smaller than a WAN, typically a city-wide network encompassing multiple buildings.

### Personal Area Networks

PAN and wireless PAN (WPAN) are close-range network links (e.g. Bluetooth and NFC) between many devices, including computing devices and IoT appliances.

## Network Topology

Topology is the physical or logical structure of a network in terms of its nodes and links.

The physical topology describes how nodes are placed and connected by media (e.g. directly connected with a single cable, connected to a switch with multiple cables).

The logical topology describes how data flows through the network. If nodes can send messages to one another, the logical and physical topologies are the same; different physical topologies can achieve the same logical layout.

A *point-to-point* link is the simplest topology; only two nodes share the connection so they have a guaranteed bandwidth (1:1 relationship). Point-to-point can be physical or logical.

![[PointToPoint.png]]

## Star Topology

In a *star topology*, each endpoint is connected to a central forwarding node such as a hub/switch/router, which handles communications between endpoints. Star topology is the most common physical topology (e.g. connecting devices to a single Internet router). It is easy to reconfigure and troubleshoot since all data goes through a single point that can be used to monitor and manage the network, and faults are automatically isolated to that center. A *hub-and-spoke* topology is the same layout as a star topology and is used in reference to WANs with remote sites.

![[StarTopology.png]]

## Mesh Topology

WANs commonly use *mesh topology* especially in public networks. In theory, a mesh network requires that every device has a point-to-point link with every other device on the network (fully connected). In practice, the actual number of links required for a full mesh is `n (n-1)/2` where `n` is the number of nodes. A hybrid approach will have only the most important devices connected in mesh, with possible extra links for fault tolerance an redundancy. Mesh networks have good redundancy since other routes via intermediary devices are available.

![[MeshTopology.png]]

## Ring Topology

In a physical ring topology, each node is connected to its neighbor in a closed loop. A node will receive an upstream transmission and pass it to its downstream neighbor, with the process repeating until the destination is reached. Each node can regenerate the transmission to improve the network' potential range. LANs typically do not use physical ring topology but is still used in many WANs. A dual counter-rotating ring topology can provide fault tolerance by allowing a system to continue operating.

![[RingTopology.png]]

## Bus Topology

A *bus topology* with more than two nodes is a shared access topology, where all nodes share the media bandwidth. Only one node can transmit at a time and nodes must contend with one another to send signals (logically in the same collision domain). All nodes are directly attached to a single cable segment via cable tabs. A signal travels down the bus in both directions from the source and is received by all connected nodes. The bus is terminated at both ends of the cable to absorb the signal once it has passed through all nodes.

This physical topology was used in early Ethernet but is not widely used currently. They are difficult to reconfigure and troubleshoot, and have limits on the maximum number of nodes. A fault anywhere in the line means all nodes stop communicating. Two cables joined by a repeated is still considered a single cable in bus topology, since a repeater is a passive device and not a network node like a switch/router.

A logical bus topology is where nodes receive data all at the same time regardless of the physical layout. When using a legacy hub, this becomes a physical star-logical bus topology.

## Hybrid Topology

Networks can have a mixture of different topologies (e.g. star-wired ring, a legacy topology where nodes in a ring are wired to a central multistation access unit (MAU) than to its neighbors, and the MAU implements the logical ring and handles token passing).

![[HierarchicalTopology.png]]

Modern hybrid topologies include:

- Hierarchical star/Tree topology -  corporate networks are often hierarchical and can be combined in a star topology to implement each node in the overall tree. Backbones/trunks are links between nodes in the tree since they aggregate and distribute traffic from various areas of the network
- Hierarchical star-mesh - nodes at the top of the hierarchy can instead be configured in partial/full mesh for redundancy, with switches lower in the hierarchy creating star topologies
- Star of stars/Snowflake - a central and branch office can be connected in hub-and-spoke, with each site having its own star topology
- Star with ring - a ring can be used to connect geographically sites that are each implementing a star

***
