# **1. Editing Text in Linux: Nano and VIM**

When working in a Linux environment, editing text files is an essential skill. While `echo` and `>`/`>>` operators are useful for quick edits, they become inefficient for handling multi-line files. Instead, we use **terminal-based text editors**, such as **Nano** and **VIM**.

---

## **1. Nano: A Beginner-Friendly Editor**

📌 **Why Use Nano?**

- Easy to use with minimal learning curve.
- Provides basic editing features like **searching, copying, pasting, and jumping to specific lines**.
- Available on most Linux distributions by default.

### **Opening a File in Nano**

```bash
nano filename
```

If `filename` does not exist, Nano will create a new file with that name.

### **Basic Nano Commands**

|Action|Command|
|---|---|
|Save (Write changes)|`CTRL + O` (then press Enter)|
|Exit|`CTRL + X`|
|Search|`CTRL + W`|
|Cut a line|`CTRL + K`|
|Paste a line|`CTRL + U`|
|Show line numbers|`CTRL + _` (then enter line number)|

🔍 **Example:** Editing a File with Nano

1. Open a file:
```bash
nano example.txt
```

2. Type or modify text.
3. Save changes (`CTRL + O` → Enter).
4. Exit Nano (`CTRL + X`).

---

## **2. VIM: A More Powerful Editor**

📌 **Why Use VIM?**

- **Highly customizable** (can modify keybindings).
- **Syntax highlighting** (useful for coding).
- **Works on all terminals** (even when Nano isn't installed).

### **Opening a File in VIM**

```bash
vim filename
```

Like Nano, this will create a new file if it doesn’t exist.

### **VIM Modes**

|Mode|Description|
|---|---|
|**Normal Mode**|Default mode for navigation and commands.|
|**Insert Mode**|Allows typing/editing text (press `i` to enter).|
|**Command Mode**|Executes commands like save, exit (accessed with `:`).|

### **Basic VIM Commands**

|Action|Command|
|---|---|
|Enter Insert Mode|`i`|
|Save|`:w`|
|Exit|`:q`|
|Save and exit|`:wq` or `ZZ`|
|Quit without saving|`:q!`|
|Search for text|`/search_term`|

🔍 **Example:** Editing a File with VIM

1. Open a file:
```bash
vim example.txt
```

2. Press `i` to enter Insert Mode.
3. Modify the text.
4. Press `ESC` to return to Normal Mode.
5. Save changes (`:w`) and exit (`:q`).

---

## **Nano vs. VIM: Which One to Use?**

|Feature|Nano|VIM|
|---|---|---|
|Learning Curve|Easy|Steep|
|Customization|Limited|Highly customizable|
|Syntax Highlighting|No|Yes|
|Availability|May not be installed on minimal systems|Always available|
|Best For|Quick edits|Advanced editing & scripting|

---

## **Conclusion**

- **Nano** is ideal for beginners and quick edits.
- **VIM** is more powerful but requires practice.
- Learning both editors improves flexibility in different Linux environments.

For those looking to **enhance their Linux skills**, mastering **VIM** can be beneficial in long-term system administration and scripting. 🚀

---
# **2. Transferring Files in Linux**

In Linux, transferring files is a crucial skill, whether you're downloading from the internet, transferring between systems, or serving files for others to access. This guide covers:

- **Downloading files using `wget`**
- **Transferring files using `scp`**
- **Serving files with Python’s `http.server`**

---

## **1. Downloading Files with `wget`**

📌 **What is `wget`?**  
`wget` is a command-line tool used to download files from the web using **HTTP, HTTPS, and FTP**.

### **Basic Syntax**

```bash
wget <URL>
```

For example, to download a text file:

```bash
wget https://assets.tryhackme.com/additional/linux-fundamentals/part3/myfile.txt
```

### **Useful `wget` Options**

|Option|Description|
|---|---|
|`-O filename`|Save file with a different name.|
|`-c`|Continue an interrupted download.|
|`-q`|Quiet mode (no output).|
|`-r`|Download recursively (for entire directories).|

🔍 **Example:** Save a file as `newfile.txt`

```bash
wget -O newfile.txt https://example.com/file.txt
```

## **2. Transferring Files Securely with `scp`**

📌 **What is `scp`?**  
`scp` (Secure Copy) allows you to **transfer files securely** between a local and remote system using **SSH authentication and encryption**.

### **Basic Syntax**

```bash
scp <source> <destination>
```

### **Copy a File from Local to Remote**

Assuming:

- **Local file**: `important.txt`
- **Remote machine**: `192.168.1.30`
- **Remote user**: `ubuntu`
- **Destination path**: `/home/ubuntu/transferred.txt`

Run:

```bash
scp important.txt ubuntu@192.168.1.30:/home/ubuntu/transferred.txt
```

### **Copy a File from Remote to Local**

Assuming:

- **Remote file**: `/home/ubuntu/documents.txt`
- **Save as local file**: `notes.txt`

Run:

```bash
scp ubuntu@192.168.1.30:/home/ubuntu/documents.txt notes.txt
```

### **Useful `scp` Options**

|Option|Description|
|---|---|
|`-r`|Recursively copy directories.|
|`-P <port>`|Specify SSH port.|
|`-v`|Enable verbose output.|

🔍 **Example:** Copy a directory from local to remote

```bash
scp -r myfolder ubuntu@192.168.1.30:/home/ubuntu/
```

## **3. Serving Files Using Python’s HTTP Server**

📌 **What is Python’s `http.server`?**  
Python provides a **lightweight web server** to serve files in a directory, making them accessible for download.

### **Starting a Simple HTTP Server**

```bash
python3 -m http.server 8000
```

- This serves files in the **current directory** on **port 8000**.
- Accessible via `http://<your-ip>:8000`.

### **Downloading a File from the Server**

If the file `example.txt` is in the directory, you can retrieve it using `wget`:

```bash
wget http://10.10.94.251:8000/example.txt
```

### **Limitations of `http.server`**

- No directory indexing (you must know the file name).
- No authentication or encryption.
- No advanced features like logging or file upload.

🔍 **Alternative:** **Updog** (A more advanced lightweight web server).

---

## **Summary**

|Method|Use Case|Example Command|
|---|---|---|
|`wget`|Downloading files from the internet|`wget <URL>`|
|`scp`|Secure file transfer over SSH|`scp file.txt user@remote:/path/`|
|`http.server`|Serving files over HTTP|`python3 -m http.server 8000`|

Each method has its strengths depending on your needs. **`wget`** is great for fetching files, **`scp`** ensures secure file transfers, and **`http.server`** is a quick way to share files. 🚀

----
# **3. Managing Processes in Linux**

Processes in Linux are managed by the kernel, and each running program is assigned a unique **Process ID (PID)**. This guide covers:

- **Viewing processes (`ps`, `top`)**
- **Managing processes (`kill`, `systemctl`)**
- **Foreground and background processes**

---

## **1. Viewing Processes**

### **Using `ps`**

The `ps` command provides a snapshot of active processes.

#### **Basic Usage**

```bash
ps
```

Shows processes running in the current terminal session.

#### **View All Processes (`aux` flag)**

```bash
ps aux
```

Displays processes run by all users, including system processes.

### **Using `top`**

Unlike `ps`, the `top` command provides **real-time monitoring** of processes.

```bash
top
```

- **Refreshing every 10 seconds**
- **Sortable using arrow keys**

---

## **2. Managing Processes**

### **Killing a Process (`kill`)**

To terminate a process, use:

```bash
kill <PID>
```

For example, to kill PID **1337**:

```bash
kill 1337
```

#### **Types of Kill Signals**

|Signal|Description|
|---|---|
|`SIGTERM`|Gracefully stops a process, allowing cleanup.|
|`SIGKILL`|Forces immediate termination.|
|`SIGSTOP`|Suspends a process.|

Example of forcefully killing a process:

```bash
kill -9 1337  # Equivalent to SIGKILL
```

## **3. How Processes Start**

### **Namespaces & Process Isolation**

The OS **isolates processes** using **namespaces**, ensuring they only access allowed resources.

### **The Init Process (`systemd`)**

- The **first process (PID 0)** is started at boot.
- **`systemd`** (common in Ubuntu) manages all processes.

---

## **4. Starting Processes at Boot (`systemctl`)**

To **start, stop, enable, or disable** services, use `systemctl`:

|Command|Description|
|---|---|
|`systemctl start <service>`|Start a service manually.|
|`systemctl stop <service>`|Stop a running service.|
|`systemctl enable <service>`|Start a service at boot.|
|`systemctl disable <service>`|Prevent a service from auto-starting.|

#### **Example: Managing Apache Web Server**

```bash
systemctl start apache2   # Start Apache
systemctl enable apache2  # Enable Apache on boot
```

---
## **5. Background & Foreground Processes**

### **Running a Command in the Background (`&`)**

```bash
echo "Hello, THM!" &
```

- Returns the **PID** instead of output.
- The process runs **without blocking** the terminal.

### **Pausing a Process (`Ctrl + Z`)**

- Suspends a running process.
- The terminal is **freed** for other commands.

### **Bringing a Process Back to Foreground (`fg`)**

```bash
fg
```

Resumes the last backgrounded process in the foreground.

---
## **Summary**

|Task|Command|
|---|---|
|View processes (user)|`ps`|
|View all processes|`ps aux`|
|Monitor processes in real-time|`top`|
|Kill a process|`kill <PID>`|
|Stop a process forcefully|`kill -9 <PID>`|
|Start a service|`systemctl start <service>`|
|Enable a service at boot|`systemctl enable <service>`|
|Run a command in the background|`command &`|
|Suspend a process|`Ctrl + Z`|
|Resume a background process|`fg`|

This guide provides essential commands to **monitor, manage, and control processes** effectively. 🚀

---
# **4. Scheduling Tasks with Crontab in Linux**

Crontabs allow users to schedule tasks that should run at specific intervals. This is useful for **automating backups, running scripts, or launching programs** on system boot.

---

## **1. Understanding Crontab Syntax**

Each **cron job** follows a **six-field format**:

|Field|Description|Example|
|---|---|---|
|**MIN**|Minute (0-59)|`0` (on the hour)|
|**HOUR**|Hour (0-23)|`*/12` (every 12 hours)|
|**DOM**|Day of the Month (1-31)|`*` (any day)|
|**MON**|Month (1-12)|`*` (any month)|
|**DOW**|Day of the Week (0-6, 0=Sunday)|`*` (any day)|
|**CMD**|Command to execute|`cp -R /home/user/Documents /var/backups/`|

### **Example: Backing Up a Folder Every 12 Hours**

```bash
0 */12 * * * cp -R /home/user/Documents /var/backups/
```

- Runs at **minute 0**, every **12 hours**, on **any day/month/week**.
- Uses `cp -R` to **copy files recursively**.

---

## **2. Special Crontab Operators**

|Symbol|Meaning|Example|
|---|---|---|
|`*`|Any value|`* * * * *` (every minute)|
|`*/N`|Every N intervals|`*/5 * * * *` (every 5 minutes)|
|`-`|Range|`0 9-17 * * *` (every hour between 9 AM - 5 PM)|
|`,`|Multiple values|`0 9,14,18 * * *` (at 9 AM, 2 PM, 6 PM)|

---

## **3. Managing Crontabs**

### **Editing a Crontab (`-e` flag)**

To edit a crontab for the **current user**, run:

```bash
crontab -e
```

- Opens a **text editor (Nano, Vim, etc.)**.
- Add cron jobs **line by line**.

### **Viewing Active Cron Jobs (`-l` flag)**

To list all scheduled cron jobs:

```bash
crontab -l
```

### **Removing All Cron Jobs (`-r` flag)**

To delete **all** scheduled tasks:

```bash
crontab -r
```

⚠ **Warning:** This removes all cron jobs **without confirmation**.

---

## **4. Using Online Crontab Helpers**

If you find cron syntax **confusing**, try:

- **[Crontab Generator](https://crontab-generator.org/)** – Creates cron expressions interactively.
- **[Cron Guru](https://crontab.guru/)** – Explains cron expressions.

---

## **Summary**

|Task|Command|
|---|---|
|Edit a crontab|`crontab -e`|
|List active cron jobs|`crontab -l`|
|Remove all cron jobs|`crontab -r`|
|Schedule a task every day at 3 AM|`0 3 * * * command`|
|Run a script every Monday at 8 AM|`0 8 * * 1 /path/to/script.sh`|

Crontabs are **powerful tools** for automating tasks efficiently in Linux! 🚀

---
# **5. Managing Packages & Software Repositories in Linux**

Linux distributions use **package managers** to install, update, and remove software efficiently. On **Debian-based systems** like Ubuntu, we use `apt` (Advanced Package Tool) to manage software repositories.

---

## **1. What Are Software Repositories?**

Repositories (`repos`) are collections of **precompiled software** maintained by **official vendors** or the **community**.

- Ubuntu has **default repositories** managed by Canonical.
- Users can **add third-party repositories** to install software not included by default.
- Software is **signed with GPG keys** to verify its integrity.

### **Viewing Enabled Repositories**

Ubuntu stores its repositories in `/etc/apt/sources.list` and `/etc/apt/sources.list.d/`.  
To view all enabled repositories, run:

```bash
cat /etc/apt/sources.list
ls /etc/apt/sources.list.d/
```

---
## **2. Adding & Removing Repositories**

### **Adding a Repository (`add-apt-repository`)**

The easiest way to add a repository is using:

```bash
sudo add-apt-repository ppa:PPA_Name/ppa
```

Example: Adding the `graphics-drivers` repository:

```bash
sudo add-apt-repository ppa:graphics-drivers/ppa
```

- PPAs (**Personal Package Archives**) are hosted on **Launchpad** (Ubuntu’s repository platform).

### **Removing a Repository**

To remove a repository:

```bash
sudo add-apt-repository --remove ppa:PPA_Name/ppa
```

Example:

```bash
sudo add-apt-repository --remove ppa:graphics-drivers/ppa
```

---
## **3. Manually Adding a Repository (Example: Sublime Text)**

Some software vendors provide **custom repositories**. Let’s add the **Sublime Text** repository manually.

### **Step 1: Add the GPG Key**

```bash
wget -qO - https://download.sublimetext.com/sublimehq-pub.gpg | sudo apt-key add -
```

- The **GPG key** ensures that Ubuntu **trusts the repository**.

### **Step 2: Add the Repository to Sources List**

```bash
echo "deb https://download.sublimetext.com/ apt/stable/" | sudo tee /etc/apt/sources.list.d/sublime-text.list
```

**Step 3: Update Repository Index**

```bash
sudo apt update
```

- This updates `apt` so it recognizes the new repository.

### **Step 4: Install the Software**

```bash
sudo apt install sublime-text
```

### **Removing a Manually Added Repository**

- Delete the repository file:

```bash
sudo rm /etc/apt/sources.list.d/sublime-text.list
```

- Update `apt`:

```bash
sudo apt update
```

- Uninstall the package:

```bash
sudo apt remove sublime-text
```

---
## **4. Installing & Removing Packages with `apt`**

### **Installing a Package**

```bash
sudo apt install package-name
```

Example:

```bash
sudo apt install vim
```

### **Removing a Package**

```bash
sudo apt remove package-name
```

Example:

```bash
sudo apt remove vim
```

### **Removing a Package and Its Configuration Files**

```bash
sudo apt purge package-name
```

### **Updating the System**

```bash
sudo apt update       # Refresh package lists  
sudo apt upgrade      # Install updates for installed software  
sudo apt full-upgrade # Upgrade the entire system  
```

---
## **Summary**

|Task|Command|
|---|---|
|Add a repository|`sudo add-apt-repository ppa:PPA_Name/ppa`|
|Remove a repository|`sudo add-apt-repository --remove ppa:PPA_Name/ppa`|
|Add a GPG key|`wget -qO - URL|
|Manually add a repo|`echo "deb URL"|
|Update package list|`sudo apt update`|
|Install a package|`sudo apt install package-name`|
|Remove a package|`sudo apt remove package-name`|
|Purge a package (remove configs)|`sudo apt purge package-name`|

With these commands, you can easily **manage software and repositories** 🚀

---

# **6. Understanding Log Files in Linux**

Log files in Linux provide critical **system monitoring and security insights**. These logs, located in **`/var/log/`**, store information about system activity, user actions, and service events.

---

## **1. What Are Log Files?**

- **Log files** track **system events, user activity, and application/service behavior**.
- Linux **automatically rotates logs** to prevent excessive file growth.
- Logs are useful for **debugging, performance monitoring, and security investigations**.

---

## **2. Where Are Logs Stored? (`/var/log/` Directory)**

📌 **Most logs are stored in `/var/log/`**

### **Examples of Important Logs**

|Log File|Description|
|---|---|
|`/var/log/auth.log`|Authentication logs (login attempts, `sudo` usage).|
|`/var/log/syslog`|General system messages (used for debugging).|
|`/var/log/kern.log`|Kernel logs (hardware, driver, and system errors).|
|`/var/log/dmesg`|Kernel boot messages (useful for debugging boot issues).|
|`/var/log/wtmp`|Records all login attempts (use `last` to read it).|

---

## **3. Service-Specific Logs**

### **Apache Web Server Logs (`/var/log/apache2/`)**

|Log File|Purpose|
|---|---|
|`/var/log/apache2/access.log`|Tracks all incoming requests to the web server.|
|`/var/log/apache2/error.log`|Records server errors and misconfigurations.|

#### **Example: Checking the Last 10 Access Log Entries**

```bash
tail -n 10 /var/log/apache2/access.log
```

---
### **Fail2Ban Logs (`/var/log/fail2ban.log`)**

Fail2Ban **monitors brute-force attacks** and bans suspicious IPs.

#### **Example: Viewing the Last Few Failed Attempts**

```bash
tail -n 20 /var/log/fail2ban.log
```

---
### **Firewall Logs (UFW - `/var/log/ufw.log`)**

UFW (Uncomplicated Firewall) logs network activity and blocked traffic.

#### **Example: Checking the Last 10 Firewall Events**

```bash
tail -n 10 /var/log/ufw.log
```

---
## **4. Monitoring Logs in Real-Time (`tail -f`)**

To **watch log files live**, use:

```bash
tail -f /var/log/syslog
```

This is useful for **tracking real-time system events**.

✅ **Example: Monitoring Authentication Logs in Real-Time**

```bash
tail -f /var/log/auth.log
```

---
## **5. Searching Through Logs (`grep`)**

🔍 **Example: Finding Failed Login Attempts**

```bash
grep "Failed password" /var/log/auth.log
```

🔍 **Example: Finding SSH Logins from a Specific IP**

```bash
grep "Accepted password" /var/log/auth.log | grep "192.168.1.100"
```

---
## **6. Summary of Log Management Commands**

|Command|Description|
|---|---|
|`ls /var/log/`|List available log files.|
|`tail -n 10 /var/log/syslog`|View the last 10 lines of `syslog`.|
|`tail -f /var/log/auth.log`|Monitor authentication logs in real-time.|
|`grep "Failed password" /var/log/auth.log`|Search for failed login attempts.|
|`journalctl -u apache2 --since today`|View today’s logs for Apache service.|

Log files are essential for **troubleshooting, security auditing, and system monitoring**. 🚀

---
