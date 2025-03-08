# **1. Introduction to Telnet**

---

## **📌 What is Telnet?**

Telnet is an **application layer protocol** that allows users to remotely access another computer’s terminal. It provides a **virtual terminal connection**, enabling users to:

- Execute commands on the remote system.
- Perform administrative tasks.
- Start or manage processes.

However, **Telnet is not encrypted**, making it highly insecure for remote administration.

---

## **🔍 How Telnet Works**

1️⃣ **Connection Initiation:**

- The user initiates a Telnet session by connecting to a remote server on **port 23**.
- The server prompts for authentication.

2️⃣ **Authentication:**

- The user enters a **username** and **password**.
- Upon successful authentication, access is granted to the terminal.

3️⃣ **Remote Access:**

- The user can execute commands on the remote machine.

### **Example Telnet Connection**

```bash
pentester@TryHackMe$ telnet MACHINE_IP
Trying MACHINE_IP...
Connected to MACHINE_IP.
Escape character is '^]'.
Ubuntu 20.04.3 LTS
bento login: frank
Password: D2xc9CgD

Welcome to Ubuntu 20.04.3 LTS (GNU/Linux 5.4.0-84-generic x86_64)
...
frank@bento:~$
```

- The user logs in as `frank`.
- The system grants access and displays the terminal.

---

## **⚠ Security Risks of Telnet**

### **❌ Cleartext Transmission**

- **Telnet does not encrypt** usernames, passwords, or any other data.
- Any attacker monitoring network traffic can **easily capture login credentials**.

### **📡 Traffic Sniffing Example**

Captured network packets of a Telnet session **reveal plaintext credentials**:

```
User: frank
Password: D2xc9CgD
```

- **Attackers can intercept this traffic** using tools like Wireshark.

### **🔓 Man-in-the-Middle (MITM) Attacks**

- Since Telnet transmits data **without encryption**, attackers can **alter commands** before they reach the remote machine.

---

## **✅ Secure Alternative: SSH**

**Secure Shell (SSH)** is the modern replacement for Telnet.  
✔ **Encrypts all communication** using cryptographic protocols.  
✔ **Protects against password sniffing and MITM attacks.**  
✔ **Preferred for remote system administration.**

**🚀 Next Step: Learn SSH for Secure Remote Access!**

---
# **2. Introduction to HTTP**

---

## **🌐 What is HTTP?**

Hypertext Transfer Protocol (**HTTP**) is an **application-layer protocol** used for **requesting and transmitting web pages**. It enables communication between:

- **Clients** (e.g., web browsers, command-line tools).
- **Servers** (e.g., Apache, Nginx, IIS).

Whenever you visit a website, your browser **requests web pages, images, stylesheets, and scripts** using HTTP.

---

## **🔄 How HTTP Works**

### **Basic Request-Response Cycle**

1️⃣ The **client** (web browser) sends an **HTTP request** for a resource (e.g., `index.html`).  
2️⃣ The **web server** processes the request and **sends the response** (e.g., an HTML page or an error message).

📌 **Example: Retrieving a Web Page**

```bash
pentester@TryHackMe$ telnet 10.10.120.16 80
Trying 10.10.120.16...
Connected to 10.10.120.16.
Escape character is '^]'.
GET /index.html HTTP/1.1
host: telnet
```

🔹 **GET** requests `index.html`.  
🔹 The **server** responds with the **requested page and metadata**.

### **HTTP Server Response Example**

```
HTTP/1.1 200 OK
Server: nginx/1.18.0 (Ubuntu)
Date: Wed, 15 Sep 2021 08:56:20 GMT
Content-Type: text/html
Content-Length: 234
```

📌 **Key Fields:**

- **`200 OK`** → The request was successful.
- **`Server: nginx/1.18.0`** → Webserver type and version.
- **`Content-Type: text/html`** → The returned file type.

---

## **🚀 HTTP Clients & Servers**

### **Popular HTTP Clients**

- **Web browsers** (Chrome, Firefox, Edge, Safari).
- **Command-line tools** (Telnet, Netcat, cURL).

### **Popular Web Servers**

- **Apache** (Open-source, widely used).
- **Nginx** (Fast and scalable).
- **IIS** (Microsoft's proprietary web server).

---

## **⚠ Security Considerations**

❌ **HTTP transmits data in cleartext** → Attackers can intercept sensitive data.  
✔ **Use HTTPS** → Encrypts data using **SSL/TLS** for security.

**➡ Next Step: Learn about HTTPS and Secure Web Communication!**

---
# **3. Introduction to FTP**

---

## **📂 What is FTP?**

File Transfer Protocol (**FTP**) is an **application-layer protocol** designed for **transferring files** between computers over a network.

### **🔹 Key Features**

✔ Enables **file uploads and downloads**.  
✔ Supports **authentication** with a **username and password**.  
✔ Uses **two channels**:

- **Control Channel (Port 21):** Sends FTP commands.
- **Data Channel (Port 20 or dynamic ports):** Transfers files.

---

## **📡 How FTP Works**

### **Basic Authentication Process**

1️⃣ **Client** connects to the **FTP server** on **port 21**.  
2️⃣ The server **requests login credentials**.  
3️⃣ Upon **successful authentication**, the client can send **commands**.

📌 **Example: Connecting to an FTP Server via Telnet**

```bash
pentester@TryHackMe$ telnet 10.10.120.16 21
Trying 10.10.120.16...
Connected to 10.10.120.16.
Escape character is '^]'.
220 (vsFTPd 3.0.3)
USER frank
331 Please specify the password.
PASS D2xc9CgD
230 Login successful.
```

---

## **🔀 FTP Modes**

FTP supports **two transfer modes**:

|Mode|Description|
|---|---|
|**Active Mode**|Data connection originates from **FTP server (Port 20)**.|
|**Passive Mode**|Data connection originates from **FTP client (dynamic ports above 1023)**.|

📌 **Example: Switching to Passive Mode**

```bash
PASV
227 Entering Passive Mode (10,10,0,148,78,223).
```

---

## **📄 Downloading Files via FTP**

To retrieve files, an **FTP client** can be used.

📌 **Example: Downloading a File Using FTP Client**

```bash
ftp> ls
227 Entering Passive Mode (10,20,30,148,201,180).
150 Here comes the directory listing.
-rw-rw-r--    1 1001     1001         4006 Sep 15 10:27 README.txt
226 Directory send OK.
ftp> get README.txt
local: README.txt remote: README.txt
150 Opening BINARY mode data connection for README.txt (4006 bytes).
226 Transfer complete.
```

---

## **🖥 FTP Software**

### **Popular FTP Servers**

- **vsftpd** (Very Secure FTP Daemon)
- **ProFTPD** (Professional FTP Daemon)
- **uFTP** (Lightweight FTP Server)

### **Popular FTP Clients**

- **FileZilla** (GUI-based)
- **Command-line FTP client** (Linux/macOS)
- **Web browsers** (Some support FTP)

---

## **⚠ Security Concerns**

❌ **FTP transmits data in cleartext** → Usernames and passwords **can be intercepted**.  
✔ **Use SFTP (SSH File Transfer Protocol) or FTPS (FTP Secure)** for **encrypted communication**.

**➡ Next Step: Learn about Secure FTP Alternatives!**

---
# **4. Understanding Email Communication**

---

## **📧 Overview of Email Systems**

Email systems require **multiple components** to deliver messages over the Internet. These include:

|**Component**|**Description**|
|---|---|
|**Mail User Agent (MUA)**|The **email client** used to send and receive emails. Example: Outlook, Thunderbird.|
|**Mail Submission Agent (MSA)**|Accepts email from **MUA** and **checks for errors** before transferring it to the **MTA**.|
|**Mail Transfer Agent (MTA)**|Responsible for **routing emails** between mail servers.|
|**Mail Delivery Agent (MDA)**|Delivers the email to the recipient’s **mailbox**.|

### **📩 Steps in Email Delivery**

1️⃣ The **sender (MUA)** composes an email and submits it to the **MSA**.  
2️⃣ The **MSA** verifies the message and sends it to the **MTA**.  
3️⃣ The **MTA** routes the message to the recipient’s **MTA**.  
4️⃣ The **MTA** hands off the email to the **MDA** for local delivery.  
5️⃣ The recipient retrieves the email using their **MUA**.

📌 **Analogy:** Email delivery works like sending a **physical letter** through the **post office**.

---

## **📜 Email Protocols**

Different **protocols** handle **sending and receiving** emails:

|**Protocol**|**Purpose**|**Port**|
|---|---|---|
|**SMTP** (Simple Mail Transfer Protocol)|**Sends emails** to the MTA|**25**|
|**POP3** (Post Office Protocol v3)|Retrieves emails from the server|**110**|
|**IMAP** (Internet Message Access Protocol)|Retrieves and manages emails on the server|**143**|

📌 **SMTP** is used to **send emails**, while **POP3/IMAP** are used to **receive emails**.

---

## **📤 Sending Emails Using SMTP**

📌 **Example: Sending an Email via Telnet** SMTP **operates in cleartext**, allowing communication via **Telnet**.

```bash
pentester@TryHackMe$ telnet 10.10.120.16 25
Trying 10.10.120.16...
Connected to 10.10.120.16.
Escape character is '^]'.
220 bento.localdomain ESMTP Postfix (Ubuntu)
helo telnet
250 bento.localdomain
mail from: sender@example.com
250 2.1.0 Ok
rcpt to: recipient@example.com
250 2.1.5 Ok
data
354 End data with .
subject: Sending email with Telnet
Hello Frank,
I am just writing to say hi! 
.
250 2.0.0 Ok: queued as C3E7F45F06
quit
221 2.0.0 Bye
Connection closed by foreign host.
```

### **🔹 Breakdown of Commands**

|**Command**|**Purpose**|
|---|---|
|`helo telnet`|Identifies the client to the SMTP server.|
|`mail from:`|Specifies the sender’s email address.|
|`rcpt to:`|Specifies the recipient’s email address.|
|`data`|Starts writing the email body.|
|`.` (dot)|Ends the email body.|
|`quit`|Ends the SMTP session.|

---

## **⚠ Security Concerns**

🚨 **SMTP transmits data in cleartext**, making it vulnerable to **packet sniffing**.  
✔ Secure alternatives:

- **SMTPS (Port 465)**
- **STARTTLS (Port 587)** (Upgrades SMTP to use encryption)

---

📌 **Next Step:** Learn about **retrieving emails** using POP3 and IMAP.

---
# **6. Retrieving Emails Using POP3**

---

## **📩 What is POP3?**

Post Office Protocol version 3 (**POP3**) is a protocol used to **download emails** from a **Mail Delivery Agent (MDA)**. The email client connects to the **POP3 server**, **authenticates**, and then **downloads** new emails before optionally **deleting them** from the server.

🔹 **Key Characteristics of POP3**:

- Emails are **downloaded** and (optionally) **deleted** from the server.
- Emails are **not synchronized** across multiple devices.
- Uses **cleartext** communication by default (vulnerable to eavesdropping).

---

## **🖥️ POP3 Session via Telnet**

Since **POP3 transmits data in cleartext**, we can interact with a **POP3 server** using **Telnet**.

```bash
pentester@TryHackMe$ telnet 10.10.120.16 110
Trying 10.10.120.16...
Connected to 10.10.120.16.
Escape character is '^]'.
+OK 10.10.120.16 Mail Server POP3 Wed, 15 Sep 2021 11:05:34 +0300
USER frank
+OK frank
PASS D2xc9CgD
+OK 1 messages (179) octets
STAT
+OK 1 179
LIST
+OK 1 messages (179) octets
1 179
.
RETR 1
+OK
From: Mail Server 
To: Frank 
subject: Sending email with Telnet
Hello Frank,
I am just writing to say hi!
.
QUIT
+OK 10.10.120.16 closing connection
Connection closed by foreign host.
```

---

## **📌 Breakdown of Commands**

|**Command**|**Purpose**|
|---|---|
|`USER frank`|Provides the **username** for authentication.|
|`PASS D2xc9CgD`|Provides the **password** for authentication.|
|`STAT`|Displays **email count** and **mailbox size** (in bytes).|
|`LIST`|Lists the available **emails**.|
|`RETR 1`|Retrieves **email number 1**.|
|`QUIT`|Ends the **POP3 session**.|

---

## **⚠️ Security Concerns**

🚨 **POP3 sends credentials in cleartext**, making it vulnerable to **packet sniffing**.  
✔ Secure alternatives:

- **POP3S (Port 995)** → Uses SSL/TLS for encrypted communication.

---

## **🔁 POP3 vs. IMAP**

**POP3** is **not ideal** for accessing emails from multiple devices because **messages are deleted after download** (unless configured otherwise).  
📌 **To synchronize emails across multiple devices, use IMAP instead.**

---

📌 **Next Step:** Learn about **IMAP for managing emails across multiple devices.**

---
# **7. Managing Emails with IMAP**

---

## **📧 What is IMAP?**

**Internet Message Access Protocol (IMAP)** is a more **advanced** email protocol than **POP3**. IMAP allows users to **synchronize** their emails across **multiple devices** while keeping messages stored on the **mail server (MDA)**.

🔹 **Key Characteristics of IMAP**:

- Emails **stay on the server** instead of being downloaded and deleted.
- Changes (read/unread status, folders, etc.) **sync across devices**.
- **Supports multiple clients** accessing the same mailbox simultaneously.

---

## **🖥️ IMAP Session via Telnet**

Since **IMAP transmits data in cleartext**, we can interact with an **IMAP server** using **Telnet**.

```bash
pentester@TryHackMe$ telnet 10.10.120.16 143
Trying 10.10.120.16...
Connected to 10.10.120.16.
Escape character is '^]'.
* OK [CAPABILITY IMAP4rev1 UIDPLUS CHILDREN NAMESPACE THREAD=ORDEREDSUBJECT THREAD=REFERENCES SORT QUOTA IDLE ACL ACL2=UNION STARTTLS ENABLE UTF8=ACCEPT] Courier-IMAP ready. Copyright 1998-2018 Double Precision, Inc.  See COPYING for distribution information.
c1 LOGIN frank D2xc9CgD
* OK [ALERT] Filesystem notification initialization error -- contact your mail administrator (check for configuration errors with the FAM/Gamin library)
c1 OK LOGIN Ok.
c2 LIST "" "*"
* LIST (\HasNoChildren) "." "INBOX.Trash"
* LIST (\HasNoChildren) "." "INBOX.Drafts"
* LIST (\HasNoChildren) "." "INBOX.Templates"
* LIST (\HasNoChildren) "." "INBOX.Sent"
* LIST (\Unmarked \HasChildren) "." "INBOX"
c2 OK LIST completed
c3 EXAMINE INBOX
* FLAGS (\Draft \Answered \Flagged \Deleted \Seen \Recent)
* OK [PERMANENTFLAGS ()] No permanent flags permitted
* 0 EXISTS
* 0 RECENT
* OK [UIDVALIDITY 631694851] Ok
* OK [MYRIGHTS "acdilrsw"] ACL
c3 OK [READ-ONLY] Ok
c4 LOGOUT
* BYE Courier-IMAP server shutting down
c4 OK LOGOUT completed
Connection closed by foreign host.
```

---

## **📌 Breakdown of Commands**

|**Command**|**Purpose**|
|---|---|
|`LOGIN frank D2xc9CgD`|Provides the **username** and **password** for authentication.|
|`LIST "" "*"`|Lists **all mail folders**.|
|`EXAMINE INBOX`|Displays details of the **inbox** (number of emails, flags, etc.).|
|`LOGOUT`|Ends the **IMAP session**.|

---

## **⚠️ Security Concerns**

🚨 **IMAP sends credentials in cleartext**, making it vulnerable to **packet sniffing**.  
✔ Secure alternatives:

- **IMAPS (Port 993)** → Uses **SSL/TLS** for encrypted communication.

---

## **🔄 POP3 vs. IMAP**

|**Feature**|**POP3**|**IMAP**|
|---|---|---|
|Stores emails **on the server**|❌ No|✅ Yes|
|Syncs across **multiple devices**|❌ No|✅ Yes|
|Deletes emails after **download** (by default)|✅ Yes|❌ No|
|Requires constant **Internet connection**|❌ No|✅ Yes|

---

📌 **Next Step:** Learn about **SMTP for sending emails securely.**

---
# **8. Summary of Network Protocols**

---

## **🌐 What We Covered**

In this room, we explored several **essential network protocols**, their purpose, and how they function. These protocols form the backbone of **internet communication**, but many **lack encryption**, making them **vulnerable to attacks**.

---

## **🛠️ Common Protocols and Their Security Risks**

Below is a summary of the **protocols covered**, their **default ports**, primary **applications**, and their **security concerns**.

|**Protocol**|**TCP Port**|**Application(s)**|**Data Security**|
|---|---|---|---|
|**FTP**|21|File Transfer|❌ Cleartext|
|**HTTP**|80|Web Browsing|❌ Cleartext|
|**IMAP**|143|Email (MDA)|❌ Cleartext|
|**POP3**|110|Email (MDA)|❌ Cleartext|
|**SMTP**|25|Email (MTA)|❌ Cleartext|
|**Telnet**|23|Remote Access|❌ Cleartext|

🚨 **Security Concern:** These protocols **transmit data in cleartext**, making them susceptible to **packet sniffing** and **man-in-the-middle (MITM) attacks**.

✔ **Secure Alternatives:**

- **FTPS/SFTP (Port 22, 990)** → Encrypted file transfers.
- **HTTPS (Port 443)** → Secure web browsing.
- **IMAPS (Port 993) & POP3S (Port 995)** → Secure email retrieval.
- **SMTPS (Port 465)** → Secure email sending.
- **SSH (Port 22)** → Secure remote access instead of Telnet.

---

## **🔜 Next Steps**

In the **next room**, we will:

- **Analyze attacks** targeting these protocols.
- **Learn mitigation techniques** to secure services.
- **Understand encryption methods** to protect sensitive data.

📌 **Key Takeaway:** Understanding these protocols and their weaknesses is **crucial for penetration testers**, system administrators, and security professionals.