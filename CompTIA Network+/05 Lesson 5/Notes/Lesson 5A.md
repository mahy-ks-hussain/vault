# IPv4 Addressing Schemes

Transmission Control Protocol/Internet Protocol (TCP/IP) has IPv4 and IPv6. The former is much more widely adopted, while the latter has a much larger address space and different configurations for clients.

## IPv4 Datagram Header

Layer 3 uses IP to provide logical subdivisions and multiple networks via addressing/forwarding.

The *Internet Protocol (IP) header* contains fields for addressing and forwarding:

- Version - indicates IP version
- Length - size of header and total packet size including payload. The maximum theoretical size is 65,535 bytes but most actual packets are much smaller to avoid fragmentation when transported as frames
- Protocol - described what is encapsulated in the payload so that the receiver knows how to process it. This is typically a Transmission Control Protocol (TCP/6) segment or a User Datagram Protocol (UDP/17) datagram at the Transport layer (6 and 17, or their hex values 0x06 and 0x11 are assigned by IANA).

![[IPv4Header.png]]

Some protocols run on IP instead of the Transport layer, including:

- Internet Control Message Protocol (ICMP/1) - status messaging and connectivity testing
- Internet Group Management Protocol (IGMP/2) - multicasting
- Generic Routing Encapsulation (GRE/47) - tunneling packets across on intermediate network, such as for VPNs
- Encapsulating Security Payload (ESP/50) and Authentication Header (AH/51) - used for encrypted IP (IPSec)
- Enhanced Interior Gateway Routing Protocol (EIGRP/88) and Open Shortest Path First (OSPF/89) - used by routers to exchange info about paths to remote networks

## IPv4 Address Format

At the Network layer, IP source and destination addresses are used to forward packets to the correct destination using:

- *Network ID* - common to all hosts on the same IP network
- *Host ID* - uniquely identifies a host in an IP network

### 32-bit IPv4 Addressing

IPv4 addresses are 32 bits long subdivided into 4 octets, when written as binary. For readability, addresses are formatted with *dotted decimal notation* in which each octet is converted to decimal and then separated by periods.

![[DottedDecimal.png]]

## Network Masks

32-bit *netmasks* conceal the host ID and reveals only the network ID; masks can only have contiguous binary 1s. ANDing a mask and an IP address gives the network ID portion (1 & 1 = 1, anything else is 0).

![[OctetValues.png]]

> [!example]
> In the IP address `198.51.100.1` and mask `255.255.255.0`, the values are converted to binary, then ANDed, then converted back to dotted decimal notation. The resulting value is the same as the IP address except the last octet, which is not masked.
> ![[AndingForNetworkID.png]]
> 
> A prefix/slash notation of the number of 1s in the mask can also be used to identify the network. Default masks align with octet boundaries, so all values are either 255 or 0.
> ![[SlashNotation.png]]
> 
> An 8-bit mask is `255.0.0.0` and a 16-bit mask is `255.255.0.0`.
> 
> Longer network portions (e.g. `255.255.255.0`) will allow more network IDs but with fewer available host addresses per network. Short netmasks (e.g. `255.0.0.0`) allows for millions of hosts per network but only 126 possible network addresses. This 126 limit is enforced in the Class A addresses/subnet.

## Subnet Masks

*Subnet addressing* uses network, subnet, and host IDs. Logical subnets are created by allocating bits from the host portion as a subnetwork address instead. The subnet ID lies within an octet boundary, leaving only 4 bits for host IDs. Hosts in the same network use a subnet mask of `255.255.255.240`.

![[SubnetAddressing.png]]

On each interface, only one mask is applied to the IP address. The subnet mask is only used within the network (or a longer subnet mask to differentiate subnets), and external networks will use the network mask.

## Host Address Ranges

8 bits allow for 256 possible values, but the first address (network address) and the last address (broadcast address) are not assignable. Using some of the 8 host bits for subnet IDs creates more networks but with fewer host addresses in each; each bit added to the mask approximately halves the available number of host addresses.

The purpose of subnetting is to create layer 3 broadcast domain segments with fewer hosts by fitting the scheme to the requirements on number of subnetworks and hosts per subnet.

> [!example]
> Host address range for a /24 network:
> ![[HostRange24.png]]
> 
> Host address range for a /28 network:
> ![[HostRange28.png]]

***
