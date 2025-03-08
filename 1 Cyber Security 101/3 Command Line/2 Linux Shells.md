# **1. Introduction to Linux Shells and CLI**

## **1. Why Use the Command Line Interface (CLI)?**
Most users interact with their operating system (OS) using a **Graphical User Interface (GUI)**—clicking buttons, opening files, and managing settings with visual elements. However, the **Command Line Interface (CLI)** provides a more efficient and powerful way to interact with the OS.

### **💡 GUI vs. CLI**
| Feature            | GUI (Graphical User Interface)    | CLI (Command Line Interface)     |
| ------------------ | --------------------------------- | -------------------------------- |
| **Ease of Use**    | User-friendly, intuitive          | Requires learning commands       |
| **Speed**          | Slower, requires multiple clicks  | Faster, fewer steps needed       |
| **Automation**     | Difficult to automate             | Easily automated via scripts     |
| **Resource Usage** | High (needs graphics, animations) | Low (minimal system resources)   |
| **Flexibility**    | Limited customization             | Highly flexible and customizable |

CLI allows users to **automate repetitive tasks**, work on **remote servers**, and perform **complex system operations** that the GUI cannot handle easily.

---

## **2. Understanding Linux Shells**
A **shell** is a command-line program that acts as an interface between the user and the Linux operating system. When you type a command, the shell interprets it and instructs the OS to execute it.

### **🛠 Common Types of Shells in Linux**
| Shell                                 | Description                                        |
| ------------------------------------- | -------------------------------------------------- |
| **Bash (Bourne Again Shell)**         | Default shell in most Linux distributions.         |
| **Zsh (Z Shell)**                     | An extended version of Bash with more features.    |
| **Ksh (Korn Shell)**                  | An older shell with scripting enhancements.        |
| **Tcsh (TENEX C Shell)**              | Based on C Shell, includes scripting improvements. |
| **Fish (Friendly Interactive Shell)** | User-friendly shell with syntax highlighting.      |

🔹 **Check your default shell:**
```bash
echo $SHELL
````

🔹 **List available shells:**

```bash
cat /etc/shells
```

🔹 **Change the default shell:**

```bash
chsh -s /bin/zsh  # Change to Zsh
```

---

## **3. Interacting with the Linux Shell**

When you open a **terminal**, you interact with the shell by entering commands. Here are some essential commands to navigate and manage files:

### **📂 Navigating Directories**

```bash
pwd        # Print current working directory
cd /path   # Change to a specific directory
cd ..      # Move up one directory level
cd ~       # Move to the home directory
cd -       # Switch to the previous directory
```

### **📄 Listing Files and Directories**

```bash
ls         # List files and directories
ls -l      # Detailed list (permissions, owner, size)
ls -a      # Show hidden files (files starting with '.')
ls -h      # Show human-readable file sizes
ls -R      # List files recursively
```

### **📖 Viewing File Contents**

```bash
cat filename        # Show entire file content
less filename       # View file with navigation (scroll)
head -n 10 file     # Show first 10 lines
tail -n 10 file     # Show last 10 lines
```

### **🔍 Searching Inside Files (`grep`)**

```bash
grep "word" filename    # Find lines containing "word"
grep -i "word" filename # Case-insensitive search
grep -r "word" /dir     # Search recursively in a directory
```

---

## **4. File Management in CLI**

### **📁 Creating and Deleting Files/Directories**

```bash
mkdir new_directory  # Create a new directory
rmdir empty_dir      # Delete an empty directory
touch file.txt       # Create an empty file
rm file.txt          # Delete a file
rm -r directory      # Delete a directory and its contents
```

### **📤 Copying and Moving Files**

```bash
cp file.txt /target_dir  # Copy a file
cp -r dir /target_dir    # Copy a directory
mv file.txt /new_name    # Move/Rename a file
```

---

## **5. Why Use CLI Over GUI?**

✅ **Automation** – Automate repetitive tasks with scripts  
✅ **Efficiency** – Faster operations, fewer system resources  
✅ **Remote Access** – Use SSH to control remote servers  
✅ **Flexibility** – Access advanced features unavailable in GUI

Learning **CLI and scripting** is **crucial** for **Linux system administration**, **cybersecurity**, and **development**.

🚀 **Next Steps:**

- Practice using `ls`, `cd`, and `grep`.
- Explore different shells like `zsh` and `fish`.
- Learn **Bash scripting** to automate tasks.

**"Mastering the shell will take your Linux skills to the next level!"** 🔥

----
# **2. Introduction to Bash and Essential Commands**

## **1. Introduction to Bash**
Most Linux distributions use **Bash (Bourne Again Shell)** as their default shell. Bash is a powerful command-line interface that allows users to interact with the operating system efficiently.

### **💡 Why Use Bash?**
✅ Faster than GUI operations  
✅ More control over system operations  
✅ Automates repetitive tasks using scripts  
✅ Essential for Linux system administrators and cybersecurity professionals  

---

## **2. Checking and Navigating Directories**
When you open a shell, you start in your **home directory** by default.

### **📍 Check Current Directory**
```bash
pwd  # Print Working Directory
````

📌 **Example Output:**

```
/home/ubuntu
```

### **📂 Change Directory**

```bash
cd /path/to/directory  # Move to a specific directory
cd ..                 # Move up one level
cd ~                  # Move to home directory
cd -                  # Switch to the previous directory
```

### **📄 List Directory Contents**

```bash
ls         # List files and directories
ls -l      # List with details (permissions, owner, size, date)
ls -a      # Show hidden files
ls -lh     # Show human-readable file sizes
ls -R      # List files in subdirectories recursively
```

---

## **3. Viewing File Contents**

### **📖 Display File Content**

```bash
cat filename          # Display the entire file
less filename         # View file content with navigation
head -n 10 filename   # Show the first 10 lines
tail -n 10 filename   # Show the last 10 lines
```

---

## **4. Searching with `grep`**

The `grep` command is a powerful tool to search for words or patterns inside files.

### **🔍 Basic `grep` Usage**

```bash
grep "pattern" filename
```

📌 **Example:**

```bash
grep "THM" largefile.txt
```

🔹 This will search for "THM" inside `largefile.txt` and return lines containing the word.

### **🔍 Advanced `grep` Usage**

```bash
grep -i "pattern" filename    # Case-insensitive search
grep -r "pattern" /path/      # Search recursively in a directory
grep -v "pattern" filename    # Show lines that do NOT match the pattern
grep -n "pattern" filename    # Show line numbers with matches
grep -c "pattern" filename    # Count occurrences of the pattern
```

---

## **5. Summary**

- Use `pwd` to check your current directory.
- Use `cd` to navigate directories.
- Use `ls` to list files and directories.
- Use `cat`, `less`, `head`, and `tail` to view file contents.
- Use `grep` to search for patterns in files.

🚀 **Next Steps:**

- Try using `grep` with different flags.
- Experiment with `ls` options to explore directory contents efficiently.
- Learn how to combine these commands using **pipes (`|`)** and **redirection (`>`, `>>`)**.

🔎 **Mastering these commands will significantly improve your efficiency in the Linux shell!**

---
# **3. Types of Linux Shells**

Linux provides multiple shells, each with unique features and capabilities. Just like Windows has **Command Prompt** and **PowerShell**, Linux offers several shells that users can choose from based on their needs.

---

## **1. Checking Your Current Shell**
To find out which shell you are currently using, run:
```bash
echo $SHELL
````

To see a list of all installed shells on your system, use:

```bash
cat /etc/shells
```

---

## **2. Switching and Changing the Default Shell**

To temporarily switch to another shell, type its name:

```bash
fish    # Switch to Fish shell
zsh     # Switch to Zsh shell
bash    # Switch back to Bash
```

To permanently change your default shell:

```bash
chsh -s /usr/bin/zsh  # Set Zsh as the default shell
```

---

## **3. Popular Linux Shells**

|Feature|**Bash (Bourne Again Shell)**|**Fish (Friendly Interactive Shell)**|**Zsh (Z Shell)**|
|---|---|---|---|
|**Default in Most Linux Distros**|✅ Yes|❌ No|❌ No|
|**Scripting Capabilities**|✅ Excellent|⚠️ Limited|✅ Excellent|
|**Tab Completion**|✅ Basic|✅ Advanced|✅ Extendable with Plugins|
|**Customization**|⚠️ Basic|✅ Good (Interactive Tools)|✅ Advanced (oh-my-zsh)|
|**User Friendliness**|⚠️ Less Friendly|✅ Most User-Friendly|✅ Customizable for User Friendliness|
|**Syntax Highlighting**|❌ No|✅ Built-in|✅ With Plugins|
|**Spell Correction**|❌ No|✅ Yes|✅ Yes|

---

## **4. Shell Overviews**

### **🟢 Bash (Bourne Again Shell)**

- **Most widely used shell** and default in many Linux distributions.
- **Scripting capabilities** make it powerful for automation.
- **Tab completion** available, but basic.
- **Command history** allows easy access to previous commands.
- **Lacks built-in syntax highlighting** and spell correction.

🔹 **Common Commands:**

```bash
history      # View command history
!!           # Repeat the last command
!n           # Repeat command number n from history
```

---

### **🔵 Fish (Friendly Interactive Shell)**

- **User-friendly** with simple syntax, great for beginners.
- **Advanced tab completion** with suggestions.
- **Syntax highlighting** improves readability.
- **Spell correction** for mistyped commands.
- **Customization options available** with themes.

🔹 **Common Commands:**

```bash
fish_config  # Open Fish web-based configuration
```

---

### **🟣 Zsh (Z Shell)**

- **Combines the best features of Bash and Fish.**
- **Highly customizable** with the `oh-my-zsh` framework.
- **Advanced tab completion** and **spell correction**.
- **Syntax highlighting** with plugins.

🔹 **Common Commands:**

```bash
omz update   # Update Oh-My-Zsh framework
compaudit    # Check for plugin conflicts
```

---

## **5. Which Shell Should You Use?**

- **For scripting and automation → Bash** (widely supported, robust).
- **For a user-friendly experience → Fish** (simple syntax, easy-to-use).
- **For customization and power → Zsh** (highly configurable, advanced features).

💡 **Pro Tip:** If you’re new to Linux, start with **Bash**. As you get comfortable, explore **Zsh** for customization or **Fish** for ease of use.

---

🚀 **Next Steps**

- Try switching between different shells using `bash`, `zsh`, and `fish`.
- Customize Zsh with `oh-my-zsh`.
- Explore advanced scripting in Bash.

**"Mastering different shells will give you full control over your Linux experience!"** 🐧🔥

---
# **4. Introduction to Shell Scripting in Linux**

A shell script is a set of commands executed in sequence. Instead of manually typing commands, users can automate repetitive tasks by writing scripts.

---

## **1. Creating a Shell Script**
To create a script, first, make a new file with the `.sh` extension:
```bash
nano myscript.sh
````

The script should start with a **shebang** (`#!`) to define the interpreter:

```bash
#!/bin/bash
```

Save and exit the file (`CTRL+X`, then `Y`, and `Enter`).

---

## **2. Making the Script Executable**

Before running a script, we must grant execution permission:

```bash
chmod +x myscript.sh
```

Now, execute the script:

```bash
./myscript.sh
```

---

## **3. Using Variables**

Variables store values that can be reused in a script.

```bash
#!/bin/bash
echo "Enter your name:"
read name  # Takes user input and stores it in the variable 'name'
echo "Welcome, $name!"
```

🔹 **Example Execution:**

```
$ ./myscript.sh
Enter your name:
Alice
Welcome, Alice!
```

---

## **4. Using Loops**

Loops execute a set of commands multiple times.

### **For Loop**

Print numbers from 1 to 10:

```bash
#!/bin/bash
for i in {1..10}
do
    echo "Number: $i"
done
```

🔹 **Example Execution:**

```
Number: 1
Number: 2
...
Number: 10
```

---

## **5. Conditional Statements**

Conditional statements allow decision-making in a script.

```bash
#!/bin/bash
echo "Enter your username:"
read name
if [ "$name" = "Stewart" ]; then
    echo "Welcome Stewart! Here is the secret: THM_Script"
else
    echo "Sorry! You are not authorized to access the secret."
fi
```

🔹 **Example Execution (Authorized User):**

```
$ ./myscript.sh
Enter your username:
Stewart
Welcome Stewart! Here is the secret: THM_Script
```

🔹 **Example Execution (Unauthorized User):**

```
$ ./myscript.sh
Enter your username:
John
Sorry! You are not authorized to access the secret.
```

---

## **6. Adding Comments**

Comments help make scripts readable. They start with `#`.

```bash
#!/bin/bash

# Asking the user for their name
echo "Enter your name:"

# Reading user input
read name

# Checking if the user is authorized
if [ "$name" = "Stewart" ]; then
    echo "Welcome Stewart! Here is the secret: THM_Script"
else
    echo "Sorry! You are not authorized."
fi
```

---

## **7. Best Practices for Writing Scripts**

✔️ **Use comments** to describe the script.  
✔️ **Use meaningful variable names** for clarity.  
✔️ **Test scripts** before deploying them.  
✔️ **Follow proper indentation** for readability.  
✔️ **Use error handling** to handle unexpected situations.

---

🚀 **Next Steps**

- Try modifying the script to include **user input validation**.
- Experiment with **while loops** and **case statements**.
- Explore **advanced scripting** with **functions** and **error handling**.

📌 **"Master shell scripting, and you'll automate your Linux tasks effortlessly!"** 🐧

---
