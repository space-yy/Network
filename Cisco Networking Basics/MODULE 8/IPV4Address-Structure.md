# The IPv4 Address Structure

- A 32-bit IPv4 address consists of two parts
    - Network part → **Identifies the network on which the host is located**
    - Host part → **Unique for each host on the network**

- Different networks can use the same **subnet mask (used to identify the network portion of the address)** for example, ***255.255.255.0***

- For example a host has an IPv4 address of **192.168.5.11 with a subnet mask of 255.255.255.0.**
    - Here
        - **(192.168.5)** → Network part
        - **(11)** → Host part

    - Known as **Hierarchical addressing** because the network part identifies the network on which the host is located
    - Routers only need to know how to reach a network rather than knowing the location of each individual host

---

### Multiple Logical Networks On Same Physical Network

- With IPv4 we can have multiple logical networks on the same physical network by using different network portions

    - For example on a single physical network
        - **3 hosts have network portion (192.168.18)**
        - **2 hosts have network portion (192.168.5)**

    - In this example
        - We have **1 physical network**
        - But **2 logical IPv4 networks**

    - The host with the same network portion can communicate with each other
    - Hosts on different logical networks communicate through **routing**

- Another example of a hierarchical network is the telephone system.
    - Telephone number, the country code, area code, and exchange represent the network address
    - The remaining digits represent a local phone number
