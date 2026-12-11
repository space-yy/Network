# Purpose Of IPv4 Address

Every packet sent across the internet has a source and destination IPv4 address. This information is required by networking devices to ensure the information gets to the destination and any replies are returned to the source.

## The IPv4 Address

A logical address that identifies a host/interface on an IP network

- The host needs an IPv4 address to communicate on the internet and almost all LANs today

- **Must be properly configured and unique**

    - In the ***LAN for local communication***
    - In the ***world for remote communication***

- Through this the host communicates with other devices on the internet

- An IPv4 address is assigned to the **NIC (Network Interface Card)** installed on the device

    - Examples of **end user devices** with NIC card are

        - Workstations
        - Servers
        - Network printers
        - IP phones
        - ***Router interfaces providing connection to an IP network***

- Some servers have several NICs, which can each have a separate IPv4 address

## Octet And Dotted Decimal Notation

- IPv4 addresses are 32-bit in length

- ### Binary Representation of an IPv4 Address

    - **11010001101001011100100000000001**

    - To make the address easier to read, divide the ***32 bits into four octets (8 bits each)***

        - **11010001.10100101.11001000.00000001**

    - #### Decimal Representation

    - We convert each octet into its decimal value for better readability

    - The above binary IPv4 becomes this dotted-decimal representation:

        - **209.165.200.1**
