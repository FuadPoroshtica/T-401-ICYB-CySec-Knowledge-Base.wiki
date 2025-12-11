# 7-Application Layer

The **Application Layer** is the seventh and highest layer in the [[Networks - OSI Model - OSI Model|OSI Model]] of computer networking. It is responsible for providing network services directly to end-user applications. The Application Layer facilitates communication between software applications and the underlying network, enabling users to access network resources and serThe AppThe Application Layer encompasses a wide range of protocols and services, including [[Networks - Transfer Protocols - HTTP|HTTP]] for web browsing, [[Networks - Transfer Protocols - FTP|FTP]] for file transfers, [[Networks - Transfer Protocols - SMTP|SMTP]] for email communication, and [[Networks - DNS|DNS]] for domain name resolution.

The Application Layer also handles various functions such as resource sharing, remote file access, and network management. It provides an interface for applications to interact with the network, allowing users to perform tasks such as sending emails, browsing the web, and transferring files.

The Application Layer works closely with the [[Networks - OSI Model - 6-Presentation Layer|Presentation Layer]] to ensure that data is properly formatted and presented to the user.

## The Web: HTTP vs. HTTPS
**HTTP (Port 80)**:
- Request/response protocol. (GET, POST, PUT, DELETE, ...)
- Stateless (each request is independent), cleartext (no encryption).
- Risk: Everything is visible to anyone who can intercept the traffic (e.g., passwords, cookies, personal data).
- Vulnerabilities: Anyone on the network path (in the same Wi-Fi or [[Networks - LAN|LAN]]) can eavesdrop (packet sniffing).

**HTTPS (Port 443)**:
- HTTP inside a [[Networks - TLS|TLS (Transport Layer Security)]] tunnel.
- Security: Encryption, integrity, authentication.
- Prevents listening in, but also Man-in-the-Middle attacks (if the attacker can’t get a valid certificate).
- Certificates: Issued by Certificate Authorities (CAs) to verify the identity of websites and enable secure connections.
