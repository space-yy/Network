# Network Communication Models

Protocols help govern communication between two devices. A computer message usually uses several protocols. For example, a message contains the following protocols

- Ethernet → governs network interface card to network interface card in the same network

- IP (Internet Protocol) → Governs communication from original source all the way to final destination

- TCP (Transmission Control Protocol) → Makes sure that the message reaches its destination reliably

- HTTP (Hyper Text Transfer Protocol) → Governs the exchange or transfer of HTML

## Network Protocols Stack

A protocol stack shows how different protocols work together in layers. Higher layers use services provided by lower layers. This separation lets each layer carry out its own tasks independently.

### Types Of Models

Both models help explain network communication, but they have different purposes.

#### 1. **Protocol Model**

   - A **protocol model** is based on the actual implementation of network protocols.

   - It defines how different protocols interact and function within a network.

   - Example: **TCP/IP model** is a protocol model because it is based on real-world protocols like TCP, IP, HTTP, FTP, etc.

   - It focuses on **practical communication** rather than theoretical structure.
   - Layers are designed to match the existing **protocols and technologies**.

#### 2. **Reference Model**

   - A **reference model** is a conceptual framework that provides a standard **guideline** for network communication.

   - It does not depend on specific protocols but defines how data should be logically transmitted.

   - Example: **OSI Model** is a reference model that defines **seven layers** (Physical, Data Link, Network, etc.).

   - It serves as a **theoretical framework** for understanding and designing network systems.

   - It helps in developing **new protocols** that fit into a structured hierarchy.

### **Key Differences:**
| Feature            | Protocol Model (TCP/IP) | Reference Model (OSI) |
|--------------------|-----------------------|----------------------|
| Purpose           | Implementation-based | Theoretical framework |
| Layers Defined by | Real-world protocols | Conceptual guidelines |
| Example           | TCP/IP model | OSI Model |
| Usage            | Practical, used in networking today | Used for learning and protocol development |
| Flexibility      | Rigid, follows existing protocols | Flexible, can be modified |

### **Conclusion:**

- **Protocol Model** is used for actual communication and implementation.

- **Reference Model** is used as a guide to understand and design network architectures.

### TCP/IP model
The TCP/IP model describes four layers that work together to make network communication possible.

- **Application** → Represents data to the user plus encoding and dialog control

- **Transport** → Supports communication between various devices across diverse networks

- **Internet** → Determines the best path through the network

- **Network Access** → Controls the hardware devices and media that makes up the network

## OSI Reference Model

- Created by **Open Systems Interconnection** (OSI) model of the **International Organization for Standardization** (ISO).

- Used for network data design, operation specifications and troubleshooting.

- It consists of seven layers

### 7. Application Layer

- Contains protocols used for process to process communication

- In simple words provides network services to end users (like browsers, email, file transfer)

### 6. Presentation Layer

- Makes sure application data is represented in a format that can be understood

### 5. Session Layer

- Organizes communication sessions and manages the exchange of data

### 4. Transport Layer

- Defines services to reassemble, segment and transfer data for individual communication between end devices

### 3. Network Layer

- Provides services to exchange individual pieces of data between identified end devices.

### 2. Data Link Layer

- Describes method for transfer data between devices over a common media (directly connected devices)

### 1. Physical Layer

- Describes the physical connections, signals and procedures used to transmit bits between network devices.

### Comparison between OSI And TCP/IP Models

- The TCP/IP model only discusses networking functions specific to the protocols used in the TCP/IP protocol suite.

- For example, in **Network Access Layer** the TCP/IP model does not specify which protocols to use when transmitting over a physical medium nor does it specify the method of encoding signals for transmission.

- The mapping of different layers between both models is as follows:

   - **Physical and data link layers**  correspond to **Network Access Layer**.

   - **Network layer** correspond to **Internet layer**.

   - **Transport layer** maps to **Transport layer**.

   - **Application, Presentation and session layers** map to **Application layer**.
