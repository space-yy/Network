# Client Server Interaction

## Web Server And Client IP Interactions

- Example: a client wants to access the website learnip.com
    - The client enters the URL (http://www.learnip.com) in the web client browser (for example, chrome)
    - A **DNS lookup** finds the IP address associated with the hostname in the URL
    - The DNS server returns an IP address (e.g., 172.16.10.50)
    - Then a TCP connection is used to send the packet
        - TCP connection consist of
            - IP address of the web client (for example, 192.168.1.2)
            - TCP port assigned to web client (for example, 5507)
        - A TCP connection is formed by
            - **Source: 192.168.1.2:5507**
            - **Destination: 172.16.10.50:80**
        - The message will be sent from the client to the server with this TCP connection
        - The server will reply by
            - **Source: 172.16.10.50:80**
            - **Destination: 192.168.1.2:5507**

#### DNS Lookup

- Sending a request to the DNS server to get back the IP address associated with the URL

## URI, URN And URL

- Web resources and web services such as RESTful APIs are identified using **Uniform Resource Identifier (URI)**
- A URI is a string that identifies a resource

#### Uniform Resource Name (URN)

- Identifies only the namespace of the resource (webpage, document, image etc) without reference to the protocol

#### Uniform Resource Locator (URL)

- Defines network location of a specific resource on the network
- HTTP or HTTPS URLs are typically used with web browsers
- Other protocols FTP, SFTP, SSH and others can be used as a URL
- **For example, A URL using SFTP might look like: sftp://sftp.example.com**

- **Parts Of URL**

    - **Protocol/Scheme →  HTTPS or other protocols such as FTP, SFTP, mailto, and NNTP**
    - **Hostname → www.example.com**
    - **Path and file name → /author/book.html**
    - **Fragment → #page155**
