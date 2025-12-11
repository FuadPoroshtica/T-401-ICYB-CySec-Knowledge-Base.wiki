# DHCP

The **Dynamic Host Configuration Protocol (DHCP)** is a network management protocol used to automate the process of configuring devices on [[Networks - TCP IP Model - IP|IP]] networks.

DHCP allows devices to automatically receive [[Networks - TCP IP Model - IP|IP]] addresses and other network configuration parameters, such as subnet masks, default gateways, and [[Networks - DNS|DNS]] server addresses, from a DHCP server.

This eliminates the need for manual configuration of network settings on each device, making it easier to manage large networks.

When a device connects to a network, it sends a DHCPDISCOVER message to locate a DHCP server.

The DHCP server responds with a DHCPOFFER message, which includes an available [[Networks - TCP IP Model - IP|IP]] address and other configuration parameters.

The device then sends a DHCPREQUEST message to request the offered [[Networks - TCP IP Model - IP|IP]] address, and the DHCP server responds with a DHCPACK message to confirm the assignment.

The assigned [[Networks - TCP IP Model - IP|IP]] address is typically leased for a specific period, after which the device must renew the lease to continue using the address.

DHCP operates using the [[Networks - UDP|User Datagram Protocol (UDP)]] at the [[Networks - OSI Model - 4-Transport Layer|Transport Layer]] (Layer 4) of the [[Networks - OSI Model - OSI Model|OSI Model]].

It uses [[Networks - UDP|UDP]] [[Systems & Plaforms - Port|Port]] 67 for DHCP server communication and [[Networks - UDP|UDP]] [[Systems & Plaforms - Port|Port]] 68 for DHCP client communication.

DHCP is widely used in both home and enterprise networks to simplify network administration and ensure efficient allocation of [[Networks - TCP IP Model - IP|IP]] addresses.
