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

The range of `127.0.0.0` to `127.255.255.255` 
