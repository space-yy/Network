# DHCPv4 Configuration

- Host sends a DHCP Discover message
- Server responds with a DHCP Offer
- Host sends back a DHCP Request
- Server confirms with a DHCP Acknowledgement (ACK)

- #### DHCP Discover
    - Broadcast packet
    - Destination MAC address: FF:FF:FF:FF:FF:FF (broadcast)

- #### DHCP Offer
    - Contains IP address
    - Subnet mask
    - Default gateway address

- #### DHCP Request
    - The host requests the address offered by the DHCP server

- #### DHCP Acknowledge
    - The server confirms the lease to the host
    - Records/confirms the IP address lease for the client
