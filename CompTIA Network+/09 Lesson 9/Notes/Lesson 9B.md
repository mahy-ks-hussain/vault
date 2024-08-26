# Network Scanning Tools

## IP Scanners

Network visibility refers to what is connected to the network and what is being communicated. Visibility is needed to confirm that servers and clients are in the correct VLANs/subnets and to identify unauthorized machines. An *IP scanner* tool performs host discovery and can establish the overall logical topology of the network in terms of subnets and routers.

IP scanning can be done with lightweight standalone tools. Enterprise network management suites can combine IP scanning with asset/inventory information about each host, referred to as IP Address Management (IPAM). Suites that also integrate with DHCP and DNS server can be referred to as DDI products (e.g. Windows Server).

Host discovery is a type of IP scanning that attempts to only see if an IP address is "up". There are a variety of different discovery techniques, some for finding a lot of legitimate hosts quickly and others for finding hidden/rogue hosts. Most tools use `ping`, `arp`, and`traceroute`, as well as Simple Network Management Protocol (SNMP) queries that can report interface statistics Security-specific scanners can use special probes to locate hosts that may be configured to not respond to pings.

## Nmap

The *Nmap Security Scanner*[^1]is a widely used IP scanner for auditing and penetration testing, and can be used with a GUI (e.g. Zenmap) or on the command line.

Nmap commands require an IP subnet/address to scan. Without any switches, the default behavior is to ping and send a TCP ACK packet to ports 80 and 443 to check if a host is present. On a local network segment, Nmap also performs ARP and Neighbor Discovery (ND) sweeps; hosts discovered this way will then undergo a port scan to see which services are running. This can be time consuming on a large IP scope.

To perform only host discovery, use the `-sn` switch to suppress port scanning. To calculate hop counts, use the `--traceroute` switch. There are many other switches [^2] for finding stealthy hosts.

## NETSTAT

The `netstat` command checks the state of ports on a local host, and can be used to check for service misconfigurations (e.g. running a web/FTP server without authorization) and identifying suspicious remote connections.

On Windows, without any switches, the command returns active TCP connections and shows the local and foreign addresses and ports. The `-a` switch displays all open ports, including TCP, UDP, and listening ports. The `-p` switch can be used with `TCP`, `TCPv6`, `UDP`, or `UDPv6` to filter by IPv4/IPv6. The `-o` switch shows the process ID (PID) that opened the port and `-b` shows the process name. Ethernet statistics can be reported using `-e`. Including a `nn` interval in seconds will run the tool continuously for that period of time.

On Linux, without any switches, the command shows active connections of any type. The `-a` switch includes ports in the listening state and `-l` shows only ports in the listening state. To show different connection types, use `-t` for TCP, `-u` for UDP, `-w` for raw, and `-x` for Unix sockets/local server ports. The `-4` and `-6` switches filter by IPv4/IPv6. The `-p` switch shows the process name and ID. Ethernet statistics can be reported using `-I`. The `-c` switch runs the command continuously.

> [!warning]
> On Linux, `netstat` is part of the deprecated `net-tools` package. The preferred `iproute2` package has replacement commands, include port scanning with `ss` and interface statistics with `nstat`.

On both OSes, the `-n` switch displays ports and addresses in numerical format, which is faster since name resolution is skipped. The `-s` switch reports per protocol statistics (e.g. packets received, errors, discards, unknown requests, port requests, failed connections, etc.). The `-r` switch displays the routing table.

## Remote Port Scanners

A *remote port scanner* is a tool that run probes from another machine or another network. Nmap scans include the following:

- TCP SYN (`-sS`) - fast technique/half-open scanning, where a connection is requested without acknowledgement. The target's response to the SYN packet identifies the port state. Requires privileged access to network drivers to create packets.
- TCP connect (`-sT`) - uses the OS instead to attempt a full TCP connection, and is a less stealthy scan.
- UDP scans (`-sU`) - needs to wait for a response or timeout to determine the port state, and can take a long time. Can be done in tandem with TCP scans.
- Port range (`-p`) - by default, 1000 most commonly used ports are checked, so `-p` can used to specify a range or `--top-ports n` can check the `n` most common ports. Frequency statistics are stored in the `nmap-services` configuration file.
- Intensive searches (`-sV` or `-A`) - when services are discovered, these switches can discover the software and/or version operating each port (fingerprinting).

## Protocol Analyzers

A *protocol analyzer* works with packet capture and sniffer tools. A live or saved capture can be parsed by frames to show header fields and payload contents in a human readable format. Display filters can be used to show only specific frame(s), or reconstructing packet contents of a TCP session.

Protocol analyzers can also analyze traffic by monitoring statistics related to communication flows, such as bandwidth consumed by each protocol or host, identifying most active hosts, and monitoring link utilization/reliability.

These tools are available in Wireshark.

***

[^1]: [Nmap: the Network Mapper - Free Security Scanner](https://nmap.org/)
[^2]: [Host Discovery Techniques | Nmap Network Scanning](https://nmap.org/book/host-discovery-techniques.html)
