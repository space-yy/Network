# IPv4 Unicast, Broadcast and Multicast

- **The source IP address is normally a unicast address (there are special cases, e.g., DHCP using 0.0.0.0)**
- **Destination IP address can be**
    - ***Unicast***
    - ***Broadcast***
    - ***Multicast***

## IPv4 Unicast

- Unicast is when one device sends a message to another device (**one-to-one communication**)
- The destination IP address is a unicast address (message goes to a single recipient)

- #### Range Of Unicast Host Addresses

    - **1.1.1.1 - 223.255.255.255**
    - However this range also includes some reserved special purpose addresses

## IPv4 Broadcast

- The destination is a subnet’s broadcast address (e.g., 172.16.4.255/24) or the limited broadcast address **255.255.255.255**
- **One-to-all communication**
- **IPv4** uses broadcast packets, however **IPv6 does not possess broadcast packets**

- ### Types Of Broadcasts

    - #### Directed Broadcast
        - Targets a specific network broadcast address
        - For example, a host on the 172.16.4.0/24 network sends a packet to 172.16.4.255

    - #### Limited Broadcast
        - Used to reach devices on the same local network
        - A limited broadcast is sent to 255.255.255.255

- ***By default, routers do not forward broadcasts.***

---

## IPv4 Multicast

- Multicast sends messages to a selected group of hosts
- IPv4 multicast addresses have a range from **224.0.0.0 to 239.255.255.255**
- Multicast is addressed to a group. Devices subscribed to that group process the traffic; network forwarding depends on multicast configuration
- ***Hosts that receive particular multicast packets are called multicast clients.***
- ***The multicast clients use services requested by a client program to subscribe to the multicast group.***

- When an IPv4 host subscribes to a multicast group
    - The host processes packets addressed to this multicast address
    - Packets addressed to its uniquely allocated unicast address

- Routing protocols such as **OSPF use multicast transmissions**
    - For example, routers enabled with OSPF communicate with each other using the reserved OSPF multicast address **224.0.0.5**
    - Only devices enabled with OSPF will process these packets with 224.0.0.5 as the destination IPv4 address
    - All other devices will ignore these packets.
