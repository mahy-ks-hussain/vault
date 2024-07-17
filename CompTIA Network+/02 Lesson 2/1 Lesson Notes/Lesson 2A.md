# Ethernet Standards

Ethernet is the most prevalent wired LAN product due to easy installation and upgrades, and is used by both large and small networks for all levels of services.

## Network Data Transmission

Data transfer works by varying (i.e. *modulating*) the properties (e.g. amplitude, frequency, phase) of a transmission medium (e.g. electric current, infrared light, radio waves) in order to encode a signal.

> [!example]
> One common example of modulation is transitioning between low and high voltage states in an electrical circuit. These voltage pulses can encode symbols which can then be mapped to digital bits (ones and zeroes).

Every media type supports a specific frequency (i.e. *media bandwidth*) range. Higher frequencies allow more data transfers per second.

> [!warning]
> Bandwidth refers to a frequency range measured in **Hertz** (Hz, or cycles per second), but the term is widely used in networking to mean the amount of data that can be transferred in bits per second (bps). Encoding allows a 100 MHz signal to transfer more than 100 Mbps.

### Copper Cable

→ transmits electrical signals

- Creates a low voltage circuit between the interfaces on two connected nodes
- High attenuation causes signal strength decreases over long lengths
- Two types: twisted pair and coaxial (coax)
	- Twisted pair cables are rated to Cat standards.

### Fiber Optic Cable

→ transmits infrared light

- Resistant to noise
- Less attenuation than copper allows higher bandwidths and longer lengths
- Two types: Single Mode (SMF) and MultiMode (MMF)
	- MMF is categorized by Optical mode designations (OM1, OM2, OM3, OM4)

## Ethernet Standards

**IEEE 802.3** Ethernet standards[^1] describe:
- Media types
- Access methods
- Data rates
- Distance limitations for OSI Layers 1 and 2
- Uses xBASE-y designation:
	- Bit rate in megabits or gigabits per second (Mbps or Gbps)
	- Signal mode (baseband or broadband)
		- Most Ethernet uses baseband
	- Media type designator

> [!example]
> 10BASE-T refers to an implementation with:
> - 10 Mbps
> - Baseband signal
> - Twisted pair copper cabling

## Media Access Control and Collision Domains

*Media Access Control (MAC)* determines how and when nodes can communicate on shared media and how problems are resolved.

Ethernet uses contention-based MAC. All connected nodes are in the same *collision domain*, so if two nodes transmit simultaneously, the signals will collide (signals on both the transmit and receive lines of an interface) and neither will reach their destinations. More nodes leads to more collisions and reduces the effective data rate. When a collision is detected, a jam signal is broadcasted. Each node waits for a period of time (backoff) before retrying.

*Carrier Sense Multiple Access with Collision Detections (CSMA/CD)*:
	- CSMA: detects activity on network media and reacts accordingly
	- CD: recognizes signal collision by detecting electrical fluctuations
		- Only half duplex transmission: can only transmit or receive at a time
	- CA (collision avoidance): some systems will wait for the network to be free by announcing the intent to transmit before actually transmitting.

![[CSMACD.png]]

> [!example]
> In 10BASE-T, every node is connected via cable to an Ethernet hub, which repeats incoming signals. This means every connected node is in the same collision domain.

## 100BASE-TX Fast Ethernet Standard

→ same CSMA/CD as 10BASE-T but higher frequency and better encoding methods.

- *Fast Ethernet* - Cat 5 or better, twisted pair copper cable w/ max. length of 100m
	- Mostly use switches instead of hubs due to better scalability for CSMA/CD
		- Hubs only work in physical layer
		- Switches use Layer 2 frame info to create a temporary circuit between 2 nodes.
			- Every switch port is its own collision domain
				- Allows for full-duplex transmission (send and receive at the same time) at full 100 Mbps bandwidth
	- For hosts that only 10 Mbps interfaces, there is an auto-negotiation protocol to allow a host to choose the highest supported connection type
		- Instead of transmitting electrical pulses when data isn't being transmitted in order to show availability (*Normal Link Pulse*), a 16-bit data packet is advertised instead (*Fast Link Pulse*)
		- If a node doesn't have auto-negotiation, a different node that has it can send to it Normal Link Pulses
	- Would not be deployed on new networks but needs to be maintained in legacy networks

## Gigabit Ethernet Standards

→ specified as 1000BASE-T over Cat5e or better, only switches, max distance of 100m between a node and switch or two switch ports

![[GigSpecs.png]]

- Used for new network installations (connecting clients to local network)
	- Fiber optic is better for future upgrades
	- Copper is cheaper and supported by more host network cards
- Can use full 100m distance at Cat 6A or better cables, which have shielding to prevent signal degradation at higher frequencies
	- With Cat 6 or lower, the distance is only up to 55m
- 10/40 GbE is not deployed often due to the high cost of compatible network adapters and switch transceiver modules
	- Used primarily where high bandwidth transfer rates are needed (e.g. TV and film)



***

 [^1 ]: [IEEE 802.3 ETHERNET](https://www.ieee802.org/3/)
