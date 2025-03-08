# 📚 **1. Introduction to Gobuster**

**Gobuster** is an **offensive security tool** used for **enumeration and brute-forcing** web directories, subdomains, virtual hosts, and cloud storage services.

✔ **Used in reconnaissance and scanning phases of ethical hacking.**  
✔ **Fast, efficient, and highly customizable with wordlists and threading options.**

---

## 🏛 **1️⃣ What is Gobuster?**

**Gobuster** is an open-source tool written in **Go**, designed to **brute-force directories, DNS subdomains, and virtual hosts**.

📌 **Enumeration vs. Brute Force**

- **Enumeration** → Listing all possible resources (directories, files, subdomains).
- **Brute Force** → Trying every possibility from a **wordlist** until a match is found.

---

## 🔹 **2️⃣ Gobuster Commands & Options**

**Basic syntax:**

```bash
gobuster [command] [options]
```

📌 **Available Commands**

|Command|Description|
|---|---|
|`dir`|Directory & file enumeration.|
|`dns`|Subdomain enumeration via DNS.|
|`vhost`|Virtual host enumeration.|
|`fuzz`|Fuzzing mode (replaces `FUZZ` in requests).|
|`gcs`|Google Cloud Storage bucket enumeration.|
|`s3`|AWS S3 bucket enumeration.|

---

## 🔹 **3️⃣ Common Flags & Options**

|Flag|Description|
|---|---|
|`-t` / `--threads`|Number of concurrent threads (default: `10`).|
|`-w` / `--wordlist`|Wordlist file to use for brute-force attacks.|
|`--delay`|Adds delay between requests (useful for evading rate limits).|
|`--debug`|Enables debug output to troubleshoot errors.|
|`-o` / `--output`|Saves results to a file.|

---

## 🔹 **4️⃣ Example: Web Directory Enumeration**

```bash
gobuster dir -u "http://www.example.thm/" -w /usr/share/wordlists/dirb/small.txt -t 64
```

✔ **`dir`** → Uses **directory enumeration mode**.  
✔ **`-u "http://www.example.thm/"`** → Specifies the **target URL**.  
✔ **`-w /usr/share/wordlists/dirb/small.txt`** → Uses the **wordlist for brute-forcing directories**.  
✔ **`-t 64`** → Uses **64 concurrent threads** to speed up scanning.

📌 **How It Works**  
Gobuster **appends each word from the wordlist** to the target URL and **sends a GET request**.  
For example, with `small.txt` containing `images`, Gobuster will try:

```plaintext
http://www.example.thm/images/
```

✔ If the response **is valid**, Gobuster **displays the discovered directory**.

---

## 🔹 **5️⃣ Summary**

✔ **Gobuster is a powerful brute-force enumeration tool for web directories, subdomains, and vhosts.**  
✔ **It automates the process of discovering hidden resources on a target system.**  
✔ **Highly customizable with wordlists, threading options, and output saving.**

---
# 📚 **2. Gobuster Directory Enumeration (dir Mode)**

**Gobuster's `dir` mode** is used for **discovering hidden directories and files** on a web server by brute-forcing known directory structures.

✔ **Useful for penetration testing and identifying exposed resources.**  
✔ **Identifies directories & files by sending HTTP requests based on wordlists.**  
✔ **Returns HTTP status codes to determine accessible paths.**

---

## 🏛 **1️⃣ Understanding Web Directory Enumeration**

✔ Many **web applications** follow common directory structures (e.g., WordPress).  
✔ Attackers can **brute-force directories & files** using **wordlists**.

📌 **Example: WordPress Directory Structure**

```plaintext
html/
└── wordpress/
    ├── wp-admin/
    ├── wp-content/
    └── wp-includes/
```

✔ Gobuster helps **identify these paths by making repeated requests**.  
✔ If a request **returns a valid status code (`200 OK`)**, the directory **exists**.

---

## 🔹 **2️⃣ Important Flags in Gobuster dir Mode**

| Short Flag | Long Flag                  | Description                                                      |
| ---------- | -------------------------- | ---------------------------------------------------------------- |
| `-c`       | `--cookies`                | Passes session cookies for authenticated scanning.               |
| `-x`       | `--extensions`             | Specifies file extensions to check (e.g., `.php`, `.js`).        |
| `-H`       | `--headers`                | Adds custom HTTP headers to the request.                         |
| `-k`       | `--no-tls-validation`      | Skips SSL/TLS certificate verification (for self-signed certs).  |
| `-n`       | `--no-status`              | Hides HTTP status codes in the output.                           |
| `-P`       | `--password`               | Provides a password for authentication.                          |
| `-U`       | `--username`               | Provides a username for authentication.                          |
| `-s`       | `--status-codes`           | Displays only the specified HTTP status codes (e.g., `200,403`). |
| `-b`       | `--status-codes-blacklist` | Excludes certain HTTP status codes from output.                  |
| `-r`       | `--followredirect`         | Follows HTTP redirects (301/302).                                |

---

## 🔹 **3️⃣ Using Gobuster dir Mode**

**Basic Syntax:**

```bash
gobuster dir -u "http://www.example.thm" -w /path/to/wordlist
```

📌 **Example 1: Enumerating Directories**

```bash
gobuster dir -u "http://www.example.thm" -w /usr/share/wordlists/dirbuster/directory-list-2.3-medium.txt -r
```

✔ Uses the **`directory-list-2.3-medium.txt`** wordlist.  
✔ **Follows HTTP redirects** (`-r`).

📌 **Example 2: Enumerating Directories & Files with Specific Extensions**

```bash
gobuster dir -u "http://www.example.thm" -w /usr/share/wordlists/dirbuster/directory-list-2.3-medium.txt -x .php,.js
```

✔ Searches for **directories** and **files** ending in **`.php` and `.js`**.

📌 **Example 3: Enumerating Authenticated Areas**

```bash
gobuster dir -u "http://www.example.thm" -w /usr/share/wordlists/dirbuster/directory-list-2.3-medium.txt -U admin -P password123
```

✔ Uses **username `admin` and password `password123`** for authentication.

---

## 🔹 **4️⃣ Key Takeaways**

✔ **Gobuster's `dir` mode helps discover hidden directories & files**.  
✔ **Uses brute-force attacks with wordlists to find valid paths**.  
✔ **HTTP status codes indicate whether a path exists or is restricted**.  
✔ **Supports custom headers, authentication, and SSL bypassing**.

---
# 📚 **3. Gobuster Subdomain Enumeration (dns Mode)**

**Gobuster's `dns` mode** is used to **brute-force subdomains** by querying a target domain with potential subdomain names.

✔ **Helps discover hidden subdomains during penetration testing.**  
✔ **Identifies additional attack surfaces that may contain vulnerabilities.**  
✔ **Uses wordlists to systematically check for valid subdomains.**

---

## 🏛 **1️⃣ Why Enumerate Subdomains?**

✔ **Different subdomains may have different security configurations.**  
✔ **Hidden subdomains can contain sensitive data or outdated software.**  
✔ **Attackers can find unpatched vulnerabilities on secondary domains.**

📌 **Example: TryHackMe's Domains**

```plaintext
tryhackme.thm          # Main website
mobile.tryhackme.thm   # Mobile site (potentially different security)
admin.tryhackme.thm    # Admin panel (high-value target)
api.tryhackme.thm      # API endpoint (might expose data)
```

✔ If **admin.tryhackme.thm** has **weaker security**, it becomes an entry point for attackers.

---

## 🔹 **2️⃣ Important Flags in Gobuster dns Mode**

|Short Flag|Long Flag|Description|
|---|---|---|
|`-c`|`--show-cname`|Shows **CNAME records** (cannot be used with `-i`).|
|`-i`|`--show-ips`|Displays **IP addresses** for discovered subdomains.|
|`-r`|`--resolver`|Uses a **custom DNS server** for lookups.|
|`-d`|`--domain`|Specifies the **target domain**.|

---

## 🔹 **3️⃣ Using Gobuster dns Mode**

**Basic Syntax:**

```bash
gobuster dns -d example.thm -w /path/to/wordlist
```

📌 **Example: Subdomain Enumeration**

```bash
gobuster dns -d example.thm -w /usr/share/wordlists/SecLists/Discovery/DNS/subdomains-top1million-5000.txt
```

✔ **`dns`** → Uses **DNS enumeration mode**.  
✔ **`-d example.thm`** → Targets **example.thm**.  
✔ **`-w subdomains-top1million-5000.txt`** → Uses a **list of top subdomains**.

📌 **Example Output:**

```plaintext
Found: www.example.thm
Found: shop.example.thm
Found: academy.example.thm
Found: primary.example.thm
```

✔ These subdomains **exist and resolve to an IP**.  
✔ Some subdomains may have **administrative or testing purposes**.

📌 **Example: Subdomain Enumeration with IP Resolution**

```bash
gobuster dns -d example.thm -w /usr/share/wordlists/SecLists/Discovery/DNS/subdomains-top1million-5000.txt -i
```

✔ **`-i`** flag displays **IP addresses** of discovered subdomains.

📌 **Example: Using a Custom DNS Resolver**

```bash
gobuster dns -d example.thm -w /usr/share/wordlists/SecLists/Discovery/DNS/subdomains-top1million-5000.txt -r 8.8.8.8
```

✔ Uses **Google's public DNS (`8.8.8.8`)** for more reliable results.

---

## 🔹 **4️⃣ Key Takeaways**

✔ **Subdomain enumeration is essential for finding hidden attack surfaces.**  
✔ **Gobuster dns mode automates subdomain discovery using wordlists.**  
✔ **Different subdomains may have weaker security or expose sensitive data.**  
✔ **Use `-i` to display resolved IPs and `-r` to specify custom DNS resolvers.**

---
# 📚 **4. Gobuster Virtual Host Enumeration (vhost Mode)**

**Gobuster's `vhost` mode** is used to **brute-force virtual hosts (VHosts)** on a server by modifying the `Host` header in HTTP requests.

✔ **Virtual hosts allow multiple websites to be hosted on a single IP address.**  
✔ **Helps identify hidden websites on the same infrastructure.**  
✔ **Can reveal admin panels, development sites, or unpatched versions.**

---

## 🏛 **1️⃣ Understanding Virtual Host Enumeration**

✔ **Subdomains (DNS-based)** → Managed through **DNS records** (e.g., `api.example.com`).  
✔ **Virtual Hosts (IP-based)** → Different websites hosted on **the same IP** but accessible via different `Host` headers.

📌 **Example: Virtual Hosts vs. Subdomains**

```plaintext
www.example.thm        # Main website (DNS-based)
blog.example.thm       # Subdomain (DNS-based)
admin.example.thm      # Virtual host (IP-based)
```

✔ A single **IP address** (`10.10.102.34`) can host **multiple websites** using **Virtual Hosts**.

---

## 🔹 **2️⃣ Important Flags in Gobuster vhost Mode**

|Short Flag|Long Flag|Description|
|---|---|---|
|`-u`|`--url`|Specifies the **target URL** (IP or domain).|
|`--domain`|Appends a domain to each wordlist entry (e.g., `blog.example.thm`).||
|`--append-domain`|Ensures the **domain is appended** to each wordlist entry.||
|`-m`|`--method`|Specifies the **HTTP method** (default: `GET`).|
|`--exclude-length`|Filters results based on **response body length** (to avoid false positives).||
|`-r`|`--follow-redirect`|Follows HTTP **redirects** (301/302 responses).|

---

## 🔹 **3️⃣ Using Gobuster vhost Mode**

**Basic Syntax:**

```bash
gobuster vhost -u "http://TARGET_IP" -w /path/to/wordlist
```

📌 **Example: Enumerating Virtual Hosts**

```bash
gobuster vhost -u "http://10.10.102.34" --domain example.thm -w /usr/share/wordlists/SecLists/Discovery/DNS/subdomains-top1million-5000.txt --append-domain --exclude-length 250-320
```

✔ **`vhost`** → Uses **virtual host enumeration mode**.  
✔ **`-u "http://10.10.102.34"`** → Specifies the **target server's IP**.  
✔ **`--domain example.thm`** → Ensures all found subdomains belong to `example.thm`.  
✔ **`-w subdomains-top1million-5000.txt`** → Uses a **wordlist of common subdomains**.  
✔ **`--append-domain`** → Ensures the **correct format** (e.g., `blog.example.thm`).  
✔ **`--exclude-length 250-320`** → Filters **false positives** based on response size.

📌 **Example Output:**

```plaintext
Found: blog.example.thm Status: 200 [Size: 1493]
Found: shop.example.thm Status: 200 [Size: 2983]
Found: www.example.thm Status: 200 [Size: 84352]
Found: academy.example.thm Status: 200 [Size: 434]
```

✔ These **virtual hosts exist** and **respond with HTTP 200 OK**.  
✔ Some virtual hosts **might expose sensitive data or admin panels**.

📌 **Example: Filtering 404 Responses (False Positives)**

```bash
gobuster vhost -u "http://10.10.102.34" --domain example.thm -w /usr/share/wordlists/SecLists/Discovery/DNS/subdomains-top1million-5000.txt --append-domain --exclude-length 276,279
```

✔ Helps remove **irrelevant 404 results** from the output.

📌 **Example: Using a Custom HTTP Method**

```bash
gobuster vhost -u "http://10.10.102.34" --domain example.thm -w /usr/share/wordlists/SecLists/Discovery/DNS/subdomains-top1million-5000.txt --append-domain -m POST
```

✔ Uses **`POST` instead of `GET`**, useful for API enumeration.

---

## 🔹 **4️⃣ How Gobuster Sends Requests**

Gobuster modifies the `Host` header in **each request**, replacing it with different values from the wordlist.

**Example HTTP Request Sent by Gobuster:**

```http
GET / HTTP/1.1
Host: blog.example.thm
User-Agent: gobuster/3.6
Accept: text/html,application/xhtml+xml,application/xml;q=0.9,image/webp,*/*
Connection: keep-alive
```

✔ The `Host` header is dynamically changed for **each request**.  
✔ If a **valid response (200 OK)** is received, the virtual host **exists**.

---

## 🔹 **5️⃣ Key Takeaways**

✔ **Virtual host enumeration helps find hidden websites hosted on the same server.**  
✔ **Gobuster modifies the `Host` header to discover valid VHosts.**  
✔ **Use `--append-domain` to format hostnames correctly.**  
✔ **Filtering out false positives (`--exclude-length`) improves accuracy.**