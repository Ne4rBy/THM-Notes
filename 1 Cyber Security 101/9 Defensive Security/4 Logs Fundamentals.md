# 📜 **1. The Role of Logs in Incident Investigation**

Attackers try to **avoid leaving traces**, but **security teams can reconstruct attacks** using **digital footprints** left behind in logs. These **traces** help **identify attack methods, entry points, and even attackers**.

---

## 🔍 **The Importance of Logs in Cyber Investigations**

Just as **crime scenes** provide **physical evidence** (e.g., footprints, broken doors, CCTV footage), **digital systems** leave **logs** that act as **evidence of activity**.

🔹 **Logs contain records of normal and malicious activities**, helping analysts track and **identify attackers**.

---

## 🛡 **Key Use Cases of Logs**

|**Use Case**|**Description**|
|---|---|
|**Security Event Monitoring**|Detects anomalous behavior in real-time.|
|**Incident Investigation & Forensics**|Helps perform **root cause analysis** by reconstructing attack timelines.|
|**Troubleshooting**|Identifies system/application errors to diagnose and fix issues.|
|**Performance Monitoring**|Provides insights into **application/system performance**.|
|**Auditing & Compliance**|Establishes an **audit trail** for legal and compliance requirements.|

---

## 🔬 **Investigating Logs for Attack Traces**

🔹 **Logs are categorized based on their sources** and **provide different insights** into system activities.

|**Log Type**|**Purpose**|**Example**|
|---|---|---|
|**System Logs**|Records OS-level activities.|Login attempts, service failures.|
|**Application Logs**|Captures software-specific events.|Web server access logs.|
|**Network Logs**|Tracks network activity.|Firewall logs, packet captures.|
|**Security Logs**|Logs from security tools (SIEM, EDR).|Malware detection, IDS alerts.|

🚀 **In this section, we will explore different types of logs** and analyze them **to trace attack patterns**.

---

## **🎯 Summary**

✅ **Logs act as digital footprints**, helping investigators **track system activities**.  
✅ **Security teams use logs for monitoring, investigations, troubleshooting, and compliance**.  
✅ **Different types of logs provide critical insights into security incidents**.  
✅ **Analyzing logs helps detect anomalies and reconstruct attack timelines**.

---
# 📜 **2. Log Categories & Analysis Techniques**

Investigating incidents through logs can be **overwhelming** due to the **sheer volume of recorded events**. To simplify analysis, **logs are categorized** based on **the type of information they contain**, allowing investigators to focus on **relevant logs** for specific issues.

---

## 🔍 **Key Types of Logs & Their Uses**

|**Log Type**|**Usage**|**Example Events**|
|---|---|---|
|**System Logs**|Helps troubleshoot **OS-level issues** and hardware failures.|**Startup/shutdown events, driver loading, system errors, hardware failures.**|
|**Security Logs**|Tracks **security-related activities**, crucial for investigating incidents.|**Authentication attempts, failed logins, security policy changes, user account modifications.**|
|**Application Logs**|Logs **software-specific events**, useful for debugging applications.|**User interactions, software updates, application errors, crashes.**|
|**Audit Logs**|Provides **detailed tracking** of system modifications and user actions.|**Data access events, policy enforcement, system changes, user activity tracking.**|
|**Network Logs**|Monitors **incoming/outgoing traffic** for security and troubleshooting.|**Firewall logs, connection attempts, network traffic patterns.**|
|**Access Logs**|Tracks **resource access** for compliance and monitoring.|**Webserver access, database queries, API usage, application access records.**|

🔹 **Different logs provide insights into different aspects of system activity**, making it easier to **pinpoint security threats and troubleshoot issues**.

---

## 🔬 **Log Analysis: Extracting Valuable Insights**

**Log Analysis** is the **process of extracting useful information from logs** to identify **anomalous activities, security incidents, or system errors**.

🔹 **Challenges of Log Analysis**:  
✔ **Massive log volumes** make manual analysis impractical.  
✔ **Patterns and anomalies** are difficult to spot with the naked eye.  
✔ **Critical incidents** can be hidden among normal activity logs.

---

## 🛠 **Manual vs. Automated Log Analysis**

|**Method**|**Description**|**Example Usage**|
|---|---|---|
|**Manual Analysis**|Searching logs using built-in tools and commands.|Using `Event Viewer` in Windows or `grep` in Linux.|
|**Automated Analysis**|Using SIEM, log analyzers, and security tools.|**ELK Stack, Splunk, Graylog, and Security Event Monitoring Systems.**|

---

## 🖥 **Upcoming Hands-On Analysis**

🚀 **Next, we will perform practical log analysis** on:  
✔ **Windows Event Logs** – Investigating authentication attempts.  
✔ **Web Server Access Logs** – Identifying suspicious access patterns.

---

## **🎯 Summary**

✅ **Logs are categorized** into **System, Security, Application, Audit, Network, and Access Logs** for better investigation.  
✅ **Each log type** serves a **specific purpose** in **troubleshooting, monitoring, and security investigations**.  
✅ **Log Analysis** helps **detect security incidents, abnormal activities, and system errors**.  
✅ **Both manual and automated techniques** are used for **log analysis**.  
✅ **Upcoming tasks will involve hands-on log analysis** for **Windows and Web Server Logs**.

----
# 🖥 **3. Windows Event Logs & Event Viewer**

Windows OS maintains **segregated log files** to record **system, application, and security events**. These logs help **track activities, troubleshoot issues, and investigate security incidents**.

---

## 📂 **Types of Windows Event Logs**

|**Log Type**|**Description**|**Example Entries**|
|---|---|---|
|**Application Logs**|Logs related to **software behavior**, including errors, warnings, and compatibility issues.|**Application crashes, update failures, service errors.**|
|**System Logs**|Captures **operating system events**, such as driver issues, hardware failures, and service start/stop events.|**System startup/shutdown, hardware errors, driver failures.**|
|**Security Logs**|Logs **security-related activities**, including authentication and policy changes.|**User logins, failed login attempts, account modifications.**|

🔹 **Security logs are crucial for forensic investigations**, tracking **logins, user account modifications, and security policy changes**.

---

## 📜 **Windows Event Viewer: Viewing Logs Efficiently**

Unlike many log formats that require **external tools**, Windows provides **Event Viewer**, a built-in GUI tool for **viewing, filtering, and analyzing logs**.

### **🔹 Opening Event Viewer**

1️⃣ Click on **Start** → Search for **Event Viewer**.  
2️⃣ Navigate to **Windows Logs** to access different log categories.

---

## 🔍 **Understanding Windows Event Log Fields**

|**Field**|**Description**|
|---|---|
|**Description**|Provides detailed information about the event.|
|**Log Name**|Specifies the category of the log (e.g., **Security, System, Application**).|
|**Logged**|Timestamp indicating when the event occurred.|
|**Event ID**|A unique identifier assigned to specific activities.|

🔹 **Event IDs allow quick filtering of specific activities** in Event Viewer.

---

## 🚨 **Common Windows Event IDs for Security Monitoring**

|**Event ID**|**Description**|
|---|---|
|**4624**|Successful user login.|
|**4625**|Failed login attempt.|
|**4634**|User successfully logged off.|
|**4720**|A new user account was created.|
|**4724**|Attempt to reset a password.|
|**4722**|A user account was enabled.|
|**4725**|A user account was disabled.|
|**4726**|A user account was deleted.|

🔹 **Security teams use Event IDs to track suspicious activities**, such as **failed login attempts, unauthorized account modifications, and privilege escalations**.

---

## 🛠 **Filtering Logs in Event Viewer**

🔍 **To focus on specific events, Event Viewer provides a filtering option.**

### **Steps to Filter Logs by Event ID**

1️⃣ Click **Filter Current Log** in Event Viewer.  
2️⃣ Enter the **Event ID** (e.g., **4624** for successful logins).  
3️⃣ Click **OK** to display **all matching logs**.  
4️⃣ Double-click any entry to **view detailed information**.

---

## **🎯 Summary**

✅ **Windows logs categorize events into System, Application, and Security logs.**  
✅ **Event Viewer allows graphical analysis of logs with filtering options.**  
✅ **Event IDs help track specific activities like logins, account modifications, and policy changes.**  
✅ **Filtering logs using Event IDs enables efficient investigation of security incidents.**

---
# 🌐 **4. Web Server Logs & Manual Analysis**

Web servers **log every request** made by users, capturing details like **IP addresses, timestamps, HTTP methods, and response codes**. These logs are crucial for **troubleshooting, security monitoring, and forensic investigations**.

---

## 📂 **Understanding Web Server Logs**

A typical **Apache Web Server access log** entry:

```plaintext
172.16.0.1 - - [06/Jun/2024:13:58:44] "GET /products HTTP/1.1" 404 "-" "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/58.0.3029.110 Safari/537.36"
```

🔍 **Log Fields & Descriptions**

|**Field**|**Description**|**Example**|
|---|---|---|
|**IP Address**|The requesting user's IP.|`172.16.0.1`|
|**Timestamp**|The exact time of the request.|`[06/Jun/2024:13:58:44]`|
|**HTTP Method**|The request type (GET, POST, etc.).|`GET`|
|**URL**|The requested resource.|`/products`|
|**Status Code**|The server's response (200, 404, 500, etc.).|`404`|
|**User-Agent**|Browser and OS information.|`Mozilla/5.0 (Windows NT 10.0; Win64; x64)...`|

🔹 **Common Status Codes:**  
✔ `200` → OK (Successful Request)  
✔ `404` → Not Found (Invalid URL)  
✔ `500` → Internal Server Error (Server Issue)

---

## 🛠 **Manual Log Analysis with Linux Commands**

### **1️⃣ Viewing Logs with `cat`**

🔹 **Display the entire log file**

```bash
cat access.log
```

🔹 **Combine multiple log files into one**

```bash
cat access1.log access2.log > combined_access.log
```

---

### **2️⃣ Searching Logs with `grep`**

🔹 **Find all requests from a specific IP**

```bash
grep "192.168.1.1" access.log
```

🔹 **Search for all `404` errors (Page Not Found requests)**

```bash
grep "404" access.log
```

🔹 **Find all login attempts (e.g., searching for `/login`)**

```bash
grep "/login" access.log
```

---

### **3️⃣ Paginate Logs with `less`**

🔹 **View logs one page at a time**

```bash
less access.log
```

✔ **Navigation:**

- Press **Spacebar** to move to the next page.
- Press **b** to go back to the previous page.
- Press **/search_term** to find occurrences in the log.
- Press **n** to jump to the next search result, **N** for the previous one.

---

## **🎯 Summary**

✅ **Web server logs store HTTP requests, timestamps, user IPs, response codes, and user agents.**  
✅ **Manual analysis can be performed using Linux utilities like `cat`, `grep`, and `less`.**  
✅ **`grep` helps filter logs by specific patterns, such as IPs, error codes, and login attempts.**  
✅ **`less` allows for efficient log navigation and searching.**  
✅ **Analyzing logs helps detect security threats, troubleshoot errors, and monitor web activity.**