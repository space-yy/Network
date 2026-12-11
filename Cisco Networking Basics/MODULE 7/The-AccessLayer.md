# The Access Layer

- **Switch** builds a **MAC address table**
- When a host sends data, the switch reads the ***destination MAC address*** (Layer 2) and looks it up in its MAC address table
- If the address is known, the switch forwards the frame through the associated port

## How does a switch build its MAC address table?

- Initially the MAC address table is empty
- When a frame arrives, the switch checks its source MAC address against the entries in the MAC address table
- If the source MAC is not in the table, the switch learns it along with the incoming port
- Then the destination MAC address is checked against all entries on the MAC address table
    - If not found
        - The switch floods the frame out the other ports in the same VLAN (except the incoming port)
        - Receiving hosts check the destination MAC address against their own MAC address
            - If not found it ignores the rest of the frame
            - If found it de-encapsulates the message
