# Copper Cabling Types

In a twisted pair, insulated wires with the same signal but opposite polarities are twisted together. There will be multiple pairs in a single cable twisted at different rates to reduce external interference and crosstalk between pairs.

- Thickness is measured using AWG (American Wire Gauge), where bigger numbers are thinner wires.
- Solid - single thick wire, used for cables behind walls/ducts, 22-24 AWG
- Stranded - thin filament wires wrapped around one another, used for flexible cords to connect computers to wall ports/switch ports to patch panel ports, 26 AWG
	- Has higher attenuation so cannot be used over long distances

*Unshielded twisted pair (UTP)* is most often used in office networks and modern buildings (flood wiring)

![[TwistedPairs.png]]

## Shielded/Screened Twisted Pair Cables

→ less susceptible to interference/crosstalk (STP)

- Screened: has one thin outer foil around all pairs
	- Screened twisted pair (ScTP)
	- Foiled/unshielded twisted pair (F/UTP)
	- Foiled twisted pair (FTP)
- Fully shielded: braided outer screen and foil-shielded pairs
	- Shielded/foiled twisted pair (S/FTP)
	- Foil outer shield (F/FTP)
	- Foil shielded pairs without outer shield (U/FTP)

Older STP cabling must be grounded manually (more difficult to install), but newer F/UTP and S/FTP incorporate grounding in each element.

> [!warning]
> Screened/shielded cables should only be used with screen/shielded connectors, and should not be mixed with unscreened/unshielded components.

## CAT Cable Standards

→ created by ANSI/TIA/EIA[^1] and ISO/IEC for twisted pairs

![[CatStandards.png]]

![[CatCableHistory.png]]

> [!info]
> - Gigabit Ethernet uses all four pairs for transmission, unlike Ethernet/Fast Ethernet, which means it is more susceptible to crosstalk.
> - Connectors, patch panels, and wall plates must also be rated for the specific category.

For network media:

- Cat 5 is no longer available, but Cat 5e has higher requirements to mitigate attenuation/crosstalk and can handle Gigabit Ethernet
- Cat 6 can support 10 Gbps but over shorter distances, and less if cables are bundled closely
	- Cat 6A can support up to 100m, but is a bulkier cable than Cat 5e
		- Is recommended for healthcare facilities, PoE (Power over Ethernet) 802.3bt installations, and horizontal connection to WAPs
- Cat 7 is always screened/shielded and used for 10 GbE up to 100m
	- Recognized only by ISO/IEC 11801
	- Must be terminated with GG45/TERA connectors instead of RJ-45
- Cat 8 is mainly used in datacenters for short patch cable runs in top-rack connections between adjacent appliances
	- 8.1 (Class I) - equivalent to TIA/EIA Cat 8 with RJ-45
	- 8.2 (Class II) - must have outer shielding/screening with GG-45/TERA

## Twisted Pair Connector Types

*Registered Jack (RJ)* are used by twister pair copper cabling for physical interfaces

### RJ-45

- Used with 4-pair cables
- 8P8C - 8-position/8-contact (all 8 wires have contacts and can carry signals)
- Used for Ethernet twisted pair cabling
- Plastic retaining clip is protected by a rubber boot (snagless)

![[RJ45.png|400]]

### RJ-11

- Used with 2/3-pair UTP
- Only two contacts (6P2C)
	- For more pairs, RJ-14 (6P4C) or RJ-25 (6P6C) can be used
- Has room for 6 wires but usually only 4 center wires are used
- Pins 3 and 4 usually carry dial tone/voice circuit (Tip and Ring)
- Other pair can be used for a secondary circuit
- Used for telephone systems (e.g. modem to phone jack)

![[RJ11.png|400]]

## Copper Termination Standards

Every conductor is color-coded (Blue, Orange, Green, Brown)

- First conductor in a pair has white stripes, and the second is solid
![[ConnectorWiring.png]]

In T568A:

- Green pairs are pins 1 and 2
- Orange pairs are pins 3 and 6

In T568B (most widely used):

- Green pairs are pins 3 and 6
- Orange pairs are pins 1 and 2

![[PinColors.png]]

> [!info]
> Cat 7 and 8 are very noise-sensitive, so the secondary wire in each pair is solid white instead, since colors reduce insulation effectiveness.

## Coaxial & Twinaxial Cables & Connectors

→ made of two conductors on the same axis. The core conductor is made of solid or stranded copper wire and is enclosed by dielectric plastic insulation. Wire mesh (second conductor), surrounds the insulation and both shields from EMI and acts as ground. Tougher plastic sheaths the cable.

![[CoaxCable.png]]

Coax cables are categorized by the Radio Grade (RG) standard representing the core's thickness and the cable's impedance.

- RG-6 is 18 AWG with 75 ohm impedance and used for Cable Access TV (CATV) and broadband cable modems
- Usually terminated by F-type connectors that are secured by screwing into place

![[FTypeConnector.png]]

Twinaxial cables have two inner conductors and are used for datacenter 10GbE (unofficially 10GBASE-CR) and 40 GbE (40GBASE-CR4), for 5m of passive cable and 10m for active cable

- Both types are terminated with SFP+ Direct Attach Copper (DAC) and QSFP+ DAC transceivers

![[TwinaxCable.png]]

## Plenum & Riser Rated Cables

*Plenum* - void in a building to carry HVAC systems (e.g. false ceiling, raised flooring). Plenums can also house communication wiring, and has a lot of airflow with no fire breaks (walls/doors). There may be higher temperature in plenums if they are used for heating. Plenum cable therefore be fire-retardant, be self-extinguishing, not emit large amounts of smoke when burned, and other fire safety standards. Plenum-rated cabling (labeled CMP/MMP by US National Electrical Code (NEC)) uses treated PVC (polyvinyl chloride) or Fluorinated Ethylene Polymer (FEP), which reduced flexibility of the cable but doesn't affect bandwidth.

Nonplenum (general purpose) cabling uses regular PVC jackets and insulation and is labeled CMG/MMG or CM/MP.

*Riser* - cabling passing between floors. Conduits must be fire-stopped (i.e. fire cannot spread through openings). Riser cabling must also conform to fire safety standards, but are less strict than plenum space cables. Riser cabling is labeled CMR/MPR.

***

[^1]:[TIA-568 - TIA Online](https://tiaonline.org/standard/tia-568/)
