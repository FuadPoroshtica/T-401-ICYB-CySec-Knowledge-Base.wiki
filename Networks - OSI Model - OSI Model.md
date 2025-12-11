# OSI Model

The most common model is the OSI (Open Systems Interconnection) model, which has seven layers:

1. **[[Networks - OSI Model - 1-Physical Layer|Physical Layer]] (Layer 1):** Deals with the physical connection between devices, including cables, [[Networks - Network hardware - Switch|Switches]], and other hardware.
2. **[[Networks - OSI Model - 2-Data Link Layer|Data Link Layer]] (Layer 2):** Responsible for node-to-node (a node here is a device or a point of connection in a network) data transfer and error detection/correction. (E.g., Ethernet, [[Networks - MAC|MAC]] addresses.)
3. **[[Networks - OSI Model - 3-Network Layer|Network Layer]] (Layer 3):** Manages data routing and forwarding between different networks. (E.g., [[Networks - TCP IP Model - IP|IP]] addresses, [[Networks - Network hardware - Router|routers]].) Basically, connections that are *more* than one hop away.
4. **[[Networks - OSI Model - 4-Transport Layer|Transport Layer]] (Layer 4):** Ensures reliable data transfer between end devices. (E.g., [[Networks - TCP IP Model - TCP|TCP]], [[Networks - UDP|UDP]].). It essentially manages end-to-end communication. Ensuring that data is delivered error-free, in sequence, and with no losses or duplications.
5. **[[Networks - OSI Model - 5-Session Layer|Session Layer]] (Layer 5):** Manages sessions or connections between applications. Establishes, maintains, and terminates connections. (E.g., APIs, sockets.)
6. **[[Networks - OSI Model - 6-Presentation Layer|Presentation Layer]] (Layer 6):** Translates data formats between the application and the network. Handles data encryption, compression, and translation. (E.g., SSL/[[Networks - TLS|TLS]], data encoding.)
7. **[[Networks - OSI Model - 7-Application Layer|Application Layer]] (Layer 7):** Provides network services directly to end-user applications. (E.g., [[Networks - Transfer Protocols - HTTP|HTTP]], [[Networks - Transfer Protocols - FTP|FTP]], [[Networks - Transfer Protocols - SMTP|SMTP]].). Services like web browsing, email, file transfer, etc.
