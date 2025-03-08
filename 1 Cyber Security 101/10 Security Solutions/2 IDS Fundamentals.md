# 🛡 **1. Intrusion Detection Systems (IDS): Monitoring Network Security**

While **firewalls** protect network perimeters by **filtering traffic**, they **do not detect** threats **after** a connection has been established. To monitor **suspicious activities inside a network**, organizations deploy **Intrusion Detection Systems (IDS)**.

---

## 🔍 **What is an Intrusion Detection System (IDS)?**

📌 **An IDS monitors network traffic for suspicious activities and alerts security administrators.**

✔ **Passive security measure** – It detects and reports threats but does not block them.  
✔ **Acts like a surveillance system** – Monitors **internal traffic** for abnormal activity.  
✔ **Helps detect attackers who bypassed firewalls** and are operating inside the network.

✅ **Example Analogy:**

- A **firewall** is a **gatekeeper** that checks visitors before entering a building.
- An **IDS** is like **surveillance cameras** that **monitor internal movements** to detect suspicious behavior.

---

## 📊 **Types of IDS**

IDS solutions are classified based on their **monitoring approach** and **deployment method**.

|**Type**|**Description**|**Use Case**|
|---|---|---|
|**Network-based IDS (NIDS)**|Monitors **network traffic** for suspicious activity.|Detects **malicious packets, unauthorized connections, and attacks.**|
|**Host-based IDS (HIDS)**|Monitors **system logs, file integrity, and user activity** on individual devices.|Detects **unauthorized changes to system files, malware, and privilege escalation.**|

✅ **Both NIDS & HIDS work together to provide complete security coverage.**

---

## 🛠 **IDS Detection Techniques**

IDS solutions use **two primary detection methods**:

|**Detection Method**|**Description**|**Example**|
|---|---|---|
|**Signature-Based Detection**|Matches traffic against a database of **known attack patterns**.|Detects **malware and known exploits using predefined signatures.**|
|**Anomaly-Based Detection**|Uses **behavior analysis** to detect deviations from normal activity.|Detects **new, unknown threats based on suspicious behavior.**|

✅ **Signature-based detection is fast but ineffective against new threats.**  
✅ **Anomaly-based detection can detect new threats but may trigger false positives.**

---

## 🚨 **How IDS Alerts Work**

When an IDS **detects suspicious activity**, it:  
✔ **Generates an alert** for security administrators.  
✔ **Logs event details** (source, destination, timestamp, detected threat).  
✔ **Does NOT block the attack** – It only **notifies** about the potential threat.

🔹 **Example Alert:**

```plaintext
[ALERT] Possible Unauthorized Access Attempt
Source IP: 192.168.1.100
Destination IP: 10.10.10.5
Detected Signature: Brute Force Attack on SSH
Action: Alert Sent to Security Team
```

✅ **Security teams analyze IDS alerts and respond accordingly.**

---

## **🎯 Summary**

✅ **Firewalls prevent unauthorized access, but IDS monitors internal network activity for threats.**  
✅ **IDS solutions do NOT block traffic** – They **only detect and alert** security teams.  
✅ **Types of IDS:** **Network-based (NIDS) monitors traffic, Host-based (HIDS) monitors system activity.**  
✅ **Detection Methods:** **Signature-based IDS detects known threats; Anomaly-based IDS detects new, unknown threats.**  
✅ **IDS alerts provide critical security insights** to detect threats **before they cause damage.**

---
# 🛡 **2. Intrusion Detection System (IDS) Deployment & Detection Modes**

An **Intrusion Detection System (IDS)** can be categorized based on **how it is deployed** and **how it detects threats**. Understanding these categories helps in choosing the **right IDS solution** for different network environments.

---

## 🔍 **IDS Deployment Modes**

📌 **IDS can be deployed at the host level or the network level, each serving different purposes.**

| **Deployment Type**          | **Description**                                                                                          | **Pros**                                                                                            | **Cons**                                                                                           |
| ---------------------------- | -------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| **Host-Based IDS (HIDS)**    | Installed **directly on individual hosts**, monitoring system logs, file integrity, and user activities. | ✔ Detects threats **specific to the host**.✔ Provides **detailed visibility** into host activities. | ❌ **Resource-intensive** (impacts system performance).❌ **Difficult to manage** on large networks. |
| **Network-Based IDS (NIDS)** | Monitors **network traffic** for suspicious activities and detects threats across multiple hosts.        | ✔ Covers the **entire network**.✔ Detects **network-wide threats**.                                 | ❌ Cannot detect **host-specific** threats.❌ **Encrypted traffic** can bypass detection.            |

✅ **HIDS provides in-depth monitoring for individual systems, while NIDS provides centralized network visibility.**

---

## 🔄 **IDS Detection Modes**

📌 **IDS solutions analyze traffic using different detection methods:**

|**Detection Mode**|**How It Works**|**Pros**|**Cons**|
|---|---|---|---|
|**Signature-Based IDS**|Compares traffic patterns against a **database of known attack signatures**.|✔ **Highly accurate** for known threats.✔ **Low false positives**.|❌ **Cannot detect zero-day attacks**.❌ Needs **frequent signature updates**.|
|**Anomaly-Based IDS**|Learns **normal system/network behavior** and detects deviations.|✔ Detects **unknown and zero-day attacks**.✔ Adapts to **new threats**.|❌ **High false positives** (marks unusual but legitimate activity as malicious).|
|**Hybrid IDS**|Combines **Signature-Based & Anomaly-Based detection** for improved security.|✔ Balances **accuracy and adaptability**.✔ Detects both **known and unknown** threats.|❌ Can still generate **false positives**.❌ **Resource-intensive** compared to single-method IDS.|

✅ **Signature-based IDS is fast and accurate but cannot detect new threats.**  
✅ **Anomaly-based IDS detects zero-day threats but may generate false positives.**  
✅ **Hybrid IDS combines both methods for better overall security.**

---

## 🚀 **Choosing the Right IDS for Your Network**

📌 **Factors to consider when selecting an IDS:**  
✔ **Threat Landscape** – Are zero-day threats a concern? **Use Anomaly-Based or Hybrid IDS.**  
✔ **Network Size** – Large networks benefit from **Network-Based IDS (NIDS).**  
✔ **System Performance** – **Host-Based IDS (HIDS)** consumes resources, so it should be used **strategically**.  
✔ **Response Time** – Signature-based IDS provides **faster detection** but lacks adaptability.

✅ **In the upcoming tasks, we will explore a signature-based IDS called Snort for hands-on threat detection.**

---

## **🎯 Summary**

✅ **IDS solutions are deployed as either Host-Based (HIDS) or Network-Based (NIDS).**  
✅ **HIDS monitors system logs and files, while NIDS monitors network traffic.**  
✅ **Signature-Based IDS detects known threats but cannot identify zero-day attacks.**  
✅ **Anomaly-Based IDS detects unknown threats but may produce false positives.**  
✅ **Hybrid IDS combines both methods for comprehensive threat detection.**  
✅ **Selecting the right IDS depends on network needs, performance constraints, and threat detection requirements.**

---
# 🛡 **3. Snort IDS: Overview & Operating Modes**

**Snort** is a widely used **open-source Intrusion Detection System (IDS)** that detects malicious network activity using **signature-based and anomaly-based detection techniques**. It allows security teams to **monitor traffic, log packets, and detect network intrusions**.

---

## 🔍 **Snort Rule-Based Detection**

📌 **Snort uses predefined rule files to identify attack patterns.**  
✔ Comes with **built-in rule files** that detect common threats.  
✔ Supports **custom rule creation** to define specific traffic detection policies.  
✔ **Can disable or modify built-in rules** to customize detection for specific environments.

✅ **Security teams can configure Snort to detect new attack vectors beyond default signatures.**

---

## ⚙ **Snort Operating Modes**

Snort operates in **three different modes**, depending on the use case.

| **Mode**                                           | **Description**                                                                                      | **Use Case**                                                                               |
| -------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------ |
| **Packet Sniffer Mode**                            | Reads and displays network packets **without analyzing them**.                                       | **Used for network monitoring and troubleshooting** (e.g., diagnosing performance issues). |
| **Packet Logging Mode**                            | Logs network traffic for later analysis, storing data in **PCAP files**.                             | **Used in forensic investigations** to analyze historical attack data.                     |
| **Network Intrusion Detection System (NIDS) Mode** | Monitors **real-time traffic**, applies detection rules, and **generates alerts** for known threats. | **Used for proactive threat detection and security monitoring**.                           |

✅ **Snort's NIDS mode is its primary IDS function, but other modes help with network diagnostics and investigations.**

---

## 🚀 **When to Use Each Snort Mode**

📌 **Packet Sniffer Mode:**  
✔ Useful for **observing live network traffic** without detection.  
✔ Helps troubleshoot **network performance issues**.  
✔ Outputs raw traffic **without triggering alerts**.

📌 **Packet Logging Mode:**  
✔ Captures **network traffic into log files** for later analysis.  
✔ Helps in **forensic investigations** after an incident occurs.  
✔ Stores logs in **PCAP format** for use with other security tools.

📌 **NIDS Mode (Intrusion Detection Mode):**  
✔ Provides **real-time threat detection**.  
✔ Matches network traffic against **attack signatures** and raises alerts.  
✔ The primary mode for **continuous network security monitoring**.

✅ **Choosing the right Snort mode depends on whether you need monitoring, logging, or real-time detection.**

---

## **🎯 Summary**

✅ **Snort is a powerful open-source IDS used for monitoring network security.**  
✅ **It uses predefined and custom rule files** to detect malicious activity.  
✅ **Snort operates in three modes: Sniffer Mode, Packet Logging Mode, and NIDS Mode.**  
✅ **Sniffer Mode helps diagnose network issues, Packet Logging Mode is used for forensics, and NIDS Mode is for real-time threat detection.**  
✅ **Snort is highly customizable, allowing security teams to modify detection rules for better network protection.**

---
# 🛡 **4. Snort IDS: Configuration, Rule Creation & Testing**

Snort is an **open-source IDS** that detects **network intrusions** by analyzing real-time and recorded traffic. It operates using **predefined and custom rules**, making it **highly configurable** for network security.

---

## 📌 **Configuring Snort**

📌 **Snort requires a valid network interface and rule configuration.**  
✔ By default, Snort only captures **traffic intended for the host**.  
✔ To monitor **entire network traffic**, enable **promiscuous mode** on the network interface.  
✔ Snort rule files are stored in **`/etc/snort/rules/`**.  
✔ The main configuration file is **`/etc/snort/snort.conf`**, where:

- Rule files are specified.
- The **network range** (`$HOME_NET`) is defined.

### 🔹 **Listing Snort Configuration Files**

```bash
ls /etc/snort
```

📌 **Example Output:**

```plaintext
classification.config  reference.config  snort.debian.conf
community-sid-msg.map  rules             threshold.conf
gen-msg.map            snort.conf        unicode.map
```

✅ **Snort rules and configurations are managed in this directory.**

---

## 🛠 **Understanding Snort Rule Format**

A **Snort rule** consists of **traffic parameters** and **detection metadata**.

### **🔹 Example Snort Rule: ICMP Detection**

```plaintext
alert icmp any any -> $HOME_NET any (msg:"Ping Detected"; sid:10001; rev:1;)
```

### **🔍 Breakdown of Rule Components**

|**Component**|**Description**|
|---|---|
|**Action**|`alert` – Triggers an alert when a rule condition is met.|
|**Protocol**|`icmp` – Monitors ICMP traffic (e.g., ping requests).|
|**Source IP**|`any` – Rule applies to any source address.|
|**Source Port**|`any` – Rule applies to any source port.|
|**Destination IP**|`$HOME_NET` – The rule applies to the defined **home network**.|
|**Destination Port**|`any` – Traffic to any port is checked.|
|**Message (msg)**|`"Ping Detected"` – Alert message displayed when the rule is triggered.|
|**Signature ID (sid)**|`10001` – Unique identifier for the rule.|
|**Revision Number (rev)**|`1` – Tracks rule updates.|

✅ **Rules can be customized to detect specific network activities.**

---

## ✍ **Creating a Custom Snort Rule**

### **🔹 Editing `local.rules` to Add a New Rule**

1️⃣ Open Snort's local rule file in a text editor:

```bash
sudo nano /etc/snort/rules/local.rules
```

2️⃣ **Add the following rule to detect loopback pings:**

```plaintext
alert icmp any any -> 127.0.0.1 any (msg:"Loopback Ping Detected"; sid:10003; rev:1;)
```

3️⃣ **Save & exit:**

- Press `CTRL + X`, then `Y`, then `ENTER`.

✅ **This rule triggers an alert whenever the host is pinged on `127.0.0.1`.**

---

## 🚀 **Testing the Snort Rule**

### **🔹 Starting Snort in IDS Mode**

Run Snort with **console alerts enabled**:

```bash
sudo snort -q -l /var/log/snort -i lo -A console -c /etc/snort/snort.conf
```

📌 **Options Explained:**  
✔ `-q` → Runs Snort in quiet mode.  
✔ `-l /var/log/snort` → Logs alerts in Snort’s log directory.  
✔ `-i lo` → Monitors the loopback interface (`lo`).  
✔ `-A console` → Displays alerts in the terminal.  
✔ `-c /etc/snort/snort.conf` → Specifies Snort’s configuration file.

✅ **Snort is now actively monitoring for intrusions.**

---

### **🔹 Triggering the Rule with a Ping Command**

Run a **ping command to localhost**:

```bash
ping 127.0.0.1
```

📌 **Expected Snort Alert:**

```plaintext
07/24-10:46:52.401504  [**] [1:10003:1] Loopback Ping Detected [**] [Priority: 0] {ICMP} 127.0.0.1 -> 127.0.0.1
07/24-10:46:53.406552  [**] [1:10003:1] Loopback Ping Detected [**] [Priority: 0] {ICMP} 127.0.0.1 -> 127.0.0.1
```

✅ **The custom Snort rule successfully detects ICMP (ping) traffic.**

---

## 📂 **Running Snort on PCAP Files (Forensic Analysis)**

📌 **Snort can analyze historical traffic stored in PCAP files.**

### **🔹 Running Snort on a PCAP File**

```bash
sudo snort -q -l /var/log/snort -r Task.pcap -A console -c /etc/snort/snort.conf
```

📌 **Options Explained:**  
✔ `-r Task.pcap` → Reads from a PCAP file instead of live traffic.  
✔ `-c /etc/snort/snort.conf` → Uses Snort’s configuration for rule matching.

✅ **This mode is useful for forensic investigations and offline threat analysis.**

---

## **🎯 Summary**

✅ **Snort is a powerful open-source IDS used for real-time threat detection.**  
✅ **Snort rules define actions, protocols, source/destination IPs, and alert messages.**  
✅ **Custom rules can be added to detect specific network activities.**  
✅ **Snort operates in real-time mode for live detection and in PCAP mode for forensic analysis.**  
✅ **Running Snort on a monitored interface (e.g., loopback) ensures alerts trigger as expected.**