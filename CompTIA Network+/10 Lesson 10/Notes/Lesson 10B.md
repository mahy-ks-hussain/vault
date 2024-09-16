# Name Resolution Services

## Host Names & Fully Qualified Domain Names

A *host name* is assigned to a computer by the administrator during OS install; the host name needs to be unique on the local network. To prevent duplicate host names on the Internet, *Fully Qualified Domain Names (FQDNs)* provide unique identities for hosts on a given network. An FQDN is made up of the host name and domain suffix. The domain suffix can include the top-level domain (TLD) as well as subdomains in between. The trailing period is the root of the hierarchy.

A domain name must be registered with a registrar to ensure that it is unique in a TLD; once it is registered, it cannot be used by another organization. However, the same domain name can be registered in different TLDs (e.g. `.com` and `.uk`). Since many hosts can exist in a domain, FQDNs must follow these rules:

- The host name must be unique within the domain
- The total length of an FQDN cannot be longer than 253 characters, with each label (names between periods) no more than 63 characters (excluding the periods)
- A DNS label should use letter, digit, and hyphens characters only, and should not start with a hyphen or contain punctuation such as periods or forward slashes
- DNS labels are not case-sensitive
- Any other rules enforced by specific registries

## Domain Name System

The *Domain Name System (DNS)* is a global hierarchy of distributed name server databases with info on domains and hosts within. 

The top of the DNS hierarchy is a null label root; there are 13 root level servers (A to M).

After the root, there are top-level domains (TLDs):

- Generic (e.g. `.com`, `.org`, `.info`, `.biz`)
- Sponsored (e.g. `.gov`, `.edu`)
- Country code (e.g. `.uk`, `.ca`, `.de`)

ICANN operates and maintains the DNS and generic TLDs, while country codes are typically managed by government organizations.

Information about a domain can be found by tracing records from the root downwards. No single server has complete information about all domains; records within the DNS indicate where an authoritative name server for missing info is found.

An FQDN follows this hierarchy by going from most specific (host's resource record with `name:IP`) to least specific (TLD followed by the root), left to right.

![[DNSHierarchy.png]]

## Name Resolution Using DNS

Name resolution starts when a user presents an FQDN (typically in a web address) to an application (e.g. web browser). The client application (i.e. stub resolver) checks its local cache for the mapping; if not found, it forwards the query to its local name server(s), whose IP addresses are typically set up in TCP/IP settings.

Queries between name servers are done as *iterative lookups*, where a name server responds to a query with either the requested record or the address of an authoritative name server at a lower level in the hierarchy. There are no additional queries to locate unavailable information.

If the queried server is not authoritative, a *recursive lookup* is done instead, where it queries other name servers until the requested record is found or times out. The name servers configured in TCP/IP settings accept recursive queries.

![[DNSNameResolution.png]]

> [!info]
> A DNS server can be configured to only do recursive querying (a resolver), only maintain zone records, or both. These are roles are typically split, especially for servers open to the Internet. Most Internet-accessible DNS servers disable recursive queries; those that are recursive resolvers are typically only accessible by authorized clients (e.g. an ISP's subscribers, private LAN clients).

## Resource Record Types

DNS zones contain numerous *resource records* that allow a name server to resolve queries for hosted names/services into IP addresses. Resource records can be created/updated statically (i.e. manually) or can be dynamically generated from client/server info.

The *SOA (Start of Authority)* record identifies the *authoritative name server* that maintains complete resource records for the zone. The primary name server can be used to modify records, and the SOA includes contact and version control info.

*Name Server (NS)* records identify authoritative DNS name servers for a given zone. Most zones are configured with primary and secondary (read-only) name servers for redundancy and load balancing.

## Host Address & Canonical Name Records

An *address (A)* record is used to resolve a host name to an IPv4 address, while an *AAAA record* resolves to an IPv6 address.

> [!info]
> Since DNS uses UDP 53, which has a maximum packet size of 512 bytes, by default, packets can become fragmented, which can then be blocked by firewalls if not configured.

A *Canonical Name (CNAME or alias) record* is used to configure an alias for an existing A or AAAA record; CNAME records can also make DNS administration easier (e.g. redirecting an alias to a different host during downtime). Multiple different named resource records can refer to the same IP, and vice versa for load balancing.

> [!info]
> There are no mechanisms to prevent configuration multiple address records to point different host names to the same IP address; using CNAME records is a better practice. It is also possible to configure multiple A/AAAA records with the same host name but different IP addresses, which is usually done for basic load balancing (i.e. round robin DNS).

## Main Exchange, Service, & Text Records

A *Mail Exchange (MX) record* is used to identify an email server for a domain; there are typically multiple servers for redundancy in a network, and each will have an MX record with a preference value (lower number is more preferred). Hosts identified in an MX record must have an associated A/AAAA record and must not point to a CNAME record.

A *Service (SRV) record* contains a service's name and port for a given hosted application (e.g. VoIP and media servers) as well as a priority value. SRV records are used to maintain Active Directory (e.g. clients locating domain controllers).

A *Text (TXT) record* holds free-form text to support other services, such as for *Sender Policy Framework (SPF) records* (list of IPs/server names allowed to send email from a given domain and to combat sending spam mail) and *DomainKeys Identified Mail (DKIM)* (allowing the receipt of emails from a given source to help prevent spam and spoofing, including the use of encrypted signatures to verify the originating domain).

## Pointer Records

A DNS server can have two types of zones:

- Forward lookup: contains NS, MX, SRV, TXT, CNAME, A, AAAA resource records
- Reverse lookup (i.e. *Reverse DNS*): returns the host name associated with a given IP address, stored as a *Pointer (PTR) record*.

Reverse DNS querying uses a special domain names by the first three octets of an IPv4 address in reverse order and appended with `in-addr.arpa`. The name server is configured with a reverse lookup zone that contains PTR records consisting of the final octet of each host record. For IPv6, each of the 32 hex characters is reversed as subdomains and  appended with `ip6.arpa`.

> [!example]
> The reverse lookup for a host record with the IP address `198.51.100.1` would be:
> `1.100.51.198.in-addr.arpa`
> 
> The IPv6 address `2001:0db8:0000:0000:0bcd:abcd:ef12:1234` would be:
> `4.3.2.1.2.1.f.e.d.c.b.a.d.c.b.0.0.0.0.0.0.0.0.8.b.d.1.0.0.2.ip6.arpa`

Reverse lookup zones are not mandatory and are commonly omitted from DNS servers to prevent hackers from discovering interesting devices by working through the IP address range.

***
