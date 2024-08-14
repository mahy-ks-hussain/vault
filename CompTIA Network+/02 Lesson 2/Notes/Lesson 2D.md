# Ethernet Cabling

## Structured Cabling System

ANSI/TIA/EIA 568 (Commercial Building Telecommunications Wiring Standard) identifies:

- *Work Area* - where user equipment is located and connected to the network, typically via wall port
	- ![[WallPort.png]]
- *Horizontal Cabling* - cabling for a single floor running through wall ducts/ceiling spaces, connects work areas to the nearest cross-connect/distribution frame
- *Backbone Cabling* - connects horizontal cabling to the main cross connect or with intermediate cross connects, often are vertical between floors
- *Telecommunications Room* - termination point for horizontal cabling with connection to backbone cabling
	- *Equipment Room* - houses main and/or intermediate cross connects as well as switches/routers/modems
- *Entrance Facilities/Demarc* - equipment rooms marking where external cabling is connected to premise's cabling, required for accessing provider network and inter-building communication; where provider's network terminates and premise's network starts

![[WiringDistribution.png]]

## Cable Management

Copper wiring is terminated with a *punchdown block* that consists of many *insulation-displacement connection (IDC)* terminals. Each IDC has contacts that cut the insulation from a wire to secure it in place, which allows many cables to be terminated in a small space.

IDC formats include:

- *66 Block* - older distribution frame for terminating telephone cabling and pre-Cat 5 data applications
	- Has 50 rows of 4 IDC terminals
		- The provider 25-cable pair is terminated on one side of the block, and on the other side of the block the wiring from the PBX (*private branch exchange* - local office extensions) is terminated. A bridging clip/jumper is installed between the middle two terminals to complete the connection
- *110 Block* - supports 100 MHz/Cat 5 and higher
	- Arranged horizontally for more density and more space for labeling
	- Each column of connectors is color-coded
	- Incoming wire pairs are fed into the wiring block, and a connector block/wafer terminates the wires
	- Outgoing wire pairs are punched into terminals on connector blocks
- *BIX and Krone* - single module formats from separate competitors (BIX in North America, Krone in Europe)
	- Have different angles and different termination blades
- *Patch Panel/Patch Bay* - simplifies *MACs (moves, adds, changes)* by using a distribution block with IDCs on one side and pre-terminated RJ-45 module ports on the other side, allowing connections to reconfigured by changing connections instead of reterminating punchdown blocks
	- Structured cabling (running from work area/forming backbone) is terminated on back of patch panel
	- RJ-45 patch cord connects port to another network port (e.g. switch port in same rack)
		- Simplifies wiring connections, most common when connections need to be changed often

## Wiring Tools & Techniques

- *Pulling cable* - installing fixed cable from bulk spool from telecomm closet to work area
	- Routed through conduits/wall space while avoiding bends and other power cables/electronics that can cause interference
	- Main fixed cable can be up to 90m
	- Stranded-wire patch cords (PC and wall port) and jumpers (cable without connectors on cross-connects) can be up to 5m each and less than 10m in overall length due to attenuation
- Starting at the patch panel, every cable end should be labelled with an ID and then run to the work area (i.e. *drop*, since most often it is from ceiling space)
	- There should be enough slack at both ends (i.e. *service loop*) to accommodate future changes
	- Cut and label the cable with electrician's scissors (i.e. *snips*, designed for cutting copper wire and stripping insulation/jackets) or *cable strippers* with replaceable blades for different cable types
		- Cutting blades should be rounded to preserve wire geometry
		- Stripping tools should have the right diameter to score a jacket without damaging wires
			- Heavy duty cutters are needed for armored cable

## Termination Tools

- *Punchdown tool* - fixes conductors on a cable into an IDC
	- Different IDC formats require different blades
	- Tools typically have replaceable blades
	- Blades are double-sided; one side for pushing wire into terminal while other side cuts excess
- *Block tool* - terminates a group of connectors at once
	- For 110:
		- Four position blocks for 4-pair data cabling
		- Five position blocks for 25-pair telephony cabling
- *Cable crimper* - fixes plug to cable (patch cord)
	- Specific to type of connector and cable
	- Can be modular to support various RJ-type plugs
	- The ends of wire pairs must be untwisted just enough (no more than 1 cm for Cat 6) to placed, in the correct configuration (T568A or T568B), into the connector die
- For shielded/screened cabling, termination must be to shielded IDCs/modular plugs
	- On IDCs, metal clips are placed over exposed foil/braided shield bonds the cable to housing
	- Shielded modular plugs have metal housing and are terminated with specialized crimpers

## Fiber Distribution Panels & Fusion Splicing

- Structured links are installed similarly to copper cabling because reconnecting fiber optic cables risks wear and tear damage (replacing cable runs through conduits is undesirable)
	- Instead, permanent cables are run through conduits to client access wall ports with a fiber distribution panel at the end
		- Fiber patch cables complete links from wall ports to NIC, and patch panels to switch ports
- Connector will reduce overall cable performance (typically reflection loss and 0.5 dB insertion loss, per connector)
	- It can be better to splice two cables to repair damage or extend a cable run
		- Cables can be spliced mechanically with adhesive junction boxes that have reflection index-matching fluid
		- *Fusion splicers* (high-precision instrument) can be make more permanent joins with lower insertion loss (<0.1 dB), using precise alignment and arc welding
		- Splicing can attach pigtails (segments of cable with factory-fitted connector at one end only) or to terminate to a connector (splicing a factory-fitted SC/LC connector to incoming cable)
			- Spliced pigtails must have a special cover and splice tray
			- Field terminated splices do not need a tray and protective covering is part of the connector

## Transceivers

→ convert data to/from media signaling type, can be plugged/hot-swapped into switches/routers, used when a network has different types of cabling, can be used for different fiber optic types and copper wiring

- Transceivers were originally based on bulky GBIC (Gigabit Interface Converter) with SC ports for Gigabit Ethernet and are now mostly replaced by mini-GBIC/*Small Form Factor Pluggable (SFP)*
	- *SFP/SFP+* - uses LC connectors, can be used for duplex 1 Gbps (SFP+ supports 10 GbE)
		- Has different modules (e.g. 10GBASE-SR for SC, 10GBASE-LR for LC)
		- Supports specific wavelengths only and must be installed as matched pairs
		- Ordinary/grey interfaces have one transmit port and one receive port, requiring two fiber strands with each strand a single channel
		- *Multi-Source Agreement (MSA)* - ensures transceivers are compatible across vendors of switches/routers
	- *QSFP/QSFP+* - Quad SFP, supports 4 x 1 Gbps links typically aggregated into a single 4 Gbps channel (QSFP+ supports 40 GbE)
		- QSFP+ is often used with parallel fiber and multi-fiber push-on (MPO) termination
			- MPO backbone ribbon cable bundles 12+ strands with a single compact terminator (not field-terminable)
				- Four strands transmit full-duplex 40 Gbps, four strands receive, four are unused
			- Can be used with WDM (Wavelength Division Multiplexing) Ethernet standards

## Wavelength Division Multiplexing

→ using a single fiber strand to transmit and/or receive more than one channel at a time

- *Bidirectional Wavelength Division Multiplexing (BiDi)* - send and receive on the same strand
	- uses shifted wavelengths for Tx and Rx signals (e.g. 1310 nm for Tx and 1490 nm for Rx)
	- Transceivers must be installed in opposite pairs for each channel
	- Links documented in Ethernet standard 1000BASE-BX and 10GBASE-BX
- *Coarse/Dense Wavelength Division Multiplexing*
	- Two types:
		- *Coarse Wavelength Division Multiplexing (CWDM)* - up to 16 wavelengths typically for 4-8 bidirectional channels on a single strand
		- *Dense Wavelength Division Multiplexing (DWDM)* - can support 20/40/80/160 channels, but requires smaller spacing between channels and more precise (expensive) lasers
	- Both support 1/10/40 G Ethernet links
	- Transceivers must also be installed in opposite pairs for each channel

In point-to-point WDM topology, transceivers on each end are connected to multiplexer/demultiplexer (mux/demux). 

In ring topology, optical add/drop multiplexers (OADM) can insert or remove signals for a given wavelength.

***
