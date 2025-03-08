# **1. Windows System Configuration Utility (MSConfig)**

The **System Configuration Utility (MSConfig)** is a **troubleshooting tool** designed to **diagnose startup issues** and **manage boot settings**.

📌 **You need Administrator privileges to run MSConfig.**

---

## **1. How to Open MSConfig**

### **Method 1: Using Run Command**

1. Press `⊞ + R`
2. Type:
```shell
msconfig
```

3. Press **Enter**.

### **Method 2: Using the Start Menu**

1. Open the **Start Menu**
2. Type **"System Configuration"**
3. Click on **MSConfig**

---

## **2. MSConfig Tabs and Functions**

📌 **MSConfig has five tabs for configuring system settings.**

|Tab|Function|
|---|---|
|**General**|Controls which system components load at startup.|
|**Boot**|Defines boot options (Safe Mode, Minimal Boot, etc.).|
|**Services**|Lists all system services (running or stopped).|
|**Startup**|Previously managed startup programs (Now moved to Task Manager).|
|**Tools**|Provides quick access to advanced Windows utilities.|

---

## **3. General Tab: Selecting Startup Mode**

The **General tab** controls what Windows loads at boot.

|Startup Type|Description|
|---|---|
|**Normal Startup**|Loads **all drivers and services** (default).|
|**Diagnostic Startup**|Loads **only essential drivers & services** (similar to Safe Mode).|
|**Selective Startup**|Lets users choose which **startup items and services** load.|

🚀 **Use Selective Startup for troubleshooting slow startups.**

---

## **4. Boot Tab: Managing Boot Options**

The **Boot tab** allows users to configure **advanced boot options**.

### **Common Boot Options**

|Boot Option|Description|
|---|---|
|**Safe Boot (Minimal)**|Loads only basic drivers and services.|
|**Safe Boot (Networking)**|Loads basic drivers **plus networking support**.|
|**Safe Boot (Command Prompt)**|Loads Safe Mode with **Command Prompt**.|
|**No GUI Boot**|Hides the Windows startup animation.|
|**Boot Log**|Creates a log file (`ntbtlog.txt`) for debugging.|
|**Timeout**|Sets the delay before booting the OS.|

🚀 **Example: Booting into Safe Mode**

4. Open **MSConfig** → **Boot Tab**
5. Check **Safe Boot** → Select **Minimal**
6. Click **Apply** → **OK**
7. Restart the system.

---

## **5. Services Tab: Managing Background Services**

📌 The **Services tab** lists all **Windows services**, regardless of their status (**Running or Stopped**).

✅ **To troubleshoot slow startup issues**:

- **Check "Hide all Microsoft services"** to filter out system services.
- **Disable non-essential services** and test performance.

🚀 **Example: Disabling a Service**

8. Open **MSConfig** → **Services Tab**
9. **Check "Hide all Microsoft services"**
10. Uncheck unnecessary services.
11. Click **Apply** → **OK**.

---

## **6. Startup Tab: Managing Startup Programs**

📌 **In modern Windows versions, Startup is managed via Task Manager.**

- Clicking the **Startup tab** in MSConfig **redirects to Task Manager** (`taskmgr`).
- **Use Task Manager** to **enable/disable startup programs**.

---

## **7. Tools Tab: Quick Access to Advanced Utilities**

📌 The **Tools tab** provides shortcuts to **system utilities**.

| Tool                                | Purpose                                |
| ----------------------------------- | -------------------------------------- |
| **System Information (`msinfo32`)** | Displays hardware & OS details.        |
| **Event Viewer (`eventvwr`)**       | Shows system logs and errors.          |
| **Task Manager (`taskmgr`)**        | Monitors processes and performance.    |
| **Registry Editor (`regedit`)**     | Edits Windows Registry settings.       |
| **Command Prompt (`cmd`)**          | Opens Command Prompt.                  |
| **Resource Monitor (`resmon`)**     | Analyzes real-time system performance. |

🚀 **Example: Running a Tool**

12. Open **MSConfig** → **Tools Tab**
13. Select **Event Viewer**
14. Click **Launch**

---

## **8. Summary**

|Feature|Purpose|
|---|---|
|**General Tab**|Select startup mode (Normal, Diagnostic, Selective).|
|**Boot Tab**|Configure Safe Mode and other boot options.|
|**Services Tab**|Enable/Disable system services.|
|**Startup Tab**|Redirects to **Task Manager** for managing startup programs.|
|**Tools Tab**|Provides shortcuts to advanced Windows utilities.|

🚀 **MSConfig is a powerful troubleshooting tool for diagnosing startup and boot issues!**

---
# **2. System Configuration Tools: User Account Control (UAC) Settings**

📌 **User Account Control (UAC)** was introduced to **prevent unauthorized system changes** by prompting for **administrative approval** when needed.

The **System Configuration (MSConfig) Tools tab** provides quick access to **UAC settings**, allowing users to adjust or disable it (⚠ **not recommended**).

---

## **1. How to Access UAC Settings**

### **Method 1: Using MSConfig Tools Tab**

1. Open **MSConfig** (`⊞ + R → msconfig → Enter`).
2. Go to the **Tools tab**.
3. Select **Change UAC Settings**.
4. Click **Launch**.

### **Method 2: Using the Control Panel**

1. Open **Run** (`⊞ + R`).
2. Type:
```shell
UserAccountControlSettings.exe
```

3. Press **Enter**.

---

## **2. Understanding UAC Settings**

📌 **UAC settings use a slider to adjust security levels.**

|UAC Level|Behavior|Recommended?|
|---|---|---|
|**Always Notify**|Prompts for **every system change** (Windows settings & apps).|🔵 **Best security**|
|**Default (Notify for Apps Only)**|Prompts for **non-Microsoft apps** but **not Windows settings**.|✅ **Recommended**|
|**Notify Less Often**|**No prompt for Windows settings**, but **prompts for apps**.|⚠ **Less secure**|
|**Never Notify (Disabled)**|**No UAC prompts**—apps run with **full admin rights**.|❌ **Not recommended**|

---

## **3. Changing UAC Settings**

4. Open **UAC Settings** (via **MSConfig** or **Run Command**).
5. Move the **slider** to adjust security level.
6. Click **OK** → **Restart if required**.

🚨 **Disabling UAC can expose your system to malware and unauthorized changes!**

---

## **4. Summary**

|Feature|Purpose|
|---|---|
|**UAC Settings in MSConfig**|Quick access to adjust UAC security levels.|
|**Default UAC Setting**|Prompts only for **third-party apps** (Recommended).|
|**Highest UAC Setting**|**Prompts for all system changes** (Best security).|
|**Disabling UAC**|⚠ **Removes all security prompts** (Not recommended).|

🚀 **UAC helps protect your system—keep it enabled at a reasonable level!**

---
# **3. Windows System Configuration: Computer Management (`compmgmt.msc`)**

The **Computer Management (`compmgmt.msc`)** utility provides **centralized access** to system administration tools, helping users **manage tasks, logs, shared resources, hardware, and storage.**

---

## **1. How to Open Computer Management**

### **Method 1: Using Run Command**

1. Press `⊞ + R`
2. Type:
```shell
compmgmt.msc
```

3. Press **Enter**.

### **Method 2: Using Start Menu**

- Open **Start Menu** → Search **"Computer Management"** → Click **Open**.

---

## **2. Overview of Computer Management Sections**

📌 **Computer Management is divided into three sections:**

1. **System Tools** – Task Scheduler, Event Viewer, Shared Folders, Users & Groups, Performance Monitor, Device Manager.
2. **Storage** – Disk Management.
3. **Services and Applications** – Service Management, WMI Control.

---

## **3. System Tools**

### **🔹 Task Scheduler (`taskschd.msc`)**

- Used to **automate tasks** such as running scripts, launching apps, or performing system maintenance.
- Tasks can run **at login, logout, or on a schedule** (e.g., every 5 minutes).
- To create a task:
    1. Click **"Create Basic Task"** under **Actions**.
    2. Configure the task's **trigger and action**.

---

### **🔹 Event Viewer (`eventvwr.msc`)**

📌 **Logs system events, errors, warnings, and application activity.**

- Useful for **troubleshooting crashes, errors, and security incidents**.

🗂 **Standard Windows Logs**

|Log Type|Description|
|---|---|
|**Application**|Logs events from installed apps.|
|**Security**|Logs login attempts, file access, and audit logs.|
|**Setup**|Logs system installation events.|
|**System**|Logs system-related events (driver errors, shutdowns).|
|**Forwarded Events**|Logs received from other systems.|

🚀 **Example: Checking System Errors**

4. Open **Event Viewer** (`eventvwr`).
5. Expand **Windows Logs** → Click **System**.
6. Look for **red "X" error logs**.

---

### **🔹 Shared Folders**

📌 **Manages shared files/folders and active connections.**

- **Shares** – Lists all shared folders.
- **Sessions** – Shows users currently connected to shares.
- **Open Files** – Lists files accessed by connected users.

🚀 **Example: Checking Shared Folders**

7. Open **Computer Management** (`compmgmt.msc`).
8. Expand **Shared Folders** → Click **Shares**.
9. View shared resources like `C$`, `ADMIN$`.

---

### **🔹 Local Users and Groups (`lusrmgr.msc`)**

📌 **Manages user accounts and system groups.**

- View all local users and their **permissions**.
- Add or remove users from **Administrator groups**.

🚀 **Example: Adding a User to Administrators**

```shell
net localgroup Administrators username /add
```

---
### **🔹 Performance Monitor (`perfmon.msc`)**

📌 **Monitors system performance in real-time.**

- Helps diagnose **CPU, memory, and disk bottlenecks**.
- Can **log performance data** for troubleshooting.

🚀 **Example: Viewing CPU Performance**

10. Open **Performance Monitor** (`perfmon`).
11. Click **Performance Monitor** → Add Counter (`+`).
12. Select **Processor → % Processor Time** → Click **Add** → OK.

---

### **🔹 Device Manager (`devmgmt.msc`)**

📌 **Manages system hardware, drivers, and connected devices.**

- View and **update drivers**.
- Disable or enable hardware devices.
- Check for **driver conflicts** (⚠ yellow exclamation mark).

🚀 **Example: Updating a Driver**

13. Open **Device Manager** (`devmgmt.msc`).
14. Right-click a device → Click **Update Driver**.

---

## **4. Storage**

### **🔹 Disk Management (`diskmgmt.msc`)**

📌 **Manages hard drives, partitions, and storage volumes.**

|Task|Description|
|---|---|
|**Initialize a new drive**|Prepares a new hard drive for use.|
|**Extend a partition**|Increases partition size if unallocated space is available.|
|**Shrink a partition**|Reduces partition size to free up space.|
|**Assign/change drive letters**|Changes the drive letter (e.g., `E:` to `D:`).|

🚀 **Example: Shrinking a Partition**

15. Open **Disk Management** (`diskmgmt.msc`).
16. Right-click the partition → Click **Shrink Volume**.
17. Enter the amount to shrink → Click **Shrink**.

---

## **5. Services and Applications**

### **🔹 Services (`services.msc`)**

📌 **Controls background services that run on Windows.**

- **Start/Stop/Restart** Windows services.
- View service **properties** (startup type, dependencies).

🚀 **Example: Restarting the Print Spooler Service**

18. Open **Services** (`services.msc`).
19. Find **Print Spooler**.
20. Right-click → Click **Restart**.

---

### **🔹 WMI Control**

📌 **Manages Windows Management Instrumentation (WMI)** for **system monitoring and scripting**.

- Used by **PowerShell scripts, system monitoring tools, and remote management**.
- **WMIC is deprecated** (replaced by PowerShell).

🚀 **Example: Checking WMI Status in PowerShell**

```shell
Get-WmiObject -Class Win32_OperatingSystem
```

---
## **6. Summary**

📌 **Computer Management (`compmgmt.msc`) combines multiple system administration tools in one place.**

|Feature|Tool Name|
|---|---|
|**Automate tasks**|Task Scheduler (`taskschd.msc`)|
|**View system logs**|Event Viewer (`eventvwr.msc`)|
|**Manage shared files**|Shared Folders|
|**Manage users & groups**|Local Users and Groups (`lusrmgr.msc`)|
|**Monitor performance**|Performance Monitor (`perfmon.msc`)|
|**Manage hardware**|Device Manager (`devmgmt.msc`)|
|**Manage disk partitions**|Disk Management (`diskmgmt.msc`)|
|**Start/Stop background services**|Services (`services.msc`)|
|**System monitoring (WMI)**|WMI Control|

🚀 **Computer Management is an essential tool for system administration, troubleshooting, and resource monitoring.**

---

# **4. System Information (`msinfo32`): Viewing System Details**

📌 **Microsoft System Information (`msinfo32`)** gathers and displays **detailed hardware, component, and software information**, helping users diagnose system issues.

---

## **1. How to Open System Information (`msinfo32`)**

### **Method 1: Using Run Command**

1. Press `⊞ + R`
2. Type:
```shell
msinfo32
```

3. Press **Enter**.

### **Method 2: Using Start Menu**

1. Open **Start Menu**
2. Type **"System Information"**
3. Click **Open**

---

## **2. System Summary Overview**

📌 The **System Summary** tab displays **basic system specifications**, including:

- **OS Name & Version** (e.g., Windows 10 Pro)
- **Processor (CPU) Details**
- **RAM (Installed Physical Memory)**
- **BIOS Version & Manufacturer**
- **System Manufacturer & Model**

---

## **3. Sections in System Information**

📌 The information in `msinfo32` is categorized into three sections:

### **🔹 Hardware Resources**

- **Advanced diagnostics** for hardware-related troubleshooting.
- Includes data on:
    - **IRQ assignments**
    - **Memory addresses**
    - **DMA (Direct Memory Access)**
    - **I/O (Input/Output) configurations**

📌 **For advanced users and developers—typically not needed for basic troubleshooting.**

🔍 **Example: Viewing Hardware Conflicts**

1. Open **msinfo32**
2. Expand **Hardware Resources** → Click **Conflicts/Sharing**

---

### **🔹 Components**

- Provides **detailed information about system hardware**.
- Includes sections like:
    - **Display (Graphics Card & Monitor details)**
    - **Input Devices (Keyboard, Mouse, Controllers)**
    - **Multimedia (Audio Devices, Codecs)**
    - **Storage (Disk Drives, Optical Drives)**

🔍 **Example: Checking Display Adapter (GPU) Details**

1. Open **msinfo32**
2. Expand **Components** → Click **Display**

---

### **🔹 Software Environment**

- Displays **installed software, system drivers, network connections, and environment variables**.
- Includes:
    - **Running Tasks**
    - **Loaded Drivers**
    - **Environment Variables**
    - **Network Connections**

🔍 **Example: Viewing Network Connections**

1. Open **msinfo32**
2. Expand **Software Environment** → Click **Network Connections**

---

## **4. Viewing Environment Variables in `msinfo32`**

📌 **Environment Variables store system-wide settings** that programs and scripts use.

### **🔹 How to Access Environment Variables in `msinfo32`**

1. Open **msinfo32**
2. Expand **Software Environment** → Click **Environment Variables**

💡 **Alternative Methods to View Environment Variables:**

- **Control Panel** → System and Security → System → Advanced system settings → Environment Variables
- **Settings App** → System → About → Advanced system settings → Environment Variables

📌 **Common Environment Variables:**

|Variable|Description|
|---|---|
|`%WINDIR%`|Windows installation directory (e.g., `C:\Windows`).|
|`%USERPROFILE%`|Current user's profile folder.|
|`%TEMP%`|Temporary files directory.|
|`%PATH%`|List of directories where executable files are located.|

---

## **5. Searching for an IP Address in `msinfo32`**

📌 The **search bar** at the bottom of `msinfo32` allows users to **quickly find system details**.

🔍 **Example: Searching for IP Address**

1. Open **msinfo32**
2. Expand **Components**
3. **Search for "IP Address"** in the search bar

🚀 This will display **network adapter details**, including **assigned IP addresses**.

---

## **6. Summary**

📌 **`msinfo32` (System Information) provides an in-depth look at your system hardware, components, and software environment.**

|Feature|Purpose|
|---|---|
|**System Summary**|Shows OS, CPU, RAM, and BIOS details.|
|**Hardware Resources**|Displays IRQ, DMA, and memory configurations.|
|**Components**|Provides GPU, storage, and peripheral device info.|
|**Software Environment**|Lists drivers, running tasks, and environment variables.|
|**Search Function**|Quickly finds specific system details.|

🚀 **Use `msinfo32` to diagnose hardware issues, check system specs, and troubleshoot performance problems.**

---
# **5. Windows Resource Monitor (`resmon`): Advanced System Performance Analysis**

📌 **Resource Monitor (`resmon`)** provides **real-time** and **detailed** information on **CPU, memory, disk, and network usage** for advanced system diagnostics and troubleshooting.

---

## **1. How to Open Resource Monitor (`resmon`)**

### **Method 1: Using Run Command**

1. Press `⊞ + R`
2. Type:
```shell
resmon
```

3. Press **Enter**.

### **Method 2: Using Start Menu**

1. Open **Start Menu**
2. Type **"Resource Monitor"**
3. Click **Open**

### **Method 3: Using Task Manager**

1. Press `Ctrl + Shift + Esc` to open **Task Manager**
2. Go to the **Performance tab**
3. Click **"Open Resource Monitor"**

---

## **2. Resource Monitor Overview**

📌 **Resource Monitor (`resmon`) provides real-time system performance monitoring with four key sections:**

|Tab|Purpose|
|---|---|
|**CPU**|Monitors CPU usage per process and identifies unresponsive applications.|
|**Memory**|Displays active memory usage and available system memory.|
|**Disk**|Tracks disk activity, file reads/writes, and I/O performance.|
|**Network**|Monitors network activity and identifies bandwidth-heavy processes.|

🚀 **The right pane of `resmon` provides real-time graphs** for each resource category.

---

## **3. Detailed Breakdown of Resource Monitor Tabs**

### **🔹 CPU Tab: Monitoring Processor Usage**

📌 **The CPU tab shows per-process CPU usage and identifies system bottlenecks.**

Key Features:

- Displays **total CPU usage**.
- Identifies **high CPU-consuming processes**.
- Shows **threads per process**.
- **Detects unresponsive applications** and allows users to **end processes**.

🔍 **Example: Identifying a Process Using High CPU**

1. Open **Resource Monitor** (`resmon`).
2. Go to the **CPU tab**.
3. Sort by **"Average CPU"** usage (highest to lowest).

🚀 **To force-close a process:**

1. Right-click the process → Click **End Process**.

---

### **🔹 Memory Tab: Checking RAM Usage**

📌 **The Memory tab shows detailed RAM usage per process.**

Key Features:

- Displays **total, used, and available RAM**.
- Identifies **memory-intensive processes**.
- Shows **hard faults per second** (indicates paging activity).

📌 **Understanding Memory Terms:**

|Term|Meaning|
|---|---|
|**Total**|Total installed RAM.|
|**In Use**|RAM actively used by applications.|
|**Standby**|Cached memory that is available if needed.|
|**Free**|Unused RAM.|
|**Hard Faults**|Occurs when RAM data is moved to disk (too many hard faults indicate RAM bottlenecks).|

🔍 **Example: Checking Available RAM**

1. Open **Resource Monitor** (`resmon`).
2. Go to the **Memory tab**.
3. Check the **"Available"** and **"Free"** memory values.

🚀 **If available memory is low, consider closing unused applications or upgrading RAM.**

---

### **🔹 Disk Tab: Monitoring Disk Activity**

📌 **The Disk tab tracks file read/write operations and disk performance.**

Key Features:

- Shows **real-time disk usage** for processes.
- Identifies processes causing **high disk usage (I/O bottlenecks)**.
- Displays **disk queue length** (high values indicate delays in reading/writing data).

🔍 **Example: Identifying a Process with High Disk Usage**

1. Open **Resource Monitor** (`resmon`).
2. Go to the **Disk tab**.
3. Sort by **"Total (B/sec)"** to find the process using the most disk resources.

🚀 **If disk usage is constantly high, check for background tasks like updates or malware scans.**

---

### **🔹 Network Tab: Monitoring Network Activity**

📌 **The Network tab tracks real-time network usage and bandwidth consumption.**

Key Features:

- Displays **network activity per process**.
- Identifies **bandwidth-heavy applications**.
- Shows **TCP connections** and **listening ports**.
- Detects **suspicious network activity**.

🔍 **Example: Finding Applications Using High Network Bandwidth**

1. Open **Resource Monitor** (`resmon`).
2. Go to the **Network tab**.
3. Sort by **"Total (B/sec)"** to see which processes consume the most bandwidth.

🚀 **If an unknown process is using high bandwidth, it may be malware or an unauthorized connection.**

---

## **4. Using Resource Monitor for Advanced Troubleshooting**

|Task|Tab to Use|
|---|---|
|Identify high CPU usage|**CPU Tab**|
|Detect memory bottlenecks|**Memory Tab**|
|Monitor disk read/write activity|**Disk Tab**|
|Track network bandwidth usage|**Network Tab**|
|Close unresponsive applications|**CPU Tab** (Right-click → End Process)|
|Find background network connections|**Network Tab** (Check TCP connections)|

🚀 **Resource Monitor is a powerful diagnostic tool that provides deeper insights into system performance compared to Task Manager.**

---

## **5. Summary**

📌 **Resource Monitor (`resmon`) provides real-time system diagnostics for CPU, memory, disk, and network activity.**

|Feature|Purpose|
|---|---|
|**CPU Monitoring**|Identifies high CPU usage and unresponsive apps.|
|**Memory Tracking**|Shows RAM usage and paging activity.|
|**Disk Activity Analysis**|Tracks file read/write speeds and detects disk bottlenecks.|
|**Network Monitoring**|Displays bandwidth-heavy processes and open connections.|
|**Real-Time Graphs**|Provides visual representation of system performance.|

🚀 **Use `resmon` for advanced troubleshooting and performance analysis!**

---
# **6. Windows Command Prompt (`cmd`): Basic Commands for System Information and Troubleshooting**

📌 The **Command Prompt (`cmd`)** allows users to **interact with Windows using text-based commands**.

- It **remains a powerful tool** for troubleshooting, system administration, and automation.
- Some tasks can **only** be performed via the command line, making it essential for advanced users.

---

## **1. How to Open the Command Prompt (`cmd`)**

### **Method 1: Using Run Command**

1. Press `⊞ + R`
2. Type:
```shell
cmd
```

3. Press **Enter**.

### **Method 2: Using Start Menu**

1. Open **Start Menu**
2. Type **"cmd"**
3. Click **Open**

### **Method 3: Running as Administrator**

1. Open **Start Menu**
2. Type **"cmd"**
3. **Right-click** on "Command Prompt" → Click **Run as administrator**

🚀 **Running CMD as Administrator is required for some system commands (e.g., modifying user accounts, networking settings).**

---

## **2. Basic System Information Commands**

|Command|Description|
|---|---|
|`hostname`|Displays the computer's hostname.|
|`whoami`|Shows the currently logged-in user.|
|`systeminfo`|Displays detailed system information (OS, architecture, memory, etc.).|
|`ver`|Shows the Windows version.|

🔍 **Example: Checking Your System Name and User**

```shell
hostname
whoami
```

🚀 **To get detailed system specs:**

```shell
systeminfo
```

---
## **3. Network Troubleshooting Commands**

### **🔹 IP Configuration (`ipconfig`)**

📌 **Displays network adapter settings, including IP addresses and gateway information.**

🔍 **Example: Viewing Your IP Address**

```shell
ipconfig
```

🚀 **To view more details (including DNS and MAC address):**

```shell
ipconfig /all
```

🚀 **To flush DNS cache (helps with internet connection issues):**

```shell
ipconfig /flushdns
```

### **🔹 Network Statistics (`netstat`)**

📌 **Shows active network connections, listening ports, and protocol statistics.**

|Command|Description|
|---|---|
|`netstat -a`|Displays all active connections and listening ports.|
|`netstat -n`|Displays connections in numerical form (IP instead of hostname).|
|`netstat -b`|Shows which applications/processes are using network connections.|

🔍 **Example: Checking Open Ports and Active Connections**

```shell
netstat -a
```

🚀 **To see which applications are using the network:**

```shell
netstat -b
```

---
## **4. Managing Users and Groups (`net` Command)**

📌 The `net` command is used to manage **user accounts, groups, network shares, and sessions**.

|Command|Description|
|---|---|
|`net user`|Lists all local user accounts.|
|`net user <username>`|Shows details of a specific user.|
|`net user <username> <password> /add`|Creates a new user.|
|`net localgroup`|Lists all local groups.|
|`net localgroup Administrators`|Shows members of the Administrators group.|
|`net localgroup Administrators <username> /add`|Adds a user to the Administrators group.|

🔍 **Example: Listing All User Accounts**

```shell
net user
```

🚀 **Example: Adding a New User (Admin Access Required)**

```shell
net user newuser Password123 /add
```

🚀 **Example: Adding a User to Administrators Group**

```shell
net localgroup Administrators newuser /add
```

---
## **5. Getting Help for Commands**

📌 Every command has built-in **help documentation** to explain usage and available options.

|Command|Usage|
|---|---|
|`<command> /?`|Shows help for a specific command.|
|`net help`|Displays help for `net` commands.|
|`net help user`|Shows help for the `net user` command.|

🔍 **Example: Viewing Help for `ipconfig`**

```shell
ipconfig /?
```

🚀 **Example: Viewing Help for `net user`**

```shell
net help user
```

## **6. Clearing the Command Prompt Screen**

📌 **If your CMD window gets cluttered, clear it with the following command:**

```shell
cls
```

🚀 **This resets the screen without closing the Command Prompt.**

---

## **7. Summary**

📌 **Command Prompt (`cmd`) is an essential tool for system administration and troubleshooting.**

|Command|Purpose|
|---|---|
|`hostname`|Displays the computer's hostname.|
|`whoami`|Shows the current user.|
|`systeminfo`|Provides detailed system information.|
|`ipconfig`|Displays network configuration.|
|`netstat`|Shows active network connections and open ports.|
|`net user`|Manages user accounts.|
|`net localgroup`|Manages system groups.|
|`<command> /?`|Displays help for any command.|
|`cls`|Clears the Command Prompt screen.|

🚀 **CMD remains a powerful tool for network troubleshooting, system diagnostics, and administrative tasks.**

---
# **7. Windows Registry (`regedit`): The Configuration Database of Windows**

📌 **The Windows Registry** is a **hierarchical database** that stores system and application settings.

- It is a critical component of **Windows configuration and operation**.
- **Editing the registry incorrectly can cause system instability or failures**—only advanced users should modify it.

---

## **1. What is the Windows Registry?**

📌 **The Windows Registry is used to store:**

- **User profiles** and settings.
- **Installed applications and their configurations.**
- **System settings, device drivers, and hardware configurations.**
- **Windows services and startup programs.**

🛑 **⚠ Warning: Editing the Registry Incorrectly Can Damage Your System!**

- Always **back up the registry** before making changes.

---

## **2. How to Open the Windows Registry Editor (`regedit`)**

### **Method 1: Using Run Command**

1. Press `⊞ + R`
2. Type:
```shell
regedit
```

1. Press **Enter**.

### **Method 2: Using Start Menu**

2. Open **Start Menu**
3. Type **"Registry Editor"**
4. Click **Open**

🚀 **Administrator permissions are required to modify system registry settings.**

---

## **3. Structure of the Windows Registry**

📌 **The Registry is divided into five main sections (root keys):**

|Root Key|Purpose|
|---|---|
|**HKEY_CLASSES_ROOT (HKCR)**|Stores file associations (e.g., which program opens `.txt` files).|
|**HKEY_CURRENT_USER (HKCU)**|Contains settings for the currently logged-in user (e.g., desktop preferences, themes).|
|**HKEY_LOCAL_MACHINE (HKLM)**|Stores system-wide settings affecting all users.|
|**HKEY_USERS (HKU)**|Contains user profiles and their preferences.|
|**HKEY_CURRENT_CONFIG (HKCC)**|Stores hardware-specific settings (e.g., display resolution).|

🔍 **Example: Checking Installed Software**

5. Open **Registry Editor** (`regedit`).
6. Navigate to:
```shell
HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall
```

1. This location contains **installed applications and their details**.

---

## **4. Common Uses of the Registry**

📌 **🔹 Modifying Startup Programs**

- Some programs start automatically due to **registry entries**.
- To check startup applications:
```shell
HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows\CurrentVersion\Run
```

📌 **🔹 Changing Windows Settings Not Available in the GUI**

- Some settings are **only configurable via the registry** (e.g., disabling Windows telemetry).

📌 **🔹 Managing File Associations**

- The registry defines which program opens a specific file type.
- Located at:
```shell
HKEY_CLASSES_ROOT
```

📌 **🔹 Configuring User Preferences**

- User-specific settings are stored in:

```shell
HKEY_CURRENT_USER
```

---
## **5. How to Back Up the Registry**

🛑 **Before making any changes, always back up the registry!**

### **🔹 Backing Up a Specific Registry Key**

1. Open **Registry Editor** (`regedit`).
2. Navigate to the key you want to back up.
3. Right-click the key → Select **Export**.
4. Choose a location to save the `.reg` file.

### **🔹 Restoring a Registry Backup**

1. Double-click the saved `.reg` file.
2. Click **Yes** to restore the registry entry.

🚀 **To restore the entire registry, use System Restore.**

---

## **6. Summary**

📌 **The Windows Registry is a critical configuration database that controls system behavior, user settings, and application configurations.**

|Feature|Purpose|
|---|---|
|**Registry Editor (`regedit`)**|Allows users to view and modify registry settings.|
|**HKEY_CLASSES_ROOT**|Manages file associations and program defaults.|
|**HKEY_CURRENT_USER**|Stores settings for the logged-in user.|
|**HKEY_LOCAL_MACHINE**|Controls system-wide configurations.|
|**HKEY_USERS**|Contains settings for all users.|
|**HKEY_CURRENT_CONFIG**|Holds hardware-related configurations.|
|**Backup & Restore**|Essential before modifying the registry.|

🚀 **The Windows Registry is powerful—handle with caution!**