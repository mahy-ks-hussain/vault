# IP Network & Subnet Configuration

## Virtual LANs & Subnets

By default every port on a switch is in the same local segment/broadcast domain; therefore, any host within a broadcast domain can contact another host using the IP subnet and by hardware/MAC addressing.

To reduce excessive traffic/effect on performance from too many hosts, *virtual LANs (VLANs)* can be used in layer 2. On a managed switch, each interface can be assigned a VLAN ID (with its own broadcast domain); this allows hosts on the same cabling and attached to the same switches appear to be in differed LAN segments.

In layer 3, subnetting involves logically dividing an IP network into smaller subnets with each having a unique address. This allows:

- Supporting multiple sites with WAN links between
- Dividing a network into distinct zones for security/admin control
- Separating networks that use different physical/data link methods (e.g. Token Ring and Ethernet)

![[SubnetDesign.png]]

## Classful Addressing

Prior to netmasking, *classful addressing* allocates network IDs based on the first octet of the IP address. There are established IP address ranges that are special purpose (i.e. not for ordinary hosts or Internet addressing). 

![[ClassfulNetworks.png]]

Classless addressing often uses the same names for netmasks:

- Class A: `255.0.0.0 (/8)`
- Class B: `255.255.0.0 (/16)`
- Class C: `255.255.255.0 (/24)` 

## Public Vs Private Addressing

*Public IPs* can establish a connection to other public IP networks via the Internet. Addresses are allocated by IANA, regional registries, then ISPs.

LAN communication typically uses *Private IPs*, defined from the RFC 1918 pool of non-routable Internet addresses:

- `10.0.0.0` to `10.255.255.255` (Class A)
- `172.16.0.0` to `172.31.255.255` (Class B)
- `192.168.0.0` to `192.168.255.255` (Class C)

Private addresses can be used without registries or ISPs, and can be used with public addresses.

- Routers can be configured with one or more public IPs and translates them to private using Network Address Translation (NAT).
- Proxy servers can be configured with a public IP to complete requests for hosts with a private IP.

### Automatic Private IP Addressing (APIPA)

If a client cannot get an IP address (static or with DHCP (Dynamic Host Configuration Protocol)), *APIPA* (specific to Windows) assigns an address from `169.254.1.1.` to `169.254.254.254` at random; these are address ranges are used for private addressing, with the first and last subnets remaining unused. This type of link local addressing (RFC 3927) can be used on other operating systems via different implementations (Bonjour for macOS, Avahi for Linux).

## Other Reserved Address Ranges

- Class D: `224.0.0.0` - `239.255.255.255`, used for multicasting
- Class E: `240.0.0.0` - `255.255.255.255`, experimental use and testing

### Loopback Addresses

The range of `127.0.0.0` to `127.255.255.255` within Class A are used as *loopback addresses* to check that TCP/IP is correctly set up on the local host. It does not need need a physical interface, and packets sent are processed by the host's TCP/IP stack and not the network adapter.

The default is typically `127.0.0.1` and hosts/routers can have more than one. The loopback can be any address in the range but must be unique on the network. A host will process packets addressed to loopbacks regardless of which interface it was received on.

### Other

- `0.0.0.0/8` - used when a specific address is unknown, typically as a source for a client seeking a DHCP lease
- `255.255.255.255` - broadcasting to local network when local network address is unknown
- `100.64.0.0/10`, `192.0.0.0/24`, `192.88.99.0/24`, `198.18.0.0/15` - used for special purposes
- `192.0.2.0/24`, `198.51.100.0/24`, `203.0.113.0/24` - used in documentation and examples

## IPv4 Address Scheme Design

The factors that must be considered are:

- Number of IP networks/subnetworks
- Number of hosts per subnet
- Network ID must be in a valid public/private range
- IDs cannot be all 1s in binary (reserved for broadcasts)
- IDs cannot be all 0s in binary (reserved for this network)
- Each ID must be unique on network/subnet
- Each ID must be unique on the Internet, if using public, or unique internally (if using private)

Each power of 2 is double the previous one.

- 2 → 4
- 3 → 8
- 4 → 16
- 5 → 32
- 6 → 64
- 7 → 128
- 8 → 256

Decimal values for the numbers of bits set 1 in an octet within a mask:

- 1 → 128
- 2 → 192
- 3 → 224
- 4 → 240
- 5 → 248
- 6 → 252
- 7 → 254
- 8 → 255

***
