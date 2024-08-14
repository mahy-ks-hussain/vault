# Troubleshoot IP Networks

## Hardware Failure & Network Interface Issues

### Power Issues

Power surges/spikes can damage devices. Brownouts can cause systems to lockup or reboot, and blackouts will down everything. Uninterruptible power supplies (UPSs) can keep devices running for a few minutes, which can provide time to switch to a secondary power source (i.e. generator) or shut down the system gracefully to avoid data loss. Most power issues should be escalated to an electrician/power company.

### Hardware Failure Issues

Check network adapters, switch/router/modem appliances, and cabling. Cable and loopback testers/certifiers can test for faults and bad ports. First rule out power and cabling, then check the driver for the network adapter (e.g. Device Manager in Windows). For network appliances, check status LEDs and that plug-ins/modules are seated correctly, and that there is adequate airflow around intake/outlet vents/fan operating/internal dust/direct sunlight to prevent overheating.

At the data link layer, check the topology of the network switches. This should show which users and which part of the network is affected, and whether the problematic bridging/switching device.

Always try resetting the switch to clear any errors.

### Interface Status Issues

If the issue is for a single host and not related to cabling and physical layer issues, use the LED status indicators and the switch's CLI tool to check the data link interface status. If line and protocol statuses are not both up, check if autonegotiation of speed an duplex is configured and if it is failing; a speed mismatch between the host and switch port will cause the link to fail.

Interface status commands can also report if there collisions, which might occur if the duplex setting is mismatches, or if a legacy hub/host NIC is connected to a switch. Otherwise, check for a fault host NIC or driver.

## IP Configuration Issues

### Incorrect IP Address

Every end system host and neighbors (same layer 2 broadcast domain) must have the same subnet mask and an IP address that is valid and unique within that subnet. The network and broadcast addresses cannot be used as host addresses.

> [!example]
> In the nondefault masked subnet `198.51.100.0/28` with the following hosts:
> - Host A: `198.51.100.10 - 255.255.255.240`
> - Host B: `198.51.100.11 - 255.255.255.240`
> - Host C: `198.51.100.21 - 255.255.255.240`
> 
> The network prefix boundary is in the last octet and shows that host C is in a different subnet.

### Incorrect Subnet Mask

An incorrect netmask can still have communications but misroutes replies, thinking that the hosts are on a different subnet, and uses the default gateway instead of directly, which can cause unnecessary load on the router (e.g. using a longer prefix that it should be).

An incorrect mask that is shorter than it should be can cause a host to not be able to identify other hosts as being in a different subnet and therefore not use the default gateway when needed.

## Duplicate IP & MAC Address Issues

Windows will warn of and disable duplicate IP addresses, but Linux doesn't normally check for duplicate IPs, which can cause a race condition. To prevent this, obtain the MAC addresses using `ping` then `arp -a` to check the ARP cache table (or `arping -D` on Linux), then reconfigure the hosts to have unique addresses.

Duplicate MACs cause similar issues; both hosts will try to respond to ARP queries and result in communications being split or reaching only one host. However, duplicate MACs are unlikely unless using locally administered addressing, but can be a sign of a spoofing attack. The `arp` utility can verify the MACs for each host, and `ipconfig` or `ip neigh` can check the MACs assigned to the interfaces. Check the ARP tables and MACs on switches/routers in the communication path. A protocol analyzer can be used to examine ARP traffic and identify which IP hosts are attempting to claim the same MAC.

## Problem Isolation

![[PingIsolation.png]]

1. Ping the loopback address (e.g. `ping 127.0.0.1`) to verify that TCP/IP is installed and loaded correctly. If this fails, reinstall the network protocol stack.
2. Ping the IP address of the local host to verify it was added correctly and that the network adapter is functioning properly. If host's own address cannot be pinged, there may be a configuration error/faulty network adapter/glitchy adapter driver.
3. Ping the IP address of the default gateway to verify it is up and running and can communicate to another host on the local network.
4. Ping the IP address of other hosts on the same subnet to test for local configuration or link problems. If a local host cannot be pinged and the error is "destination unreachable", verify that the IP configuration doesn't contain an incorrect IP address or netmask. If the settings are correct but pings still time out, there could be a security issue (e.g. switch port security issue) or a problem at the data link/physical layer.
5. Ping the IP address of the remote host to verify that communication is going through the router. If it cannot be contacted, check the default gateway on the local host. Otherwise, the routing infrastructure needs to be checked. Note that ICMP can be blocked by firewalls/security software, especially when pinging remote hosts.

## Incorrect DNS Issues

If connectivity tests work by IP address but not host name, this suggests a DNS problem. When a host receives a client request to access a name that doesn't have the IP mapping cached, it queries a resolver DNS server to perform the lookup and return the IP. Most hosts have primary and secondary DNS servers for redundancy since name resolution is critical. Server addresses are entered as IPs; on most workstation hosts, these are likely to be autoconfigured via DHCP.

On Windows, use `ipconfig /all` to view DNS servers; in Linux, DNS server addresses are recorded in `/etc/resolv.conf`, and typically updated by NetworkManager or systemd-networkd (entries written directly will get overwritten at reboot).

Check that the correct DNS server addresses are configured and can be pinged. If there are connectivity errors, check the network path between the host and DNS servers.

## Multicast Flooding Issues

At layer 2, if a switch is not multicast-aware, it will treat them as broadcasts and flood them across all ports in the broadcast domain; this can consume a lot of bandwidth and causes slowdowns, especially when VLANs don't need to receive it. IGMP snooping (only on multicast-aware switches) can be enabled globally or per-VLAN, allowing the switch to read IGMP messages and determine access port host or VLAN hosts are in a multicast group.

***
