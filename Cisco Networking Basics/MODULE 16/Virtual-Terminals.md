# Virtual Terminals

## Telnet

Telnet provides a way to use a computer, connected via the network, to access a network device as if the keyboard and monitor were directly connected to the device.

- Telnet allows a user to open a text-based terminal session over a network
- Both the protocol itself and the client software that implements the protocol are commonly referred to as Telnet
- Telnet servers listen for client requests on TCP port 23

## Virtual Terminal

- A Telnet connection is called a virtual terminal (VTY) session
- Rather than using a physical device to connect to the server, Telnet uses software to create a virtual device that provides the same features of a terminal session with access to the server’s command line interface (CLI)

## Security Issues With Telnet

- After a Telnet connection is established, users can perform any authorized function on the server, just as if they were using a command line session on the server itself
- If authorized, they can
    - Start and stop processes
    - Configure the device
    - Shut down the system

- Although the Telnet protocol can require a user to login, it does not support transporting encrypted data
- All data exchanged during Telnet sessions is transported as plaintext across the network
- This means that the data can be easily intercepted and understood

## SSH

- SSH (Secure Shell) is a secure alternative for remote access
- SSH provides the structure for secure remote login and other secure network services
- It also provides stronger authentication than Telnet and supports transporting session data using encryption
- Use SSH instead of Telnet whenever possible
