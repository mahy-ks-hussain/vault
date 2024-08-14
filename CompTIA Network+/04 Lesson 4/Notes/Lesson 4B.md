# Common Cable Connectivity Issues

## Specifications & Limitations

### Speed Vs Throughput

At the physical layer, signals are transmitted using symbols (e.g. high/low voltage pulse, electromagnetic wave peak/valley); the number of symbols transmitted per second is the baud rate, in hertz (or MHz or GHz).

At the data link layer, the nominal bit rate/bandwidth of the link is the amount of info that can be transmitted in bits per second (bps). Encoding methods can represent more than one bit per symbol for better efficiency and less noise and errors; the bit rate will be higher than the baud rate. In Ethernet, the *speed* is the expected performance (10 Mbps, 100 Mbps, 1 Gbps, etc.).

In practice, the nominal bit rate is typically not achieved; *throughput* is an average data transfer rate over period of time excluding encoding schemes, errors, and other losses at the physical and data link layers; can also be adversely affected by distance and noise/interference. Throughput is typically measured at the network or transport layer, and can be measured in packets/second; at the application layer, the average data transfer rate is referred to as goodput since it accounts for packet loss.

Speed is also referred to as latency or delay and is measured in a unit of time (e.g. ms), and can be affected from many layers, but is not too critical in local Ethernet. Speed can also be used to describe the quality of a link regarding throughput.

### Distance Limitations, Attenuation, and Noise

Each media type can support a given bit rate only over a defined distance, which is limited by *attenuation* (loss of signal strength in dB, origin strength-to-destination strength) and by *noise* (anything transmitted close to the channel that is not the intended signal; difficulty distinguishing the actual signal causes errors and forces retransmissions; measured as signal-to-noise-ratio (SNR)).

## Cable Issues

Office workstations typically include the physical components:

- Network transceiver in the host/end system
- Patch cable between host and wall port
- Structured cable between wall port and patch panel (permanent link)
- Patch cable between patch panel port and switch port
- Network transceiver in switch port (intermediate system)

The entire cable path (patch cords and permanent link) is referred to as a channel link.

In the event of a link failure, check that patch cord are properly terminated and connected to network ports; substitute a cord if needed. A loopback tool can be used to test transceivers for bad ports, or by connecting to a different system/swap ports; however, this can impact the rest of the network and may be affected by port security. If cords and ports are working, other tools are needed to test structured cabling, or new permanent links may be needed.

## Loopback Plugs, Status Indicators, and Interface Configuration

*Loopback adapters/plugs* are specially wired RJ-45 plugs with 6 inches of cable stub and a pinout of 1 Tx to 3 Rx / 2 Tx to 6 Rx, meaning the packet sent by a NIC is received by itself; these are used to test for bad ports and NICs.

*LED status indicators* should be checked at the NIC and the switch/router port; these indicators will vary by vendor and product (and can be one or two LEDs), but are generally:
	- Solid green - connected with no traffic
	- Flickering green - operating normally with traffic, with blink rate indicating speed
	- Off - connection not working or port disabled
	- Solid amber - faulted, blocked by spanning tree algorithm (to prevent loops in a switched network)

Check switch port and NIC settings; autonegotiate is usually sufficient and prevents mismatch between manually configured interfaces. Speed mismatches will cause the link to fail, and duplex mismatches will slow the link (high packet loss and late collisions).

## Cable Testers

The correct cable types should be used given the specific application, and shielded/screened cable should be used where needed; otherwise there can be a lower speed/numerous checksum errors and link resets. In terms of safety, the cable jacket type must be rated for the installation location (e.g. plenum-rated and riser-rated cable).

For inaccessible cables, tools can be used to diagnose intermittent connectivity/poor performance. It is best to verify wiring/termination immediately after all connections are made while cable runs are still accessible. *Cable testers* report physical and electrical info of the cable, including conditions/crosstalk/attenuation/noise/resistance. Certifier tools can be used to test and certify cable installations for a performance category. Cable testers can also use a *time domain reflectometer (TDR)* to detect open/short circuits, kinks/sharp bends, and other cable issues, via a short signal pulse of a known amplitude/duration and checking the delay in the resulting reflections and problem locations. TDRs can calculate distance faults within a meter.

## Wire Map Testers & Tone Generators

*Multimeters* can be used to test the continuity of copper wire, any shorts present, and terminator integrity (the resistance between two ends of a cable should not be infinity). Multimeters for networks can also function as *wire map testers*; the base unit is connected to one end of a cable and a remote unit to the other. LEDs for each wire conductor light up in sequence if the cable/terminator is working correctly. Wire map testers can detect problems in continuity, shorting, incorrect or mismatched pinout or termination (reversed pairs or crossed pairs/ Tx/Rx reversed). A split pair is where both ends of a single wire in one pair are wired to terminals of a different pair; this can only be detected with a tester that measures crosstalk. *Tone generators* trace cables from one end to another and may be needed when bundled cables aren't labeled properly.

## Attenuation & Interference Issues

Too-long cables can cause *dB/insertion loss* resulting in high error rates and retransmissions, which in turn can reduce speed and even break connectivity; it is a ratio of received to original voltage on a logarithmic (nonlinear) scale. Notably:

- ±3 dB is ×2/÷2
- ±6 dB is ×4/÷4
- ±10 dB is ×10/÷10

Maximum insertion loss depends on the link type, and smaller values are better. Cable certifiers typically report the margin (difference between actual loss and maximum value for the given cable standard), meaning higher margin values are better. To reduce insertion loss, use higher grade/shielded cable, decrease the length, or add a repeater or additional switch. Cables should be installed with caution towards *electromagnetic interference (EMI)* from power cables/lights/motors/fans/radio (RF)/other cables (alien crosstalk) during installation.

## Crosstalk Issues

→ phenomenon where one wire causes interference in another due to close proximity; usually due bad wiring/connector/termination. Cables should not have excessive untwisting or kinks. Crosstalk is also measured in dB but a higher value means less noise. Different types of crosstalk include:

- *Near End (NEXT)* - between receive pairs on transmitter end, typically caused by excessive untwisting/faulty bonding of shielded elements
- *Attenuation-to-Crosstalk Ratio, Near End (ACRN)* - difference between insertion loss and NEXT, equivalent to SNR. Higher values mean signal is stronger than noise, and near 0 means high error rates
- *Attenuation-to-Crosstalk Ratio, Far End (ACRF)* - Far End Crosstalk (FEXT) is measured on receive pairs at receive end; is the difference between insertion loss and FEXT, measuring cable performance regardless of cable length
- *Power sum* - calculations (PSNEXT, PSACRN, PSACRF) confirm that a cable is suitable for GbE and 10 GbE since all four pairs are used; measured by energizing three of the four pairs in turn.

> [!info]
> Complete loss of connectivity typically indicates a break or fault installation, while intermittent loss typically means attenuation/crosstalk/noise.

## Cable Application Issues

### Straight Through & Crossover Cables

- *Straight through* cables are terminated with either T568A/B at both ends and is used for uplinks (MDI to MDI-X)
- *Crossover* cables use reversed pinout to connect a host to another host or hub to hub:
	- 1 to 3
	- 2 to 6
	- 3 to 1
	- 4 to 7
	- 5 to 8
	- 6 to 2
	- 8 to 5
	- This is no longer needed since switches have uplink ports, or can autodetect and select between crossover and straight-through.

### Rollover Cable/Console Cable

Console cables (colored pale blue) connect a machine to the command line terminal of a switch/router; it is a standard RJ-45 with different wiring. Legacy console cables used DB-9 for the machine side, and are now replaced with USB connectors. A terminal emulator establishes the connection using the correct settings for the serial link (typically 9600 bps, 8 data bits/1 stop bit, no parity or flow control).

AUX ports on routers are used to connect routers to dial-up modem, and the console port uses a serial or null modem link.

### Power over Ethernet

Cat 3 or better is needed for PoE, and Cat 5e or better for PoE+. Heat must be dissipated well in order limit the effect on data rates, which can be managed by using pure copper cabling with larger conductors (thinner conductors generate more heat through resistance) or shielding.

## Fiber Optic Cable Testing Tools

Microscopic imperfections in the glass fiber and smoothness of the edge of the core can result in some of the light in the core being scattered or absorbed. Signal loss also increases with more cable length similar to copper cabling. Depending on the fiber type and wavelength, EIA/TIA 568 specification allows for a signal loss between 0.5-3.5 dB/km.

Attenuation can be tested using an optical source and power meter (fiber light meter). Breaks can be identified using *optical time domain reflectometers (OTDRs)* which uses light pulses sent down the cable and measures the time taken for reflections to bounce back from a break. Breaks need to be repaired/re-spliced or replaced (which should be then checked with OTDR again).

*Optical spectrum analyzers (OSAs)* are used with WDM to ensure each channel has enough power; can be used to check if existing cable is suitable for reuse with WDM and at which wavelengths to combat spectral attenuation (attenuation at long distances). Mismatches (e.g. size)/misalignment/damaged strands will result in data loss.

### Dirty Optical Cables

Dirt/dust/grease in transmission path will reduce or block the transmission, typically at a connector. Dust caps should be used, and the area should be dust free before disconnection. Connectors should be used specific solvents and not in excess, using the wet to dry method (solvent on cloth and moving the connector from wet drop to a dry part). Splicing can introduce contamination.

### Incorrect Transceivers

Different transceivers use different optical wavelengths and different methods (laser vs LED); the correct fiber type must be used for the cable and patch cord at every end.

***
