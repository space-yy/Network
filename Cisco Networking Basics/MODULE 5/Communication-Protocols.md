# Communication Protocols

### **Protocols** → Rules that govern how devices communicate.

Three things are essential for communication
- Method
    - Before communicating, both sides agree on the method to use

- Language
    - Both sides also need to agree on a language

- Confirmation
    - Communication is successful when the intended message is received and, where required, confirmed

## Why Protocols Matter?

- For devices to communicate together in a network they must share the same protocols (Like for example, in a room full of people they must speak the same language to communicate).

- In both wired and wireless environment a local network is defined as an area in which all hosts share the same protocol

### Aspects Of Communication Over Local Network

- #### Message Format
    - A message must follow a specific format before it is sent
    - Message format depends on
        - Type of message
        - Channel used for delivery of message

- #### Message Size
    - Protocols define how large each piece of data can be
    - Often longer messages are broken into smaller pieces to ensure reliable delivery

- #### Timing
    - Many network communication functions are dependent on timing
    - Timing also determines the speed at which bits are transmitted across the network
    - The timing affects
        - When an individual host can send data
        - Total amount of data that can be sent in one transmission

- #### Encoding
    - The sending host first converts the message into bits
    - Each bit is encoded then into patterns of sound, light waves or electrical impulses depending on the network
    - The receiving host decodes the signal to recover the message

- #### Encapsulation
    - Each message transmitted on the internet must contain a header that identifies the source and destination hosts. Without this the message won't be delivered.
    - ***Encapsulation*** is the method of adding this information to the pieces of data that make up the message
    - In addition to addressing, there may be more information in the header that ensures the message is delivered to the correct application on the destination host

- #### Message Pattern
    - Some protocols require an acknowledgement before the next message is sent
    - This type of request/response method is a common example of many networking protocols
    - However, there are other types of messages that may just streamed across the network without concern as to whether they reach the destination
