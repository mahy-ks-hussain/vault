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
- `/renew <interface>`: forces DHCP client to renew lease on an IP
- `/release <interface>`: releases IP obtained from DHCP, interface will no longer have an IP
- `/displaydns`: displays DNS resolver cache
- `/flushdns`: clears DNS resolver cache
- `/registerdns`: registers host with a DNS server if dynamic updates supported

## IFCONFIG & IP Commands

In Linux, interfaces are typically named `eth0`, `eth1`, `eth2`, etc (or `en`); however, there are separate running and persistent configurations, the latter which is applied after a reboot or reinitializing the network adapter. Configuration may vary between distributions, but were historically done by editing `/etc/network/interfaces` and using `ifup` and `ifdown` scripts. Currently, the configuration can also be done using the NetworkManager package's GUI or `nmcli`, via `systemd-networkd` configuration manager, or `netplan` and YAML files rendered by the former.

`ifconfig` is part of the legacy net-tools package and is deprecated on most modern distributions, but can be still used safely to report the current configuration. net-tools has been replaced by iproute2, which can interface properly with modern network configuration manager packages. The `ip` command has options for managing routes and local interface configurations.

The basic reporting of `ifconfig` is done by running `ip addr` or `ip addr show dev <interface>`. The `ip link` command shows the status of interfaces, and the `-s` switch reports interface statistics. The `ip link set <interface> up|down` enables or disables and interface, and `add|delete` modifies the configuration. However, these changes are not persistent and apply only to the running configuration unless it is part of a startup script.

## ARP Cache Utility
