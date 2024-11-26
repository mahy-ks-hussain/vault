# 1

## Scenario

You are a security consultant contracted by a company that manufactures automotive parts. Your manage has tasked you with reviewing network traffic to validate the protocols used throughout the network. You've captured packets using Wireshark and now need to interpret the packet capture results for presentation to management.

## Answer

![[PBQ1.png]]

Analyzing protocol data at the packet level will help identify protocol or service misconfigurations. You can also perform traffic analysis to monitor statistics related to communications flows, such as bandwidth consumed by each protocol or each host, identifying the most active network hosts, monitoring link utilization and reliability, and so on.

Wireshark is an open-source graphical packet capture and analysis utility, with installer packages for most operating systems. The packet shows the following data:

- Destination IP Address is 54.244.35.125, found on the line which starts with "Internet Protocol", labeled "Dst".
- Destination MAC Address is 00:0d:b9:34:1a:0c, found on the line which starts with "Ethernet', labeled "Dst'.
- Destination Port is 443, found on the line which starts with "Transmission Control Protocol", labeled "Dst Port".
- Application Protocol is http-over-tls, found in the section "Secure Sockets Layer".
- IP Protocol Version # is 4 , found on the line which starts with "Internet Protocol", labeled "Version".
- Interface # is 0, found on the line which starts with "Frame".
- The traffic is encrypted, using TLSv1.2.

# 2

## Scenario

You have been selected to work with a new client to help design their network addressing scheme using the `192.168.0.0/24` private class C range. The client has listed out the network size requirements in a diagram. Using the information they provided, you goal is to create the most efficient network possible with the least amount of wasted space. The client does not want extra IP addresses reserved for future growth.

## Answer

![[PBQ2.png]]

Variable Length Subnet Masking (VLSM) proceeds by identifying the largest subnets and organizing the scheme in descending order.

The largest subnet is Network E. The most efficient VLSM mask is /26 starting with 192.168.0.1 and allowing for up to 62 usable IP addresses. Network E requires 32 IP addresses. If you start with a 192.168.0.0/27, it provides 30 IP addresses starting at 192.168.1.1 to 192.168.1.30 with 192.168.1.31 as the broadcast address. Because that is not enough, the next logical choice is to use 192.168.0.0/26 which gives 62 available IP addresses starting at 192.168.1.1 to 192.168.1.62 with 192.168.1.63 as the broadcast address. Note that although the subnet ID is written with CIDR notation as 192.168.0.0/26 the 192.168.0.0 address is not actually part of the addresses that are used. It starts at 192.168.0.1.

The next largest subnet is Network B. The most efficient VLSM mask is /27 starting with 192.168.0.64 and allowing for up to 30 hosts.

The third largest subnet is Network A. The most efficient VLSM mask is /28 starting with 192.168.0.96 and allowing for up to 14 hosts. Since the client does not want room for expansion, this subnet allows the exact number of hosts needed and is the most efficient.

The fourth largest subnet is Network D. The most efficient VLSM mask is /29 starting with 192.168.0.112 and allowing for up to 6 hosts.

Lastly, the routers are connected using a point-to-point subnet named Network C. The most efficient VLSM mask is /30 starting with 192.168.0.120 allowing for up to 2 hosts.

# 3

## Scenario

A food delivery company serving several local towns uses a computerized dispatch system to record and search data for any incoming phone calls and scheduled deliveries. On Wednesday at 12:00 PM, two of three servers unexpectedly crashed, which has impacted business operations. You've been assigned to conduct a business impact analysis using metrics and the provided information.

Notes:

- There are three servers - a domain controller, an app server, and a database server.
- Both the app server and database server are not booting properly.
- Backups are performed daily; a full at 12:00 AM on Saturday and incremental Sun-Fri at 12:00AM.
- A data loss of more than 9 hours is damaging to the business.
- Work will be performed concurrently and IT personnel estimate bringing the app server back online using backups in 18 hours and recovery of the database server will take 19 hours. Restoration and reintegration of the databases themselves will take another 3 hours and IT personnel can only perform these tasks after restoring the database server.
- The company cannot operate without the app server or database server for more than 24 hours.

## Answer

![[PBQ3.png]]

The maximum tolerable downtime (MTD) is the longest period of time that a business function outage may occur without causing irrecoverable business failure. The business cannot go longer than 24 hours.

The mean time to repair (MTTR) the servers is a measure of the time taken to correct a fault so that the system is restored to full operation. MTTR is calculated by taking the total repair time and dividing it by the number of incidents. Thus, the MTTR between the two incidents, assuming no further incidents occur in the same accounting period, can be estimated at 20 hours (18 hours + 22 hours / 2 = 20).

The mean time between failures (MTBF) is for a repairable (such as a server). The calculation for MTBF is the total time (devices x hours) divided by the number of failures (350 x 3)/2=525.

The mean time to failure (MTTF) is for nonrepairable assets (such as a hard drive). The calculation for MTTF is the total time (devices x hours) divided by the number of devices (350 x 6)/6=350.

The recovery time objective (RTO) is the period following a disaster that an individual IT system may remain offline. For this incident, RTO is 18 hours.

The recovery point objective (RPO) is the amount of data loss that a system can sustain, measured in time. A data loss of more than 9 hours is damaging to the business, so the RPO is 9 hours. The last backup was 12 hours ago, leaving 3 hours of missing data.

The recovery point object (RPO) is not achievable as there will be 3 hours of missing data. This will impact the business. However, the maximum tolerable downtime (MTD) will not be sur assed, lowering the overall impact to a degree.

# 4

## Scenario

You've just hired an intern to help build a network at your organization's new branch office. You want to show the intern how a network system works in terms of hardware and software by visually separating the functions of such components into discrete layers. You realize the OSI model is perfect for accomplishing this task, so you create a reference sheet showing the layers, their major functions, and the major devices associated with those layers.

## Answer

![[PBQ4.png]]

The Open Systems Interconnection (OSI) reference model was designed to aid understanding of how a network system works in terms of both the hardware and software components by separating the function of such components to discrete layers. Each layer performs a different group of tasks required for network communication.

The Physical layer (layer 1) transmits and receives bits from one node to another node. Layer 1 devices include transceivers, repeaters, hubs, media converters, and modems.

The Data Link layer (layer 2) transfers data between nodes on the same logical segment. Layer 2 devices include network adapters or network interface cards (NICs), bridges, switches, and wireless access points (APS).

The Network layer (layer 3) moves data around a network of networks, known as an internetwork or the Internet. The main device working at layer 3 is the router, as well as basic firewalls and layer 3 switches, which combine the function of switches and routers. Multilayer switches work at multiple layers, as their name suggestions, but in this example, the network layer states it covers only the routing of data around an internetwork. The multilayer switch would not go here as it provides more than just routing.

The Transport layer (layer 4) ensures reliable data delivery, should the application require it. It also identifies each type of network application by assigning it a port number. Multilayer switches, usually working as load balancers, operate at the transport layer, as well as many types of security applicates such as advanced firewalls and intrusion detection systems (IDSs). These devices also operate at higher layers of the OSI model.

The Session layer (Layer 5) represents the dialog control functions that administer the process of establishing the dialog, managing data transfer, and then ending (or tearing down) the session.

The Presentation layer (Layer 6) transforms data between the format required for the network and the format required for the application.

The Application layer (Layer 7) provides an interface for software programs on network hosts that have established a communications channel through the lower-level protocols to exchange data.

# 5

## Scenario

You're working in a data center and need to temporarily connect two older switches that lack a built-in crossover port. You're looking for a crossover cable but can't locate one anywhere. So, you decide to create an Ethernet crossover cable from an existing straight-through cable by rewiring it based on the ANSI/EIA/TIA 568 standard. You've just stripped the wires and now need to reorder the wires in each cable end.

Note: The letters at the bottom of each wire represents the color and pattern of each wire. Lowercase letters represent striped color wires and uppercase letters represent solid color wires. For example, "b" represents a blue striped wire while "B" represents a solid blue wire.

## Answer

![[PBQ5.png]]

# 6

## Scenario

You are a senior network technician at a medium-sized web hosting company. As part of an internal training program, you have been asked to assist in instructing a junior network technician on the name resolution process performed by DNS, including covering the resource records and their purposes so that they can help troubleshoot name resolution services in the future. You need to ensure they understand the various record types, can identify them by their abbreviations, and understand their overall functions.

## Answer

![[PBQ6.png]]

# 7

## Scenario

You are an application developer contracted with a

consumer toy manufacturing company to develop a program

for collecting and collating data from various internet-of-

things (IoT) field devices used at the factory. These field

devices consist of sensor modules connected to

programmable logic controllers (PLCs) directly tied into the

manufacturing equipment and can measure statistics, such

as the running time of the machines, including when they are

powered off. This distributed control system (DCS) connects

via an operational technology (OT) network over Ethernet

governed by a single desktop PC running the control

program your team is developing.

This program will serve as the data historian, constantly

gathering data from all field devices and storing that data in

a database. The program then uses that data to provide

hourly and daily email updates to interested parties, display

a graphical representation of the activities of the machines

as read by the field devices, and in general, operate the

Andon system of the plant. This PC workstation and graphical

interface function as the human-machine interface (HMI) and

control server for the field devices and PLCs. The devices also

send out a heartbeat signal at a set interval. If the device has

lost contact and if no heartbeat is detectable by the DCS

from the device before the keepalive timer expires, then it

should be lower than the keepalive value while being as high

as possible to reduce congestion caused by heartbeat

signals. Keepalive will be set to 3 seconds.

Required Tasks:

• Configure keepalive heartbeat settings for optimal

latency while keeping resource usage low.

• Configure field device settings for maximum availability

and reliability, including setting QOS preference for the

port used by the messaging protocol.

• Provide devices with non-routable IP addresses on two

separate subnets.

## Answer

![[PBQ7.png]]

Reduction of congestion and jitter are key components to maintaining a reliable IoT network. Some settings and best practices differ from other

types of networks.

Use some form of encryption for communications on an IoT network due to the potential high impact combined with a wide attack surface. DTLS is

a good option.

Several messaging protocols exist for publish-subscribe messaging used in networks with large numbers of devices intercommunicating with

one another. CoAP is one commonly used example of one such "message broker" protocol. DTLS-secured CoAP uses port 5684.

Simple Network Management Protocol (SNMP) is an Internet Standard protocol for collecting and organizing information about managed devices

on IP networks and adjusting that information to change device behavior. Network administrators frequently use SNMP for network monitoring.

SNMP provides management data in the form of variables on managed systems, detailing the system status and configuration, which may

subsequently be queried remotely by managing software.

Given the option, UDP is generally preferable to TCP for IoT networks because IoT communications focus on low-latency communications more so

than reliability. UDP header size is light-weight compared to the TCP header size and is connectionless, which reduces overhead. The messaging

protocol CoAP works over UDP and is compatible with security protocols like DTLS. However, Power Saving Modes are best avoided with UDP to

prevent nodes from sleeping when they are active. Retransmission is not possible with UDP, but a network administrator can mitigate problems

caused by this by using heartbeat and keepalive signals.

To ensure messages and heartbeats pass correctly, redundancy in the form of link aggregation load balancing is useful and recommended.

The administrator can reduce using static routing and static addresses for all devices, congestion, and overhead. Keeping the IoT network

physically separate from larger WAN-facing networks and subnetting portions of the field devices for easier management by a managed switch, are

also recommended.

IANA has allocated the block 100.64.0.0/10 (100.64.0.0 to 100.127.255.255, netmask 255.192.0.0) for use in carrier-grade NAT scenarios. The

range 127.0.0.0/8 is reserved for local loopback addresses. The range 192.168.0.0/16 was outlined in RFC1918 as usable for private, non-routable

addresses, so addresses within that range, specifically 192.168.1.0/24 and 192.168.2.0/24 in this scenario.

Two (2) seconds is the best heartbeat in this situation since it is the longest available that is less than the Keepalive value. This reduces

congestion without allowing active devices to be disconnected.

# 8

## Scenario

A ride-hailing company serving several local towns uses a

computerized dispatch system to record and search data for

any incoming phone calls and scheduled rides. On Wednesday

at 6:00 PM, two of three servers unexpectedly crashed and

have impacted business operations. Conduct a business

impact analysis using metrics and the following provided

information.

Notes:

There are three servers: a domain controller, an app

server, and a database server.

• Both the app server and database server are not

booting properly.

• Backups are performed daily; a full at 6:00 AM on

Saturday and incremental Sun-Fri at 6:00 AM.

A data loss of more than 12 hours is damaging to the

business.

• Staff will be performing work concurrently, and IT

personnel estimate bringing the app server back online

using backups in 6 hours, and recovery of the database

server will take 7 hours. Restoration and reintegration

of the databases themselves will take another 3 hours,

and IT personnel can only perform these tasks after

restoring the database server.

• The company cannot operate without the app server or

database server for more than 12 hours.

## Answer

![[PBQ8.png]]

The maximum tolerable downtime (MT D) is the longest period of time that a business function outage may occur without causing irrecoverable

business failure. The business cannot go longer than 12 hours.

The mean time to repair (MTTR) the servers is a measure of the time taken to correct a fault to restore the system to full operation. MTTR is

calculated by taking the total repair time and dividing it by the number of incidents. Thus, the MTTR between the two incidents, assuming no

further incidents occur in the same accounting period, can be estimated at 20 hours ( (18 hours + 19 hours + 3 hours) / 2 servers = 20).

# 9

## Scenario

You are a network technician working for a local internet

service provider (ISP). You are setting up a SOHO (small

office/home office) modem/router combination gateway,

configuring it to obtain an IP address from the ISP's DHCP

server and enable wide area network (WAN) access. The

SOHO modem/router gateway has only one WAN port.

The customer has requested an office network separate

from the home network with the following requirements:

• An office Wi-Fi router configuration with a static IP.

• An office server with a custom domain controller in the

office network will serve database data to devices on

the office network that are all configured with static IP

addresses.

• All devices connected to the server should be separate

from the home network while also allowing devices on

the home network to access the server.

• Use two class C subnets, with the WAN gateway being

x.x.x.1 for consistency.

• The home network should be on the same subnet as

the WAN gateway.

• Avoid VLANs.

• The Home Access Point (AP) will use LAN1 on the WAN

gateway.

Your task is to configure these two networks as you grant

internet access to both while keeping them segmented from

one another.

## Answer

![[PBQ9.png]]

The WAN gateway is connected directly to the Internet through its WAN port. The home access point (AP) connects directly to the gateways LAN1

port via the home APs WAN port. Per the client's request, the technician will start subnetting at x.x.x.1 with the WAN gateway and home AP. The

WAN gateway does not require a static route or forwarding, and the technician must enable the DHCP to allow the gateway to obtain IP addresses

from the ISP. However, the technician should set the WAN gateway with a static IP with 0 as the fourth octet.

The technician will configure the home AP mostly as is usual for a home setup, with DHCP enabled. A static IP will be configured for the home

router in the x.x.x.1 subnet starting at x.x.1.1  for the router. Static routing is not required, but it should forward traffic to the server. The office

network will be configured to the unused LAN4 port, which will connect directly to the WAN port of the office router. The office router will share a

subnet with the home AP, with DHCP disabled and a static route set directly to the home AP for address resolution. A static IP will have to be

configured on the office router for this, as well. The technician should place the office server in the DMZ of the x.x.x.2 subnet to allow home devices

in and while still maintaining invisibility of home devices to the office devices. The office router will forward traffic through to the home AP. The

office server will then serve as the domain controller for the wired office network.

# 10

## Scenario

You are a network technician working for a local internet

service provider (ISP). You assist a customer, a tool and die

maker facility, with setting up their wireless network. Your

task is to configure the customer's wireless local area

network (WLAN) in infrastructure mode. You will use several

wireless access points (APS) grouped into an Extended

Service Set (ESS) connected to a Wireless Distribution System

(WDS).

Tasks based on customer requirements:

• You will use 5 APs to allow client devices to roam

within the extended service area (ESA).

• APs will share an Extended Service Set Identifier

(ESSID), which is "ToolMakerNet".

• AP configuration settings must take into consideration

that the Office AP is the only wired AP. You will need to

set all other APs as wireless repeaters.

• Avoid adjacent channel interference (ACI)

## Answer

To group them into a single Extended Service Set (ESS), all APs must broadcast the same Service Set Identifier (SSID).

Under many circumstances, any channel is potentially usable. However, sometimes wireless sources or other types of interference outside your

control may limit the channel options in any given area. Thus, only certain channel options are available for each service area. Since the company is

using a wireless distribution, all repeaters must be on the same channel as the main AP. In this case, the channel would be 7.

Wireless clients in isolated areas will benefit from a low roaming aggressiveness setting, as they do not expect to switch channels often so a low

roaming aggressiveness will only scan for new connections when the signal strength of the current AP is low. Likewise, in an environment that

exists within the range of several APs in which the client may move around within, a medium roaming aggressiveness is recommended. The highest

roaming aggressiveness setting is usually reserved for critical devices that must always use the strongest connection. This can cause flapping

between APS.

![[PBQ10.png]]
