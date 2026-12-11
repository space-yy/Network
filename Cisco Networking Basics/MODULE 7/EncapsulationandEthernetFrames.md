# Encapsulation And Ethernet Frames

- Ethernet technology commonly used in LAN
- Devices access the Ethernet LAN through **Network Interface Card (NIC)**
- Ethernet is for Network Interface Card to Network Interface Card on the same network
- Ethernet NICs normally have a factory-assigned **Media Access Control (MAC) address**, which can also be changed or overridden in software

## Encapsulation

- Wrapping data with the protocol information needed before it is sent over the network

- At the data link layer, the message is encapsulated in a format called a frame

- **Format and content of frame** are determined by
    - The type of message sent
    - The channel over which it is communicated

## Ethernet Frame

- An ethernet frame is a data packet on OSI layer 2 (Data Link layer) used to carry data across a local Ethernet network (LAN)
- It wraps the data with headers and trailers for delivery

- #### De Encapsulation
    - Reversing encapsulation to extract the original data

### Structure

| Ethernet field | Size |
| --- | ---: |
| Preamble | 7 bytes |
| Start Frame Delimiter | 1 byte |
| Destination MAC address | 6 bytes |
| Source MAC address | 6 bytes |
| Length/Type | 2 bytes |
| Data (payload) | 46–1500 bytes |
| Frame Check Sequence (CRC) | 4 bytes |

- The Ethernet header is 14 bytes (destination MAC, source MAC and Length/Type).

- #### Preamble
    - Helps the sender and receiver synchronize their signals

- #### Start Frame Delimiter
    - Indicates to the destination NIC that actual information is to be started after this
    - Marks start of actual frame

- #### Destination MAC Address
    - MAC address of the destination NIC on that network

- #### Source MAC Address
    - MAC address of the source NIC on that network

- #### Length/Type
    - This can be
        - Either the size of data
        - Or the type of data (like IPv4 data packet or IPv6 data packet)

- #### Data
    - Actual encapsulated data (IPv4 packet Or IPv6 packet) with protocols attached (TCP, HTTP etc..)

- #### Frame Check Sequence
    - To check if there were any errors during data transmission

IP is responsible for sending a message from message source to the destination over one or more networks
