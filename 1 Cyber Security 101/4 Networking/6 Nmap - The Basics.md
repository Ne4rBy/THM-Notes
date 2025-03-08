# 📌 **1. Introduction to Nmap**

**Nmap** (Network Mapper) is an **open-source network scanner** used for **network discovery**, **service enumeration**, and **vulnerability scanning**. It was first released in **1997** and has since become a crucial tool for **system administrators**, **network engineers**, and **penetration testers**.

🎯 **Why Use Nmap?**
- 🕵️ **Find live hosts** on a network
- 🌐 **Detect open ports** and running services
- 🔍 **Identify operating systems** and service versions
- 🔒 **Assess network security** by detecting vulnerabilities

⚡ **Basic Syntax:**
```bash
nmap [OPTIONS] [TARGET]
````

Example:

```bash
nmap -sV example.com
```

This scans `example.com` to detect **running services and their versions**.

---
# 🔍 **Host Discovery with Nmap**
## 📌 **1. Specifying Targets in Nmap**

Nmap allows flexible target selection:

|**Format**|**Example**|**Description**|
|---|---|---|
|**IP Range (-)**|`192.168.0.1-10`|Scans from `192.168.0.1` to `192.168.0.10`|
|**Subnet (/)**|`192.168.0.1/24`|Scans the entire `192.168.0.0/24` subnet|
|**Hostname**|`example.thm`|Scans a single **domain name**|

---

## 📌 **2. Scanning a Local Network**

To **find live devices** in the **same subnet**, use **ARP scan** (`-sn`):

```bash
sudo nmap -sn 192.168.66.0/24
```

🎯 **Why ARP?**

- ARP scans are **faster** and **more accurate** than ping.
- Can **detect MAC addresses** to identify **device vendors**.

🔹 **Example Output:**

```plaintext
Nmap scan report for 192.168.66.1
Host is up (0.0048s latency).
MAC Address: 00:50:56:C0:00:08 (VMware, Inc.)
```

---

## 📌 **3. Scanning a Remote Network**

A **remote network** is **separated by a router**. ARP scans **won’t work**, so Nmap uses **ICMP (ping)** and **TCP/UDP requests**.

```bash
sudo nmap -sn 192.168.11.0/24
```

🎯 **How Nmap Detects Live Hosts Remotely:**

- **ICMP Echo Requests** (ping)
- **ICMP Timestamp Requests**
- **TCP SYN to Port 443**
- **TCP ACK to Port 80**

🔹 **Example Output:**

```plaintext
Nmap scan report for 192.168.11.1
Host is up (0.0021s latency).

Nmap scan report for 192.168.11.2
Host seems down.
```

🚨 If **firewalls block ICMP**, Nmap uses **TCP SYN or UDP requests**.

---

## 📌 **4. Customizing Host Discovery**

You can **control** the method Nmap uses to find live hosts:

|**Flag**|**Method**|**Example**|
|---|---|---|
|`-PS[ports]`|**TCP SYN Ping**|`nmap -PS22,80 192.168.1.0/24`|
|`-PA[ports]`|**TCP ACK Ping**|`nmap -PA443,8080 192.168.1.0/24`|
|`-PU[ports]`|**UDP Ping**|`nmap -PU53,123 192.168.1.0/24`|

---

## 📌 **5. Listing Targets Without Scanning**

To **preview the targets** before scanning, use the **list scan** (`-sL`):

```bash
nmap -sL 192.168.0.1/24
```

🎯 **Does NOT send any packets**—just lists IPs.

🔹 **Example Output:**

```plaintext
Nmap scan report for 192.168.0.1 (router)
Nmap scan report for 192.168.0.2 (printer)
Nmap scan report for 192.168.0.3 (laptop)
```

---

## 📌 **6. Summary of Host Discovery Commands**

|**Command**|**Purpose**|
|---|---|
|`nmap -sn 192.168.1.0/24`|ARP Ping scan (for local networks)|
|`nmap -sn 192.168.11.0/24`|ICMP/TCP discovery (for remote networks)|
|`nmap -PS22,80 192.168.1.0/24`|TCP SYN Ping (useful if ICMP is blocked)|
|`nmap -sL 192.168.1.0/24`|List targets **without scanning**|

🚀 **Now you can efficiently discover live hosts on any network using Nmap!**

---
# 🔍 **2. Service Discovery with Nmap**

## 📌 **Introduction**
Previously, we used `-sn` to discover **live hosts**. Now, we want to find out **which services** are running on these hosts by identifying **open TCP and UDP ports**. These ports indicate that a **network service** is actively listening for incoming connections.

🎯 **Common Network Services and Ports**

| **Service** | **Port (TCP/UDP)** |
|------------|----------------|
| SSH | 22 (TCP) |
| HTTP | 80 (TCP) |
| HTTPS | 443 (TCP) |
| DNS | 53 (UDP/TCP) |
| FTP | 21 (TCP) |
| SMTP | 25 (TCP) |

---
## 📌 **1. Scanning TCP Ports**
### **🔹 The TCP Three-Way Handshake**
Before discussing port scanning techniques, it's important to understand the **TCP three-way handshake**:
1. **SYN** → The client sends a synchronization (SYN) packet to initiate a connection.
2. **SYN-ACK** → The server responds with a synchronization acknowledgment (SYN-ACK).
3. **ACK** → The client completes the handshake by sending an acknowledgment (ACK).

---
### **🔹 Connect Scan (`-sT`)**
A **TCP connect scan** attempts to **complete the full handshake** for every tested port.
- If the **port is open**, Nmap successfully establishes and then tears down the connection.
- If the **port is closed**, the server responds with a `RST-ACK` (Reset Acknowledgment).

🔹 **Command:**
```bash
sudo nmap -sT 192.168.1.100
````

🔹 **Example Output:**

```plaintext
PORT   STATE SERVICE
22/tcp open  ssh
80/tcp open  http
443/tcp open  https
```

✅ **Pros:** Reliable & works on all systems  
❌ **Cons:** Noisy (easily detected by firewalls & logs)

---

### **🔹 SYN Scan (`-sS`) – Stealth Scan**

A **SYN scan** is considered **stealthy** because it **only sends the SYN packet** without completing the full handshake.

- If the **port is open**, the target replies with `SYN-ACK`, and Nmap immediately responds with `RST` to terminate the handshake.
- If the **port is closed**, the target responds with `RST-ACK`.

🔹 **Command:**

```bash
sudo nmap -sS 192.168.1.100
```

✅ **Pros:** Faster & stealthier than `-sT`  
❌ **Cons:** Requires root privileges

---

## 📌 **2. Scanning UDP Ports (`-sU`)**

Unlike TCP, **UDP is connectionless**, meaning there is **no handshake**. Instead, Nmap sends **UDP packets** to each port:

- If the **port is open**, the service might reply (e.g., a DNS server responding to a request).
- If the **port is closed**, the server sends an `ICMP Port Unreachable` error.

🔹 **Command:**

```bash
sudo nmap -sU 192.168.1.100
```

🔹 **Example Output:**

```plaintext
PORT     STATE         SERVICE
53/udp   open          domain
161/udp  open          snmp
```

✅ **Pros:** Finds UDP-based services (e.g., DNS, SNMP, DHCP)  
❌ **Cons:** **Slow** (no handshake means limited response feedback)

---

## 📌 **3. Limiting the Scanned Ports**

By default, **Nmap scans the top 1,000 ports**. You can **modify** this behavior:

|**Option**|**Description**|**Example**|
|---|---|---|
|`-F`|Fast scan (100 most common ports)|`nmap -F 192.168.1.100`|
|`-p[range]`|Scan specific ports|`nmap -p22,80,443 192.168.1.100`|
|`-p-`|Scan **all** 65,535 ports|`nmap -p- 192.168.1.100`|

🔹 **Example: Scan the first 1,024 ports**

```bash
nmap -p1-1024 192.168.1.100
```

✅ **Useful for thorough scans**  
❌ **Can take longer to complete**

---

## 📌 **4. Summary of Nmap Port Scanning Options**

|**Option**|**Scan Type**|**Description**|
|---|---|---|
|`-sT`|TCP Connect Scan|Completes full handshake (noisy)|
|`-sS`|TCP SYN Scan|Sends SYN packets only (stealthier)|
|`-sU`|UDP Scan|Finds UDP-based services|
|`-F`|Fast Scan|Scans top 100 most common ports|
|`-p[range]`|Port Range Scan|Specify custom port ranges|

---

## 📌 **5. Practical Example**

🎯 **Scan a target for open TCP & UDP ports, using a stealth scan and scanning all ports:**

```bash
sudo nmap -sS -sU -p- 192.168.1.100
```

✅ **Finds both TCP & UDP services**  
✅ **Covers all 65,535 ports**

🚀 **Now you know how to discover open ports and services efficiently using Nmap!**

---
# 🚀 **3. Optimizing Nmap Scan Speed and Timing**

Nmap provides various options to control **how fast** a scan runs.  
This is useful for:
- **Bypassing security defenses (IDS/IPS)**
- **Avoiding detection**
- **Optimizing scan speed based on network conditions**

---

## 📌 **1. Timing Templates (`-T<0-5>`)**
Nmap provides **six timing templates** from **slowest to fastest**.

| **Timing Option** | **Number** | **Speed** | **Use Case** |
|------------------|-----------|----------|-------------|
| **Paranoid** | `-T0` | 🐌 Extremely slow | Evade IDS/IPS (stealth) |
| **Sneaky** | `-T1` | 🚶 Very slow | Avoid detection in monitored networks |
| **Polite** | `-T2` | ⏳ Slow | Reduce network congestion |
| **Normal** | `-T3` | ⚡ Default | Standard scans |
| **Aggressive** | `-T4` | 🚀 Fast | Prioritize speed over stealth |
| **Insane** | `-T5` | 🔥 Extremely fast | High-speed networks only |

🔹 **Command Example:**
```bash
sudo nmap -sS -T4 192.168.1.100
````

✅ **Faster scan with aggressive timing**  
❌ **May trigger security alerts (IDS/IPS detection)**

🔹 **Performance Impact (Scanning 100 ports):**

|**Timing**|**Scan Duration**|
|---|---|
|**T0 (paranoid)**|9.8 hours|
|**T1 (sneaky)**|27.53 minutes|
|**T2 (polite)**|40.56 seconds|
|**T3 (normal)**|0.15 seconds|
|**T4 (aggressive)**|0.13 seconds|

---

## 📌 **2. Controlling Parallelism (`--min-parallelism` / `--max-parallelism`)**

Nmap dynamically adjusts **how many probes it sends simultaneously**.  
We can manually **increase or limit parallel probes**:

- **`--min-parallelism <num>`** → Minimum number of parallel probes
- **`--max-parallelism <num>`** → Maximum number of parallel probes

🔹 **Example Command:**

```bash
sudo nmap -sS --min-parallelism 50 --max-parallelism 200 192.168.1.100
```

✅ Optimizes scanning speed based on network conditions  
❌ Too high values may **overload** the target system

---

## 📌 **3. Controlling Scan Rate (`--min-rate` / `--max-rate`)**

This controls **how fast Nmap sends packets** per second.

- **`--min-rate <num>`** → Minimum packets per second
- **`--max-rate <num>`** → Maximum packets per second

🔹 **Example Command:**

```bash
sudo nmap -sS --min-rate 100 --max-rate 500 192.168.1.100
```

✅ Ensures **consistent scanning speed**  
❌ **High rates** can trigger **DDoS protection or IDS alerts**

---

## 📌 **4. Setting a Host Timeout (`--host-timeout`)**

If a **host is too slow to respond**, Nmap may **waste time** waiting.  
To **skip slow hosts**, use `--host-timeout`:

🔹 **Example Command:**

```bash
sudo nmap -sS --host-timeout 10m 192.168.1.0/24
```

✅ Skips **unresponsive or slow hosts**  
❌ **Might miss live hosts with slow network connections**

---

## 📌 **5. Summary of Options**

|**Option**|**Purpose**|
|---|---|
|`-T<0-5>`|Set scan timing (0 = slowest, 5 = fastest)|
|`--min-parallelism <num>`|Minimum number of parallel probes|
|`--max-parallelism <num>`|Maximum number of parallel probes|
|`--min-rate <num>`|Minimum scan speed (packets/sec)|
|`--max-rate <num>`|Maximum scan speed (packets/sec)|
|`--host-timeout <time>`|Skip hosts that take too long|

---

## 📌 **6. Practical Example**

🎯 **Run a stealthy scan (`-T2`), limit scan rate, and avoid slow hosts**

```bash
sudo nmap -sS -T2 --min-rate 50 --host-timeout 5m 192.168.1.0/24
```

✅ **Avoids IDS/IPS detection**  
✅ **Limits scanning speed to reduce suspicion**  
✅ **Skips unresponsive hosts**

🚀 **Now you can fine-tune Nmap for stealth, speed, and efficiency!**

---
# 📌 **4. Enhancing Nmap Scans: Verbosity, Debugging, and Saving Reports**

## 🔎 **1. Verbose Output (`-v`)**
By default, Nmap displays **minimal output** while scanning.  
To **see more details in real time**, use the **`-v` option** (verbosity).

### ✅ **How It Helps**
- Shows **each scan phase** in detail (e.g., ARP scan, DNS resolution, SYN scan)
- Useful for **troubleshooting** and **understanding scan progress**
- Helps when **scans take a long time to complete**

### 🖥️ **Example:**
```bash
sudo nmap -sS -T4 -v 192.168.1.1
````

✅ Displays **detailed real-time updates** during the scan

---

## 🔎 **2. Increasing Verbosity (`-vv`, `-vvv`, `-v4`)**

Nmap allows **higher verbosity levels** for **more detailed information**.

|**Verbosity Option**|**Effect**|
|---|---|
|`-v`|Shows scan phases & progress|
|`-vv`|More detailed output|
|`-vvv`|Extra verbose|
|`-v4`|Maximum verbosity|

### 🖥️ **Example:**

```bash
sudo nmap -sS -T4 -vvv 192.168.1.1
```

✅ **Extremely detailed** scan output

🔹 **Increase verbosity during a running scan** → Press `v`

---

## 🛠 **3. Debugging Mode (`-d`)**

For **troubleshooting Nmap behavior**, use **debugging mode (`-d`)**.  
It **prints** every step in **extreme detail**.

|**Debugging Option**|**Effect**|
|---|---|
|`-d`|Basic debug info|
|`-dd`|More details|
|`-d9`|**Maximum debugging**|

### 🖥️ **Example:**

```bash
sudo nmap -sS -d9 192.168.1.1
```

✅ **Displays thousands of debug messages** (use with caution!)

---

## 💾 **4. Saving Scan Reports**

To **store scan results**, Nmap offers multiple output formats.

|**Format**|**Command Option**|**Purpose**|
|---|---|---|
|**Normal Output**|`-oN filename.nmap`|Human-readable text file|
|**XML Output**|`-oX filename.xml`|Machine-readable format (for automation)|
|**Grepable Output**|`-oG filename.gnmap`|Easy for `grep` and `awk`|
|**All Formats**|`-oA basename`|Saves in all formats|

### 🖥️ **Example:**

```bash
sudo nmap -sS -T4 -oA scan_results 192.168.1.1
```

✅ Generates:

- `scan_results.nmap` (Normal text output)
- `scan_results.xml` (XML format)
- `scan_results.gnmap` (Grepable output)

---

## 📌 **5. Practical Example: Full Scan with Verbosity & Report Saving**

```bash
sudo nmap -sS -T4 -p- -vv -oA network_scan 192.168.1.0/24
```

✅ **Scans all ports (`-p-`)**  
✅ **Uses verbose output (`-vv`)**  
✅ **Saves reports in all formats (`-oA network_scan`)**

🚀 **Now you can scan more efficiently and analyze results like a pro!**

---
# 🛠 **Nmap Recap: Key Features and Best Practices**

## 🔍 **What We Learned**
In this module, we covered:
- 🔹 **Host Discovery**: Finding live hosts on a network
- 🔹 **Port Scanning**: Detecting open ports and running services
- 🔹 **Service Detection**: Identifying software versions and operating systems
- 🔹 **Scan Timing Control**: Adjusting scan speed for stealth or efficiency
- 🔹 **Saving Results**: Exporting scan reports in different formats

### **🚀 Key Takeaway: Use `sudo` for Full Nmap Features**
Running Nmap with `sudo` gives access to **raw socket** operations, enabling advanced scans like **SYN scans (-sS)**.  
Without root privileges, Nmap defaults to a **TCP Connect scan (-sT)**, which is **less stealthy and slower**.

---

## 📌 **Nmap Cheat Sheet: Key Commands**
| **Feature**  | **Command** | **Description** |
|-------------|------------|----------------|
| 🔍 **List Scan** | `-sL` | Lists targets without scanning |
| 🎯 **Host Discovery** | `-sn` | Ping scan (no port scanning) |
| 🎯 **Scan Specific Ports** | `-p[range]` | Scan specific ports (e.g., `-p22,80,443`) |
| 🔥 **Full Port Scan** | `-p-` | Scan all **65,535** ports |
| 🔎 **TCP Connect Scan** | `-sT` | Completes **three-way handshake** (default without `sudo`) |
| 🕵️‍♂️ **SYN Stealth Scan** | `-sS` | Sends SYN packets (stealthier, requires `sudo`) |
| 🛰️ **UDP Scan** | `-sU` | Scans UDP ports |
| 🚀 **Fast Scan** | `-F` | Scans the **100 most common ports** |
| 🌐 **Treat Hosts as Up** | `-Pn` | Skip host discovery and scan all targets |
| 🛠 **OS Detection** | `-O` | Attempts to identify the **target’s OS** |
| 🔬 **Service Detection** | `-sV` | Identifies **running services & versions** |
| 🏆 **Aggressive Mode** | `-A` | **Combines** `-O`, `-sV`, and traceroute |
| ⚡ **Scan Speed Control** | `-T[0-5]` | Adjusts timing (`0` = stealthy, `5` = fast) |
| 📊 **Save Normal Output** | `-oN filename.nmap` | Saves a human-readable report |
| 📊 **Save XML Output** | `-oX filename.xml` | Saves an XML report |
| 📊 **Save Grepable Output** | `-oG filename.gnmap` | Saves grep-friendly output |
| 📊 **Save All Formats** | `-oA filename` | Saves in all formats (`.nmap`, `.xml`, `.gnmap`) |
| 📢 **Verbose Mode** | `-v, -vv` | Increases scan details |
| 🛠 **Debug Mode** | `-d, -d9` | Shows debugging info |

---

## ⚡ **Final Thoughts**
Nmap is **one of the most powerful tools** for network scanning and reconnaissance.  
However, **responsible usage** is crucial—scanning unauthorized networks **without permission is illegal**.  
For ethical hacking, always get **explicit authorization** before scanning.

🔹 **Want to go deeper?**  
- Explore **Nmap Scripting Engine (NSE)**
- Learn **firewall evasion techniques**
- Master **advanced scanning strategies**

🚀 **With Nmap, you have the power to map the network like a pro!**  
