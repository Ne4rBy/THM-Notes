# **1. Commands, Arguments, and Flags**

In Linux, many commands allow for **arguments** to be provided. These arguments are identified by a **hyphen (-)** followed by a keyword, known as **flags** or **switches**. These flags modify the behavior of the command, allowing for more flexibility and functionality.

---

## **1. Default Behavior of Commands**

By default, commands perform their basic behavior unless specified otherwise. For example:

- The `ls` command lists the contents of the current working directory.
    
- By default, `ls` does not show hidden files (files or folders starting with a dot `.`).
    

---

## **2. Using Flags to Extend Command Behavior**

Flags allow you to customize how a command works. For example:

- Using `ls -a` (or `ls --all`) reveals hidden files and folders in addition to the visible ones.
    
- Hidden files and folders are typically configuration files or system files that are not meant to be modified by regular users.
    

### **2.1 Example**

- Without flags:
```bash
$ ls
folder1
```

Output: Only `folder1` is shown.
   
- With the `-a` flag:
```bash
$ ls -a
.  ..  .hiddenfolder  folder1
``` 

- Output: Hidden files and folders (e.g., `.hiddenfolder`) are now visible.
    

---

## **3. Getting Help with Commands**

Most commands that accept flags also provide a `--help` option. This option lists the possible flags, their descriptions, and examples of how to use them.

### **3.1 Example**

```bash
$ ls --help
```

Output: A brief description of the `ls` command and its available flags.

---

## **4. The Man(ual) Page**

The `--help` option is a simplified version of the **manual page** (or **man page**), which contains detailed documentation for Linux commands and applications. To access the full manual for a command, use the `man` command followed by the command name.

#### **Example**

```bash
$ man ls
```

Output: The full manual page for the `ls` command, including detailed descriptions of all flags, usage examples, and related commands.

---

### **Summary**

- **Flags** (or **switches**) modify the behavior of commands (e.g., `ls -a` to show hidden files).
    
- The `--help` option provides a quick overview of a command's usage and available flags.
    
- The `man` command provides detailed documentation for commands and applications, accessible both on the Linux machine and online.

---
# **2. Filesystem Management in Linux**

Linux provides powerful commands for managing files and directories efficiently. This guide covers:

- **Creating files and folders** (`touch`, `mkdir`)
- **Moving and copying files and folders** (`mv`, `cp`)
- **Deleting files and folders** (`rm`)
- **Determining file types** (`file`)

|**Command**|**Full Name**|**Purpose**|
|---|---|---|
|`touch`|touch|Create a new file|
|`mkdir`|make directory|Create a new folder|
|`cp`|copy|Copy a file or folder|
|`mv`|move|Move or rename a file or folder|
|`rm`|remove|Delete a file or folder|
|`file`|file|Determine the type of a file|

---

## **1. Creating Files and Folders**

### **Creating a File (`touch`)**

The `touch` command creates a blank file.

#### **Example:**

```bash
touch myfile.txt
```

📌 **What happens?**

- A new file named `myfile.txt` is created.
- If the file already exists, its **modification timestamp** is updated.

---

### **Creating a Folder (`mkdir`)**

The `mkdir` command creates a new directory.

#### **Example:**

```bash
mkdir myfolder
```

📌 **What happens?**

- A folder named `myfolder` is created.

✅ To create **nested directories**, use `-p`:

```bash
mkdir -p parent/child/grandchild
```

---
## **2. Removing Files and Folders (`rm`)**

### **Deleting a File (`rm`)**

The `rm` command removes a file.

#### **Example:**

```bash
rm myfile.txt
```

📌 **What happens?**

- `myfile.txt` is permanently deleted.

✅ **Deleting multiple files at once**:

```bash
rm file1.txt file2.txt file3.txt
```

---
### **Deleting a Folder (`rm -r`)**

Folders cannot be removed with `rm` alone; use the **recursive** `-r` flag.

#### **Example:**

```bash
rm -r myfolder
```

📌 **What happens?**

- `myfolder` and all its contents are deleted.

✅ **Force delete a folder without confirmation:**

```bash
rm -rf myfolder
```

⚠️ **Warning:** This is **irreversible**. Use with caution.

---

## **3. Copying and Moving Files and Folders**

### **Copying Files (`cp`)**

The `cp` command duplicates a file or folder.

#### **Example:**

```bash
cp file1.txt file2.txt
```

📌 **What happens?**

- `file2.txt` is created as a **copy** of `file1.txt`.

✅ **Copy an entire folder** using `-r`:

```bash
cp -r myfolder backup_folder
```

---
### **Moving & Renaming Files (`mv`)**

The `mv` command moves or renames a file.

#### **Example: Moving a File to a Different Directory**

```bash
mv file1.txt myfolder/
```

📌 **What happens?**

- `file1.txt` is moved into `myfolder/`.

#### **Example: Renaming a File**

```bash
mv oldname.txt newname.txt
```

📌 **What happens?**

- `oldname.txt` is renamed to `newname.txt`.

✅ **Move and rename a file simultaneously:**

```bash
mv file.txt myfolder/newname.txt
```

---
## **4. Determining File Type (`file`)**

Not all files have extensions, and sometimes extensions can be misleading. The `file` command determines the actual type of a file.

#### **Example:**

```bash
file myfile
```

📌 **What happens?**

- The command outputs the file type, e.g., `ASCII text`, `JPEG image`, `ELF executable`, etc.

✅ **Check multiple files at once:**

```bash
file file1 file2 file3
```

---
# **3. Understanding Linux Users, Groups, and Permissions**

Linux permissions control **who can read, write, and execute** files and directories. They are divided into three categories:

- **User** (Owner)
- **Group** (Users in the same group)
- **Others** (Everyone else)

## **1. File Permissions Overview**

Using the `ls -l` command, we can check the permissions of a file or folder:

```bash
ls -l
```

📌 **Example Output:**

```bash
-rwxr-xr--  1 user1 group1  1234 Feb 4 12:34 myfile.sh
```

- **First column (`-rwxr-xr--`)**: File type & permissions
- **Second column (`1`)**: Number of hard links
- **Third column (`user1`)**: File owner
- **Fourth column (`group1`)**: File group
- **Fifth column (`1234`)**: File size in bytes
- **Sixth column (`Feb 4 12:34`)**: Last modification date
- **Seventh column (`myfile.sh`)**: File name

✅ **Breaking Down File Permissions (`rwxr-xr--`)**

|Character Position|Type|Explanation|
|---|---|---|
|`-`|File Type|`-` (file), `d` (directory), `l` (symbolic link)|
|`rwx`|Owner (User)|**Read (r), Write (w), Execute (x)**|
|`r-x`|Group|**Read (r), Execute (x), No Write (-)**|
|`r--`|Others|**Read (r), No Write (-), No Execute (-)**|

---

## **2. User vs. Group Permissions**

A file can be accessed by its **owner**, **group**, and **others**, each with different permission levels.

💡 **Example Scenario:**

- `user1` owns a web application file (`index.html`).
- `group1` includes all web developers.
- Others (public users) should **only** be able to read the file.

✅ **Permissions for `index.html` using `ls -l`**

```bash
-rw-rw-r--  1 user1 group1  2048 Feb 4 12:34 index.html
```

- **Owner (`user1`)**: Read & Write (`rw-`)
- **Group (`group1`)**: Read & Write (`rw-`)
- **Others (`world`)**: Read only (`r--`)

This setup ensures that:

- `user1` can modify the file.
- Other web developers in `group1` can also edit it.
- The general public can only **view** the file.

---

## **3. Switching Between Users (`su`)**

The `su` (switch user) command allows switching between users.

### **Basic Syntax:**

```bash
su username
```

📌 **Example:**

```bash
su user2
```

- The system prompts for `user2`’s **password**.
- After entering the correct password, the shell switches to `user2`.

---

### **Using `su -l` for a Full Login Shell**

By default, `su` keeps the environment of the original user.  
To fully switch, use the **`-l`** (or `--login`) flag:

```bash
su -l user2
```

📌 **What happens?**

- The shell starts as if `user2` had logged in normally.
- The **home directory, environment variables, and shell profile** are set to `user2`.

✅ **Differences Between `su` and `su -l`**

|Command|Effect|
|---|---|
|`su user2`|Switches user but keeps the current environment.|
|`su -l user2`|Fully switches, including environment variables and home directory.|

---

## **4. Summary**

|Command|Purpose|
|---|---|
|`ls -l`|Display file permissions.|
|`su username`|Switch to another user (keeps current environment).|
|`su -l username`|Fully switch to another user (new environment, home directory, etc.).|

Understanding **permissions and user switching** is crucial for **managing access control and security** in Linux.

----
# **4. Essential Linux Directories and Their Purpose**

Linux follows a structured filesystem where different directories serve distinct purposes. Here, we focus on four critical directories: `/etc`, `/var`, `/root`, and `/tmp`.

---

## **1. `/etc` - System Configuration Files**

📌 **Purpose:** Stores system-wide configuration files.

### **Key Files in `/etc`**

|File|Purpose|
|---|---|
|`/etc/sudoers`|Defines which users and groups can use `sudo` to execute commands as root.|
|`/etc/passwd`|Contains a list of system users.|
|`/etc/shadow`|Stores encrypted passwords (SHA-512 hashed) for system users.|
|`/etc/hosts`|Maps hostnames to IP addresses (used before querying DNS).|
|`/etc/network/interfaces`|Network configuration file (on some distributions).|

🔍 **Pentesting Insight:**

- The `/etc/shadow` file is crucial for **password cracking** since it stores hashed credentials.
- Privilege escalation exploits may target **misconfigured sudoers files**.

---

## **2. `/var` - Variable Data Storage**

📌 **Purpose:** Stores frequently changing data such as logs, cache, and databases.

### **Common Subdirectories in `/var`**

|Directory|Purpose|
|---|---|
|`/var/log/`|Stores system and application log files (e.g., `/var/log/auth.log`).|
|`/var/www/`|Default web server root directory (for Apache, Nginx, etc.).|
|`/var/tmp/`|Temporary files that persist across reboots.|
|`/var/lib/`|Stores database files for services (e.g., MySQL, PostgreSQL).|

🔍 **Pentesting Insight:**

- `/var/log/auth.log` is valuable for **tracking login attempts and sudo commands**.
- `/var/www/html/` is often targeted for **web shell uploads in web-based attacks**.

---

## **3. `/root` - Home Directory for Root User**

📌 **Purpose:** Home directory of the **root** user.

### **Key Features:**

- Unlike regular users who have `/home/username`, **root** has its home directory at `/root`.
- Only accessible by the **root** user.

🔍 **Pentesting Insight:**

- If compromised, `/root/.bash_history` may contain **command history**, revealing sensitive information.
- **Pivoting techniques** may allow access to this directory if a misconfigured privilege escalation vector exists.

---

## **4. `/tmp` - Temporary Storage**

📌 **Purpose:** Used for **temporary** file storage.

### **Characteristics:**

- Files in `/tmp` are automatically **deleted upon reboot**.
- **World-writable** (`rwxrwxrwt`), meaning all users can create files here.
- Some distributions clear `/tmp` periodically, even **without** a reboot.

🔍 **Pentesting Insight:**

- `/tmp` is commonly used for **storing enumeration scripts** after gaining initial access.
- If writable, it may allow **binary exploitation** or **privilege escalation**.
- Many **exploits involving cron jobs** or **misconfigured scripts** leverage `/tmp`.

📌 **Example:** Uploading an enumeration script to `/tmp`