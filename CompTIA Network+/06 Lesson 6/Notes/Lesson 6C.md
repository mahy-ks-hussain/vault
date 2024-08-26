# IPv6 Addressing Schemes

## IPv4 Vs IPv6

IPv4 is based on a 32-bit binary number, but the way addresses have been allocated historically has been efficient and has lead to a waste of available addresses; the demand for addresses does not decrease, so the IPv4 address supply will eventually be exhausted.

IPv6 is a long-term solution to address space exhaustion. It uses 128 bits, and though only a small amount of the scheme can be currently allocated to hosts, there are still more than enough addresses in the future. IPv6 is designed to meet the demands of increasing Internet access and embedded devices with Internet connectivity.

IPv6 packets have 2 or 3 elements; a fixed-length main header, one or more optional extension headers, and the payload. There are fields for the source and destination addresses and the version, as well as:

- Traffic Class: packet priority
- Flow Label: Quality of Service (QoS) management, such as real-time streams; set to 0 for packets not part of any delivery sequence or structure
- Payload Length: up to 64 KB; if bigger, this field is 0 and a special Jumbo Payload (4 GB) option is established
- Next Header: describes what the next extension header if there is one or where the actual payload begins
- Hop Limit: replacement of TTL in IPv4 but same function

Extension headers replaces IPv4's Options field; there are several predefined extension headers to cover functions such as fragmentation/reassembly, security (IPSec), source routing, etc.

## IPv6 Address Format

IPv6 addresses contain 8 16-bit numbers (double-byte or double-octet), with each double-byte number expressed as 4 hex digits. *Canonical notion* allows the hex notation to further compressed by ignoring leading zeros and replacing contiguous series of zeros with a double-colon (can only be used once in a given address to prevent ambiguity).

> [!example]
> The binary address
> `0010 0000 0000 0001 : 0000 1101 1011 1000 : 0000 0000 0000 0000 : 0000 0000 0000 0000 : 0000 1010 1011 1100 : 0000 0000 0000 0000 : 1101 1110 1111 0000 : 0001 0010 0011 0100`
> 
> can be represented in hex as
> `2001:0db8:0000:0000:0abc:0000:def0:1234`
> 
> Canonical notation compresses this address as
> `2001:db8::abc:0:def0:1234`
> 
> However, `2001:db8::abc::def0:1234` is invalid because it is unclear which address this is:
> `2001:db8:0000:0abc:0000:0000:def0:1234` or
> `2001:db8:0000:0000:0abc:0000:def0:1234`

When used as part of a URL or web address, the IPv6 address must be surrounded with brackets.

## IPv6 Network Prefixes

The first 64 bits are used as a network ID, and the second set designate a specific interface. The interface address (host ID portion), is always the same 64-bit length.

![[IPv6IDs.png]]

Network addresses are written in classless notation where `/nn` is the length of the network prefix in bits; this is used to determine whether two addresses belong to the same IP network.

> [!example]
> If a prefix is 48 bits (/48), the remaining 16 bits can be used for subnetting.
> `2001:db8:3c4d::/48` would be a network address, and
> `2001:db8:3c4d:0001::/64` would be a subnet

IPv6 can use unicast, multicast, and anycast addressing, but not broadcasting.

## IPv6 Unicast Addressing

### IPv6 Global Addressing

Global scopes are the equivalent of IPv4 public addressing, and are routable over the internet. There are 3 parts to a global address:

- The first 3 bits (`001`) indicate the address is in the global scope
	- Globally unique unicast addressing occupied 1/8th of the total IPv6 addressing space.
	- In hex, globally scoped addresses start with a 2 (`0010` binary) or 3 (`0011` binary).
- The following 45 bits are allocated in hierarchy to regional registries, then ISPs, then end users.
- The following 16 bits identify site-specific subnet addresses.
- The last 64 bits are the interface ID.

![[IPv6GlobalAddressing.png]]

### Interface ID/EUI-64

The interface ID can be determined in two ways:

- MAC-derived address/interface identifier - Translation mechanisms in software drivers convert a 48-bit MAC to a 64-bit interface ID (EUI-64).
	- The digits `fffe` are added in the middle of the MAC
	- The first 8 bits/2 hexes are converted to binary, and the 7th bit (U/L bit) is flipped
- Privacy extensions - The client uses a pseudorandom number for the interface ID (temporary interface ID/token), which mitigates close monitoring of a host connected to the Internet.

## IPv6 Link Local Addressing

*Link local* addresses are in a single subnet (not forwarded by routers), and nodes are referred to as neighbors. The link local range is `fe80::/10`; addresses start with `fe80` with the next 54 bits set to 0, and the remainder are the interface ID.

![[IPv6LinkLocal.png]]

Equivalent to APIPA in IPv4, an IPv6 host is always configured with link local addresses (one for each link), even if it also has a globally unique address.

Link local addresses are also appended with a *zone index* (or scope ID) of "%1" (Windows) or "%eth0" (Linux) to define the source of the address and make it unique to a particular link. A host may have several links (e.g. loopback, Ethernet, VPN); each link can use the same link local address and is assigned a unique zone index. Zone indices are generated by the host; communication between hosts may refer to the link with different zone indices. It is typical for an interface to have multiple IPv6 addresses.

## IPv6 Interface Autoconfiguration & Testing

### Neighbor Discovery Protocol & Router Advertisements

The *Neighbor Discovery (ND) protocol* performs some functions of ARP/ICMP:

- *Address autoconfiguration* - allows a host to configure addresses for its interfaces automatically, and detect whether an address is already in use in the local network by using neighbor solicitation (NS) and neighbor advertisement (NA) messages.
- *Prefix discovery* - allows a host to discover known network prefixes allocated to the local segment, which facilitates next-hop determination (should a packet be sent to a local host or a router); uses router solicitation (RS) and router advertisement (RA) messages, which contain info about network prefixes served by the router, autoconfiguration options, information about link parameters (e.g. MTU, hop limit). RAs are sent by routers periodically and in response to a RS initiated  by the host.
- *Local address resolution* - allows a host to discover other nodes and routers on the local network (neighbors) also using NS and NA messages.
- *Redirection* - allows a router to inform a host of a better route to specific destination.

### Stateless Address Autoconfiguration

*SLAAC* is similar to DHCP in that:

- The host generates a link local address and ensures it is unique via ND.
- The host listens for RAs or transmits RSs using NDs. The router can either provide a network prefix, direct the host to a DHCPv6 server for stateful autoconfiguration, or a combination.

### ICMPv6

The newer version of ICMP includes:

- *Error messaging* - supports destination unreachable/timeout as in v4, and adds "Packet Too Big" error class. Routers are no longer responsible for packet fragmentation/reassembly, so the host must ensure that packets fit in the links' MTUs.
- *Informational messaging* - includes echo and redirect, and other messages classes (e.g. RS/RA and NS/NA) for ND and *Multicast Listener Discovery (MLD)*

## IPv6 Multicast Addressing

Routers must support multicast. IPv6 multicasts are split into:

- The first 8 bits indicate the multicast scope (`1111 1111` or `ff`)
- The next 4 bits flag types of multicast or are set to 0
- The next 4 bits determine scope (e.g. 1 is node-local, 2 is link local)
- The last 112 bits define multicast groups in the scope

MLD protocol allows nodes to join a multicast group and discover if members of a group are present in a subnet.

Instead of broadcasting, hosts use a multicast address for a given situation, with some well-known addresses reserved for this functionality. This allows an interface to all interfaces or routers on the same node or local link.

IPv6 uses ND instead of ARP. Each unicast address for an interface is configured with a corresponding solicited-node multicast address with the prefix `ff02::1:ff` plus the last 24 bits of the unicast address; this address is then used by ND for address resolution. This reduces how many hosts will receive ND messages (typically only 1) and is more efficient than ARP.

## IPv4 & IPv6 Transition Mechanisms

Networks can have both IPv4 and IPv4 across segments for Internet access and intranets.

### Dual Stack

*Dual stack* hosts and routers can run both simultaneously and communicated with devices configured with either type. Most modern OSes use dual stack IP and will try to initiate IPv6 communication by default. Since most services are addressed by names, the preference/availability for which type depends on the DNS records of the network.

### Tunneling

*Tunneling* can send IPv6 packets across an IPv4 network, with routing decisions based on the IPv4 address until the packet is close to the destination; at this point, the IPv6 packets are stripped from the IPv5 carrier packets and forwarded with IPv6 routing rules. Because of the high overhead, this is less efficient than dual stack.

In 6to4 automatic tunneling, no host configuration is needed to enable the tunnel; 6to4 addresses use a prefix of `2002::/16`, and has been widely replaced by IPv6 Rapid Deployment (6RD). 6RD instead uses an ISP-managed prefix along with other performance improvements.

Windows hosts can tunnel using the Teredo protocol, which sends IPv6 packets as IPv4-based UDP messages on port 3544. This protocol requires compatible clients and servers, and can be implemented on Linux using Miredo.

Generic Routing Encapsulation (GRE) allows a variety of network layer protocols to be encapsulated inside virtual point-to-point links; since this was originally designed for IPv4, it is considered a mature mechanism and can carry both IPv4 and IPv6 packets over an IPv4 network.

### Common IPv6 Address Prefixes

| **Type**               | **Prefix**            | **Leading Hex Characters**                                   |
|:---------------------- |:--------------------- |:------------------------------------------------------------ |
| Global unicast         | `2000::/3`           | 2, 3                                                         | 
| Link local unicast     | `fe80::/10`          | fe80                                                         |
| Multicast              | `ff00::/8`           | ff                                                           |
| Multicast (link local) | `ff02::/16`          | ff02::1 (all nodes), ff02::2 (all routers), ff02::1:2 (DHCP) |
| Solicited-node         | `ff02::1:ff00:0/104` | ff02::1:ff                                                   |
| Unspecified            | `::/128`             | 0::0                                                         |
| Loopback               | `::1/128`            | ::1                                                          |
| Documentation/Examples | `2001:db8::/32`      | 2001:db8                                                     |

Globally unique unicast addresses are also referred to as /48s.

The 000::/8 (first bits are 0000 000) block is reserved for special functions:

- Unspecified address  (`0:0:0:0:0:0:0:0`) - a host that hasn't obtained a valid address, also expressed as ::
- Loopback address ( `0:0:0:0:0:0:0:1`) - used for testing to have the host send itself a packet, also expressed as ::1

***
