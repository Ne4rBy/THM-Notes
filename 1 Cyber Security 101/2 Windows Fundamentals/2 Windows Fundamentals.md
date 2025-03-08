# **1. Windows Update: Keeping Your System Secure and Up-to-Date**

📌 **Windows Update** is a built-in Microsoft service that delivers security patches, bug fixes, driver updates, and feature enhancements to **Windows operating systems and Microsoft products**.

---

## **1. What is Windows Update?**

📌 **Windows Update ensures:**

- Your system remains **secure** against vulnerabilities.
- Bug fixes and **performance improvements** are applied.
- New **features and enhancements** are installed.
- Driver updates for **hardware compatibility**.

📌 **Patch Tuesday**

- Microsoft releases updates on the **2nd Tuesday of each month** (Patch Tuesday).
- **Critical updates** may be released **immediately** if urgent.

🔗 **Microsoft Security Update Guide** → [Visit Here](https://msrc.microsoft.com/update-guide)

---

## **2. How to Access Windows Update**

### **Method 1: Using Settings Menu**

1. Press `⊞ + I` (**Windows + I**)
2. Go to **Update & Security**
3. Click **Windows Update**

### **Method 2: Using Run Command**

4. Press `⊞ + R`
5. Type:
```shell
control /name Microsoft.WindowsUpdate
```

1. Press **Enter**

### **Method 3: Using Command Prompt (`cmd`)**

2. Open **Command Prompt (`cmd`)**
3. Type:
```shell
control /name Microsoft.WindowsUpdate
```

3. Press **Enter**

---

## **3. Windows Update Settings**

📌 **Windows Update Settings can be managed in corporate environments** (via Group Policy).

|**Setting**|**Purpose**|
|---|---|
|**Check for Updates**|Manually searches for updates.|
|**Pause Updates**|Delays updates for up to 35 days.|
|**View Update History**|Shows previously installed updates.|
|**Advanced Options**|Configures restart times and update policies.|

🚀 **On Windows 10 and later, updates are automatic and cannot be ignored indefinitely.**

---

## **4. Managing Windows Update Reboots**

📌 **Windows updates often require a reboot to apply changes.**

|**Restart Option**|**Description**|
|---|---|
|**Restart Now**|Instantly applies updates and reboots.|
|**Schedule Restart**|Allows you to pick a time for reboot.|
|**Active Hours**|Prevents automatic reboots during selected hours.|

🔍 **Example: Setting Active Hours to Prevent Unexpected Reboots**

1. Open **Windows Update** → Click **Change Active Hours**
2. Set **Start Time** and **End Time**
3. Click **Save**

🚀 **Example: Scheduling a Restart for Later**

1. After installing updates, click **Schedule Restart**
2. Select a **time and date**
3. Click **Confirm**

---

## **5. Windows Update for Business and Enterprises**

📌 **Enterprise users can manage updates via:**

- **Windows Server Update Services (WSUS)**
- **Microsoft Intune**
- **Group Policy (`gpedit.msc`)**

🔍 **Example: Using Group Policy to Disable Automatic Updates**

1. Press `⊞ + R`, type `gpedit.msc`, and press Enter.
2. Navigate to:
```shell
Computer Configuration → Administrative Templates → Windows Components → Windows Update
```

3. Double-click **Configure Automatic Updates**
4. Select **Disabled** or **Notify for download and install**
5. Click **Apply** and **OK**

🚀 **For enterprise environments, updates can be delayed for testing before deployment.**

---

## **6. Summary**

📌 **Windows Update is critical for system security, stability, and performance.**

|Feature|Purpose|
|---|---|
|**Patch Tuesday**|Regular updates on the 2nd Tuesday of each month.|
|**Critical Updates**|Security patches released immediately when needed.|
|**Active Hours**|Prevents forced reboots during work hours.|
|**Pause Updates**|Allows users to delay updates temporarily.|
|**Enterprise Management**|IT admins can control updates via WSUS or Group Policy.|

🚀 **Regular updates keep your system secure—always install them promptly!**

---
# **2. Windows Security: Built-in Protection for Your Device**

📌 **Windows Security** is Microsoft's built-in security suite designed to protect your device from viruses, malware, and other threats. It includes:

- **Real-time antivirus protection**
- **Firewall and network security**
- **App and browser protection**
- **Device security features**

🚀 **Windows Security is integrated into Windows 10 and Windows Server editions.**

---

## **1. How to Access Windows Security**

### **Method 1: Using Windows Settings**

1. Press `⊞ + I` (**Windows + I**)
2. Go to **Update & Security**
3. Click **Windows Security**

### **Method 2: Using Search Bar**

1. Click the **Start Menu**
2. Type **"Windows Security"**
3. Click **Open**

### **Method 3: Using Run Command**

1. Press `⊞ + R`
2. Type:
```shell
windowsdefender:
```

3. Press **Enter**

---

## **2. Understanding Windows Security Status Icons**

|**Status**|**Meaning**|
|---|---|
|✅ **Green**|Your device is protected; no actions needed.|
|⚠ **Yellow**|Recommendations available; review required.|
|❌ **Red**|Critical security issue; immediate attention needed.|

🚀 **Always keep your security status in the green for maximum protection!**

---

## **3. Windows Security Features**

### **🔹 1. Virus & Threat Protection**

📌 **Provides real-time protection against viruses, malware, and ransomware.**

✅ **Key Features:**

- **Real-time scanning** of files and applications.
- **Manual scanning** for specific files, folders, or full system scans.
- **Quarantine and removal** of detected threats.
- **Ransomware protection** via **Controlled Folder Access**.

🔍 **How to Run a Manual Scan**

1. Open **Windows Security**
2. Click **Virus & Threat Protection**
3. Click **Quick Scan** or **Advanced Scan**
4. Select **Full Scan** for deep scanning

🚀 **Keep real-time protection enabled to stay protected!**

---

### **🔹 2. Firewall & Network Protection**

📌 **Monitors incoming and outgoing network traffic to block threats.**

✅ **Key Features:**

- **Windows Defender Firewall** protection for public and private networks.
- **Control which applications can access the internet.**
- **Block unauthorized connections and cyber threats.**

🔍 **How to Check Firewall Status**

1. Open **Windows Security**
2. Click **Firewall & Network Protection**
3. Verify that **all networks are protected**

🚀 **For additional protection, configure firewall rules for incoming/outgoing connections.**

---

### **🔹 3. App & Browser Control**

📌 **Protects against malicious websites, downloads, and apps.**

✅ **Key Features:**

- **SmartScreen Filter** prevents unsafe downloads.
- **Exploit Protection** secures against application vulnerabilities.
- **Isolated browsing** with **Microsoft Defender Application Guard**.

🔍 **How to Enable SmartScreen**

1. Open **Windows Security**
2. Click **App & Browser Control**
3. Enable **SmartScreen for Apps, Edge, and Downloads**

🚀 **SmartScreen warns you before opening suspicious apps or sites.**

---

### **🔹 4. Device Security**

📌 **Hardware-based security to protect against firmware and rootkit attacks.**

✅ **Key Features:**

- **Core Isolation** protects memory integrity.
- **Secure Boot** prevents unauthorized OS modifications.
- **TPM Security** (Trusted Platform Module) protects encryption keys.

🔍 **How to Check Device Security**

1. Open **Windows Security**
2. Click **Device Security**
3. Verify that **Core Isolation and Secure Boot** are enabled

🚀 **Device security features add an extra layer of protection against sophisticated threats.**

---

## **4. Windows Security in Windows Server Editions**

📌 **Windows Server editions (like Windows Server 2019) may have different security settings:**

- **Windows Defender Antivirus** is **disabled by default** in Windows Server.
- Security features may be **managed via Group Policy**.
- Windows Defender **Advanced Threat Protection (ATP)** is available for enterprises.

🔍 **To Enable Windows Defender on Windows Server:**

```shell
Set-MpPreference -DisableRealtimeMonitoring 0
```

🚀 **Enterprise users should configure security via Microsoft Endpoint Manager or WSUS.**

---

## **5. Summary**

📌 **Windows Security provides built-in protection against malware, network threats, and unauthorized access.**

|**Feature**|**Purpose**|
|---|---|
|**Virus & Threat Protection**|Defends against malware and ransomware.|
|**Firewall & Network Protection**|Blocks unauthorized connections.|
|**App & Browser Control**|Protects against malicious websites and downloads.|
|**Device Security**|Enhances security at the hardware level.|
|**Windows Defender**|Built-in antivirus for real-time protection.|

🚀 **Keep your Windows Security settings enabled and updated for maximum protection!**

---
# **3. Virus & Threat Protection in Windows Security**

📌 **Virus & Threat Protection** is a core feature of **Windows Security (Windows Defender)** that helps safeguard your system against malware, ransomware, and other security threats.

---

## **1. Overview of Virus & Threat Protection**

📌 **This section is divided into:**

1. **Current threats** → Displays ongoing security issues and available scans.
2. **Virus & threat protection settings** → Configurable security options.
3. **Virus & threat protection updates** → Ensures security definitions are up to date.
4. **Ransomware protection** → Protects files and folders from unauthorized encryption.

---

## **2. Current Threats**

### **🔹 Scan Options**

Windows Defender provides different scanning methods based on your security needs:

|**Scan Type**|**Description**|
|---|---|
|**Quick Scan**|Scans common locations where threats are usually found.|
|**Full Scan**|Scans **all files and running programs** on your system. May take over an hour.|
|**Custom Scan**|Allows you to choose **specific files or folders** to scan.|

🔍 **Tip:** You can manually scan any file or folder by **right-clicking** and selecting:  
**"Scan with Microsoft Defender"**

---

### **🔹 Threat History**

Windows Defender maintains logs of past and current security threats.

|**Threat Category**|**Description**|
|---|---|
|**Last Scan**|Displays the last time Windows Defender ran a scan.|
|**Quarantined Threats**|Identified threats that were isolated and prevented from running.|
|**Allowed Threats**|Threats that were manually allowed by the user. ⚠ **(Not recommended)**|

🚨 **Warning:** **Only allow threats if you are 100% sure they are false positives.** Allowing malicious files can compromise system security.

---

## **3. Virus & Threat Protection Settings**

Click **"Manage settings"** to configure security preferences.

### **🔹 Real-Time Protection**

✅ **Enables continuous scanning** to block malware before it executes.  
🚀 **Always keep this enabled** unless using a third-party antivirus.

### **🔹 Cloud-Delivered Protection**

✅ **Uses cloud-based intelligence** for faster detection of new threats.  
🚀 **Improves protection against emerging malware and zero-day attacks.**

### **🔹 Automatic Sample Submission**

✅ **Sends suspicious files to Microsoft** for analysis.  
🚀 **Helps improve malware detection globally.**

### **🔹 Controlled Folder Access**

✅ **Protects files and folders from unauthorized changes.**  
🚀 **Blocks ransomware from encrypting critical files.**

### **🔹 Exclusions**

📌 Allows users to **exclude specific files or folders from being scanned**.  
🚨 **⚠ Warning:** Excluded files could be used to hide malware. Use this feature with extreme caution.

### **🔹 Notifications**

📌 **Notifies users of detected threats and security updates.**  
🚀 **Enable notifications to stay informed about potential risks.**

---

## **4. Virus & Threat Protection Updates**

📌 Windows Defender requires **regular definition updates** to detect new threats.

### **🔹 How to Manually Check for Updates**

1. Open **Windows Security**
2. Click **Virus & Threat Protection**
3. Scroll down to **Virus & Threat Protection Updates**
4. Click **Check for updates**

🚀 **Tip:** Keeping security definitions up to date ensures protection against **new malware strains**.

---

## **5. Ransomware Protection**

📌 **Protects files from unauthorized modification or encryption.**

|**Feature**|**Description**|
|---|---|
|**Controlled Folder Access**|Blocks unauthorized changes to protected files.|
|**Requires Real-Time Protection**|Must be enabled to function.|
|**Works with OneDrive Backup**|Helps recover encrypted files in case of ransomware attacks.|

🔍 **How to Enable Controlled Folder Access:**

1. Open **Windows Security**
2. Click **Virus & Threat Protection**
3. Scroll down to **Ransomware Protection**
4. Click **Manage Controlled Folder Access**
5. Toggle **ON**

🚨 **Important:** If using third-party security software, ensure it includes **ransomware protection**.

---

## **6. Summary**

📌 **Virus & Threat Protection is essential for defending against malware, ransomware, and cyber threats.**

|**Feature**|**Purpose**|
|---|---|
|**Real-Time Protection**|Blocks threats before they execute.|
|**Cloud-Delivered Protection**|Provides faster security updates from Microsoft.|
|**Controlled Folder Access**|Prevents ransomware from encrypting files.|
|**Threat History**|Logs detected threats and quarantined items.|
|**Exclusions**|Allows users to exclude files from scanning (⚠ use cautiously).|
|**Check for Updates**|Ensures virus definitions are current.|

🚀 **Enable all security features for maximum protection against modern cyber threats!**

---
# **4. Windows Firewall & Network Protection**

📌 **A firewall** is a security feature that controls incoming and outgoing network traffic based on predefined security rules. It **blocks unauthorized access** while allowing legitimate communication.

🚀 **Think of a firewall as a security guard that checks all incoming and outgoing network traffic.**

---

## **1. Accessing Windows Firewall**

### **🔹 Method 1: Using Windows Security**

1. Press `⊞ + I` (**Windows + I**)
2. Navigate to **Update & Security → Windows Security**
3. Click **Firewall & Network Protection**

### **🔹 Method 2: Using Run Command**

1. Press `⊞ + R`
2. Type:
```shell
WF.msc
```

3. Press **Enter**

🚀 **WF.msc opens the Windows Defender Firewall with Advanced Security.**

---

## **2. Types of Firewall Profiles**

📌 Windows Firewall applies **three profiles** based on network type.

|**Profile**|**Description**|
|---|---|
|**Domain**|Used in corporate networks where the device authenticates to a **domain controller**.|
|**Private**|Used for **home or trusted networks** (e.g., your home Wi-Fi).|
|**Public**|Used in **public networks** like coffee shops, airports, or hotels.|

🚨 **Public networks are the most vulnerable. Keep your firewall enabled!**

---

## **3. Firewall Profile Settings**

Clicking on any firewall profile (**Domain, Private, or Public**) opens additional settings:

|**Option**|**Description**|
|---|---|
|**Turn Firewall On/Off**|Enables or disables Windows Defender Firewall. ⚠ **(Not recommended to turn off)**|
|**Block All Incoming Connections**|Blocks all unsolicited inbound traffic, even those allowed in firewall rules.|

🚨 **Warning:** Disabling the firewall makes your system vulnerable to attacks. Keep it **enabled unless absolutely necessary**.

---

## **4. Viewing Allowed Apps**

📌 You can **control which applications** are allowed through the firewall.

### **🔹 How to View or Modify Allowed Apps**

1. Open **Windows Firewall & Network Protection**
2. Click **Allow an app through the firewall**
3. Click **Change Settings** (requires admin rights)
4. Select or deselect apps to allow or block their access
5. Click **OK**

🚀 **Use this feature to allow trusted apps or block potentially risky programs.**

---

## **5. Advanced Firewall Configuration**

📌 Windows Defender Firewall **can be configured with custom rules** for advanced users.

### **🔹 How to Open Advanced Firewall Settings**

1. Press `⊞ + R`, type:
```shell
WF.msc
```

2. Press **Enter**

### **🔹 Configurable Firewall Rules**

|**Rule Type**|**Purpose**|
|---|---|
|**Inbound Rules**|Controls incoming traffic to the system.|
|**Outbound Rules**|Controls outgoing traffic from the system.|
|**Connection Security Rules**|Defines security protocols for network connections.|
|**Monitoring**|Displays active connections and firewall events.|

🚀 **Use advanced rules to allow/block traffic for specific ports, IP addresses, or applications.**

🔗 **Microsoft's official documentation on firewall best practices** → [Read Here](https://docs.microsoft.com/en-us/windows/security/threat-protection/windows-firewall/best-practices-configuring)

---

## **6. Summary**

📌 **Windows Defender Firewall is essential for protecting your system from network threats.**

|**Feature**|**Purpose**|
|---|---|
|**Domain Firewall**|Used in corporate environments with domain authentication.|
|**Private Firewall**|Used for trusted home/work networks.|
|**Public Firewall**|Used for open, untrusted networks.|
|**Allowed Apps**|Controls which programs can communicate over the network.|
|**Advanced Rules**|Allows for detailed network traffic control.|

🚀 **Keep Windows Firewall enabled to protect against unauthorized access and cyber threats!**

---
# **5. Microsoft Defender SmartScreen & Exploit Protection**

📌 **Microsoft Defender SmartScreen** is a security feature that helps protect against **phishing attacks, malicious websites, and unrecognized applications**.

🚀 **It works by analyzing files, apps, and websites to detect potential threats before they harm your system.**

---

## **1. What is Microsoft Defender SmartScreen?**

Per **Microsoft**, "SmartScreen protects against phishing or malware websites and applications, and prevents the downloading of potentially malicious files."

📌 **SmartScreen provides protection by:**  
✔ Scanning downloads for known threats  
✔ Blocking unsafe websites  
✔ Preventing untrusted apps from running  
✔ Protecting against phishing attacks

🔗 **Microsoft Defender SmartScreen official documentation:**  
[Read More Here](https://support.microsoft.com/en-us/windows/microsoft-defender-smartscreen-faq-8cd8f98b-e91e-46c6-afe1-f4615ca5ee85)

---

## **2. Key SmartScreen Settings**

To access SmartScreen settings:

1️⃣ Open **Windows Security**  
2️⃣ Click **App & Browser Control**  
3️⃣ You will see the following options:

### **🔹 "Check apps and files"**

✔ **Scans unrecognized apps & files from the web** before allowing execution.  
✔ Helps prevent **malware and unknown software** from running.

|**Setting**|**Description**|
|---|---|
|**Warn (Recommended)**|Shows a warning before running unrecognized apps.|
|**Block**|Completely blocks unrecognized files from running.|
|**Off**|No protection (⚠ **Not recommended**).|

🚨 **Warning:** Disabling this feature **removes SmartScreen’s protection against unverified apps and files.**

---

## **3. Exploit Protection**

📌 **Exploit Protection** is a built-in security feature in **Windows 10 & Windows Server 2019** that helps defend against advanced attacks.

🚀 **Prevents vulnerabilities from being exploited by malware or hackers.**

🔍 **Exploit Protection covers:**  
✔ **Data Execution Prevention (DEP)** → Blocks malicious code execution  
✔ **Control Flow Guard (CFG)** → Prevents memory-based attacks  
✔ **Force Randomization (ASLR)** → Makes it harder for exploits to find system functions  
✔ **Heap Integrity Check** → Detects memory corruption

🔗 **Microsoft’s official documentation on Exploit Protection:**  
[Read More Here](https://docs.microsoft.com/en-us/windows/security/threat-protection/microsoft-defender-exploit-guard/exploit-protection)

---

## **4. How to Access Exploit Protection Settings**

1️⃣ Open **Windows Security**  
2️⃣ Click **App & Browser Control**  
3️⃣ Scroll down to **Exploit Protection**  
4️⃣ Click **Exploit Protection Settings**

🚀 **Here, you can adjust system-wide or program-specific exploit protection settings.**

📌 **Best Practice:** Keep **default exploit protection settings enabled** unless you are an advanced user or IT administrator.

🚨 **Disabling exploit protection can leave your system vulnerable to malware and zero-day attacks.**

---

## **5. Summary**

📌 **Microsoft Defender SmartScreen & Exploit Protection are essential security features in Windows.**

|**Feature**|**Purpose**|
|---|---|
|**SmartScreen - Check Apps & Files**|Scans files & apps before execution.|
|**SmartScreen - Block Malicious Websites**|Prevents access to known phishing & malware sites.|
|**SmartScreen - Downloads Protection**|Blocks potentially harmful downloads.|
|**Exploit Protection**|Defends against zero-day vulnerabilities & memory attacks.|

🚀 **Recommendation:** **Keep SmartScreen & Exploit Protection enabled for maximum security.**

----
# **6. Core Isolation & Trusted Platform Module (TPM)**

📌 **Core Isolation** and **Trusted Platform Module (TPM)** are security features that provide **hardware-based protection against malicious attacks.**

🚀 **These features enhance system security by protecting sensitive data, preventing unauthorized access, and stopping malicious code execution.**

---

## **1. Core Isolation (Memory Integrity)**

📌 **Core Isolation** is a security feature in **Windows 10 & Windows 11** that provides **virtualization-based security (VBS)** to protect critical system processes.

### **🔹 Memory Integrity**

✔ Prevents malware from inserting **malicious code** into high-security processes.  
✔ Uses **hardware-assisted virtualization** to isolate sensitive system operations.  
✔ **Blocks attacks that exploit kernel vulnerabilities.**

### **How to Enable/Disable Memory Integrity**

1️⃣ Open **Windows Security**  
2️⃣ Click **Device Security**  
3️⃣ Click **Core Isolation Details**  
4️⃣ Toggle **Memory Integrity ON/OFF**

🚨 **Warning:** Disabling Memory Integrity removes an extra layer of protection against sophisticated malware. Keep it **enabled unless troubleshooting compatibility issues.**

---

## **2. Trusted Platform Module (TPM)**

📌 **What is TPM?**  
The **Trusted Platform Module (TPM)** is a dedicated security chip **embedded in modern motherboards**. It provides **hardware-based cryptographic protection** for system security.

🔍 **TPM Functions:**  
✔ Stores **encryption keys** securely  
✔ Provides **hardware authentication** for secure boot  
✔ Protects against **unauthorized firmware & OS modifications**  
✔ **Enhances BitLocker drive encryption security**

### **How to Check TPM Status**

1️⃣ Open **Windows Security**  
2️⃣ Click **Device Security**  
3️⃣ Click **Security Processor Details**

📌 **If TPM is enabled, you will see its version and status.**

### **How to Enable TPM (if disabled)**

1️⃣ Restart the PC & enter **BIOS/UEFI**  
2️⃣ Look for **TPM Settings (or PTT for Intel, fTPM for AMD)**  
3️⃣ Enable TPM **(Ensure Secure Boot is also enabled for full protection)**  
4️⃣ Save changes and restart

🔗 **Microsoft's official documentation on TPM:**  
[Read More Here](https://docs.microsoft.com/en-us/windows/security/information-protection/tpm/trusted-platform-module-overview)

---

## **3. Summary**

📌 **Core Isolation & TPM work together to enhance system security.**

|**Feature**|**Purpose**|
|---|---|
|**Memory Integrity (Core Isolation)**|Protects sensitive system processes from malware attacks.|
|**Trusted Platform Module (TPM)**|Provides hardware-based encryption & authentication.|
|**Secure Boot & BitLocker**|Uses TPM to prevent unauthorized system modifications.|

🚀 **Recommendation:** Keep **Core Isolation (Memory Integrity) and TPM enabled** for maximum

---
# **7. BitLocker Drive Encryption**

📌 **BitLocker** is a built-in **Windows security feature** that encrypts entire drives to protect data from theft or unauthorized access.

🚀 **It is especially useful for protecting sensitive files on lost, stolen, or improperly decommissioned computers.**

---

## **1. What is BitLocker?**

📌 **BitLocker Drive Encryption** is a security feature that:  
✔ Encrypts the entire **operating system drive** and **removable drives**  
✔ Prevents **unauthorized access** if a device is stolen or compromised  
✔ Works with the **Trusted Platform Module (TPM)** for added security  
✔ Requires authentication via **password, PIN, USB key, or biometrics**

🔗 **Microsoft's official documentation on BitLocker:**  
[Read More Here](https://docs.microsoft.com/en-us/windows/security/information-protection/bitlocker/bitlocker-overview)

---

## **2. How Does BitLocker Work?**

📌 **When BitLocker is enabled, it:**  
1️⃣ **Encrypts** the entire disk, protecting all stored data.  
2️⃣ Uses **TPM** to verify system integrity before booting.  
3️⃣ Requires a **PIN, password, USB key, or recovery key** to decrypt the drive.  
4️⃣ If unauthorized access is detected, the system will **lock the drive** until proper authentication is provided.

---

## **3. Enabling BitLocker**

### **🔹 How to Enable BitLocker on Windows**

1️⃣ Open **Control Panel → System & Security → BitLocker Drive Encryption**  
2️⃣ Click **Turn on BitLocker**  
3️⃣ Choose **authentication method** (TPM, PIN, password, USB key)  
4️⃣ **Save the recovery key** (USB, file, or print it for future recovery)  
5️⃣ Select **encryption mode:**

- **New Encryption Mode (XTS-AES)** → Best for modern devices
- **Compatible Mode (AES-CBC)** → Best for older systems  
    6️⃣ Click **Start Encryption** and wait for the process to complete

🚀 **After setup, BitLocker will encrypt all data on the drive and require authentication on boot.**

---

## **4. Managing BitLocker**

|**Command**|**Purpose**|
|---|---|
|`manage-bde -status`|View BitLocker status on all drives.|
|`manage-bde -on C: -tpmandpin`|Enable BitLocker with TPM & PIN.|
|`manage-bde -unlock C: -password`|Unlock a BitLocker-encrypted drive.|
|`manage-bde -off C:`|Disable BitLocker encryption.|

🔗 **More BitLocker commands:** [Microsoft BitLocker Management](https://docs.microsoft.com/en-us/windows-server/administration/windows-commands/manage-bde)

---

## **5. Recovery Key & Drive Unlocking**

📌 If you forget your PIN or password, you can use the **BitLocker Recovery Key** to unlock the drive.

🔹 **How to Retrieve Your BitLocker Recovery Key:**

- **Saved to Microsoft Account** → Visit [Microsoft BitLocker Recovery](https://account.microsoft.com/devices/recoverykey)
- **Saved to USB Drive** → Insert USB to unlock
- **Saved as a file** → Locate the `.txt` file
- **Printed copy** → Enter the 48-digit recovery key

🚨 **If you lose the recovery key, you may lose access to your encrypted data permanently.**

---

## **6. Summary**

📌 **BitLocker Drive Encryption is essential for protecting sensitive data.**

|**Feature**|**Purpose**|
|---|---|
|**Full Disk Encryption**|Encrypts entire drives to prevent unauthorized access.|
|**TPM Integration**|Uses hardware security to verify system integrity.|
|**Multi-Factor Authentication**|Requires PIN, password, USB key, or biometric login.|
|**Recovery Key Support**|Allows recovery if credentials are lost.|

🚀 **Recommendation:** Enable **BitLocker with TPM & PIN** for maximum security on **Windows Pro, Enterprise, and Server editions.**

---
# **8. Volume Shadow Copy Service (VSS) & System Restore**

📌 **Volume Shadow Copy Service (VSS)** is a Windows feature that creates **snapshots (shadow copies)** of files or entire drives at specific points in time.

🚀 **These snapshots allow users to restore previous versions of files, create restore points, and recover from system failures.**

---

## **1. What is Volume Shadow Copy (VSS)?**

📌 **VSS enables Windows to create "shadow copies" of files and drives without interrupting usage.**

🔍 **Key Features:**  
✔ Creates **restore points** for system recovery.  
✔ Allows **file version rollback** for accidentally modified or deleted files.  
✔ Enables **backup applications** to capture data while files are in use.  
✔ Stores snapshots in the **System Volume Information folder** on protected drives.

🔗 **Microsoft's official documentation on VSS:**  
[Read More Here](https://docs.microsoft.com/en-us/windows-server/storage/file-server/volume-shadow-copy-service)

---

## **2. Enabling & Managing VSS (System Protection)**

### **🔹 How to Enable System Protection (VSS) on Windows**

1️⃣ Open **Control Panel → System & Security → System**  
2️⃣ Click **Advanced System Settings**  
3️⃣ Go to the **System Protection** tab  
4️⃣ Select the drive and click **Configure**  
5️⃣ Choose **Turn on system protection** and set disk usage  
6️⃣ Click **Apply → OK**

🚀 **Now Windows will automatically create restore points and shadow copies of files.**

---

## **3. Using System Restore**

📌 **System Restore allows users to revert the system to a previous state using VSS snapshots.**

### **🔹 How to Restore Windows Using System Restore**

1️⃣ Open **Control Panel → System & Security → System**  
2️⃣ Click **Advanced System Settings → System Protection**  
3️⃣ Click **System Restore** and choose a restore point  
4️⃣ Follow the prompts to complete the restoration

🚨 **Warning:** This will **not affect personal files but may uninstall programs and updates installed after the restore point was created.**

---

## **4. Creating & Deleting Restore Points**

### **🔹 How to Create a Restore Point Manually**

1️⃣ Open **System Protection Settings** (as shown above)  
2️⃣ Click **Create**  
3️⃣ Enter a **name** for the restore point and click **Create**

### **🔹 How to Delete Restore Points**

1️⃣ Open **System Protection Settings**  
2️⃣ Select the **drive** and click **Configure**  
3️⃣ Click **Delete** to remove all restore points

---

## **5. Security Risks & Ransomware Protection**

📌 **Malware and ransomware often target VSS restore points to prevent recovery.**

🚨 **Attackers delete shadow copies using the following commands:**

```shell
vssadmin delete shadows /all /quiet
wmic shadowcopy delete
```

🚀 **Prevention Tips:**  
✔ **Keep offline backups** (external drive or cloud storage)  
✔ Use **endpoint security solutions** to detect ransomware  
✔ Enable **Controlled Folder Access** in **Windows Defender**

---

## **6. Summary**

📌 **Volume Shadow Copy Service (VSS) is critical for Windows recovery & backups.**

|**Feature**|**Purpose**|
|---|---|
|**System Restore**|Restores Windows to a previous state.|
|**File Version History**|Recovers deleted or modified files.|
|**Backup Support**|Allows backup software to create consistent snapshots.|
|**Security Risk**|Malware can delete shadow copies to prevent recovery.|

🚀 **Recommendation:**

- Keep **VSS enabled** and configure **restore points regularly**.
- Store **offline backups** to prevent data loss from ransomware attacks.

---
