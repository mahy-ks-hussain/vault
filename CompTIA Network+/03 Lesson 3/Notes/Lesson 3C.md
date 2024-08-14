# Ethernet Switching Features

## Ethernet Switch Types

Most switches are Cisco's Catalyst/Nexus platforms, HP Enterprise, Huawei, Juniper, Arista, Linksys, D-Link, NETGEAR, and NEC.

Switches are categorized by:

- *Unmanaged vs managed* - most likely to be unmanaged (standalone without any configuration) or built into a router/modem for SOHO networks; in corporate networks, managed switches are configurable
- *Stackable* - connected with others and work as a group to be a single unit
- *Modular vs fixed* - fixed switches have a set number of ports, and module switches have slot for plug-in cards for additional and various types of ports
- *Desktop vs rack-mounted* - simple unmanaged switches are often freestanding units that can be placed on a desktop; larger switched are designed to be fitted into standard network equipment racks

![[StackedSwitches.png]]

## Switch Interface Configuration

Settings for each port on a managed switch can be configured once connected to the switch.

The three main Cisco modes are:

- *User EXEC mode* - read-only mode where commands can be used to report configuration/system status/run basic troubleshooting tools
- *Privileged EXEC mode/enable mode* - user can reboot or shut down the appliance, backup/restore system configuration
- *Global configuration mode* - write configuration updates

CLI commands (which support tab completion and wildcards with `?`) include:

- `show config` - can show if there's a difference between `startup-config` and `running-config`
- `show interface` - lists all interfaces on the switch, identified by type/slot/port number, line status (connected with a good cable, or purposefully disabled), and protocol status (if Ethernet link established, will also show config details and traffic statistics)

> [!info]
> Stackable switches precede interface identifiers with a module ID (numbering can start from 0 or 1 and varies by manufacturer).
> Ex: GigabitEthernet 3/0/2 is the second port on the first slot in the third module in a stack.

Switches generally support a range of Ethernet standards so that older and newer adapters can be connected in the same network. Most of the time, ports are set to autonegotiate *speed* (10/100/1000) and *duplex* (half or full), but static configurations can be applied manually.

## Auto MDI/MDI-X

In 100BASE-T, end systems use media dependent interfaces (MDIs) to transmit on pins 1 and 2 and receive on pins 3 and 6 (uplink port). For intermediate systems, MDI-X is used (receive on 1 and 2, transmit on 3 and 6). The cable between the host and switch ports should be straight through (either T568A/B on both ends).

Dedicated uplink ports/crossover cables (T568A on one end and T568B on the other) would used to be used to connect switches to each other. Currently, most switch interfaces use *auto-MDI/MDI-X* by default to sense the configuration of the connected device/cabling to ensure proper uplinks, even if a crossover cable is mistakenly connected.

> [!info]
> In GbE and faster, all four pairs carry bidirectional signals, but the interfaces still use MDI to MDI-X links, so all GbE interfaces must support auto-MDI/MDI-X

## MAC Address Table & Port Security

Switches use MAC Address Tables to map source address to ports when a frame is received, stored in content addressable memory (CAM), which is specialized for searching (instead of RAM). Entries remain in the table for a period of time before being flushed to ensure problems don't happen when network cards/addresses are changed. If an address can't be found in the table, the switch acts like a hub and transmits the frame to all ports except the source (flooding).

The table can be queried using `show mac address-table`.

*Port security* prevents an attached device from communicating on the network unless it has a matching MAC address (or other protection profile) using two elements:
- Specifying a static MAC, or allowing the port to learn and accept a set number of sticky addresses.
- Specifying an enforcement action when a violation is detected, such as alerting or shutting down the port.

## Port Aggregation

→ combines 2+ separate cabled links into a single logical channel. On the host, this can be referred to as NIC teaming, or term bonding. It is often implemented by *Link Aggregation Control Protocol (LACP)* to autonegotiate bonded links between switches and end systems, detect configuration errors, and recover from failure using one of the physical links.

## Port Mirroring

Switched forward unicast traffic only to the specified port on the destination to prevent sniffing by other systems on the same switch. When needed for a legitimate reason, *port mirroring* copies all packets sent to one or more source ports to a mirror/destination port (called switched port analyzer (SPAN) on Cisco switches). The mirror port can be used by a packet sniffer/network analyzer/intrusion detection system (IDS) sensor. Ingress and/or egress traffic and be captured. To avoid overloading the system, packets can be optionally filtered on criteria like protocol ID or TCP/UDP port numbers.

> [!info]
> Port mirroring is resource intensive and can cause the hardware to become overloaded and crash. Solutions should be tested under typical loads before deploying to production.

## Jumbo Frames & Flow Control

- *Jumbo Frames* - supports data payloads of up to ~9K bytes, such as for 10 Gbps, compared to the standard 1500 byte MTU. This lowers the number of frames that need to sent and in turn the amount of processing done by switches/routers and the bandwidth requirement (fewer frame headers). However, all hosts and appliances must be able and configured to support them, including the same MTU, which can be complex to calculate if additional headers are used.
	- The `show interface` command will show the MTU value.
- *Flow Control* - IEEE 802.3x mechanism that allows a server to tell a switch to temporarily pause traffic to avoid buffer issues and frame dropping, via PAUSE frames. It does not distinguish between traffic types which can interfere with voice/video and critical traffic. Class of Service (CoS) and Quality of Service (QoS) mechanisms ensure reliability for time-sensitive applications by marking and policing traffic. The newer priority flow control (PFC) mechanism IEEE802.1Qbb allows PAUSE frames to apply to specific traffic classes.

## Power Over Ethernet

→ supplies electrical power from a switch port using standard data cables to a powered device, also referred to as endspan/endpoint power sourcing equipment (PSE). Standards governing PoE include:

- *802.3af* - PDs can draw up to ~13W (counting voltage drop on the max of 100m) on the links, supplied as 350mA@48V and limited up to 15.4 W
- *802.3at (PoE+)* - PDs can draw up to ~25W with a max current of 600 mA
- *802.3bt (Ultra PoE)* - up to 51W (Type 3) or 73W (Type 4) of power

Power injectors/midspans can be used if an existing switch doesn't support PoE.

The switch will use a detection phase to check if a connected device is PoE-enabled and only enables the needed voltage level, in order to not damaged non-PoE devices. PoE is more efficient than using wall-sock AC adapters and allows management software to control devices (i.e. sleep states and power capping).

***
