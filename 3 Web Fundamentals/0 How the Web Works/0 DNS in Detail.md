# **1. What is DNS?**

The **Domain Name System (DNS)** is a technology that simplifies how we communicate with devices on the internet. Instead of remembering complex numerical **IP addresses**, DNS allows us to use human-readable **domain names** (e.g., `tryhackme.com`).

---

## **How DNS Works**

### **IP Addresses**
- Every device on the internet has a unique **IP address** (e.g., `104.26.10.229`).
- IP addresses consist of four sets of numbers (ranging from `0` to `255`) separated by periods.

### **Domain Names**
- Domain names (e.g., `tryhackme.com`) are easier to remember than IP addresses.
- DNS translates domain names into IP addresses, allowing devices to locate and communicate with each other.

---

## **Example: DNS in Action**
1. You type `tryhackme.com` into your browser.
2. DNS translates `tryhackme.com` into its corresponding IP address (`104.26.10.229`).
3. Your browser connects to `104.26.10.229` to load the website.

---

## **Summary**
- DNS acts as the **phonebook of the internet**, translating human-readable domain names into machine-readable IP addresses.
- It simplifies internet communication by eliminating the need to remember complex numerical addresses.

---
# **2. Domain Hierarchy**

The **Domain Name System (DNS)** uses a hierarchical structure to organize domain names. This hierarchy consists of several levels, each serving a specific purpose. Let's break it down:

---

## **1. Top-Level Domain (TLD)**

### **What is a TLD?**
- The TLD is the **rightmost part** of a domain name (e.g., `.com` in `tryhackme.com`).
- There are two main types of TLDs:
  1. **gTLD (Generic Top-Level Domain)**:
     - Historically used to indicate the purpose of a domain (e.g., `.com` for commercial, `.org` for organizations, `.edu` for education, `.gov` for government).
     - Now includes a wide variety of options like `.online`, `.club`, `.website`, and `.biz`.
  2. **ccTLD (Country Code Top-Level Domain)**:
     - Used for geographical purposes (e.g., `.ca` for Canada, `.co.uk` for the United Kingdom).

---

## **2. Second-Level Domain (SLD)**

### **What is an SLD?**
- The SLD is the part of the domain name **to the left of the TLD** (e.g., `tryhackme` in `tryhackme.com`).
- **Rules for SLDs**:
  - Limited to **63 characters** (plus the TLD).
  - Can only use:
    - Letters (`a-z`).
    - Numbers (`0-9`).
    - Hyphens (`-`), but cannot start or end with a hyphen or have consecutive hyphens.

---

## **3. Subdomain**

### **What is a Subdomain?**
- A subdomain sits **to the left of the SLD**, separated by a period (e.g., `admin` in `admin.tryhackme.com`).
- **Rules for Subdomains**:
  - Limited to **63 characters** per subdomain.
  - Can use:
    - Letters (`a-z`).
    - Numbers (`0-9`).
    - Hyphens (`-`), but cannot start or end with a hyphen or have consecutive hyphens.
  - Multiple subdomains can be used (e.g., `jupiter.servers.tryhackme.com`), but the total length must not exceed **253 characters**.

---

## **Example: Domain Hierarchy in Action**

Let’s break down the domain name `jupiter.servers.tryhackme.com`:
- **TLD**: `.com`
- **SLD**: `tryhackme`
- **Subdomains**: `jupiter.servers`

---

## **Summary**
- **TLD**: The rightmost part of a domain name, indicating purpose or geography (e.g., `.com`, `.ca`).
- **SLD**: The main part of the domain name, to the left of the TLD (e.g., `tryhackme`).
- **Subdomain**: Additional levels to the left of the SLD, used for organization or categorization (e.g., `admin.tryhackme.com`).
- **Rules**: Each part of the domain has specific character limits and restrictions to ensure consistency and functionality.

---
# **3. DNS Record Types**

DNS isn't just for resolving website domain names; it supports various **record types** that serve different purposes. Below are some of the most common DNS record types you're likely to encounter.

---

## **1. A Record**
- **Purpose**: Resolves a domain name to an **IPv4 address**.
- **Example**: `104.26.10.229` for `tryhackme.com`.

---

## **2. AAAA Record**
- **Purpose**: Resolves a domain name to an **IPv6 address**.
- **Example**: `2606:4700:20::681a:be5` for `tryhackme.com`.

---

## **3. CNAME Record**
- **Purpose**: Resolves a domain name to **another domain name** (canonical name).
- **Example**: 
  - `store.tryhackme.com` resolves to `shops.shopify.com`.
  - A subsequent DNS request is made to resolve `shops.shopify.com` to an IP address.

---

## **4. MX Record**
- **Purpose**: Resolves to the address of **email servers** handling emails for the domain.
- **Example**: 
  - An MX record for `tryhackme.com` might resolve to `alt1.aspmx.l.google.com`.
- **Priority Flag**: 
  - MX records include a priority value to determine the order in which email servers should be contacted (e.g., primary server first, backup server second).

---

## **5. TXT Record**
- **Purpose**: Stores **text-based data** for various uses.
- **Common Uses**:
  - **Email Verification**: Lists servers authorized to send emails on behalf of the domain (helps combat spam and spoofing).
  - **Domain Ownership Verification**: Used to verify domain ownership when signing up for third-party services.

---

## **Summary**
- **A Record**: Maps a domain to an IPv4 address.
- **AAAA Record**: Maps a domain to an IPv6 address.
- **CNAME Record**: Maps a domain to another domain name.
- **MX Record**: Maps a domain to its email servers.
- **TXT Record**: Stores text-based information for verification or other purposes.

---
# **4. What Happens When You Make a DNS Request?**

When you request a domain name (e.g., `www.tryhackme.com`), a series of steps are taken to resolve the domain name into an IP address. Below is a breakdown of the process:

---

## **1. Local Cache Check**
- Your computer first checks its **local cache** to see if the domain name has been recently looked up.
- If the domain is found in the cache, the IP address is returned, and the process ends.

---

## **2. Recursive DNS Server**
- If the domain is not found in the local cache, your computer sends a request to the **Recursive DNS Server**.
  - This server is usually provided by your ISP, but you can configure your own (e.g., Google DNS or Cloudflare DNS).
- The Recursive DNS Server also checks its **local cache**:
  - If the domain is found, the IP address is returned to your computer, and the process ends.
  - If not, the Recursive DNS Server begins the process of finding the correct answer.

---

## **3. Root DNS Servers**
- The Recursive DNS Server queries the **Root DNS Servers**, which act as the backbone of the DNS system.
- The Root Servers do not know the IP address of the domain but can direct the request to the appropriate **Top-Level Domain (TLD) Server**.
  - For example, if the domain is `www.tryhackme.com`, the Root Server will recognize the `.com` TLD and refer the request to the `.com` TLD Server.

---

## **4. TLD DNS Servers**
- The **TLD Server** (e.g., `.com`, `.org`, `.net`) holds records for the **authoritative DNS servers** responsible for the domain.
- The TLD Server directs the Recursive DNS Server to the **Authoritative DNS Server** for the specific domain (e.g., `tryhackme.com`).

---

## **5. Authoritative DNS Server**
- The **Authoritative DNS Server** (also called the **Nameserver**) stores the actual DNS records for the domain.
  - For example, the nameservers for `tryhackme.com` are `kip.ns.cloudflare.com` and `uma.ns.cloudflare.com`.
- The Authoritative Server responds with the requested DNS record (e.g., an A record for the IP address).

---

## **6. Response and Caching**
- The Recursive DNS Server receives the DNS record from the Authoritative Server.
- It **caches** the record locally for future requests (based on the **TTL** value).
- The IP address is then sent back to your computer, which can now connect to the desired domain.

---

## **Time to Live (TTL)**
- Every DNS record comes with a **TTL (Time To Live)** value, measured in seconds.
- TTL determines how long the DNS record should be cached locally before it needs to be looked up again.
- Caching reduces the need for repeated DNS requests, improving efficiency.

---

## **Visualization of DNS Request Flow**

1. **Client** → **Local Cache** (Check if domain is cached locally)
2. **Client** → **Recursive DNS Server** (If not found locally)
3. **Recursive DNS Server** → **Root DNS Servers** (Find the correct TLD Server)
4. **Root DNS Servers** → **TLD DNS Servers** (Find the Authoritative Server)
5. **TLD DNS Servers** → **Authoritative DNS Server** (Retrieve the DNS record)
6. **Authoritative DNS Server** → **Recursive DNS Server** (Send the DNS record)
7. **Recursive DNS Server** → **Client** (Return the IP address)

---

## **Summary**
- DNS requests involve multiple steps to resolve a domain name into an IP address.
- The process includes checking local caches, querying Recursive DNS Servers, Root DNS Servers, TLD Servers, and Authoritative DNS Servers.
- DNS records are cached to improve efficiency, with caching duration determined by the TTL value.