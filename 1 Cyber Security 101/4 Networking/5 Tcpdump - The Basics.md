# 📡 **1. Tcpdump: Network Traffic Capture & Analysis**

## 🚀 **Introduction**
Tcpdump is a powerful command-line tool for capturing and analyzing network traffic. Unlike Wireshark, which has a graphical interface, Tcpdump is optimized for speed and efficiency on Unix-like systems.

---

## 🖥️ **Basic Syntax**
```bash
tcpdump [options] [filter]
````

Tcpdump can **capture**, **analyze**, and **filter** network packets in real-time or from a saved `.pcap` file.

---

## 🔍 **Essential Tcpdump Options**

|**Command**|**Explanation**|
|---|---|
|`tcpdump -i INTERFACE`|Capture packets on a specific **network interface**.|
|`tcpdump -i any`|Capture packets on **all interfaces**.|
|`tcpdump -w FILE.pcap`|Save captured packets to a **.pcap file**.|
|`tcpdump -r FILE.pcap`|Read packets from a **.pcap file**.|
|`tcpdump -c COUNT`|Capture **only a specific number** of packets.|
|`tcpdump -n`|Disable **DNS resolution** (displays raw IPs).|
|`tcpdump -nn`|Disable **DNS and port name resolution** (displays raw IPs and port numbers).|
|`tcpdump -v`|Display **verbose** output (packet details).|
|`tcpdump -vv`|More **verbose** output (e.g., TTL, total length).|
|`tcpdump -vvv`|Maximum **verbosity** (deep packet details).|

---

## 🛠️ **Usage Examples**

### ✅ **Capture 50 packets on Ethernet (`eth0`) and display details**

```bash
tcpdump -i eth0 -c 50 -v
```

🎯 Captures **50 packets**, **verbose mode**, on interface **eth0**.

### ✅ **Capture packets on WiFi (`wlo1`) and save to a file**

```bash
tcpdump -i wlo1 -w data.pcap
```

🎯 Saves packets to **data.pcap**, continues until **CTRL+C** is pressed.

### ✅ **Read a saved `.pcap` file**

```bash
tcpdump -r data.pcap
```

🎯 Reads and displays packets from **data.pcap**.

### ✅ **Capture traffic on all interfaces, displaying raw IPs and ports**

```bash
tcpdump -i any -nn
```

🎯 Captures packets **on all interfaces**, prevents **domain and port resolution**.

---

## 🔍 **Filtering Traffic**

Tcpdump allows **powerful filters** to capture only specific packets.

|**Filter Type**|**Example**|**Explanation**|
|---|---|---|
|**Host**|`tcpdump host 192.168.1.1`|Capture traffic **to/from a specific IP**.|
|**Port**|`tcpdump port 443`|Capture traffic on **port 443 (HTTPS)**.|
|**Protocol**|`tcpdump icmp`|Capture **ICMP** packets (ping requests).|
|**Network**|`tcpdump net 192.168.1.0/24`|Capture packets **within a subnet**.|
|**Exclude Traffic**|`tcpdump not port 22`|Capture everything **except SSH traffic**.|

🔹 **Combine filters** for **advanced packet selection**:

```bash
tcpdump -i eth0 tcp and port 80
```

🎯 Captures **only TCP traffic** on **port 80** (HTTP).

---

## 🏆 **Key Takeaways**

✔ **Tcpdump** is fast, efficient, and ideal for **command-line network analysis**.  
✔ Use `-w` and `-r` to **save** and **analyze** captured packets.  
✔ Use `-nn` to **prevent DNS resolution** for faster results.  
✔ Apply **filters** (`host`, `port`, `protocol`) to focus on **relevant packets**.

🚀 **Next Steps:**  
🔹 Capture network traffic **on your local machine**.  
🔹 Experiment with **filters** to isolate specific traffic.  
🔹 Open saved `.pcap` files in **Wireshark** for deeper analysis.

🔍 **Master Tcpdump, master network forensics!**

---
# 🕵️ **2. Advanced Tcpdump Filtering**

## 🎯 **Why Use Filtering?**
When capturing network traffic, **filtering is essential** to focus on specific packets and reduce unnecessary noise. Tcpdump allows you to filter **by host, port, protocol, and logical operators**.

---

## 🔎 **Filtering by Host**
Captures packets exchanged with a **specific IP or hostname**.

```bash
tcpdump host 192.168.1.100
tcpdump host example.com
````

🎯 Captures **all packets** involving `192.168.1.100` or `example.com`.

🔹 **Filter packets from a source host**:

```bash
tcpdump src host 192.168.1.100
```

🎯 Captures **only packets sent from** `192.168.1.100`.

🔹 **Filter packets to a destination host**:

```bash
tcpdump dst host 192.168.1.100
```

🎯 Captures **only packets sent to** `192.168.1.100`.

---

## 🔎 **Filtering by Port**

Captures traffic for a **specific port**.

```bash
tcpdump port 53
```

🎯 Captures **all DNS traffic** (`port 53` for **UDP & TCP**).

🔹 **Filter packets from a specific source port**:

```bash
tcpdump src port 443
```

🎯 Captures **only packets sent from port 443** (HTTPS traffic).

🔹 **Filter packets to a specific destination port**:

```bash
tcpdump dst port 80
```

🎯 Captures **only packets sent to port 80** (HTTP traffic).

---

## 🔎 **Filtering by Protocol**

Captures traffic of a **specific protocol**.

```bash
tcpdump icmp
```

🎯 Captures **ICMP traffic** (e.g., `ping` requests).

```bash
tcpdump tcp
```

🎯 Captures **only TCP traffic**.

```bash
tcpdump udp
```

🎯 Captures **only UDP traffic**.

---

## 🔎 **Using Logical Operators**

Combine filters with **AND, OR, NOT**.

|**Operator**|**Usage**|**Example**|
|---|---|---|
|`and`|Both conditions must be true|`tcpdump host 1.1.1.1 and tcp`|
|`or`|At least one condition must be true|`tcpdump udp or icmp`|
|`not`|Exclude a condition|`tcpdump not port 22`|

### ✅ **Examples**

🔹 **Capture TCP traffic for SSH only**:

```bash
tcpdump -i any tcp port 22
```

🎯 Captures **SSH traffic** on **all interfaces**.

🔹 **Capture NTP traffic on WiFi**:

```bash
tcpdump -i wlo1 udp port 123
```

🎯 Captures **NTP packets** on interface **wlo1** (WiFi).

🔹 **Capture HTTPS traffic for a specific host and save to file**:

```bash
tcpdump -i eth0 host example.com and tcp port 443 -w https.pcap
```

🎯 Captures **HTTPS traffic** for `example.com` and **saves it**.

---

## 📂 **Reading from a PCAP File**

If you've already captured packets into a `.pcap` file, analyze them using:

```bash
tcpdump -r traffic.pcap -c 5 -n
```

🎯 Reads **first 5 packets** from `traffic.pcap` **without DNS resolution**.

🔹 **Count packets from a specific source IP**:

```bash
tcpdump -r traffic.pcap src host 192.168.124.1 | wc -l
```

🎯 Counts **all packets** where **source IP** is `192.168.124.1`.

---

## 🚀 **Final Thoughts**

✔ Use **host, port, protocol filters** to isolate **useful** packets.  
✔ **Logical operators** help refine searches.  
✔ Use `-r` to **analyze** previously captured packets.  
✔ **Avoid unnecessary DNS lookups** with `-n`.

🔍 **Now, test these filters on your network!** 🚀

---
# 🎯 **3. Advanced Tcpdump Filtering with TCP Flags & Binary Operations**

## 🔍 **Filtering Packets by Length**
In some cases, we may want to filter packets based on their **size**.

```bash
tcpdump less 100
````

🎯 Captures **only packets smaller than 100 bytes**.

```bash
tcpdump greater 1000
```

🎯 Captures **only packets larger than 1000 bytes**.

---

## ⚡ **Binary Operations in Tcpdump**

Tcpdump supports **bitwise operations** to filter packets based on header values.

|**Operator**|**Symbol**|**Meaning**|
|---|---|---|
|**AND**|`&`|Both conditions must be true|
|**OR**|`|`|
|**NOT**|`!`|Inverts the condition|

### ✅ **Example: Checking TCP Flags**

TCP flags are used to control communication **state**. Tcpdump allows us to filter **specific flags** in TCP headers.

|**TCP Flag**|**Function**|
|---|---|
|**SYN**|Synchronize: Initiates connection|
|**ACK**|Acknowledge: Confirms received data|
|**FIN**|Finish: Gracefully closes a connection|
|**RST**|Reset: Abruptly terminates a connection|
|**PSH**|Push: Forces delivery of data|

To filter TCP packets based on **flags**, use `tcp[tcpflags]`.

```bash
tcpdump "tcp[tcpflags] == tcp-syn"
```

🎯 Captures **only TCP SYN packets** (used to initiate connections).

```bash
tcpdump "tcp[tcpflags] & tcp-ack != 0"
```

🎯 Captures **all TCP packets with the ACK flag set**.

```bash
tcpdump "tcp[tcpflags] & (tcp-syn|tcp-ack) != 0"
```

🎯 Captures **all TCP packets with either SYN or ACK flags**.

```bash
tcpdump "tcp[tcpflags] & (tcp-fin|tcp-rst) != 0"
```

🎯 Captures **all TCP packets with either FIN or RST flags** (used for connection termination).

---

## 🛠 **Filtering with Header Byte Offsets**

Tcpdump allows **direct access** to protocol headers using the syntax:

```plaintext
proto[offset:size]
```

Where:

- `proto` = Protocol (`tcp`, `ip`, `ether`, etc.)
- `offset` = Byte position (starting at `0`)
- `size` = Number of bytes (1, 2, or 4)

### ✅ **Example: Filtering Ethernet Multicast**

```bash
tcpdump "ether[0] & 1 != 0"
```

🎯 Captures **multicast Ethernet packets**.

### ✅ **Example: Filtering IP Packets with Options**

```bash
tcpdump "ip[0] & 0xf != 5"
```

🎯 Captures **IP packets with additional options**.

---

## 🚀 **Summary of Advanced Filtering**

✔ **Filter by Length**

```bash
tcpdump greater 500
```

✔ **Filter TCP Flags**

```bash
tcpdump "tcp[tcpflags] & tcp-rst != 0"
```

✔ **Use Bitwise Operators**

```bash
tcpdump "tcp[tcpflags] & (tcp-syn|tcp-ack) != 0"
```

✔ **Inspect Protocol Headers**

```bash
tcpdump "ether[0] & 1 != 0"
```

🔍 **Now, use these filters to analyze real network traffic!** 🚀

---
# 🎯 **4. Tcpdump Display Options: Formatting Captured Packets**

## 📌 **1. Quick Output (-q)**
Tcpdump’s **default output** can be verbose. Use `-q` for **brief output**.

```bash
tcpdump -q
````

🎯 **Displays only source & destination IPs and ports**.

**Example Output:**

```plaintext
IP 192.168.1.100.55000 > 192.168.1.1.53: UDP, length 28
IP 192.168.1.1.53 > 192.168.1.100.55000: UDP, length 56
```

---

## 📌 **2. Print Link-Level Header (-e)**

The **link-level header** contains **MAC addresses**. Use `-e` to include this information.

```bash
tcpdump -e
```

🎯 **Displays source & destination MAC addresses** (useful for ARP/DHCP analysis).

**Example Output:**

```plaintext
08:00:27:1a:2b:3c > 00:50:56:c0:00:01, ethertype IPv4, IP 192.168.1.100 > 192.168.1.1
```

---

## 📌 **3. Display Packet Data as ASCII (-A)**

Use `-A` to display **printable ASCII characters** from the packet.

```bash
tcpdump -A
```

🎯 **Best for inspecting HTTP, FTP, and plaintext protocols**.

**Example Output (HTTP Request):**

```plaintext
GET /index.html HTTP/1.1
Host: example.com
User-Agent: Mozilla/5.0
```

---

## 📌 **4. Display Packet Data in Hexadecimal (-xx)**

Use `-xx` to display packets in **hexadecimal format**.

```bash
tcpdump -xx
```

🎯 **Useful for analyzing raw packet structure & headers**.

**Example Output:**

```plaintext
0x0000:  4500 0034 5b92 4000 4006 c39e c0a8 0164
0x0010:  c0a8 0101 d9b2 0050 2457 1e79 4e56
```

🔹 **Hexadecimal format** provides byte-by-byte inspection.

---

## 📌 **5. Show Packet Data in Hex & ASCII (-X)**

Use `-X` to **combine hex & ASCII views**.

```bash
tcpdump -X
```

🎯 **Best for inspecting network payloads**.

**Example Output:**

```plaintext
0x0000:  4500 0034 5b92 4000 4006 c39e c0a8 0164  E..4[@@@...d
0x0010:  c0a8 0101 d9b2 0050 2457 1e79 4e56  ...P$W.yNV
```

🔹 **Hex view on the left**, **ASCII translation on the right**.

---

## 📌 **Summary of Tcpdump Display Options**

|**Command**|**Description**|
|---|---|
|`tcpdump -q`|**Quick output**, only basic info|
|`tcpdump -e`|**Includes MAC addresses** in the output|
|`tcpdump -A`|**Displays packet data in ASCII** (great for HTTP)|
|`tcpdump -xx`|**Shows raw packet data in hex**|
|`tcpdump -X`|**Displays both hex and ASCII formats**|

🔍 **Now, try these Tcpdump options for packet analysis!** 🚀