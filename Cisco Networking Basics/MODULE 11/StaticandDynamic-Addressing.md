# Static And Dynamic Addressing

- IPv4 addresses can be assigned either statically or dynamically

## Static IPv4 Address Assignment

- The network administrator manually enters the host’s network settings, including:
    - **IP address:** → This identifies the host on the network
    - **subnet mask:** → Used to identify the network on which the host is connected
    - **default gateway:** → Used to identify the device that host uses to access the internet or any remote network

- #### Advantages
    - Useful for devices that need to be reachable by other clients on the network
        - Their IP address should stay the same
        - For example, printers, servers, other networking devices

    - Provide **increased control of networking resources**

- #### Disadvantages
    - **Time consuming** to enter information on each host
    - Important to maintain an accurate list of which IPv4 addresses are assigned to which devices as these are permanent addresses and are not normally reused
    - During static addressing the host only performs basic error checks on the IPv4 address increasing chances of errors

## Dynamic IPv4 Address Assignment

- Automatically assigns IPv4 addresses to hosts
- Uses Dynamic Host Configuration Protocol (DHCP)
- The address is leased for a set period rather than assigned permanently
- The address can return to the pool when the lease expires or the client releases it
    - Helpful with mobile users that come and go on a network

## DHCP Servers

- When you enter a cafe or airport with a wireless hotspot, DHCP makes it possible for you to connect to the internet
    - Your laptop DHCP client contacts the local DHCP server via a wireless connection
    - DHCP server assigns an IPv4 address to your laptop

- A device can be a DHCP server as long as it is running the DHCP service software

- In most medium to large networks → DHCP server is a dedicated PC - based server

- In home networks
    - DHCP server may be located at an ISP
    - A host on the home network receives its IPv4 configuration directly from the ISP

- For wireless routers → Router serves as both the DHCP client and server
    - The wireless router acts as a client to receive its IPv4 configuration from the ISP
    - Then acts as a DHCP server for internal hosts on the local network
    - The router receives the public IPv4 address from the ISP, and in its role as a DHCP server, it distributes private addresses to internal hosts
