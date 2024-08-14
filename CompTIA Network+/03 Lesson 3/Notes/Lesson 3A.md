# Networking Devices

## Repeaters & Media Converters

*Repeaters* at OSI Level 1 boost the signal along a cable run to mitigate attenuation due to distance; is transparent in network (same as one length of cable); always powered, single point of failure; can be both for copper and fiber (optical-electrical-optical)

*Media Converters* at OSI Level 1 change media types between cables of the same type and can be standalone or rack-mounted appliances
	- Single mode/Multimode Fiber←→ Twisted Pair - converts SMF's/MMF's light signal between copper Ethernet's electrical signal
	- SMF ←→ MMF - passive/unpowered devices to convert between fiber types

## Hubs

*Hubs* were used so that each end node is wired to a central intermediate system. They are not widely used as standalone appliances anymore.

Hubs act as multiport repeaters (physical layer, since electrically it is still considered one cable length) so that every port receives transmissions from other ports. Therefore, every hub port is in the same media access area and collision domain. All node interfaces are half-duplex with CSMA/CD and media bandwidth is shared.

End systems are referred to as *medium dependent interfaces (MDI)*. Hub interfaces are referred to as *MDI crossover (MDI-X)* because Tx wires on the host connect to Rx wires on the hub.

Hubs are not configurable; they only need to be connected to power and then connected to hosts.

![[HubComms.png]]

## Bridges

→ operates at OSI Layer 2 to connect separate physical network segments; this allows segments to be part of the same logical network while having separate collision domains, which improves network efficiency.

![[BridgeDomains.png]]

Each hub is a shared access media area. The nodes on the hubs share the available bandwidth for each domain since only one node in an area can communicate at a time. The bridge keeps these segments separate, so the domains are not slowed down by each other. The bridge allows domains to communicate using traffic forwarding, creating a single logical network (*Layer 2 Broadcast domain*, where all nodes receive the same broadcast). The bridge creates a MAC address table in memory to keep track of ports. This table is initially empty and then populated when segments are connected, and entries are regularly refreshed/flushed to keep the information up to date. If an address doesn't exist or the frame is broadcast/multicast, then the frame will flooded to all segments except the source (like a hub).

![[CollisionDomains.png]]

## Layer 2 Switches

Switches can replace hubs and bridges, which is needed for GbE. Switches are more granular and support more ports than bridges; each switch has its own collision domain, establishing point-to-point linkage between two nodes (*microsegmentation*). However, collisions can occur in half-duplex mode only if a legacy network card or hub is attached; this collision will only affect that microsegment and not the entire network. Traffic on all switch ports is in the same broadcast domain unless using VLANs.

![[SwitchOperations.png]]

***
