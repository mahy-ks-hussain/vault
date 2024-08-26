# Installing & Troubleshooting Routers

## Edge Routers

Router placement is mostly determined by the IP networks and subnets created:

- Hosts with addresses in the same subnet/IP must not be separated by a router
- Hosts with addresses in different subnets/IPs must be separated by a router

*Edge routers* are placed at the network perimeter and distinguish between external/Internet and internal interfaces. Edge routers can frame and repackage data from private LAN formats to WAN Internet access formats. Customer routers are referred to as customer edge (CE) and service providers' are referred to as provider edge (PE). Edge routers that work with DSL or cable broadband are referred to as small office/home office (SOHO) routers.

An integrated services router combines DSL Internet access with Ethernet switch, Wi-FI, and VoIP as a single solution for remote sites and branch offices.

![[IntegratedRouter.png]]

Routers in medium/large networks are complex appliances with specialized processors and memory buffers for routing/forwarding. Advanced services routers typically support plug-in cars for WAN interfaces and support configuring site-to-site virtual private networks (VPNs), providing edge connectivity over Carrier Ethernet networks.

![[AdvancedRouter.png]]

## Internal Routers

Internal routers have no public interfaces and are positioned to implement the desired network topology, including controlling traffic between local subnets or OSPF areas.

![[RouterPlacement.png]]

### Subinterfaces

When a network is segmented using managed switches' VLAN (virtual LAN) feature, traffic between VLANs must be routed. Therefore, a router with a single interface (one-armed router/router on a stick) can be connected to a trunk port on the switch, which will then carry all VLAN-to-VLAN traffic that needs to be routed. The physical interface on the router is configured with multiple *subinterfaces*/virtual interfaces, each configure with a specific VLAN ID. The subinterface receives traffic from a given VLAN and routes it to the subinterface serving the destination VLAN.

![[RouterOnAStick.png]]

### Layer 3 Capable Switches

Passing traffic between a router appliance and the switch via a trunk link is inefficient and not scalable past tens of VLANs. Therefore, enterprise networks use *layer 3 switches* that are optimized for routing between VLANs. Such switches can use static and dynamic routing to identify which VLAN an IP address should be forwarded to. Layer 3 switches can maintain a mapping table of IPs to MACs so that low-latency hardware-based forwarding can be used after a path is established. Layer 3 switches do not typically have WAN interfaces and therefore are not used at the network edge.

## Router Configuration

Routers do not have peripherals and are thus configured via a console port, or SSH (Secure Shell) connection via the IP address of any configured interface. It is considered best practice to create a virtual/loopback interface in the router's OS and assign it an IP address for remote management, in the event of a hardware fault or other inaccessibility reasons. This method gives the router an internal IP address that is not connected to any physical network and thus doesn't rely on a specific network link being available.

Once a router is placed, connected, and is being managed, configuration involves:

- Applying an IP configuration to each interface
- Configuring 1+ routing protocols and/or static routes

The `show route`, `show ip route`, `show ipv6 route`, and other commands will display the active routing table, destination, gateway, AD/metric, interface, and source:

- C - connected
- S - static
- R - RIP
- B - BGP
- D - EIGRP
- O - OSPF

## ROUTE

The `route` command can be used on Windows (`route print`) and Linux to view and modify the routing table. Other than the loopback addresses and local subnet, most routing tables typically have a single entry for the default route, represented as the destination `0.0.0.0./0`; any traffic not addressed to the local subnet is sent over the default route.

In Windows, to add a route, use `route [-f -p] add DestinationIP mask Netmask GatewayIP metric MetricValue if Interface` where:

- `DestinationIP` is a network/host address
- `Netmask` is the subnet mask for `DestinationIP`
- `GatewayIP` is the router to use to contact the network/host
- `MetricValue` is the cost of the route
- `Interface` is the adapter the host should use if the host is multihomed

Routes added in this way are by default non-persistent and will be discarded upon reboot; to permanently store the route into the registry, use the `-p` switch. The command also supports `route delete` and `route change`.

In Linux, the routing table is show by entering the command with no parameters. It does not support `route change` and cannot be used to add persistent routes. The `iproute2` package replaces deprecated legacy CLI tools; `ip route show` and `ip route add` should be used instead.

## TRACERT & TRACEROUTE

### TRACEROUTE

The `traceroute` command tests the entire path between two nodes to isolate the node or link causing a problem. It is supported on Linux and router operating systems, and uses UDP probe messages (port 32767 with TTL of 1) by default. The first hop should reduce the TTL to zero and respond with and ICMP Time Exceeded message. The command then increments the TTL by 1 and sends a second probe that should reach the second hop router. This process is repeated until the final node is reached, which should reply with an ICMP Port Unreachable response. The command will output the number of hops, the IP address of the interface from which the router receives the probe (ingress interface), and the time take to respond to each probe in milliseconds. An asterisk is shown next to each probe if an acknowledgement is not received within the timeout period; this can mean that the interface is not responding, or that the router is configured to drop packets with expired TTLs silently.

Using the `-I` switch will use ICMP Echo Request probes instead of UDP. For IPv6, `traceroute6` or `-6` are used.

### TRACERT

On Windows, the `tracert` command uses ICMP Echo Request probes by default, issuing a probe with a TTL of 1. The first hop should reduce this to zero and respond with a Time Exceeded response; the TTL is then incremented by 1 each time to find the full path. Switches must precede the target IP/host:

- `-d` to suppress name resolution
	- When using host names instead of IP addresses, the `-6` switch forces the command to use IPv6 instead of IPv4
- `-h` to specify the maximum number of hops (default is 30)
-  `-w` to specify a different timeout value (default is 4000 ms)
	- If after increasing this value the destinations become reachable, there is likely a bandwidth issue

## Missing Route Issues

If a default gateway can be pinged but not some or all hosts on the network, a routing issue should be suspected, oftentimes due to a router going offline without an alternative path to the network.

Use `traceroute` to help identify if it is a router configuration/topology issue by seeing where the network path is failing, and the `route` and `show route` commands to check routing tables of intermediate systems in the path.

When inspecting routing tables, use `show ip route w.x.y.z` to check for the presence of a route to a specific IP network. Missing routes may be caused by an incorrect/missing required static route, or because a router fails to communicate with its neighbors and doesn't receive routing protocol updates. Performing a device configuration review involves checking that the running configuration matches the documented baseline.

Attempt to ping router nods that are neighbors of the system with the issue in order to check basic connectivity. If there is a network path and neighbors are online, check the protocol configuration for an authentication issue or incorrect parameter.

## Routing Loop Issues

*Routing loops* occur when two routers use one another as the path to a network. Packets caught in a routing loop circle around until the TTL expires. A symptom of a routing loop is routers generating ICMP Time Exceeded messages.

![[RouterLooping.png]]

To prevent loops, distance vector protocols utilize:

- Maximum hop counts: if the cost exceeds a certain value (16 in RIP), the network is deemed unreachable. A poison route is one with a hop count of 16, providing an explicit failure notice to other routers
- Holddown timer: if a node declare a network unreachable, its neighbors start a holddown timer; any updates about that route received from other nodes are discarded for the duration of the timer. This is to ensure that all nodes have converged information about an unreachable network
- Split horizon: prevents a routing update from being copied back to the source

Link state protocols ensure that each node has a consistent view of the network through continuous regular updates flooded to all nodes in the domain. A loop in a link state routing domain usually indicates that updates are not being propagated correctly. The `traceroute` command can help identify loops by showing if there are IP addresses appearing multiple times.

## Asymmetrical Routing Issues

*Asymmetrical routing* refers to a topology where a return path is different to the forward path, which is common when load balancers are used and when routing takes place over multiple redundant paths over the Internet/complex internetwork. Asymmetric routing is problematic where the return path is a much higher latency than the forward path, or when the difference between the paths causes stateful firewall or NAT devices to filter/drop communications. Firewall/NAT devices should not be placed in the middle of a network where the paths could diverge. Problems may be caused by incorrectly configured static/dynamic routes. Use `traceroute` on the sender and receiver to compare per-hop latency.

## Low Optical Link Budget Issues

The *optical link budget*/loss budget is the amount of loss suffered by all components along a fiber path, which is calculated using:

- Attenuation - loss over cable length based on fiber type and wavelength
	- Single mode is up to 0.4 dB/km and multimode is from 0.8-3 dB/km
- Connector - each one incurs an assumed loss of 0.75 dB
- Splices - splices are accounted as 1 dB for mechanical, 0.3 dB for fusion

Estimated loss budget should be calculated when planning the link. The link should be tested during deployment using a OTDR to get the actual value; significant differences in loss may reveal an installation fault or something else unexpected.

The power budget is calculated from the Tx power and Rx sensitivity (in dBm). The loss budget must be less than the power budget. There should be a margin factored in the event of suboptimal installation, aging, repairs, and variations in temperature. Low margins will most likely result in the link not achieving the needed bandwidth. This can be addressed with better/fewer splices or using an amplifier.

Most outdoor plants have a margin of at least 5 dB, whereas in controlled-environment datacenters the margin can be lower.

> [!info]
> dBm (decibel per milliwatt) measures signal strength against a reference value, where 0 dBm is 1 milliwatt. Ethernet transceivers typically have a negative dBm which output less than 1 mw.

***
