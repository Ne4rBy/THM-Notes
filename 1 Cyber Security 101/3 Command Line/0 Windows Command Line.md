# **Mastering Windows Command Prompt (cmd.exe)**

## **1. Why Use a Command-Line Interface (CLI)?**
While **Graphical User Interfaces (GUIs)** are intuitive and user-friendly, **Command-Line Interfaces (CLIs)** offer:
✔ **Speed & Efficiency** – Faster than navigating through menus.  
✔ **Lower Resource Usage** – Uses minimal system resources.  
✔ **Automation** – Easily repeat tasks using **batch files or scripts**.  
✔ **Remote Management** – Works well over **SSH**, even on low-bandwidth networks.  

> Example: Finding Your IP Address  
> - **GUI:** Navigate through multiple menus.  
> - **CLI:** Just type `ipconfig` and press **Enter**.

---

## **2. Learning Objectives**
This guide will cover essential `cmd.exe` commands to:
- 📌 **Display system information**
- 📌 **Check and troubleshoot network configuration**
- 📌 **Manage files and folders**
- 📌 **Check running processes**

---

## **3. Command Basics**
- **Opening Command Prompt (`cmd.exe`)**
  - Press `Win + R`, type `cmd`, and hit **Enter**.
  - Or search for **Command Prompt** in the Start Menu.
  
- **Common Navigation Commands**
  | **Command** | **Description** |
  |------------|----------------|
  | `dir` | List files in the current directory |
  | `cd` | Change directory (`cd C:\Windows`) |
  | `cd ..` | Move up one directory level |
  | `cls` | Clear the screen |

---

## **4. Displaying System Information**
| **Command** | **Description** |
|------------|----------------|
| `systeminfo` | Show system details (OS, uptime, installed updates, etc.) |
| `hostname` | Display computer name |
| `whoami` | Show logged-in username |

---

## **5. Checking Network Configuration**
| **Command** | **Description** |
|------------|----------------|
| `ipconfig` | Show basic network details (IP, subnet mask, gateway) |
| `ipconfig /all` | Detailed network info (MAC, DNS, DHCP) |
| `ping <hostname/IP>` | Test connectivity to a host (e.g., `ping google.com`) |
| `tracert <hostname/IP>` | Show route taken to reach a destination |
| `netstat -an` | Show active network connections |
| `nslookup <domain>` | Find IP address of a domain |

---

## **6. Managing Files and Folders**
| **Command** | **Description** |
|------------|----------------|
| `mkdir <folder>` | Create a new folder |
| `rmdir <folder>` | Delete a folder |
| `del <file>` | Delete a file |
| `copy <file1> <file2>` | Copy file to a new location |
| `move <file> <folder>` | Move file to a folder |

---

## **7. Checking Running Processes**
| **Command** | **Description** |
|------------|----------------|
| `tasklist` | Show running processes |
| `taskkill /IM <process>.exe /F` | Kill a process by name |
| `taskkill /PID <processID> /F` | Kill a process by ID |

---

## **8. Summary**
✔ `cmd.exe` is a powerful tool for **system administration** and **troubleshooting**.  
✔ It offers **speed, automation, and efficiency** compared to a GUI.  
✔ Mastering CLI commands helps with **networking, file management, and process control**.  

🚀 **Start practicing these commands today to enhance your Windows administration skills!**

---
# **2. Windows Command Line - System Information & Navigation**

## **1. Checking System Paths**
Before executing commands, they must be within the **Windows Path**.  
To check the system’s configured paths, use:
```cmd
set
````

Look for the line starting with **Path=** to see directories where Windows will search for executables.

---

## **2. Checking Windows Version**

To determine the Windows OS version, use:

```cmd
ver
```

Example Output:

```
Microsoft Windows [Version 10.0.19044.1706]
```

---

## **3. Displaying Detailed System Information**

To get an overview of the system, including OS details, processor, memory, and network configurations:

```cmd
systeminfo
```

- This outputs information such as:
    - **OS Name & Version**
    - **Registered Owner**
    - **System Manufacturer & Model**
    - **Processor Details**
    - **Available Physical Memory**
    - **Network Adapter Configuration**

📌 **Tip:** You can **filter** results using:

```cmd
systeminfo | find "OS Name"
```

This displays only the OS name.

---

## **4. Viewing Installed Drivers**

List all installed drivers using:

```cmd
driverquery
```

Since the output might be long, **paginate** it with:

```cmd
driverquery | more
```

- Press **Space Bar** to scroll page by page.
- Press **CTRL + C** to exit.

---

## **5. Helpful Commands**

|**Command**|**Description**|
|---|---|
|`help`|Lists all available commands in `cmd.exe`|
|`help <command>`|Provides details about a specific command|
|`cls`|Clears the screen|
|`<command> /?`|Displays help documentation for a specific command|

📌 **Example:**

```cmd
help dir
```

or

```cmd
dir /?
```

Provides usage details for the `dir` command.

---

## **6. Summary**

✔ Use `set` to check **Windows Path**.  
✔ Use `ver` for **OS Version**.  
✔ Use `systeminfo` for **detailed system specs**.  
✔ Use `driverquery | more` to **list drivers page by page**.  
✔ Use `help <command>` or `<command> /?` for **built-in command documentation**.

🚀 **Continue exploring Windows CLI to improve your troubleshooting skills!**

---

# **3. Windows Command Line - Networking Commands**

## **1. Checking Network Configuration**
To view basic network details such as **IP address, subnet mask, and default gateway**, use:
```cmd
ipconfig
````

For **detailed** network information, including **DNS servers, MAC addresses, and DHCP status**, use:

```cmd
ipconfig /all
```

Example Output:

```
Ethernet adapter Ethernet:
   Connection-specific DNS Suffix  . :
   IPv4 Address. . . . . . . . . . . : 192.168.1.100
   Subnet Mask . . . . . . . . . . . : 255.255.255.0
   Default Gateway . . . . . . . . . : 192.168.1.1
```

---

## **2. Network Troubleshooting**

### **2.1. Checking Internet Connectivity (Ping)**

To check if your system can reach a particular server:

```cmd
ping example.com
```

- Sends **ICMP echo requests** to verify connectivity.
- If responses are received, **the target is reachable**.

Example Output:

```
Reply from 93.184.216.34: bytes=32 time=78ms TTL=52
```

Use `ping -t example.com` to continuously ping until manually stopped.

---

### **2.2. Tracing Network Route (Tracert)**

To track the **hops (routers) taken** to reach a target:

```cmd
tracert example.com
```

- Useful for detecting **latency issues and network bottlenecks**.
- Lists each router (hop) along the path.

Example Output:

```
Tracing route to example.com over a maximum of 30 hops:
1     1 ms     1 ms     1 ms  192.168.1.1
2    10 ms     9 ms    11 ms  203.0.113.1
3    78 ms    75 ms    77 ms  example.com [93.184.216.34]
```

---

## **3. Domain Name Resolution**

### **3.1. Looking Up Domain Names (NSLookup)**

To resolve a domain name to an **IP address**, use:

```cmd
nslookup example.com
```

To query a **specific DNS server**, use:

```cmd
nslookup example.com 1.1.1.1
```

- Useful for **troubleshooting DNS resolution issues**.

Example Output:

```
Non-authoritative answer:
Name:    example.com
Address: 93.184.216.34
```

---

## **4. Viewing Active Network Connections**

### **4.1. Checking Network Connections (Netstat)**

To view **all active connections**:

```cmd
netstat
```

For **detailed** information, use:

```cmd
netstat -abon
```

|**Option**|**Description**|
|---|---|
|`-a`|Shows all connections and **listening ports**|
|`-b`|Displays the **executable name** for each connection|
|`-o`|Shows the **Process ID (PID)** for each connection|
|`-n`|Displays IPs and ports in **numeric format**|

Example Output:

```
Proto  Local Address          Foreign Address        State       PID
TCP    192.168.1.100:22       203.0.113.50:51234    ESTABLISHED 1234  (sshd.exe)
```

- Indicates that **SSH (sshd.exe) is listening on port 22**.

---

## **5. Summary**

✔ Use `ipconfig` for **basic** network details.  
✔ Use `ping` to **test connectivity**.  
✔ Use `tracert` to **trace routes**.  
✔ Use `nslookup` to **resolve domain names**.  
✔ Use `netstat -abon` to **view all connections & associated programs**.

🚀 **Mastering these commands will greatly enhance your Windows network troubleshooting skills!**

---
# **4. Windows Command Line - Working with Directories & Files**

## **1. Working With Directories**
### **1.1. Checking Your Current Directory**
To display the **current drive and directory**, use:
```cmd
cd
````

### **1.2. Listing Directory Contents**

To list files and folders in the **current directory**, use:

```cmd
dir
```

|**Option**|**Description**|
|---|---|
|`/a`|Show **hidden & system files**|
|`/s`|Show files **in all subdirectories**|

Example:

```cmd
dir /a
dir /s
```

### **1.3. Viewing Directory Structure as a Tree**

To **visually display** directories and subdirectories:

```cmd
tree
```

📌 **Note:** The `tree` command works best in a structured folder.

---

### **1.4. Changing Directories**

To navigate to a **specific directory**:

```cmd
cd folder_name
```

Example:

```cmd
cd Documents
```

To **go up one level**:

```cmd
cd ..
```

To return to the **root directory**:

```cmd
cd \
```

To navigate to a **specific path**:

```cmd
cd C:\Users\YourName\Documents
```

---

### **1.5. Creating & Deleting Directories**

To **create a new directory**:

```cmd
mkdir new_folder
```

To **delete a directory** (only if empty):

```cmd
rmdir empty_folder
```

To delete a directory **with all contents**:

```cmd
rmdir /s folder_name
```

---

## **2. Working With Files**

### **2.1. Viewing File Contents**

To display a file’s content:

```cmd
type filename.txt
```

For **longer files**, use:

```cmd
more filename.txt
```

📌 **Navigation in `more` command:**

- **Spacebar** → Move **one page** down
- **Enter** → Move **one line** down
- **Ctrl + C** → **Exit**

---

### **2.2. Copying Files**

To copy a file:

```cmd
copy source_file destination_folder
```

Example:

```cmd
copy notes.txt C:\Backup
```

To copy **all files of a certain type**, use `*`:

```cmd
copy *.txt C:\TextFiles
```

🔹 **Wildcard (`*`) Explanation:**

- `*.txt` → **All `.txt` files**
- `file.*` → **All files named "file" with any extension**

---

### **2.3. Moving Files**

To move a file:

```cmd
move source_file destination_folder
```

Example:

```cmd
move report.docx C:\Work
```

---

### **2.4. Deleting Files**

To delete a file:

```cmd
del filename.txt
```

To delete **multiple files**:

```cmd
del *.log
```

To delete **all files in a directory**:

```cmd
del /s /q C:\Logs
```

|**Option**|**Description**|
|---|---|
|`/s`|Delete **all files in subdirectories**|
|`/q`|**Quiet mode** (no confirmation)|

---

## **3. Summary**

✔ Use `cd`, `dir`, and `tree` to navigate directories.  
✔ Use `mkdir` and `rmdir` to create and remove folders.  
✔ Use `type` and `more` to view file contents.  
✔ Use `copy` and `move` to organize files.  
✔ Use `del` to remove unwanted files.

🚀 **Mastering these commands will enhance your Windows command-line efficiency!**

----
# **5. Windows Command Line - Managing Processes with Tasklist & Taskkill**

## **1. Listing Running Processes**
To list **all running processes**, use:
```cmd
tasklist
````

Since the output can be very **long**, use filtering.

---

## **2. Filtering Process List**

You can filter processes based on criteria using `/FI`:

### **2.1. Filtering by Process Name**

To display processes **matching a specific name**:

```cmd
tasklist /FI "imagename eq process_name.exe"
```

Example:

```cmd
tasklist /FI "imagename eq sshd.exe"
```

🔹 **Explanation:**

- `/FI` → Apply a **filter**.
- `"imagename eq sshd.exe"` → **Only show `sshd.exe`** processes.

### **2.2. Filtering by Memory Usage**

To display **processes using more than 50MB RAM**:

```cmd
tasklist /FI "memusage gt 50000"
```

🔹 `gt` → **Greater than**  
🔹 Memory usage in **kilobytes (KB)** (50MB = 50,000KB)

### **2.3. Filtering by Running User**

To display processes **running under a specific user**:

```cmd
tasklist /FI "username eq Administrator"
```

### **2.4. Filtering by Process ID (PID)**

To show a process **with a specific PID**:

```cmd
tasklist /FI "pid eq 1234"
```

---

## **3. Killing Processes**

Once you have the **Process ID (PID)**, you can terminate it.

### **3.1. Kill a Process by PID**

To kill a process using its PID:

```cmd
taskkill /PID 4567
```

🔹 This will **forcefully terminate** the process.

### **3.2. Kill a Process by Name**

To **terminate all instances** of a program:

```cmd
taskkill /IM process_name.exe
```

Example:

```cmd
taskkill /IM notepad.exe
```

### **3.3. Force Kill a Process**

Some processes might **not terminate** normally. To force kill:

```cmd
taskkill /F /IM process_name.exe
```

or

```cmd
taskkill /F /PID 4567
```

|**Option**|**Description**|
|---|---|
|`/F`|**Force kill** the process|
|`/IM`|Kill by **image name** (e.g., `notepad.exe`)|
|`/PID`|Kill by **process ID** (e.g., `4567`)|

---

## **4. Summary**

✔ Use `tasklist` to **view running processes**.  
✔ Apply **filters** with `/FI` to find specific processes.  
✔ Use `taskkill /PID` or `taskkill /IM` to **terminate processes**.  
✔ Add `/F` to **forcefully kill** unresponsive processes.

🚀 **With these commands, you can manage Windows processes efficiently!**