# Dynamic Routing Concepts

## Dynamic Routing Protocols

*Dynamic routing* protocols use algorithms/metrics to create a routing info database that stores info about which networks a router is connected to and which paths should be prioritized. This info can be shared with neighbors; a learned route is one from another router.

### Topology and Metrics

Most algorithms are either *distance vector* (selecting a forwarding path based on the next hop router with the lower hop count to the destination network) or *link state* (building a complete network topology to select optimal paths) or a hybrid. The router maintains info on which route was found by which protocol, and is a separate table than the IP routing table. If a protocol's database contains more than one route to the same destination prefix, a metric is calculated to determine which route is used in the IP routing table based on lowest cost. Algorithm types determine which factors are used to calculate a metric (e.g. number of hops to destination).

### Convergence

*Convergence* is when routers that are using dynamic routing algorithms agree on the network topology. Since routers must be able to adapt to changes (e.g. new networks/routers or interface/link failures), they must communicate changes to other routers to prevent black holes (packet discarded without notification) and loops (forward around network until TTL expiration). In a steady state, all routers share the same topology; the time taken to reach steady state is a measure of routing protocol's convergence performance.

Flapping interfaces frequently change between online and offline, and route flapping refers to a router changing the properties of an advertised route quickly and often. Both can cause problems with convergence.

## Interior Vs Exterior Gateway Protocols

A group of network prefixes under the administrative control of a single owner to establish boundaries is referred to as an *autonomous system (AS)*; within an AS, an *Interior Gateway Protocol (IGP)* identifies routes within an AS. An *Exterior Gateway Protocol (EGP)* advertises routes between AS's and includes a field to communicate the AS ID and allows owners to determine whether they can use paths through another organization's network.

Common protocols include:

| **Protocol**                                       | **Type**               | **Class** | **Transport**         |
|:-------------------------------------------------- |:---------------------- |:--------- |:--------------------- |
| Routing Information Protocol (RIP)                 | Distance Vector        | IGP       | UDP (port 520 or 521) |
| Enhanced Interior Gateway Routing Protocol (EIGRP) | Distance Vector/Hybrid | IGP       | Native IP (88)        |
| Open Shortest Path First (OSPF)                    | Link State             | IGP       | Native IP (89)        |
| Border Gateway Protocol (BGP)                      | Path Vector            | EGP       | TCP (port 179)        | 

While all modern protocols use classless addressing, legacy classful protocols do not use subnet masks or network prefixes; instead they determine an IPv4 network ID based on the value of the first three bits of the address. Not all protocols support IPv6.

Most routers operate dual stack routing of both IPv4 and IPv6, with each having a separate routing table.

### Routing Information Protocol (RIP)

RIP considers only lowest hop count (distance) to select the optimal path. RIP sends regular updates of its entire routing database to neighbor routers, and can send triggered updates when changes occur. When a router receives an update from a neighbor, it adds unknown routes to its own routing table, increases the hop count by 1, and identifies the originator of the update as the next hop to the specified networks. The process by which two routers learn of each others networks without direct communication, using the distance vector process, is often referred to as "routing by rumor".

> [!example]
> Router A learns about networks 3 and 4 from B and adds 1 to the hop count for these routes. Router B learns about network 1 from A and about network 4 from C. Router A learns about C's networks through "routing by rumor".
> ![[DistanceVectorPathUpdates.png]]
> 
> In a mesh topology where there are multiple paths between networks, A has two possible paths to network 3. A can forward out of G1 over network 2, taking one hop, or A can forward out of G2 via C and B taking two hops. The single hop route is route preferred, but if G1 goes down, all related G1 entries would be removed and the alternate route will be taken.
> ![[MeshPaths.png]]

To prevent looping, the maximum hop count is 15, which in turn limits the size of a RIP network (a hop count of 16+ is unreachable).

#### RIP Versions

- RIPv1 - classful, broadcasts updates over UDP 520
- RIPv2 - classless, multicasts over UDP 520 and support authentication
- RIPng - next generation designed for IPv6, uses UDP 521

RIP's simplicity is suitable for small networks with limited failover routes. DV algorithms require routers to regularly send their routing tables to neighbors, which is not scalable in large networks. DV also is slower to converge than link state. 

### Enhanced Interior Gateway Routing Protocol (EIGRP)

EIGRP supports IPv4 and IPv6 as well as classless addressing, and fixes limitations in IGRP. EIGRP is typically an advanced DV or hybrid routing protocol; it relies of neighbor routers to report paths to remote networks, but uses a metric of administrator weighted elements, which by default are bandwidth (cost based on lowest bandwidth) and delay (time to traverse link; more important for time-sensitive data, and calculated as cumulative of all outgoing interfaces in the path).

EIGRP sends a full update when first making contract with a neighbor and then only sends updates when there's a change, giving good convergence performance. EIGRP uses regular hello messaging to confirm connectivity with neighbors, and alongside the routing information base it maintains a topology table to prevent loops and support more hops (nominally up to 255).

EIGRP is native IP and is encapsulated directly in IP datagrams (doesn't use TCP/UDP); it is tagged 88 in the Protocol field IP header, and updates are transmitted with multicasting.

### Open Shortest Path First (OSPF)

OSPF is a link state protocol best used for large organizations with path redundancies. It has better convergence than RIP and was originally designed with classless addressing. OSPF is hierarchical instead of flat like RIP/EIGRP, meaning that the networks/hosts/routers in an AS are grouped into OSPF areas. In a given area, routers share the same database of networks served, and border routers can connect to multiple areas. The backbone router, always Area 0, is created by the collection of border routers and is invisible to non-border routers.

![[OSPF.png]]

In a given area, routers exchange hello message for keep-alive packets and to acquire neighbors. Neighbors share Link State Advertisement (LSA) updates to build a consistent Link State Database (LSDB) representing the area's topology. The router uses the shortest path first (SPF) algorithm to analyze the LSDB and add least-cost, loop free routes to its routing table. OSPF uses smaller and more frequent updates to reach convergence quicker and more efficiently supports larger networks. Subdividing into areas minimizes traffic that needs to be passed around the network in whole. However, link state algorithms also require more CPU and memory resources.

OSPF uses its own datagram format in multicasts, tagged as 89 in the IP Protocol field. OSPF support plaintext or cryptographic authentication, and uses various packets types/mechanisms for sequencing/reliability/error checking.

### Border Gateway Protocol (BGP)

BGP is designed to be used between routing domains in a mesh internetwork and is therefore used as the routing protocol on the Internet, especially between ISPs. IANA allocates ASNs (autonomous system numbers) to ISPs via regional registries. BGP is an exterior gateway protocol for communication between routers in separate AS's. When used within an AS, it is referred to as Interior BGP (IBGP), and as Exterior BGP (EBGP) when uses between AS's.

AS's hide the complexity of private networks from the public network; otherwise, routing tables would become too to process if every Internet location has to be propagated to every Internet router. Each edge router in an AS exchanges only the minimum reachability info needed, or path, to another AS instead of the networks/hosts within. BGP prioritizes stability and can be slow to converge.

BGP uses Network Layer Reachability Information (NLRI), which is classless; path selected is based on multiple metrics including hop count, weight, local preference, origin, and community. BGP is not purely distance vector is more often classified as a path vector routing protocol.

BGP uses TCP port 179.

## Administrative Distance

The first determining factor when making preferences for a route with multiple entries is the prefix length: longer prefixes/longest prefix match is preferred.

> [!example]
> For the two entries `198.51.100.0/24 g0` and `198.51.100.0/28 g1`, `g1` is preferred because it has the longer and more specific prefix.

Since each supported protocol in the router can add a route for any destination prefix to the routing table, that means there can be multiple routes for an identical length prefix. Each protocol uses different methods to determine the least-cost path but cannot compare routes from other protocols in the table. The *administrative distance (AD)* is used to express the relative trustworthiness of a route's protocol.

Default AD values can be adjusted. A lower AD value is more preferred, and a value of 255 means the route is not used.

| **Source**                         | **AD** |
| ---------------------------------- | ------ |
| Local interface/directly connected | 0      |
| Static route                       | 1      |
| BGP                                | 20     |
| EIGRP                              | 90     |
| OSPF                               | 110    |
| RIP                                | 120    |
| Unknown                            | 255    | 

A static route with a high AD can be defined as a backup if a learned route update fails; typically, the router prefers a learned route because it has a lower AD.

## Classless Inter-Domain Routing (CIDR)

CIDR (or supernetting) uses bits normally assigned to the network ID (in classful addressing) to mask the complexity of the subnet and host addressing scheme in that network.

Instead of allocating a Class B (`/16`) network to a company, several contiguous Class C (`/24`) addresses can be assigned. Instead of having complicated routing tables for using multiple IP networks in the same location, CIDR collapses all routing entries into just one.

> [!example]
> If a company is assigned network addresses `198.51.101.0` through `198.51.103.0`, two bits need to be allocated from the network address to summarize all the networks, making the supernet prefix `/22` or the subnet mask `255.255.252.0`.
> ![[CIDR.png]]
> 
> ANDing is still used to determine whether to route; if the result is the same network ID as the destination address, then it is effectively the same network. In this example `198.51.100.1` is in the supernet but not `198.51.104.1`.
> ![[CIDRAND.png]]
> 
> Routers outside of the network simply use the `/22` prefix and therefore the internal complexity isn't added to external router's tables. The LAN's internal routers use `/24` or multiple prefixes to create multiple subnets of different sizes.
> ![[CIDRPrivatePublic.png]]

> [!warning]
> Subnetting and supernetting must use a classless routing protocol (where the network mask is not based on the first octet of the IP address). Dynamic routing protocols that support classless addressing include RIPv2, EIGRP, OSPF, and BGPv4.

## Variable Length Subnet Masks (VLSM)

VLSM complements classless addressing by using network prefixes of different lengths within an IP network to create subnets of different sizes, matching more closely to how many subnets and hosts per subnet are needed; by not having multiple subnets of the same size and mask, this prevents wasting IP addresses and needing more routing interfaces. 

> [!example]
> A company with three sites each has differing network sizes and IP address requirements, as well as subnets representing point-to-point WAN links between routers.
> ![[VLSMExample.png]]
> 
> The subnets are organized in descending order by the number of hosts. This means:
> 1. The largest subnet has 80 hosts, so a minimum of 7 bits (2<sup>7</sup>) are needed for addressing. Accounting for the two network and broadcast addresses, this allows for 126 host addresses. 7 bits makes the prefix `/25` (32 - 7).
> 2. For the 30-host subnet, using 5 bits meets the requirements exactly, so the prefix is `/27`.
> 3. For the 8-host and two 12-host subnets, 4 bits are needed, giving each subnet 14 usable addresses.
> 4. Since the routers use point-to-point links, no more than two addresses will be needed, so the prefix is `/30`.
> 
> Final result:

| **Office**               | **# of IP Addresses Required** | **Mask Bits** | **Actual # of IP Addresses** | **Prefix** | **Subnet**          | **Subnet Mask**   | **Useable Host Address Range** | **Broadcast Address** |
|:------------------------ |:------------------------------ | ------------- | ---------------------------- |:---------- |:------------------- |:----------------- |:------------------------------ |:--------------------- |
| Main Office 1 (Router A) | 80                             | 7             | 126                          | `/25`     | `198.51.100.0/25`  | `255.255.255.128`| 1-126                          | 127                   |
| Main Office 2 (Router A) | 30                             | 5             | 30                           | `/27`     | `198.51.100.128/27`| `255.255.255.224`| 129-158                        | 159                   |
| Main Office 3 (Router A) | 8                              | 4             | 14                           | `/28`     | `198.51.100.160/28`| `255.255.255.240`| 161-174                        | 175                   |
| Branch Office (Router B) | 12                             | 4             | 14                           | `/28`     | `198.51.100.176/28`| `255.255.255.240`| 177-190                        | 191                   |
| Branch Office (Router C) | 12                             | 4             | 14                           | `/28`     | `198.51.100.192/28`| `255.255.255.240`| 193-206                        | 207                   |
| Router A <- -> Router B  | 2                              | 2             | 2                            | `/30`     | `198.51.100.208/30`| `255.255.255.252`| 209-210                        | 211                   |
| Router A <- -> Router C  | 2                              | 2             | 2                            | `/30`     | `198.51.100.212/30`| `255.255.255.252`| 213-214                        | 215                   |
| Router B <- -> Router C  | 2                              | 2             | 2                            | `/30`     | `198.51.100.216/30`| `255.255.255.252`| 217-218                        | 219                   |

> All the subnets except for Main Office 2 (30-host) have room for growth.
> ![[VLSMDesign.png]]
> ![[VLSMTopology.png]]

***
