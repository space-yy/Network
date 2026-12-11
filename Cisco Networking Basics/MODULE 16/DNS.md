# Domain Name System

## DNS Servers

- Devices use IP addresses to route traffic, while people usually use domain names
- For example, a client wants to access (www.cisco.com)
    - The client asks a DNS server for the IP address of www.cisco.com
    - The DNS server looks up the address and returns it to the client
    - The host can now use that IP address to contact the web server

## Syntax Checker - The nslookup Command

- When you manually configure a device for network connectivity, we also include a DNS server address
- For home networks, this configuration is typically handled by DHCP running on the home router
- ISP provides the DNS server address to home router, and then the home router uses DHCP to send the configuration to all the devices connected to its network
- When we type the name for a website, such as www.cisco.com,
    - The DNS client running on your device first asks the DNS server for the IP address, such as 172.230.155.162
    - Then sends out your HTTP request

- Use `nslookup` to query DNS records, such as a domain name’s IP address
