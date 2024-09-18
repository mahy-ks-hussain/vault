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

???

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
