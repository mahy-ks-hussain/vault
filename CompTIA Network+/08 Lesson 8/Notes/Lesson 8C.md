# Virtual LANs

## Virtual LAN IDs & Membership

Managed switches can use virtual LANs (VLANs) at the data link layer to isolate ports to separate broadcast domains. If a VLAN contains multiple IPs/subnets, nodes would receive broadcast traffic for all subnets, resulting in a complex configuration; the network should be a designed with a 1:1 mapping between VLANs and subnets.

VLANs can reduce broadcast traffic when a network has expanded beyond a certain number of hosts or users and can be more secure. VLANs can also separate traffic types and Quality of Service (QoS), such as having VoIP handsets on a higher-priority voice VLAN separate from other nodes.

The VLAN with ID 1 is the default VLAN, and unless configured otherwise, all ports on a switch default to being in VLAN 1. To assign a node to a (static) VLAN, a VLAN ID is added to the port interface configuration ranging from 1-4096. Each VLAN typically has its own subnet and IP range. Communications between VLANs must go through an IP router/layer 3 switch. Nodes/hosts can be assigned to dynamic VLANs based on the host's MAC or authentication credentials.

## Trunking & IEEE 802.1Q

Large networks need multiple switches connected by *trunks* (backbone links for VLANs), where a port is designated as trunk on each switch.

![[VLANTrunk.png]]

The VLAN ID (VID) of each frame must be preserved when transported across trunks. VIDs are typically defined by *IEEE 802.1Q*, where per-VLAN traffic is identified by a tag between the Source Address and EtherType fields. This tag contains the VID and QoS priority, and the EtherType value is set to 802.1Q.

![[VLANTaggedFrame.png]]

## Tagged & Untagged Ports

Ports that stay in only a single VLAN can remain untagged (access/host port) use *port tagging* logic:

- If a frame is addressed to a port in the same VLAN on the same switch, no tag needs to be added
- If a frame needs to be transported over a trunk, the switch adds the 802.1Q tag to identify the VLAN then forwards the frame over the trunk port
- If a frame received by a switch on its access port is 802.1Q tagged, the tag is stripped before forwarding it

A tagged port is the one operating as a trunk (transporting traffic addressed to multiple VLANs using 802.1Q). Trunks can connect switches or connect switches to routers. A host attached to a port that needs to use multiple VLANs would need to be attached a trunk port instead. A virtualization host with multiple guest operating systems should be considered, where the virtual servers can be configured to use different VLANs.

## Voice VLANs

VoIP (Voice over IP) sends traffic as data packets instead of circuit transmission lines; therefore, bandwidth and latency requirements must be prioritized over other data packet types. This can be accomplished with a dedicated VLAN for voice traffic.

To accommodate the lack of dedicated wall ports for handsets, in networks that were designed just for computers and limited physical network access ports, VoIP endpoints use an embedded switch with two external ports. The handset is connect via uplink port to the wall port and then by structured cabling to an access switch. The computer is then connected to the handset by the other port. The handset forwards data traffic from the computer to the access switch as untagged frames, and sends voice traffic over the same physical link using 802.1Q tagged frames.

Typically a port must be a trunk port to process tagged frames (complex), so switches support *voice/auxiliary VLAN* to distinguish computer and VoIP traffic without needing a trunk configured.

> [!example]
> The interface configuration assigns traffic from the PC to VLAN 100 and voice traffic to VLAN 101:
> `interface GigabitEthernet0/0`
> `switchport mode access`
> `switchport access vlan 100`
> `switchport voice vlan 101`
> ![[VLANVoIP.png]]
> The switch accepts only tagged frames with the configured voice VID. The VID and other parameters can be sent to the handset using special protocols such as Cisco Discovery Protocol (CDP) to avoid manual configuration.
