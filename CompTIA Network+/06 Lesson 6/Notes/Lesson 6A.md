# IPv4 and IPv6 Networks

## IP Interface Configuration in Windows

Every host adapter must have an IP address, subnet mask, IP address of the default gateway (router), and typically the DNS (domain name system) servers addresses that can resolve IP addresses to name labels.

IPs can be assigned statically or dynamically; doing the latter for a large number of hosts is very complex to manage, so most hosts are configured to get an IP address via DHCP (Dynamic Host Configuration Protocol).

In Windows, each Ethernet adapter is assigned a name (e.g. "Ethernet2", "Ethernet3", etc.) that can be renamed. The IP configuration can be done using the Properties GUI dialog or with `netsh` commands in the CLI:

`netsh interface ip set address "Ethernet" dhcp`

`netsh interface ip set address "Ethernet" static 10.1.0.1 255.255.255.0 10.1.0.254`

In Windows, all network interface changes are persistent and remain after reboots.

To see the current IP configuration, `netsh interface ip show config` can be used.

Script-based configuration is more likely to use PowerShell's `Get-NetAdapter` and `Get-NetIPAddress` cmdlets to query the existing configuration, and `New-NetIPAddress` or `Set-NetIPAddress` to change the configuration.

## IPCONFIG Commands

The `ipconfig` command can be used with:

- No switches: displays IP address, subnet mask, and default gateway for all network interface where TCP/IP is bound
- `/all`: complete TCP/IP configuration parameters for each interface, including whether DHCP is enable and the MAC address
- `/renew [intf]`: forces DHCP client to renew lease on an IP
- `/release [intf]`: releases IP obtained from DHCP, interface will no longer have an IP
- `/displaydns`: displays DNS resolver cache
- `/flushdns`: clears DNS resolver cache
- `/registerdns`: registers host with a DNS server if dynamic updates supported

## IFCONFIG & IP Commands

In Linux, interfaces are typically named `eth0`, `eth1`, `eth2`, etc (or `en`); however, there are separate running and persistent configurations, the latter which is applied after a reboot or reinitializing the network adapter. Configuration may vary between distributions, but were historically done by editing `/etc/network/interfaces` and using `ifup` and `ifdown` scripts. Currently, the configuration can also be done using the NetworkManager package's GUI or `nmcli`, via `systemd-networkd` configuration manager, or `netplan` and YAML files rendered by the former.

`ifconfig` is part of the legacy net-tools package and is deprecated on most modern distributions, but can be still used safely to report the current configuration. net-tools has been replaced by iproute2, which can interface properly with modern network configuration manager packages. The `ip` command has options for managing routes and local interface configurations.

The basic reporting of `ifconfig` is done by running `ip addr` or `ip addr show dev [intf]`. The `ip link` command shows the status of interfaces, and the `-s` switch reports interface statistics. The `ip link set [intf] up|down` enables or disables and interface, and `add|delete` modifies the configuration. However, these changes are not persistent and apply only to the running configuration unless it is part of a startup script.

## ARP Cache Utility

ARP is used by hosts to determine which MAC is associated with which IP. ARP queries are broadcasts that can create a lot of traffic, so it is optimized by caching to a table configured with a timeout.

The `arp` command (or the newer `ip neigh` on Linux) can be used with the switches:

- `-a` or `-g` - shows cache contents; can be used with `[ipaddr]` to view the cache for the specific interface only.
	- It may not contain the MACs of all hosts, and there won't be any entries if there isn't a recent frame exchange
- `-s [ipaddr] [macaddr]` - adds entry to cache.
	- In Windows, `[macaddr]` must have hyphens between each hex byte
- `-d *` - deletes all entry in the cache; can be used with `[ipaddr]` to delete a single entry

## Internet Control Message Protocol & PING

*Internet Control Message Protocol (ICMP)* is used to report errors and send messages about packet delivery. ICMP messages are send when there's an error for unicasting only. The *ping* utility sends a configurable number and size of ICMP requests to a destination, and is available on both Windows and Linux. `ping` can test for basic connectivity and does not depend on any higher-level applications/services.

### Basic PING Usage

Using `ping [ipaddr]`, which can be IPv4 or IPv6, the output will show the Round Trip Time (RTT) in ms of replies from the destination. The Time to Live (TTL) IP header is reduced by one each time a packet is forwarded by a router (a hop); the TTL value is also shown when the packet arrives.

> [!example]
> Different operating systems and versions use different default values.
> Example: pinging a host from Windows 10 with a TTL value of 52, the packet takes 12 hops (64-52) to reach the destination.

### PING Error Messaging

- "Destination host unreachable" - the local system doesn't know how to route to that destination (e.g. incorrect default gateway, loss of connectivity with a router, routing configuration error)
- "No reply (Request timed out.)" - the destination is unavailable or cannot route a reply; requests time out with the TTL reaches 0 (e.g. packet looping due to corrupted routing table, congestion causing delays, or unresponsive host.)

### PING Switches

Instead of an IP address, a host name or fully qualified domain name can be used to test name resolution. The switches `-4` and `-6` forces the command to use IPv4 or IPv6 respectively, and `-t` will ping the host until interrupted.

Linux machines send a continuous ping by default, limiting it to 5 pings (the `-c` switch sets the number of packets). Windows machines send four pings; to do continuous pinging on Windows, run `ping -t DST`.

***
