# TCP And UDP

## UDP

- Often used for streaming and real-time communication
- Low overhead compared with TCP (8-byte UDP header)
- Packets take a path from the source to a destination
- A few lost packets may be acceptable, depending on the application

## TCP

- TCP packets take a path from the source to the destination
- TCP uses sequence numbers to track bytes in the data stream
- TCP splits data into smaller pieces called segments
- The segments are
    - Numbered in sequence
    - Passed to the IP process for assembly into packets
- TCP keeps track of the number of segments that have been sent to a specific host from a specific application
- If the sender does not receive an acknowledgment within a certain period of time, it
    - Assumes that the segments were lost
    - And retransmits them
    - TCP retransmits the missing data rather than sending the whole message again
