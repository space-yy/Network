# Network Address Translation

## NAT Definition

- NAT (Network Address Translation) translates private addresses into addresses that can be routed on the internet
- With NAT, a private (local) source IPv4 address is translated to a public (global) address. The process is reversed for incoming packets
- The wireless router is able to translate many internal IPv4 addresses to the same public address, by using NAT

## Working Of NAT

- The router keeps a translation table that maps internal and external addresses
- For example, a host with IP address **(192.168.5.1)** is represented on the internet by a public IP **(200.100.58.50)**

    - Host sends a message to an external server
    - The **private IP (192.168.5.1)** travels up to the router
    - Router then uses the above table to translate this to **public IP (200.100.58.50)**
    - The destination server will receive the Public address
    - When the server replies, it uses the public IP as the destination address
    - The public IP will then be translated back to private IP at the router and will reach the desired destination
