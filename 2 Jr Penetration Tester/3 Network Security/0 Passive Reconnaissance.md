# **1. Introduction to Reconnaissance**

---

## **📌 1.1 Understanding Reconnaissance**

Reconnaissance (**recon**) is the **first phase** in **The Unified Kill Chain**, where an attacker gathers information about a target. Similarly, defenders must understand what adversaries can learn about their systems.

Sun Tzu once said in _The Art of War_:  
🗣️ **"If you know the enemy and know yourself, your victory will not stand in doubt."**  
This concept applies to cybersecurity—**knowing your systems and your attacker's methods is crucial**.

---

## **📌 1.2 Types of Reconnaissance**

Recon is divided into **two types**:

### **1️⃣ Passive Reconnaissance** 🕵️‍♂️

✅ **Does not directly interact** with the target.  
✅ Uses **publicly available information**.  
✅ **Difficult to detect** since no direct engagement occurs.

**Examples of Passive Reconnaissance:**  
🔹 Looking up **DNS records** from a public DNS server.  
🔹 Searching for **job postings** mentioning target infrastructure.  
🔹 Reading **news articles** about the target company.

---

### **2️⃣ Active Reconnaissance** 🎯

✅ **Directly interacts** with the target.  
✅ **Easier to detect** as it involves engaging with systems.  
✅ May require **legal authorization** to avoid legal trouble.

**Examples of Active Reconnaissance:**  
🔹 **Connecting to company servers** (e.g., HTTP, FTP, SMTP).  
🔹 **Calling employees** to extract information (**social engineering**).  
🔹 **Physically entering premises** pretending to be a repairman (**physical recon**).

---

## **📌 1.3 Legal Considerations**

🔴 **Active reconnaissance can be illegal without proper authorization.**  
🔴 Ethical hackers and penetration testers must obtain **explicit permission** before performing any active reconnaissance.

🚀 **Next Steps:**  
🔎 **Explore passive and active reconnaissance techniques in-depth!**

---
# **2. WHOIS Enumeration**

---

## **📌 2.1 What is WHOIS?**

**WHOIS** is a **request-response protocol** that follows the **RFC 3912** specification. It operates over **TCP port 43** and is maintained by **domain registrars**. WHOIS queries provide valuable information about a domain name.

---

## **📌 2.2 What Information Can WHOIS Reveal?**

A WHOIS query can provide the following details:

### **✅ Registrar Information**

- Which **domain registrar** was used for registration?
- The **registrar’s WHOIS server URL**.

### **✅ Contact Information**

- **Registrant name, organization, address, phone, and email** (unless protected by a privacy service).
- **Administrative and technical contact details**.

### **✅ Domain Details**

- **Creation Date** – When the domain was first registered.
- **Update Date** – When it was last updated.
- **Expiration Date** – When the domain will expire and need renewal.

### **✅ Name Server Information**

- **Authoritative name servers** responsible for resolving the domain.

---

## **📌 2.3 How to Perform a WHOIS Query?**

### **Using a Linux Terminal**

Run the following command to query WHOIS data:

```bash
whois DOMAIN_NAME
```

**Example:**

```bash
whois tryhackme.com
```

### **Sample WHOIS Output**

```
Domain name: tryhackme.com
Registry Domain ID: 2282723194_DOMAIN_COM-VRSN
Registrar WHOIS Server: whois.namecheap.com
Registrar URL: http://www.namecheap.com
Updated Date: 2021-05-01T19:43:23.31Z
Creation Date: 2018-07-05T19:46:15.00Z
Registrar Registration Expiration Date: 2027-07-05T19:46:15.00Z
Registrar: NAMECHEAP INC
Domain Status: clientTransferProhibited
```

---

## **📌 2.4 Interpreting WHOIS Data**

1️⃣ **Registrar Details** – The WHOIS query was handled by _whois.namecheap.com_, meaning Namecheap is the domain’s registrar.  
2️⃣ **Domain Dates** – The domain was created in _2018_ and will expire in _2027_.  
3️⃣ **Registrant Information** – The registrant’s details may be visible **unless hidden** by a **privacy service**.  
4️⃣ **DNS Server Information** – Identifies **which name servers** to query for DNS records.

---

## **📌 2.5 WHOIS for Attack Surface Discovery**

Penetration testers can leverage WHOIS information for:

🔹 **Social Engineering Attacks** – Using admin contact details for phishing.  
🔹 **DNS Server Attacks** – Identifying potential misconfigurations.  
🔹 **Email Server Enumeration** – Identifying email servers for further reconnaissance.

---

## **📌 2.6 WHOIS Privacy & Limitations**

🚨 **Privacy Protection Services** – Many registrants use **privacy services** to hide contact details.  
🚨 **Redacted WHOIS Data** – Some WHOIS providers **mask email addresses** to prevent spam and abuse.  
🚨 **Rate Limiting** – Registrars may limit WHOIS queries to prevent automated data harvesting.

---

🚀 **Next Steps:**  
🔎 **Explore DNS enumeration techniques!**

---
# **3. DNS Enumeration with `nslookup` and `dig`**

---

## **📌 3.1 What is DNS Enumeration?**

DNS Enumeration is the process of gathering information about a domain’s **IP addresses, mail servers, subdomains, and configurations** by querying DNS servers. Attackers and penetration testers use it to **identify attack surfaces**.

---

## **📌 3.2 Using `nslookup` for DNS Queries**

The `nslookup` command allows us to perform DNS lookups manually.

### **🔹 Basic Syntax:**

```bash
nslookup DOMAIN_NAME
```

OR

```bash
nslookup -type=RECORD_TYPE DOMAIN_NAME DNS_SERVER
```

### **🔹 Common Record Types:**

|Record Type|Description|
|---|---|
|A|Returns IPv4 addresses of a domain.|
|AAAA|Returns IPv6 addresses.|
|CNAME|Finds the canonical name (alias) for a domain.|
|MX|Finds mail servers handling email for the domain.|
|TXT|Displays TXT records, often used for verification.|
|SOA|Shows the Start of Authority record.|

---

## **📌 3.3 Examples of `nslookup` Usage**

### **🔸 Finding the IPv4 Address (`A` Record)**

```bash
nslookup -type=A tryhackme.com 1.1.1.1
```

**Output:**

```
Server:		1.1.1.1
Address:	1.1.1.1#53

Non-authoritative answer:
Name:	tryhackme.com
Address: 172.67.69.208
Name:	tryhackme.com
Address: 104.26.11.229
Name:	tryhackme.com
Address: 104.26.10.229
```

✔️ _Identifies the IPv4 addresses associated with the domain._

---

### **🔸 Finding Mail Servers (`MX` Record)**

```bash
nslookup -type=MX tryhackme.com
```

**Output:**

```
Non-authoritative answer:
tryhackme.com	mail exchanger = 1 aspmx.l.google.com.
tryhackme.com	mail exchanger = 5 alt1.aspmx.l.google.com.
tryhackme.com	mail exchanger = 5 alt2.aspmx.l.google.com.
tryhackme.com	mail exchanger = 10 alt3.aspmx.l.google.com.
tryhackme.com	mail exchanger = 10 alt4.aspmx.l.google.com.
```

✔️ _Identifies mail servers that handle emails for the domain._

---

### **🔸 Finding TXT Records**

```bash
nslookup -type=TXT tryhackme.com
```

✔️ _This can reveal SPF, DKIM, and security policies._

---

## **📌 3.4 Using `dig` for Advanced Queries**

`dig` (Domain Information Groper) is another powerful tool for DNS lookups, providing more detailed output.

### **🔹 Basic Syntax:**

```bash
dig DOMAIN_NAME
```

OR

```bash
dig @DNS_SERVER DOMAIN_NAME RECORD_TYPE
```

---

### **🔸 Finding MX Records using `dig`**

```bash
dig tryhackme.com MX
```

**Output:**

```
; <<>> DiG 9.16.19 <<>> tryhackme.com MX
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 12345
;; flags: qr rd ra; QUERY: 1, ANSWER: 5, AUTHORITY: 0, ADDITIONAL: 5

;; ANSWER SECTION:
tryhackme.com.		300	IN	MX	1 aspmx.l.google.com.
tryhackme.com.		300	IN	MX	5 alt1.aspmx.l.google.com.
tryhackme.com.		300	IN	MX	5 alt2.aspmx.l.google.com.
tryhackme.com.		300	IN	MX	10 alt3.aspmx.l.google.com.
tryhackme.com.		300	IN	MX	10 alt4.aspmx.l.google.com.
```

✔️ _Shows detailed information, including TTL values._

---

## **📌 3.5 When to Use `nslookup` vs `dig`**

|Feature|`nslookup`|`dig`|
|---|---|---|
|Simplicity|✅ Simple|❌ More detailed|
|Detailed Output|❌ Limited|✅ Extensive|
|Query Customization|❌ Basic options|✅ More control|
|Default in Windows|✅ Yes|❌ No (Requires installation)|

---

## **📌 3.6 Why is DNS Enumeration Important in Pentesting?**

🔹 Identifies **target IP addresses** for further enumeration.  
🔹 Finds **mail servers** that may have misconfigurations.  
🔹 Extracts **TXT records** that could contain sensitive info.  
🔹 Helps with **subdomain discovery** via CNAME lookups.

---

🚀 **Next Steps:**  
🔎 **Learn about Zone Transfers and DNS Recon Tools!**

---
# **4. Subdomain Enumeration**

---

## **📌 4.1 What is Subdomain Enumeration?**

Subdomain enumeration is the process of discovering **subdomains** under a **target domain** (e.g., `sub.example.com`). Identifying subdomains can help uncover **hidden services, outdated applications, and potential attack surfaces**.

### **🔹 Why is Subdomain Enumeration Important?**

- **Attack Surface Expansion:** More subdomains mean more possible entry points.
- **Identifying Forgotten Systems:** Unmaintained subdomains may be vulnerable.
- **Finding Staging/Dev Environments:** Internal testing sites often contain useful information.
- **Uncovering APIs and Admin Panels:** Many organizations expose APIs on subdomains.

---

## **📌 4.2 Methods of Subdomain Enumeration**

There are multiple ways to find subdomains, including:

1. **Search Engine Reconnaissance**
2. **Publicly Available DNS Records**
3. **Brute-Force Enumeration**
4. **Certificate Transparency Logs**
5. **Online Recon Services**

---

## **📌 4.3 Passive Subdomain Enumeration**

### **🔹 Using Search Engines (Google Dorking)**

Search engines **index subdomains** that are publicly available. You can use Google Dorks to find them:

#### **Google Dorks for Subdomain Enumeration**

```bash
site:tryhackme.com -www
```

- `site:tryhackme.com` → Shows indexed pages from tryhackme.com.
- `-www` → Excludes `www.tryhackme.com` to focus on subdomains.

---

### **🔹 Using Online Tools**

There are free online services that aggregate DNS information:

#### **🔸 DNSDumpster**

- Website: [https://dnsdumpster.com](https://dnsdumpster.com/)
- Provides:
    - **Subdomains**
    - **IP addresses**
    - **MX records**
    - **TXT records**
    - **Graphical representation of DNS infrastructure**
- Example: Searching `tryhackme.com` might reveal:
    
    ```
    blog.tryhackme.com
    api.tryhackme.com
    mail.tryhackme.com
    ```
    

#### **🔸 Other Online Recon Services**

|Tool|Features|
|---|---|
|[crt.sh](https://crt.sh/)|Searches **SSL certificate transparency logs** for subdomains.|
|[SecurityTrails](https://securitytrails.com/)|Provides **historical DNS records**.|
|[Shodan](https://www.shodan.io/)|Searches for **exposed devices and services** on subdomains.|

---

## **📌 4.4 Active Subdomain Enumeration**

If passive methods do not return enough results, we can perform **active subdomain brute-forcing**.

### **🔹 Using `subfinder`**

`subfinder` is a tool that **automates passive subdomain enumeration** by querying multiple sources.

```bash
subfinder -d tryhackme.com
```

✔️ _Quickly gathers subdomains from passive sources._

---

### **🔹 Using `amass`**

`amass` is a more advanced tool that **combines passive and active enumeration**.

```bash
amass enum -d tryhackme.com
```

✔️ _Finds subdomains via OSINT and active probing._

---

### **🔹 Using `dnsenum`**

A simple brute-force tool to discover subdomains.

```bash
dnsenum tryhackme.com
```

---

### **🔹 Using `wfuzz` for DNS Bruteforce**

`wfuzz` can perform DNS brute-forcing using a wordlist.

```bash
wfuzz -w /usr/share/seclists/Discovery/DNS/subdomains-top1million-5000.txt -H "Host: FUZZ.tryhackme.com" --hc 400,403,404 http://tryhackme.com
```

✔️ _Attempts to resolve common subdomains._

---

### **🔹 Using `gobuster dns`**

`gobuster` is another popular tool for **brute-forcing DNS subdomains**.

```bash
gobuster dns -d tryhackme.com -w /usr/share/seclists/Discovery/DNS/subdomains-top1million-5000.txt
```

✔️ _Finds valid subdomains by brute-forcing._

---

## **📌 4.5 Combining Methods**

A combination of passive and active methods is the best approach:

6. **Start with Passive Recon:** Use `crt.sh`, `DNSDumpster`, and `subfinder`.
7. **Use Active Enumeration:** Try `amass` and `gobuster dns`.
8. **Validate Findings:** Ping or use `nslookup` to verify results.

---

🚀 **Next Steps:**  
🔎 **Learn how to analyze subdomains for vulnerabilities!**

---
# **5. Shodan Reconnaissance**

---

## **📌 5.1 What is Shodan?**

[Shodan.io](https://www.shodan.io/) is a **search engine for internet-connected devices**. Unlike Google, which indexes web pages, **Shodan indexes devices and services exposed to the internet**.

### **🔹 Why Use Shodan?**

- **Offensive Security (Red Teaming):**
    
    - Identify **publicly accessible devices** (servers, routers, cameras, etc.).
    - Detect **vulnerable services** (outdated software, misconfigurations).
    - Discover **open ports and running services**.
- **Defensive Security (Blue Teaming):**
    
    - Monitor **your organization's exposed assets**.
    - Detect **unintended service leaks**.
    - Find **Shadow IT devices** (unauthorized or forgotten systems).

---

## **📌 5.2 How Does Shodan Work?**

Shodan continuously **scans the entire internet**, attempting to connect to **every public IP address**. It records:

- **Open ports**
- **Service banners**
- **Server versions**
- **SSL certificates**
- **Geolocation data**

---

## **📌 5.3 Searching on Shodan**

### **🔹 Basic Search**

Shodan allows users to search by:

- **Domain Name:**
    
    ```bash
    tryhackme.com
    ```
    
- **IP Address:**
    
    ```bash
    104.26.10.229
    ```
    
- **Organization (ISP):**
    
    ```bash
    org:"Cloudflare, Inc."
    ```
    
- **Operating System:**
    
    ```bash
    os:"Windows Server 2019"
    ```
    
- **Port Number:**
    
    ```bash
    port:22
    ```
    
- **Service Name:**
    
    ```bash
    product:"Apache"
    ```
    
- **Country-Specific Devices:**
    
    ```bash
    country:"ES"
    ```
    
    _(Finds devices in Spain.)_

---

### **🔹 Advanced Search Operators**

Shodan offers powerful **Boolean search operators**:

|Operator|Description|Example|
|---|---|---|
|`hostname:`|Searches for subdomains|`hostname:mail.example.com`|
|`port:`|Filters results by port|`port:443` (Finds HTTPS servers)|
|`city:`|Filters results by city|`city:Madrid`|
|`before:` / `after:`|Finds results by date|`before:2023-01-01`|
|`title:`|Searches page titles|`title:"Admin Panel"`|
|`http.html:`|Searches website content|`http.html:"Login"`|
|`vuln:`|Finds devices with known CVEs|`vuln:CVE-2023-0669`|

---

## **📌 5.4 Using Shodan for Reconnaissance**

### **🔹 Finding Information on a Website**

You can retrieve useful details by searching for the **main domain or its IP address**.

#### **Example: Searching for TryHackMe**

1. **Go to** [Shodan.io](https://www.shodan.io/)
2. **Search for:**
    
    ```
    tryhackme.com
    ```
    
3. **Inspect the results:**
    - Public **IP addresses**.
    - **Hosting provider** (Cloudflare, AWS, etc.).
    - **Geolocation** (country/city of hosting).
    - **Open ports & services** (e.g., HTTP, SSH, FTP).

---

### **🔹 Checking for Open Ports**

To check what services are exposed:

```bash
port:22 org:"Amazon.com"
```

✔️ _Finds all SSH servers hosted by Amazon AWS._

---

### **🔹 Finding Vulnerable Devices**

Shodan allows searching for devices affected by known vulnerabilities (CVE).

#### **Example: Finding Apache Servers with CVE-2021-41773**

```bash
product:"Apache" vuln:CVE-2021-41773
```

✔️ _Finds web servers vulnerable to the Apache Path Traversal exploit._

---

## **📌 5.5 Shodan API & Command Line**

### **🔹 Shodan CLI (Command Line)**

Shodan provides a CLI tool for **automated reconnaissance**.

```bash
pip install shodan
```

#### **🔸 Example Commands**

```bash
shodan search "port:3389 country:ES"
```

✔️ _Finds all RDP (port 3389) servers in Spain._

```bash
shodan host 104.26.10.229
```

✔️ _Gets details about a specific IP._

---

## **📌 5.6 Summary**

- **Shodan scans the internet and stores device information.**
- **It helps attackers find vulnerabilities and defenders monitor exposed assets.**
- **Search filters allow precise recon (e.g., open ports, CVEs, services).**
- **Shodan CLI can automate reconnaissance tasks.**

---

🚀 **Next Steps:**  
🛡️ **Use Shodan to investigate your target & identify potential vulnerabilities!**

---
# **6. Summary of Passive Reconnaissance**

---

## **📌 6.1 What Did We Cover?**

In this module, we explored **passive reconnaissance techniques** using:

- **Command-line tools**: `whois`, `nslookup`, and `dig`
- **Online tools**: [DNSDumpster](https://dnsdumpster.com/) and [Shodan.io](https://www.shodan.io/)

These tools help **gather intelligence about a target without directly engaging with it**, which is crucial for stealthy reconnaissance.

---

## **📌 6.2 Command-Line Reconnaissance Commands**

The table below summarizes the **essential commands** used for gathering information passively.

|**Purpose**|**Command**|
|---|---|
|Lookup WHOIS record|`whois tryhackme.com`|
|Lookup DNS A records|`nslookup -type=A tryhackme.com`|
|Lookup DNS MX records at a specific DNS server|`nslookup -type=MX tryhackme.com 1.1.1.1`|
|Lookup DNS TXT records|`nslookup -type=TXT tryhackme.com`|
|Lookup DNS A records using `dig`|`dig tryhackme.com A`|
|Lookup DNS MX records at a specific DNS server using `dig`|`dig @1.1.1.1 tryhackme.com MX`|
|Lookup DNS TXT records using `dig`|`dig tryhackme.com TXT`|

---

## **📌 6.3 Online Reconnaissance Tools**

### **🔹 DNSDumpster**

- Identifies **subdomains**, **name servers**, **mail servers**, and **TXT records**.
- Provides **a graphical map of DNS infrastructure**.
- Useful for identifying **shadow IT systems**.

### **🔹 Shodan.io**

- A search engine for **internet-connected devices**.
- Helps find **exposed services, vulnerable devices, and misconfigured systems**.
- Can be used with **filters** (e.g., `port:22`, `org:"Amazon"`).
- Shodan CLI allows **automated reconnaissance**.

---

## **📌 6.4 Why is Passive Reconnaissance Important?**

- **Stealthy**: No direct interaction with the target (avoids detection).
- **Information Gathering**: Discover attack vectors before active scanning.
- **Security Monitoring**: Organizations can identify **exposed assets**.

---

## **📌 6.5 Next Steps**

🔹 **Practice using these tools** on different domains.  
🔹 **Combine multiple sources** (WHOIS, DNSDumpster, Shodan) for a full picture.  
🔹 **Move to Active Reconnaissance** for deeper analysis.

---

🚀 **Passive recon is the first step to mastering reconnaissance!** 🕵️‍♂️