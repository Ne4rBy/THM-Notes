# **1. OSI Model Overview**

The **OSI (Open Systems Interconnection) model** is a **conceptual framework** that defines how network communications occur between devices. It consists of **seven layers**, each with specific responsibilities. 

## **🔹 OSI Model Layers**
1. **Physical Layer (Layer 1)**  
   - **Function**: Transmits raw data over the physical medium.  
   - **Examples**: Ethernet cables, fiber optics, WiFi frequencies (2.4GHz, 5GHz, 6GHz).  
   
2. **Data Link Layer (Layer 2)**  
   - **Function**: Defines how data is formatted and transferred within the same network segment.  
   - **Examples**: Ethernet (802.3), WiFi (802.11), MAC addresses.  

3. **Network Layer (Layer 3)**  
   - **Function**: Provides logical addressing and routing between different networks.  
   - **Examples**: IP, ICMP, VPN (IPSec, SSL/TLS VPN).  

4. **Transport Layer (Layer 4)**  
   - **Function**: Enables **end-to-end communication** between applications on different hosts.  
   - **Examples**: TCP (reliable) and UDP (faster, connectionless).  

5. **Session Layer (Layer 5)**  
   - **Function**: Establishes and manages communication sessions between applications.  
   - **Examples**: NFS, RPC.  

6. **Presentation Layer (Layer 6)**  
   - **Function**: Handles **data encoding, compression, and encryption** before transmission.  
   - **Examples**: Unicode, JPEG, PNG, MIME (email attachments).  

7. **Application Layer (Layer 7)**  
   - **Function**: Provides **network services** directly to end-user applications.  
   - **Examples**: HTTP, FTP, DNS, SMTP, IMAP.  

---

## **🔹 Mnemonics for Remembering OSI Layers**
- **Bottom to Top:** "Please Do Not Throw Spinach Pizza Away"  
- **Top to Bottom:** "All People Seem To Need Data Processing"  

---

## **🔹 OSI Model Layer Summary Table**

| Layer | Name               | Main Function                                      | Example Protocols & Standards  |
|-------|--------------------|---------------------------------------------------|--------------------------------|
| 7     | Application        | Provides services and interfaces to applications  | HTTP, FTP, DNS, SMTP, IMAP    |
| 6     | Presentation       | Data encoding, encryption, and compression        | Unicode, MIME, JPEG, PNG      |
| 5     | Session            | Establishes and maintains sessions                | NFS, RPC                      |
| 4     | Transport          | End-to-end communication and segmentation         | TCP, UDP                      |
| 3     | Network            | Logical addressing and routing between networks   | IP, ICMP, IPSec               |
| 2     | Data Link          | Reliable data transfer between adjacent nodes     | Ethernet (802.3), WiFi (802.11) |
| 1     | Physical           | Physical data transmission (cables, signals)      | Electrical, optical, wireless |

---

## **🔹 Key Takeaways**
- The **OSI model is conceptual** and helps us understand how data moves through networks.
- **Lower layers (1-3)** handle **networking hardware and connectivity**.
- **Middle layers (4-5)** manage **data transfer and sessions**.
- **Upper layers (6-7)** focus on **data formatting, encryption, and application communication**.
- **Layer 3 (Network)** is responsible for **IP addressing and routing**.
- **Layer 4 (Transport)** includes **TCP (reliable, connection-oriented)** and **UDP (faster, connectionless)**.
- **Layer 7 (Application)** includes well-known protocols like **HTTP, FTP, and DNS**.

Understanding these layers is **crucial** for networking, cybersecurity, and penetration testing.

---

# **2. TCP/IP Model Overview**

The **TCP/IP (Transmission Control Protocol/Internet Protocol) model** is a **practical implementation** of networking protocols, developed in the **1970s by the U.S. Department of Defense (DoD)**. Unlike the **theoretical OSI model**, TCP/IP is the **foundation of the modern Internet**, designed to ensure **robust communication even in the event of network failures**.

---

## **🔹 TCP/IP Model Layers**
Unlike the **seven-layer OSI model**, the **TCP/IP model consists of four (or five) layers**, mapping multiple OSI layers into fewer layers.

| Layer Number | OSI Model                     | TCP/IP Model (RFC 1122)      | Example Protocols & Technologies |
|-------------|--------------------------------|-----------------------------|----------------------------------|
| 7           | Application Layer              | **Application Layer**       | HTTP, HTTPS, FTP, SMTP, DNS, SSH |
| 6           | Presentation Layer             | **(Merged into Application Layer)** | MIME, JPEG, PNG, SSL/TLS |
| 5           | Session Layer                  | **(Merged into Application Layer)** | NFS, RPC, NetBIOS |
| 4           | Transport Layer                | **Transport Layer**         | TCP, UDP |
| 3           | Network Layer                  | **Internet Layer**          | IP, ICMP, IPSec, ARP |
| 2           | Data Link Layer                | **Link Layer**              | Ethernet (802.3), WiFi (802.11) |
| 1           | Physical Layer                 | **(Sometimes included as a separate layer)** | Fiber, Cables, Wireless Signals |

---

## **🔹 TCP/IP Model Layers Explained**
1. **Application Layer (OSI Layers 5, 6, 7)**
   - **Function**: Provides network services to applications.
   - **Protocols**: HTTP, HTTPS, FTP, DNS, SMTP, IMAP, SSH.
   - **Example**: Your web browser communicating with a website via **HTTP/HTTPS**.

2. **Transport Layer (OSI Layer 4)**
   - **Function**: End-to-end communication, error detection, and reliability.
   - **Protocols**: **TCP** (connection-oriented, reliable) & **UDP** (connectionless, fast).
   - **Example**: Streaming video over **UDP** vs. loading a webpage using **TCP**.

3. **Internet Layer (OSI Layer 3)**
   - **Function**: Logical addressing, routing between networks.
   - **Protocols**: IP (IPv4/IPv6), ICMP (ping), IPSec (VPN security).
   - **Example**: Routing data across the internet using **IP**.

4. **Link Layer (OSI Layer 2)**
   - **Function**: Defines how devices on the same network communicate.
   - **Protocols**: Ethernet (802.3), WiFi (802.11), ARP.
   - **Example**: Your laptop communicating with a router via **WiFi** or **Ethernet**.

5. **Physical Layer (OSI Layer 1) - (Optional in TCP/IP)**
   - **Function**: Transmission of raw bits over a physical medium.
   - **Technologies**: Fiber optic, copper cables, radio frequencies.
   - **Example**: Sending electrical signals over an **Ethernet cable**.

---

## **🔹 Key Differences: OSI vs. TCP/IP**
| Feature       | OSI Model (7 Layers) | TCP/IP Model (4 or 5 Layers) |
|--------------|----------------------|-----------------------------|
| **Concept**  | Theoretical framework | Practical implementation |
| **Application, Presentation, & Session** | Separate layers | Merged into Application Layer |
| **Transport Layer** | TCP & UDP | TCP & UDP |
| **Network Layer** | IP, ICMP, Routing | IP, ICMP, Routing |
| **Data Link & Physical** | Separate layers | Merged into Link Layer |

---

## **🔹 Why Use the TCP/IP Model?**
- **Practical**: The TCP/IP model is **used in real-world networks**, including the **Internet**.
- **Flexible**: It allows networks to adapt and continue working even if parts of the infrastructure fail.
- **Efficient**: By merging multiple OSI layers, TCP/IP simplifies network communication.

---

## **🔹 Key Takeaways**
- The **TCP/IP model** is a **real-world implementation** of networking, while the **OSI model is a conceptual framework**.
- **Four core layers** exist in TCP/IP: **Application, Transport, Internet, and Link**.
- **TCP (reliable, connection-oriented)** vs. **UDP (fast, connectionless)** is a crucial distinction at the **Transport Layer**.
- The **Internet Layer (Layer 3)** handles **IP addressing and routing**.
- **Most modern networking follows the TCP/IP model**, as it **powers the Internet and enterprise networks**.

Understanding the **OSI & TCP/IP models** is **crucial** for networking, cybersecurity, and penetration testing.

----
# **3. Understanding IP Addresses & Routing**

## **🔹 What is an IP Address?**
An **IP address (Internet Protocol Address)** is a unique identifier assigned to a device on a network. It functions similarly to a **postal address**, allowing devices to communicate with each other over the internet or within a private network.

**Example IPv4 Addresses:**
- `192.168.1.1`
- `172.16.159.243`
- `10.0.0.25`

---

## **🔹 IPv4 Address Structure**
IPv4 addresses are **32-bit numbers**, divided into **four octets** (each 8-bit). Each octet is represented in **decimal** and separated by dots:

```

192.168.1.1

```
- Each **octet** ranges from **0 to 255**.
- The total number of IPv4 addresses is **2³² (~4.3 billion addresses)**.

**Example Breakdown of `192.168.1.89`:**

| Octet 1 | Octet 2 | Octet 3 | Octet 4 |
|---------|---------|---------|---------|
| 192     | 168     | 1       | 89      |

---

## **🔹 IP Address Components**
| Address Type  | Example        | Description |
|--------------|---------------|-------------|
| **Network Address** | `192.168.1.0` | Identifies the **network** itself. |
| **Host Address** | `192.168.1.89` | Assigned to a specific **device**. |
| **Broadcast Address** | `192.168.1.255` | Used to communicate with **all hosts** on the network. |

**Example:**  
For the network **`192.168.1.0/24`**, the valid host addresses range from `192.168.1.1` to `192.168.1.254`.

---

## **🔹 Checking Your IP Address**
| **Operating System** | **Command** |
|----------------------|------------|
| **Windows** | `ipconfig` |
| **Linux/macOS** | `ifconfig` or `ip a s` |

**Example Output (Linux `ip a s`):**
```

inet 192.168.66.89/24 brd 192.168.66.255 scope global dynamic

```
- **IP Address:** `192.168.66.89`
- **Subnet Mask (CIDR Notation):** `/24` (255.255.255.0)
- **Broadcast Address:** `192.168.66.255`

---

## **🔹 Private vs. Public IP Addresses**
| **Address Type** | **Purpose** | **Example Range** |
|------------------|------------|-------------------|
| **Public IP** | Globally unique, routable on the internet | `8.8.8.8`, `203.0.113.45` |
| **Private IP** | Used inside a local network (not routable on the internet) | `192.168.1.1`, `10.0.0.1` |

### **Private IP Address Ranges (RFC 1918)**
| **Range** | **CIDR Notation** |
|-----------|------------------|
| `10.0.0.0 - 10.255.255.255` | `10.0.0.0/8` |
| `172.16.0.0 - 172.31.255.255` | `172.16.0.0/12` |
| `192.168.0.0 - 192.168.255.255` | `192.168.0.0/16` |

**Note:** Private IP addresses require **NAT (Network Address Translation)** to access the internet.

---

## **🔹 What is Routing?**
A **router** is responsible for forwarding data **between networks**. It acts as a **post office**, directing data packets toward their destination.

**Example:**
If you send data from `192.168.1.10` (home network) to `8.8.8.8` (Google DNS), your router will:
1. **Check the destination IP** (`8.8.8.8` is not in `192.168.1.0/24`).
2. **Forward the packet** to your ISP's router.
3. **Route the packet** through multiple hops until it reaches `8.8.8.8`.

### **Command to View Routing Table**
| OS | Command |
|----|---------|
| **Windows** | `route print` |
| **Linux/macOS** | `ip route show` |

**Example Output (`ip route show`):**
```

default via 192.168.1.1 dev eth0 192.168.1.0/24 dev eth0 proto kernel scope link

```
- **Default Route:** `via 192.168.1.1` (router IP).
- **Local Network:** `192.168.1.0/24` (all devices in the same subnet).

---

## **🔹 Summary**
- **IP addresses uniquely identify devices** on a network.
- **IPv4 uses 32-bit addresses**, split into four octets (`0-255`).
- **Private IPs (`RFC 1918`)** cannot be accessed directly from the internet.
- **Routers forward packets between networks**, using **routing tables**.
- **Use `ipconfig` (Windows) or `ip a s` (Linux/macOS)** to check your network configuration.

Understanding IP addresses and routing is **crucial** for **networking, cybersecurity, and penetration testing**.

---
# **4. Understanding UDP & TCP (Transport Layer Protocols)**

## **🔹 Transport Layer & Process Communication**
The **Internet Protocol (IP)** allows us to reach a **specific host** on a network using its **IP address**. However, we need **transport protocols** to facilitate communication between **processes** on different networked hosts. The two main transport layer protocols are:
- **UDP (User Datagram Protocol)**
- **TCP (Transmission Control Protocol)**

Each **process** on a host is identified using a **port number** (ranging from **1 to 65535**), allowing multiple applications to communicate over the network.

---

## **🔹 UDP (User Datagram Protocol)**
UDP is a **connectionless, lightweight, fast** transport protocol that does not guarantee **packet delivery** or **data integrity**.

### **✅ Features of UDP**
- **No connection establishment** (saves time & resources).
- **No delivery guarantee** (packets may be lost or arrive out of order).
- **No retransmissions** (better for speed-sensitive applications).
- **Uses ports** to distinguish different processes.

### **📌 UDP Real-World Analogy**
UDP is like sending a **postcard via standard mail**:
- You send a message **without confirmation** of delivery.
- The recipient **may or may not** receive it.
- The process is **fast & efficient**.

### **📌 Example UDP Applications**
UDP is used where **speed** is prioritized over **reliability**:

| **Service** | **Protocol** | **Port** |
|------------|-------------|----------|
| **DNS (Domain Name System)** | `UDP` | `53` |
| **DHCP (Dynamic Host Configuration Protocol)** | `UDP` | `67, 68` |
| **VoIP (Voice over IP)** | `UDP` | Varies |
| **Streaming (YouTube, Netflix, Twitch)** | `UDP` | Varies |

### **📌 Why Use UDP?**
- **Real-time communication** (VoIP, video streaming, online gaming).
- **Fast performance** with **low overhead** (no error checking).
- **Does not require a persistent connection** (unlike TCP).

---

## **🔹 TCP (Transmission Control Protocol)**
TCP is a **connection-oriented, reliable** transport protocol that ensures **accurate, in-order data transmission**.

### **✅ Features of TCP**
- **Ensures data integrity** (error checking & correction).
- **Packet delivery guarantee** (automatic retransmissions for lost packets).
- **Maintains order** (reassembles data in the correct sequence).
- **Establishes a connection** before sending data (**3-way handshake**).

### **📌 TCP Real-World Analogy**
TCP is like sending a **registered letter with delivery confirmation**:
- The sender waits for **acknowledgment** from the receiver.
- If the receiver does not confirm, the sender **resends** the letter.
- The message **arrives in order and correctly**.

### **📌 Example TCP Applications**
TCP is used when **reliability is critical**:

| **Service** | **Protocol** | **Port** |
|------------|-------------|----------|
| **HTTP (Web Browsing)** | `TCP` | `80` |
| **HTTPS (Secure Web Browsing)** | `TCP` | `443` |
| **SSH (Secure Shell)** | `TCP` | `22` |
| **FTP (File Transfer Protocol)** | `TCP` | `20, 21` |

### **📌 TCP 3-Way Handshake**
TCP uses a **three-step process** to establish a **reliable connection**:
1. **SYN** → Client sends a **SYN** packet to initiate a connection.
2. **SYN-ACK** → Server responds with a **SYN-ACK** packet.
3. **ACK** → Client replies with an **ACK**, completing the handshake.

```

Client → SYN → Server Client ← SYN-ACK ← Server Client → ACK → Server (Connection Established ✅)

```

Once the **3-way handshake** is completed, data can be transmitted reliably.

---

## **🔹 Key Differences Between TCP & UDP**
| Feature | TCP | UDP |
|---------|-----|-----|
| **Connection Type** | Connection-oriented | Connectionless |
| **Delivery Guarantee** | Yes, reliable | No, best effort |
| **Data Order** | In-order delivery | No order guarantee |
| **Error Checking** | Yes (error correction, retransmission) | Minimal (checksum) |
| **Speed** | Slower (more overhead) | Faster (no handshake) |
| **Use Cases** | Web browsing, email, SSH, file transfer | VoIP, gaming, live streaming |

---

## **🔹 Summary**
- **UDP is faster** but **less reliable** → **Used for speed-sensitive applications** (VoIP, gaming, streaming).
- **TCP is slower** but **guarantees delivery & data integrity** → **Used for web browsing, emails, file transfers**.
- **Port numbers** allow multiple applications to communicate on a single device.

Understanding **TCP vs. UDP** is **critical** for **networking, cybersecurity, and penetration testing**.

----
# **5. Encapsulation & The Life of a Packet**

## **🔹 Understanding Encapsulation**
Encapsulation is the process in which **each layer** of the network model **adds its own header (and sometimes a trailer)** to the data before passing it to the lower layer. This process ensures that data is **properly formatted, routed, and delivered** across the network.

### **📌 Steps in Encapsulation**
1. **Application Layer (Data)**
   - User interacts with an application (e.g., web browser, email client).
   - The application **generates data** and passes it to the transport layer.
   
2. **Transport Layer (Segment/Datagram)**
   - **TCP or UDP adds a transport layer header** (source & destination port, sequence numbers, etc.).
   - Data becomes a **TCP segment** or **UDP datagram**.
   
3. **Network Layer (Packet)**
   - **IP adds an IP header** (source & destination IP addresses).
   - Data becomes an **IP packet**.
   
4. **Data Link Layer (Frame)**
   - **Ethernet/WiFi adds a link-layer header & trailer** (MAC addresses, CRC, etc.).
   - Data becomes a **frame** ready to be transmitted over the physical medium.

### **📌 Diagram of Encapsulation**


```

+-------------------------------------------------+
| Application Data (User Input)                  |  <-- Layer 7: Application
+-------------------------------------------------+
| Transport Header (TCP/UDP)                     |  <-- Layer 4: Transport
+-------------------------------------------------+
| Network Header (IP)                            |  <-- Layer 3: Network
+-------------------------------------------------+
| Data Link Header (Ethernet/WiFi)               |  <-- Layer 2: Data Link
| Data Link Trailer (Error Checking)             |
+-------------------------------------------------+
```

- This encapsulated **frame** is sent over the **physical medium (Layer 1: Physical)**.
- At the **receiving end**, encapsulation is **reversed (decapsulation)** to extract the original **application data**.

---

## **🔹 The Life of a Packet**
Let’s follow the journey of a **packet** when you search for a room on **TryHackMe**.

### **📌 Steps in the Packet’s Journey**
1. **User Action (Application Layer)**
   - You **enter a search query** and hit **Enter** in your web browser.
   - The browser **formats the request using HTTP(S)**.

2. **TCP Encapsulation (Transport Layer)**
   - TCP creates a **TCP segment** with:
     - **Source Port:** A random port on your computer.
     - **Destination Port:** Port `443` (HTTPS) on TryHackMe’s web server.
   - The TCP segment is **sent to the network layer**.

3. **IP Encapsulation (Network Layer)**
   - IP **adds the source & destination IP addresses**:
     - **Source IP:** Your device’s private/public IP.
     - **Destination IP:** TryHackMe’s server IP.
   - The IP packet is **sent to the data link layer**.

4. **Ethernet/WiFi Encapsulation (Data Link Layer)**
   - The **MAC addresses** are added:
     - **Source MAC:** Your device’s MAC address.
     - **Destination MAC:** The **next-hop router** (default gateway).
   - The **frame is transmitted** over the network.

5. **Router Processing (Network Layer)**
   - The **router removes the Ethernet/WiFi header**.
   - It inspects the **destination IP** and forwards the **IP packet** to the correct path.
   - Each router **repeats this process** until the packet reaches the **TryHackMe server**.

6. **TryHackMe Server (Decapsulation)**
   - TryHackMe’s web server receives the **frame** and:
     - **Removes the Ethernet/WiFi header** (Data Link Layer).
     - **Processes the IP packet** (Network Layer).
     - **Processes the TCP segment** (Transport Layer).
     - **Extracts the HTTP request** and sends the response.

7. **Response Back to User**
   - The **TryHackMe server** sends a response, which follows the **same encapsulation process in reverse** until the result is displayed in your browser.

---

## **🔹 Key Takeaways**
- **Encapsulation ensures structured communication** by adding **headers & trailers** at each layer.
- **Each layer only communicates with its immediate neighbor**, allowing modular network design.
- **Decapsulation reverses encapsulation** on the receiving end to extract the **original data**.
- **The journey of a packet involves multiple devices (routers, switches, endpoints),** each processing data at different layers.

Understanding **encapsulation & packet flow** is **essential** for **networking, cybersecurity, and penetration testing**.

---
# **6. Using TELNET for Remote Communication**

## **🔹 What is TELNET?**
TELNET (Teletype Network) is a **network protocol** used for **remote terminal connections**. It allows a user to:
- **Connect to a remote system**
- **Send text-based commands**
- **Interact with various services** running on a remote machine

Although **TELNET is outdated** and considered **insecure** (due to transmitting data in **plaintext**), it remains useful for **testing server responses** on **specific TCP ports**.

---

## **🔹 Experimenting with Different Services**
On the **target virtual machine**, three different services are running:

| **Service Name**  | **Default TCP Port** | **Purpose** |
|-------------------|----------------------|-------------|
| **Echo Server**   | **7**                 | Returns whatever is sent to it. |
| **Daytime Server** | **13**               | Replies with the current date & time. |
| **Web (HTTP) Server** | **80**             | Serves web pages. |

---

## **🔹 Connecting to the Echo Server (Port 7)**
### **🛠 Command:**
```bash
telnet <target-ip> 7
````

### **📌 Expected Output:**

- Once connected, anything you type is **echoed back** by the server.
- To **exit**, press `CTRL + ]` and type `quit`.

---

## **🔹 Connecting to the Daytime Server (Port 13)**

### **🛠 Command:**

```bash
telnet <target-ip> 13
```

### **📌 Expected Output:**

- The **current date and time** will be displayed.
- The **connection will close automatically** after sending the response.

---

## **🔹 Requesting a Web Page via TELNET (Port 80)**

Instead of using a **web browser**, we can request a webpage **manually** using TELNET.

### **🛠 Command:**

```bash
telnet <target-ip> 80
```

### **📌 Expected Input (Type Manually in TELNET Session):**

```http
GET / HTTP/1.1
Host: telnet.thm
```

_(Press Enter twice to send the request.)_

### **📌 Expected Output:**

- The server will return an **HTTP response** containing the **HTML source code** of the page.

---

## **🔹 Key Takeaways**

✅ **TELNET can be used to test communication** with **any server listening on a TCP port**.  
✅ **It is insecure for remote administration** (replaced by **SSH**).  
✅ **Useful for manually testing** HTTP, SMTP, FTP, and other **text-based protocols**.  
✅ **Pressing Enter twice** ensures HTTP requests are correctly processed.  
✅ **To exit TELNET, press `CTRL + ]` and type `quit`.**

---
