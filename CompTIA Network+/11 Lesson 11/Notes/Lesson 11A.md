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

Encrypted traffic uses TCP 443 instead of TCP 80 (used for unencrypted traffic). Web browsers will open a secure session to a TLS supported server using a URL beginning with `https://` and a padlock icon. Sites can be configured to require HTTPS and reject or redirect plain HTTP requests.s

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
