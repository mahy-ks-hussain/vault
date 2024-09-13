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
