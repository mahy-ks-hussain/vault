# DNS Services Configuration

## DNS Server Configuration

### DNS Server Types

Servers are typically configured to listen on UDP 53, but can use TCP 53 for transfers larger than 512 bytes (e.g. IPv6 or using DNSSEC security protocol).

Name servers use zones; one zone can have records for multiple domains, and one server can manage multiple zones:

- Primary: records here are editable. Since there can be multiple primaries for redundancy, changes must stay synchronized, including the serial number for each change.
- Secondary: read-only copies of the zone maintained by *zone transfer*, which is a replication of a primary name server. A secondary would normally be provided on two or more separate servers for fault tolerance and load balancing. The serial number must also be included.

Authoritative name server hold complete records for a domain, and a record in the zone identifies the server as a name server for this domain. Primary and secondary name servers are authoritative.

Cache-only server do not maintain zones. A reply from a non-authoritative server is using a cached record instead of the zone records directly.

### DNS Caching

Every record can be configured with a default *time to live (TTL* in seconds) that tells resolvers how long a query result can be kept in cache. A low TTL allows faster updates but increases server load/latency for client connections.

Common TTL values include 300 (5 minutes), 3600 (1 hour), 86400 (1 day), and 604800 (1 week).

*DNS caching* is done on both servers and clients, and each application can have separate caches configured differently. Changes in resource records can be slow to propagate across a network due to caching, so changes should be coordinated to avoid outages. This should be done by reducing the TTL ahead of time, waiting for the change to propagate before making the update, then reverting the TTL after the update has propagated as well.

## Internal Vs External DNS

DNS services need to be highly available while also secure, in order to prevent DNS spoofing (supplying false name resolutions to clients). Enterprise networks use primary and secondary name server to maintain authoritative zone records on managed domains, and internal DNS zones refer to domains used only on the private internal network (available only to internal clients). Name servers hosting internal subdomain records must not be publicly accessible from the Internet. However, external DNS zones must be accessible to Internet clients.

> [!example]
> A Windows Active Directory network using the domain `corp.515support.com` would have its zone records served from internal name servers. This allows a client PC (`pc1.corp.515support.com`) to contact a local application server (`crm.corp.515support.com`).
> 
> Web and email services would be run on the `515support.com` domain, such as `wwww.515support.com` and `@515support.com` emails, so these records would be hosted on an Internet-accessible name server.

Organizations must also provide name resolution services to support internal clients contacting other domains. If a name server is not authoritative for the requested domain, it can either perform a recursive query to locate an authoritative server or forward the request to another server. Recursive resolvers must have a root hints file so that it can query the entire hierarchy from root downwards. Servers should only allow recursive queries from authorized internal clients. Though it is possible for the same server to be both a name server and a resolver, it is good practice to separate them.

An alternative or supplement to recursion is to forward queries. A forwarder transmits a client query to another DNS server and routes the reply back to the client. A conditional forwarder will do this only for specific domains (e.g. forwarding requests for Internet domains to an external DNS resolver managed by an ISP).

## NSLOOKUP

Since name resolution is a distributed service and involves caching, configuration errors can occur in various areas.

On Windows, the `ipconfig /all` command displays the FQDN of the local host. The `nslookup -Option Host DNSServer` can be used to troubleshoot DNS name resolution, where the `Host` is a host name/domain name/FQDN/IP address and the `DNSServer` is the IP of the resolver; if the latter is omitted, the default DNS server is used. Using `nslookup` without arguments or specifying only `DNSServer` starts the tool in interactive mode.

On Linux, use `hostname --fqdn`.

## DIG

The *Domain Information Groper* command (`dig`) queries DNS servers shipped with the ISC's BIND DNS[^1] server software.

The `dig` command can be run pointing to a specific DNS server, or just using the default resolver. By default, it will query the DNS root zone.

The command `dig host` will search for the address record for the host/domain/FQDN/PTR record for an IP.

> [!example]
> This command directs the resolve the request to a specific DNS server:
> 
> `dig @ns1.isp.example host`
> 
> Different records can be requested:
> 
> `dig @ns1.isp.example host all`
> `dig @ns1.isp.example host MX`

***

[^1]: [BIND 9 - ISC](https://www.isc.org/bind/)
