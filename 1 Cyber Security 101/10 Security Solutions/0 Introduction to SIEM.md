# 🛡 **1. Introduction to SIEM (Security Information and Event Management)**

**SIEM (Security Information and Event Management)** is a **security solution** that **collects, stores, correlates, and analyzes** logs from multiple sources across a network. It helps security teams **detect, investigate, and respond to threats** efficiently.

---

## 🔍 **What is SIEM?**

**SIEM solutions aggregate logs** from **various endpoints, servers, firewalls, IDS/IPS, and other network devices** into a **centralized platform**. By analyzing these logs, SIEM detects **anomalies, potential attacks, and security incidents** in real-time.

---

## 🛠 **How SIEM Works**

|**Step**|**Description**|
|---|---|
|**1️⃣ Log Collection**|Collects logs from endpoints, servers, firewalls, IDS, and applications.|
|**2️⃣ Centralized Storage**|Stores logs in a structured format for analysis.|
|**3️⃣ Correlation & Analysis**|Uses predefined rules & AI to detect threats.|
|**4️⃣ Alerting & Incident Response**|Generates alerts for suspicious activity and triggers responses.|

🔹 **Example:**

- SIEM detects **multiple failed login attempts** from an unusual location.
- It **correlates this event** with a recent **phishing attempt** targeting the same user.
- An **alert is triggered**, notifying security teams of a possible attack.

---

## 🚀 **Key Features of SIEM**

✔ **Log Aggregation** – Collects logs from multiple sources.  
✔ **Threat Detection** – Identifies malicious activities using correlation rules.  
✔ **Real-Time Monitoring** – Provides live alerts for suspicious activities.  
✔ **Forensic Analysis** – Helps investigate past incidents.  
✔ **Compliance Management** – Ensures adherence to security regulations (e.g., GDPR, PCI-DSS).

---

## 📜 **Why is SIEM Important?**

✔ Detects **cyber threats** before they escalate.  
✔ Provides **centralized visibility** across an entire network.  
✔ Helps with **incident response and forensic investigations**.  
✔ Reduces **manual log analysis time** through automation.

---

## **🎯 Summary**

✅ **SIEM collects, analyzes, and correlates logs from various network devices.**  
✅ **It helps detect security incidents through real-time monitoring and alerting.**  
✅ **SIEM solutions enhance forensic investigations and compliance management.**  
✅ **It is a critical tool for security teams to identify and respond to cyber threats.**

---
# 🛡 **2. Visibility in Network Security & SIEM Importance**

Understanding **network activity visibility** is essential for detecting threats. A **network comprises multiple devices**, each generating **host-centric and network-centric logs**. **SIEM solutions** help **collect, analyze, and correlate** these logs to provide **better security insights**.

---

## 🔍 **Log Sources in a Network**

Logs can be categorized into **two types** based on where they are generated:

### **1️⃣ Host-Centric Log Sources**

📌 **Logs generated within an endpoint or system** to track internal activities.

🔹 **Examples of Host-Centric Log Sources:**  
✔ **Windows Event Logs** – Tracks authentication attempts, user activity, system changes.  
✔ **Sysmon** – Provides detailed event logging on Windows endpoints.  
✔ **Osquery** – Monitors system activities using SQL-based queries.

🔹 **Common Host-Centric Events:**  
✔ **File access** (reading, modifying, deleting).  
✔ **User authentication attempts** (successful & failed logins).  
✔ **Process execution activity** (running applications, malware execution).  
✔ **Registry modifications** (adding, editing, deleting registry values).  
✔ **PowerShell script executions** (potential malware activity).

---

### **2️⃣ Network-Centric Log Sources**

📌 **Logs generated when devices communicate with each other or the internet.**

🔹 **Examples of Network-Centric Log Sources:**  
✔ **Firewall Logs** – Tracks inbound/outbound network traffic.  
✔ **VPN Logs** – Records remote access sessions.  
✔ **Proxy Logs** – Monitors web traffic.  
✔ **IDS/IPS Logs** – Detects network intrusions.

🔹 **Common Network-Centric Events:**  
✔ **SSH connections** (remote server access).  
✔ **FTP file transfers** (upload/download activity).  
✔ **Web traffic monitoring** (HTTP/HTTPS requests).  
✔ **VPN access logs** (users connecting to internal resources remotely).  
✔ **Network file-sharing activity** (file transfers over SMB, NFS).

---

## 🚀 **Why SIEM is Critical for Security**

Given the **high volume of logs generated** in a network, **manually analyzing logs** is inefficient. **SIEM solutions** automate log collection, correlation, and analysis, providing **real-time security insights**.

### **📌 Key Advantages of SIEM**

|**Feature**|**Description**|
|---|---|
|**Real-Time Log Ingestion**|Collects logs from multiple sources in real time.|
|**Automated Alerting**|Detects and notifies about suspicious activities.|
|**24/7 Monitoring & Visibility**|Ensures continuous network security monitoring.|
|**Threat Detection & Correlation**|Identifies attack patterns by analyzing multiple log sources.|
|**Data Insights & Visualization**|Provides dashboards and reports for better security analysis.|
|**Incident Investigation**|Helps trace attack timelines and analyze past security incidents.|

---

## **🎯 Summary**

✅ **Host-Centric Logs** track system-level activities like logins, file access, and process execution.  
✅ **Network-Centric Logs** capture traffic between devices, including SSH, VPN, and web activity.  
✅ **SIEM solutions centralize log collection, analyze threats, and generate real-time alerts.**  
✅ **SIEM enhances threat detection, incident response, and compliance monitoring.**  
✅ **Automated log correlation helps detect complex attack patterns efficiently.**

---
# 🖥 **3. Network Log Sources & Log Ingestion in SIEM**

Every **device in a network** generates logs for **user activities, system events, and security monitoring**. These logs are **ingested into SIEM solutions** to provide **real-time security visibility**.

---

## 🔍 **Common Log Sources in a Network**

### **1️⃣ Windows Machines**

📌 **Windows logs every event**, and analysts can view them using **Event Viewer**.  
📌 Each event has a **unique Event ID**, making tracking easier.

🔹 **Key Windows Log Sources:**  
✔ **Security Logs** – Login attempts, account changes, security policy modifications.  
✔ **System Logs** – Driver issues, startup/shutdown events, service errors.  
✔ **Application Logs** – Software crashes, updates, and interactions.

✅ **Windows logs are forwarded to SIEM solutions for real-time monitoring.**

---

### **2️⃣ Linux Workstations**

📌 **Linux stores logs in predefined system locations**, capturing **security events, authentication attempts, and system operations.**

🔹 **Common Linux Log Locations:**

|**Log File**|**Description**|
|---|---|
|`/var/log/auth.log` or `/var/log/secure`|Authentication logs (successful & failed logins).|
|`/var/log/httpd`|Web server (Apache) access and error logs.|
|`/var/log/cron`|Scheduled task (cron job) execution logs.|
|`/var/log/kern.log`|Kernel-related system logs.|

🔹 **Example of a Cron Log:**

```plaintext
May 28 13:04:20 ebr crond[2843]: /usr/sbin/crond 4.4 dillon's cron daemon, started with loglevel notice
May 28 13:04:20 ebr crond[2843]: no timestamp found (user root job sys-daily)
```

✅ **These logs help track unauthorized access, system failures, and scheduled activities.**

---

### **3️⃣ Web Server Logs**

📌 **Web server logs track HTTP requests/responses, helping detect security threats like SQL Injection, XSS, and unauthorized access.**

🔹 **Common Web Server Log Locations:**  
✔ `/var/log/apache2/access.log` – Apache access logs.  
✔ `/var/log/httpd/error.log` – Apache error logs.

🔹 **Example of an Apache Log Entry:**

```plaintext
192.168.21.200 - - [21/March/2022:10:17:10 -0300] "GET /cgi-bin/try/ HTTP/1.0" 200 3395
```

✅ **Web server logs help detect malicious requests and potential attacks.**

---

## 🚀 **Log Ingestion in SIEM Solutions**

📌 **SIEM solutions collect logs from different sources using various methods** to ensure **real-time security insights**.

|**Log Ingestion Method**|**Description**|
|---|---|
|**Agent / Forwarder**|A lightweight **agent** (e.g., Splunk Forwarder) is installed on endpoints to send logs to the SIEM.|
|**Syslog Protocol**|Logs are collected from **servers, firewalls, and applications** using the Syslog protocol.|
|**Manual Upload**|Logs can be manually uploaded for forensic analysis in tools like **Splunk, ELK, or Graylog**.|
|**Port-Forwarding**|SIEM listens on a port, and endpoints send logs to the **designated SIEM instance**.|

🔹 **Example:** Splunk provides multiple methods for **log ingestion**, including **Forwarders, Syslog, and API-based log collection**.

✅ **Once logs are ingested into SIEM, they are normalized, indexed, and made available for threat analysis.**

---

## **🎯 Summary**

✅ **Windows, Linux, and Web Servers generate different types of logs essential for security monitoring.**  
✅ **Log sources include authentication logs, system logs, cron jobs, and network logs.**  
✅ **SIEM solutions collect logs using various methods like Agents, Syslog, and Port-Forwarding.**  
✅ **Centralized log ingestion helps security teams detect threats, investigate incidents, and respond faster.**

---
# 🛡 **4. SIEM Capabilities & SOC Analyst Responsibilities**

SIEM solutions **correlate collected data** from multiple sources to **detect security threats**. When an anomaly is identified or a threshold is exceeded, **SIEM raises an alert**, allowing analysts to **investigate and respond in real-time**.

---

## 🔍 **SIEM Capabilities**

**SIEM is a key component of a Security Operations Center (SOC)**, enabling analysts to **detect, analyze, and respond to cyber threats efficiently**.

|**Capability**|**Description**|
|---|---|
|**Event Correlation**|Detects threats by **analyzing relationships** between logs from multiple sources.|
|**Host & Network Visibility**|Provides insights into both **endpoint activities** and **network traffic**.|
|**Real-Time Threat Detection**|Identifies suspicious behaviors and **automatically raises alerts**.|
|**Threat Hunting**|Helps analysts investigate **undetected threats** beyond predefined rules.|
|**Incident Response**|Assists in **investigating and mitigating security incidents**.|

🔹 **Example:**

- SIEM detects multiple **failed login attempts** from different locations → Flags as **possible brute force attack**.
- SIEM correlates this with an **unusual data transfer** from the same account → Raises **high-severity alert**.

✅ **This proactive detection helps prevent security breaches before they escalate.**

---

## 🛠 **SOC Analyst Responsibilities**

SOC Analysts use SIEM solutions to **monitor, investigate, and enhance network security**.

|**Responsibility**|**Description**|
|---|---|
|**Monitoring & Investigation**|Tracks alerts and analyzes **suspicious activities** in the SIEM platform.|
|**Identifying False Positives**|Determines whether an alert is **legitimate or a false alarm**.|
|**Tuning SIEM Rules**|Adjusts correlation rules to **reduce noise and improve accuracy**.|
|**Compliance & Reporting**|Generates reports to **meet security and regulatory compliance** requirements.|
|**Detecting Blind Spots**|Identifies **gaps in network visibility** and enhances log collection.|

🔹 **Example:**

- An alert is triggered for **high outbound traffic** from a server.
- The SOC analyst **investigates logs and network activity**.
- Finds it is a **scheduled data backup** (False Positive) → **Adjusts SIEM rules** to prevent future noise.

✅ **SOC analysts ensure SIEM functions effectively by filtering out false positives and improving rule accuracy.**

---

## **🎯 Summary**

✅ **SIEM provides correlation, real-time monitoring, and threat hunting capabilities.**  
✅ **It enhances security visibility across hosts, networks, and critical systems.**  
✅ **SOC analysts monitor alerts, investigate threats, and fine-tune SIEM rules.**  
✅ **SIEM plays a crucial role in detecting cyber threats and preventing security incidents.**

---
# 🛡 **5. SIEM Dashboards, Correlation Rules & Alert Investigation**

SIEM tools **ingest security-related logs** and analyze them for **suspicious activity** based on predefined **correlation rules**. When a rule is triggered, **an alert is raised**, and analysts investigate the incident.

---

## 📊 **SIEM Dashboards**

Dashboards provide **a visual summary of security events**, helping analysts **quickly identify threats and system health**.

### **🔹 Key Dashboard Components**

|**Component**|**Description**|
|---|---|
|**Alert Highlights**|Displays **critical security alerts** triggered by correlation rules.|
|**System Notifications**|Shows **important system updates and security warnings**.|
|**Health Alerts**|Monitors **SIEM system performance and log ingestion status**.|
|**Failed Login Attempts**|Lists users and IPs with **unsuccessful login attempts**.|
|**Event Ingestion Count**|Displays **the volume of logs collected** from different sources.|
|**Triggered Rules**|Shows **which security rules have been activated**.|
|**Top Domains Visited**|Lists **the most accessed external domains**, useful for detecting **malicious activity**.|

✅ **Dashboards help analysts quickly detect anomalies and prioritize investigations.**

---

## 🔄 **SIEM Correlation Rules**

**Correlation rules** define **conditions that trigger alerts** when suspicious activity is detected.

### **📌 Common Correlation Rule Examples**

|**Condition**|**Triggered Alert**|
|---|---|
|**5 failed login attempts within 10 seconds**|**Multiple Failed Login Attempts Detected**|
|**Successful login after multiple failed attempts**|**Potential Brute Force Attack**|
|**USB device connected (if restricted by policy)**|**Unauthorized USB Device Inserted**|
|**Outbound traffic exceeds 25 MB**|**Potential Data Exfiltration Attempt**|

✅ **These rules automate threat detection and reduce response time.**

---

## 🛠 **Creating Correlation Rules: Use Cases**

### **🔍 Use Case 1: Event Log Clearing Detection**

📌 **Attackers delete logs post-exploitation to erase their tracks.**

|**Condition**|**Action**|
|---|---|
|**Log Source = WinEventLog** **AND Event ID = 104**|**Trigger an Alert: Event Log Cleared**|

✅ **SIEM raises an alert when an attacker attempts to delete event logs.**

---

### **🔍 Use Case 2: Privilege Escalation Detection**

📌 **Attackers use `whoami` after privilege escalation to verify their new access level.**

|**Condition**|**Action**|
|---|---|
|**Log Source = WinEventLog** **AND Event ID = 4688** **AND NewProcessName contains `whoami`**|**Trigger an Alert: WHOAMI Command Execution Detected**|

✅ **SIEM detects privilege escalation attempts by monitoring process execution.**

---

## 🚨 **SIEM Alert Investigation Process**

When an alert is triggered, **SOC analysts investigate** to determine if it is a **False Positive** or **True Positive**.

### **📌 Steps in Alert Investigation**

1️⃣ **Examine the alert details** in the SIEM dashboard.  
2️⃣ **Analyze associated log events** to determine if the rule conditions were met.  
3️⃣ **Classify the alert** as:  
✔ **False Positive** – Rule requires tuning to prevent future false alarms.  
✔ **True Positive** – Perform further investigation.  
4️⃣ **Take appropriate action:**  
✔ Contact the **asset owner** to verify the activity.  
✔ **Isolate compromised systems** if malicious activity is confirmed.  
✔ **Block suspicious IPs** to prevent further access.

✅ **This structured process ensures effective threat detection and response.**

---

## **🎯 Summary**

✅ **SIEM Dashboards** provide real-time visibility into **security alerts, system health, and failed login attempts**.  
✅ **Correlation Rules** automate threat detection by monitoring **suspicious activity and triggering alerts**.  
✅ **Common rules include failed logins, log deletions, USB activity, and data exfiltration monitoring**.  
✅ **Alert investigation helps SOC analysts determine whether an alert is a True or False Positive**.  
✅ **When a True Positive is confirmed, actions include system isolation, blocking IPs, and further forensic analysis**.

---
