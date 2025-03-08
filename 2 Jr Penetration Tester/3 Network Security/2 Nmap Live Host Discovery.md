# **1. Introduction to Nmap Host Discovery**

---

## **📌 1.1 Why Do We Need Host Discovery?**

Before launching a **port scan**, we need to determine which **systems are online** to avoid **wasting time** scanning inactive hosts. Host discovery answers two essential questions:

- **Which systems are up?**
- **How can we efficiently find them?**

🔍 **Nmap** is the **industry standard** tool for this task. It allows us to **actively discover** hosts on a network before moving on to port scanning.

---

## **📌 1.2 What is Nmap?**

**Nmap (Network Mapper)** is a **free, open-source** network scanning tool developed by **Gordon Lyon (Fyodor)** in **1997**. It is widely used for:

- **Host discovery** (finding active machines).
- **Service enumeration** (identifying running services).
- **OS detection** (determining operating systems).
- **Vulnerability scanning** (via its scripting engine).

🎯 **Why use Nmap?**

- **Efficient and fast** – Avoids scanning inactive hosts.
- **Flexible** – Supports multiple scanning techniques.
- **Customizable** – Extendable through scripts (NSE: Nmap Scripting Engine).

---

## **📌 1.3 Steps in a Typical Nmap Scan**

A full **Nmap scan** typically follows these steps:

1️⃣ **Host Discovery** – Identifies live systems before scanning ports.  
2️⃣ **Port Scanning** – Finds **open ports** on detected hosts.  
3️⃣ **Service and OS Detection** – Determines **running services** and **operating systems**.  
4️⃣ **Vulnerability Scanning (Optional)** – Uses **scripts** to check for weaknesses.

---

## **📌 1.4 Host Discovery Techniques in Nmap**

Nmap employs **several methods** to discover live hosts:

### **🔹 1. ARP Scan (Address Resolution Protocol)**

- **Best for LAN (Local Area Network) scans**.
- **Fast and accurate** – Checks for MAC addresses.
- Used automatically when scanning a **local subnet**.

📌 **Example:**

```bash
nmap -PR 192.168.1.1/24
```

📝 **Note:** ARP scans **only work on local networks**.

---

### **🔹 2. ICMP Ping Scan**

- Uses **ICMP Echo Requests** (ping packets).
- Identifies hosts that **respond to pings**.
- Some firewalls **block ICMP**, making this unreliable on hardened networks.

📌 **Example:**

```bash
nmap -PE 192.168.1.1/24
```

📝 **Note:** If ICMP is blocked, this scan may **not** return accurate results.

---

### **🔹 3. TCP/UDP Ping Scan**

- Sends **TCP SYN packets** to common ports (e.g., **80, 443, 22**).
- **Useful when ICMP is blocked**.
- Also detects **firewall filtering**.

📌 **Example:**

```bash
nmap -PS80,443,22 192.168.1.1/24
```

📝 **Tip:** Use **multiple ports** to increase detection accuracy.

---

## **📌 1.5 Alternative Host Discovery Tools**

Although Nmap is the **most commonly used** tool, **other scanners** specialize in host discovery:

### **🔹 1. arp-scan**

- **Quickly identifies active hosts** in a **local network**.
- Uses **ARP requests** (faster than ICMP/TCP).
- **Bypasses firewalls** that block ICMP.

📌 **Example:**

```bash
arp-scan --localnet
```

---

### **🔹 2. masscan**

- **Massively parallel scanner** for high-speed host discovery.
- Can scan the **entire internet** in minutes.
- Similar syntax to Nmap but **much faster**.

📌 **Example:**

```bash
masscan -p80,443,22 192.168.1.1/24 --rate 1000
```

🚀 **masscan is extremely fast** but lacks **detailed service detection**.

---

## **📌 1.6 Summary**

|Method|Description|Best Use Case|
|---|---|---|
|**ARP Scan**|Uses MAC addresses to detect hosts|Fastest for LAN scans|
|**ICMP Ping**|Sends ICMP Echo Requests|Basic reachability check|
|**TCP Ping**|Sends TCP SYN to ports (e.g., 80, 443, 22)|When ICMP is blocked|
|**arp-scan**|Uses ARP for fast host discovery|Best for internal networks|
|**masscan**|High-speed scanning tool|Internet-wide host discovery|

---

## **📌 1.7 Next Steps**

Now that we understand **host discovery**, the next step is **scanning for open ports**. In the next room, we will cover: ✅ **Basic Nmap port scanning techniques.**  
✅ **Advanced scanning (stealth scans, fragmented scans).**  
✅ **Detecting firewall and IDS evasion techniques.**

🚀 **Let’s move forward and start scanning networks efficiently!**

---
# **2. Understanding Network Segments and Subnets**

---

## **📌 2.1 What is a Network Segment?**

A **network segment** refers to a group of computers connected to the same **physical** medium, such as:

- **Ethernet switch**
- **WiFi access point**
- **Hub or repeater**

💡 **Key takeaway:** A **network segment** is a **physical** connection between devices.

---

## **📌 2.2 What is a Subnetwork (Subnet)?**

A **subnet** is a **logical grouping** of IP addresses within a larger network, connected through a **router**.

🚀 **Key Differences:**

|Term|Description|
|---|---|
|**Network Segment**|Physical connection (e.g., Ethernet switch, WiFi)|
|**Subnet**|Logical grouping of IP addresses|

---

## **📌 2.3 Subnet Mask and CIDR Notation**

Subnets are often described using **CIDR notation** (e.g., `/16`, `/24`), which defines the **subnet mask**:

|CIDR|Subnet Mask|Number of Hosts|
|---|---|---|
|`/16`|**255.255.0.0**|~65,000 hosts|
|`/24`|**255.255.255.0**|~250 hosts|

💡 **Example:**

- **10.1.100.0/24** can accommodate **up to 250 hosts**.
- **10.1.0.0/16** can accommodate **up to 65,000 hosts**.

📌 **Why does this matter?**

- The **larger the subnet**, the more IP addresses available.
- **Subnet masks help define network boundaries** for routing.

---

## **📌 2.4 Discovering Live Hosts in a Subnet**

To **identify active devices** within a **subnet**, we use **Active Reconnaissance** techniques such as **ARP scanning**.

### **🔹 1. ARP (Address Resolution Protocol)**

- **Used within a local subnet** to resolve **IP addresses** to **MAC addresses**.
- **Only works for directly connected networks** (not routed across subnets).

📌 **Example ARP Scan (Local Network Only)**

```bash
arp-scan --localnet
```

📝 **Note:**

- **If you are in Network A (10.1.100.0/24)**, ARP scanning will only work **inside** this subnet.
- **ARP does not work across routers** since it operates at the **link layer** (Layer 2).

---

## **📌 2.5 What Happens If You Scan a Different Subnet?**

If you scan a **different subnet**, your packets will:

- Be **routed through a default gateway** (router).
- **Not use ARP**, since **ARP does not cross routers**.
- Instead, use **ICMP, TCP, or UDP scanning techniques**.

📌 **Example TCP Ping Scan (for remote subnets)**

```bash
nmap -PS80,443 10.1.200.0/24
```

📝 **Tip:**

- **Use ARP scanning for local networks**.
- **Use TCP/ICMP scanning for remote networks**.

---

## **📌 2.6 Summary**

|Method|Works Across Subnets?|Used For|
|---|---|---|
|**ARP Scan**|❌ No|**Fast discovery** within **local subnet**|
|**ICMP Ping Scan**|✅ Yes|Checking **if remote hosts respond**|
|**TCP SYN Scan**|✅ Yes|Checking **for open ports on remote hosts**|
|**UDP Scan**|✅ Yes|Detecting **UDP services on remote hosts**|

🚀 **Next Steps:** Now that we understand **network segments and subnets**, we can start **scanning networks using Nmap and other tools!**

---
# **3. Specifying Targets in Nmap**

---

## **📌 3.1 How to Define Scan Targets?**

When using **Nmap**, you need to specify the **targets** you want to scan. You can define:

1. **A single IP or hostname**
2. **A range of IPs**
3. **A subnet**
4. **A list of targets from a file**

---

## **📌 3.2 Different Ways to Specify Targets**

### **🔹 1. Scanning a Single Host**

```bash
nmap MACHINE_IP
nmap scanme.nmap.org
```

- This scans **one target** (either an IP or a hostname).

### **🔹 2. Scanning Multiple Hosts (List)**

```bash
nmap MACHINE_IP scanme.nmap.org example.com
```

- This scans **three different hosts**.

### **🔹 3. Scanning an IP Range**

```bash
nmap 10.11.12.15-20
```

- This scans **six IPs**:
    - `10.11.12.15`
    - `10.11.12.16`
    - `10.11.12.17`
    - `10.11.12.18`
    - `10.11.12.19`
    - `10.11.12.20`

### **🔹 4. Scanning a Subnet**

```bash
nmap MACHINE_IP/30
```

- **CIDR notation** (`/30`) means **four IPs** will be scanned.

### **🔹 5. Scanning from a File**

```bash
nmap -iL list_of_hosts.txt
```

- `list_of_hosts.txt` should contain **one IP/hostname per line**.

---

## **📌 3.3 Checking Targets Without Scanning**

💡 **Before launching a full scan, you can list the targets Nmap will scan.**

```bash
nmap -sL TARGETS
```

✔ **This does NOT scan the targets!**  
✔ **It only lists them and tries a reverse DNS lookup.**

🚀 **Example:**

```bash
nmap -sL 10.11.12.15-20
```

✔ **Shows the list of IPs** that will be scanned.  
✔ **Tries to resolve DNS names for the targets.**

💡 **Skipping DNS Resolution**

```bash
nmap -sL 10.11.12.15-20 -n
```

✔ **This skips the reverse DNS lookup** for faster results.

---

## **📌 3.4 Summary**

| Target Specification   | Command Example   | Description             |
| ---------------------- | ----------------- | ----------------------- |
| **Single IP/Hostname** | `nmap MACHINE_IP` | Scan one IP or hostname |
| **Multiple Targets**   | `nmap 10.10.10.1  |                         |

---
# **4. Using Different Protocols for Host Discovery**

---

## **📌 4.1 Overview of Protocols for Scanning**

When performing **host discovery**, scanners leverage different **protocols** across the **TCP/IP model** to detect live hosts. The most commonly used protocols are:

|**Layer**|**Protocol**|**Purpose**|
|---|---|---|
|**Link Layer**|ARP|Resolving MAC addresses in a local subnet|
|**Network Layer**|ICMP|Sending Echo Requests (Ping) to check if a host is up|
|**Transport Layer**|TCP|Sending SYN packets to check if a port responds|
|**Transport Layer**|UDP|Sending UDP packets to common services|

Each protocol is useful in different **scenarios** depending on the **network configuration and security measures** in place.

---

## **📌 4.2 Using ARP for Host Discovery**

### **🔹 What is ARP?**

- ARP (**Address Resolution Protocol**) operates at the **Link Layer**.
- It is used to **find the MAC address** of a device based on its **IP address**.
- Works **only within the same subnet** (does not pass routers).

### **🔹 How ARP Scans Work**

- The scanner sends an **ARP request**:  
    _"Who has IP 192.168.1.10? Tell me your MAC address."_
- If the system is online, it responds with its **MAC address**.
- ARP scans **bypass firewalls** because they work at the **Link Layer**.

### **🔹 Running an ARP Scan with Nmap**

```bash
nmap -PR 192.168.1.0/24
```

✔ **Best for scanning local networks**  
✔ **Faster than other scanning methods**

🚀 **Alternative:** Using `arp-scan`

```bash
sudo arp-scan -l
```

✔ **Quickly identifies all devices in the local subnet**.

---

## **📌 4.3 Using ICMP (Ping) for Host Discovery**

### **🔹 What is ICMP?**

- ICMP (**Internet Control Message Protocol**) operates at the **Network Layer**.
- **Ping (ICMP Echo Request)** is the most common method to check if a host is **online**.
- The target **responds** with an **ICMP Echo Reply** if it is up.

### **🔹 Running an ICMP Ping Scan with Nmap**

```bash
nmap -sn 192.168.1.0/24
```

✔ **Fast way to check if hosts are online**  
✔ **Does NOT scan ports, only discovers live hosts**

💡 **What if Ping is Blocked?**

- Many **firewalls block ICMP** to prevent reconnaissance.
- If ICMP is blocked, **use TCP or UDP scanning instead**.

---

## **📌 4.4 Using TCP for Host Discovery**

### **🔹 What is TCP SYN Scanning?**

- TCP is a **Transport Layer** protocol used for **reliable connections**.
- A scanner can send a **TCP SYN packet** to check if a **port is open**.
- If the target **replies with SYN-ACK**, it means the **host is online**.

### **🔹 Running a TCP Ping Scan with Nmap**

```bash
nmap -PS80,443 192.168.1.0/24
```

✔ **Good for discovering hosts when ICMP is blocked**  
✔ **Useful for scanning web servers (port 80 & 443)**

🚀 **Alternative: Using Masscan for Fast Scanning**

```bash
sudo masscan -p80,443 --rate=10000 192.168.1.0/24
```

✔ **Much faster than Nmap** (but no detailed analysis).

---

## **📌 4.5 Using UDP for Host Discovery**

### **🔹 What is UDP Scanning?**

- UDP is **connectionless** and does not guarantee delivery.
- Many services use UDP (**DNS, SNMP, DHCP, etc.**).
- Some devices will **respond to UDP packets**, indicating that they are **online**.

### **🔹 Running a UDP Scan with Nmap**

```bash
nmap -PU53,161 192.168.1.0/24
```

✔ **Good for finding DNS and SNMP servers**  
✔ **Slower than TCP scans because UDP does not always respond**

---

## **📌 4.6 Summary of Host Discovery Methods**

|**Method**|**Command**|**Best Use Case**|
|---|---|---|
|**ARP Scan**|`nmap -PR 192.168.1.0/24`|**Best for LAN scanning (bypasses firewalls)**|
|**ICMP Ping Scan**|`nmap -sn 192.168.1.0/24`|**Fastest scan, but may be blocked**|
|**TCP SYN Scan**|`nmap -PS80,443 192.168.1.0/24`|**Good for bypassing ICMP filters**|
|**UDP Scan**|`nmap -PU53,161 192.168.1.0/24`|**Useful for detecting UDP services**|
|**Fastest Mass Scan**|`sudo masscan -p80,443 --rate=10000 192.168.1.0/24`|**Ultra-fast TCP scanning**|

---

### 🚀 **Next Step:**

Now that we understand different **host discovery techniques**, we will move on to **detailed Nmap scanning methods!**

---
# **5. Using ARP for Host Discovery**

---

## **📌 5.1 What is ARP Scanning?**

- **ARP (Address Resolution Protocol)** operates at the **Link Layer**.
- It is used to **map an IP address to a MAC address** for communication within a local subnet.
- ARP **does not traverse routers**, meaning it can only scan **hosts within the same subnet**.
- An **ARP scan** is **faster and more reliable** than other host discovery methods on a local network.

---

## **📌 5.2 How ARP Scanning Works**

1. The scanner sends an **ARP request**:
    - Example:  
        _"Who has 192.168.1.10? Tell me your MAC address."_
2. If the target is **online**, it responds with an **ARP reply** containing its **MAC address**.
3. The scanner marks the host as **alive**.

💡 **Key Benefit:**  
Even if **firewalls block ICMP or TCP requests**, ARP scans **still work** because they operate at the **Link Layer**.

---

## **📌 5.3 Running an ARP Scan with Nmap**

### **🔹 Basic ARP Scan**

```bash
sudo nmap -PR -sn 192.168.1.0/24
```

✔ **Scans all hosts in the subnet using ARP**  
✔ **Bypasses firewalls that block ICMP/TCP scans**  
✔ **Faster than other host discovery methods**

### **🔹 Example Output**

```bash
pentester@TryHackMe$ sudo nmap -PR -sn 10.10.210.6/24

Starting Nmap 7.60 ( https://nmap.org ) at 2021-09-02 07:12 BST
Nmap scan report for 10.10.210.75
Host is up (0.00013s latency).
MAC Address: 02:83:75:3A:F2:89 (Unknown)

Nmap scan report for 10.10.210.100
Host is up (-0.100s latency).
MAC Address: 02:63:D0:1B:2D:CD (Unknown)

Nmap scan report for 10.10.210.165
Host is up (0.00025s latency).
MAC Address: 02:59:79:4F:17:B7 (Unknown)

Nmap done: 256 IP addresses (4 hosts up) scanned in 3.12 seconds
```

✔ **ARP scan detected 4 live hosts in the subnet.**  
✔ **Returned MAC addresses and response times.**

---

## **📌 5.4 Alternative ARP Scanner: `arp-scan`**

### **🔹 What is `arp-scan`?**

- A dedicated ARP scanner that **only** uses ARP for host discovery.
- **Faster and more lightweight** than Nmap for local network scans.

### **🔹 Running an ARP Scan with `arp-scan`**

```bash
sudo arp-scan -l
```

✔ **Scans the local subnet automatically**  
✔ **Bypasses firewalls and security filters**

🚀 **To scan a specific network interface:**

```bash
sudo arp-scan -I eth0 -l
```

✔ **Scans only the `eth0` interface**

### **🔹 Example Output**

```bash
pentester@TryHackMe$ sudo arp-scan 10.10.210.6/24

Interface: eth0, datalink type: EN10MB (Ethernet)
Starting arp-scan 1.9 with 256 hosts

10.10.210.75  02:83:75:3a:f2:89  (Unknown)
10.10.210.100 02:63:d0:1b:2d:cd  (Unknown)
10.10.210.165 02:59:79:4f:17:b7  (Unknown)

4 packets received by filter, 0 packets dropped by kernel
Ending arp-scan: 256 hosts scanned in 2.72 seconds (93.91 hosts/sec). 3 responded
```

✔ **Same results as Nmap ARP scan but completed even faster!**

---

## **📌 5.5 Comparing ARP Scanning Tools**

|**Tool**|**Command**|**Best Use Case**|
|---|---|---|
|**Nmap ARP Scan**|`nmap -PR -sn 192.168.1.0/24`|**General-purpose, detailed output**|
|**arp-scan**|`arp-scan -l`|**Fastest ARP scanner, lightweight**|

---

## **📌 5.6 Summary**

- **ARP scanning** is the best method for discovering hosts in a **local subnet**.
- **Nmap's ARP scan** provides detailed information about live hosts and MAC addresses.
- **`arp-scan` is faster** and ideal for quick subnet sweeps.
- **Bypasses firewalls** that block ICMP and TCP scans.

🚀 **Next Step:**  
Now that we know how to **detect live hosts**, we will move on to **scanning remote networks and identifying open ports!**

---
# **6. Using ICMP for Host Discovery**

---

## **📌 6.1 What is ICMP Scanning?**

- **ICMP (Internet Control Message Protocol)** operates at the **Network Layer**.
- Used to **send echo requests (ping) to discover live hosts**.
- **Firewalls often block ICMP**, making it less reliable than ARP scanning.

### **🔹 Types of ICMP Scans**

|**Scan Type**|**ICMP Type**|**Expected Response**|
|---|---|---|
|**Echo Request (Ping)**|Type 8|Echo Reply (Type 0)|
|**Timestamp Request**|Type 13|Timestamp Reply (Type 14)|
|**Address Mask Request**|Type 17|Address Mask Reply (Type 18)|

---

## **📌 6.2 Running an ICMP Scan with Nmap**

### **🔹 Basic ICMP Echo Scan**

```bash
sudo nmap -PE -sn 192.168.1.0/24
```

✔ **Sends ICMP Echo Requests (ping) to all IPs in the subnet.**  
✔ **Hosts that reply with Echo Replies (Type 0) are marked as live.**

### **🔹 Example Output**

```bash
pentester@TryHackMe$ sudo nmap -PE -sn 10.10.68.220/24

Starting Nmap 7.60 ( https://nmap.org ) at 2021-09-02 10:16 BST
Nmap scan report for 10.10.68.50
Host is up (0.00017s latency).
MAC Address: 02:95:36:71:5B:87 (Unknown)

Nmap scan report for 10.10.68.52
Host is up (0.00017s latency).
MAC Address: 02:48:E8:BF:78:E7 (Unknown)

Nmap done: 256 IP addresses (8 hosts up) scanned in 2.11 seconds
```

✔ **Detected 8 live hosts**  
✔ **Returned MAC addresses (only for hosts on the same subnet).**

---

## **📌 6.3 Using ICMP Timestamp Requests**

### **🔹 Why Use ICMP Timestamp Requests?**

- Some firewalls block standard **ping (ICMP Type 8)** but **allow timestamp requests (ICMP Type 13).**
- Timestamp requests ask for the **current time** from the target.

### **🔹 Running an ICMP Timestamp Scan**

```bash
sudo nmap -PP -sn 192.168.1.0/24
```

✔ **Sends ICMP Timestamp Requests (Type 13).**  
✔ **Hosts that reply with Timestamp Replies (Type 14) are marked as live.**

### **🔹 Example Output**

```bash
pentester@TryHackMe$ sudo nmap -PP -sn 10.10.68.220/24

Starting Nmap 7.92 ( https://nmap.org ) at 2021-09-02 12:06 EEST
Nmap scan report for 10.10.68.50
Host is up (0.13s latency).

Nmap done: 256 IP addresses (8 hosts up) scanned in 10.93 seconds
```

✔ **Same 8 hosts detected as before.**  
✔ **Bypassed some firewall filters that block normal ICMP ping.**

---

## **📌 6.4 Using ICMP Address Mask Requests**

### **🔹 Why Use Address Mask Requests?**

- **Rarely used today**, but some older systems **still reply** to ICMP Address Mask Requests.
- Asks for the **subnet mask** of the target.
- **Most modern systems and firewalls block this request.**

### **🔹 Running an ICMP Address Mask Scan**

```bash
sudo nmap -PM -sn 192.168.1.0/24
```

✔ **Sends ICMP Address Mask Requests (Type 17).**  
✔ **Hosts that reply with Address Mask Replies (Type 18) are marked as live.**

### **🔹 Example Output**

```bash
pentester@TryHackMe$ sudo nmap -PM -sn 10.10.68.220/24

Starting Nmap 7.92 ( https://nmap.org ) at 2021-09-02 12:13 EEST
Nmap done: 256 IP addresses (0 hosts up) scanned in 52.17 seconds
```

❌ **No hosts were detected!**  
✔ **Indicates that all targets blocked ICMP Address Mask Requests.**

---

## **📌 6.5 Comparing ICMP Scanning Methods**

|**Scan Type**|**Command**|**Best Use Case**|
|---|---|---|
|**ICMP Echo Request (Ping)**|`nmap -PE -sn TARGETS`|**Standard ping scan, may be blocked by firewalls.**|
|**ICMP Timestamp Request**|`nmap -PP -sn TARGETS`|**Bypasses some firewall filters that block normal ping.**|
|**ICMP Address Mask Request**|`nmap -PM -sn TARGETS`|**Rarely used today, often blocked by firewalls.**|

---

## **📌 6.6 Summary**

- **ICMP scanning is useful but unreliable** due to firewalls blocking it.
- **ICMP Timestamp Requests** can **bypass basic firewall filters** that block ping.
- **ICMP Address Mask Requests** are mostly **obsolete** and usually **blocked**.
- **ICMP scanning works best on older, unprotected networks**.

🚀 **Next Step:**  
We will explore **TCP and UDP-based host discovery** to bypass firewalls that block ICMP!

---
# **7. Using TCP and UDP for Host Discovery**

---

## **📌 7.1 TCP SYN Ping**

### **🔹 What is TCP SYN Ping?**

- Sends a **TCP SYN** packet to a target port.
- If the **port is open**, the target responds with **SYN/ACK**.
- If the **port is closed**, the target responds with **RST (Reset)**.
- If there is **no response**, the host is likely **offline**.

### **🔹 Running a TCP SYN Ping Scan**

```bash
sudo nmap -PS -sn 192.168.1.0/24
```

✔ **Sends TCP SYN packets to discover live hosts.**  
✔ **Uses port 80 by default unless specified.**

### **🔹 Specifying Target Ports**

```bash
sudo nmap -PS22,80,443 -sn 192.168.1.0/24
```

✔ Targets ports **22 (SSH), 80 (HTTP), and 443 (HTTPS).**

### **🔹 Example Output**

```bash
pentester@TryHackMe$ sudo nmap -PS -sn 10.10.68.220/24

Starting Nmap 7.92 ( https://nmap.org ) at 2021-09-02 13:45 EEST
Nmap scan report for 10.10.68.52
Host is up (0.10s latency).
Nmap scan report for 10.10.68.121
Host is up (0.16s latency).
Nmap scan report for 10.10.68.125
Host is up (0.089s latency).
Nmap scan report for 10.10.68.134
Host is up (0.13s latency).
Nmap scan report for 10.10.68.220
Host is up (0.11s latency).
Nmap done: 256 IP addresses (5 hosts up) scanned in 17.38 seconds
```

✔ **5 live hosts detected using SYN pings.**

---

## **📌 7.2 TCP ACK Ping**

### **🔹 What is TCP ACK Ping?**

- Sends a **TCP packet with the ACK flag set**.
- If the target is **up**, it replies with an **RST (Reset)**.
- Used to **bypass firewalls** that allow established connections.

### **🔹 Running a TCP ACK Ping Scan**

```bash
sudo nmap -PA -sn 192.168.1.0/24
```

✔ **Uses port 80 by default unless specified.**

### **🔹 Specifying Target Ports**

```bash
sudo nmap -PA21,80,443 -sn 192.168.1.0/24
```

✔ Targets **port 21 (FTP), 80 (HTTP), and 443 (HTTPS).**

### **🔹 Example Output**

```bash
pentester@TryHackMe$ sudo nmap -PA -sn 10.10.68.220/24

Starting Nmap 7.92 ( https://nmap.org ) at 2021-09-02 13:46 EEST
Nmap scan report for 10.10.68.52
Host is up (0.11s latency).
Nmap scan report for 10.10.68.121
Host is up (0.12s latency).
Nmap scan report for 10.10.68.125
Host is up (0.10s latency).
Nmap scan report for 10.10.68.134
Host is up (0.10s latency).
Nmap scan report for 10.10.68.220
Host is up (0.10s latency).
Nmap done: 256 IP addresses (5 hosts up) scanned in 29.89 seconds
```

✔ **Same 5 hosts detected using ACK pings.**  
✔ **Useful when SYN packets are blocked.**

---

## **📌 7.3 UDP Ping**

### **🔹 What is UDP Ping?**

- Sends a **UDP packet** to a specified port.
- **If the port is closed**, the target responds with **ICMP Port Unreachable**.
- **If the port is open**, there is **no response** (silent confirmation).

### **🔹 Running a UDP Ping Scan**

```bash
sudo nmap -PU -sn 192.168.1.0/24
```

✔ **Uses port 40125 by default unless specified.**

### **🔹 Specifying Target Ports**

```bash
sudo nmap -PU53,161 -sn 192.168.1.0/24
```

✔ **Targets port 53 (DNS) and 161 (SNMP).**

### **🔹 Example Output**

```bash
pentester@TryHackMe$ sudo nmap -PU -sn 10.10.68.220/24

Starting Nmap 7.92 ( https://nmap.org ) at 2021-09-02 13:45 EEST
Nmap scan report for 10.10.68.52
Host is up (0.10s latency).
Nmap scan report for 10.10.68.121
Host is up (0.10s latency).
Nmap scan report for 10.10.68.125
Host is up (0.14s latency).
Nmap scan report for 10.10.68.134
Host is up (0.096s latency).
Nmap scan report for 10.10.68.220
Host is up (0.11s latency).
Nmap done: 256 IP addresses (5 hosts up) scanned in 9.20 seconds
```

✔ **Detected 5 hosts using UDP pings.**  
✔ **Bypasses firewalls that block TCP scanning.**

---

## **📌 7.4 Masscan: Fast Host Discovery**

### **🔹 What is Masscan?**

- **Masscan** is an ultra-fast **port scanner** similar to Nmap.
- Uses raw sockets to **scan millions of IPs in seconds**.
- Ideal for **large-scale network reconnaissance**.

### **🔹 Running a Masscan Scan**

```bash
sudo masscan 192.168.1.0/24 -p80
```

✔ Scans all **hosts in the subnet for port 80**.

### **🔹 Specifying Multiple Ports**

```bash
sudo masscan 192.168.1.0/24 -p22,80,443
```

✔ Scans **ports 22 (SSH), 80 (HTTP), and 443 (HTTPS).**

### **🔹 Scanning the Top 100 Ports**

```bash
sudo masscan 192.168.1.0/24 --top-ports 100
```

✔ **Scans the most commonly used ports.**

---

## **📌 7.5 Comparing Host Discovery Methods**

|**Method**|**Command**|**Best Use Case**|
|---|---|---|
|**TCP SYN Ping**|`nmap -PS -sn TARGETS`|**Fast and stealthy, works with open ports.**|
|**TCP ACK Ping**|`nmap -PA -sn TARGETS`|**Bypasses firewalls that block SYN packets.**|
|**UDP Ping**|`nmap -PU -sn TARGETS`|**Useful when TCP is blocked.**|
|**Masscan**|`masscan TARGETS -pPORTS`|**Ultra-fast scanning for large networks.**|

---

## **📌 7.6 Summary**

- **TCP SYN Ping** is **fast** and works with **open ports**.
- **TCP ACK Ping** is useful for **bypassing firewalls**.
- **UDP Ping** is useful when **TCP scanning is blocked**.
- **Masscan is extremely fast** but **less stealthy**.

🚀 **Next Step:**  
We will explore **advanced Nmap scanning techniques** to **enumerate services and vulnerabilities!**

---
# **8. Nmap DNS Handling and Reverse Lookup**

---

## **📌 8.1 Default DNS Behavior**

- **Nmap performs reverse DNS lookups on online hosts**.
- This helps **identify domains linked to IP addresses**.
- If a **DNS name is found**, it may reveal useful information.

### **🔹 Running an Nmap Scan with Default DNS Behavior**

```bash
sudo nmap -sn 192.168.1.0/24
```

✔ **Finds live hosts and attempts reverse DNS resolution.**  
✔ If an **IP resolves to a hostname**, it will be displayed.

---

## **📌 8.2 Skipping DNS Resolution (-n)**

- To **avoid DNS queries**, use the `-n` option.
- This makes **Nmap faster** and avoids **network noise**.

### **🔹 Running an Nmap Scan Without DNS Resolution**

```bash
sudo nmap -sn -n 192.168.1.0/24
```

✔ **Skips reverse-DNS resolution, reducing scan time.**  
✔ **Useful when scanning large networks.**

---

## **📌 8.3 Force DNS Lookup for All Hosts (-R)**

- **By default, Nmap only looks up live hosts.**
- The `-R` option forces **DNS lookups for all hosts**, even offline ones.

### **🔹 Running an Nmap Scan with Forced DNS Resolution**

```bash
sudo nmap -sn -R 192.168.1.0/24
```

✔ **Performs reverse-DNS lookup even if the host is offline.**  
✔ **Can be useful for discovering abandoned or misconfigured domains.**

---

## **📌 8.4 Using a Custom DNS Server (--dns-servers)**

- By default, Nmap uses **system-configured DNS servers**.
- The `--dns-servers` option **forces Nmap to use a specified DNS server**.

### **🔹 Running an Nmap Scan with a Custom DNS Server**

```bash
sudo nmap -sn --dns-servers 8.8.8.8 192.168.1.0/24
```

✔ Uses **Google's public DNS server (8.8.8.8)** for resolution.  
✔ Can **bypass local DNS restrictions** or **speed up lookups**.

---

## **📌 8.5 Comparing DNS Resolution Options**

|**Option**|**Command**|**Effect**|
|---|---|---|
|**Default**|`nmap -sn TARGETS`|Performs reverse DNS on live hosts only.|
|**Skip DNS**|`nmap -sn -n TARGETS`|**No reverse DNS**, making the scan faster.|
|**Force DNS**|`nmap -sn -R TARGETS`|Looks up DNS for **all** hosts, even offline ones.|
|**Custom DNS**|`nmap -sn --dns-servers DNS_IP TARGETS`|Uses a **specified DNS server** instead of the system default.|

---

## **📌 8.6 Summary**

- **By default**, Nmap performs **reverse-DNS lookups** on live hosts.
- Use `-n` to **disable DNS resolution** and **speed up scans**.
- Use `-R` to **force DNS lookups for all hosts**.
- Use `--dns-servers` to **specify a custom DNS resolver**.

🚀 **Next Step:**  
We will now explore **advanced host discovery techniques** and **stealth scanning** with Nmap!

----
# **9. Nmap Host Discovery Summary**

---

## **📌 9.1 Recap of Host Discovery Techniques**

- **Any response from a host indicates that it is online.**
- We covered **ARP, ICMP, TCP, and UDP scanning** for host discovery.
- Nmap allows **various scan types** to **adapt to firewall rules** and **network configurations**.

---

## **📌 9.2 Nmap Host Discovery Commands**

|**Scan Type**|**Command**|**Purpose**|
|---|---|---|
|**ARP Scan**|`sudo nmap -PR -sn MACHINE_IP/24`|Best for scanning **local networks** (fastest method).|
|**ICMP Echo Scan**|`sudo nmap -PE -sn MACHINE_IP/24`|Standard **ping scan**, but may be blocked by firewalls.|
|**ICMP Timestamp Scan**|`sudo nmap -PP -sn MACHINE_IP/24`|Uses **ICMP timestamp requests** to check for live hosts.|
|**ICMP Address Mask Scan**|`sudo nmap -PM -sn MACHINE_IP/24`|Uses **ICMP address mask requests**, but is rarely useful.|
|**TCP SYN Ping Scan**|`sudo nmap -PS22,80,443 -sn MACHINE_IP/30`|Sends **SYN packets to TCP ports** to check if hosts respond.|
|**TCP ACK Ping Scan**|`sudo nmap -PA22,80,443 -sn MACHINE_IP/30`|Sends **ACK packets**, looking for RST responses to infer live hosts.|
|**UDP Ping Scan**|`sudo nmap -PU53,161,162 -sn MACHINE_IP/30`|Sends **UDP packets** to closed ports to trigger ICMP responses.|

✔ **Add `-sn`** to perform **host discovery only** (without port scanning).  
✔ **Omitting `-sn`** makes Nmap **scan ports on live hosts** by default.

---

## **📌 9.3 DNS Handling Options**

|**Option**|**Command**|**Purpose**|
|---|---|---|
|**Skip DNS Lookups**|`-n`|**Speeds up scanning** by skipping reverse-DNS lookups.|
|**Force DNS Lookup**|`-R`|**Looks up DNS for all hosts**, including offline ones.|
|**Custom DNS Server**|`--dns-servers <IP>`|Uses **a specified DNS server** instead of system default.|

---

## **📌 9.4 Summary**

✅ **ARP Scan** is the best option for **local network scanning**.  
✅ **ICMP, TCP, and UDP scans** are useful for **bypassing firewalls**.  
✅ **Nmap uses reverse-DNS lookups by default**, but you can **skip them with `-n`** or **force them with `-R`**.  
✅ **Combining multiple scan types improves accuracy** and helps **detect firewall restrictions**.

🚀 **Next Step:**  
We will now explore **Nmap’s advanced port-scanning techniques** to **identify open services on live hosts**!