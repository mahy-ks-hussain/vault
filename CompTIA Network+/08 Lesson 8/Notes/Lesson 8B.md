# Tiered Switching Architecture

## Three-Tiered Network Hierarchy

Many corporate offices follow Cisco's design principles for a three-tiered hierarchy: access, distribution, and core.

![[ThreeTieredNetwork.png]]

### Access/Edge Layer

The *access/edge layer* allows end-user devices to connect to the network. It is implemented for each site using structured cabling/wall port for wired access and APs for wireless access, but both are connected to workgroup switches. Switches in this layer are also referred to as LAN/data switches, to which devices are connected to in a star topology. There are no direct links between access switches.

Switches at this layer are layer 2 switches with 1 Gbps access/10 Gbps uplink ports, and use generic processors/firmware to process packets.

### Distribution/Aggregation Layer

The *distribution/aggregation layer* provides fault-tolerant switches between different access blocks, either at the core or other distribution blocks. Each access switch has full or partial mesh links to each router/layer 3 switch in the distribution layer block. This layer is where traffic policies can be implemented (e.g. routing boundaries, filtering, quality of service).

Switches at this layer are layer 3 switches with 10 Gbps access/40 Gbps uplink (or even 40/100). Layer 3 switches use "route once, switch many" meaning that once a route is discovered it is cached with the destination MAC; subsequent communications are switched without using the router lookup. Layer 3 switches have *application-specific integrated circuits (ASICs)* which make them much faster but less flexible than generic routers, as they typically cannot do WAN routing and work with interior routing protocols only. Layer 3 switches support cabled Ethernet only.

### Core Layer

The *core layer* provides a high-availability network backbone. The core should not have clients or servers connected to it; its sole purpose is to provide redundant traffic paths. Routers/layer 3 switches in the core layer create a full mesh topology with distribution layer switches.

If using a two-tier or collapsed core model, the core must be a full mesh, which is impractical if there are a lot of core switches.

## Spanning Tree Protocol

The *spanning tree protocol (STP)* is used to organize bridges/switches into a hierarchy. The switch with the lowest ID (priority value and MAC) is the root at the top of the hierarchy. Each switch determines the shortest path to the root by communicating with other switches, using bridge protocol data unit (BPDU) multicast frames. A root port forwards up to the root and can have intermediary switches; designated ports forward traffic down through the network with the least cost. Blocking/non-designated ports are those that can cause loops. Bridges exchange Topology Change Notification if devices are added/removed so that port statuses are updated.

![[SpanningTree.png]]

## Spanning Tree Protocol Configuration

Switches that support STP use it by default. Admins should set the priority value to set one of the switches as root more likely. The root will usually be part of a high-bandwidth backbone/core switch group (there will be performance issues if a low-bandwidth segment switch is root).

| **State**  | **Forwards Frames?** | **Learns MACs?** | **Notes**                                                                |
| ---------- | -------------------- | ---------------- | ------------------------------------------------------------------------ |
| Blocking   | No                   | No               | Drops all frames other than BPDUs.                                       |
| Listening  | No                   | No               | Port is listening for BPDUs to detect loops.                             |
| Learning   | No                   | Yes              | The port discovers the topology of the network and builds the MAC table. |
| Forwarding | Yes                  | Yes              | The port works as normal.                                                |
| Disabled   | No                   | No               | The has been disabled by the admin.                                      |
