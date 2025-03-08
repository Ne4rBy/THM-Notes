# **1. Service and Version Detection with Nmap**

---

## **📌 1.1 Overview**

✔ After identifying open ports, **probing services and their versions** provides critical information.  
✔ **Detecting software versions** helps identify **known vulnerabilities and exploits**.  
✔ Use `-sV` in **Nmap** to **grab service banners and version details**.

---

## **🔍 1.2 Service and Version Detection**

|**Command**|**Purpose**|
|---|---|
|`sudo nmap -sV MACHINE_IP`|Detects running services and versions|
|`--version-intensity LEVEL`|Controls scan depth (0-9)|
|`--version-light`|Quick scan (Intensity: 2)|
|`--version-all`|Full scan (Intensity: 9)|

📌 **Key Takeaways**  
✔ **Default intensity** is **7**, but you can **increase (`--version-all`) or decrease (`--version-light`) intensity**.  
✔ **Higher intensity** may **increase scan time but improves accuracy**.  
✔ Using `-sV` **forces a full TCP handshake** (**stealth SYN scan `-sS` is not possible**).

---

## **📌 1.3 Example Nmap Service and Version Scan**

```bash
sudo nmap -sV MACHINE_IP
```

### **🖥️ Sample Output**

```plaintext
Starting Nmap 7.60 ( https://nmap.org ) at 2021-09-10 05:03 BST
Nmap scan report for MACHINE_IP
Host is up (0.0040s latency).
Not shown: 995 closed ports
PORT    STATE SERVICE VERSION
22/tcp  open  ssh     OpenSSH 6.7p1 Debian 5+deb8u8 (protocol 2.0)
25/tcp  open  smtp    Postfix smtpd
80/tcp  open  http    nginx 1.6.2
110/tcp open  pop3    Dovecot pop3d
111/tcp open  rpcbind 2-4 (RPC #100000)
MAC Address: 02:A0:E7:B5:B6:C5 (Unknown)
Service Info: Host:  debra2.thm.local; OS: Linux; CPE: cpe:/o:linux:linux_kernel
```

📌 **Analysis of Output** ✔ **Column Breakdown:**

- `SERVICE`: Identified service based on **default port mappings**.
- `VERSION`: Banner-grabbed **service version**. ✔ **Example Findings:**
- **SSH Server**: `OpenSSH 6.7p1 Debian 5+deb8u8 (protocol 2.0)`.
- **Web Server**: `nginx 1.6.2` (useful for **vulnerability research**). ✔ **OS Detection (`Service Info`)**: Shows **Linux kernel version**.

---

## **📌 1.4 Key Considerations**

✔ **Root privileges** are required for `-sV` scans (**use `sudo`**).  
✔ **Nmap's fingerprinting is not always perfect** – manually verify versions when possible.  
✔ **Use `-p-` to scan all 65,535 ports** for hidden services.

🚀 **Next Step:** Explore **Nmap OS detection and advanced fingerprinting techniques!**

---
# **2. OS Detection and Traceroute with Nmap**

---

## **📌 2.1 OS Detection**

✔ **Nmap can identify the target’s OS and kernel version** by analyzing network behavior.  
✔ Use the **`-O`** option to **enable OS detection**.  
✔ Nmap requires **at least one open and one closed port** to make a reliable guess.

---

## **🔍 2.2 OS Detection Command**

|**Command**|**Purpose**|
|---|---|
|`sudo nmap -O MACHINE_IP`|Detects the operating system|
|`--osscan-guess`|Makes a more aggressive OS guess|

📌 **Limitations:**  
✔ OS detection might be **inaccurate** due to **firewalls, NAT, or virtualization**.  
✔ Fingerprints might be **distorted**, leading to incorrect **kernel version guesses**.

---

## **📌 2.3 Example OS Detection Scan**

```bash
sudo nmap -sS -O MACHINE_IP
```

### **🖥️ Sample Output**

```plaintext
Starting Nmap 7.60 ( https://nmap.org ) at 2021-09-10 05:04 BST
Nmap scan report for MACHINE_IP
Host is up (0.00099s latency).
Not shown: 994 closed ports
PORT    STATE SERVICE
22/tcp  open  ssh
25/tcp  open  smtp
80/tcp  open  http
110/tcp open  pop3
111/tcp open  rpcbind
143/tcp open  imap
MAC Address: 02:A0:E7:B5:B6:C5 (Unknown)

Device type: general purpose
Running: Linux 3.X
OS CPE: cpe:/o:linux:linux_kernel:3.13
OS details: Linux 3.13
Network Distance: 1 hop
```

📌 **Key Findings:**  
✔ Nmap identified **Linux 3.X kernel**, though the actual version was **3.16**.  
✔ OS detection **may not be fully accurate**, especially for **virtualized or firewalled systems**.  
✔ **Running `--osscan-guess`** may improve accuracy but can **increase false positives**.

---

## **📌 2.4 Traceroute with Nmap**

✔ **Traceroute maps the network path** between **your system and the target**.  
✔ Use **`--traceroute`** to **append traceroute results** to an Nmap scan.  
✔ **Unlike traditional traceroute**, Nmap starts with **a high TTL and decreases it**.

---

## **🔍 2.5 Traceroute Command**

|**Command**|**Purpose**|
|---|---|
|`sudo nmap --traceroute MACHINE_IP`|Traces the network path to the target|

📌 **Considerations:**  
✔ Some **routers block ICMP Time-To-Live (TTL) exceeded responses**, making them **invisible**.  
✔ Useful for **mapping network topology and detecting firewalls/NAT devices**.

---

## **📌 2.6 Example Traceroute Scan**

```bash
sudo nmap -sS --traceroute MACHINE_IP
```

### **🖥️ Sample Output**

```plaintext
Starting Nmap 7.60 ( https://nmap.org ) at 2021-09-10 05:05 BST
Nmap scan report for MACHINE_IP
Host is up (0.0015s latency).
Not shown: 994 closed ports
PORT    STATE SERVICE
22/tcp  open  ssh
25/tcp  open  smtp
80/tcp  open  http
110/tcp open  pop3
111/tcp open  rpcbind
143/tcp open  imap
MAC Address: 02:A0:E7:B5:B6:C5 (Unknown)

TRACEROUTE
HOP RTT     ADDRESS
1   1.48 ms MACHINE_IP

Nmap done: 1 IP address (1 host up) scanned in 1.59 seconds
```

📌 **Key Takeaways:**  
✔ **Only one hop detected**, meaning the **target is directly connected** to the scanner.  
✔ **More hops indicate the presence of routers/firewalls** between you and the target.  
✔ Some routers **intentionally drop TTL-exceeded packets**, hiding their presence.

🚀 **Next Step:** Use OS and traceroute results to **map network defenses and detect vulnerabilities!**

---
# **3. Nmap Scripting Engine (NSE)**

---

## **📌 3.1 Introduction to Nmap Scripts**

✔ **Nmap has a built-in scripting engine (NSE)** to enhance functionality.  
✔ Scripts are written in **Lua** and stored in **`/usr/share/nmap/scripts/`**.  
✔ **600+ scripts** exist in categories like **authentication, brute force, discovery, vulnerability scanning, and exploitation**.

---

## **🔍 3.2 NSE Script Categories**

|**Category**|**Purpose**|
|---|---|
|**auth**|Authentication-related scripts|
|**broadcast**|Discovers hosts via broadcast messages|
|**brute**|Performs brute-force password attacks|
|**default**|Runs default scripts (same as `-sC`)|
|**discovery**|Retrieves information (e.g., DNS, database tables)|
|**dos**|Detects servers vulnerable to DoS attacks|
|**exploit**|Attempts to exploit known vulnerabilities|
|**external**|Uses third-party services like VirusTotal|
|**fuzzer**|Launches fuzzing attacks|
|**intrusive**|Intrusive scripts (e.g., exploitation, brute force)|
|**malware**|Scans for backdoors and malicious activity|
|**safe**|Safe scripts that won't crash the target|
|**version**|Retrieves service versions|
|**vuln**|Checks for vulnerable services|

📌 **Caution:**  
✔ **Some scripts are intrusive and may exploit the target**.  
✔ Use **only authorized scripts** to avoid **legal or ethical issues**.

---

## **📌 3.3 Running NSE Scripts**

✔ Run default scripts using **`-sC`** or **`--script=default`**.  
✔ Use **`--script=SCRIPTS`** to specify individual scripts.  
✔ Match patterns using **wildcards (`*`)** to run multiple scripts.

---

## **🔍 3.4 NSE Script Usage Commands**

|**Command**|**Purpose**|
|---|---|
|`sudo nmap -sS -sC MACHINE_IP`|Runs default scripts|
|`sudo nmap --script=SCRIPTS MACHINE_IP`|Runs specified scripts|
|`sudo nmap --script="ftp*"`|Runs all scripts starting with "ftp"|

📌 **Examples:**  
✔ Running a SYN scan with default scripts:

```bash
sudo nmap -sS -sC MACHINE_IP
```

✔ Running a specific script (e.g., `http-title` to grab page titles):

```bash
sudo nmap --script=http-title MACHINE_IP
```

✔ Running all scripts related to HTTP:

```bash
sudo nmap --script="http-*" MACHINE_IP
```

---

## **📌 3.5 Example: Running Default Scripts**

```bash
sudo nmap -sS -sC MACHINE_IP
```

### **🖥️ Sample Output**

```plaintext
Starting Nmap 7.60 ( https://nmap.org ) at 2021-09-10 05:08 BST
Nmap scan report for MACHINE_IP
Host is up (0.0011s latency).
Not shown: 994 closed ports
PORT    STATE SERVICE
22/tcp  open  ssh
| ssh-hostkey: 
|   1024 d5:80:97:a3:a8:3b:57:78:2f:0a:78:ae:ad:34:24:f4 (DSA)
|   2048 aa:66:7a:45:eb:d1:8c:00:e3:12:31:d8:76:8e:ed:3a (RSA)
|   256 3d:82:72:a3:07:49:2e:cb:d9:87:db:08:c6:90:56:65 (ECDSA)
|_  256 dc:f0:0c:89:70:87:65:ba:52:b1:e9:59:f7:5d:d2:6a (EdDSA)
80/tcp  open  http
|_http-title: Welcome to nginx on Debian!
```

📌 **Key Findings:**  
✔ **SSH service (port 22)** – Extracted **public keys**.  
✔ **HTTP service (port 80)** – Found **nginx default page**.  
✔ **SMTP service (port 25)** – Extracted **server details**.

---

## **📌 3.6 Example: Running a Specific Script**

✔ Run the **http-date** script to get the web server's time:

```bash
sudo nmap -sS -n --script="http-date" MACHINE_IP
```

### **🖥️ Sample Output**

```plaintext
PORT    STATE SERVICE
80/tcp  open  http
|_http-date: Fri, 10 Sep 2021 07:04:26 GMT; 0s from local time.
```

📌 **Key Takeaways:**  
✔ The **server’s date and time** match local time.  
✔ Can help detect **misconfigured clocks or outdated servers**.

---

## **📌 3.7 Writing and Using Custom NSE Scripts**

✔ **Scripts can be downloaded or written manually**.  
✔ To install a custom script:  
1️⃣ **Download it to** `/usr/share/nmap/scripts/`.  
2️⃣ **Update the Nmap script database**:

```bash
sudo nmap --script-updatedb
```

3️⃣ **Run the custom script**:

```bash
sudo nmap --script=custom-script.nse MACHINE_IP
```

📌 **Security Tip:**  
✔ **Never run unverified scripts** from untrusted sources.  
✔ Review scripts **manually** before execution.

🚀 **Next Step:** Use NSE scripts to **automate vulnerability detection and enumeration!**

---
# **4. Saving and Analyzing Nmap Scan Results**

---

## **📌 4.1 Overview**

✔ **Saving scan results** is essential for documentation and later analysis.  
✔ **Nmap supports multiple output formats**, each suited for different needs.  
✔ Choosing a **consistent naming convention** helps organize scans efficiently.

---

## **🔍 4.2 Output Formats**

|**Format**|**Command**|**Purpose**|
|---|---|---|
|**Normal**|`-oN FILENAME`|Human-readable format (default output style)|
|**Grepable**|`-oG FILENAME`|Optimized for filtering with `grep`|
|**XML**|`-oX FILENAME`|Machine-readable format for integration with other tools|
|**All Formats**|`-oA FILENAME`|Saves in **Normal, Grepable, and XML** simultaneously|
|**Script Kiddie**|`-oS FILENAME`|A joke format that "leetifies" the text output|

---

## **📌 4.3 Normal Output Format (`-oN`)**

✔ Similar to **console output**, readable and structured.  
✔ Useful for quick **manual review** of scan results.  
✔ Example command:

```bash
sudo nmap -sS -sV -O -oN scan_results.nmap MACHINE_IP
```

### **🖥️ Sample Output (`scan_results.nmap`)**

```plaintext
# Nmap 7.60 scan initiated Fri Sep 10 05:14:19 2021 as: nmap -sS -sV -O -oN scan_results.nmap 10.10.26.248
Nmap scan report for 10.10.26.248
Host is up (0.00086s latency).
Not shown: 994 closed ports
PORT    STATE SERVICE VERSION
22/tcp  open  ssh     OpenSSH 6.7p1 Debian 5+deb8u8 (protocol 2.0)
25/tcp  open  smtp    Postfix smtpd
80/tcp  open  http    nginx 1.6.2
110/tcp open  pop3    Dovecot pop3d
```

---

## **📌 4.4 Grepable Output Format (`-oG`)**

✔ Designed for **quick filtering using `grep`**.  
✔ Condenses output into **fewer lines**.  
✔ Example command:

```bash
sudo nmap -sS -sV -O -oG scan_results.gnmap MACHINE_IP
```

### **🖥️ Sample Output (`scan_results.gnmap`)**

```plaintext
# Nmap 7.60 scan initiated Fri Sep 10 05:14:19 2021 as: nmap -sS -sV -O -oG scan_results.gnmap 10.10.26.248
Host: 10.10.26.248	Status: Up
Host: 10.10.26.248	Ports: 22/open/tcp//ssh//OpenSSH 6.7p1 Debian 5+deb8u8/, 80/open/tcp//http//nginx 1.6.2/
```

✔ **Example: Extract all HTTP services using `grep`**

```bash
grep http scan_results.gnmap
```

✔ **More detailed search (extract SSH and HTTP ports)**

```bash
grep -E "ssh|http" scan_results.gnmap
```

---

## **📌 4.5 XML Output Format (`-oX`)**

✔ **Machine-readable format** – useful for **automation & external tools**.  
✔ Integrates with **Nmap GUI tools** like **Zenmap**.  
✔ Example command:

```bash
sudo nmap -sS -sV -O -oX scan_results.xml MACHINE_IP
```

### **🖥️ Sample XML Output (`scan_results.xml`)**

```xml
<?xml version="1.0"?>
<nmaprun scanner="nmap" args="nmap -sS -sV -O -oX scan_results.xml 10.10.26.248">
  <host>
    <status state="up" reason="arp-response"/>
    <address addr="10.10.26.248" addrtype="ipv4"/>
    <ports>
      <port protocol="tcp" portid="22">
        <state state="open" reason="syn-ack"/>
        <service name="ssh" version="OpenSSH 6.7p1"/>
      </port>
      <port protocol="tcp" portid="80">
        <state state="open" reason="syn-ack"/>
        <service name="http" version="nginx 1.6.2"/>
      </port>
    </ports>
  </host>
</nmaprun>
```

📌 **Convert XML to readable format** using `xsltproc`:

```bash
xsltproc scan_results.xml -o scan_results.html
```

**Opens scan results in a browser-friendly format.**

---

## **📌 4.6 Saving All Formats (`-oA`)**

✔ Saves **Normal, Grepable, and XML outputs** in one command.  
✔ Example command:

```bash
sudo nmap -sS -sV -O -oA scan_results MACHINE_IP
```

✔ This will generate:

- **`scan_results.nmap`** (Normal output)
- **`scan_results.gnmap`** (Grepable output)
- **`scan_results.xml`** (XML output)

---

## **📌 4.7 Script Kiddie Format (`-oS`)**

✔ **Joke format**, makes output look "leet" (`1337`).  
✔ **Not useful for real analysis**.  
✔ Example command:

```bash
sudo nmap -sS -oS scan_results.kiddie MACHINE_IP
```

### **🖥️ Sample Output (`scan_results.kiddie`)**

```plaintext
$tart!ng nMaP 7.60 ( httpz://nMap.0rG ) at 2021-09-10 05:17 B$T
HOSt !s uP (0.00095s LatEncy).
N0T $H0wn: 994 closed pOrtS
PoRT    st4Te SeRViC3 VERS1on
22/tcp  Open  ssH     Op3n$$H 6.7p1 Deb|an 5+dEb8u8 (pr0t0COl 2.0)
80/tcp  0p3n  http    Ng1nx 1.6.2
```

📌 **Use it just for fun – not for real penetration testing!**

---

## **📌 4.8 Summary of Output Commands**

|**Format**|**Command**|**Best Use Case**|
|---|---|---|
|**Normal**|`-oN scan_results.nmap`|Human-readable report|
|**Grepable**|`-oG scan_results.gnmap`|Filtering with `grep`|
|**XML**|`-oX scan_results.xml`|Machine-readable, automation|
|**All Formats**|`-oA scan_results`|Saves in Normal, Grepable, and XML formats|
|**Script Kiddie**|`-oS scan_results.kiddie`|Just for fun, no practical use|

---

## **📌 4.9 Best Practices for File Management**

✔ **Use meaningful filenames** (e.g., `scan_10.10.26.248_tcp.nmap`).  
✔ **Store scans in structured directories** (`/scans/target_ip/`).  
✔ **Use `-oA` for comprehensive saving** in multiple formats.  
✔ **Automate scan storage using scripts** (e.g., save all scans in timestamped files).

🚀 **Next Step:** Use `grep` and `awk` to extract specific scan details efficiently!

---
# **5. Summary of Advanced Nmap Scanning**

---

## **📌 5.1 Key Takeaways**

✔ **Service and Version Detection (`-sV`)** – Identifies running services and their versions.  
✔ **OS Detection (`-O`)** – Determines the target’s operating system.  
✔ **Traceroute (`--traceroute`)** – Identifies network hops between you and the target.  
✔ **Nmap Scripting Engine (`--script`)** – Runs predefined or custom scripts for advanced scanning.  
✔ **Saving Scan Results (`-oN`, `-oG`, `-oX`, `-oA`)** – Different formats for storing scan output efficiently.

---

## **🔍 5.2 Important Nmap Options**

|**Option**|**Description**|
|---|---|
|`-sV`|Determine service and version info on open ports|
|`-sV --version-light`|Use the most likely probes (intensity 2)|
|`-sV --version-all`|Try all available probes (intensity 9)|
|`-O`|Detect the target's OS|
|`--traceroute`|Run traceroute to map network hops|
|`--script=SCRIPTS`|Execute specific Nmap scripts|
|`-sC` or `--script=default`|Run default scripts|
|`-A`|Equivalent to `-sV -O -sC --traceroute`|
|`-oN FILENAME`|Save scan results in **normal format** (human-readable)|
|`-oG FILENAME`|Save scan results in **grepable format** (for filtering)|
|`-oX FILENAME`|Save scan results in **XML format** (for automation)|
|`-oA FILENAME`|Save scan results in **all formats** (normal, grepable, XML)|

---

## **📌 5.3 Summary**

🚀 **Nmap is a powerful tool** that provides insights into open ports, running services, OS details, and network architecture.  
🛠 **Scripts and output formatting** enhance Nmap's functionality for penetration testing and security assessments.  
📂 **Saving and organizing scans** efficiently ensures future reference and analysis.

💡 **Next Step:** Start combining these techniques to **automate scanning workflows** and **interpret scan results effectively!**