# IP Network & Subnet Configuration

## Virtual LANs & Subnets

By default every port on a switch is in the same local segment/broadcast domain; therefore, any host within a broadcast domain can contact another host using the IP subnet and by hardware/MAC addressing.

To reduce excessive traffic/effect on performance from too many hosts, *virtual LANs (VLANs)* can be used in layer 2. On a managed switch, each interface can be assigned a VLAN ID (with its own broadcast domain); this allows hosts on the same cabling and attached to the same switches appear to be in differed LAN segments.
