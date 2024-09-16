# Web, File/Print & Database Services

## HyperText Transfer Protocol

Web technology uses *HyperText Transfer Protocol (HTTP)* to enable web browsers on clients to request resources from an HTTP server via TCP 80 (by default) and a *uniform resource locator (URL)*. The server acknowledges the request and either responds with the requested data or with an error message.

### HTTP Headers & Payload

Response and request formats are defined in the HTTP header, while the HTTP payload is typically used to server HyperText Markup Language (HTML) web pages. A web browser can interpret the tags in an HTML file to display text and other resources associated with the page.

HTTP also uses a forms mechanism (POST) that allows users to submit data from a client to the server. HTTP is nominally stateless and doesn't require preserving info about a client during a session. However, HTTP servers also support  scripting/programming features (web applications), preserve session info (cookies), and database integration. This makes the pages flexible and interactive but increases its attack surface and vulnerabilities.

### Web Servers

To run a website, it must be hosted on an HTTP server connected to the Internet. Sites may be self-hosted or hosted on a server/space on a server from an ISP. Common hosting packages include:

- *Dedicated server*: the ISP allocates a private server computer, which can be unmanaged or managed (with a cost)
- *Virtual Private Server (VPS)* - the ISP allocates a virtual machine (VM) on a physical server that remains isolated from other customer instances by the hypervisor
- *Cloud hosting* - the site is run on a cloud over several hardware computers to allow scalability in the event of a change in demand
- *Shared hosting* - the site is hosted within a private directory on a shared server; this can cause performance issues since all the sites are contending for the same set of resources

The main web server platforms are Apache, Microsoft Internet Information Server (IIS), and nginx.

## Secure Sockets Layers/Transport Layer Security

In standard HTTP, data is unencrypted and there is no client/server authentication. *Secure Sockets Layer (SSL)* and IETF standard *Transport Layer Security (TLS)* are used in the TCP/IP Application and Transport layers (OSI Session layer) to encrypt TCP connections. In HTTP, this becomes HTTP Secure (HTTPS), but SSL/TLS can be used with other TCP applications (FTP, POP3/IMAP, SMTP, LDAP). TLS can also be used with UDP and is referred to as Datagram Transport Layer Security (DTLS).

To implement HTTPS, a web server is installed with a digital certificate issued by a trusted certificate authority (CA). Assuming the client trusts the CA, the certificate uses encrypted data to prove the server's identity. This certificate consists of a public/private encryption key pair and a chosen cipher suite; the private key is known/kept only by the server, and the public key is given to clients via the digital certificate. The encrypted tunnel between the server and client cannot be decrypted without the private key, so a third party can't read or change communications even if they have the public key.

Encrypted traffic uses TCP 443 instead of TCP 80 (used for unencrypted traffic). Web browsers will open a secure session to a TLS supported server using a URL beginning with `https://` and a padlock icon. Sites can be configured to require HTTPS and reject or redirect plain HTTP requests.

## File Transfer Protocol

The *File Transfer Protocol (FTP)* allows the transfer of files to and from servers from a remote host. FTP is often used for administrative-level of file upload/download (HTTPS can offer file downloads) and must also be secured.

### Active Vs Passive FTP

TCP 21 is used to transfer only the commands and status information, and a separate dynamic client port `n` is chosen for the actual data transfer.

In active mode, the client send a `PORT` command with its chosen data connection port number (typically `n+1`). The server opens the data connection between that chose port on the client and TCP 20 on the server.

![[FTPActive.png]]

In passive mode, the client opens a data port and sends a `PASV` command to the server's control port. The server then opens a random high-number port and sends it to the client using a `PORT` command. The client then initiates the connection between the two ports.

![[FTPPassive.png]]

Active FTP can have configuration issues relating to client-side firewalls since the server is the one initializing the inbound connection. However, there is no way of predicting which port number will be used in passive mode, but not all servers/clients can operate in this mode. Firewalls on both ends should then support active FTP (stateful inspection firewalls). Additionally, the firewall should prevent the control port connection from timing out and in idle while the data connection is still in use.

### Trivial File Transfer Protocol

In *Trivial File Transfer Protocol (TFTP)*, a connectionless protocol is set up on UDP 69 (no guaranteed delivery). Only reading and writing (`GET` and `PUT`) of files are supported (there is no directory browsing, file deletion, or any features of FTP). TFTP is most commonly used by legacy network appliances (e.g. switches, routers, diskless workstations, and printers) to obtain configuration files and for backup/restore. However, TFTP has no security mechanisms and modern appliances are not as strained on resources; therefore, secure protocols are preferred instead.

## Secure File Transfer Protocol

In *Secure FTP (SFTP)*, the authentication and data transfer is encrypted using *Secure Shell (SSH)* on TCP 22. This allows regular FTP commands an data transfer to be send over the secure link without eavesdropping. The server must support SFTP and SSH.

FTP can also be secured using TLS by:

- *Explicit TLS (FTPES)* - uses `AUTH TLS` to upgrade an unsecure connection established on port 21 to protect authentication credentials. The data connection can also be encrypted using `PROT`.
- *Implicit TLS (FTPS)* - negotiates an SSL/TLS tunnel before exchanging any FTP commands, using secured port 990 for controls.

FTPS can be difficult to configure when there are firewalls in place, so FTPES is often preferred.

## File & Print Services

### Server Message Block

On Windows, the File/Print Sharing service is provided by the *Server Message Block (SMB)* protocol, which allows a host to share its directories/files and printers with other machines. SMB is supported on Unix/Linux and network attached storage (NAS) with Samba[^1] to allow Windows clients to access a Linux host like a Windows server.

On legacy networks, SMB is part of NetBIOS on TCP 139. If legacy support isn't needed, SMB can be run on TCP 445. SMB should only be used on local networks. Any traffic on NetBIOS ports (137-139) and TCP 445 should be blocked by a perimeter firewall.

SMB 3 supports message encryption that can be enabled on a file server or on a per-share basis; both the server and client must be using this version for encrypted sharing.

## Remote Print Protocols

A *printer* is the object that Windows sends output to, consisting of a spool directory, a printer driver, and configuration info. Printers can be connected via cables or wirelessly and have their own IP and FQDN. Hosts need to be able to connect to configure printers, send jobs, and receive status messages. This is implemented by:

- *Port 9100*: the standard TCP/IP port/AppSocket/JetDirect that establishes a connection to transfer Page Description Language (PDL, job data) and Printer Job Language (PJL, configuration/management data). The most common PDLs are PostScript (PS) and Printer Command Language (PCL). Most printers support bidirectional status messaging.
- *Internet Printing Protocol (IPP)*: a form of HTTP using TCP 631 that can be secured (IPPS) with better support for status messaging than just port 9100.
- *Web Services for Devices (WSD)/AirPrint* - allows print devices to advertise capabilities over the network for Windows and MacOS/iOS, using plug-and-play, bidirectional status messaging, and optionally secure connections.
- *Printer sharing* - the host connects to a printer using a local or network connection, then shares the printer object with other hosts via SMB. Print jobs and status messaging are send via the host that shared the printer.

## Database Services

Relational databases store info in tables with records (rows) and fields (columns), with relationships between fields created using keys to uniquely identify each record via *structured query language (SQL)*. SQL is used by several relational database management system (RDBMS) platforms by different vendors. RDBMS implements SQL as well as management tools and a GUI. Remote access protocols allow clients to connect to a database server over the network and allows replication (data synchronization) traffic to move between other database servers.

Different platforms use different TCP ports to distinguish it as an application service:

- Oracle SQL*Net - TCP1521
- Microsoft SQL Server - TCP 1433
- MySQL (open source) and MariaDB - TCP 3306
- PostgreSQL (open source) TCP 5432

Other ports can be used by RDBMS platforms for other functions.

By default, database ports are unsecure, but a RDBMS server can be secured with a TLS certificate and still use the same port. Either the server or client can be configured to require encryption and drop the connection if the security is not valid. Servers can be configured to refuse connections from clients without an installed and validated certificate.

NoSQL (not only SQL) databases use a variety of data formats (e.g. key-value pairs, wide columns (where rows do not have to have the same set of fields)) and are typically accessed using an application programming interface (API) over HTTPS. All RDBMS platforms support NoSQL datastores, and there are dedicated NoSQL platforms (e.g. MongoDB, DynamoDB by Amazon, CouchDB).

***

[^1]: [What is Samba?](https://www.samba.org/samba/what_is_samba.html)
