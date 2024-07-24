# Network Interfaces

## Network Interface Cards

*Network Interface Cards/Controllers (NICs)* are transceiver components responsible for physically connecting a node to the transmission medium. Most Ethernet adapters used with copper cabling are 10/100/1000 operating so they support GbE, Fast Ethernet, and 10BASE-T. Different, more expensive adapters are used for fiber links and 10 or 40 GbE. A single NIC can have multiple ports for connecting different networks or aggregating separate links into a single higher bandwidth channel.

Each Ethernet port has a unique *Media Access Control (MAC) address*, also referred to as Ethernet address (EA), local/physical address, or *extended unique identifier (EUI, by IEEE)*

## Ethernet Frame Format

Payloads from higher layer protocols in a PDU (protocol data unit) are organized into *frames* and *Ethernet headers*.

![[EthernetPacket.png]]

### Preamble & Start Frame Delimiter

→ used for clock synchronization and early collision detection in CSMA/CD protocols. The preamble is 7-byte of binary data and 1 byte with the pattern `10101011` for the SFD, which marks the end of the preamble. These are not technically part of the frame, but are part of the packet

### Error Checking

The *Cyclic Redundancy Check (CRC) or Frame Check Sequence (FCS)* is a 4-byte checksum calculated based on frame content. The receiver performs the same calculation and accepts the frame if the result matches the checksum. There is no mechanism for resending a damaged frame, nor is CRC/FCS completely accurate, so error checking must be also done in higher layers.

## Media Access Control Address Format

MAC/EUI addresses are 6-byte identifiers, with number formats differing by system architecture.

> [!info]
> MAC/EUI addresses are often represented as 6 groups of 2 hex digits, unseparated or separated by hyphens or colons, or 3 groups of 4 hex digits separated by periods.
> 
> EUI-64 is 8-byte and can be used with IPv6. 6-byte MAC addresses can be converted to EUI-64 addresses.

### Burned-in Addresses

IEEE assigns every manufacturer a numerical range, and a unique number from that range is hard coded into every interface produced (*burned-in/universal address*). The first 3 bytes are the *Organizationally Unique Identifier (OUI)* that identifies the manufacturer, and the last six digits are a serial number.

An organization can use locally administered addresses instead of those from manufacturers' for differentiating devices based on network location but requires significant administrative overhead. Locally administered addresses change the U/L (universal/local) bit from 0 to 1, and the rest of the address is configured via the NIC's driver or via network management software; the network administrator is responsible for configuring all interfaces with unique MACs.

### Broadcast Address

A MAC address's I/G (individual/group) bit determines to whom a frame is addressed to, with the latter used for broadcast/multicast. All nodes in the same broadcast domain should be processing the broadcast MAC address of `FF:FF:FF:FF:FF:FF`.

### Frame Length & Maximum Transmission Unit

A standard Ethernet frame has a maximum length of 1518 bytes excluding the preamble, and consists of an 18-byte header:

- 6-byte destination and source MAC address fields
- 4-byte error checking field
- 2-byte EtherType field

Maximum payload size (*maximum transmission unit (MTU)*) is 1500 bytes. In order to be CSMA/CD compliant, the minimum length of a frame is 64 bytes, meaning the payload must be at least 46 bytes; padding of redundant data is added if it is shorter.

1/10 GbE devices can support frames with higher MTUs, but this is not standardized and can result in compatibility issues between vendors.

> [!info]
> The 2-byte EtherType field may also be defined as the Length field, from when one of the various frame formats during Ethernet development.
> 
> For compatibility, EtherTypes are values of 1536+, and anything less is interpreted as the payload length.

### Packet Sniffers & Taps

Protocol analyzers allow inspection of receiving or passing traffic on a network link. Analyzers use *packet sniffers* to capture frames on a network medium.

Software-based sniffers on a host inspect frames received by a network adapter using a special driver, which allows frames to be read from the network stack and saved to a file on disk, and allow data filtering. The main options for connecting a sniffer to the relevant point in the network are:

- *SPAN (switched port analyzer)/mirror port* - sensor is attached to a specially configured port that receives copies of frames addressed to the other ports (nominated access ports); not fully reliable since frames with errors will not be mirrored or frames will be dropped when under heavy load.
- *Passive test access point (TAP)* - box with incoming and outgoing ports for network cabling, and an inductor/optical splitter that physically copies the signal from the cabling to a monitor port. No logical decisions are made so any corrupted frames will be received by the monitor port and is unaffected by load.
- *Active (TAP)* - powered device with signal regeneration. Gigabit signaling over copper is too complex for passive TAP, and some fiber types might be too affected by optical splitting. The active function can become a point of failure if there's a power loss.

TAPs will typically output two streams to monitor a full-duplex link, a channel each for upstream/downstream. Aggregate TAPs rebuild streams into a single channel but can drop frames during heavy load.

## Tcpdump

→ CLI utility[^1] on Linux that uses the `libpcap` library.

In the command `tcpdump -i eth0`, `eth0` is the interface to listen on (can be all interfaces of a multi-homed host). Capture packets are displayed until the command is manually halted.

The `-w` and `-r` options write output to a file and read a capture file, respectively. The `-v`, `-vv`, and `-vvv` increase verbosity for each frame, and `-e` shows the Ethernet header.

tcpdump can also do filtering:

- Type -  `host` or `net` or `port` or `portrange`
- Direction - `src`, or `dst` parameters (`host`, `network`, `port`)
- Protocol - named protocol such as `arp` or `icmp` or `ip` or `ip6` or `tcp` or `udp`, etc
- Expressions can use the boolean operators `and (&&)`, `or (||)`, and `not (!)`
- Paratheses can be used to group expressions; complex expressions should be enclosed by quotes

> [!example]
> To filter frames from the source IP 10.1.0.100 and destination ports 53 or 80:
> `tcpdump -i eth0 "src host 10.1.0.100 and (dst port 53 or dst port 80)"`

> [!info]
> ngrep[^2] is another packet capture and analysis tool that supports regex, and netcat[^3] can copy network traffic from one host to another for analysis.

## Wireshark

→ open source GUI[^4] or CLI[^5] for most operating systems. Once interfaces to listen on are selected, panes are displayed with the list of frames, fields of the currently selected frame, and the frame's raw data in hex and ASCII.

![[Wireshark.png]]

***

[^1]: [Home | TCPDUMP & LIBPCAP](https://www.tcpdump.org/)
[^2]: [GitHub - jpr5/ngrep](https://github.com/jpr5/ngrep)
[^3]: [Ncat - Netcat for the 21st Century](https://nmap.org/ncat/)
[^4]: [Wireshark · Go Deep](https://www.wireshark.org/)
[^5]: [D.2. tshark: Terminal-based Wireshark](https://www.wireshark.org/docs/wsug_html_chunked/AppToolstshark.html)
