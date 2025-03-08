# **1. Introduction to PowerShell: A Journey into Windows Automation**

## **1. What is PowerShell?**
PowerShell is **Microsoft’s command-line shell and scripting language**, designed for **task automation** and **configuration management**. Unlike traditional text-based shells (`cmd.exe`), PowerShell is **object-oriented**, allowing it to process structured data instead of plain text.

✔ **Cross-platform** – Available on Windows, macOS, and Linux.  
✔ **Built on .NET** – Provides deep integration with system components.  
✔ **Automation-ready** – Ideal for scripting and administrative tasks.  

### **1.1. A Brief History**
- **Pre-2006** – Windows relied on `cmd.exe` and batch scripting, which lacked deep system integration.
- **2006** – PowerShell v1.0 introduced by **Jeffrey Snover**, providing an **object-oriented approach**.
- **2016** – PowerShell became **open-source** and **cross-platform** as PowerShell Core.

---

## **2. PowerShell vs Command Prompt**
| Feature        | PowerShell (`pwsh`) | Command Prompt (`cmd.exe`) |
|---------------|----------------------|----------------------|
| **Object-Oriented** | ✅ Yes | ❌ No (Text-based) |
| **Scripting Language** | ✅ Yes (PowerShell scripts: `.ps1`) | ❌ No (Batch scripting only) |
| **Cross-Platform** | ✅ Yes (Windows, macOS, Linux) | ❌ No (Windows-only) |
| **Supports APIs & .NET** | ✅ Yes | ❌ No |

🚀 **PowerShell is more powerful** because it works with **objects**, making it superior for automation.

---

## **3. Understanding Objects in PowerShell**
### **3.1. What is an Object?**
An **object** in PowerShell consists of:
- **Properties** (Data stored in the object)
- **Methods** (Actions that can be performed)

#### **Example: The `Get-Process` Cmdlet**
```powershell
Get-Process
````

🔹 Returns a **list of running processes** with properties like:

- `Name`
- `ID`
- `CPU`
- `WorkingSet (Memory Usage)`

#### **Example: Retrieving a Specific Process**

```powershell
Get-Process -Name notepad
```

🔹 Fetches **only the Notepad process**.

---

## **4. The Power of Cmdlets**

PowerShell commands are called **cmdlets** (pronounced “command-lets”). They follow a consistent **Verb-Noun** naming convention.

### **4.1. Common Cmdlets**

|Cmdlet|Description|
|---|---|
|`Get-Command`|Lists available cmdlets|
|`Get-Help`|Displays help for a cmdlet|
|`Get-Process`|Shows running processes|
|`Stop-Process -Name notepad`|Terminates a process|
|`Get-Service`|Lists system services|
|`Restart-Service spooler`|Restarts the print spooler|

### **4.2. Example: Retrieving System Information**

```powershell
Get-ComputerInfo
```

🔹 Displays system details like OS version, processor, and memory.

---

## **5. Why Use PowerShell?**

✔ **Automation** – Schedule and execute scripts.  
✔ **System Administration** – Manage users, files, and services.  
✔ **Security & Cybersecurity** – Forensics, vulnerability scanning.  
✔ **Network Management** – Monitor network traffic, automate firewall rules.

---

## **6. Summary**

🔹 **PowerShell is an advanced, object-oriented command-line shell and scripting language.**  
🔹 **It supports powerful automation features**, unlike traditional shells like `cmd.exe`.  
🔹 **Cmdlets** follow the `Verb-Noun` pattern for consistency and ease of use.  
🔹 **PowerShell works with structured objects**, making data manipulation more efficient.

🚀 **Next Steps**: Learn more cmdlets and start writing PowerShell scripts!

---
# **2. Launching PowerShell & Understanding Basic Cmdlets**

## **1. Launching PowerShell**
PowerShell can be launched using different methods depending on the system environment:

### **1.1. From the Windows GUI**
- **Start Menu**: Search for `powershell` and click on **Windows PowerShell**.
- **Run Dialog**: Press `Win + R`, type `powershell`, and hit `Enter`.
- **File Explorer**: Open any folder, type `powershell` in the address bar, and press `Enter` (opens PowerShell in that directory).
- **Task Manager**: Open Task Manager (`Ctrl + Shift + Esc`), go to `File` > `Run new task`, type `powershell`, and press `Enter`.

### **1.2. From the Command Prompt (cmd.exe)**
- Open Command Prompt (`cmd.exe`).
- Type:
  ```powershell
  powershell
```

and press `Enter` to start a PowerShell session.

---

## **2. Understanding Cmdlets: Verb-Noun Naming Convention**

PowerShell commands are called **cmdlets** (pronounced "command-lets").  
They follow a **Verb-Noun** structure, where:

- **Verb**: Defines the action.
- **Noun**: Specifies the object to perform the action on.

### **2.1. Examples**

|Cmdlet|Description|
|---|---|
|`Get-Content`|Retrieves content from a file|
|`Set-Location`|Changes the current directory|
|`Get-Process`|Displays active processes|
|`Stop-Service`|Stops a Windows service|

---

## **3. Basic Cmdlets**

### **3.1. Listing Available Cmdlets**

To list all available cmdlets, functions, aliases, and scripts:

```powershell
Get-Command
```

🔹 **Filter by command type** (e.g., show only functions):

```powershell
Get-Command -CommandType Function
```

### **3.2. Getting Help**

To get detailed help about a cmdlet:

```powershell
Get-Help <cmdlet-name>
```

🔹 Example:

```powershell
Get-Help Get-Process
```

🔹 Show **examples** of how to use a cmdlet:

```powershell
Get-Help Get-Process -Examples
```

---

## **4. PowerShell Aliases**

To help transition from traditional Windows CLI (`cmd.exe`), PowerShell provides **aliases** (shortcuts) for common commands.

### **4.1. Listing Available Aliases**

```powershell
Get-Alias
```

🔹 **Examples of common aliases:**

|Alias|Equivalent PowerShell Cmdlet|
|---|---|
|`dir`|`Get-ChildItem`|
|`cd`|`Set-Location`|
|`cls`|`Clear-Host`|

---

## **5. Extending PowerShell: Downloading Additional Cmdlets**

PowerShell allows downloading new **modules** (collections of cmdlets) from **online repositories** like the **PowerShell Gallery**.

### **5.1. Finding Modules**

To search for available PowerShell modules:

```powershell
Find-Module -Name "*module-name*"
```

🔹 Example:

```powershell
Find-Module -Name "*network*"
```

(Finds modules related to "network").

### **5.2. Installing Modules**

To install a PowerShell module:

```powershell
Install-Module -Name <module-name>
```

🔹 Example:

```powershell
Install-Module -Name PowerShellGet
```

**Note:** These commands require an internet connection and won’t work in an isolated environment.

---

## **6. Summary**

✔ **PowerShell can be launched** from multiple locations, including GUI, Command Prompt, and Task Manager.  
✔ **Cmdlets follow a Verb-Noun structure**, making them intuitive and consistent.  
✔ **Helpful cmdlets include** `Get-Command`, `Get-Help`, and `Get-Alias` for discovering commands.  
✔ **Aliases allow familiarity for traditional Windows users** (e.g., `dir` → `Get-ChildItem`).  
✔ **New cmdlets can be installed via PowerShell Gallery** (requires internet access).

🚀 **Next Steps**: Start practicing PowerShell cmdlets in a real-world scenario!

---
# **3. Navigating and Managing Files in PowerShell**

PowerShell provides a set of **cmdlets** for **navigating the file system and managing files**, offering a more powerful and flexible approach compared to the traditional Windows CLI (`cmd.exe`).

---

## **1. Listing Files and Directories**
### **1.1. List Contents of a Directory**
To list files and directories, use:
```powershell
Get-ChildItem -Path C:\Users\Public
````

🔹 If no `-Path` is specified, it lists the contents of the **current working directory**.

```powershell
Get-ChildItem
```

🔹 Equivalent to:

- `dir` in **Command Prompt**
- `ls` in **Unix/Linux**

🔹 **Filter by file type** (e.g., list only `.txt` files):

```powershell
Get-ChildItem -Path C:\Users\Public -Filter *.txt
```

🔹 **List files recursively** (including subdirectories):

```powershell
Get-ChildItem -Path C:\Users\Public -Recurse
```

---

## **2. Changing Directories**

To navigate between directories, use:

```powershell
Set-Location -Path C:\Users\Public
```

🔹 Equivalent to:

- `cd` in **Command Prompt**
- `cd` in **Unix/Linux**

🔹 **Navigate up one level**:

```powershell
Set-Location ..
```

🔹 **Return to the home directory**:

```powershell
Set-Location ~
```

---

## **3. Creating Files and Directories**

To create a new **file** or **directory**, use:

```powershell
New-Item -Path C:\Users\Public\example.txt -ItemType File
New-Item -Path C:\Users\Public\NewFolder -ItemType Directory
```

🔹 Equivalent to:

- `echo. > filename` or `type nul > filename` in **Command Prompt** (for files)
- `mkdir` in **Command Prompt/Unix/Linux** (for directories)

---

## **4. Removing Files and Directories**

To **delete a file** or **directory**, use:

```powershell
Remove-Item -Path C:\Users\Public\example.txt
```

🔹 **Delete a directory and its contents** (recursive delete):

```powershell
Remove-Item -Path C:\Users\Public\NewFolder -Recurse -Force
```

🔹 Equivalent to:

- `del` in **Command Prompt** (for files)
- `rmdir /s` in **Command Prompt** (for directories)
- `rm -rf` in **Unix/Linux**

---

## **5. Copying and Moving Files and Directories**

### **5.1. Copying Files and Directories**

To copy a file or directory:

```powershell
Copy-Item -Path C:\Users\Public\example.txt -Destination C:\Backup
```

🔹 **Copy a directory recursively**:

```powershell
Copy-Item -Path C:\Users\Public\NewFolder -Destination C:\Backup -Recurse
```

🔹 Equivalent to:

- `copy` in **Command Prompt**
- `cp` in **Unix/Linux**

### **5.2. Moving Files and Directories**

To move a file or directory:

```powershell
Move-Item -Path C:\Users\Public\example.txt -Destination C:\Backup
```

🔹 Equivalent to:

- `move` in **Command Prompt**
- `mv` in **Unix/Linux**

---

## **6. Viewing File Contents**

To read and display the contents of a file, use:

```powershell
Get-Content -Path C:\Users\Public\example.txt
```

🔹 Equivalent to:

- `type` in **Command Prompt**
- `cat` in **Unix/Linux**

---

## **7. Summary**

|Task|PowerShell|Command Prompt|Unix/Linux|
|---|---|---|---|
|List directory contents|`Get-ChildItem`|`dir`|`ls`|
|Change directory|`Set-Location`|`cd`|`cd`|
|Create a file|`New-Item -ItemType File`|`echo. > file`|`touch file`|
|Create a directory|`New-Item -ItemType Directory`|`mkdir`|`mkdir`|
|Delete a file|`Remove-Item`|`del`|`rm`|
|Delete a directory|`Remove-Item -Recurse`|`rmdir /s`|`rm -rf`|
|Copy a file|`Copy-Item`|`copy`|`cp`|
|Move a file|`Move-Item`|`move`|`mv`|
|Read file contents|`Get-Content`|`type`|`cat`|

PowerShell simplifies **file and directory management** by **combining** commands that are **separate** in Command Prompt. It also supports **recursive operations** and **object-based processing**, making it a powerful tool for system administrators.

🚀 **Next Steps**: Try using these PowerShell cmdlets to interact with files and directories on your system!

---
# **4. PowerShell Piping and Filtering**

## **1. What is Piping in PowerShell?**
Piping (`|`) allows the output of one **cmdlet** to be **passed as input** to another. Unlike traditional CLI environments where only **text** is passed, PowerShell **pipes objects**—which retain properties and methods, allowing for **advanced data manipulation**.

### **Example: Sorting Files by Size**
```powershell
Get-ChildItem C:\Users\captain\Documents | Sort-Object Length
````

🔹 `Get-ChildItem` retrieves **file objects** in the directory.  
🔹 The pipe (`|`) **passes** the objects to `Sort-Object`.  
🔹 `Sort-Object Length` sorts them **by file size**.

---

## **2. Filtering Data Using Where-Object**

### **Syntax:**

```powershell
Get-ChildItem | Where-Object { $_.Property -ComparisonOperator Value }
```

🔹 `$_` represents the **current object** being processed.  
🔹 `Where-Object` filters the objects **based on conditions**.

### **Example: List Only `.txt` Files**

```powershell
Get-ChildItem C:\Users\captain\Documents | Where-Object { $_.Extension -eq ".txt" }
```

🔹 This **filters** only files with `.txt` extension.

---

## **3. Comparison Operators**

PowerShell supports various **comparison operators** for filtering:

| Operator | Meaning                                 | Example                                    |
| -------- | --------------------------------------- | ------------------------------------------ |
| `-eq`    | Equal to                                | `Where-Object { $_.Name -eq "notes.txt" }` |
| `-ne`    | Not equal to                            | `Where-Object { $_.Extension -ne ".log" }` |
| `-gt`    | Greater than                            | `Where-Object { $_.Length -gt 1MB }`       |
| `-ge`    | Greater than or equal                   | `Where-Object { $_.Length -ge 100KB }`     |
| `-lt`    | Less than                               | `Where-Object { $_.Length -lt 50KB }`      |
| `-le`    | Less than or equal                      | `Where-Object { $_.Length -le 10KB }`      |
| `-like`  | Wildcard match (`*` for any characters) | `Where-Object { $_.Name -like "*.log" }`   |

### **Example: Exclude `.log` Files**

```powershell
Get-ChildItem C:\Logs | Where-Object { $_.Extension -ne ".log" }
```

🔹 Lists **all files except `.log`**.

### **Example: List Large Files (Greater Than 500MB)**

```powershell
Get-ChildItem C:\Users\captain\Documents | Where-Object { $_.Length -gt 500MB }
```

🔹 Lists files **larger than 500MB**.

---

## **4. Selecting Properties Using Select-Object**

The `Select-Object` cmdlet **extracts specific properties** or **limits results**.

### **Example: Show Only File Names and Sizes**

```powershell
Get-ChildItem C:\Users\captain\Documents | Select-Object Name, Length
```

🔹 Outputs only **Name** and **Size** of each file.

### **Example: Limit Results to 5 Largest Files**

```powershell
Get-ChildItem C:\Users\captain\Documents | Sort-Object Length -Descending | Select-Object -First 5
```

🔹 Retrieves the **top 5 largest files**.

---

## **5. Finding the Largest File**

### **Exercise: Display the Largest File in `captain-cabin`**

```powershell
Get-ChildItem C:\Users\captain\Documents\captain-cabin | Sort-Object Length -Descending | Select-Object -First 1
```

🔹 Finds **the largest file** by sorting in **descending order** and selecting the **first result**.

---

## **6. Searching Text Using Select-String (PowerShell's `grep`)**

The `Select-String` cmdlet searches files for **specific patterns**, including **regular expressions**.

### **Example: Search for "Error" in a Log File**

```powershell
Select-String -Path C:\Logs\server.log -Pattern "Error"
```

🔹 Searches for `"Error"` in `server.log`.

### **Example: Use Regex to Find IP Addresses**

```powershell
Select-String -Path C:\Logs\server.log -Pattern "\b\d{1,3}\.\d{1,3}\.\d{1,3}\.\d{1,3}\b"
```

🔹 Finds **IPv4 addresses** in the file.

---

## **7. Combining Cmdlets for Advanced Filtering**

PowerShell allows **chaining multiple cmdlets** using pipes (`|`).

### **Example: Find the 3 Largest `.log` Files in a Directory**

```powershell
Get-ChildItem C:\Logs -Filter *.log | Sort-Object Length -Descending | Select-Object -First 3
```

🔹 Filters for **log files**, **sorts** by size, and **selects the top 3**.

---

## **Summary**

|Task|Cmdlet|
|---|---|
|List files|`Get-ChildItem`|
|Sort files by size|`Sort-Object Length`|
|Filter by extension|`Where-Object { $_.Extension -eq ".txt" }`|
|Find large files|`Where-Object { $_.Length -gt 100MB }`|
|Show file name & size|`Select-Object Name, Length`|
|Find the largest file|`Sort-Object Length -Descending|
|Search for text|`Select-String -Path file.txt -Pattern "error"`|
|Find IPs in a log|`Select-String -Path logs.txt -Pattern "\b\d{1,3}\.\d{1,3}\.\d{1,3}\.\d{1,3}\b"`|

🚀 **Next Steps**: Try building your own **cmdlet pipelines** to process and analyze files efficiently!

---
# **5. PowerShell: Retrieving System and Network Information**

PowerShell provides **cmdlets** to **retrieve and manage system information**, helping IT professionals **automate administrative tasks**.

---

## **1. Retrieving System Information**
### **🖥️ Get Comprehensive System Details**
```powershell
Get-ComputerInfo
````

🔹 Returns **detailed system info**, including:

- **OS Version**
- **Hardware Specifications**
- **BIOS Information**

💡 **Alternative**: The `systeminfo` command (Windows CMD) provides similar details but is **less structured**.

### **🔍 List All Local Users**

```powershell
Get-LocalUser
```

🔹 Retrieves a list of all **local user accounts**, including:

- **Username**
- **Account Status** (Enabled/Disabled)
- **Description**

💡 **Alternative**:

```powershell
net user
```

(Traditional Windows CMD command)

---

## **2. Retrieving Network Configuration**

PowerShell provides powerful **networking cmdlets** as an alternative to `ipconfig`.

### **🌐 Get Detailed Network Configuration**

```powershell
Get-NetIPConfiguration
```

🔹 Displays network interface details, including:

- **IP Address**
- **DNS Servers**
- **Default Gateway**
- **Interface Name**

💡 **Alternative**:

```powershell
ipconfig /all
```

(Traditional Windows CMD command)

### **📌 Get IP Address Details**

```powershell
Get-NetIPAddress
```

🔹 Retrieves details for **all assigned IP addresses**, including:

- **Active and inactive IPs**
- **IPv4 & IPv6 Addresses**
- **Interface Index**

💡 **Example: Show Only Active IPv4 Addresses**

```powershell
Get-NetIPAddress | Where-Object { $_.AddressFamily -eq "IPv4" -and $_.PrefixOrigin -ne "WellKnown" }
```

---

## **3. Summary of Cmdlets**

|Task|PowerShell Cmdlet|CMD Equivalent|
|---|---|---|
|Retrieve full system info|`Get-ComputerInfo`|`systeminfo`|
|List all local users|`Get-LocalUser`|`net user`|
|View network config|`Get-NetIPConfiguration`|`ipconfig /all`|
|View all IPs|`Get-NetIPAddress`|`ipconfig`|

---

🚀 **Next Steps**: Try these commands in **PowerShell** and explore their output. You can combine them with **filtering cmdlets** like `Select-Object` and `Where-Object` for more refined results!

---
# **6. Advanced System Monitoring with PowerShell**

PowerShell provides **cmdlets** to monitor **running processes, services, active network connections, and file integrity**. These are **essential** for **system administration, security analysis, and incident response**.

---

## **1. Monitoring Running Processes**
### **🖥️ Get All Active Processes**
```powershell
Get-Process
````

🔹 Displays **running processes**, including:

- **CPU usage**
- **Memory consumption**
- **Process ID (PID)**

💡 **Filter by Process Name**

```powershell
Get-Process -Name "notepad"
```

💡 **Sort by CPU Usage (Descending)**

```powershell
Get-Process | Sort-Object CPU -Descending
```

💡 **Kill a Process by Name**

```powershell
Stop-Process -Name "notepad" -Force
```

---

## **2. Managing Services**

### **⚙️ Get Service Status**

```powershell
Get-Service
```

🔹 Lists **all services**, including:

- **Running / Stopped Status**
- **Service Name & Display Name**

💡 **Filter Running Services Only**

```powershell
Get-Service | Where-Object { $_.Status -eq "Running" }
```

💡 **Start a Service**

```powershell
Start-Service -Name "wuauserv"  # Windows Update
```

💡 **Stop a Service**

```powershell
Stop-Service -Name "Spooler" -Force  # Stops Print Spooler
```

---

## **3. Monitoring Network Connections**

### **🌐 Get Active TCP Connections**

```powershell
Get-NetTCPConnection
```

🔹 Displays:

- **Local & Remote IPs**
- **Listening / Established Connections**
- **Process IDs (PIDs)**

💡 **Find Open Ports**

```powershell
Get-NetTCPConnection | Where-Object { $_.State -eq "Listen" }
```

💡 **Identify Suspicious Connections**

```powershell
Get-NetTCPConnection | Where-Object { $_.RemoteAddress -ne "0.0.0.0" }
```

---

## **4. Verifying File Integrity**

### **🔍 Get File Hash (Forensic Analysis)**

```powershell
Get-FileHash -Path "C:\Windows\System32\cmd.exe" -Algorithm SHA256
```

🔹 Useful for:

- **Checking File Integrity**
- **Detecting Malware Tampering**
- **Incident Response / Forensics**

💡 **Compare File Hashes**

```powershell
(Get-FileHash "C:\Windows\System32\cmd.exe").Hash -eq (Get-FileHash "C:\Temp\cmd.exe").Hash
```

---

## **5. Summary of Cmdlets**

|Task|PowerShell Cmdlet|Use Case|
|---|---|---|
|List all running processes|`Get-Process`|System monitoring|
|Start/Stop a service|`Get-Service`|Service troubleshooting|
|Check active network connections|`Get-NetTCPConnection`|Incident response|
|Get file hash (SHA256)|`Get-FileHash`|Malware analysis|

---

🚀 **Next Steps:**

- Run these commands on your system to see real-time data.
- Try **filtering** (`Where-Object`) and **sorting** (`Sort-Object`) to refine results.
- Use **`Get-Help <cmdlet>`** to explore additional options.

🔎 **PowerShell isn't just an admin tool—it’s a powerful forensic and security utility!**

---
# **7. PowerShell Scripting & Remote Execution**

## **1. What is Scripting?**
Scripting in **PowerShell** is the process of writing a series of commands in a file to automate tasks. It helps:
- **Save time** by automating repetitive actions.
- **Reduce errors** by avoiding manual input.
- **Enhance security** by enforcing policies or analyzing logs.

Scripts are typically saved as **`.ps1`** files and can be executed within PowerShell.

### **💡 Basic PowerShell Script Example**
```powershell
# Save as script.ps1
Write-Host "Hello, PowerShell scripting!"
Get-Date
````

Run the script in PowerShell:

```powershell
.\script.ps1
```

---

## **2. Why is PowerShell Scripting Important for Cyber Security?**

PowerShell scripting plays a **crucial role** in cyber security:

|Role|Use Case|
|---|---|
|**🔵 Blue Team (Defensive)**|Log analysis, anomaly detection, system monitoring|
|**🔴 Red Team (Offensive)**|System enumeration, remote command execution, defense evasion|
|**🛠️ System Administrators**|Automate security policies, enforce configurations, monitor network health|

---

## **3. Remote Execution with `Invoke-Command`**

`Invoke-Command` is one of **PowerShell’s most powerful cmdlets**, allowing **remote command execution**.

### **📌 Example 1: Run a Script on a Remote Machine**

```powershell
Invoke-Command -ComputerName "TargetPC" -FilePath "C:\Scripts\check-logs.ps1"
```

🔹 **Use case:** Run a script that analyzes logs remotely.

---

### **📌 Example 2: Execute a Single Command on a Remote Machine**

```powershell
Invoke-Command -ComputerName "TargetPC" -ScriptBlock { Get-Process }
```

🔹 **Use case:** List running processes on `TargetPC`.

---

### **📌 Example 3: Execute a Command on Multiple Machines**

```powershell
$computers = @("PC1", "PC2", "PC3")
Invoke-Command -ComputerName $computers -ScriptBlock { Get-Service -Name "WinDefend" }
```

🔹 **Use case:** Check Windows Defender status on multiple machines.

---

## **4. Security Considerations for Remote Execution**

⚠️ **By default, remote PowerShell execution is restricted**. To allow it:

```powershell
Enable-PSRemoting -Force
```

✅ **Authentication is required** when executing commands remotely. Use:

```powershell
Invoke-Command -ComputerName "TargetPC" -Credential (Get-Credential) -ScriptBlock { Get-Process }
```

This prompts for credentials before execution.

---

## **5. Summary**

|Command|Description|
|---|---|
|`Invoke-Command`|Run commands on remote machines|
|`Enable-PSRemoting -Force`|Enable PowerShell Remoting|
|`-FilePath`|Run a script on a remote system|
|`-ScriptBlock`|Execute inline PowerShell commands remotely|

---

🚀 **Next Steps:**

- **Try writing a simple PowerShell script (`.ps1`)** and execute it.
- **Experiment with `Invoke-Command` on a local or test system.**
- **Explore more PowerShell cmdlets** with `Get-Help Invoke-Command -Examples`.

🔎 **PowerShell is an incredibly powerful tool for security professionals—whether for automation, system monitoring, or penetration testing!**