# MAC And IP

## Destination On Same Network

- To send data to another host on the same local network, the sending host needs to know:
    - Destination MAC address → Layer 2 physical address (used for NIC-to-NIC delivery on the local link)
    - Destination IP address → Layer 3 logical address (used to deliver packets to the destination across IP networks)

- Layer 2 physical address is used to deliver the data link frame with the encapsulated IP packet from one NIC to another NIC on the same network
- If destination IP address is on the same network then destination MAC address will be of the destination device

## Destination On Remote Network

- If the destination IP is on another network, the destination MAC in the first frame belongs to the default gateway
- For example PC1 wants to send data to PC2 which is on a remote network

    - Destination addresses will include
        - MAC address of the router
        - IPv4 address of PC2

    - When the data reaches the router (Destination MAC address)

        - Router will **de-encapsulate the packet** and obtain the Layer 3 IP information by stripping the layer 2 information (MAC addresses)

        - Based on the IPv4 information it will determine
            - The **best way to forward the packet**
            - The next-hop device

        - **Encapsulate the packet** in a new data link frame for the outgoing link

- If the next device is not the destination device → The destination MAC address will be of that particular device

- If the next-hop device is the final destination → The destination MAC address will be that of the device Ethernet NIC

- How are the IP addresses of the IP packets in a data flow associated with the MAC addresses on each link along the path to the destination?

    - For IPv4 packets, this is done through a process called **Address Resolution Protocol (ARP)**
    - For IPv6 packets, the process is **ICMPv6 Neighbor Discovery (ND)**
