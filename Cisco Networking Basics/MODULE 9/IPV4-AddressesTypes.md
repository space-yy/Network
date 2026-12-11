# Types Of IPv4 Addresses

## Public IPv4 Addresses

- Can be routed across the public internet
- Assigned by ISPs
- Unique globally
- Used for internet facing devices

## Private IPv4 Addresses

- Not publicly routable on the internet
- Used by organisations to assign IPv4 addresses to internal hosts
- Can be reused by different organisations
- Introduced in the mid-1990s to help conserve IPv4 address space

---

| Private network (RFC 1918) | Address range |
| --- | --- |
| `10.0.0.0/8` | `10.0.0.0 – 10.255.255.255` |
| `172.16.0.0/12` | `172.16.0.0 – 172.31.255.255` |
| `192.168.0.0/16` | `192.168.0.0 – 192.168.255.255` |

---

**Notes:**
- The long term solution for IPv4 address depletion was IPv6
- Private addresses are defined in **RFC 1918** and sometimes referred as RFC 1918 address space

## Routing To The Internet

- Private addresses are not routable across the internet
- So if a host with private address sends a message to a public address then
    - Packet with private IPv4 address must be filtered (discarded)
    - Or translated to a Public IPv4 address before forwarding the packet to an ISP
        - **NAT (Network Address Translation)** converts these private addresses to public addresses on the router

## Special Use IPv4 Addresses

- ### Loopback Addresses
    - These are special addresses used by a host to direct traffic to itself
    - For example, the ping command is commonly used to test connections to other hosts
    - You can also use the ping command to test if the IP configuration on your own device
    - **127.0.0.0 /8 or 127.0.0.1 to 127.255.255.254**
    - Usually written as **127.0.0.1**

- ### Link Local Addresses
    - Assigned automatically by Windows clients when they cannot obtain an IP from a DHCP server or other configuration methods
    - **169.254.0.0 /16 or 169.254.0.1 to 169.254.255.254**
    - Also known as **Automatic private IP Addressing (APIPA)**
    - Can be used in a peer-to-peer connection but are not commonly used for this purpose.

## Legacy Classful Addressing

- IPv4 Addresses assigned using **RFC 790**
- Customers were allocated network addresses based on one of three classes **A, B or C**
- The RFC divided the unicast ranges into specific classes as follows:

    - #### Class A (0.0.0.0/8 to 127.0.0.0/8)
        - Designed to support large networks with more than 16 million hosts
        - Used prefix /8
            - First octet → **Network part**
            - Remaining octet → **Host part** (more than 16 million host addresses per network)
            - **In simple terms, they had subnet mask : 255.0.0.0**

    - #### Class B (128.0.0.0 /16 - 191.255.0.0 /16)
        - For medium to large networks
        - Up to 65,000 host addresses
        - Used prefix /16
            - First and second octet → **Network part**
            - Remaining two octets → **Host part**
            - **Subnet mask: 255.255.0.0**

    - #### Class C (192.0.0.0 /24 - 223.255.255.0 /24)
        - For small networks
        - Up to 254 hosts
        - Used prefix /24
            - First three octets → **Network part**
            - Last Octet → **Host part**
            - **subnet mask: 255.255.255.0**

    - #### Note: There is also a Class D multicast block from 224.0.0.0 to 239.255.255.255 and a Class E reserved block from 240.0.0.0 to 255.255.255.255 (includes special-use addresses).

- In the mid-1990s, with the introduction of the World Wide Web (WWW)
    - Classful addressing was deprecated to more efficiently allocate the limited IPv4 address space
    - Classless addressing replaced the old classful system
    - Classless addressing ignores the rules of classes (A, B, C)
    - Public IPv4 network addresses (network addresses and subnet masks) are allocated based on the number of addresses that can be justified.

## Assignment Of IP Addresses

- IPv4 and IPv6 address allocation is coordinated by the **Internet Assigned Numbers Authority (IANA)**
- IANA manages and allocates blocks of IP addresses to **Regional Internet Registries (RIRs)**
- RIRs are responsible for allocating IP addresses to ISPs who provide IPv4 address blocks to organizations and smaller ISPs
- Organizations can also get their addresses directly from an RIR (subject to the policies of that RIR).

- #### Regional Internet Registries

    - **AfriNIC (African Network Information Center)** → Africa Region
    - **APNIC (Asia Pacific Network Information Center)** → Asia / Pacific Region
    - **ARIN (American Registry For Internet Numbers)** → North America Region
    - **LACNIC (Regional Latin - America And Carribean IP address Registry)** → Latin America and some Carribean Islands
    - **RIPE NCC (Réseaux IP Européens Network Coordination Centre)** → Europe, the Middle East, and Central Asia
