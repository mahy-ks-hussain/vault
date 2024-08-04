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
