# 🦈 **1. Wireshark – The Ultimate Network Traffic Analyzer**

Wireshark is one of the most powerful **network packet analyzers**, widely used for **troubleshooting, security monitoring, and learning protocol details**. It provides deep visibility into network activity and helps professionals analyze captured packets in real-time.

---

## 🔹 **Wireshark Use Cases**
### ✅ **1. Network Troubleshooting**
- Detect **network congestion** and **failure points** 🔍
- Identify **slow connections** and **packet loss** 📉
- Locate **misconfigured network devices** 🚧

### 🔐 **2. Security Analysis**
- Detect **malicious traffic** and **rogue hosts** 👀
- Identify **unusual port activity** and **anomalous connections** 🔎
- Spot **unauthorized data exfiltration** 🛑

### 📡 **3. Protocol Investigation & Learning**
- Analyze **HTTP, FTP, SMTP, and other protocols** in-depth 📊
- Capture **real-world traffic** to understand **network behavior** 🌐
- Inspect **packet structures** for **protocol vulnerabilities** ⚡

> ⚠ **Note:** Wireshark is NOT an Intrusion Detection System (IDS); it only allows capturing and analyzing traffic. The ability to **detect network anomalies** depends on the analyst’s **knowledge and skills**.

---

## 🖥️ **Wireshark Interface & Features**
Wireshark's **Graphical User Interface (GUI)** provides an intuitive way to analyze network traffic.

### 🏗️ **Wireshark Main Sections**
| **Section** | **Description** |
|------------|---------------|
| **Toolbar** | Quick access to filtering, sorting, exporting, and merging captures |
| **Display Filter Bar** | Allows filtering specific packets using queries |
| **Recent Files** | Quickly access recently analyzed PCAP files |
| **Capture Filter & Interfaces** | Lists available network interfaces for live traffic capture |
| **Status Bar** | Displays Wireshark’s status, profile, and packet statistics |

🔹 **Example Wireshark GUI:**
![Wireshark GUI](https://www.wireshark.org/assets/img/screenshots/ws-main.png)

---

## 📂 **Loading & Merging PCAP Files**
Wireshark allows users to analyze previously captured traffic stored in **PCAP (Packet Capture) files**.

### 🔄 **Loading a PCAP File**
- Open Wireshark and **drag & drop** the PCAP file into the interface.
- Use **File → Open** or double-click the file.

### 🔀 **Merging PCAP Files**
1️⃣ Click **File → Merge**  
2️⃣ Select the second PCAP file to merge.  
3️⃣ Save the new **combined** PCAP file.  

📌 **Why merge PCAPs?**
- Combine **multiple captures** for a broader analysis.
- Merge **related sessions** from different network points.

---

## 📊 **Packet Structure & Analysis**
Wireshark presents packets in **three panes** for better understanding.

| **Pane** | **Function** |
|---------|------------|
| **Packet List Pane** | Displays **all captured packets** (Source, Destination, Protocol, Info) |
| **Packet Details Pane** | Shows **decoded protocol breakdown** (e.g., TCP, HTTP headers) |
| **Packet Bytes Pane** | Displays **raw hexadecimal & ASCII** representation |

🔹 **Example of Packet Analysis**
- Click a packet to **inspect details**.
- Use filters to **narrow down specific traffic**.

---

## 🎨 **Packet Coloring Rules**
Wireshark **color-codes packets** to help analysts quickly spot traffic patterns.

### ✅ **Default Coloring**
| **Color** | **Meaning** |
|----------|------------|
| 🟩 Green | TCP traffic |
| 🟦 Blue | UDP traffic |
| 🟥 Red | Malformed or suspicious packets |
| 🟨 Yellow | ARP/DNS requests |

### 🎨 **Creating Custom Coloring Rules**
1️⃣ Click **View → Coloring Rules**  
2️⃣ Add a **custom rule** (e.g., flagging suspicious traffic)  
3️⃣ Enable **Colorize Packet List**  

---

## 🌐 **Traffic Sniffing – Live Capture**
Wireshark allows **real-time packet sniffing** from active network interfaces.

| **Button** | **Action** |
|-----------|----------|
| 🟦 **Blue Shark** | Start capturing packets |
| 🔴 **Red Square** | Stop capturing |
| 🟩 **Green Play** | Restart capture |

### **Live Capture Tips:**
✔ **Use capture filters** to limit noise (`tcp port 80` for HTTP traffic).  
✔ **Start small** – avoid capturing **entire network** traffic at once!  
✔ **Save captures** to analyze later.

---

## 🔍 **Viewing File Details**
To see **capture details**, navigate to:
📌 **Statistics → Capture File Properties**  
or  
📌 Click the **PCAP icon (bottom-left corner)**

### **Useful File Details**
- **File hash** (MD5, SHA-256) for integrity verification.
- **Capture start & end time** for timeline analysis.
- **Total packets captured** for quick insights.

---

## 🚀 **Conclusion**
Wireshark is an **essential tool** for:
- **Network troubleshooting** 🔧
- **Security investigation** 🔐
- **Protocol learning & research** 🧠

💡 **Pro Tips**
- Learn **filtering techniques** for efficient analysis.  
- Use **color coding** to identify anomalies quickly.  
- Regularly update **Wireshark** for new protocol support.  

---
🔎 **Next Steps**  
🔹 Master **Wireshark Filters** for targeted analysis (TCP, HTTP, DNS).  
🔹 Learn **conversation tracking** to follow specific connections.  
🔹 Explore **exporting & reporting** captured data.  

💻 **Stay Curious, Keep Analyzing!**

---
# 🕵️ **2.Wireshark Packet Dissection & OSI Layer Breakdown**

Packet dissection, also known as **protocol dissection**, allows us to analyze **network packets in detail** by breaking them down into **OSI model layers**. Wireshark supports **hundreds of protocols** and enables users to **inspect network traffic at different layers**.

---

## 🏗️ **Packet Dissection in Wireshark**
When a packet is captured, it consists of **5 to 7 layers** based on the **OSI model**. By analyzing these layers, we can:
✔ Investigate **packet structure** 🔍  
✔ Detect **network anomalies** 🛑  
✔ Analyze **protocol behavior** 🌐  

> **Note:** This section assumes **basic OSI model knowledge**.

---

## 🔹 **Packet Dissection & OSI Model Breakdown**
### **Step 1: Open Packet Details**
1️⃣ Click on a **packet** in the **Packet List Pane** to view its details.  
2️⃣ The **Packet Details Pane** will highlight **different OSI layers**.  
3️⃣ The **Packet Bytes Pane** shows the **hexadecimal and ASCII representation**.

> **Pro Tip:** Double-clicking a packet **opens its details in a new window** for deeper inspection.

---

## 🖥️ **Understanding the OSI Layers in Wireshark**
When analyzing packets, Wireshark breaks them down into **distinct OSI layers**:

| **OSI Layer** | **Layer Number** | **Description** | **Example Data in Wireshark** |
|--------------|----------------|----------------|-------------------------|
| **Physical** | **Layer 1** | Frame-level details, time received, packet size | `Frame 27: 66 bytes on wire` |
| **Data Link** | **Layer 2** | MAC addresses, Ethernet or WiFi headers | `Source MAC: 00:1A:2B:3C:4D:5E` |
| **Network** | **Layer 3** | Source and destination IP addresses | `Source IP: 192.168.1.5 → Destination IP: 8.8.8.8` |
| **Transport** | **Layer 4** | TCP/UDP headers, ports, retransmissions | `Protocol: TCP, Src Port: 443, Dst Port: 55678` |
| **Session** | **Layer 5** | Protocol communication management | `Session ID, Handshake Details` |
| **Presentation** | **Layer 6** | Encryption, encoding, and compression | `TLS, MIME, JPEG, UTF-8 encoding` |
| **Application** | **Layer 7** | HTTP, FTP, SMTP, DNS, SMB requests and responses | `GET /index.html HTTP/1.1` |

---

## 🕵️‍♂️ **Deep-Dive into Packet Dissection**
### 🔹 **1️⃣ Frame (Layer 1 – Physical)**
- Displays **packet size**, **time captured**, and **frame number**.
- Example:  
```plaintext
  Frame 27: 66 bytes on wire (528 bits), 66 bytes captured
```

### 🔹 **2️⃣ MAC Addresses (Layer 2 – Data Link)**

- Shows **source and destination MAC addresses** (Ethernet/WiFi).
- Example:
    
    ```plaintext
    Ethernet II, Src: 00:1A:2B:3C:4D:5E, Dst: 11:22:33:44:55:66
    ```
    

### 🔹 **3️⃣ IP Addresses (Layer 3 – Network)**

- Displays **source and destination IP addresses**.
- Example:
    
    ```plaintext
    Internet Protocol Version 4, Src: 192.168.1.5, Dst: 8.8.8.8
    ```
    

### 🔹 **4️⃣ TCP/UDP Details (Layer 4 – Transport)**

- Shows **TCP/UDP headers, source/destination ports, sequence numbers**.
- Detects **packet retransmissions & errors**.
- Example:
    
    ```plaintext
    Transmission Control Protocol, Src Port: 443, Dst Port: 55678
    Seq: 123456, Ack: 654321
    ```
    

### 🔹 **5️⃣ Protocol-Specific Details (Layer 5 – Session)**

- Example:
    
    ```plaintext
    Session ID: 0x5f6e9a23
    ```
    

### 🔹 **6️⃣ Encoded Data (Layer 6 – Presentation)**

- Shows **encryption, encoding, and compression**.
- Example:
    
    ```plaintext
    MIME Type: text/html; charset=UTF-8
    ```
    

### 🔹 **7️⃣ Application Protocol Data (Layer 7 – Application)**

- Shows **protocol-specific details** (HTTP, FTP, DNS, etc.).
- Example:
    
    ```plaintext
    Hypertext Transfer Protocol
    GET /index.html HTTP/1.1
    Host: example.com
    ```
    

---

## 🛠️ **Protocol Errors & Application Data**

🔹 **Protocol Errors:**

- TCP retransmissions
- Out-of-order packets
- Fragmented packets

🔹 **Application Data:**

- Captures **full HTTP requests**, **FTP file transfers**, **SMTP emails**, etc.
- Example: Viewing **GET request & HTML response** from a web page capture.

---

## 🎯 **Key Takeaways**

✔ **Packet dissection** follows the **OSI model structure**.  
✔ Each captured packet contains **multiple OSI layers**.  
✔ **Wireshark decodes protocols** at every layer for detailed analysis.  
✔ Clicking on a packet **highlights its corresponding bytes** in the raw data pane.

---

## 🚀 **Next Steps**

🔹 Learn **Wireshark Filters** to focus on specific traffic.  
🔹 Master **Protocol Analysis** (HTTP, FTP, SMTP, DNS).  
🔹 Use **Color Coding & Conversation Filters** to identify network anomalies.

🛠️ **Get Hands-On**: Open Wireshark, load a **PCAP file**, and analyze the packet details step by step!

💡 **Stay Curious, Keep Analyzing!**

---
# 🕵️ **3. Wireshark Advanced Packet Analysis & Expert Info**

Wireshark provides powerful **packet tracking, searching, marking, exporting, and expert analysis** tools to help analysts efficiently investigate network captures.

---

## 📌 **Packet Numbers & Navigation**
Every captured packet in Wireshark gets **a unique number** to help with:
✔ **Tracking events** in large captures  
✔ **Navigating through packets** quickly  
✔ **Referencing specific packets** during investigations  

### 🔹 **Go to a Specific Packet**
Use the **"Go" menu** or **toolbar** to navigate:
- **Packet Up/Down:** Move between packets sequentially.
- **Find Next in Conversation:** Jump to the next related packet in a connection.

---

## 🔍 **Finding Packets**
Wireshark allows searching for **specific packet content** using the **"Edit → Find Packet"** menu.

### 🔹 **Types of Searches**
1️⃣ **Display Filter:** Uses Wireshark’s filtering language to find packets.  
2️⃣ **Hex Search:** Searches raw hexadecimal data within packets.  
3️⃣ **String Search:** Searches plain-text values (case-insensitive by default).  
4️⃣ **Regex Search:** Uses regular expressions for complex pattern matching.  

### 🔹 **Search Scope**
✔ **Packet List Pane:** Searches high-level summary (e.g., IP addresses, protocols).  
✔ **Packet Details Pane:** Searches protocol fields (e.g., TCP flags, HTTP headers).  
✔ **Packet Bytes Pane:** Searches raw data content (e.g., passwords, file contents).  

> **Pro Tip:** If searching for **HTTP requests**, ensure the **Packet Details Pane** is selected.

---

## ✅ **Marking Packets**
Marking packets helps **flag critical packets** for later review.

### 🔹 **How to Mark a Packet**
- **Right-click** → "Mark/Unmark Packet"
- **Edit Menu** → "Mark Packet"

🖤 **Marked packets turn black** and stand out in the capture.  
🚨 **Marked packets are not saved when closing Wireshark**.

---

## 📝 **Adding Packet Comments**
Packet comments **help analysts document findings** for later reference.

### 🔹 **How to Add Comments**
1️⃣ **Right-click on a packet** → "Packet Comment"  
2️⃣ **Enter your comment**  
3️⃣ **Click Save**  

✔ Unlike **marked packets**, **comments are saved** within the capture file.

---

## 📤 **Exporting Packets**
Large capture files can contain **thousands of packets**. Exporting allows analysts to **extract only relevant packets**.

### 🔹 **How to Export Packets**
1️⃣ **File Menu** → "Export Specified Packets"  
2️⃣ **Choose filtering options** (e.g., time range, marked packets)  
3️⃣ **Save the extracted capture**  

✔ Helps **share only suspicious traffic** without including unnecessary data.

---

## 📁 **Extracting Transferred Files**
Wireshark can **reconstruct and extract files** transferred over certain protocols.

### 🔹 **Supported Protocols**
📂 **HTTP** (Web downloads)  
📂 **IMF** (Email attachments)  
📂 **SMB** (Windows file shares)  
📂 **TFTP** (Trivial File Transfer Protocol)  

### 🔹 **How to Export Files**
1️⃣ **File Menu** → "Export Objects"  
2️⃣ **Select the protocol (e.g., HTTP, SMB, TFTP)**  
3️⃣ **Choose the file(s) to extract**  

✔ Useful for **forensic analysis** of downloaded files or **malware investigation**.

---

## 🕰️ **Time Display Format**
By default, Wireshark **timestamps packets** as "Seconds Since Capture Start."  
You can change this to **UTC time for better readability**.

### 🔹 **How to Change Time Format**
1️⃣ **View Menu** → "Time Display Format"  
2️⃣ Select **your preferred format** (e.g., Absolute Time, UTC)  

✔ Helps **synchronize packet events** across different logs.

---

## 🚨 **Wireshark Expert Info**
Wireshark **automatically detects protocol anomalies** and **network issues**.

### 🔹 **How to View Expert Info**
1️⃣ **Bottom Left Status Bar** → Click on the **Expert Info Panel**  
2️⃣ **Analyze Menu** → "Expert Information"  

### 🔹 **Severity Levels**
| **Severity** | **Color** | **Meaning** |
|-------------|----------|-------------|
| **Chat** | 🔵 Blue | Normal protocol behavior |
| **Note** | 🔷 Cyan | Notable event (e.g., app error code) |
| **Warning** | 🟡 Yellow | Suspicious activity (e.g., high retransmissions) |
| **Error** | 🔴 Red | Critical issue (e.g., malformed packets, checksum errors) |

---

## 🔍 **Common Expert Info Groups**
| **Group** | **Description** |
|----------|----------------|
| ✅ **Checksum Errors** | Invalid checksums indicate **packet corruption** |
| ✅ **Malformed Packets** | Indicates **protocol errors** (possible attack or misconfiguration) |
| ✅ **Deprecated Usage** | Uses outdated or **unsafe protocols** |

✔ Helps quickly **spot security threats & misconfigurations**.

---

## 🎯 **Key Takeaways**
✔ **Packet Numbers** help track events and navigate captures.  
✔ **Finding Packets** allows filtering by text, hex, regex, or display filters.  
✔ **Marking Packets** makes them easier to review (but resets when closing Wireshark).  
✔ **Packet Comments** are saved within the capture for later analysis.  
✔ **Exporting Packets** extracts only relevant data.  
✔ **Extracting Files** recovers transferred files from captures.  
✔ **Time Display Format** can be adjusted for **better event correlation**.  
✔ **Expert Info Analysis** highlights **network anomalies & security issues**.  

---

## 🚀 **Next Steps**
🔹 **Learn Advanced Wireshark Filters** to isolate suspicious traffic.  
🔹 **Use Wireshark Statistics & Flow Graphs** for deeper analysis.  
🔹 **Practice Analyzing PCAPs** to improve detection skills.

🛠️ **Get Hands-On:** Open a Wireshark capture and explore the **Expert Info** panel!

---
# 🎯 **4. Wireshark Packet Filtering & Stream Analysis**

Wireshark provides powerful **packet filtering** options to help analysts quickly narrow down network traffic and focus on critical events.

---

## 🛠️ **Types of Filters**
Wireshark supports **two types of filtering approaches**:

| **Filter Type**  | **Purpose** |
|----------------|------------|
| **Capture Filters** | Captures only packets that match a filter **before** saving them. |
| **Display Filters** | Hides non-matching packets from view **without modifying** the capture. |

**📝 Focus:** We will focus on **Display Filters**, as they are the primary tool for analysis.

---

## 🔍 **Applying Filters**
Wireshark allows filtering traffic using **queries** or the **right-click menu**.

> **Golden Rule**: _If you can click on it, you can filter it!_

### ✅ **Apply as Filter**
✔ Right-click on a field → **Apply as Filter**  
✔ **Filters the selected value** and removes other packets from view.  

> **Example:** To filter packets from a single IP address, right-click on the IP in the Packet Details Pane and select _Apply as Filter → Selected_.

---

## 🔄 **Filtering Conversations**
When you filter a single entity (e.g., one IP address), it **isolates only that value**.  
But what if you want to track **all linked packets in a session**?

### ✅ **Conversation Filter**
✔ **Shows all packets linked** to a conversation (IP/port-based).  
✔ Right-click on a packet → **Conversation Filter** (TCP, UDP, IP, etc.).  
✔ Hides all unrelated packets.

> **Example:** To analyze a **TCP handshake**, apply a **TCP Conversation Filter**.

---

## 🎨 **Colourise Conversation**
Instead of hiding unrelated packets, **Colourise Conversation** highlights them.

✔ Uses **coloring rules** to visually separate traffic.  
✔ Right-click on a packet → **View → Colourise Conversation**.  
✔ Does not change the applied Display Filter.  

> **Example:** Track **suspicious traffic** while keeping other packets visible.

---

## ⌨️ **Prepare as Filter**
Similar to _Apply as Filter_, but **does not apply** the filter immediately.

✔ Right-click → **Prepare as Filter**  
✔ Adds the query to the filter bar for **manual execution**.  
✔ Useful for **combining filters** with `AND`/`OR`.

> **Example:** Create a filter for both **an IP and a port** before applying.

---

## 📊 **Apply as Column**
By default, Wireshark shows **basic packet info** in the Packet List Pane.

✔ Right-click a field → **Apply as Column**  
✔ Adds the selected field as a **custom column**.  
✔ Enables **quick comparison** across packets.

> **Example:** Add **TLS Version** as a column to quickly detect **insecure connections**.

---

## 🔗 **Follow Stream**
Wireshark **reconstructs protocol streams** to display complete conversations.

✔ Right-click on a packet → **Follow TCP/UDP/HTTP Stream**  
✔ Opens a **dialogue box** showing the **full request/response**.  
✔ **Client requests** appear in **red**, **server responses** in **blue**.  

> **Example:** Extract **HTTP login credentials** from an unencrypted session.

### ✅ **Key Benefits of Following Streams**
✔ View **full protocol conversations** (e.g., HTTP requests, FTP commands).  
✔ Detect **exfiltrated data** (e.g., plaintext passwords).  
✔ Extract **sent/received files** in protocols like FTP.

🛑 **Note:** _Following a stream **applies a filter** automatically._  
To **remove it**, click the ❌ (clear filter) button.

---

## 🏆 **Key Takeaways**
✔ **Apply as Filter** to isolate specific values (e.g., IP, port).  
✔ **Conversation Filter** to track related sessions.  
✔ **Colourise Conversation** to highlight packets without filtering.  
✔ **Prepare as Filter** to build complex queries before applying.  
✔ **Apply as Column** to add useful fields for quick comparison.  
✔ **Follow Stream** to reconstruct **full conversations**.

🔎 **Next Steps:**  
🔹 Practice using filters on a **sample PCAP**.  
🔹 Combine multiple filters to **pinpoint anomalies**.  
🔹 Use **Follow Stream** to extract **plaintext credentials**.

🚀 **Wireshark mastery starts with mastering filters!**
