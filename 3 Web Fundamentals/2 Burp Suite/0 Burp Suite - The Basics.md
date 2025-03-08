# 📚 **1. Introduction to Burp Suite**

**Burp Suite** is a **Java-based framework** designed for **web application penetration testing**. It has become the **industry-standard tool** for security assessments of **web and mobile applications**, including **APIs**.

---

## 🏛 **What is Burp Suite?**

Burp Suite acts as a **proxy** between a browser and a web server, allowing security testers to: ✔ **Capture and analyze HTTP/HTTPS traffic**  
✔ **Modify requests and responses** before they reach the server or browser  
✔ **Route intercepted requests** to different Burp Suite tools for deeper testing

By intercepting requests, **Burp Suite enables manual web application security testing**, making it an **essential tool for penetration testers**.

---

## 🔹 **Editions of Burp Suite**

Burp Suite is available in **three different editions**:

|Edition|Features|Availability|
|---|---|---|
|**Community Edition**|Basic interception, manual testing|Free|
|**Professional Edition**|Automated scanner, fuzzer, API integration, report generation|Paid License|
|**Enterprise Edition**|Continuous automated scanning|Paid License|

---

## **1️⃣ Burp Suite Community Edition (Free)**

This is the **freely available version** and is commonly used for **manual penetration testing**.

✔ **Intercept and modify requests & responses**  
✔ **Basic proxy, repeater, intruder (rate-limited), decoder**  
✔ **Essential for web security learning**

Since **Professional and Enterprise editions require licensing**, we will focus on **Burp Suite Community Edition**.

---

## **2️⃣ Burp Suite Professional Edition**

Burp Suite **Professional** is a **powerful version** designed for **advanced penetration testers**.

### **🔹 Key Features**

✔ **Automated vulnerability scanner**  
✔ **Unrestricted fuzzer and brute-forcer** (no rate limits)  
✔ **Ability to save projects & generate reports**  
✔ **Built-in API for external tool integration**  
✔ **Support for adding custom extensions**  
✔ **Access to Burp Suite Collaborator** (for external interactions testing)

💡 **Why Use It?**  
Burp Suite Professional is **widely used by security professionals** for its **advanced scanning, automation, and integration capabilities**.

---

## **3️⃣ Burp Suite Enterprise Edition**

Burp Suite **Enterprise** is designed for **continuous vulnerability scanning** in a corporate environment.

### **🔹 Key Features**

✔ **Automated scheduled web application scanning**  
✔ **Runs on a dedicated server**  
✔ **Works similarly to Nessus for infrastructure scanning**  
✔ **Ideal for DevSecOps and security teams**

💡 **Why Use It?**  
Unlike the **manual testing** capabilities of Community & Professional editions, **Enterprise Edition** is built for **ongoing security monitoring**.

---

## **📌 Summary of Burp Suite Editions**

|Edition|Best For|Key Features|
|---|---|---|
|**Community**|Beginners, manual testing|Free, limited features, basic proxy, manual tools|
|**Professional**|Security professionals|Automated scanning, unrestricted brute-forcing, API integration|
|**Enterprise**|Organizations|Continuous security scanning, enterprise-scale automation|

---

🚀 **Next Step** → Learn about **Burp Suite’s core tools & setup process!** 🔍

---
# 📚 **2 . Core Features of Burp Suite Community Edition**

Although **Burp Suite Community Edition** has a more limited feature set compared to the **Professional Edition**, it still provides an impressive array of tools that are **highly valuable for web application testing**.

---

## 🏛 **Key Features of Burp Suite Community Edition**

|Tool|Purpose|
|---|---|
|**Proxy**|Intercept & modify HTTP/HTTPS requests & responses.|
|**Repeater**|Resend modified requests for manual testing.|
|**Intruder**|Perform brute-force & fuzzing attacks (rate-limited).|
|**Decoder**|Encode & decode captured data.|
|**Comparer**|Compare differences between two data sets.|
|**Sequencer**|Analyze randomness in tokens (e.g., session cookies).|

---

## 🔹 **1️⃣ Proxy**

The **Burp Proxy** is the **most important feature** in Burp Suite.

✔ **Intercepts & modifies HTTP/HTTPS requests & responses**  
✔ Allows testers to **manipulate requests before they reach the server**  
✔ **Essential for manual security testing**

📌 **Use Case:**

- **Modify request parameters (e.g., test for SQL Injection)**
- **Analyze responses for security misconfigurations**

---

## 🔹 **2️⃣ Repeater**

The **Repeater tool** allows security testers to **capture, modify, and resend HTTP requests**.

✔ **Manually edit and send requests multiple times**  
✔ **Helpful for testing vulnerabilities like SQL Injection (SQLi) & XSS**

📌 **Use Case:**

- **Refining payloads** for SQL Injection attacks
- **Modifying API requests** to test different input combinations

---

## 🔹 **3️⃣ Intruder**

Although **rate-limited** in Burp Suite Community, **Intruder** allows for:

✔ **Automated brute-force attacks**  
✔ **Fuzzing web application endpoints**  
✔ **Enumerating usernames, passwords, or parameters**

📌 **Use Case:**

- **Brute-forcing login credentials**
- **Testing for response-based vulnerabilities (e.g., hidden directories, parameter fuzzing)**

---

## 🔹 **4️⃣ Decoder**

The **Decoder tool** is used to **encode & decode** captured data.

✔ **Supports multiple encoding formats** (Base64, URL encoding, HTML encoding, etc.)  
✔ **Useful for analyzing obfuscated or encoded data**

📌 **Use Case:**

- **Decoding Base64-encoded credentials**
- **Encoding payloads before sending them to a target**

---

## 🔹 **5️⃣ Comparer**

The **Comparer tool** allows testers to **compare two sets of data** at a **word or byte level**.

✔ **Helps identify small changes in responses**  
✔ **Useful when comparing HTTP responses to different inputs**

📌 **Use Case:**

- **Comparing responses between valid & invalid login attempts**
- **Identifying subtle changes in HTTP headers during attack simulations**

---

## 🔹 **6️⃣ Sequencer**

The **Sequencer tool** is used to **analyze the randomness** of tokens such as:

✔ **Session cookies**  
✔ **CSRF tokens**  
✔ **API keys & other pseudo-random values**

📌 **Use Case:**

- **Checking if session tokens are predictable**
- **Assessing the security of CSRF tokens**

---

## 🔹 **7️⃣ Burp Suite Extender & BApp Store**

Beyond the built-in tools, Burp Suite allows **custom extensions** to **extend functionality**.

✔ **Extensions can be written in Java, Python (Jython), or Ruby (JRuby)**  
✔ **The BApp Store provides third-party Burp Suite plugins**

📌 **Example Extension:**

- **Logger++** → Extends the built-in logging capabilities of Burp Suite

💡 **Some extensions require Burp Suite Professional, but many are available in Community Edition**.

---

## **📌 Summary of Burp Suite Community Features**

|Feature|Purpose|
|---|---|
|**Proxy**|Captures & modifies HTTP requests.|
|**Repeater**|Resends modified requests for manual testing.|
|**Intruder**|Brute-forcing & fuzzing (rate-limited).|
|**Decoder**|Encodes/decodes data.|
|**Comparer**|Compares response differences.|
|**Sequencer**|Analyzes randomness in tokens.|
|**Extender & BApp Store**|Allows installation of additional extensions.|

---

🚀 **Next Step** → Learn how to **set up and configure Burp Suite for testing!** 🔍

---
# 📚 **3. Installing Burp Suite on Different Platforms**

**Burp Suite** is an essential tool for **web and mobile application security assessments, pentesting, bug bounty hunting, and even debugging web apps**.

💡 **Note:** If you're using **AttackBox**, Burp Suite is already installed, so you can skip this step.

---

## 🏛 **Downloading Burp Suite**

To install Burp Suite, download the **latest version** from the official **[PortSwigger download page](https://portswigger.net/burp/community-download)**.

|Platform|Installation Method|
|---|---|
|**Kali Linux**|**Pre-installed** (install via apt if missing)|
|**Linux, macOS, Windows**|Download from **PortSwigger**|

📌 **For Kali Linux:**  
Burp Suite **comes pre-installed** in Kali Linux. If missing, install it using:

```bash
sudo apt update && sudo apt install burpsuite -y
```

📌 **For Windows, macOS, and Linux:**

1. Visit the **[Burp Suite Downloads](https://portswigger.net/burp/community-download)** page.
2. Select **your operating system**.
3. Choose **Burp Suite Community Edition**.
4. Click **Download**.

---

## 🔹 **Installing Burp Suite**

Once downloaded, install Burp Suite using the appropriate method for your OS.

### **📌 Windows Installation**

1. Run the **installer (`.exe`) file**.
2. Follow the **installation wizard**.
3. Accept the **default settings** (or modify as needed).
4. Click **Finish** and launch Burp Suite.

---

### **📌 Linux Installation**

1. **Run the installation script**:
    
    ```bash
    chmod +x BurpSuiteCommunity.sh
    ./BurpSuiteCommunity.sh
    ```
    
    OR, install using `sudo`:
    
    ```bash
    sudo ./BurpSuiteCommunity.sh
    ```
    
2. If installed **without sudo**, Burp Suite will be placed in:
    
    ```bash
    ~/BurpSuiteCommunity/BurpSuiteCommunity
    ```
    
    📌 **It won’t be added to your PATH**, so you must launch it manually.
    

---

### **📌 macOS Installation**

1. Open the **DMG file**.
2. Drag and drop **Burp Suite** into the **Applications folder**.
3. Open **Burp Suite** from Launchpad.
4. If macOS blocks the app, go to **System Preferences → Security & Privacy → Allow Burp Suite**.

---

## 🚀 **Launching Burp Suite**

After installation, launch Burp Suite:

- **Windows & macOS** → Open **Burp Suite Community Edition** from the applications menu.
- **Linux** → Run Burp Suite from the terminal:
    
    ```bash
    ~/BurpSuiteCommunity/BurpSuiteCommunity
    ```
    

---

## **📌 Summary of Installation Steps**

|OS|Installation Steps|
|---|---|
|**Kali Linux**|Comes **pre-installed**; install via `apt` if missing.|
|**Windows**|Download `.exe`, run installer, follow setup wizard.|
|**Linux**|Run `.sh` script (`sudo` optional), or install in home directory.|
|**macOS**|Download `.dmg`, drag to Applications, allow security permissions.|

---

🚀 **Next Step** → Learn how to **set up and configure Burp Suite for testing!** 🔍

---
# 📚 4. Launching & Navigating Burp Suite Community Edition**

Burp Suite **Community Edition** is pre-installed in the **AttackBox**. If you are using **AttackBox**, you can launch Burp Suite **directly**.

✔ **If using AttackBox** → Click the **"Start AttackBox"** button at the top of the page.  
✔ **If using a local installation** → Open **Burp Suite Community Edition** from your applications menu.

---

## 🔹 **1️⃣ Initial Setup & Project Selection**

When launching Burp Suite for the first time:

1️⃣ **Accept the Terms & Conditions**.  
2️⃣ **Select a Project Type** → In Burp Suite Community Edition, only the default **temporary project** is available. Click **Next**.  
3️⃣ **Configuration Settings** → Keep the **default settings** and click **Start Burp**.

---

## 🔹 **2️⃣ Burp Suite Training Screen**

Upon first use, Burp Suite may display **training materials**.

✔ **Highly recommended** to go through these materials.  
✔ If not shown, you will be **taken directly to the Burp Dashboard**.

---

## 🏛 **3️⃣ Understanding the Burp Suite Dashboard**

The **Burp Dashboard** consists of **four quadrants**, labeled **counterclockwise** from the **top-left**.

|Quadrant|Description|
|---|---|
|**Tasks**|Defines background tasks Burp Suite will perform. In **Community Edition**, only "Live Passive Crawl" is enabled.|
|**Event Log**|Logs system events, proxy activity, and connection details.|
|**Issue Activity**|(Only in Professional Edition) Displays **detected vulnerabilities**, ranked by severity.|
|**Advisory**|Provides **detailed information** on identified vulnerabilities (Professional Edition only).|

💡 **Burp Suite Community Edition lacks the automated scanning features of Professional Edition**, so **Issue Activity and Advisory sections may be empty**.

---

## 🔹 **4️⃣ Help Icons & Learning Burp Suite**

Throughout Burp Suite, **help icons (`?`)** are available.

✔ Clicking these **opens a relevant help window**.  
✔ Use them for **quick guidance** on specific features.

📌 **Pro Tip:**  
Familiarizing yourself with Burp Suite **takes time**, but **exploring different tabs and features will build your understanding**.

---

## **📌 Summary of Burp Suite Startup & Dashboard**

|Step|Action|
|---|---|
|**Launch Burp Suite**|Open via **AttackBox** or local installation.|
|**Project Selection**|Choose **Temporary Project**, click **Next**.|
|**Configuration**|Keep **default settings**, click **Start Burp**.|
|**Dashboard Sections**|Tasks, Event Log, Issue Activity (Pro), Advisory (Pro).|
|**Help Icons (`?`)**|Use them for quick guidance on features.|

---

🚀 **Next Step** → Learn how to **configure Burp Suite for testing web applications!** 🔍

---
# 📚 **5. Navigating Burp Suite: Modules, Sub-Tabs & Shortcuts**

Burp Suite's **navigation system** consists of **two main menu bars**:

1. **Module Selection Bar** → Switch between major tools/modules.
2. **Sub-Tab Menu Bar** → Displays options specific to the selected module.

💡 **Efficient navigation is key to using Burp Suite effectively!**

---

## 🏛 **1️⃣ Module Selection**

The **top row** of the menu bar allows you to **switch between Burp Suite’s modules**.

✔ **Click a module** to open its corresponding tools.  
✔ Example: Selecting **Burp Proxy** opens the **Proxy sub-tabs**.

📌 **Main Modules in Burp Suite:**

|Module|Purpose|
|---|---|
|**Dashboard**|Displays background tasks & logging.|
|**Target**|Maps and analyzes the structure of web applications.|
|**Proxy**|Intercepts and modifies HTTP/HTTPS traffic.|
|**Intruder**|Automates attack payloads (e.g., brute-force, fuzzing).|
|**Repeater**|Allows manual modification and resending of requests.|

---

## 🔹 **2️⃣ Sub-Tabs (Within Modules)**

When selecting a module, **sub-tabs** appear below the main menu bar.

✔ **Each module has unique sub-tabs** for additional settings.  
✔ Example: In **Burp Proxy**, the **Intercept sub-tab** is used to capture requests.

📌 **Example of Module & Sub-Tabs:**

|Module|Common Sub-Tabs|
|---|---|
|**Proxy**|Intercept, HTTP History, WebSockets History, Options|
|**Intruder**|Positions, Payloads, Options|
|**Repeater**|Request, Response|

---

## 🔹 **3️⃣ Detaching Tabs for Multi-Window Viewing**

Burp Suite allows **detaching tabs** into **separate windows**.

### **📌 How to Detach a Tab**

1. Click on the **"Window"** menu (above the **Module Selection** bar).
2. Select **"Detach"** → The tab will open in a separate window.
3. To **reattach**, go to **"Window"** and select **"Reattach"**.

💡 **Useful for multitasking** (e.g., viewing Proxy & Repeater simultaneously).

---

## 🔹 **4️⃣ Keyboard Shortcuts for Faster Navigation**

Burp Suite provides **default keyboard shortcuts** for quick access to key tabs.

|Shortcut|Tab|
|---|---|
|**Ctrl + Shift + D**|Dashboard|
|**Ctrl + Shift + T**|Target|
|**Ctrl + Shift + P**|Proxy|
|**Ctrl + Shift + I**|Intruder|
|**Ctrl + Shift + R**|Repeater|

💡 **Using shortcuts saves time** when switching between tools!

---

## **📌 Summary of Burp Suite Navigation**

|Feature|Purpose|
|---|---|
|**Module Selection Bar**|Switch between Burp Suite’s core tools.|
|**Sub-Tabs**|Access module-specific settings.|
|**Detaching Tabs**|View multiple windows for better multitasking.|
|**Keyboard Shortcuts**|Quickly access key Burp Suite tools.|

---

🚀 **Next Step** → Learn how to **configure Burp Suite for intercepting traffic!** 🔍

---
# 📚 6. Configuring Burp Suite: Global & Project Settings**

Before diving into **Burp Proxy**, it's important to understand the **configuration options available** in Burp Suite.

Burp Suite provides **two types of settings**:

✅ **Global Settings (User Settings)** → Applied **every time** Burp Suite starts.  
✅ **Project Settings** → Applied **only for the current session** (not saved in Community Edition).

---

## 🏛 **1️⃣ Global Settings (User Settings)**

✔ **Affect the entire Burp Suite installation**.  
✔ **Persist across sessions** (applied every time Burp starts).  
✔ Used for **proxy configurations, logging, network settings, and UI preferences**.

📌 **Example:** Configuring **default proxy settings** for every session.

---

## 🔹 **2️⃣ Project Settings**

✔ **Specific to the current project** (session-based).  
✔ **Not saved** in **Community Edition** (lost after closing Burp).  
✔ Used for **temporary configurations like scope settings or attack configurations**.

📌 **Example:** Customizing **target scope** for a specific penetration test.

---

## 🔹 **3️⃣ Accessing Burp Suite Settings**

To access the settings window:

1️⃣ Click on the **Settings** button in the **top navigation bar**.  
2️⃣ The **Settings Window** will open, displaying different configuration categories.

📌 **Navigating the Settings Menu**

|Option|Purpose|
|---|---|
|**Search**|Quickly find settings using keywords.|
|**Type Filter**|Toggle between **User** and **Project** settings.|
|**User Settings**|Configure global settings that persist across sessions.|
|**Project Settings**|Configure temporary settings for the current session.|
|**Categories**|Browse settings based on tool-specific categories.|

---

## 🔹 **4️⃣ Shortcut to Tool-Specific Settings**

Many tools in Burp Suite provide **quick access buttons** to their settings.

✔ **Example:** In the **Proxy module**, clicking **"Proxy Settings"** will **directly open** the Proxy configuration section.

💡 **Pro Tip:** Use this feature to **quickly adjust configurations** for different tools **without manually navigating through the settings menu**.

---

## 🔹 **5️⃣ Using the Settings Search Feature**

Burp Suite includes a **search bar** in the settings window.

✔ **Use keywords** to find settings quickly.  
✔ **Saves time** when configuring Burp Suite for specific testing needs.

📌 **Example Searches:**

- **"proxy"** → Quickly locate **Proxy settings**.
- **"logging"** → Find **logging preferences**.
- **"scope"** → Jump to **target scope settings**.

---

## **📌 Summary of Burp Suite Settings**

| Setting Type                        | Purpose                                                                         |
| ----------------------------------- | ------------------------------------------------------------------------------- |
| **Global Settings (User Settings)** | Applied every session, persist after closing Burp.                              |
| **Project Settings**                | Temporary, apply only to the current session (not saved in Community Edition).  |
| **Search Feature**                  | Helps quickly find settings using keywords.                                     |
| **Tool-Specific Shortcuts**         | Opens relevant settings directly from a Burp Suite tool (e.g., Proxy Settings). |

---

🚀 **Next Step** → Learn how to **configure Burp Proxy for intercepting HTTP/HTTPS traffic!** 🔍

---
# 📚 **7. Understanding Burp Proxy: Capturing & Manipulating Requests**

The **Burp Proxy** is a **core component** of Burp Suite, allowing security testers to **capture, analyze, and manipulate HTTP/HTTPS traffic** between the browser and a target web server.

✔ **Intercepts web traffic** for manual testing.  
✔ **Logs and stores requests/responses** for analysis.  
✔ **Supports WebSockets** for advanced application testing.

---

## 🏛 **1️⃣ Key Features of Burp Proxy**

|Feature|Description|
|---|---|
|**Intercepting Requests**|Holds requests before they reach the target, allowing modification.|
|**Logging Requests**|Captures all traffic (even when interception is off) for later analysis.|
|**WebSocket Support**|Monitors WebSocket communications in real-time.|
|**Request History**|Stores requests & responses for retrospective analysis.|

---

## 🔹 **2️⃣ Intercepting Requests**

✔ **Requests made through Burp Proxy** are **held back** before reaching the target.  
✔ **Captured requests appear in the "Proxy" tab** → Options include:

- **Forward** → Sends the request to the server.
- **Drop** → Cancels the request.
- **Edit & Resend** → Modify parameters before forwarding.
- **Send to Other Tools** → Forward requests to **Repeater, Intruder, or Decoder**.

📌 **Turning Intercept On/Off**

- Click the **"Intercept is on"** button to **toggle interception**.
- **When off**, traffic flows **without interruption** (still logged).

---

## 🔹 **3️⃣ Logging & WebSocket Support**

Burp Suite **automatically logs** all requests, even when interception is off.

✔ **Captured HTTP traffic** is stored in:

- **HTTP History** → View all logged requests & responses.
- **WebSockets History** → Capture **WebSocket** messages for analysis.

📌 **Why This Matters?**

- **Analyze previous traffic for vulnerabilities.**
- **Reconstruct attack sequences.**
- **Identify patterns in API requests.**

---

## 🔹 **4️⃣ Accessing Proxy-Specific Options**

Burp Proxy **has extensive configuration options** to enhance functionality.

📌 To access: 1️⃣ Click the **"Proxy settings"** button.  
2️⃣ Modify **interception rules, match & replace settings, and logging preferences**.

---

## 🔹 **5️⃣ Notable Proxy Features**

|Feature|Description|
|---|---|
|**Response Interception**|By default, Burp **does not intercept responses**. Enable this in settings.|
|**Match & Replace**|Use **regex-based rules** to dynamically modify requests/responses (e.g., changing user-agent, cookies, or headers).|

📌 **Example: Modifying User-Agent**

- Navigate to **Proxy → Match & Replace**.
- Add a rule to **change the User-Agent** for all outgoing requests.

---

## **📌 Summary of Burp Proxy**

|Feature|Purpose|
|---|---|
|**Intercept Requests**|Modify or analyze HTTP traffic before it reaches the server.|
|**Log Traffic**|Store requests & responses for later analysis.|
|**WebSocket Support**|Capture real-time WebSocket messages.|
|**HTTP History**|Review past requests & send them to other tools.|
|**Proxy Settings**|Customize interception, match & replace rules, and logging options.|

---

🚀 **Next Step** → Learn how to **configure Burp Proxy with a browser for effective interception!** 🔍

---
# 📚 **8. Configuring Burp Suite Proxy with Firefox & FoxyProxy**

To use **Burp Suite Proxy**, we need to configure our **web browser** to route traffic through Burp Suite. In this guide, we will configure **Firefox** using the **FoxyProxy** extension.

💡 **Note:** If using the **TryHackMe AttackBox**, FoxyProxy is **pre-installed**.

---

## 🏛 **1️⃣ Installing FoxyProxy in Firefox**

If FoxyProxy is not installed, follow these steps:

1️⃣ **Download & Install** [FoxyProxy Basic](https://addons.mozilla.org/en-US/firefox/addon/foxyproxy-basic/).  
2️⃣ After installation, a **FoxyProxy icon** will appear at the **top-right** of Firefox.

---

## 🔹 **2️⃣ Configuring Burp Proxy in FoxyProxy**

1️⃣ **Click the FoxyProxy icon** in Firefox.  
2️⃣ Select **Options** → This opens the FoxyProxy settings page.  
3️⃣ Click **Add** to create a new proxy configuration.

---

## 🔹 **3️⃣ Adding Burp Proxy Details**

On the **Add Proxy** page, enter the following details:

|Field|Value|
|---|---|
|**Title**|Burp (or any preferred name)|
|**Proxy IP**|`127.0.0.1`|
|**Port**|`8080`|

📌 Click **Save** to store the proxy configuration.

---

## 🔹 **4️⃣ Activating the Burp Proxy Configuration**

1️⃣ Click the **FoxyProxy icon** in Firefox.  
2️⃣ Select the **Burp Proxy configuration**.  
3️⃣ This will **redirect browser traffic** through **127.0.0.1:8080**.  
4️⃣ Ensure **Burp Suite is running** before making requests.

---

## 🔹 **5️⃣ Enabling Proxy Intercept in Burp Suite**

1️⃣ Open **Burp Suite**.  
2️⃣ Navigate to the **Proxy** tab.  
3️⃣ Ensure that **Intercept is ON** (click **"Intercept is off"** to turn it on if needed).

---

## 🔹 **6️⃣ Testing the Proxy**

1️⃣ Open Firefox and visit:

```plaintext
http://MACHINE_IP/
```

2️⃣ Your **browser will hang** because Burp Proxy is intercepting the request. 3️⃣ In **Burp Suite → Proxy tab**, the **HTTP request will appear**.

✅ **Congratulations! You've intercepted your first request.**

---

## 🔹 **7️⃣ Important Considerations**

✔ **If Intercept is ON**, your browser **will not load pages** until you manually **forward or drop** requests.  
✔ **To restore normal browsing**, either:

- **Turn OFF intercept** (`Intercept is off` in Burp Proxy).
- **Disable the FoxyProxy Burp configuration** in Firefox.  
    ✔ **Right-clicking a request in Burp** provides options such as:
- **Forward** → Sends the request to the server.
- **Drop** → Cancels the request.
- **Send to Other Tools** → Forward to **Repeater, Intruder, or Decoder**.

---

## **📌 Summary of Burp Proxy Setup**

|Step|Action|
|---|---|
|**Install FoxyProxy**|Download & install FoxyProxy for Firefox.|
|**Add Proxy Configuration**|Set IP: `127.0.0.1`, Port: `8080`.|
|**Enable Proxy**|Select Burp Proxy in FoxyProxy.|
|**Enable Intercept**|Ensure **Intercept is ON** in Burp Suite.|
|**Test Proxy**|Visit a website & intercept traffic.|

---

🚀 **Next Step** → Learn how to **analyze & manipulate intercepted requests in Burp Suite!** 🔍

---
# 📚 **9. The Target Tab in Burp Suite: Scoping & Mapping Web Applications**

The **Target tab** in Burp Suite provides **more than just scoping control**. It consists of **three sub-tabs** that assist in **mapping, analyzing, and refining** a web application during penetration testing.

---

## 🏛 **1️⃣ Target Tab Sub-Tabs**

|Sub-Tab|Purpose|
|---|---|
|**Site Map**|Maps out the target application in a **tree structure**.|
|**Issue Definitions**|Provides a **list of web vulnerabilities** for reference.|
|**Scope Settings**|Defines the **in-scope and out-of-scope targets**.|

---

## 🔹 **2️⃣ Site Map: Visualizing the Target**

✔ **Automatically maps web applications** by recording visited pages.  
✔ **Organizes the target into a tree structure**.  
✔ **Captures API endpoints** (useful for API enumeration).  
✔ **In Burp Professional**, includes **automated crawling & link discovery**.

📌 **Use Case:**

- **Browse the web application normally** while Burp Suite is active.
- The **Site Map will automatically populate** with discovered endpoints.

---

## 🔹 **3️⃣ Issue Definitions: Web Vulnerability Reference**

✔ **List of all vulnerabilities Burp Scanner looks for** (even in Community Edition).  
✔ Includes **descriptions, severity levels, and references**.  
✔ Helps in **writing reports** or **understanding identified vulnerabilities**.

📌 **Use Case:**

- Refer to **Issue Definitions** to **describe a vulnerability manually discovered**.
- **Understand different web security issues** during testing.

---

## 🔹 **4️⃣ Scope Settings: Controlling the Testing Scope**

✔ Defines **in-scope and out-of-scope domains/IPs**.  
✔ **Avoids capturing unnecessary traffic** (e.g., third-party services).  
✔ Helps in **targeted web application testing**.

📌 **Configuring Scope:** 1️⃣ Open **Target → Scope**.  
2️⃣ Click **"Add"** to include a domain/IP to the scope.  
3️⃣ Use **"Exclude"** to ignore unwanted traffic.

💡 **Best Practice:** Always **define the scope before testing** to avoid unnecessary or unauthorized testing.

---

## **📌 Summary of the Target Tab**

|Feature|Purpose|
|---|---|
|**Site Map**|Automatically maps and organizes the web application structure.|
|**Issue Definitions**|Provides a reference list of web vulnerabilities.|
|**Scope Settings**|Defines in-scope and out-of-scope targets for testing.|

---

🚀 **Next Step** → Learn how to **use Burp Suite’s HTTP history & request analysis features!** 🔍

---
# 📚 10. Using Burp Suite’s Built-in Browser**

Burp Suite includes a **built-in Chromium browser** that is **pre-configured** to use the **Burp Proxy** without requiring manual modifications.

✔ **No need to configure FoxyProxy or system proxy settings**.  
✔ **Traffic from this browser is automatically routed through Burp Suite**.

---

## 🏛 **1️⃣ Launching the Burp Browser**

1️⃣ Open **Burp Suite**.  
2️⃣ Navigate to the **Proxy** tab.  
3️⃣ Click the **"Open Browser"** button.  
4️⃣ A **Chromium-based browser** will launch, with all requests automatically routed through Burp Proxy.

---

## 🔹 **2️⃣ Configuring Burp Browser Settings**

Burp Browser settings can be **customized** in the **Project Options** and **User Options**.

📌 **Explore settings under:**

- **Settings → Tools → Burp’s Browser**
- Adjust configurations based on **security and usability preferences**.

---

## 🔹 **3️⃣ Running Burp Browser as Root on Linux (Fixing Errors)**

If you are running **Burp Suite as root on Linux** (e.g., **AttackBox**), you may encounter an error when launching Burp Browser due to **sandboxing restrictions**.

### **Fixing the Issue**

✔ **Smart Option (Recommended)**

- Create a **new low-privilege user**.
- Run Burp Suite under this **non-root account**.

✔ **Easy Option (Less Secure)**  
1️⃣ Open **Burp Suite Settings**.  
2️⃣ Navigate to **Tools → Burp’s Browser**.  
3️⃣ **Enable**:

```plaintext
Allow Burp’s browser to run without a sandbox.
```

📌 **⚠ Security Risk:**

- This option is **disabled by default** for security reasons.
- Running without a sandbox **could expose your system** if the browser is compromised.
- In **AttackBox**, this risk is minimal, but **use with caution** in other environments.

---

## **📌 Summary of Burp Browser**

|Feature|Purpose|
|---|---|
|**Built-in Chromium Browser**|Pre-configured to route traffic through Burp Proxy.|
|**One-Click Start**|No need for FoxyProxy or manual configurations.|
|**Configurable in Settings**|Modify options under **Tools → Burp’s Browser**.|
|**Linux Root User Fix**|Either run Burp as a **non-root user** or **disable the sandbox**.|

---

🚀 **Next Step** → Learn how to **analyze and manipulate intercepted requests in Burp Suite!** 🔍

---
# 📚 **11. Scoping in Burp Suite: Controlling Target Traffic**

One of the most **critical aspects** of using **Burp Proxy** is **scoping**. Without defining a **proper scope**, Burp Suite will capture and log **all traffic**, making it overwhelming and **difficult to focus** on the target application.

✔ **Scoping helps restrict traffic capture to only relevant web applications.**  
✔ **Prevents logging unnecessary or unrelated requests.**

---

## 🏛 **1️⃣ Why Use Scoping in Burp Suite?**

✔ **Avoids excessive logging** of unrelated traffic.  
✔ **Keeps the request history manageable.**  
✔ **Focuses only on the web application(s) under test.**  
✔ **Prevents intercepting irrelevant client requests.**

---

## 🔹 **2️⃣ Adding a Target to Scope**

1️⃣ Navigate to the **Target** tab.  
2️⃣ Find your **target domain/IP** in the **Site Map** (left panel).  
3️⃣ **Right-click** on the target and select **"Add to Scope"**.  
4️⃣ Burp will prompt:

```plaintext
Do you want to stop logging traffic that is out of scope?
```

- **Select "Yes"** → Stops logging all traffic **outside the defined scope**.

📌 **Tip:** Always set a **defined scope** to prevent logging unnecessary requests.

---

## 🔹 **3️⃣ Viewing & Modifying the Scope**

1️⃣ Switch to the **Scope settings** sub-tab in the **Target** tab.  
2️⃣ The **Scope settings window** allows you to:  
✔ **Include specific domains/IPs** to test.  
✔ **Exclude third-party domains** (e.g., analytics, external APIs).

📌 **Example Use Case:**

- **Include:** `example.com`, `sub.example.com`.
- **Exclude:** `cdn.example.com`, `google-analytics.com`.

---

## 🔹 **4️⃣ Preventing Proxy Interception of Out-of-Scope Traffic**

Even when **logging for out-of-scope traffic is disabled**, the **proxy will still intercept everything** unless configured otherwise.

✔ To **stop intercepting out-of-scope traffic**: 1️⃣ Navigate to the **Proxy tab → Proxy settings sub-tab**.  
2️⃣ Locate the **"Intercept Client Requests"** section.  
3️⃣ Enable:

```plaintext
And URL is in target scope
```

📌 **This ensures that Burp Proxy only intercepts in-scope requests**, resulting in a **cleaner traffic view**.

---

## **📌 Summary of Scoping in Burp Suite**

|Step|Action|
|---|---|
|**Add Target to Scope**|Right-click the domain in **Target → Site Map** and select **"Add to Scope"**.|
|**Exclude Unwanted Domains**|Use **Scope settings** to remove third-party/external traffic.|
|**Stop Logging Out-of-Scope Traffic**|Select **"Yes"** when prompted after adding a target to scope.|
|**Prevent Proxy from Intercepting Out-of-Scope Traffic**|Enable **"And URL is in target scope"** under **Proxy Settings**.|

---

🚀 **Next Step** → Learn how to **manipulate requests and analyze responses in Burp Suite!** 🔍

---
# 📚 **12. Configuring Burp Suite to Intercept HTTPS Traffic**

When intercepting **HTTPS traffic**, we may encounter a **TLS certificate error** because Burp Suite presents a **self-signed certificate** that browsers do not trust by default.

✔ **Problem:** Browsers reject the Burp Suite certificate, preventing secure connections.  
✔ **Solution:** Manually **install and trust the PortSwigger CA certificate** in the browser.

---

## 🏛 **1️⃣ Why is this Necessary?**

✔ **Burp Suite acts as a "man-in-the-middle" proxy**.  
✔ To inspect HTTPS traffic, Burp **replaces the target website’s certificate** with its own.  
✔ Browsers **don’t trust** the Burp-generated certificate by default.

---

## 🔹 **2️⃣ Downloading the Burp Suite CA Certificate**

1️⃣ Ensure **Burp Proxy is running**.  
2️⃣ Open a browser and visit:

```plaintext
http://burp/cert
```

3️⃣ The **cacert.der** file will download automatically.  
4️⃣ Save the file to a location on your machine.

---

## 🔹 **3️⃣ Adding the CA Certificate to Firefox**

1️⃣ **Open Firefox Settings**

- Type **`about:preferences`** in the address bar.
- Press **Enter**.

2️⃣ **Search for "Certificates"**

- Click on **"View Certificates"**.

3️⃣ **Import the CA Certificate**

- In the **Certificate Manager**, click **Import**.
- Select the **cacert.der** file downloaded earlier.

4️⃣ **Set Trust for the Certificate**

- A prompt will appear.
- **Check:**
    
    ```plaintext
    Trust this CA to identify websites.
    ```
    
- Click **OK**.

---

## 🔹 **4️⃣ Testing HTTPS Interception**

1️⃣ **Restart Firefox** (if necessary).  
2️⃣ Try navigating to an **HTTPS website** (e.g., `https://google.com`).  
3️⃣ Burp Suite should now **intercept HTTPS traffic without certificate errors**.

---

## 🔹 **5️⃣ Why This is Important**

✔ **Enables HTTPS interception** → Allows **full request/response inspection**.  
✔ **Prevents security warnings** → Avoids **browser SSL/TLS errors**.  
✔ **Essential for testing HTTPS-based applications & APIs**.

---

## **📌 Summary of HTTPS Interception Setup**

|Step|Action|
|---|---|
|**Download CA Certificate**|Visit **`http://burp/cert`** and save **cacert.der**.|
|**Open Firefox Settings**|Navigate to **`about:preferences`**, then **View Certificates**.|
|**Import CA Certificate**|Select **cacert.der** and import it.|
|**Set Trust**|Enable **"Trust this CA to identify websites"**.|
|**Test HTTPS Interception**|Reload an **HTTPS site** to verify Burp interception.|

---

🚀 **Next Step** → Learn how to **modify intercepted requests & analyze responses in Burp Suite!** 🔍

---
# 📚 **13. Real-World Example: Reflected XSS with Burp Suite**

Now that we have configured our **Burp Proxy**, let’s go through a **real-world web application pentesting example**.

In this exercise, we will test for **Reflected Cross-Site Scripting (XSS)** using **Burp Suite**.

✔ **XSS (Cross-Site Scripting)** → Injecting **client-side scripts (JavaScript)** into a webpage to execute malicious code.  
✔ **Reflected XSS** → The payload is included in the **request** and **reflected in the response**, affecting only the sender.

---

## 🏛 **1️⃣ Target Web Application**

We will test a **support form** at:

```plaintext
http://10.10.76.21/ticket/
```

📌 **Objective:**

- Bypass input filtering and inject **JavaScript** to trigger an alert.
- Learn **how to intercept and modify HTTP requests** in Burp Suite.

---

## 🔹 **2️⃣ Initial Attempt: Entering XSS Payload**

Try submitting the following **XSS payload** in the **"Contact Email"** field:

```html
<script>alert("Succ3ssful XSS")</script>
```

📌 **Expected Behavior:**

- The web application has a **client-side filter** preventing special characters in the email field.
- The script will **not be accepted** by the front-end validation.

💡 **Client-side filters are easy to bypass**, as they only restrict input at the browser level.

---

## 🔹 **3️⃣ Intercepting & Modifying the Request in Burp Suite**

To **bypass the filter**, we will modify the request at the proxy level.

1️⃣ **Ensure Burp Proxy is running** and **Intercept is ON**.  
2️⃣ Enter **legitimate data** into the support form:

- **Email:** `pentester@example.thm`
- **Query:** `"Test Attack"`  
    3️⃣ **Submit the form** → The request will be **captured in Burp Proxy**.

---

## 🔹 **4️⃣ Injecting the XSS Payload**

1️⃣ In Burp Suite, locate the **email field** in the intercepted request.  
2️⃣ Replace the email with the **XSS payload**:

```html
<script>alert("Succ3ssful XSS")</script>
```

3️⃣ **URL Encode the Payload** (Required to make it safe for transmission):

- Select the payload text.
- Press **Ctrl + U** to URL encode it.

📌 **Example After Encoding:**

```plaintext
%3Cscript%3Ealert%28%22Succ3ssful%20XSS%22%29%3C%2Fscript%3E
```

---

## 🔹 **5️⃣ Sending the Modified Request**

1️⃣ **Press "Forward"** in Burp Proxy to send the modified request.  
2️⃣ Check the **web application’s response**.

📌 **Expected Outcome:**

- The **JavaScript executes**, and an **alert box** pops up, confirming **Reflected XSS**.
- **The client-side filter was successfully bypassed** by modifying the request in Burp.

---

## **📌 Summary of Reflected XSS with Burp Suite**

|Step|Action|
|---|---|
|**Locate the vulnerable form**|Visit `http://10.10.76.21/ticket/`.|
|**Attempt direct XSS injection**|Enter `<script>alert("Succ3ssful XSS")</script>` (blocked by client-side filter).|
|**Intercept the request in Burp**|Enable **Burp Proxy** and submit a normal request.|
|**Modify the request**|Replace email with the **XSS payload**.|
|**URL Encode the payload**|Press **Ctrl + U** to encode it.|
|**Send the modified request**|Forward the request and check for **XSS execution**.|

---

🚀 **Next Step** → Learn how to **chain XSS attacks for advanced exploitation!** 🔍

---

This structured note ensures **clarity, readability, and consistency** with your previous notes. Let me know if you need any modifications!

---
