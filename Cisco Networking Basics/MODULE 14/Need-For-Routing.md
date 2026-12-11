# The Need For Routing

## Routing

- Routing is the process of choosing the best path to a destination

## Router

- A networking device that connects different Layer 3 IP networks

- **Switches use Layer 2 MAC address**
- **Routers use Layer 3 IP address**

- #### Forwarding Process

    - When a router receives a packet from a source
        - It removes the Ethernet frame to read the Layer 3 destination IP address
        - Anytime the network portion of source and destination does not match (destination is located on different subnet or network)
            - A router must forward the message
            - For example, If a **host on the network** wants to send a message to a **host on the network 5.5.5.0**
                - The router will **receive** the packet
                - **De-encapsulate** it to reads the destination IP address
                - Looks for the address in its **routing table**
                - **Re-encapsulate** the packet back into a new frame
                - **Forward** the message to its destination

- #### Note:
    - **Layer 2 switches make forwarding decisions using MAC addresses**
