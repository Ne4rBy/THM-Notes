# **1. Understanding Ports and Service Detection**

---

## **📌 1.1 The Role of Ports in Networking**

- **Ports** help identify network services running on a host.
- A **server** provides a network service using a **specific port number**.
- Some **default port assignments**:
    - **TCP 80** → HTTP (Web)
    - **TCP 443** → HTTPS (Secure Web)
    - **TCP 22** → SSH
    - **UDP 53** → DNS

🚀 **Key Fact:** No more than **one service** can listen on a **specific TCP/UDP port** on the same IP address.

---

## **📌 1.2 Port States in Nmap**

Nmap classifies ports into **six possible states**:

|**Port State**|**Description**|
|---|---|
|**Open**|A service is actively listening on the port.|
|**Closed**|No service is listening, but the port is accessible.|
|**Filtered**|Nmap cannot determine if the port is open or closed due to a firewall blocking access.|
|**Unfiltered**|The port is accessible, but Nmap cannot determine its state (only seen in **ACK scans**).|
|**Open|Filtered**|
|**Closed|Filtered**|

🚀 **Key Takeaway:** Firewalls and security appliances can **influence scan results**, making ports appear **filtered or unknown**.

---

## **📌 1.3 Importance of Port Scanning**

Port scanning helps answer: ✅ **Which services are running on a system?**  
✅ **Which services are exposed to the network?**  
✅ **Are there unnecessary open ports that pose security risks?**

🎯 **Next Step:** We'll explore **Nmap's port scanning techniques** to identify **open services on live hosts**!

---
# **2. Understanding TCP Port Scanning with Nmap**

---

## **📌 2.1 Overview of TCP Headers and Flags**

The **TCP header** contains **important flags** that Nmap manipulates to perform **different scanning techniques**.

### **🔍 TCP Flags in Nmap Scans**

|**Flag**|**Meaning**|
|---|---|
|**URG**|Urgent pointer is valid (rarely used).|
|**ACK**|Acknowledges received data.|
|**PSH**|Pushes data immediately to the application.|
|**RST**|Resets the connection (used when no service is listening).|
|**SYN**|Initiates a TCP **3-way handshake**.|
|**FIN**|Indicates **no more data** will be sent (used to gracefully close a connection).|

🚀 **Key Takeaway:** Nmap manipulates these flags to **evade detection, bypass firewalls**, and **map open/closed ports**.

---

## **📌 2.2 TCP Port Scanning Techniques in Nmap**

Each **scan type** uses different **flags** to interact with the target.

|**Scan Type**|**Flags Used**|**Purpose**|**Stealth Level**|
|---|---|---|---|
|**TCP SYN Scan** (`-sS`)|SYN|Detects open/closed ports without completing the handshake|**Stealthy** (avoids logs)|
|**TCP Connect Scan** (`-sT`)|SYN + ACK|Fully establishes a connection|**Noisy** (logs visible)|
|**TCP FIN Scan** (`-sF`)|FIN|Bypasses basic firewalls|**Stealthy**|
|**TCP NULL Scan** (`-sN`)|No flags set|Detects firewalled ports|**Very stealthy**|
|**TCP Xmas Scan** (`-sX`)|FIN + PSH + URG|Can evade certain IDS/IPS|**Very stealthy**|
|**TCP ACK Scan** (`-sA`)|ACK|Determines firewall rules|**Non-intrusive**|

🔹 **SYN Scan (`-sS`)** is the most common because it **detects open ports** without completing a full **3-way handshake**, making it **harder to detect in logs**.

---

## **📌 2.3 When to Use Each Scan**

- **Evading Firewalls?** → Use **FIN (`-sF`)**, **NULL (`-sN`)**, or **Xmas (`-sX`)** scans.
- **Standard Port Discovery?** → Use **SYN (`-sS`)** or **Connect (`-sT`)** scans.
- **Testing Firewall Rules?** → Use **ACK (`-sA`)** scan.

🎯 **Next Step:** We'll explore **real-world scanning examples** using Nmap! 🚀

---
# **3. TCP Connect Scan (`-sT`) in Nmap**

---

## **📌 3.1 How TCP Connect Scanning Works**

A **TCP Connect Scan (`-sT`)** **completes the full TCP 3-way handshake** to determine if a port is open. This method is used when:

- The user **does not have root/sudo privileges**.
- The target firewall **blocks SYN scans (`-sS`)**.
- A **more reliable** scan is needed at the cost of being more **easily detected**.

### **🛠 How the TCP Connect Scan Works**

1. Nmap **sends a SYN packet** to a target port.
2. If the port is **open**, the target **replies with a SYN/ACK**.
3. Nmap **completes the handshake with an ACK**, then **immediately tears down** the connection using **RST/ACK**.
4. If the port is **closed**, the target **sends an RST/ACK**.

### **🕵️ Detecting TCP Connect Scan with Wireshark**

- **Successful scan:** A port responding with **SYN/ACK → ACK → RST/ACK**.
- **Closed port:** The target responds with **RST/ACK**.
- **No response:** The port is either **filtered by a firewall** or the **host is down**.

---

## **📌 3.2 Running a TCP Connect Scan**

### **🔹 Basic Scan**

```bash
nmap -sT MACHINE_IP
```

📝 **Output Example:**

```bash
Starting Nmap 7.60 ( https://nmap.org ) at 2021-08-30 09:53 BST
Nmap scan report for MACHINE_IP
Host is up (0.0024s latency).
Not shown: 995 closed ports
PORT    STATE SERVICE
22/tcp  open  ssh
25/tcp  open  smtp
80/tcp  open  http
111/tcp open  rpcbind
143/tcp open  imap
```

📌 **Key Insights:**

- **Identified 5 open ports**: SSH (22), SMTP (25), HTTP (80), RPCBind (111), and IMAP (143).
- The scan automatically checks **the top 1000 ports**.

---

## **📌 3.3 Enhancing TCP Connect Scans**

|**Option**|**Description**|**Example**|
|---|---|---|
|`-F`|**Fast mode** (scans **top 100** most common ports)|`nmap -sT -F MACHINE_IP`|
|`-p`|Scan **specific ports**|`nmap -sT -p 22,80,443 MACHINE_IP`|
|`-p-`|Scan **all 65535 ports**|`nmap -sT -p- MACHINE_IP`|
|`-r`|Scan **ports in order** instead of random|`nmap -sT -r MACHINE_IP`|

🔹 **Use `-F` for quick scans** when time is a constraint.  
🔹 **Use `-p-` when a firewall might be hiding services** on uncommon ports.  
🔹 **Use `-r` if testing sequential port openings** (e.g., during boot sequences).

---

## **📌 3.4 TCP Connect Scan vs. TCP SYN Scan**

|Feature|**TCP Connect Scan (`-sT`)**|**TCP SYN Scan (`-sS`)**|
|---|---|---|
|**Privileges**|**Unprivileged** (No root needed)|**Requires root/sudo**|
|**Stealth**|**Loud** (detected in logs)|**Stealthy** (half-open scan)|
|**Speed**|**Slower** (full handshake)|**Faster** (doesn't complete handshake)|
|**Firewall Detection**|More likely to trigger alerts|Less likely to be detected|

🚀 **Key Takeaway:**

- **Use `-sT` when running as a normal user.**
- **Use `-sS` when you have root access for stealthier scans.**

🔎 **Next Step:** We’ll explore **stealth scanning techniques (`-sS`, `-sF`, `-sX`, `-sN`)** to evade detection. 🚀

---
# **4. TCP SYN Scan (`-sS`) in Nmap**

---

## **📌 4.1 What is a TCP SYN Scan?**

A **TCP SYN Scan (`-sS`)** is the **default scan mode for privileged users (root/sudo)** and is **faster and stealthier** than a TCP Connect Scan (`-sT`).

Instead of **completing the full TCP 3-way handshake**, it **tears down the connection immediately** after determining the port’s state, reducing the chance of detection in logs.

### **🛠 How the TCP SYN Scan Works**

1. Nmap **sends a SYN packet** to a target port.
2. If the port is:
    - **Open**, the target **replies with SYN/ACK**, and Nmap **immediately tears it down with RST**.
    - **Closed**, the target **replies with RST/ACK**.
    - **Filtered**, there is **no response** (likely a firewall blocking the request).
3. The connection **never fully establishes**, making it stealthier than `-sT`.

### **🕵️ Detecting SYN Scan with Wireshark**

- **Open port:** The target responds with **SYN/ACK → RST**.
- **Closed port:** The target responds with **RST/ACK**.
- **Filtered port:** No response or an ICMP unreachable error.

---

## **📌 4.2 Running a TCP SYN Scan**

### **🔹 Basic Scan**

```bash
sudo nmap -sS MACHINE_IP
```

📝 **Output Example:**

```bash
Starting Nmap 7.60 ( https://nmap.org ) at 2021-08-30 09:53 BST
Nmap scan report for MACHINE_IP
Host is up (0.0073s latency).
Not shown: 994 closed ports
PORT    STATE SERVICE
22/tcp  open  ssh
25/tcp  open  smtp
80/tcp  open  http
110/tcp open  pop3
111/tcp open  rpcbind
143/tcp open  imap
MAC Address: 02:45:BF:8A:2D:6B (Unknown)

Nmap done: 1 IP address (1 host up) scanned in 1.60 seconds
```

📌 **Key Insights:**

- **Identified 6 open ports**: SSH (22), SMTP (25), HTTP (80), POP3 (110), RPCBind (111), and IMAP (143).
- The scan is **faster than TCP Connect Scan (`-sT`)** since it **does not complete the handshake**.

---

## **📌 4.3 Enhancing TCP SYN Scans**

|**Option**|**Description**|**Example**|
|---|---|---|
|`-F`|**Fast mode** (scans **top 100** most common ports)|`sudo nmap -sS -F MACHINE_IP`|
|`-p`|Scan **specific ports**|`sudo nmap -sS -p 22,80,443 MACHINE_IP`|
|`-p-`|Scan **all 65535 ports**|`sudo nmap -sS -p- MACHINE_IP`|
|`--top-ports N`|Scan the **top N most common ports**|`sudo nmap -sS --top-ports 1000 MACHINE_IP`|
|`-T<0-5>`|**Timing template** (0=Paranoid, 5=Aggressive)|`sudo nmap -sS -T4 MACHINE_IP`|

🔹 **Use `-F` for quick scans** when speed is a priority.  
🔹 **Use `-p-` to find services running on non-standard ports**.  
🔹 **Use `--top-ports 1000` for a balanced approach** between speed and coverage.  
🔹 **Use `-T4` for faster scans** while reducing detection risks.

---

## **📌 4.4 TCP SYN Scan vs. TCP Connect Scan**

|Feature|**TCP SYN Scan (`-sS`)**|**TCP Connect Scan (`-sT`)**|
|---|---|---|
|**Privileges**|**Requires root/sudo**|**Unprivileged (any user)**|
|**Stealth**|**Stealthy** (does not complete handshake)|**Loud** (logged in firewall logs)|
|**Speed**|**Faster** (doesn't complete handshake)|**Slower** (completes handshake)|
|**Firewall Detection**|**Less likely to trigger alerts**|**More likely to trigger alerts**|

🚀 **Key Takeaway:**

- **Use `-sS` for stealthier and faster scans when running as root.**
- **Use `-sT` if running as an unprivileged user or when firewalls block SYN scans.**

🔎 **Next Step:** We’ll explore **firewall evasion techniques (`-sF`, `-sX`, `-sN`)** for bypassing security measures. 🚀

---
# **5. UDP Scan (`-sU`) in Nmap**

---

## **📌 5.1 Understanding UDP Scans**

Unlike TCP, **UDP is a connectionless protocol**, meaning there is **no handshake** to establish a session. This makes **UDP scanning more challenging**, as **many open ports do not respond**.

### **🛠 How the UDP Scan Works**

- If a **UDP packet is sent to an open port**, **it may not reply**.
- If a **UDP packet is sent to a closed port**, it **usually responds with an ICMP "Port Unreachable" (Type 3, Code 3) error**.
- If **no response is received**, the port is labeled **"open|filtered"** (it may be open but not responding, or a firewall may be blocking it).

### **💡 Key Takeaways**

- **UDP scans are slower** because open ports may not respond, requiring retransmissions.
- **Firewalls often block ICMP errors**, making some ports appear **open|filtered**.
- **Best practice** is to combine UDP scans **with TCP scans** for better coverage.

---

## **📌 5.2 Running a UDP Scan**

### **🔹 Basic UDP Scan**

```bash
sudo nmap -sU MACHINE_IP
```

📝 **Example Output:**

```bash
Starting Nmap 7.60 ( https://nmap.org ) at 2021-08-30 09:54 BST
Nmap scan report for MACHINE_IP
Host is up (0.00061s latency).
Not shown: 998 closed ports
PORT    STATE         SERVICE
68/udp  open|filtered dhcpc
111/udp open          rpcbind
MAC Address: 02:45:BF:8A:2D:6B (Unknown)

Nmap done: 1 IP address (1 host up) scanned in 1085.05 seconds
```

📌 **Key Observations:**

- **Port 111/UDP (rpcbind) is confirmed open**.
- **Port 68/UDP is "open|filtered"**, meaning it could be open but **not responding, or a firewall is blocking it**.
- **Scan took over 1000 seconds** due to retransmissions.

---

## **📌 5.3 Enhancing UDP Scans**

|**Option**|**Description**|**Example**|
|---|---|---|
|`-F`|**Fast mode** (scans top 100 UDP ports)|`sudo nmap -sU -F MACHINE_IP`|
|`-p`|Scan **specific UDP ports**|`sudo nmap -sU -p 53,67,161 MACHINE_IP`|
|`-p-`|Scan **all 65535 UDP ports**|`sudo nmap -sU -p- MACHINE_IP`|
|`--top-ports N`|Scan **top N most common UDP ports**|`sudo nmap -sU --top-ports 100 MACHINE_IP`|
|`-T<0-5>`|**Timing template** (0=Paranoid, 5=Aggressive)|`sudo nmap -sU -T4 MACHINE_IP`|

🔹 **Use `-F` for quicker scans** that cover common UDP services.  
🔹 **Use `-p-` to scan all 65535 UDP ports** (very slow).  
🔹 **Use `-T4` to speed up scans**, but be cautious of network reliability.

---

## **📌 5.4 Combining UDP & TCP Scans**

Since **most services use TCP**, it's best to **combine UDP and TCP scans**:

```bash
sudo nmap -sS -sU MACHINE_IP
```

📌 **This scans both TCP & UDP ports**, giving a **more comprehensive** network overview.

---

## **📌 5.5 UDP Scan vs. TCP Scan**

|Feature|**UDP Scan (`-sU`)**|**TCP Scan (`-sS`)**|
|---|---|---|
|**Connection Type**|Connectionless|Requires 3-way handshake|
|**Response Behavior**|Open ports **may not respond**|Open ports send SYN/ACK|
|**Detection Speed**|**Slower** (retransmissions required)|**Faster**|
|**Firewall Bypass**|Can sometimes bypass firewalls|More easily detected|

🚀 **Key Takeaway:**

- **Use `-sU` to discover UDP-based services** (DNS, DHCP, SNMP, etc.).
- **Use `-sS` for faster and more reliable TCP-based scans**.
- **Combining both (`-sS -sU`) provides full visibility** of a network.

🔎 **Next Step:** We’ll explore **firewall evasion techniques (`-f`, `--mtu`, `-D`, etc.)** to bypass security defenses. 🚀

---
# **6. Advanced Port Scanning in Nmap**

---

## **📌 6.1 Customizing Port Scans**

By default, **Nmap scans the top 1000 most common ports**, but we can **manually specify ports** to scan.

### **🔹 Specifying Ports**

|**Option**|**Description**|**Example**|
|---|---|---|
|`-p22,80,443`|Scan **specific ports**|`nmap -p22,80,443 MACHINE_IP`|
|`-p1-1023`|Scan **a range of ports** (1-1023)|`nmap -p1-1023 MACHINE_IP`|
|`-p-`|Scan **all 65535 ports**|`nmap -p- MACHINE_IP`|
|`-F`|Scan **top 100 ports** (faster)|`nmap -F MACHINE_IP`|
|`--top-ports 10`|Scan **top 10 most common ports**|`nmap --top-ports 10 MACHINE_IP`|

**📝 Example (Scanning ports 20-25):**

```bash
nmap -p20-25 MACHINE_IP
```

📌 **Note:**

- **Scanning all 65535 ports (`-p-`) is very slow**.
- **Use `-F` for a quicker scan** covering common services.

---

## **📌 6.2 Controlling Scan Speed**

### **🔹 Timing Templates (`-T<0-5>`)**

|**Template**|**Speed**|**Use Case**|
|---|---|---|
|`-T0` (Paranoid)|**Very Slow**|Evading IDS/IPS|
|`-T1` (Sneaky)|**Slow**|Stealthy scans|
|`-T2` (Polite)|**Moderate**|Avoiding network congestion|
|`-T3` (Normal)|**Default Speed**|Standard scan|
|`-T4` (Aggressive)|**Fast**|CTFs & practice targets|
|`-T5` (Insane)|**Very Fast**|High-speed networks (may cause packet loss)|

📝 **Example (Stealthy scan using `-T1`):**

```bash
nmap -sS -p22,80,443 -T1 MACHINE_IP
```

📌 **Use `-T1` for stealth, `-T4` for speed, and `-T5` only if the network can handle it.**

---

## **📌 6.3 Controlling Packet Rate**

Instead of using predefined templates (`-T`), **manually control packet rates** using:

|**Option**|**Description**|**Example**|
|---|---|---|
|`--min-rate 10`|Send at **least** 10 packets/sec|`nmap -p80 --min-rate 10 MACHINE_IP`|
|`--max-rate 100`|Send at **most** 100 packets/sec|`nmap -p443 --max-rate 100 MACHINE_IP`|

📌 **Use `--max-rate` to limit scanning speed and avoid network disruptions.**

---

## **📌 6.4 Controlling Parallel Probes**

Nmap sends **parallel probes** to optimize scanning. We can **fine-tune** it with:

|**Option**|**Description**|**Example**|
|---|---|---|
|`--min-parallelism 512`|Minimum **512 probes in parallel**|`nmap -p22 --min-parallelism 512 MACHINE_IP`|
|`--max-parallelism 1000`|Maximum **1000 probes in parallel**|`nmap -p80 --max-parallelism 1000 MACHINE_IP`|

📝 **Example (Aggressive scan with max parallelism):**

```bash
nmap -p- --max-parallelism 1000 --max-rate 500 -T4 MACHINE_IP
```

📌 **Adjust parallelism based on network reliability** (higher values increase speed but can cause packet loss).

---

## **📌 6.5 Summary**

|**Feature**|**Option**|**Example**|
|---|---|---|
|**Scan specific ports**|`-p22,80,443`|`nmap -p22,80,443 MACHINE_IP`|
|**Scan all ports**|`-p-`|`nmap -p- MACHINE_IP`|
|**Fast scan (top 100 ports)**|`-F`|`nmap -F MACHINE_IP`|
|**Control scan speed**|`-T0` to `-T5`|`nmap -T1 MACHINE_IP`|
|**Limit packet rate**|`--max-rate N`|`nmap --max-rate 50 MACHINE_IP`|
|**Control parallel probes**|`--min-parallelism`|`nmap --min-parallelism 500 MACHINE_IP`|

🚀 **Next Step:** Learn **firewall evasion techniques** (`-f`, `--mtu`, `-D`) to bypass detection!