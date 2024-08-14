# IPv4 Forwarding

## Layer 2 Vs Layer 3 Addressing & Forwarding

At layer 2, forwarding is referred to as switching. At layer 3, forwarding is referred to as routing. A network is connected to the Internet via WAN on the router, and the other router interfaces are used to divide into subnetworks, which are mapped into layer 2 segments each with a switch.

![[RoutersAndSwitches.png]]

In each subnet, nodes can address each other directly since they are in the same broadcast domain, but must use the router to talk to nodes in the other subnets. In each subnet, MAC addresses are used to forward frames to one another.

Different network zones can be implemented with different types of layer 1/2 networks (e.g. private zone with Ethernet and interface to ISP with DSL).

## IPv4 Default Gateways

Source and destination addresses in each packet are compared against the netmask; if the masked portions match, it is assumed the destination is on the same IP network/subnet.

![[MatchingIDs.png]]

If the masked portion doesn't match, the protocol routes the packet to another IP network using the *default gateway* on the router. If the router fails to find a path using the same comparison method, the packet will be dropped. This process is repeated in each network until the packet is finally delivered. 

![[NonmatchingIDs.png]]

Paths to other networks can be manually configured or learned using a dynamic routing protocol, which allow routers to share info about known networks and paths to them; this allows routers to choose the best routes and select alternates.

## Address Resolution Protocol

TCP/IP uses the *Address Resolution Protocol (ARP)* to resolve IP addresses to local/hardware/MAC addresses. If both hosts are in the same subnet, local address resolution uses ARP requests and replies.

If the destination is in a remote network, the local host must determine the MAC address of the default gateway via ARP.

Routers use ARP for Ethernet interfaces, but necessarily with its public interfaces.

![[ARPRequestReply.png]]

## Unicast & Broadcast Addressing

*Unicast* packets are address to a single recipient. *Broadcast* is performed when a packet is sent to the broadcast address (the last IP in a network, i.e. all bits set to 1).

![[UniAndBroadcast.png]]

> [!example]
> If a subnet mask is `255.255.255.240`, the last four digits of the last octet is the host ID; if these digits are all set to 1, this is the last possible address in the subnet and therefore is the broadcast address.
> ![[BroadcastAddresses.png]]

All hosts that share the same broadcast address (same layer 3 broadcast domain) will receive that packet. Domain boundaries are set at the Network layer by the router. Routers typically do not forward broadcasts.

Layer 2 also has a broadcast domain scope; broadcasts are delivered via the group MAC address (`ff:ff:ff:ff:ff:ff`). Legacy hubs/bridges and unmanaged switches place all physically connected nodes in the same layer 2 broadcast domain. By default, a switch floods broadcasts out of every port except the source port.

## Multicast & Anycast Addressing

![[MultiAndAnycast.png]]

*Multicasting* allows one host on Internet or private network to send content to other hosts that have identified themselves as interested in receiving that content. Multicast packets are sent to a destination IP/destination MAC in a special range. For layer 2, switches must be able to multicast; otherwise, it will be treated as a broadcast. A host joins a multicast group to receive these packets, typically using *Internet Group Management Protocol (IGMP)* at layer 3.

*Anycasting* is when a group of hosts have the same IP address. A prioritization algorithm is used to select the host is closest (able to receive and process it fastest) to receive the packet. This allows the service behind the IP address to be provisioned more reliably, and allows for load balancing and failover between server hosts sharing the IP address.

***
