# Network Addressing Services

## Dynamic Host Configuration Protocol

The *Dynamic Host Configuration Protocol (DHCP)* automatically allocates an IP address, subnet mask, default gateway, and DNS server addresses when a host connects to a network. DHCP is supported by all major operating systems and is embedded in many SOHO appliances. A host is configured to use DHCP by specifying this option in its TCP/IP settings.

![[DHCPProcess.png]]

A DHCPDISCOVER packet is broadcasted to find a DHCP server. All communications occur on UDP 67 (server) and 68 (client). Once an IP address is available, the DHCP server responds with a DHCPOFFER packet containing the address and other configuration info; this packet is usually unicast and addressed by the requestor's MAC. If a host cannot receive unicast packets without an IP address, a broadcast bit should be set in the DHCPDISCOVER packet.

The client can then accept using a DHCPREQUEST packet that is also broadcasted, to which the server responds with DHCPACK packet. The client broadcasts an ARP message to check that the given address is unused; if it is unused, it will use the address, otherwise, it will decline and request another one.

The address is leased by the server for a set period of time, and the client can renew or rebind it before it expires; otherwise, the client must release it and re-discover again.

> [!info]
> The DHCP lease process is also referred to as the DORA process:
> - Discover
> - Offer
> - Request
> - Ack(nowledge)

## DHCP Server Configuration

DHCP servers (service or appliance) must have their own static IP address and a configured range/pool (*scope*) of IP addresses and subnet masks and other parameters to allocate. The scope of IP address must be defined as a start and end address and a subnet mask; the server keeps a 1:1 mapping of scopes to subnets. The server must be in the same subnet as its clients. Not all devices support multiple DHCP scopes, and if they do, it must choose the pool to fulfill the request with based on the subnet of the requestor.

A client cannot choose between multiple servers; therefore if there are multiple servers for fault tolerance, they must have split/nonoverlapping scopes. DHCP for multiple subnets is typically handled by configuring relay agents to forward requests to a central DHCP server.

## DHCP Options Configuration

### Lease Time & Available Leases

A client can renew its lease when at least half the period has elapsed (T1 timer). If the original DHCP server does not respond to the renewal request, it will attempt to rebind the same configuration with another server (by default, after 87.5% of the lease duration (T2 timer)). If this also fails, the client releases the address and continues to broadcast to discover another server.

Long lease times mean the client does not have to renew as often, but the DHCP server's available pool is not replenished as often. Shorter lease periods should be used when there is a small supply of addresses so that the server can reassign addresses from inactive hosts.

On Windows, `ipconfig` can be use to force a release; if a lease isn't obtained, it will revert to an APIPA or link-local configuration in the `169.254.0.0/16` range. On Linux, the `dhclient` or `NetworkManager` or `systemd-networkd` can be used; if a lease isn't obtained, it will use link-local or set it to unknown (`0.0.0.0`) or leave the interface unconfigured.

### Options

Other options that can be supplied are identified by a tag byte/value between 0 and 255 exclusive, including:

 - Default gateway (IP address of the router)
 - IP address(es) of DNS servers for name resolution
 - DNS suffix (domain name) to be used by the client
 - Other options such as time synchronization (NTP), file transfer (TFTP), or VoIP proxy

Default/global options can be configured server-wide, and can then be overridden at the scope level.

## DHCP Reservations & Exclusions

Static IP addresses can be assigned using address out of the scope, or the address can be assigned from a configured exclusion range. However, this does not allow for centralized configuration management.

A *reservation* is mapping of MACs/interface IDs to a specific IP in the DHCP pool, so that when a request arrives from that specific interface, it is assigned the same address every time (static/fixed address assignment). An automatically allocated reservation is an address leased permanently to a client; unlike static allocation, an administrator does not predetermine which specific IP will be leased.

## DHCP Relay & IP Helper

Since routers do not typically forward broadcast traffic, meaning that every domain would need its own DHCP server, a *DHCP relay* agent can be used instead to forward DHCP traffic between subnets (RFC 1542 compliant). The HDCP relay intercepts DHCP broadcast frames, applies a unicast address for the appropriate server, and forwards them over the interface for the server's subnet. The server can identify the original IP subnet from the packet and offer a lease from the appropriate scope. The relay can also perform the reverse process of directing response from the server to the appropriate client subnet. The *IP helper* function can be configured on routers to allow certain types of broadcast traffic, including DHCP relaying, to be forwarded to an interface; UDP forwarding is a more generic version of this functionality used for NTP and other broadcast-based applications.

> [!example]
> 
> ![[DHCPRelay.png]]
> 
> Hosts in the `10.1.20.0/24` and `10.1.10.0/24` subnets need DHCP services for autoconfiguration, but the server is in a different subnet. The router is set up as a DHCP relay agent by running:
> 
> `interface eth1`
> `ip helper-address 10.1.0.200`
> `interface eth2`
> `ip helper-address 10.1.0.200`

## DHCPv6 Server Configuration

Given IPv6's SLAAC process (Stateless Address Autoconfiguration) being able to locate routers (default gateways) and generate a host address and suitable network prefix automatically, DHCPv6 instead provides additional option settings. The process is the same but with a different message format. Clients instead use the multicast address `ff02::1:2` and ports 546 (client) and 547 (server) to discover a DHCP server.

In stateless mode, a client obtains a network prefix from a Router Advertisement and uses it with the specific interface ID. The router can use flags to tell a client that a DHCP server is available; if so, the client solicits a DHCPv6 server using the `ff02::1:2` multicast address to request the additional info.

![[DHCPv6Stateless.png]]

In stateful mode, the host can obtain a routable address from a DHCPv6 scope plus any other options. The scope must have a defined network prefix and potential address exclusions that should not be offered. The host must still listen for router advertisements to obtain the network prefix and default gateway. There is no mechanism in DHCPv6 to set the default route.

![[DHCPv6Stateful.png]]

***
