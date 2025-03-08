# 🔥 **1. John the Ripper: Hash Cracking Basics**

## **🔹 What is John the Ripper?**
John the Ripper (**JtR**) is a **fast, versatile, and powerful** password-cracking tool used to **recover plaintext passwords** from hashed values. It supports **various hash formats** and utilizes **dictionary attacks, brute force, and custom rulesets** for efficient password recovery.

✔ **Multi-format Support:** MD5, SHA1, NTLM, bcrypt, etc.  
✔ **Flexible Cracking Modes:** Dictionary, brute-force, and hybrid attacks.  
✔ **Optimized for Speed:** Uses CPU efficiently and supports GPU acceleration.

---

## **🔹 Understanding Hashes**
### **✔ What is a Hash?**
A **hash function** takes input data and generates a **fixed-length** output, masking the original value.  
For example, **MD5 hash** of "polo":
```plaintext
b53759f3ce692de7aff1b5779d3964da
````

And for "polomints":

```plaintext
584b6e4f4586e136bc280f27f9c64f3b
```

🔑 **Key Features of Hashing:**

- **Deterministic**: Same input always produces the same output.
- **One-Way Function**: Cannot reverse-engineer the input from the hash.
- **Avalanche Effect**: Small changes in input drastically change the output.

---

## **🔹 How John the Ripper Works**

Even though hashing is one-way, **JtR** cracks hashes by:

1. **Comparing precomputed hash values** from a wordlist to the target hash (**dictionary attack**).
2. **Trying every possible combination** until a match is found (**brute-force attack**).
3. **Using custom rule-based modifications** to enhance dictionary attacks (**hybrid attack**).

📌 **Types of Attacks:**

- **Dictionary Attack**: Uses a predefined wordlist (e.g., `rockyou.txt`).
- **Brute-Force Attack**: Tries every possible character combination.
- **Hybrid Attack**: Combines dictionary words with numbers, symbols, or variations.

---

## **🔹 Basic Usage of John the Ripper**

### **✔ 1️⃣ Identifying Hash Type**

Before cracking, you need to **identify the hash type**. You can:

- **Analyze context** (e.g., MD5 for web apps, NTLM for Windows passwords).
- **Use a tool like `hashid` or `hash-identifier`**.

📌 **Example Hash Types:**

|Hash Example|Hash Type|
|---|---|
|`5d41402abc4b2a76b9719d911017c592`|MD5|
|`b5c0b187fe309af0f4d35982fd961d7e`|SHA-1|
|`$6$ds93F72l$4dfXAbH9Jf...`|SHA-512 (Linux)|

### **✔ 2️⃣ Cracking Hashes with a Dictionary Attack**

```bash
john --wordlist=/usr/share/wordlists/rockyou.txt hashfile
```

📌 **Breakdown:**

- `--wordlist=/path/to/wordlist` → Uses `rockyou.txt` as the wordlist.
- `hashfile` → The file containing the hash to be cracked.

### **✔ 3️⃣ Cracking Hashes with Brute-Force**

```bash
john --incremental hashfile
```

📌 **Breakdown:**

- `--incremental` → Uses brute-force mode, testing **all possible combinations**.

### **✔ 4️⃣ Showing Cracked Passwords**

```bash
john --show hashfile
```

📌 **Displays cracked passwords from a previous session.**

### **✔ 5️⃣ Saving & Resuming Cracking**

To **pause and resume later**, use:

```bash
john --session=my_crack hashfile
john --restore=my_crack
```

---

## **🔹 Advanced John the Ripper Usage**

### **✔ Cracking NTLM (Windows) Hashes**

```bash
john --format=NT --wordlist=/usr/share/wordlists/rockyou.txt ntlm_hash.txt
```

📌 **NTLM hashes** are common in **Windows password dumps**.

### **✔ Cracking Shadow File (Linux Passwords)**

```bash
john --format=sha512crypt --wordlist=rockyou.txt /etc/shadow
```

📌 **Linux stores passwords in `/etc/shadow` using SHA-512 hashing.**

### **✔ Cracking Hashed Zip File Passwords**

```bash
zip2john protected.zip > ziphash.txt
john --wordlist=rockyou.txt ziphash.txt
```

📌 **Extracts hash from a ZIP file and cracks it.**

### **✔ Cracking SSH Private Key Passphrase**

```bash
ssh2john id_rsa > sshhash.txt
john --wordlist=rockyou.txt sshhash.txt
```

📌 **Extracts the passphrase from an encrypted SSH private key.**

---

## **🔹 Hash Cracking Best Practices**

✔ **Use `rockyou.txt` for real-world passwords.**  
✔ **For large hash lists, optimize CPU/GPU usage.**  
✔ **Know your target hash type to use the right format.**  
✔ **Combine rule-based attacks for efficiency.**  
✔ **Save & resume long-running cracking sessions.**

---

## **🔹 Summary Table**

|Command|Purpose|
|---|---|
|`john --wordlist=rockyou.txt hashfile`|Dictionary attack|
|`john --incremental hashfile`|Brute-force attack|
|`john --show hashfile`|Show cracked passwords|
|`john --session=my_crack hashfile`|Save progress|
|`john --restore=my_crack`|Resume cracking|
|`zip2john file.zip > hash.txt`|Extract ZIP password hash|
|`ssh2john id_rsa > sshhash.txt`|Extract SSH passphrase hash|

---

## **🎯 Final Thoughts**

John the Ripper is a **powerful** tool for **cracking passwords** across various systems. Mastering it requires:

- **Understanding hash types** 🛡
- **Choosing the best attack method** 🎯
- **Using optimized wordlists & rulesets** ⚡

🔑 **Happy Cracking & Stay Ethical!** 🕵️‍♂️

---
# 🔥 **2. Setting Up John the Ripper (Jumbo Edition) & RockYou Wordlist**

## **🔹 What You Need**
To follow along with this room, you'll need:
✔ **John the Ripper (Jumbo Edition)**
✔ **RockYou password list**
✔ **A Linux or Windows system (or use the AttackBox/Kali)**

---

## **🔹 Installing John the Ripper (Jumbo Edition)**
There are **two versions** of John the Ripper:
- **Core John** – The standard version with basic cracking features.
- **Jumbo John** – An extended version with support for **more hash types**, **compression formats**, and **additional tools (zip2john, rar2john, etc.)**.

### **✔ Checking If John is Installed**
Run:
```bash
john
````

If installed, you'll see:

```plaintext
John the Ripper 1.9.0-jumbo-1 [<build info>]
```

If not, follow the steps below.

---

## **🔹 Installing on Different Systems**

### **✔ AttackBox & Kali Linux**

✅ **Already installed** – No action needed!  
To verify:

```bash
john --list=formats | grep -i zip
```

If you see **zip, rar, sha512crypt**, you have **Jumbo John**.

---

### **✔ Installing on Debian/Ubuntu**

📌 **Default repo version lacks Jumbo features**  
Install **Core John**:

```bash
sudo apt install john
```

✅ If you need **Jumbo John**, build from source:

```bash
sudo apt update && sudo apt install -y build-essential git
git clone https://github.com/openwall/john -b bleeding-jumbo john-jumbo
cd john-jumbo/src
./configure && make -s clean && make -sj4
sudo ln -s $(pwd)/../run/john /usr/local/bin/john
```

Check if it works:

```bash
john --list=formats | grep -i rar
```

If **RAR** is listed, you have **Jumbo John**.

---

### **✔ Installing on Fedora**

```bash
sudo dnf install john
```

⚠️ Fedora’s repo version **may lack** Jumbo features. Consider building from **source** (steps above).

---

### **✔ Installing on Windows**

1️⃣ **Download** [Jumbo John 64-bit](https://www.openwall.com/john/) or [Jumbo John 32-bit](https://www.openwall.com/john/). 2️⃣ **Extract ZIP** to `C:\John\`. 3️⃣ Open a **PowerShell terminal** and navigate:

```powershell
cd C:\John\run
.\john.exe --list=formats
```

If **RAR, ZIP, NTLM, SHA512** are listed, you're good to go!

---

## **🔹 Setting Up the RockYou Wordlist**

The **RockYou wordlist** is a leaked password database from **2009** containing **14+ million passwords**.

### **✔ Checking if RockYou Exists**

In **Kali Linux / AttackBox**:

```bash
ls /usr/share/wordlists/rockyou.txt
```

If it's missing, extract it:

```bash
gzip -d /usr/share/wordlists/rockyou.txt.gz
```

---

### **✔ Downloading RockYou Manually**

If you’re using another system, download it:

```bash
mkdir -p ~/wordlists && cd ~/wordlists
wget https://github.com/danielmiessler/SecLists/raw/master/Passwords/Leaked-Databases/rockyou.txt.tar.gz
tar -xvzf rockyou.txt.tar.gz
```

Now you can **verify**:

```bash
wc -l ~/wordlists/rockyou.txt
```

It should return around **14 million** lines.

---

## **🔹 Summary Table**

|**Task**|**Command**|
|---|---|
|Check if John is installed|`john`|
|Install John (Ubuntu)|`sudo apt install john`|
|Install John (Fedora)|`sudo dnf install john`|
|Build Jumbo John (Linux)|`git clone https://github.com/openwall/john -b bleeding-jumbo john-jumbo && cd john-jumbo/src && ./configure && make -s clean && make -sj4`|
|Install John on Windows|Download and extract [Jumbo John](https://www.openwall.com/john/)|
|Check if RockYou exists|`ls /usr/share/wordlists/rockyou.txt`|
|Extract RockYou (if missing)|`gzip -d /usr/share/wordlists/rockyou.txt.gz`|
|Download RockYou manually|`wget https://github.com/danielmiessler/SecLists/raw/master/Passwords/Leaked-Databases/rockyou.txt.tar.gz && tar -xvzf rockyou.txt.tar.gz`|

---

## **🎯 Final Thoughts**

🎉 Now that **John the Ripper (Jumbo Edition) & RockYou.txt** are **set up**, you’re ready to **crack hashes** efficiently. Next up: **practical hash cracking with John**! 🚀

---
# 🔥 **3. Cracking NTLM Hashes with John the Ripper**

Now that we understand **basic hash cracking**, let’s move to something more **real-world applicable**: **cracking authentication hashes** found in **Windows operating systems**.

---

## **🔹 What is NTLM / NTHash?**
NTHash (or **NTLM**) is the hashing format used by **modern Windows OS** to store **user and service passwords**.

📌 **Key facts:**
- NTLM hashes **do not use salt**, making them easier to crack.
- Found in the **SAM (Security Account Manager)** database.
- Can be obtained via tools like **Mimikatz** or **NTDS.dit** (Active Directory database).

---

## **🔹 Where Are NTLM Hashes Stored?**
NTLM hashes are stored in:
1. **SAM Database** (`C:\Windows\System32\config\SAM`)
2. **Active Directory (NTDS.dit)** (for domain controllers)

To **extract** these hashes:
- **Local machine:** `Mimikatz`, `hashdump`, `secretsdump.py`
- **Domain controllers:** `NTDS.dit` + `ntdsutil`, `secretsdump.py`

---

## **🔹 Cracking NTLM Hashes with John**
John the Ripper supports **NTLM hashes** and can efficiently **brute-force** weak passwords.

### **✔ Basic Cracking Syntax**
```bash
john --format=NT --wordlist=/usr/share/wordlists/rockyou.txt hashfile.txt
````

📌 **Breakdown:**

- **`--format=NT`** → Specifies NTLM hash format.
- **`--wordlist=rockyou.txt`** → Uses the **RockYou** wordlist.
- **`hashfile.txt`** → Contains the extracted NTLM hashes.

### **✔ Example NTLM Hash Format**

```plaintext
User1:31d6cfe0d16ae931b73c59d7e0c089c0
```

- The hash **after the colon (:)** is the **NTLM hash**.

---

## **🔹 Extracting NTLM Hashes**

If you **have administrative privileges**, you can extract NTLM hashes.

### **✔ Dumping Hashes with `secretsdump.py`**

```bash
secretsdump.py -sam SAM -system SYSTEM -security SECURITY LOCAL
```

📌 **This retrieves NTLM hashes from a Windows machine.**

---

## **🔹 Alternative Attack: Pass-the-Hash**

**Instead of cracking NTLM hashes**, you can try a **Pass-the-Hash** (PTH) attack.  
**NTLM authentication only uses the hash,** so you can authenticate without knowing the password.

### **✔ Using `pth-winexe` for Pass-the-Hash**

```bash
pth-winexe -U "Administrator%aad3b435b51404eeaad3b435b51404ee:cc36cf7a8514893efccd3324464aa46c" //192.168.1.100 cmd
```

📌 This spawns a **remote shell** on the target machine without cracking the hash.

---

## **🔹 Summary Table**

|**Task**|**Command**|
|---|---|
|Crack NTLM hash|`john --format=NT --wordlist=rockyou.txt hashfile.txt`|
|Dump NTLM hashes|`secretsdump.py -sam SAM -system SYSTEM -security SECURITY LOCAL`|
|Pass-the-Hash Attack|`pth-winexe -U "Administrator%HASH" //TARGET cmd`|

---

## **🎯 Next Steps**

🎉 **Try dumping NTLM hashes, cracking them, or using pass-the-hash!** 🚀

---
# 🔥 **4. Cracking Password Hashes from /etc/shadow with John the Ripper**

On **Linux**, user passwords are stored as **hashes** in the **/etc/shadow** file. However, you **cannot** directly use these hashes with **John the Ripper**. Instead, you need to combine them with the **/etc/passwd** file using a built-in tool called **unshadow**.

---

## **🔹 Understanding /etc/shadow and /etc/passwd**
📌 **/etc/shadow** contains **hashed passwords**, but it doesn’t contain usernames.  
📌 **/etc/passwd** contains **usernames**, but doesn’t store password hashes.  

To crack **Linux user passwords**, you must first **combine** these files.

---

## **🔹 Extracting User Hashes from /etc/shadow**
If you have **root access**, you can extract both files:
```bash
cat /etc/passwd > passwd_copy
cat /etc/shadow > shadow_copy
````

If you only need **one user’s hash**, extract their entry manually:

```bash
grep "username" /etc/passwd > local_passwd
grep "username" /etc/shadow > local_shadow
```

---

## **🔹 Using `unshadow` to Combine Hashes**

The **unshadow** tool merges `/etc/passwd` and `/etc/shadow` into a format John can understand.

### **✔ Unshadow Syntax**

```bash
unshadow [path_to_passwd] [path_to_shadow]
```

### **✔ Example Usage**

```bash
unshadow passwd_copy shadow_copy > unshadowed.txt
```

Now, the file `unshadowed.txt` is **ready for cracking**.

---

## **🔹 Cracking the Hashes with John**

Once the hash file is prepared, we **use John the Ripper** to crack it.

### **✔ Basic John Command**

```bash
john --wordlist=/usr/share/wordlists/rockyou.txt unshadowed.txt
```

📌 **This uses the RockYou wordlist to attempt password cracking.**

---

## **🔹 Specifying Hash Format (If Needed)**

If John struggles to **automatically detect** the hash type, specify it manually.

For **SHA-512 encrypted passwords** (common on modern Linux):

```bash
john --wordlist=/usr/share/wordlists/rockyou.txt --format=sha512crypt unshadowed.txt
```

📌 **Other formats you might encounter:**

- **MD5 hashes:** `--format=md5crypt`
- **Blowfish hashes:** `--format=bcrypt`
- **SHA-256 hashes:** `--format=sha256crypt`

---

## **🔹 Checking Cracked Passwords**

Once John has finished cracking, **view the results**:

```bash
john --show unshadowed.txt
```

📌 **This will display the cracked usernames and passwords.**

---

## **🔹 Summary Table**

|**Task**|**Command**|
|---|---|
|Extract `/etc/passwd`|`cat /etc/passwd > passwd_copy`|
|Extract `/etc/shadow`|`cat /etc/shadow > shadow_copy`|
|Unshadow the files|`unshadow passwd_copy shadow_copy > unshadowed.txt`|
|Crack the hashes|`john --wordlist=rockyou.txt unshadowed.txt`|
|Specify SHA-512 format|`john --format=sha512crypt --wordlist=rockyou.txt unshadowed.txt`|
|Show cracked passwords|`john --show unshadowed.txt`|

---

## **🎯 Next Steps**

🎉 **Try extracting hashes from `/etc/shadow`, running `unshadow`, and cracking them with John!** 🚀

---
# 🔥 **5. Cracking Hashes Using Single Crack Mode in John the Ripper**

So far, we’ve been using **wordlist mode** to brute-force passwords. However, **John the Ripper** also has a powerful feature called **Single Crack Mode**, which **intelligently guesses passwords** based on usernames and metadata.

---

## **🔹 What is Single Crack Mode?**
📌 **Single Crack Mode** uses **heuristics** to generate possible passwords based on the username and additional metadata like **the GECOS field** in Linux.

📌 It **modifies** usernames by applying **"word mangling" rules**, which create possible password variations.

---

## **🔹 How Word Mangling Works**
Given a username like **Markus**, John may generate:
- **Basic variations:** `Markus1`, `Markus2`, `Markus3`, etc.
- **Capitalization changes:** `MArkus`, `MARkus`, `MARKus`, etc.
- **Special characters added:** `Markus!`, `Markus$`, `Markus*`, etc.

This technique is useful when people use **weak passwords** that are based on their **own names** or slight modifications.

---

## **🔹 GECOS Field & Username-Based Guessing**
📌 In **Linux**, `/etc/passwd` contains **user information** like their full name, home directory, or office number.  

📌 The **fifth field** (the **GECOS field**) can store this metadata.

📌 John can use this information to **generate password variations**.

---

## **🔹 Using Single Crack Mode in John**
**Syntax:**
```bash
john --single --format=[hash_format] [file]
````

📌 **Flags:**

- `--single` → Enables **Single Crack Mode**.
- `--format=[format]` → Defines the hash format.
- `[file]` → The file containing hashes.

**Example Usage:**

```bash
john --single --format=raw-sha256 hashes.txt
```

---

## **🔹 Preparing Hash Files for Single Crack Mode**

📌 **John requires the username to be included** in the hash file for Single Crack Mode.

🔴 **Incorrect format (without username):**

```plaintext
1efee03cdcb96d90ad48ccc7b8666033
```

✅ **Correct format (with username prepended):**

```plaintext
mike:1efee03cdcb96d90ad48ccc7b8666033
```

📌 If you are working with hashes from `/etc/shadow`, **combine it with `/etc/passwd`** using `unshadow`.

---

## **🔹 Checking Cracked Passwords**

Once John finishes cracking, **display results**:

```bash
john --show hashes.txt
```

---

## **🔹 Summary Table**

|**Task**|**Command**|
|---|---|
|Run John in **Single Crack Mode**|`john --single --format=sha512crypt hashes.txt`|
|Use with **SHA-256 hashes**|`john --single --format=raw-sha256 hashes.txt`|
|Show **cracked passwords**|`john --show hashes.txt`|
|Prepare a **hash file** for Single Mode|`echo "mike:hash_here" > hashes.txt`|

---

## **🎯 Final Thoughts**

🎉 **Single Crack Mode** is extremely useful for **quickly cracking weak passwords** based on **usernames and metadata**.

🚀 **Try running John with `--single` mode and see how well it works!** 🔥

---
# 🔥 **6. Custom Rules in John the Ripper (JtR)**


---

## **🔹 Why Use Custom Rules?**
🔍 Many organizations enforce password complexity rules:
- At least **one uppercase letter**
- At least **one lowercase letter**
- At least **one number**
- At least **one special character**

📌 However, **users are predictable!**
- Most people put the **uppercase letter at the beginning**.
- Most people put **numbers and special characters at the end**.
- Example: **Polopassword1!** instead of `pOloPaSsWoRd!123`

💡 **By leveraging these predictable patterns, we can dynamically generate likely passwords from a wordlist.**

---

## **🔹 Writing Custom Rules in `john.conf`**
📌 Custom rules are stored in the **`john.conf`** file.

📍 **Location of `john.conf`**
- **TryHackMe AttackBox**: `/opt/john/john.conf`
- **Linux installations**: `/etc/john/john.conf`
- **Source-built John**: `/path/to/john/run/john.conf`

📌 The format of a custom rule:
```plaintext
[List.Rules:YourRuleName]
[modifiers]"[character sets]"
````

---

## **🔹 Basic Modifiers**

|**Modifier**|**Function**|**Example**|
|---|---|---|
|`Az`|**Appends** characters|`Az"[0-9]"`|
|`A0`|**Prepends** characters|`A0"[!]"` (Adds `!` at the beginning)|
|`c`|**Capitalizes first letter**|`c`|
|`p`|**Swaps letters with numbers**|`p"o0a4"` (Replaces `o` with `0`, `a` with `4`)|

📌 **Character Sets**

|**Character Set**|**Effect**|
|---|---|
|`[0-9]`|Appends any digit (0-9)|
|`[A-Z]`|Appends uppercase letters (A-Z)|
|`[a-z]`|Appends lowercase letters (a-z)|
|`[!£$%@]`|Appends one of these symbols `!£$%@`|

---

## **🔹 Example Custom Rule**

🛠 **Creating a rule for `Polopassword1!`**

```plaintext
[List.Rules:PoloPassword]
cAz"[0-9][!£$%@]"
```

📌 **Breakdown:**

- `c` → Capitalizes the **first letter**.
- `Az"[0-9]"` → **Appends** a **digit (0-9)** at the end.
- `Az"[!£$%@]"` → **Appends** a **special character (!, £, $, %, @)** at the end.

---

## **🔹 Running John with Custom Rules**

Once the rule is added to `john.conf`, we can **invoke it using the `--rule` flag**.

📌 **Command to use the custom rule:**

```bash
john --wordlist=[path to wordlist] --rule=PoloPassword [path to file]
```

📌 **Example Usage:**

```bash
john --wordlist=/usr/share/wordlists/rockyou.txt --rule=PoloPassword hash.txt
```

---

## **🔹 Where to Find Predefined Rules?**

Jumbo John has an extensive list of **predefined rules** already available.

📌 You can find these **inside `john.conf`**, around **line 678**.

To view them:

```bash
cat /etc/john/john.conf | less
```

---

## **🎯 Summary**

|**Task**|**Command / Rule**|
|---|---|
|Create a **custom rule**|`cAz"[0-9][!£$%@]"`|
|Run John with a **custom rule**|`john --wordlist=rockyou.txt --rule=PoloPassword hash.txt`|
|View predefined **Jumbo John rules**|`cat /etc/john/john.conf|

---

## **🚀 Final Thoughts**

🎯 **Custom rules** help **optimize brute-force attacks** by **intelligently modifying passwords** based on user behavior.

🚀 If you know your target's password complexity rules, **custom rules can dramatically improve cracking efficiency**. Happy hacking! 🔥

---
# 🔓 **7. Cracking Password-Protected Zip Files with John the Ripper**

John the Ripper can **crack passwords on encrypted ZIP files**! However, we must first extract the **hash** from the ZIP file in a format John can understand using the `zip2john` tool.

---

## **🔹 Step 1: Extracting the Hash from the ZIP File**
📌 **We use `zip2john` to generate a hash file from the password-protected ZIP file.**

### **Syntax:**
```bash
zip2john [options] [zip file] > [output file]
````

|**Parameter**|**Description**|
|---|---|
|`[options]`|(Optional) Checksum options (not usually needed)|
|`[zip file]`|Path to the **password-protected ZIP file**|
|`>`|Redirects output to a file|
|`[output file]`|The file to store the extracted **hash**|

### **Example Usage:**

```bash
zip2john secure.zip > zip_hash.txt
```

🔹 This extracts the **hash** of the encrypted ZIP file into `zip_hash.txt`.

---

## **🔹 Step 2: Cracking the ZIP Password**

📌 Now that we have the hash, we **use John the Ripper** with a **wordlist** to crack it.

### **Syntax:**

```bash
john --wordlist=[path to wordlist] [hash file]
```

|**Parameter**|**Description**|
|---|---|
|`--wordlist=[wordlist]`|Specifies the **password dictionary**|
|`[hash file]`|The file containing the extracted hash|

### **Example Usage:**

```bash
john --wordlist=/usr/share/wordlists/rockyou.txt zip_hash.txt
```

🔹 This runs **John** against the hash using the **RockYou password list**.

---

## **🔹 Step 3: Viewing the Cracked Password**

📌 Once John has **successfully cracked the password**, you can **display it** using:

```bash
john --show zip_hash.txt
```

🔹 This reveals the **password** used to encrypt the ZIP file.

---

## **🚀 Summary**

|**Task**|**Command**|
|---|---|
|**Extract ZIP hash**|`zip2john secure.zip > zip_hash.txt`|
|**Crack ZIP password**|`john --wordlist=/usr/share/wordlists/rockyou.txt zip_hash.txt`|
|**Show cracked password**|`john --show zip_hash.txt`|

---

## **🎯 Final Thoughts**

🔹 **John the Ripper + zip2john** = 🔓 **Easily recover ZIP passwords** without brute-forcing from scratch.  
🔹 If a **wordlist attack fails**, consider a **mask attack** or **incremental brute force**.

🚀 **Now go crack some ZIPs like a pro!** 🔥

---
# 🔓 **8. Cracking Password-Protected RAR Files with John the Ripper**

Similar to ZIP files, **RAR archives** can also be **password-protected**. We can use **John the Ripper** to crack the password by extracting the **hash** using the `rar2john` tool and then performing a **dictionary attack**.

---

## **🔹 Step 1: Extracting the Hash from the RAR File**
📌 **We use `rar2john` to generate a hash file from the encrypted RAR archive.**

### **Syntax:**
```bash
rar2john [rar file] > [output file]
````

|**Parameter**|**Description**|
|---|---|
|`[rar file]`|Path to the **password-protected RAR file**|
|`>`|Redirects output to a file|
|`[output file]`|The file where the extracted **hash** is stored|

### **Example Usage:**

```bash
rar2john secure.rar > rar_hash.txt
```

🔹 This extracts the **hash** of the encrypted RAR file into `rar_hash.txt`.

---

## **🔹 Step 2: Cracking the RAR Password**

📌 Now that we have the hash, we **use John the Ripper** with a **wordlist** to crack it.

### **Syntax:**

```bash
john --wordlist=[path to wordlist] [hash file]
```

|**Parameter**|**Description**|
|---|---|
|`--wordlist=[wordlist]`|Specifies the **password dictionary**|
|`[hash file]`|The file containing the extracted hash|

### **Example Usage:**

```bash
john --wordlist=/usr/share/wordlists/rockyou.txt rar_hash.txt
```

🔹 This runs **John** against the extracted hash using the **RockYou password list**.

---

## **🔹 Step 3: Displaying the Cracked Password**

📌 Once John has **successfully cracked the password**, display it using:

```bash
john --show rar_hash.txt
```

🔹 This reveals the **password** used to encrypt the RAR archive.

---

## **🚀 Summary**

|**Task**|**Command**|
|---|---|
|**Extract RAR hash**|`rar2john secure.rar > rar_hash.txt`|
|**Crack RAR password**|`john --wordlist=/usr/share/wordlists/rockyou.txt rar_hash.txt`|
|**Show cracked password**|`john --show rar_hash.txt`|

---

## **🎯 Final Thoughts**

🔹 **John the Ripper + rar2john** = 🔓 **Easily recover RAR passwords** without brute-forcing from scratch.  
🔹 If a **wordlist attack fails**, consider a **mask attack** or **incremental brute force**.

🚀 **Now go crack some RARs like a pro!** 🔥

----
# 🔓 **9. Cracking SSH Private Key Passwords with John the Ripper**

When SSH **key-based authentication** is used, the **private key (id_rsa)** is usually **password-protected**. If we obtain a **password-protected SSH private key**, we can attempt to crack it using **John the Ripper**.

---

## **🔹 Step 1: Extracting the Hash from the SSH Private Key**
📌 **We use `ssh2john` to convert the SSH private key (id_rsa) into a hash format** that John the Ripper can process.

### **Syntax:**
```bash
ssh2john [id_rsa file] > [output file]
````

|**Parameter**|**Description**|
|---|---|
|`[id_rsa file]`|Path to the **password-protected SSH private key**|
|`>`|Redirects output to a file|
|`[output file]`|The file where the extracted **hash** is stored|

### **Example Usage:**

```bash
/opt/john/ssh2john.py id_rsa > id_rsa_hash.txt
```

🔹 This extracts the **hash** from the SSH private key and saves it in `id_rsa_hash.txt`.

> 📌 **Alternative command for Kali Linux:**
> 
> ```bash
> python /usr/share/john/ssh2john.py id_rsa > id_rsa_hash.txt
> ```

---

## **🔹 Step 2: Cracking the SSH Private Key Password**

📌 Now that we have the hash, we **use John the Ripper** with a **wordlist** to crack it.

### **Syntax:**

```bash
john --wordlist=[path to wordlist] [hash file]
```

|**Parameter**|**Description**|
|---|---|
|`--wordlist=[wordlist]`|Specifies the **password dictionary**|
|`[hash file]`|The file containing the extracted hash|

### **Example Usage:**

```bash
john --wordlist=/usr/share/wordlists/rockyou.txt id_rsa_hash.txt
```

🔹 This runs **John** against the extracted SSH private key hash using the **RockYou password list**.

---

## **🔹 Step 3: Displaying the Cracked Password**

📌 Once John has **successfully cracked the password**, display it using:

```bash
john --show id_rsa_hash.txt
```

🔹 This reveals the **password** used to protect the SSH private key.

---

## **🚀 Summary**

|**Task**|**Command**|
|---|---|
|**Extract SSH private key hash**|`/opt/john/ssh2john.py id_rsa > id_rsa_hash.txt`|
|**Crack SSH private key password**|`john --wordlist=/usr/share/wordlists/rockyou.txt id_rsa_hash.txt`|
|**Show cracked password**|`john --show id_rsa_hash.txt`|

---

## **🎯 Final Thoughts**

🔹 **John the Ripper + ssh2john** allows us to **recover SSH private key passwords** without brute-forcing from scratch.  
🔹 If a **wordlist attack fails**, consider using a **mask attack** or **incremental brute force**.

🚀 **Now go crack some SSH keys like a pro!** 🔥