# A Network Router
- Routers forward packets between (local) networks.
- (Unlike [[Networks - Network hardware - Switch|Switches]], routers operate at Layer 3 ([[Networks - OSI Model - 3-Network Layer|Network Layer]]) of the [[Networks - OSI Model - OSI Model|OSI Model]].)
- The difference between a [[Networks - Network hardware - Switch|Switch]] and a router is that a [[Networks - Network hardware - Switch|Switch]] connects devices within the same network, while a router connects *different* networks together.

**Home router:**
A home router is actually much more than just a router. It typically combines multiple functions:
- [[Networks - Network hardware - Switch|Switch]].
- Wireless access point (for Wi-Fi).
- Router.
- NAT (Network Address Translation).
    - NAT is for sharing a *single* public [[Networks - TCP IP Model - IP|IP]] address among *multiple* devices on a local network. What it does is that it translates the private [[Networks - TCP IP Model - IP|IP]] addresses of devices on the local network to the public [[Networks - TCP IP Model - IP|IP]] address when they access the internet, and vice versa for incoming traffic.
- [[Defense & Control - Firewall|Firewall]] (basic security features).

**Backbone routers:**
- These are high-capacity routers that form the core of the internet.
- They are things that ISPs use to connect to each other. Like they can be used for a whole country or region.
