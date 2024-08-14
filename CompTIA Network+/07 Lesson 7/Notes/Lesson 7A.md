# Routing Concepts

## Routing Tables & Path Selection

Routers are multihomed, intermediate systems with links and network topology information to facilitate packet forwarding between subnets or around an internetwork. Info about the location of other IP networks/hosts is stored in the *routing table*, where each entry represents an available route to a destination:

- *Protocol* - source of the route
- *Destination* - routes can be defined to specific hosts but are more generally directed to network IDs. The most specific destination prefix (longest mask) will be selected as the forwarding path if there is more than one match.
- *Interface* - the local interface to use to forward a packet along the chosen route, which might be represented as the IP address of the interface or as a layer 2 interface ID
- *Gateway/next hop* - the IP address of the next router along the path to the destination

## Static & Default Routes

There are four general categories of routes:

- Direct network - subnets to which the router is directly attached
- Remote network - subnets and IP networks that aren't directly attached
- Host - to a specific IP address, has a /32 network prefix
- Default - used when an exact match for a network or host route isn't found

*Directly connected routes* are entries where the subnet has an active connection to a router. *Static routes* are manually added and only changed if edited by an admin; these should not be used where there is frequent topology changes since each router would have to be manually updated. Static routes can be persistent/permanent or not, the latter which is removed when the router is rebooted. If a static route is not reachable, it gets disabled. *Default routes* identify the next hop router for a destination that can't be matched by another entry in the table, where the destination address is represented by `0.0.0.0/0` for IPv4 or `::/0` (IPv6). Most end systems have a default route pointing to the default gateway, which can be the simplest way for an edge router to forward traffic to an ISP's routers.

> [!example]
> Considering three routers connected as such:
> ![[RoutersInSeries.png]]
> Router A is directly connected to 1 and 2 and statically to 3 and 4
> Router B is directly connected to 2 and 3 and statically to 1 and 4
> Router C is directly connected to 3 and 4 and statically only to 0, the default route, and has no knowledge of 1 and 2; it will forward packets for 1 and 2 over G0

## Packet Forwarding

If there is a match in the routing table for a received packet, the router will encapsulate the packet in a new frame and forward it from one of its interfaces:

- If it can be delivered to a directly connected network via Ethernet, the router will use ARP or ND to determine the interface address of the destination host
- If it can be forwarded via gateway over Ethernet, it inserts the next hop router's MAC address into the new frame
- If it can be forwarded via gateway over non-Ethernet, the router encapsulates the packet in the appropriate frame type
- If it cannot be matched, the packet is either forwarded via the default route, or dropped with the source host notified that it was undeliverable

### Hop Count

When forwarding via a gateway, each router along the path is a *hop*.

> [!example]
> In this example, host A takes 1 hop to reach LOCAL_SRV via direct connection on the LAN router. Switches do not count as hops.
> Host B takes 9 hops to reach REMOTE_SRV with traffic routed via two ISP networks.
> ![[HopCount.png]]

### Time To Live

At each router, the *TTL* IP header is decreased by 1 (or greater if the router is congested); this means the TTL is the number of seconds a packet can remain on the network before being discarded. TTL is defined as a unit of time but is interpreted as a maximum hop count in practice. When the TTL is 0, the packet is discarded to prevent badly addressed packets from continuing to circulate in the network.

## Fragmentation

Delivery is not guaranteed, and a packet might be lost, delivered out of sequence, duplicated, or delayed. If there are network limitations, IP may *fragment* the packet into smaller pieces to fit in the MTU of the data link protocol frame.

In IPv4, the ID/Flags/Fragment Offset IP header fields are used to record the sequence of packets sent and to indicate if the datagram has been split between frames or encapsulated in different frame types.

In IPv6, routers do not perform fragmentation; the host must use path MTU discovery to work out the MTU supported by each hop and creates IP datagrams to fit the smallest MTU.

***
