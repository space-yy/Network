# Network Boundaries

## Router As Gateways

- A router connects separate IP networks
- Each router interface connects to a separate network segment
- IPv4 address on a specific interface identifies which specific network is directly connected to that interface

#### Default gateway

- To reach another network, a host needs to know the **IP address of the local router interface (default gateway)**
- The default gateway can be configured in two ways:
    - By Static Configuration (Manually set on each host)
    - By DHCP (Automatically provided by DHCP)

#### DHCP Integration

- Home wireless routers are usually configured as DHCP servers for their LAN
- When wireless routers are configured to be DHCP servers, they provide
    - Router's own internal IPv4 address as **default gateway**
    - Individual IPv4 addresses For each client device
    - Appropriate subnet mask

---

## Routers As Boundaries Between Networks

- The wireless router serves as the boundary between the local internal network and the external internet.

#### Internal Network Structure

- The router connects local devices to an internal network through Ethernet or Wi-Fi
    - Uses private IP addresses
    - private IP addresses are not directly routable on the public internet
    - The default gateway (Router's IP) is usually the first available host address on the network

- Provides IP, subnet masks and default gateway addresses to clients either statically or through DHCP

#### External Network Connection

- Router serves as a DHCP client to the ISP
- Receives public IP address (routable on internet) from ISPs DHCP server
- This external address enables connectivity for all internal devices
