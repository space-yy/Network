# Port Numbers

## Transport Layer Port Number

- TCP and UDP port numbers allow a device to use several services at the same time
- Port numbers below 1024 are called well known ports
    - For example,
        - 80 → Web Server
        - 21 → FTP
        - 25 → Mail Server
    - Well-known ports are automatically identified by the client
- Ports enable us to run many different services on the web server
- Host ports for TCP/UDP are dynamically assigned above 1024
- For example, A client wants to access a web server
    - The client selects a temporary TCP source port
    - At Transport Layer
        - Destination port → 80 (Web Server)
        - Source port → 5305 (Randomly assigned)
    - The web server gives response back
        - Destination port → 5305
        - Source port → 80

#### Ports

- A port is a number used at the transport layer to identify services and keep track of conversations
- TCP and UDP headers contain both source and destination ports
- When a message is delivered using either TCP or UDP, the protocols and services requested are identified by a port number

---

| Application | Transport protocol | Destination port |
| --- | --- | ---: |
| HTTP | TCP | 80 |
| SMTP | TCP | 25 |
| DNS | UDP (example) | 53 |

- The transport layer uses port numbers to identify the application. TCP/UDP data is carried inside IP packets and sent through the network access layer to the other device.

---

## TCP And UDP Port Number

- Ports are assigned and managed by **Internet Assigned Numbers Authority (IANA)**
- Port numbers range from 0 to 65,535 and can be divided into three categories
    - **Well Known ports:**
        - Ports associated with common network applications
        - Ports: 0 to 1023 (port 0 is reserved)

    - **Registered Ports:**
        - Used by organisation to register specific application like IM applications
        - Ports: 1024 to 49151

    - **Private Ports:**
        - Often used as source ports
        - Can be used by any application
        - Ports: 49152 to 65535

- Some applications may use both TCP and UDP. For example, DNS uses UDP when clients send requests to a DNS server
- DNS can also use TCP, for example for zone transfers or when a UDP response is too large

## Socket Pairs

- The source and destination ports are placed within the segment
- Transport layer data is then encapsulated inside an IP packet
- The IP packet contains the IP address of the source and destination
- The combination of the source IP address and source port number, or the destination IP address and destination port number is known as a socket

## Netstat Command

- Netstat command displays
    - The protocols in use
    - The local address and port numbers
    - The foreign address and port numbers
    - The connection state

- By default, the netstat command will attempt to resolve IP addresses to domain names and port numbers to well-known applications
- The -n option can be used to display IP addresses and port numbers in their numerical form
