# Network Management Services

## Secure Shell Servers & Terminal Emulators

A *terminal emulator* is software that replicates TTY (teletype) input and output functionality. Terminal emulators can support multiple types of shells, and remote emulators can connect to the shell of a different host on a network.

*Secure Shell (SSH)* is the main way to secure remote access to Unix/Linux servers and most other networked appliances. SSH can also be used as the secure file transfer protocol (SFTP). There are many commercial and open source SSH servers and terminal emulators on all major Network OSes. SSH uses TCP 22 by default.

### SSH Host Key

An SSH server is identified by a public/private key pair (host key). Mapping of host names to public keys can be kept manually by each SSH client or by enterprise software products.

> [!warning]
> A host key must be regenerated if any compromise is suspected, so as to prevent the attacker from spoofing as that host.
> If a user's access permissions have been revoked, public keys must be deleted.

### SSH Client Authentication

The server’s host key is used to set up a secure channel for the client to submit authentication credentials. These methods can be enabled or disabled on a server:

- *Username/password* - credentials are verified by the SSH server against a local user database or via network authentication server
- *Public key authentication* -  

