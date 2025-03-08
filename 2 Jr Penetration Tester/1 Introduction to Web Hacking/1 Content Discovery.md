# 🏛 **1. Content Discovery in Web Application Security**

In **web application security**, **content** refers to **any digital asset** that a website serves, such as **files, videos, images, backups, and hidden features**.

✔ **What is Content Discovery?**

- The process of finding **hidden, unlinked, or unintended content** on a website.
- This includes **staff portals, backup files, admin panels, and configuration files**.

🚨 **Key Takeaway:** **Hidden content** can expose **sensitive information** and **security vulnerabilities**.

---

## **📌 1.1 Methods of Content Discovery**

There are **three primary ways** to discover **hidden content** on a website:

|**Method**|**Description**|**Use Case**|
|---|---|---|
|**Manual Discovery**|Manually inspecting URLs, guessing directories, and reviewing the **page source & JavaScript**.|Locating **hidden links, commented-out sections, and forgotten admin panels**.|
|**Automated Discovery**|Using tools like **Dirb, Gobuster, and FFUF** to brute-force directories and files.|Identifying **hidden directories, backup files, and unprotected areas**.|
|**OSINT (Open-Source Intelligence)**|Searching for **leaked information, API endpoints, and exposed URLs** using search engines and public sources.|Finding **exposed credentials, sensitive documents, and forgotten subdomains**.|

🚨 **Key Takeaway:** **Combining manual, automated, and OSINT techniques** maximizes **content discovery effectiveness**.

---

# 📌 **Summary**

✅ **Content Discovery** helps uncover **hidden & sensitive files** in web applications.  
✅ **Manual, Automated, and OSINT** methods each serve **different purposes**.  
✅ **Hidden content can expose security risks**, including **leaked credentials, misconfigurations, and unprotected admin areas**.

🚀 **Next Steps**: Explore **manual techniques for content discovery**, starting with **URL inspection and source code analysis**!

---
# 🏛 **2. Manual Content Discovery**

Manual content discovery is the **first step** in finding **hidden or restricted areas** of a web application. Several **publicly accessible files and directories** can reveal sensitive information.

---

## **📌 2.1 Checking the `robots.txt` File**

✔ **What is `robots.txt`?**

- A **text file** that tells search engines **which pages to exclude** from indexing.
- Used to **restrict access** to **admin panels, internal directories, or sensitive files**.

✔ **Where is it located?**

- Typically found at:
    
    ```
    https://example.com/robots.txt
    ```
    

✔ **Example `robots.txt` File:**

```txt
User-agent: *
Disallow: /admin
Disallow: /private
Disallow: /backup.zip
```

✔ **Why is it useful for penetration testing?**

- **Reveals hidden URLs** that site owners **don’t want indexed**.
- Can expose **admin pages, confidential directories, and backup files**.

🚨 **Key Takeaway:** **Just because a page is disallowed in `robots.txt` doesn’t mean it is protected.** **Manually visit** disallowed pages to check for **misconfigurations**.

---

# 📌 **Summary**

✅ **`robots.txt` helps search engines exclude pages** but can also **reveal sensitive directories**.  
✅ **Restricted areas like `/admin` or `/backup` may still be accessible manually**.  
✅ **Always check `robots.txt` as an initial reconnaissance step** in web penetration testing.

🚀 **Next Steps**: Investigate **other publicly accessible files** like `sitemap.xml` and `.git directories`!

---
# 🏛 **3. Identifying Frameworks via Favicons**

A **favicon** is a **small icon** displayed in a **browser tab or address bar** for website branding. However, **leftover default favicons** from web frameworks **can reveal the underlying technology stack** of a site.

---

## **📌 3.1 Why Are Favicons Important for Pentesters?**

✔ **Framework Identification** → Some **web frameworks & CMS** (e.g., **WordPress, Laravel, Django**) ship with **default favicons**.  
✔ **Leverage OWASP Favicon Database** → Matches **MD5 hashes of favicons** to known web technologies.  
✔ **Determine Possible Exploits** → Once the framework is identified, **research public vulnerabilities** for **exploitation opportunities**.

🚨 **Key Takeaway:** A **default favicon** can expose **the framework in use**, aiding in **targeted security assessments**.

---

## **🔍 3.2 Practical Favicon Analysis**

### **1️⃣ Viewing the Favicon in Page Source**

✔ Open the **page source (`Ctrl + U`)**.  
✔ Locate the **favicon link** (usually in `<head>`):

```html
<link rel="shortcut icon" href="/images/favicon.ico">
```

---

### **2️⃣ Extracting & Hashing the Favicon**

**Download and generate an MD5 hash of the favicon**:

```bash
curl https://static-labs.tryhackme.cloud/sites/favicon/images/favicon.ico | md5sum
```

---

### **3️⃣ Checking Against the OWASP Favicon Database**

✔ Visit **[OWASP Favicon Database](https://wiki.owasp.org/index.php/OWASP_favicon_database)**.  
✔ Compare the **MD5 hash output** with **known framework favicons**.

---

## **🛠 3.3 Additional Techniques for Framework Identification**

✔ **Check HTTP Headers** → Some frameworks include **identifiable response headers**.  
✔ **Inspect JavaScript Files** → Framework-specific **JS files** may be loaded.  
✔ **Look at Directory Structure** → Some frameworks use **common folder paths (`/wp-content/`, `/vendor/`, etc.)**.

🚀 **Next Steps**: Use **framework identification** to **search for known vulnerabilities & exploits**!

---
# 🏛 **4. Discovering Hidden URLs via `sitemap.xml`**

A **`sitemap.xml`** file provides **search engines with a structured list** of **all indexed pages** on a website. Unlike `robots.txt`, which **restricts** search engine crawlers, `sitemap.xml` **explicitly lists pages** that should be indexed.

---

## **📌 4.1 Why Is `sitemap.xml` Important for Pentesters?**

✔ **Lists Hidden & Unlinked URLs** → Pages that **aren't linked on the main site** might still be listed here.  
✔ **Reveals Old & Deprecated Pages** → Outdated web pages that **still exist but are no longer linked**.  
✔ **Potentially Exposes Private or Admin Sections** → Sometimes, **sensitive areas** get indexed by mistake.

🚨 **Key Takeaway:** **If a page is listed in `sitemap.xml`, it exists**—even if it's not linked publicly.

---

## **🔍 4.2 Locating & Analyzing `sitemap.xml`**

✔ **Most websites store their sitemap at:**

```
https://example.com/sitemap.xml
```

✔ **To retrieve & view it manually:**

```bash
curl -s https://example.com/sitemap.xml
```

---

### **Example `sitemap.xml` File**

```xml
<urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">
   <url>
      <loc>https://example.com/</loc>
   </url>
   <url>
      <loc>https://example.com/admin-panel</loc>
   </url>
   <url>
      <loc>https://example.com/backup-2023.zip</loc>
   </url>
   <url>
      <loc>https://example.com/private-reports</loc>
   </url>
</urlset>
```

### **Key Findings from the Sitemap Above**

- 🔹 **`/admin-panel`** → Possible **admin login portal**.
- 🔹 **`/backup-2023.zip`** → A **backup file** that could contain **sensitive data**.
- 🔹 **`/private-reports`** → Could expose **confidential business reports**.

---

## **🛠 4.3 Next Steps in Sitemap Enumeration**

✔ **Check for Admin & Login Panels** → **Manually visit listed URLs** to identify **restricted areas**.  
✔ **Download & Inspect Exposed Backup Files** → **Look for configuration files, credentials, and source code**.  
✔ **Check for API Endpoints** → Some `sitemap.xml` files list **undocumented API endpoints**.

🚀 **Next Steps**: Cross-reference **`sitemap.xml` findings** with **`robots.txt` and automated directory brute-forcing**!

---
# 🏛 **6. Identifying & Leveraging the Framework Stack**

Once a **website's framework** is identified, **its official documentation** can provide **useful information** for **further exploration and attack surface expansion**.

---

## **📌 6.1 Why Identify the Framework Stack?**

✔ **Find Public Exploits** → Many frameworks have **known vulnerabilities** if outdated.  
✔ **Locate Admin Panels & Hidden Features** → Framework documentation may **expose default paths**.  
✔ **Understand Default Configurations** → Some frameworks **store sensitive files in predictable locations**.

🚨 **Key Takeaway:** **Understanding the framework helps in identifying weaknesses & hidden attack vectors**.

---

## **🔍 6.2 Identifying the Web Framework**

✔ **Methods to Determine the Framework:**

|**Technique**|**Description**|
|---|---|
|**Favicons (`favicon.ico`)**|Default favicons may match known **framework identifiers**.|
|**Page Source Comments**|Look for **copyright notices, load time comments, and developer notes**.|
|**Copyright Footers**|Some CMS and frameworks **auto-generate footer credits**.|
|**JavaScript & CSS Files**|Frameworks often load **specific JS or CSS files** (`/wp-includes/` for WordPress).|
|**HTTP Headers**|The **`X-Powered-By`** header may reveal **framework & language versions**.|

✔ **Example from Acme IT Support Website:**

- The **page source** includes a **comment linking to the framework site**:
    
    ```
    <!-- Page generated in 0.035s using THM-Web-Framework -->
    ```
    
- Visiting **[https://static-labs.tryhackme.cloud/sites/thm-web-framework](https://static-labs.tryhackme.cloud/sites/thm-web-framework)** provides **framework documentation**.

🚨 **Key Takeaway:** **Many frameworks have predictable admin panel URLs & misconfigurations** that can be exploited.

---

## **🕵️ 6.3 Locating Default Admin Panels & Hidden Paths**

✔ **Step 1:** Check **framework documentation** for **default admin URLs**.  
✔ **Step 2:** Manually visit **common admin paths**:

```
http://target-site.com/admin
http://target-site.com/cms
http://target-site.com/panel
```

✔ **Step 3:** Use **directory brute-forcing tools** like `Gobuster`:

```bash
gobuster dir -u http://target-site.com -w /usr/share/wordlists/dirbuster/directory-list-2.3-medium.txt
```

✔ **Example: Default Admin Path Found in Documentation:**

- **URL listed in framework documentation:**
    
    ```
    http://10.10.131.71/thm-admin
    ```
    
- Visiting this URL **reveals an admin login portal** with **potential misconfigurations**.

🚨 **Key Takeaway:** **Many sites use default admin paths**, making them **easy to enumerate**.

---

## **🛠 6.4 Next Steps in Framework Exploitation**

✔ **Check for Default Credentials** → Some frameworks ship with **default usernames & passwords**.  
✔ **Look for Public Exploits** → Search **Exploit-DB & CVE databases** for **known vulnerabilities**.  
✔ **Scan for Misconfigurations** → Some frameworks expose **debug logs, backups, or sensitive data**.

🚀 **Next Steps**: Use **brute-force enumeration & vulnerability scanning** to identify **potential entry points**!

---
# 🏛 **7. Open-Source Intelligence (OSINT) for Web Reconnaissance**

**Open-Source Intelligence (OSINT)** refers to the **collection of publicly available data** to gather **information about a target website**. OSINT techniques help in discovering **hidden pages, sensitive files, and administrative portals**.

---

## **📌 7.1 Google Hacking (Dorking)**

**Google Dorking** utilizes **advanced search operators** to filter results based on specific criteria. This technique helps in identifying **exposed directories, login portals, and sensitive documents**.

✔ **How Google Dorking Works**

- Uses **Google search filters** to **narrow down results**.
- Helps find **exposed admin panels, databases, files, and sensitive directories**.
- Useful for **uncovering indexed but forgotten content**.

🚨 **Key Takeaway:** **Misconfigured websites may expose sensitive content**, which can be **discovered using Google Dorking**.

---

## **🔍 7.2 Common Google Dorking Filters**

|**Filter**|**Example**|**Description**|
|---|---|---|
|`site:`|`site:tryhackme.com`|Returns **results only from a specific website**.|
|`inurl:`|`inurl:admin`|Returns results where **"admin" appears in the URL**.|
|`filetype:`|`filetype:pdf`|Finds files of **a specific extension** (e.g., PDF, TXT, LOG).|
|`intitle:`|`intitle:login`|Searches for **specific words in webpage titles**.|

---

## **🕵️ 7.3 Practical Google Dorking Examples**

✔ **Find Admin Pages:**

```bash
site:example.com inurl:admin
```

✔ **Locate Exposed PDF Reports:**

```bash
site:example.com filetype:pdf
```

✔ **Search for Login Portals:**

```bash
site:example.com intitle:"login"
```

✔ **Find Publicly Indexed Logs or Backups:**

```bash
site:example.com filetype:log OR filetype:bak OR filetype:sql
```

🚨 **Key Takeaway:** **Google Dorking is a powerful OSINT technique** that can uncover **sensitive and hidden information**.

---

## **🛠 7.4 Next Steps in OSINT Reconnaissance**

✔ **Use Shodan & Censys** → Discover **open ports & exposed services**.  
✔ **Check Wayback Machine** → Find **historical versions of a site** for **removed pages**.  
✔ **Use WHOIS Lookup** → Extract **domain registration details & IP history**.

🚀 **Next Steps**: Combine **Google Dorking with automation tools** like **GHDB (Google Hacking Database)** for **efficient reconnaissance**!

---
# 🏛 **8. Identifying Web Technologies with Wappalyzer**

**Wappalyzer** is a **web reconnaissance tool** that helps **identify technologies used by a website**, including **frameworks, CMS, programming languages, and third-party services**.

---

## **📌 8.1 Why Use Wappalyzer for Pentesting?**

✔ **Detects Web Technologies** → Identifies **frameworks, CMS, and libraries** used by the target website.  
✔ **Extracts Version Numbers** → Finds **software versions**, which can help **identify vulnerabilities**.  
✔ **Exposes Third-Party Integrations** → Reveals **analytics tools, payment processors, and CDN services**.

🚨 **Key Takeaway:** **Understanding a website's tech stack helps in identifying security risks and known vulnerabilities**.

---

## **🔍 8.2 How to Use Wappalyzer**

✔ **Online Method:**  
1️⃣ Visit **[Wappalyzer](https://www.wappalyzer.com/)**.  
2️⃣ Enter the **target website URL**.  
3️⃣ View the **list of detected technologies**.

✔ **Browser Extension Method:**  
1️⃣ Install **Wappalyzer Extension** for **Chrome, Firefox, or Edge**.  
2️⃣ Visit the **target website**.  
3️⃣ Click the **Wappalyzer icon** in the browser toolbar.

---

## **🕵️ 8.3 Example Output from Wappalyzer**

**Target Website: `example.com`**

|**Technology**|**Version**|**Category**|
|---|---|---|
|**Apache**|`2.4.41`|Web Server|
|**WordPress**|`5.8.1`|CMS|
|**PHP**|`7.3.12`|Backend Language|
|**jQuery**|`3.5.1`|JavaScript Library|
|**Google Analytics**|`UA-123456`|Tracking & Analytics|

✔ **Potential Security Risks Identified:**

- 🔹 **WordPress 5.8.1** → Outdated, may have known **vulnerabilities**.
- 🔹 **Apache 2.4.41** → Check for **public CVEs** related to this version.
- 🔹 **PHP 7.3.12** → No longer supported, **prone to exploits**.

🚨 **Key Takeaway:** **Wappalyzer can uncover outdated software, third-party services, and potential attack vectors**.

---

## **🛠 8.4 Next Steps in Web Technology Fingerprinting**

✔ **Cross-Check with `WhatWeb` & `BuiltWith`** → Alternative tools for **fingerprinting web technologies**.  
✔ **Look for Known Vulnerabilities** → Use **[Exploit-DB](https://www.exploit-db.com/)** or **[CVE Details](https://www.cvedetails.com/)**.  
✔ **Investigate Third-Party Integrations** → Some **analytics & tracking tools** expose **sensitive API keys**.

🚀 **Next Steps**: Use **Wappalyzer findings** to launch **targeted vulnerability scans** and **exploit outdated technologies**!

---
# 🏛 **9. Uncovering Hidden Web Content with the Wayback Machine**

The **Wayback Machine** (**[archive.org/web](https://archive.org/web/)**) is a **historical web archive** that stores snapshots of **websites dating back to the 1990s**. It is useful for **retrieving old versions of web pages**, which may reveal **forgotten content, sensitive data, or exposed directories**.

---

## **📌 9.1 Why Use the Wayback Machine for Pentesting?**

✔ **Discover Deleted or Hidden Pages** → **Previously available** pages may still be **accessible**.  
✔ **Find Old Admin Portals & APIs** → URLs **removed from the live site** may still be in use.  
✔ **Analyze Web Application Changes** → Track **updates to security features and endpoints**.  
✔ **Recover Exposed Credentials & Comments** → Old pages might contain **sensitive information** left behind.

🚨 **Key Takeaway:** **Even if a page is removed from a site, it may still be stored in the Wayback Machine**.

---

## **🔍 9.2 Using the Wayback Machine**

✔ **Step 1:** Visit **[archive.org/web](https://archive.org/web/)**.  
✔ **Step 2:** Enter the **target website URL** (e.g., `example.com`).  
✔ **Step 3:** View **historical snapshots** and select a **past version** to examine.

---

## **🕵️ 9.3 What to Look for in Archived Pages?**

✔ **Old Login Panels & Admin Pages**

```
http://example.com/admin
http://example.com/cms
http://example.com/private
```

✔ **Exposed API Endpoints**

```
http://example.com/api/v1/users
http://example.com/api/v1/admin
```

✔ **Previously Indexed Files (Backups, Logs, Databases)**

```
http://example.com/backup.zip
http://example.com/db.sql
http://example.com/config.old
```

✔ **Outdated or Deprecated Features** → May include **vulnerable plugins or scripts**.

🚨 **Key Takeaway:** **Archived snapshots help locate content that may still be accessible on the current website**.

---

## **🛠 9.4 Automating Wayback Discovery**

✔ **Use `waybackurls` to extract archived URLs:**

```bash
echo "example.com" | waybackurls
```

✔ **Use `gau` (Get All URLs) to collect endpoints:**

```bash
gau example.com
```

✔ **Compare Past & Present URLs:**

```bash
diff old_urls.txt new_urls.txt
```

🚀 **Next Steps**: Cross-check **Wayback Machine findings** with **live directory brute-forcing** to **validate accessible endpoints**!

---
# 🏛 **10. Extracting Sensitive Information from GitHub**

**GitHub** is an **online Git repository hosting service** that allows developers to **collaborate, track changes, and store code**. **Public repositories** can expose **source code, credentials, API keys, and internal documentation**—making GitHub a **valuable OSINT resource for penetration testers**.

---

## **📌 10.1 Why Use GitHub for Pentesting?**

✔ **Locate Exposed Source Code** → Public repositories may contain **code used by the target website**.  
✔ **Find Hardcoded Credentials** → Developers often **accidentally commit API keys, passwords, or database credentials**.  
✔ **Identify Configuration Files** → Misconfigured `.env` and `.gitignore` files can **expose sensitive paths**.  
✔ **Discover Internal Documentation** → README files, Wikis, and Issues may **reveal system architecture details**.

🚨 **Key Takeaway:** **Developers frequently leak sensitive information in public GitHub repositories**.

---

## **🔍 10.2 Searching GitHub for Exposed Data**

✔ **Step 1:** Visit **[GitHub Search](https://github.com/search)**.  
✔ **Step 2:** Use **advanced search queries** to find **target-related repositories**.

---

## **🕵️ 10.3 Useful GitHub Dorking Techniques**

|**Query**|**Purpose**|
|---|---|
|`org:company-name`|Search repositories owned by a company.|
|`site:github.com "company-name"`|Google dork to find company-related GitHub pages.|
|`"DB_PASSWORD"`|Find **hardcoded database credentials**.|
|`"AWS_SECRET_ACCESS_KEY"`|Search for **leaked AWS credentials**.|
|`"filename:.env"`|Find **exposed `.env` configuration files**.|
|`"filename:config.json"`|Locate **misconfigured JSON files**.|
|`"extension:sql SELECT password"`|Look for **exposed SQL dumps with password hashes**.|

✔ **Example:** Searching for `filename:.env company-name` might reveal:

```bash
DB_HOST=localhost
DB_USER=admin
DB_PASS=SuperSecret123
```

🚨 **Key Takeaway:** **Developers often forget to remove sensitive credentials from public repositories**.

---

## **🛠 10.4 Automating GitHub Reconnaissance**

✔ **Use `GitHub-Dorks` (OSINT Tool for GitHub Leaks)**

```bash
git clone https://github.com/techgaun/github-dorks.git
cd github-dorks
python3 github_dorks.py -q "company-name"
```

✔ **Use `GitLeaks` to Scan for Secrets in Git Repositories**

```bash
gitleaks --repo=https://github.com/company/repo-name
```

✔ **Monitor GitHub for Leaks Using `truffleHog`**

```bash
trufflehog --regex --entropy=True https://github.com/company/repo-name
```

🚀 **Next Steps**: If **credentials are found**, attempt **password reuse attacks** or **validate leaked API keys** for active access!

---
# 🏛 **11. Discovering Exposed AWS S3 Buckets**

**S3 Buckets** are **cloud storage services** provided by **Amazon AWS** that allow users to **store files and static website content**. **Misconfigured S3 permissions** can lead to **sensitive data exposure, unauthorized access, and even remote code execution**.

---

## **📌 11.1 Why Are S3 Buckets Important for Pentesting?**

✔ **Find Publicly Accessible Files** → Exposed buckets may contain **internal documents, source code, or backups**.  
✔ **Check for Misconfigured Permissions** → Some buckets are **writable**, allowing attackers to **upload malicious files**.  
✔ **Discover Static Website Content** → Companies sometimes **host web assets directly in S3**.  
✔ **Identify API Keys & Credentials** → Configuration files stored in S3 may reveal **database credentials & private keys**.

🚨 **Key Takeaway:** **Misconfigured S3 buckets can expose sensitive data & create security risks**.

---

## **🔍 11.2 Identifying S3 Buckets**

✔ **S3 URL Format:**

```
http(s)://{bucket-name}.s3.amazonaws.com
```

✔ **Common S3 Naming Conventions:**

```
{company}-assets.s3.amazonaws.com
{company}-public.s3.amazonaws.com
{company}-private.s3.amazonaws.com
{company}-backup.s3.amazonaws.com
```

✔ **Where to Find S3 Buckets?**

- **Website Page Source (`Ctrl + U`)** → Look for `.s3.amazonaws.com` URLs.
- **GitHub Repositories** → Search for hardcoded S3 URLs (`site:github.com "s3.amazonaws.com"`).
- **Wayback Machine** → Scan archived versions of the site for **previously exposed S3 links**.

🚨 **Key Takeaway:** **Many S3 bucket names follow predictable patterns, making them easy to enumerate**.

---

## **🕵️ 11.3 Automating S3 Bucket Discovery**

✔ **Use `AWS-CLI` to Check Bucket Permissions**

```bash
aws s3 ls s3://{bucket-name} --no-sign-request
```

✔ **Brute-Force Bucket Names with `S3Scanner`**

```bash
git clone https://github.com/sa7mon/S3Scanner.git
cd S3Scanner
python3 s3scanner.py {company-name}
```

✔ **Use `s3recon` to Find Public Buckets**

```bash
s3recon -d example.com
```

✔ **Check for Open Write Permissions**

```bash
aws s3 cp myfile.txt s3://{bucket-name}/myfile.txt --no-sign-request
```

🚨 **Key Takeaway:** If **write access is enabled**, attackers can **upload malicious files** or **deface hosted content**.

---

## **🛠 11.4 Next Steps in S3 Enumeration**

✔ **Attempt Directory Listing** → If the bucket allows listing, **dump all files**.  
✔ **Search for Configuration Files** → `.env`, `config.json`, `.backup` files may contain **secrets & credentials**.  
✔ **Check for Web Hosting Usage** → Some S3 buckets serve **entire websites** that may have **hidden admin panels**.

🚀 **Next Steps**: **Cross-check S3 bucket findings with subdomain enumeration** to identify **associated web applications & services**!

---
# 🏛 **12. Automated Content Discovery**

**Automated discovery** uses **specialized tools** to **systematically scan web servers** for **hidden files and directories**. These tools generate **thousands of requests**, checking for **unlisted but accessible content**.

---

## **📌 12.1 Why Use Automated Discovery?**

✔ **Find Hidden Pages & Directories** → Detect **admin panels, backups, and API endpoints**.  
✔ **Identify Misconfigurations** → Exposed `.git` repositories, `.env` files, and **sensitive documents**.  
✔ **Speed Up Enumeration** → Automated tools **scan large wordlists quickly**, reducing **manual effort**.

🚨 **Key Takeaway:** **Automated discovery reveals unlinked resources that could contain sensitive information**.

---

## **🔍 12.2 What Are Wordlists?**

✔ **Wordlists are text files** containing **common file & directory names**.  
✔ **Used for brute-force scanning** by **trying each word as a URL path**.  
✔ **Best Resource:** [`SecLists`](https://github.com/danielmiessler/SecLists)

```
/usr/share/wordlists/SecLists/Discovery/Web-Content/common.txt
```

✔ **Common Targeted Paths:**

```
/admin
/backup.zip
/wp-login.php
/config.php
/private
```

🚨 **Key Takeaway:** **Choosing the right wordlist improves scan efficiency & accuracy**.

---

## **🛠 12.3 Automated Discovery Tools**

### **1️⃣ FFUF (Fast Fuzzing Tool)**

✔ **Command:**

```bash
ffuf -w /usr/share/wordlists/SecLists/Discovery/Web-Content/common.txt -u http://10.10.131.71/FUZZ
```

✔ **Why Use FFUF?**

- Highly **customizable** & **fast**.
- Supports **filtering results by response codes**.

---

### **2️⃣ DIRB (Simple Directory Brute-Forcer)**

✔ **Command:**

```bash
dirb http://10.10.131.71/ /usr/share/wordlists/SecLists/Discovery/Web-Content/common.txt
```

✔ **Why Use DIRB?**

- **Recursive scanning** to find **deeply nested directories**.
- Simple and **lightweight**.

---

### **3️⃣ Gobuster (Go-Based Directory Scanner)**

✔ **Command:**

```bash
gobuster dir --url http://10.10.131.71/ -w /usr/share/wordlists/SecLists/Discovery/Web-Content/common.txt
```

✔ **Why Use Gobuster?**

- **Fast multi-threading** for large-scale scans.
- Supports **DNS & VHost enumeration**.

🚨 **Key Takeaway:** **Each tool has different strengths—combining them improves discovery results**.

---

## **🛠 12.4 Next Steps in Content Discovery**

✔ **Check HTTP Response Codes** → `200 OK`, `403 Forbidden`, `301 Redirect`.  
✔ **Look for Backup & Config Files** → `.zip`, `.tar.gz`, `.env`, `config.json`.  
✔ **Perform Recursive Scanning** → Discover **subdirectories inside found directories**.

🚀 **Next Steps**: Use **recursive scanning** & **extension-based fuzzing** to **maximize discovery coverage**!

