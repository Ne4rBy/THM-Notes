# **1. Understanding Protocol and Server Attacks**

---

## **🌍 Protocols and Their Security Risks**

The **[[6 Protocols & Servers]]** room covered various protocols:

✅ **Common Protocols:**

- **Telnet**
- **HTTP**
- **FTP**
- **SMTP**
- **POP3**
- **IMAP**

🚨 **Security Concern:** These protocols **lack encryption**, making them vulnerable to **network attacks**.

---

## **🔓 Common Attacks on Protocols & Servers**

Servers implementing these protocols are subject to various attacks, including:

|**Attack Type**|**Description**|**Impact**|
|---|---|---|
|**Sniffing (Packet Capture)**|Attackers capture unencrypted network traffic.|🚨 **Confidentiality** risk (Data disclosure).|
|**Man-in-the-Middle (MITM)**|Attackers intercept and alter communication between two parties.|🚨 **Integrity** risk (Data alteration).|
|**Password Attacks**|Attackers exploit weak or default credentials.|🚨 **Confidentiality** risk (Unauthorized access).|
|**Denial of Service (DoS)**|Overloading a service to make it unavailable.|🚨 **Availability** risk (Service downtime).|
|**Remote Code Execution (RCE)**|Running malicious code on the server remotely.|🚨 **Full System Compromise**.|

---

## **🔐 The CIA Security Triad vs. DAD Attacks**

Security revolves around **Confidentiality, Integrity, and Availability (CIA)**:

|**CIA**|**DAD (Attack Impact)**|**Examples**|
|---|---|---|
|**Confidentiality**|**Disclosure**|Packet sniffing, weak passwords.|
|**Integrity**|**Alteration**|MITM attacks, DNS spoofing.|
|**Availability**|**Destruction**|DoS attacks, ransomware.|

📌 **Goal:** Secure protocols **must prevent** Disclosure, Alteration, and Destruction.

---

## **🔎 What’s Next?**

This room will focus on:

- **How to upgrade/replace insecure protocols** to protect confidentiality & integrity.
- **How to prevent attacks** like sniffing, MITM, and password attacks.
- **Introducing Hydra** to crack weak passwords.

📌 **Key Takeaway:** The **best defense** against attacks is upgrading to **encrypted protocols** and implementing **strong authentication mechanisms**.

---
# **2. Sniffing Attacks**

---

## **📡 What is a Sniffing Attack?**

A **sniffing attack** occurs when an attacker captures **network packets** to gather information about a target.

🚨 **If a protocol communicates in cleartext**, an attacker can **intercept sensitive data**, such as:

- **Usernames & passwords**
- **Private messages**
- **Sensitive file contents**

**💡 Key Takeaway:** Any **unencrypted** communication is at risk.

---

## **🔍 Tools for Sniffing Attacks**

There are several tools available for **packet capturing**, including:

|**Tool**|**Type**|**Description**|
|---|---|---|
|**Tcpdump**|CLI|Lightweight, powerful, and widely used.|
|**Wireshark**|GUI|Feature-rich tool for analyzing packets.|
|**Tshark**|CLI|A command-line alternative to Wireshark.|

📌 **Specialized tools** exist for extracting credentials **(e.g., dsniff, Ettercap)**, but **Wireshark & Tcpdump** are powerful enough for most sniffing attacks.

---

## **📡 Sniffing a POP3 Login with Tcpdump**

**Scenario:** A user logs into their **POP3 email** account.

We can **capture their username & password** using `tcpdump`:

```bash
sudo tcpdump port 110 -A
```

**Breaking it down:**

- `sudo` → Needed for packet capture.
- `tcpdump` → Starts the capture.
- `port 110` → Filters packets on **POP3**.
- `-A` → Displays packet content in **ASCII**.

### **Captured Traffic (Tcpdump Output)**

```
09:05:15.132861 IP 10.20.30.1.58386 > 10.20.30.148.pop3: Flags [P.], seq 1:13, ack 19, length 12
USER frank
...
09:05:22.852695 IP 10.20.30.1.58386 > 10.20.30.148.pop3: Flags [P.], seq 13:28, ack 43, length 15
PASS D2xc9CgD
```

🔥 **Credentials Captured:**

- **Username:** `frank`
- **Password:** `D2xc9CgD`

---

## **📊 Sniffing with Wireshark**

Wireshark provides a **graphical interface** for easier analysis.

**Steps to Capture POP3 Traffic:** 1️⃣ Open **Wireshark**  
2️⃣ Apply **display filter**: `pop`  
3️⃣ Locate the **USER** and **PASS** packets  
4️⃣ **Extract credentials** 🎯

---

## **🛡️ Mitigation: How to Prevent Sniffing Attacks**

The **best way** to prevent sniffing is to use **encrypted protocols**.

✅ **Secure Alternatives to Insecure Protocols**

|**Insecure Protocol**|**Secure Alternative**|
|---|---|
|**HTTP** (80)|**HTTPS (443)** (TLS Encryption)|
|**Telnet** (23)|**SSH (22)** (Encrypted Remote Access)|
|**FTP** (21)|**FTPS / SFTP** (Secure File Transfers)|
|**SMTP, POP3, IMAP**|**TLS-Enabled SMTP/POP3/IMAP**|

📌 **Key Takeaway:** **Switch to encrypted protocols** to prevent attackers from capturing sensitive data.

---
# **3. Man-in-the-Middle (MITM) Attacks**

---

## **🔍 What is a MITM Attack?**

A **Man-in-the-Middle (MITM) attack** occurs when an attacker **intercepts and manipulates communication** between two parties **without their knowledge**.

📌 **Example Scenario:** 1️⃣ **Victim (A)** wants to send $20 to **Merchant (B)**.  
2️⃣ **Attacker (E)** intercepts and modifies the transaction to $200.  
3️⃣ **Merchant (B)** unknowingly processes the **altered** transaction.  
4️⃣ **Victim (A)** is unaware of the fraud until it’s too late.

---

## **🛠️ How MITM Attacks Work**

MITM attacks occur when:

- **The victim believes they are communicating with a legitimate server** but is actually connected to the attacker.
- **The attacker can modify messages** before forwarding them to the real destination.

🚨 **Common Cleartext Protocols Vulnerable to MITM:**

- **HTTP** (No encryption, attacker can alter pages)
- **FTP** (Passwords and files sent in cleartext)
- **SMTP, POP3, IMAP** (Emails can be intercepted and modified)
- **Telnet** (Remote sessions can be hijacked)

---

## **🛠️ Tools Used for MITM Attacks**

Several tools can facilitate MITM attacks:

|**Tool**|**Description**|
|---|---|
|**Ettercap**|Classic MITM attack tool for ARP poisoning and packet injection.|
|**Bettercap**|A powerful alternative to Ettercap with extra features.|
|**Wireshark**|Used to analyze captured traffic.|
|**dsniff**|Can extract passwords from network traffic.|

📌 **Attackers use these tools to manipulate or capture data.**

---

## **💡 Why is HTTP Vulnerable?**

HTTP **does not encrypt data**, making it easy for attackers to:

- Modify web pages on the fly.
- Inject malicious scripts (JavaScript keyloggers, redirects).
- Steal **login credentials, cookies, and session tokens**.

**🚨 Scary Fact:** **You cannot detect an MITM attack over HTTP.** A fake website looks identical to the original!

---

## **🛡️ Mitigation: How to Prevent MITM Attacks**

The best **defense** against MITM attacks is **encryption and authentication**.

✅ **Secure Protocols**

|**Insecure Protocol**|**Secure Alternative**|
|---|---|
|**HTTP** (80)|**HTTPS (443)** (TLS Encryption)|
|**Telnet** (23)|**SSH (22)** (Encrypted Remote Access)|
|**FTP** (21)|**FTPS / SFTP** (Secure File Transfers)|
|**SMTP, POP3, IMAP**|**TLS-Enabled SMTP/POP3/IMAP**|

✅ **Use TLS & Public Key Infrastructure (PKI)**

- **TLS ensures data integrity and encryption** using **trusted certificates**.
- **Check for HTTPS in browser** before entering sensitive information.

✅ **Other Security Measures**

- Use **VPNs** to encrypt all network traffic.
- Enable **firewalls** to prevent rogue ARP attacks.
- Always verify **SSL/TLS certificates** when visiting a website.

📌 **Key Takeaway:** **MITM attacks exploit unencrypted protocols. The best solution is to enforce encryption using TLS/SSL.**

---
# **4. Secure Communications with SSL/TLS**

---

## **🔍 Why Do We Need SSL/TLS?**

Many network protocols, such as **HTTP, FTP, SMTP, POP3, and IMAP**, transmit data **in cleartext**. This makes them **vulnerable** to attacks like:

- **Sniffing attacks** (password interception).
- **Man-in-the-Middle (MITM) attacks** (data alteration).

To **protect confidentiality and integrity**, **SSL (Secure Sockets Layer)** and **TLS (Transport Layer Security)** were introduced.

---

## **📜 Brief History of SSL/TLS**

|**Version**|**Year**|**Notes**|
|---|---|---|
|**SSL 1.0**|1994|Never released due to security flaws.|
|**SSL 2.0**|1995|Deprecated due to vulnerabilities.|
|**SSL 3.0**|1996|Replaced SSL 2.0 but still insecure.|
|**TLS 1.0**|1999|First version of TLS (replacement for SSL).|
|**TLS 1.1**|2006|Improved security, now deprecated.|
|**TLS 1.2**|2008|Still widely used today.|
|**TLS 1.3**|2018|Most secure and efficient version.|

📌 **Modern servers use TLS (not SSL).** However, **SSL** is still used as a general term for **TLS encryption**.

---

## **📡 How SSL/TLS Protects Data**

SSL/TLS **encrypts communication** between a client (e.g., a web browser) and a server.

📌 **Upgrading Protocols to Secure Versions**

|**Insecure Protocol**|**Port**|**Secure Alternative**|**Port**|
|---|---|---|---|
|**HTTP**|80|**HTTPS**|443|
|**FTP**|21|**FTPS**|990|
|**SMTP**|25|**SMTPS**|465|
|**POP3**|110|**POP3S**|995|
|**IMAP**|143|**IMAPS**|993|

---

## **🛠️ How SSL/TLS Works**

SSL/TLS operates **at the presentation layer** of the OSI model, encrypting data before transmission.

📌 **Steps for a Secure Connection** 1️⃣ **TCP Connection Establishment** (Client ↔ Server).  
2️⃣ **TLS Handshake** (Negotiation of encryption parameters).  
3️⃣ **Encrypted Data Transmission** (Secure communication).

### **🖥️ TLS Handshake Process**

1. **ClientHello** 🖥️ → The client requests a secure connection, listing supported encryption algorithms.
2. **ServerHello** 📡 → The server selects encryption parameters and sends its certificate.
3. **Key Exchange** 🔑 → The client and server generate a **shared secret key**.
4. **Secure Communication** 🔒 → All further data is encrypted.

---

## **📜 The Role of Digital Certificates**

To verify a server’s identity, SSL/TLS uses **digital certificates** issued by a **Certificate Authority (CA)**.

📌 **Certificate Information**

- **Issued to**: The domain name (e.g., `tryhackme.com`).
- **Issued by**: The Certificate Authority (e.g., `Let's Encrypt`).
- **Expiration Date**: Ensures the certificate is valid.
- **Encryption Algorithm**: Defines security strength.

📌 **How Your Browser Verifies SSL/TLS**

1. The server presents its **SSL/TLS certificate**.
2. The browser checks if the certificate is **valid and trusted**.
3. If valid, **encrypted communication starts**.
4. If invalid, you see a **security warning**.

---

## **🛡️ Why SSL/TLS is Essential**

✅ **Prevents Data Theft** – Encrypts sensitive information.  
✅ **Protects Against MITM Attacks** – Confirms server identity.  
✅ **Ensures Data Integrity** – Prevents data tampering.  
✅ **Builds User Trust** – HTTPS is a security standard.

📌 **Key Takeaway:** **TLS is a critical security measure for securing online communications, replacing outdated protocols like SSL. Always check for HTTPS when transmitting sensitive data.**

---
# **5. Secure Remote Access with SSH**

---

## **🔍 What is SSH?**

**Secure Shell (SSH)** is a protocol designed for **secure remote administration** of systems over a network. Unlike Telnet, SSH encrypts all communication, ensuring **confidentiality, integrity, and authentication**.

✅ **Key Features of SSH:**

1. **Identity Verification** – Confirms the identity of the remote server.
2. **Encrypted Communication** – Protects against sniffing attacks.
3. **Integrity Checks** – Detects any message modification.

SSH is widely used for:

- Remote server management.
- Secure file transfers.
- Encrypted tunneling.

---

## **📡 How SSH Works**

To use SSH, you need:

- **An SSH server** (listens on **port 22** by default).
- **An SSH client** (used to connect remotely).

### **🖥️ Authentication Methods**

1️⃣ **Username + Password** 🔑  
2️⃣ **Public + Private Key** (more secure) 🔒

📌 **Basic SSH Command**

```bash
ssh username@10.10.57.202
```

🔹 This connects to the remote server at `10.10.57.202` using `username`.  
🔹 If SSH is configured on a non-standard port (e.g., 2222), specify it using:

```bash
ssh -p 2222 username@10.10.57.202
```

---

## **🔐 Example: Connecting to a Server**

```bash
user@TryHackMe$ ssh mark@10.10.57.202
mark@10.10.57.202's password: XBtc49AB

Last login: Mon Sep 20 13:53:17 2021
mark@debian8:~$
```

✅ **Everything sent over SSH is encrypted**, unlike Telnet.  
✅ **First-time connections require fingerprint verification** to prevent **MITM (Man-in-the-Middle) attacks**.

---

## **📂 Secure File Transfers with SCP**

SSH enables **secure file transfers** using **Secure Copy Protocol (SCP)**.

📌 **Download a file from remote to local:**

```bash
scp mark@10.10.57.202:/home/mark/archive.tar.gz ~
```

📌 **Upload a file from local to remote:**

```bash
scp backup.tar.bz2 mark@10.10.57.202:/home/mark/
```

📌 **Example Transfer**

```bash
user@TryHackMe$ scp document.txt mark@10.10.57.202:/home/mark
mark@10.10.57.202's password: 
document.txt                                    100% 1997KB  70.4MB/s   00:00
```

---

## **📜 Alternative Secure File Transfers**

🔹 **FTPS (FTP over SSL/TLS)**

- Secures FTP with SSL/TLS.
- Uses **port 990** by default.

🔹 **SFTP (SSH File Transfer Protocol)**

- Uses **SSH encryption** for file transfers.
- Uses **port 22** by default.

📌 **SFTP Example:**

```bash
sftp username@10.10.57.202
sftp> put localfile.txt  # Upload
sftp> get remotefile.txt  # Download
sftp> exit
```

---

## **🔑 Why Use SSH?**

✅ **Prevents Unauthorized Access** – Strong encryption for secure login.  
✅ **Protects Against Sniffing & MITM Attacks** – Ensures safe communication.  
✅ **Supports Key-Based Authentication** – Eliminates password risks.  
✅ **Allows Secure File Transfers** – SCP & SFTP replace insecure FTP.

📌 **Key Takeaway:** **SSH is the preferred method for remote administration and secure file transfers, replacing outdated protocols like Telnet and FTP.**

---
# **6. Password Attacks**

---

## **🔐 Understanding Authentication**

Authentication is the process of proving **who you claim to be**. Many protocols require authentication before granting access, such as **Telnet, SSH, FTP, POP3, IMAP, and SMTP**.

### **🔑 Common Authentication Methods**

1️⃣ **Something you know** → Passwords, PIN codes.  
2️⃣ **Something you have** → Smartcards, USB keys.  
3️⃣ **Something you are** → Biometrics (fingerprint, iris scan).

Passwords are **the most common method**, but they are also the most vulnerable to attacks.

---

## **🚨 Common Password Attacks**

1️⃣ **Password Guessing** – Guessing based on personal info (e.g., pet’s name).  
2️⃣ **Dictionary Attack** – Using a list of common passwords.  
3️⃣ **Brute Force Attack** – Trying all possible character combinations.

📌 **Example: Cleartext POP3 Login**

```bash
pentester@TryHackMe$ telnet 10.10.57.202 110
Trying 10.10.57.202...
Connected to 10.10.57.202.
USER frank
PASS D2xc9CgD
+OK 1 messages (179) octets
```

🔹 The password **D2xc9CgD** was sent in **cleartext**, making it easy to capture.

### **📊 Most Common Passwords (Adobe Data Breach)**

```
1. 123456
2. 123456789
3. password
4. adobe123
5. qwerty
6. 12345678
7. 1234567
8. 111111
9. photoshop
10. 123123
```

🔹 **Weak passwords** are **easy targets** for attacks.

---

## **🔍 Cracking Passwords with Hydra**

**Hydra** is a powerful tool for **automated password attacks**.

📌 **Basic Syntax:**

```bash
hydra -l username -P wordlist.txt server service
```

🔹 `-l username` → Login name.  
🔹 `-P wordlist.txt` → File containing password list.  
🔹 `server` → Target IP address.  
🔹 `service` → Protocol (e.g., SSH, FTP).

### **🛠️ Examples**

1️⃣ **Brute-force attack against FTP**

```bash
hydra -l mark -P /usr/share/wordlists/rockyou.txt 10.10.57.202 ftp
```

2️⃣ **Brute-force attack against SSH**

```bash
hydra -l frank -P /usr/share/wordlists/rockyou.txt 10.10.57.202 ssh
```

3️⃣ **Using a non-default port**

```bash
hydra -l mark -P passwords.txt -s 2222 10.10.57.202 ssh
```

4️⃣ **Enabling verbosity for detailed output**

```bash
hydra -l admin -P wordlist.txt -vV 10.10.57.202 ssh
```

5️⃣ **Using multiple threads to speed up the attack**

```bash
hydra -l root -P wordlist.txt -t 16 10.10.57.202 ftp
```

🔹 `-t 16` → Uses **16 parallel connections** to speed up the attack.

---

## **🛡️ Defending Against Password Attacks**

### **🔒 Strong Password Policies**

✅ **Enforce password complexity** (uppercase, numbers, special characters).  
✅ **Use long passwords** (at least 12-16 characters).  
✅ **Change default credentials** immediately.  
✅ **Never reuse passwords** across multiple accounts.

### **🔐 Account Security Measures**

1️⃣ **Account Lockout** – Locks account after multiple failed attempts.  
2️⃣ **Throttling Login Attempts** – Adds a delay after each failed attempt.  
3️⃣ **CAPTCHA** – Prevents bots from attempting brute-force attacks.  
4️⃣ **Public Key Authentication** – Used in SSH instead of passwords.  
5️⃣ **Two-Factor Authentication (2FA)** – Requires an extra verification step.

---

## **📌 Key Takeaways**

✅ Password attacks exploit weak authentication systems.  
✅ Hydra is a powerful tool for **brute-force and dictionary attacks**.  
✅ **Strong passwords + Multi-Factor Authentication** (MFA) **= better security**.  
✅ Implement **account lockouts, rate limiting, and CAPTCHA** to prevent brute-force attacks.  
✅ Replace password-based authentication with **public key authentication** where possible.