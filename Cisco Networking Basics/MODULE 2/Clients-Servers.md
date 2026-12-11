# Client And Servers

- In modern networks
    - A host can act as a client, a server or both, depending on the software installed
        - **Servers** run software that provides information or services to other hosts. Different services use different server software.
            - Web server software
            - File server software
            - Email server software

        - **Clients** run software that requests and displays information from a server
            - An example of client software is a ***web browser*** (Chrome, Edge, Safari, Firefox)
                - Client requests a webpage(e.g., www.cisco.com)
                - Server responds with the webpage (i.e., in this case cisco webpage)
            - Email Client software like ***Microsoft Outlook***
                - To access email on the server
                - Client can both send & receive messages through the server

## ***What Are Hosts***

All computers connected to a network that participate in the network communication are called hosts. They can act as clients, servers or both depending on software installed

## Client And Server Roles

- ### Web server
    - **Server** → Runs web server software
    - **Client** → Uses browser software like chrome to access web pages on the server

- ### Email Server
    - **Server** → Runs email server software
    - **Client** → Uses mail client software like Microsoft Outlook to access email on the server

- ### File Server
    - **Server** → Stores corporate and user files in a central location
    - **Client** → Uses client software like windows file explorer to access these files

## Peer To Peer Networks
- Client and server software usually run on different hosts
- But it's also possible to run them on same computers
- In small businesses and homes many computer function as both clients and servers at same time
- A network where hosts share resources directly and act as both clients and servers is called a peer-to-peer (P2P) network

- **Simplest P2P connection**
    - Two computers connected to each other either wired or wireless connection
    - Both computers can exchange data and act as either client or server when needed

- To create a larger network we need a ***switch*** to connect multiple PCs

### Advantages
- Easy setup
- Low costs (because network devices and dedicated servers not required usually)
- Can be used for simple tasks such as printer sharing and file transfer

### Disadvantages
- Not centralized
- Not scalable
- Insecure
- Each device can act as a client and server, which may reduce its performance

## Peer To Peer Applications
- Allows a device to act as both client and a server within the same communication.
- Require each end device to run a UI and background service.
- Some P2P applications use a hybrid setup: resources are shared directly, but a central index server tells each peer where to find them.

- A single server can run multiple server applications
- Similarly a single client host can run multiple client applications
