# The Routing Table

## Routing

- Routing is the process of forwarding packets towards their destination network

## Communication In Same Network

- When a source host wants to send information to another host
    - The host uses the subnet mask to check whether the destination IP address is on its own network
    - If true (same network) then
        - It looks for the destination MAC address in its ARP table
        - It directly forwards the message through the switch

## Communication Between Different Network

- When a source host wants to send information to another host
    - The host compares the destination network portion with its own, using the subnet mask
    - If different networks
        - It looks for router's MAC address in its ARP table
        - Forward the message to the router
        - The router receives the message
        - Remove the Layer 2 (MAC address) headers
        - Looks for the destination address in its Routing table to determine the network on which the destination host is located
        - Re-encapsulate the packet into a new frame
            - In the layer 2 source MAC address inserts its own MAC address
            - For the destination MAC address uses its ARP cache to determine the MAC address associated with the IP address
            - If the destination is directly connected, the router forwards the frame to the destination host. Otherwise it forwards towards the next hop

#### Note:

- In all cases we are assuming that whenever a device checks its ARP cache/table for an associated MAC address it already has that address mapped to the IPv4 address
- If not then it will have to send an ARP request

## Routing table Entries

- Routers use routing tables to forward traffic between networks
- Routing tables usually contain network prefixes, but can also contain individual host routes
- They mainly contain **destination networks and information about how to reach them**
- Routers use the routing tables to **determine which interface to use to forward a message to its intended destination**

#### Entries

- Routes can be directly connected, manually configured (static), or learned dynamically
    - Dynamically updated by info received from other networks
    - Manually entered by network administrator

- If the router has no matching route, including a default route, it drops the packet
    - To avoid this
        - An administrator can configure a default route for destinations without a more specific route

    - **Default Route:**
        - Interface through which the router forwards a packet containing an unknown destination IP network address
        - Usually connects to another router that can forward the packet towards its final destination network

## Default gateway

- When a host needs to send a message to a remote network, it must use the router
- The host includes the IP address of the destination host within the packet just like before
- However, when it encapsulates the packet into a frame, it uses the MAC address of the router as the destination for the frame. This way, the router will receive and accept the frame based on the MAC address

#### How does the source host determine the MAC address of the router?
- A host is given the IPv4 address of the router through the default gateway address configured in its TCP/IP settings
- The default gateway address is the address of the router interface connected to the same local network as the source host
- All hosts on the local network use the default gateway address to send messages to the router
- When the host knows the default gateway IPv4 address, it can use ARP to determine the MAC address
- The MAC address of the router is then placed in the frame, destined for another network

#### Note:
- It is important that the correct default gateway be configured on each host on the local network
- If no default gateway is configured in the host TCP/IP settings, or if the wrong default gateway is specified, messages addressed to hosts on remote networks cannot be delivered
