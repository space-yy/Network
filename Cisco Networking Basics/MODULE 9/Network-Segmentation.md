# Network Segmentation

## Broadcast Domains And Segmentation

- Just like an email sent to everyone at your school or work, a broadcast in networking is a message sent to all devices on a local network (LAN)

- Useful when the sender does not yet know the exact recipient

- In an Ethernet LAN, devices use broadcasts and the Address Resolution Protocol (ARP) to locate other devices

- #### Address Resolution Protocol (ARP)

    - Sent when a device knows the IPv4 address but needs the MAC address

    - ARP sends a Layer 2 broadcast to a known IPv4 address to discover the MAC address of that device

- #### Dynamic Host Configuration Protocol (DHCP)

    - Used when a new device connects and needs an IPv4 address

    - Sends broadcast on a local network to locate a DHCP server

- Switches propagate broadcasts out all interfaces except the interface on which it was received

- Routers do not propagate broadcasts

- When a router receives a broadcast, it does not forward it out other interfaces

## Problems With Large Broadcast Domains

- #### Broadcast Domain
    - The part of a network in which a broadcast can reach all devices

- In a large LAN (e.g., 400 users in LAN 1), all hosts share the same broadcast domain

- **Issue: Broadcast and ARP requests are received and processed by all devices**

    - This leads to:
        - Slower network performance
        - Increased CPU load on devices

- **Solution: To split the network into smaller broadcast domains through Subnetting**

- **Subnetting**
    - Divides one large IP network into smaller networks, called subnets
    - Subnets can be placed in separate VLANs or routed networks to create separate broadcast domains

## Reasons For Subnetting Networks

- Subnetting
    - Reduce overall network traffic
    - Improves network performance
    - Enables administrator to implement security policies
    - Reduces the number of devices affected by abnormal broadcast traffic due to misconfigurations, hardware/software problems, or malicious intent

- #### Different ways to group devices into subnets

    - **Location:**
    - **Group or Function**
    - **Device Type**
