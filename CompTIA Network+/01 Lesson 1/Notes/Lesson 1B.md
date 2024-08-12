# SOHO Networks

## SOHO Routers

→ **Small office/home office (SOHO)**: category of LAN with a small number of hosts using one integrated appliance for local and Internet connectivity.

- **Local area network (LAN)**: network in a single location.
	- Includes residential networks with few computers, and enterprise networks with hundreds of servers and thousands of workstations
- **Wide are network (WAN)**: networks in different geographic regions with shared links. SOHO routers primarily forward traffic between the LAN and the WAN.

## SOHO Router Functions

### Layer 1

- RJ-45 ports to connect to a local cabled network, and are usually labeled `LAN`.
- Radio antennas to transmit and receive wireless signals.
- Modem to connect to a Internet Service Provider's (ISP's) network. This port is usually labeled `WAN`.
	- Can be RJ-45 or RJ-11 (for digital subscriber line (DSL))

### Layer 2

- RJ-45 jacks connected internally by Ethernet switch
- Radio antennas implement a Wi-Fi standard and function as a wireless access point
- Bridge created between WAP and Ethernet switch via internal port, so wired and wireless segments become one logical local network
- Each host is identified by a MAC address

![[SohoRouter.png]]

### Layer 3 Functions

- Handles forwarding between local private network and public internet using *internet protocol (IP)* addresses

> [!info]
> - Private IP address range: `192.168.1.0/24`
> - Router IP address range: `192.168.1.1` or `192.168.1.254`
> - Internal networks such as a home or small office LAN use reserved or private IP address ranges.

> [!info]
> There are 3 private/internal IP address ranges that a LAN connected device can have:
> - Reserved Class A: `10.x.y.z`
> - Reserved Class B: `172.16.x.y` through `172.31.x.y`
> - Reserved Class C: `192.168.x.y`
> - Private loopback: `127.0.0.1`
> - APIPA: `169.254.x.y`
> IP addresses not in these ranges are most likely public.

![[NetworkSegments.png]]

The router's *DHCP (dynamic host configuration protocol)* allocates unique IP addresses to each host wired or wirelessly connected. The IP address will have a similar address to the router except for the last octet.

The router's WAN is allocated a public IP address by the ISP. When a local-connected host attempts to access an IP address outside the private network IP address range, the router forwards that packet over its WAN and directs replies to the host on the LAN.

### Security Functions

Security issues can occur and must be mitigated at every layer.

The WAN can be considered as the network perimeter; the SOHO router can use *filtering rules (e.g. firewall)* on traffic coming into and out of the private segment, such as filtering based on specific ports (layer 4).

Whereas any host host can connect to the network via RJ-45 (wired), the wireless segment is typically encrypted and requires a passphrase to successfully join. Router management and configuration settings are also typically protected behind a passphrase login.

## The Internet

For SOHOs, Internet access is facilitated using the *public switch telephone network PSTN*, with the router itself (and any other terminating/routing equipment) considered a *customer premise equipment (CPE)*; the router and equipment may be telco- (telecommunications company) or customer-owned.

Using the WAN port and modem, CPEs are connected to the local loop (customer-site cabling to local exchange), where a *demarc (e.g. demarcation)* point indicates where the telco's cabling enters the customer site.

High bandwidth trunks connect *Internet eXchange Points (IXPs)*. In an IXP datacenter, one ISP create links between their networks via transit and peering arrangements, which allows traffic to move to and from another ISP.

ISPs have a tiered hierarchy that governs the extent of dependency on transit arrangements with other ISPs.

### Internet Standards

There are 2 major organizations that create common protocols for the Internet:

- **Internet Assigned Numbers Authority (IANA)**: allocates IP addresses to regional registries (that then allocate to local registries or ISPs), maintains top-level domain space, currently run by *Internet Corporation for Assigned Names and Numbers (ICANN)*
- **Internet Engineering Task Force (IETF)**: creates solutions to the needs of the Internet, adopts new standards *(Requests for Comments (RFCs))* that describe network services/protocols/implementation and summarize policies
	- RFCs are never updated; only new RFCs are published when a change is required
	- Some RFCs are information or experimental, and some are actual standards

> [!warning]
> The Internet model[^1] simplifies the OSI model by:
> - Link/Network Interface: OSI 1 and 2
> - Internet/Network: OSI 3
> - Transport: OSI 4
> - Application: OSI 4, 5, and 6
> - ![[OSIvsTCPIPModel.png]]

> [!info]
> 
> | **Layer**        | **Protocols (non-exhaustive)**                                             |
> |:---------------- |:-------------------------------------------------------------------------- |
> | 7 - Application  | DHCP, DNS, HTTP/HTTPS, IMAP, IRC, LDAP, MQTT, NTP, POP, SMTP, SNMP, Telnet |
> | 6 - Presentation | ASCII, GIF, JPEG, MPEG, PNG                                                |
> | 5 - Session      | NetBIOS, PAP, PPTP, RPC, TCP, SMPP, SCP, SOCKS                             |
> | 4 - Transport    | DCCP, FCP, MPTCP, SCTP, SPX, SST, TCP, UDP                                 |
> | 3 - Network      | EIGRP, ICMP, IGMP, IPsec, IPv4/IPv6, IPX, OSPF, PIM, RIP                   |
> | 2 - Data Link    | ATM, CDP, CAN, Frame Relay, HDLC, LLDP, MPLS, PPP, SLIP, SMLT, STP, ARP         |
> | 1 - Physical     | Bluetooth, DSL, Ethernet, 5G/LTE, IEEE 802.11 (Wi-Fi), USB                 |

***

[^1]:[TIA-568 - TIA Online](https://tiaonline.org/standard/tia-568/)
