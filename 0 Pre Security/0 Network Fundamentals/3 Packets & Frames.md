# **1. Packets and Frames**

In networking, data is not sent as a single, large block but is instead divided into **smaller units** for efficient transmission. These **units of data** are referred to as **packets** and **frames**, each playing a different role in the OSI model.

---

## **What are Packets and Frames?**

While **packets** and **frames** both represent units of transmitted data, they exist at different layers of the OSI model:

- **Packets** operate at the **Network Layer (Layer 3)** and contain **IP addresses** for identifying the sender and receiver.
- **Frames** operate at the **Data Link Layer (Layer 2)** and deal with **MAC addresses**, ensuring delivery within a local network.

This difference is crucial because **packets travel between networks**, while **frames handle communication within the same network segment**.

---

## **Encapsulation: The "Envelope Within an Envelope" Analogy**

To better understand how packets and frames relate, consider the analogy of **sending a letter inside an envelope**:

1. **The outer envelope represents the packet** (Layer 3), which carries the sender’s and receiver’s **IP addresses**.
2. **Inside the envelope is another smaller envelope** (the frame, Layer 2), which contains the **MAC addresses** necessary for local delivery.

When the **packet** reaches a router, the outer "envelope" (IP-based information) is read, and a new **frame** is created for the next hop in the journey.

This process of **wrapping data with necessary headers** at each OSI layer is called **encapsulation**, which ensures smooth communication across networks.

---

## **Packets in Action: Why Are They Used?**

Packets are a fundamental method of transmitting data across networks for several reasons:

- **Efficient Data Transfer:** Instead of sending a large file in one go, it is broken into **smaller pieces**, reducing congestion.
- **Error Handling:** If a single packet is lost, only that packet needs to be resent, rather than the entire file.
- **Faster Transmission:** Different packets can take **multiple routes** and be reassembled at the destination.

For example, when loading an image from a website:

- The image is **broken into multiple packets**.
- Each packet takes the best route available.
- Once all packets reach your device, they are **reassembled into the complete image**.

![[cat.svg]]

---

## **Packet Structure: Understanding Headers**

Packets contain a **header** that provides additional information about how data should be processed. The structure of a packet depends on the protocol being used.

For example, in the **Internet Protocol (IP)**, packets include the following **important headers**:

| **Header**              | **Description**                                                                             |
| ----------------------- | ------------------------------------------------------------------------------------------- |
| **Time to Live (TTL)**  | Prevents a packet from endlessly circulating in the network by setting an expiration limit. |
| **Checksum**            | Ensures data integrity by checking for corruption during transmission.                      |
| **Source Address**      | The **IP address** of the sender’s device.                                                  |
| **Destination Address** | The **IP address** of the intended recipient.                                               |

These headers help direct packets efficiently across the network.

---

## **Summary**

- **Packets** are used at **Layer 3 (Network Layer)** and contain **IP addresses**.
- **Frames** are used at **Layer 2 (Data Link Layer)** and contain **MAC addresses**.
- **Encapsulation** wraps data in multiple layers, ensuring it is properly delivered.
- **Packets improve network efficiency** by breaking data into smaller, manageable units.
- **Packet headers** contain essential information, such as source/destination IP addresses, TTL, and checksums.

----
# **2. TCP (Transmission Control Protocol)**

TCP is a fundamental protocol in networking, designed for **reliable, connection-based communication**. It is part of the **TCP/IP model**, which consists of four layers:

1. **Application**
2. **Transport**
3. **Internet**
4. **Network Interface**

---

## **How TCP Works**

### **Encapsulation and Decapsulation**
- Similar to the OSI model, data is **encapsulated** with additional information (headers) at each layer as it travels through the TCP/IP model.
- The reverse process, **decapsulation**, occurs when the data is received.

### **Connection-Based Communication**
- TCP establishes a **connection** between a client and a server before data is transmitted.
- This ensures **reliable delivery** of data, as TCP guarantees that data sent will be received correctly.

---

## **Advantages and Disadvantages of TCP**

| **Advantages**                          | **Disadvantages**                          |
|-----------------------------------------|--------------------------------------------|
| **Guarantees Data Integrity**           | Requires a reliable connection. If one packet is lost, the entire data chunk must be resent. |
| **Synchronizes Devices**                | Slow connections can bottleneck devices, as resources are reserved for the connection. |
| **Reliability**                         | Slower than UDP due to additional processes like error checking and flow control. |

---

## **TCP Packet Headers**

TCP packets contain various **headers** added during encapsulation. Key headers include:

| **Header**                 | **Description**                                                                              |
| -------------------------- | -------------------------------------------------------------------------------------------- |
| **Source Port**            | The port opened by the sender to send the TCP packet (randomly chosen).                      |
| **Destination Port**       | The port number of the application/service on the receiving device (e.g., port 80 for HTTP). |
| **Source IP**              | The IP address of the sending device.                                                        |
| **Destination IP**         | The IP address of the receiving device.                                                      |
| **Sequence Number**        | A random number assigned to the first piece of data transmitted.                             |
| **Acknowledgement Number** | The next expected sequence number (current sequence number + 1).                             |
| **Checksum**               | Ensures data integrity by verifying the packet's contents.                                   |
| **Data**                   | The actual data being transmitted (e.g., bytes of a file).                                   |
| **Flags**                  | Control how the packet is handled during the connection process (e.g., SYN, ACK).            |

---

## **The Three-Way Handshake**

The **Three-Way Handshake** is the process used to establish a TCP connection. It involves the following steps:

| **Step** | **Message** | **Description**                                                                 |
|----------|-------------|---------------------------------------------------------------------------------|
| 1        | **SYN**     | The client sends a SYN packet to initiate a connection and synchronize sequence numbers. |
| 2        | **SYN/ACK** | The server responds with a SYN/ACK packet, acknowledging the client's SYN and sending its own sequence number. |
| 3        | **ACK**     | The client sends an ACK packet to acknowledge the server's SYN/ACK.             |
| 4        | **DATA**    | Data transmission begins once the connection is established.                    |
| 5        | **FIN**     | Used to cleanly close the connection after data transmission is complete.       |
| 6        | **RST**     | Abruptly ends communication if there is an issue (e.g., service failure).       |

---

### **Sequence Numbers**
- Each piece of data is assigned a **sequence number** to ensure proper ordering.
- The client and server agree on initial sequence numbers (ISN) during the handshake:
  1. **Client**: Sends its ISN (e.g., 0).
  2. **Server**: Responds with its ISN (e.g., 5000) and acknowledges the client's ISN.
  3. **Client**: Acknowledges the server's ISN and begins data transmission with ISN + 1.

---

## **Closing a TCP Connection**

TCP connections are closed using a **four-step process**:
1. **FIN**: One device sends a FIN packet to indicate it wants to close the connection.
2. **ACK**: The other device acknowledges the FIN packet.
3. **FIN**: The other device sends its own FIN packet to close its side of the connection.
4. **ACK**: The first device acknowledges the FIN packet, and the connection is closed.

---

## **Summary**
- TCP is a **reliable, connection-based protocol** that ensures data integrity and proper ordering.
- It uses a **Three-Way Handshake** to establish connections and sequence numbers to synchronize data transmission.
- TCP connections are closed cleanly using a **four-step process** involving FIN and ACK packets.

---
# **3. User Datagram Protocol (UDP)**

The **User Datagram Protocol (UDP)** is a **lightweight, connectionless** transport protocol used to **send data quickly** between devices. Unlike TCP, UDP **does not establish a connection** before transmitting data and **does not guarantee delivery**.

---

## **How Does UDP Work?**

- **No Connection Setup:** Unlike TCP, UDP **does not perform a three-way handshake** before sending data.
- **No Reliability Mechanisms:** If packets are **lost, arrive out of order, or are duplicated**, UDP **does not retransmit them**.
- **Lower Overhead:** UDP **does not track connections**, making it **faster** but less reliable than TCP.

Because of these characteristics, **UDP is ideal** for scenarios where **speed is more critical than reliability**.

---

## **When Is UDP Used?**

UDP is commonly used in applications that:  
✅ **Can tolerate some packet loss** (e.g., video streaming, VoIP, online gaming).  
✅ **Require low latency** (e.g., DNS queries, real-time multiplayer games).  
✅ **Need to broadcast messages** to multiple devices (e.g., DHCP, network discovery).

|**Advantages of UDP**|**Disadvantages of UDP**|
|---|---|
|**Faster than TCP** because it has no connection setup.|**No guarantee of delivery** — packets may be lost.|
|**No connection reservation**, making it more lightweight.|**No built-in error checking** like TCP.|
|**Gives applications full control** over transmission speed.|**Not ideal for critical data transmissions** (e.g., file transfers).|

---

## **UDP Packet Structure**

Despite being simpler than TCP, UDP packets still contain key headers:

|**Header**|**Description**|
|---|---|
|**Time to Live (TTL)**|Prevents the packet from looping forever by setting an expiration time.|
|**Source Address**|The **IP address** of the sender.|
|**Destination Address**|The **IP address** of the recipient.|
|**Source Port**|The port number on the sender's device (randomly assigned).|
|**Destination Port**|The port number on the recipient’s device (e.g., 80 for HTTP, 53 for DNS).|
|**Data**|The actual payload being transmitted.|

Since **UDP lacks acknowledgements**, it is a **fire-and-forget** protocol—once a packet is sent, the sender does not know if it was successfully received.

---

## **How UDP Works in Action**

Imagine Alice wants to send a message to Bob using UDP:

1️⃣ **Alice sends a UDP packet** containing her message to Bob’s IP address and port.  
2️⃣ **Bob receives the message** if it successfully arrives—but there is **no confirmation** sent back to Alice.  
3️⃣ If the packet is **lost or corrupted**, Alice does not know, and Bob does not request a retransmission.

This process differs from **TCP**, which would require Bob to send an **acknowledgment (ACK)** back to Alice.

---

## **Summary**

- **UDP is connectionless** (no handshake, no acknowledgments).
- **It prioritizes speed over reliability** (no retransmission of lost packets).
- **Commonly used in real-time applications** (VoIP, video streaming, gaming).
- **UDP packets are smaller** than TCP, making them **faster but less reliable**.

---
# **4. Understanding Ports in Networking**

## **What Are Ports?**

Ports serve as **communication endpoints** in networking, allowing different services and applications to interact over a network. Each service is assigned a **specific port number (0-65535)** to distinguish it from others.

Think of a **harbour and docking ports**—ships must align with a compatible port for efficient docking. Similarly, **network services use specific ports** to ensure proper communication between devices. If a service isn't using the correct port, the connection won't be established properly.

For example, when you **visit a website**, your browser **connects to port 80 (HTTP) or 443 (HTTPS)** on the web server. If you use **Remote Desktop Protocol (RDP)** to connect to another computer, it will communicate over **port 3389**.

---

## **Port Ranges**

Port numbers are divided into three categories based on their usage:

|**Range**|**Description**|**Examples**|
|---|---|---|
|**0 - 1023**|**Well-Known Ports:** Reserved for widely used protocols.|HTTP (80), HTTPS (443), SSH (22), FTP (21)|
|**1024 - 49151**|**Registered Ports:** Used by software vendors for specific applications.|MySQL (3306), PostgreSQL (5432), Docker (2375)|
|**49152 - 65535**|**Dynamic (Ephemeral) Ports:** Assigned temporarily for client connections.|WebRTC calls, temporary SSH sessions, local services|

### **Dynamic Ports and Ephemeral Connections**

When a client (such as your browser) **connects to a server**, it uses a temporary **ephemeral port** from the range **49152 - 65535** to communicate with the server. This ensures that multiple connections can occur simultaneously without conflicts.

For instance, if you open two different websites, your computer may use:

- **Port 54321 for example.com**
- **Port 54322 for another-site.com**

Once the session ends, the operating system **releases the port**, making it available for future use.

---

## **Commonly Used Ports & Protocols**

The following are some of the most frequently used ports in networking:

|**Protocol**|**Port Number**|**Description**|
|---|---|---|
|**FTP**|21|Transfers files between devices (client-server model).|
|**SSH**|22|Secure remote login via terminal.|
|**Telnet**|23|Unencrypted remote access (rarely used today).|
|**SMTP**|25|Sends emails via mail servers.|
|**DNS**|53|Resolves domain names to IP addresses.|
|**DHCP**|67/68|Assigns IP addresses dynamically.|
|**HTTP**|80|Loads websites (unencrypted).|
|**POP3**|110|Retrieves emails from mail servers.|
|**IMAP**|143|Accesses emails from mail servers (syncs multiple devices).|
|**HTTPS**|443|Secure website loading with encryption.|
|**SMB**|445|Shares files and printers over a network.|
|**MySQL**|3306|Database communication.|
|**RDP**|3389|Remote desktop access to a system.|

These standard ports help maintain order in networking, ensuring that **applications and services communicate effectively** without conflicts.

---

## **Custom Port Usage & Security Considerations**

Although services typically use **standard ports**, administrators can configure applications to run on **non-default ports** to reduce the risk of automated attacks or bypass network restrictions.

For example:

- Running an **SSH server on port 2222 instead of 22** can help deter brute-force attacks.
- Hosting a **web server on port 8080 instead of 80** is common for development environments.

However, **changing ports does not provide true security**—it’s just **obscurity**. Proper security measures, such as **firewalls, access controls, and encryption**, are still necessary.