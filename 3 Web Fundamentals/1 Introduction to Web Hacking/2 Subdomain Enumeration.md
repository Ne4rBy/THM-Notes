# 🏛 **1. Subdomain Enumeration**

**Subdomain enumeration** is the process of **discovering valid subdomains** for a domain. This technique helps **expand the attack surface** and **uncover additional points of entry**.

---

## **📌 1.1 Why Perform Subdomain Enumeration?**

✔ **Identify Hidden Services** → Some subdomains may host **admin panels, APIs, or staging environments**.  
✔ **Find Unsecured Subdomains** → Older or **forgotten subdomains** might lack security updates.  
✔ **Expand the Attack Surface** → More subdomains mean **more potential vulnerabilities**.

🚨 **Key Takeaway:** **Subdomains can expose hidden infrastructure that attackers can exploit**.

---

## **🔍 1.2 Subdomain Enumeration Methods**

There are **three primary methods** for subdomain discovery:

|**Method**|**Description**|**Use Case**|
|---|---|---|
|**Brute Force**|Uses **wordlists** to guess subdomains.|Best for **finding unknown subdomains**.|
|**OSINT (Open-Source Intelligence)**|Collects subdomains from **public sources**.|Finds **historical and indexed subdomains**.|
|**Virtual Host Discovery**|Identifies subdomains by interacting with **web servers**.|Useful for **cloud environments and shared hosting**.|

🚨 **Key Takeaway:** **Combining all three methods provides the most comprehensive results**.

---

# 📌 **Summary**

✅ **Subdomain enumeration helps identify hidden services & attack vectors**.  
✅ **Three main methods: Brute Force, OSINT, and Virtual Host Enumeration**.  
✅ **Uncovering forgotten or misconfigured subdomains can lead to major security risks**.

🚀 **Next Steps**: Explore **brute-force techniques for subdomain enumeration**!

---
# 🏛 **2. Discovering Subdomains via SSL/TLS Certificates**

**SSL/TLS certificates** provide **encrypted communication** for websites, but they also **reveal valuable information** in **Certificate Transparency (CT) logs**. These **public logs** contain records of every SSL/TLS certificate **issued for a domain**, making them a **powerful resource for subdomain enumeration**.

---

## **📌 2.1 Why Use SSL/TLS Certificate Transparency for Subdomain Discovery?**

✔ **Find Hidden Subdomains** → SSL/TLS certificates list **all covered subdomains**.  
✔ **Access Historical Data** → Even **expired or revoked certificates** may reveal **past infrastructure**.  
✔ **Detect New & Unannounced Services** → Companies often **register certificates before launching new services**.

🚨 **Key Takeaway:** **SSL/TLS transparency logs expose subdomains even if they are not indexed or publicly linked**.

---

## **🔍 2.2 Searching for Subdomains in Certificate Logs**

✔ **Use Online Certificate Transparency Search Engines:**

|**Service**|**URL**|**Features**|
|---|---|---|
|**crt.sh**|[crt.sh](https://crt.sh/)|Fast & detailed certificate transparency search.|
|**Entrust CT Search**|[ui.ctsearch.entrust.com](https://ui.ctsearch.entrust.com/ui/ctsearchui)|User-friendly interface for searching certificate logs.|
|**Google CT Logs**|[transparencyreport.google.com](https://transparencyreport.google.com/https/certificates)|Google's certificate transparency database.|

✔ **Example Search Query on `crt.sh`:**

```
example.com
```

✔ **Example Output:**

```
www.example.com
mail.example.com
dev.example.com
beta.example.com
api.example.com
```

🚨 **Key Takeaway:** **Certificates may reveal internal subdomains like `dev.` or `staging.` that aren't meant to be public**.

---

## **🛠 2.3 Automating SSL-Based Subdomain Enumeration**

✔ **Use `certspotter` to retrieve subdomains from CT logs:**

```bash
certspotter -domain example.com
```

✔ **Use `crt.sh` via command-line with `curl` & `jq`:**

```bash
curl -s "https://crt.sh/?q=%.example.com&output=json" | jq -r '.[].name_value' | sort -u
```

✔ **Integrate SSL Discovery with Other Enumeration Tools:**

```bash
subfinder -d example.com -sources crtsh
```

🚀 **Next Steps**: Combine **certificate transparency findings** with **brute-force & OSINT enumeration** for **a complete subdomain list**!

---
# 🏛 **3. Discovering Subdomains via Search Engines**

Search engines **index billions of pages**, making them a **powerful resource** for uncovering **hidden subdomains**. Using **advanced search operators**, we can **narrow results** to extract **subdomain information** efficiently.

---

## **📌 3.1 Why Use Search Engines for Subdomain Discovery?**

✔ **Find Indexed Subdomains** → Search engines may have **crawled & indexed** subdomains **not publicly linked**.  
✔ **Access Cached & Deleted Pages** → Google and Bing store **historical records** of web pages.  
✔ **Discover Internal or Forgotten Infrastructure** → Some **test or development subdomains** get **accidentally indexed**.

🚨 **Key Takeaway:** **If a subdomain appears in search results, it is publicly accessible**.

---

## **🔍 3.2 Using Google Dorking for Subdomain Enumeration**

✔ **Basic Search Query for Subdomains:**

```bash
site:*.example.com -site:www.example.com
```

✔ **Explanation:**

- `site:*.example.com` → Finds **all indexed subdomains** for `example.com`.
- `-site:www.example.com` → **Excludes** `www.example.com` from results.

✔ **Example Output:**

```
support.example.com
dev.example.com
api.example.com
mail.example.com
```

---

## **🕵️ 3.3 More Google Dorks for Subdomain Discovery**

|**Google Dork**|**Purpose**|
|---|---|
|`site:*.example.com`|Finds **all indexed subdomains**.|
|`inurl:example.com`|Returns URLs containing `example.com`.|
|`site:example.com inurl:admin`|Searches for **admin portals**.|
|`site:example.com filetype:txt`|Finds **text-based files** (logs, configs).|

🚨 **Key Takeaway:** **Google Dorking helps uncover public but forgotten subdomains**.

---

## **🛠 3.4 Automating Search Engine Enumeration**

✔ **Use `theHarvester` to Automate Google/Bing Queries:**

```bash
theHarvester -d example.com -b google
```

✔ **Use `subfinder` for Automated Google OSINT:**

```bash
subfinder -d example.com -sources google
```

✔ **Extract Cached Pages from Google:**

```bash
curl -s "https://webcache.googleusercontent.com/search?q=cache:example.com"
```

🚀 **Next Steps**: Combine **search engine findings** with **certificate transparency & brute-force enumeration** for **a full subdomain list**!

---
# 🏛 **4. Brute-Force Subdomain Enumeration via DNS**

**Brute-force DNS enumeration** involves **systematically testing possible subdomains** from a **predefined wordlist** to identify **active subdomains**. This method is **effective for finding hidden subdomains** that are not indexed by search engines or recorded in public databases.

---

## **📌 4.1 Why Use Brute-Force DNS Enumeration?**

✔ **Find Non-Public Subdomains** → Discovers **internal, staging, and development subdomains**.  
✔ **Detect Misconfigured DNS Entries** → Some subdomains may **reveal internal infrastructure**.  
✔ **Works Even if No Public Records Exist** → Unlike OSINT methods, **brute-force does not rely on external sources**.

🚨 **Key Takeaway:** **If a subdomain exists, brute-force enumeration can find it—even if it’s not publicly indexed.**

---

## **🔍 4.2 Performing Brute-Force Subdomain Enumeration**

✔ **Using `dnsrecon` to Find Subdomains**

```bash
dnsrecon -d example.com -D /usr/share/wordlists/SecLists/Discovery/DNS/subdomains-top1million-5000.txt -t brt
```

✔ **Explanation:**

- `-d example.com` → Target domain.
- `-D subdomains-top1million-5000.txt` → **Wordlist** of common subdomains.
- `-t brt` → Specifies **brute-force mode**.

✔ **Example Output:**

```
[*] Found subdomain: dev.example.com
[*] Found subdomain: test.example.com
[*] Found subdomain: api.example.com
[*] Found subdomain: mail.example.com
```

🚨 **Key Takeaway:** **Brute-force can reveal hidden subdomains that OSINT methods may miss.**

---

## **🛠 4.3 Alternative Tools for Brute-Force Subdomain Enumeration**

|**Tool**|**Command Example**|**Use Case**|
|---|---|---|
|**`subfinder`**|`subfinder -d example.com -sources brute`|Fast, automated subdomain enumeration.|
|**`amass`**|`amass enum -brute -d example.com`|Large-scale, recursive brute-force.|
|**`massdns`**|`massdns -r resolvers.txt -w output.txt -t A subdomains.txt`|Mass resolution of subdomains.|

🚨 **Key Takeaway:** **Using multiple tools increases the likelihood of discovering hidden subdomains.**

---

## **🛠 4.4 Optimizing Brute-Force Subdomain Discovery**

✔ **Use Larger Wordlists for More Comprehensive Scans**

```bash
dnsrecon -d example.com -D /usr/share/wordlists/SecLists/Discovery/DNS/subdomains-top1million-110000.txt -t brt
```

✔ **Check for Wildcard DNS Responses to Avoid False Positives**

```bash
nslookup random-subdomain.example.com
```

✔ **Combine with Passive Enumeration for Maximum Coverage**

```bash
subfinder -d example.com | dnsrecon -d example.com -t brt
```

🚀 **Next Steps**: **Combine brute-force with OSINT & SSL certificate transparency for a full subdomain list!**

---
