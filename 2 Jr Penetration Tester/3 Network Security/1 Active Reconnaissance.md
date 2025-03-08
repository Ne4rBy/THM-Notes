# **1. Introduction to Active Reconnaissance**

---

## **📌 1.1 What is Active Reconnaissance?**

Active reconnaissance involves **direct interaction with the target system** to gather information about its network, services, and infrastructure. Unlike **passive reconnaissance**, which relies on publicly available data, **active reconnaissance requires sending requests or probes** to extract insights.

### **🔹 Key Differences Between Passive and Active Reconnaissance**

|**Feature**|**Passive Reconnaissance**|**Active Reconnaissance**|
|---|---|---|
|**Interaction**|No direct connection to the target|Requires direct connection|
|**Detection Risk**|Low (stealthy)|Higher (leaves logs & traces)|
|**Examples**|WHOIS, DNSDumpster, Shodan.io|Ping, Traceroute, Telnet, nc, Web Browsing|
|**Use Case**|Gathering public info|Checking live services, open ports|

⚠️ **Legal Warning**: Since active reconnaissance involves interacting with a system, you **must obtain legal authorization** before testing any network that isn’t yours.

---

## **📌 1.2 Why is Active Reconnaissance Important?**

Active recon allows **penetration testers** and **security analysts** to:

- **Identify live hosts** and **open ports**.
- **Map the network topology** (understanding paths between systems).
- **Enumerate services** and **version details**.
- **Detect firewall rules and filtering mechanisms**.

---

## **📌 1.3 Tools Used in Active Reconnaissance**

In this room, we will explore several key **active recon tools**, which are either **pre-installed** on most OS or easily obtainable.

|**Tool**|**Purpose**|
|---|---|
|**Web Browser Developer Tools**|Extracting information from websites, inspecting network traffic|
|**Ping**|Checking host availability and response time|
|**Traceroute (tracert in Windows)**|Mapping network paths and detecting firewalls|
|**Telnet**|Manually interacting with services (HTTP, SMTP, FTP, etc.)|
|**Netcat (nc)**|Port scanning, service enumeration, and banner grabbing|

---

## **📌 1.4 Blending Active Recon into Normal Activity**

Not all active recon activity is suspicious. If performed strategically, it can blend into **regular user behavior**:

- **Browsing a website** is a normal activity; using **developer tools** to inspect requests is a stealthy recon method.
- **Sending a ping request** may look like a normal health check.
- **Using telnet or nc to interact with open ports** might not be suspicious if done sporadically.

Understanding how to **disguise reconnaissance within normal traffic** is useful for **red teamers** (attackers) to evade detection and for **blue teamers** (defenders) to recognize abnormal patterns.

---

## **📌 1.5 What’s Next?**

This room will guide you through:

1. **Using web browsers for reconnaissance** (developer tools & extensions).
2. **Utilizing network tools like ping, traceroute, telnet, and netcat** for scanning and enumeration.
3. **Analyzing the collected data** to map out potential attack surfaces.

🚀 **Let’s dive into active reconnaissance!** 🕵️‍♂️

---
# **2. Web Browsers for Active Reconnaissance**

---

## **📌 2.1 Using Web Browsers for Information Gathering**

A **web browser** can be an **efficient reconnaissance tool**, as it interacts with web applications and provides valuable insights about a target. Browsers connect to web services via:

- **TCP port 80** (Default for HTTP)
- **TCP port 443** (Default for HTTPS)

However, **web servers may be running on non-standard ports**, and you can access them by specifying the port in the URL. Example:

```
https://127.0.0.1:8834/
```

This request attempts to connect to **port 8834** over **HTTPS**.

---

## **📌 2.2 Web Browser Developer Tools**

Most modern browsers come with **Developer Tools**, which allow penetration testers to inspect web applications.

### **🔹 Opening Developer Tools**

- **Windows/Linux:** Press `Ctrl + Shift + I`
- **Mac:** Press `⌥ + ⌘ + I`

Once opened, you can explore multiple tabs for information:

|**Tab**|**Purpose**|
|---|---|
|**Elements**|View and modify **HTML/CSS** structure.|
|**Console**|Execute JavaScript, debug web interactions.|
|**Network**|Inspect **HTTP requests & responses**, detect **API endpoints**.|
|**Application**|View **cookies, local storage, and session storage**.|
|**Security**|Analyze **SSL/TLS certificates** and security headers.|

---

## **📌 2.3 Useful Browser Extensions for Recon**

While Developer Tools are powerful, **browser extensions** can further enhance reconnaissance capabilities. Below are some **recommended extensions** for **Firefox and Chrome**:

### **🔹 FoxyProxy**

- **Purpose:** Easily switch between proxy servers.
- **Use Case:** Essential when using **Burp Suite** or **other intercepting proxies**.
- **Download:** [Firefox](https://addons.mozilla.org/en-US/firefox/addon/foxyproxy-standard/) | [Chrome](https://chrome.google.com/webstore/detail/foxyproxy-standard)

### **🔹 User-Agent Switcher and Manager**

- **Purpose:** Modify your browser’s **User-Agent** string to mimic different browsers or devices.
- **Use Case:** Evade basic **security filters** or test **mobile versions** of a site.
- **Download:** [Firefox](https://addons.mozilla.org/en-US/firefox/addon/user-agent-string-switcher/) | [Chrome](https://chrome.google.com/webstore/detail/user-agent-switcher)

### **🔹 Wappalyzer**

- **Purpose:** Identify **technologies used** by a website (CMS, frameworks, analytics, etc.).
- **Use Case:** Helps to **profile** a target’s **tech stack** for further exploitation.
- **Download:** [Firefox](https://addons.mozilla.org/en-US/firefox/addon/wappalyzer/) | [Chrome](https://chrome.google.com/webstore/detail/wappalyzer)

---

## **📌 2.4 How Can Web Browsing Help in Recon?**

Browsing a website can provide:

1. **Subdomains & hidden endpoints** (via JavaScript files or API calls).
2. **CMS & frameworks** used (`Wappalyzer`).
3. **Cookies & authentication tokens** (`Application` tab in DevTools).
4. **Misconfigured security settings** (checking HTTP headers via `Security` tab).
5. **Server response behavior** (capturing **HTTP requests** in `Network` tab).

**🛠 Example: Checking for Sensitive Data** Inspecting **JavaScript files** via DevTools (`Sources` tab) may reveal:

```js
var apiKey = "SECRET-API-KEY-12345";
```

This could be **an exposed API key**, which might be **exploitable**.

---

## **📌 2.5 Summary**

- **Web browsers** can be **powerful reconnaissance tools** when combined with **Developer Tools** and **extensions**.
- **DevTools** allow inspection of **HTTP requests, storage, security settings, and web page source code**.
- **Extensions like FoxyProxy, User-Agent Switcher, and Wappalyzer** help gather information **without triggering security alarms**.

🚀 **Next, we will explore networking tools like Ping, Traceroute, and Telnet for further active reconnaissance.**

---
# **3. Using Ping for Active Reconnaissance**

---

## **📌 3.1 What is Ping?**

The `ping` command is used to test **network connectivity** between two systems. It works by sending **ICMP Echo Request** packets to a target and waiting for an **ICMP Echo Reply**.

**Main Uses of Ping:**

- **Check if a system is online** before further reconnaissance.
- **Measure response time (latency).**
- **Detect network issues or packet loss.**

Ping follows the **Internet Control Message Protocol (ICMP)** and uses:

- **Type 8:** ICMP Echo Request (sent by the attacker’s machine).
- **Type 0:** ICMP Echo Reply (response from the target).

---

## **📌 3.2 Syntax & Usage**

### **🔹 Basic Ping Command**

To ping a target using its IP address:

```bash
ping MACHINE_IP
```

By default, this sends continuous requests **until stopped** (`CTRL + C`).

### **🔹 Limit Number of Packets**

On **Linux/macOS**, use `-c`:

```bash
ping -c 5 MACHINE_IP
```

On **Windows**, use `-n`:

```cmd
ping -n 5 MACHINE_IP
```

This sends **five packets** to the target.

### **🔹 Example Output of a Successful Ping**

```bash
user@AttackBox$ ping -c 5 MACHINE_IP
PING MACHINE_IP (MACHINE_IP) 56(84) bytes of data.
64 bytes from MACHINE_IP: icmp_seq=1 ttl=64 time=0.636 ms
64 bytes from MACHINE_IP: icmp_seq=2 ttl=64 time=0.483 ms
64 bytes from MACHINE_IP: icmp_seq=3 ttl=64 time=0.396 ms
64 bytes from MACHINE_IP: icmp_seq=4 ttl=64 time=0.416 ms
64 bytes from MACHINE_IP: icmp_seq=5 ttl=64 time=0.445 ms

--- MACHINE_IP ping statistics ---
5 packets transmitted, 5 received, 0% packet loss, time 4097ms
rtt min/avg/max/mdev = 0.396/0.475/0.636/0.086 ms
```

**Key Takeaways:**

- The system **replied**, meaning it is **online** and **reachable**.
- **No packet loss**, indicating a **stable connection**.
- The **round-trip time (RTT)** shows the delay in milliseconds.

---

## **📌 3.3 What If Ping Fails?**

If `ping` does not return any response, you might see this error:

```bash
user@AttackBox$ ping -c 5 MACHINE_IP
PING MACHINE_IP (MACHINE_IP) 56(84) bytes of data.
From ATTACKBOX_IP icmp_seq=1 Destination Host Unreachable
From ATTACKBOX_IP icmp_seq=2 Destination Host Unreachable
From ATTACKBOX_IP icmp_seq=3 Destination Host Unreachable
From ATTACKBOX_IP icmp_seq=4 Destination Host Unreachable
From ATTACKBOX_IP icmp_seq=5 Destination Host Unreachable

--- MACHINE_IP ping statistics ---
5 packets transmitted, 0 received, +5 errors, 100% packet loss, time 4098ms
```

### **🔹 Reasons Why Ping Might Fail**

|**Possible Cause**|**Explanation**|
|---|---|
|**Target is offline**|The system is turned off, crashed, or disconnected.|
|**Network issues**|A faulty network device or incorrect routing may be blocking packets.|
|**Firewall blocking ICMP**|Some systems (e.g., Windows) block ping by default.|
|**Your system is disconnected**|Check if your own network is down.|

---

## **📌 3.4 Why Is Ping Important for Pentesting?**

1. **Confirm if a target is online** before running scans.
2. **Detect firewalls** (if a host is online but does not respond to ping).
3. **Measure response time** to determine network distance.

⚠️ **Note:** Some **firewalls block ICMP traffic** to prevent ping scans, so lack of response does **not** always mean a system is offline.

🚀 **Next, we will explore traceroute and its importance in network reconnaissance.**

---
# **4. Using Traceroute for Network Reconnaissance**

---

## **📌 4.1 What is Traceroute?**

The `traceroute` (Linux/macOS) or `tracert` (Windows) command traces the **path** that packets take from your system to a target host. It helps identify:

- The **number of routers (hops)** between your system and the target.
- The **IP addresses of routers** along the route.
- Possible **network issues or routing changes**.

### **🔹 Why is Traceroute Useful?**

- **Identifies network paths** between attacker and target.
- **Detects firewalls and network restrictions**.
- **Finds alternative attack vectors** by revealing intermediary routers.

---

## **📌 4.2 How Traceroute Works**

Traceroute manipulates the **Time-To-Live (TTL)** field in an IP packet:

1. Sends a packet with **TTL = 1** → First router decrements TTL to **0** and sends a **"Time Exceeded" ICMP message** back.
2. Sends another packet with **TTL = 2** → Second router decrements TTL to **0** and replies.
3. Repeats this process until the packet **reaches the target**.

⚠️ **Dynamic Routing:** Some packets might take different paths on different runs due to **load balancing** and network changes.

---

## **📌 4.3 Running Traceroute**

### **🔹 Linux/macOS**

```bash
traceroute TARGET_IP
```

### **🔹 Windows**

```cmd
tracert TARGET_IP
```

### **🔹 Example Output**

```bash
user@AttackBox$ traceroute tryhackme.com
traceroute to tryhackme.com (172.67.69.208), 30 hops max, 60 byte packets
 1  ec2-3-248-240-5.eu-west-1.compute.amazonaws.com (3.248.240.5)  2.663 ms *
 2  100.66.8.86 (100.66.8.86)  43.231 ms 100.65.21.64 (100.65.21.64)  18.886 ms
 3  * 100.66.16.176 (100.66.16.176)  8.006 ms *
 4  172.67.69.208 (172.67.69.208)  17.976 ms
```

### **🔹 Key Observations**

- **Each line = One router/hop.**
- `*` **means no response** from a router (firewall blocking ICMP or silent router).
- **Last hop is the target system.**

---

## **📌 4.4 Traceroute Variations**

|**OS/Tool**|**Method Used**|
|---|---|
|Linux/macOS|**UDP packets** by default|
|Windows|**ICMP Echo Requests** (like `ping`)|
|`traceroute -I`|Uses **ICMP Echo Requests** instead of UDP|
|`traceroute -T`|Uses **TCP SYN packets** (bypasses some firewalls)|

---

## **📌 4.5 Why Traceroute Matters in Pentesting**

- **Finds network topology** between attacker and target.
- **Identifies firewalls/NAT devices** (devices that don’t respond to pings).
- **Maps alternative attack paths** (e.g., routers with weak security).

⚠️ **Limitations:**

- Some routers **block ICMP responses**, leading to missing hops.
- Network **load balancing** can cause different results on each run.

---

## **📌 4.6 Summary**

✅ **Traceroute helps map network paths and identify intermediary routers.**  
✅ **Different traceroute methods exist for bypassing restrictions.**  
✅ **Firewalls and routing changes may affect results.**

🚀 **Next, we will explore telnet and netcat for deeper reconnaissance.**

---
# **5. Using Telnet for Network Reconnaissance**

---

## **📌 5.1 What is Telnet?**

**TELNET (Teletype Network)** is a protocol from **1969** used for remote access via a command-line interface (CLI). However, **Telnet is insecure** because:

- **Sends data (including passwords) in plaintext**.
- **Easily intercepted by attackers**.
- **No encryption** → Use **SSH** instead for secure remote access.

Despite security flaws, **Telnet remains useful for reconnaissance**.

### **🔹 Telnet’s Role in Pentesting**

- **Manually connect to services** running on different ports.
- **Grab banners** from services (identify versions & vulnerabilities).
- **Simulate client requests** (HTTP, SMTP, FTP, etc.).

---

## **📌 5.2 How to Use Telnet**

### **🔹 Syntax**

```bash
telnet TARGET_IP PORT
```

- **TARGET_IP** → The IP address or hostname of the target.
- **PORT** → The service port number.

⚠️ **Telnet only works on TCP-based services.** UDP-based services require `nc` (netcat).

### **🔹 Example: Connecting to a Web Server**

We can use `telnet` to **manually send HTTP requests** to port **80** (HTTP):

```bash
telnet 10.10.63.76 80
```

### **🔹 Simulating a Web Request (HTTP 1.1)**

Once connected, type:

```
GET / HTTP/1.1
host: telnet
```

Press **Enter twice** to send the request.

### **🔹 Expected Response**

```plaintext
HTTP/1.1 200 OK
Server: nginx/1.6.2
Date: Tue, 17 Aug 2021 11:13:25 GMT
Content-Type: text/html
Content-Length: 867
Last-Modified: Tue, 17 Aug 2021 11:12:16 GMT
Connection: keep-alive
ETag: "611b9990-363"
Accept-Ranges: bytes
```

### **🔹 Key Findings**

- **Server: nginx/1.6.2** → Web server type and version.
- **Content-Type: text/html** → Serving an HTML page.
- **Last-Modified: Date** → Last time the page was updated.

🎯 **If a web server is outdated, it may have known vulnerabilities!**

---

## **📌 5.3 Using Telnet for Other Services**

### **🔹 Check an SMTP (Mail) Server on Port 25**

```bash
telnet 10.10.63.76 25
```

Try sending `EHLO example.com` to check for supported SMTP commands.

### **🔹 Check an FTP Server on Port 21**

```bash
telnet 10.10.63.76 21
```

Expected banner:

```plaintext
220 FTP Server ready.
```

### **🔹 Check an SSH Server (Will Fail)**

```bash
telnet 10.10.63.76 22
```

- **SSH servers reject Telnet connections**.
- Use **`nc` (netcat) or `nmap`** instead.

---

## **📌 5.4 Limitations of Telnet**

⚠️ **Not all services respond via Telnet!**

- **Encrypted services (e.g., HTTPS, SSH) will reject Telnet.**
- **Firewalls may block Telnet connections** on sensitive ports.

---

## **📌 5.5 Alternative Tools**

|**Tool**|**Use Case**|
|---|---|
|**Netcat (`nc`)**|Better for banner grabbing, works with both TCP & UDP|
|**Nmap (`nmap -sV`)**|Service version detection|
|**Curl (`curl -v`)**|HTTP-specific, retrieves webpage headers|

---

## **📌 5.6 Summary**

✅ **Telnet can be used to manually check open ports and service banners.**  
✅ **It’s useful for identifying outdated or vulnerable services.**  
✅ **It works best on HTTP, FTP, and SMTP but not encrypted protocols.**  
✅ **Use `nc`, `nmap`, or `curl` as alternatives for more advanced analysis.**

🚀 **Next, we will explore netcat (`nc`) for more advanced banner grabbing and network scanning.**

---
# **6. Using Netcat (`nc`) for Network Reconnaissance and Communication**

---

## **📌 6.1 What is Netcat?**

**Netcat (`nc`)** is a **Swiss Army knife** for networking. It supports **both TCP and UDP**, allowing:

- **Port scanning**.
- **Banner grabbing**.
- **Sending and receiving data over networks**.
- **Acting as a server or client**.
- **Creating reverse shells (post-exploitation)**.

Netcat is a better alternative to `telnet` for **interacting with open ports**.

---

## **📌 6.2 Netcat as a Client (Banner Grabbing)**

### **🔹 Syntax**

```bash
nc TARGET_IP PORT
```

- **TARGET_IP** → The IP address or hostname of the target.
- **PORT** → The port number of the service.

### **🔹 Example: Connecting to a Web Server**

```bash
nc 10.10.63.76 80
```

Once connected, type:

```
GET / HTTP/1.1
host: netcat
```

Press **Shift+Enter twice** to send the request.

### **🔹 Expected Response**

```plaintext
HTTP/1.1 200 OK
Server: nginx/1.6.2
Date: Tue, 17 Aug 2021 11:39:49 GMT
Content-Type: text/html
Content-Length: 867
Last-Modified: Tue, 17 Aug 2021 11:12:16 GMT
Connection: keep-alive
ETag: "611b9990-363"
Accept-Ranges: bytes
```

🎯 **Key Takeaway:** We successfully retrieved the **server type (`nginx/1.6.2`)**, which might have known vulnerabilities.

---

## **📌 6.3 Netcat as a Server**

### **🔹 Start a Listener on a Port**

```bash
nc -vnlp 1234
```

- **`-l`** → Listen mode.
- **`-p 1234`** → Listen on port 1234.
- **`-n`** → Disable DNS resolution (faster).
- **`-v`** → Verbose output (use `-vv` for extra detail).

### **🔹 Connect to the Listening Server**

On another machine, run:

```bash
nc 10.10.63.76 1234
```

- **Replace `10.10.63.76`** with the **server’s IP**.

### **🔹 Echo Testing**

After connecting:

- **Type anything on the client** → It appears on the server.
- **Type anything on the server** → It appears on the client.

📌 **This method is useful for testing open ports and creating simple communication channels!**

---

## **📌 6.4 Persistent Listener**

By default, Netcat **stops listening** after the first client disconnects. Use `-k` to **keep it alive**:

```bash
nc -vnlkp 1234
```

---

## **📌 6.5 Summary**

✅ **Netcat (`nc`) is more powerful than `telnet` for manual port testing.**  
✅ **It allows connecting to services, grabbing banners, and interacting with open ports.**  
✅ **It can act as a server, allowing simple chat or data transfer.**  
✅ **Use `-k` to keep a persistent listener for multiple clients.**

🚀 **Next, we’ll explore using Netcat for file transfers and reverse shells!**