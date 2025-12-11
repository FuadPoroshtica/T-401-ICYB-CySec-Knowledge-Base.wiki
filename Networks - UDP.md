# UDP

The **User Datagram Protocol (UDP)** is a communication protocol used across the Internet for time-sensitive transmissions such as video playback or [[Networks - DNS|DNS]] lookups.

UDP is a connectionless protocol, meaning it does not establish a dedicated end-to-end connection before sending data.

This allows for faster data transmission but does not guarantee delivery, order, or error-checking.

UDP operates at the [[Networks - OSI Model - 4-Transport Layer|Transport Layer]] (Layer 4) of the [[Networks - OSI Model - OSI Model|OSI Model]], alongside [[Networks - TCP IP Model - TCP|TCP (Transmission Control Protocol)]].

It is often used in applications where speed is more critical than reliability, such as online gaming, live streaming, and voice over IP (VoIP).

UDP packets, known as datagrams, contain source and destination [[Systems & Plaforms - Port|ports]], length, and a checksum for error-checking.

Because of its low overhead, UDP is suitable for applications that require efficient transmission of small amounts of data without the need for acknowledgment or retransmission.

However, due to its lack of reliability features, UDP is not ideal for applications that require guaranteed delivery of data, such as file transfers or web browsing.

UDP is commonly used in conjunction with other protocols, such as the [[Networks - DNS|Domain Name System (DNS)]] and the [[Networks - DHCP|Dynamic Host Configuration Protocol (DHCP)]], to facilitate various network services.
