# IPv4 ISSUES

## Need For IPv6

- ### IPv6
    - 128-bit address space, with about 340 undecillion possible addresses
    - **Internet Control Message Protocol Version 6 (ICMPv6)** includes **address resolution and address autoconfiguration** not found in ICMPv4

- The five RIRs have largely depleted their regular IPv4 address pools

- NAT and private addresses helped slow down IPv4 address exhaustion

- NAT can create problems for certain applications, add delay and make direct peer-to-peer connections more difficult

- Mobile providers have been leading the way to IPv6 transition

## Internet Of Things (IoT)

- IoT refers to the network of physical objects (thing) that:

    - Have sensors, software, or embedded electronics
    - Can collect and exchange data over the internet
    - Operate autonomously or in coordination with other systems

- With an increasing internet population by the induction of IoT devices, a limited IPv4 address space, issues with NAT and the IoT, the transition to IPv6 has become necessary

## IPv4 And IPv6 Coexistence

- There is no specific date to move to IPv6
- IPv4 and IPv6 can coexist while networks gradually transition to IPv6
- The IETF has created various protocols and tools to help network administrators migrate their networks to IPv6
- The migration techniques can be divided into three categories:

    - #### Dual Stack
        - Allows IPv4 and IPv6 to exist in the same network segment
        - Dual stack devices run both of them simultaneously
        - Known as native IPv6
            - The customer network has an IPv6 connection to their ISP
            - Able to access content found on the internet over IPv6

    - #### Tunneling
        - A method for carrying an IPv6 packet through an IPv4 network
        - IPv6 packet is encapsulated inside an IPv4 packet, similar to other types of data

    - #### Translation
        - Network Address Translation 64 (NAT 64) allows IPv6 enabled devices to communicate with IPv4 enabled devices
        - Uses a translation technique similar to NAT for IPv4
        - IPv6 packet translated to IPv4 packet
        - IPv4 packet translated to IPv6 packet

## Note:
- Tunneling and translation are for transitioning to native IPv6 and should only be used where needed
- The goal should be native IPv6 communications from the source to the destination
