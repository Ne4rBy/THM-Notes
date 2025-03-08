# 🔑 **1. Hashing Basics: Ensuring Data Integrity & Security**

## **📌 What is a Hash Function?**
A **hash function** is a mathematical algorithm that:
- Takes an **input** (data of any size).
- Produces a **fixed-length hash value** (digest).
- Is **one-way** (impossible to reverse-engineer the original input).
- Produces a **unique output** (small changes in input cause drastic changes in output).

### **🔹 Key Characteristics of a Hash Function**
✔ **Deterministic** → Same input always produces the same output.  
✔ **Fixed-Length Output** → Regardless of input size, the output is always the same length.  
✔ **Efficient** → The function should compute quickly for any input.  
✔ **Avalanche Effect** → A small change in input results in a drastically different hash.  
✔ **Collision Resistant** → It should be hard to find two inputs that produce the same output.

---

## **📜 Example: Hashing in Action**
Let’s hash two files, each containing a **single letter** (T and U). These two letters differ by **one bit**, but their hashes will be completely different.

```bash
echo "T" > file1.txt
echo "U" > file2.txt

md5sum file1.txt
# Output: a12a3a9b0d8d28a8d8c5e3d7c1d9a829

md5sum file2.txt
# Output: 5c1b4f2c76e3a834d123f12f638ea2f1
```
Even though the files **differ by just one bit**, their **MD5 hashes are completely different** due to the **avalanche effect**.

---

## **🔍 Why is Hashing Important?**
Hashing plays a crucial role in **cybersecurity** and **data integrity**. Some key applications include:

### **🔹 1️⃣ Data Integrity Verification**
- When you **download a large file (e.g., 6GB ISO image)**, you check its **hash value** to verify it wasn't altered.
- Example:
  ```bash
  sha256sum downloaded_file.iso
  ```
- If the calculated hash **matches** the one provided by the original source, the file is **intact**.

### **🔹 2️⃣ Password Security**
- Websites **never store plain-text passwords**.
- Instead, they **store hashed versions**.
- When you log in, the system **hashes** your entered password and **compares** it to the stored hash.

### **🔹 3️⃣ Digital Signatures & Certificates**
- Hashing is used in **digital certificates** to ensure **authenticity** of software and messages.
- Websites use hashing in **TLS/SSL certificates** for secure **HTTPS connections**.

---

## **🛑 What is a Hash Collision?**
A **collision** occurs when **two different inputs** produce **the same hash value**.  
A **secure hash function** should make it **extremely difficult** to find such collisions.

| **Algorithm** | **Security** | **Status** |
|--------------|-------------|------------|
| **MD5** (128-bit) | 🔴 Broken (collision attacks found) | **DO NOT USE** |
| **SHA1** (160-bit) | 🟠 Weak (collision attacks found) | **DO NOT USE** |
| **SHA256** (256-bit) | 🟢 Secure | ✅ **Recommended** |
| **SHA512** (512-bit) | 🟢 Secure | ✅ **Recommended** |

🚨 **Example of a Collision Attack:**
MD5 and SHA1 have been **successfully broken**. Google’s **Shattered** attack demonstrated a SHA1 collision.

---

## **🔑 Hashing Algorithms & Commands**
You can generate hashes using built-in tools:

| **Algorithm** | **Command Example** |
|--------------|---------------------|
| **MD5** (❌ Not Secure) | `md5sum file.txt` |
| **SHA1** (❌ Not Secure) | `sha1sum file.txt` |
| **SHA256** (✅ Secure) | `sha256sum file.txt` |
| **SHA512** (✅ Secure) | `sha512sum file.txt` |

🔹 **Example: Verifying Integrity**
```bash
sha256sum important_file.zip
# Output: e99a18c428cb38d5f260853678922e03abcd...
```
Compare the result with the original **published hash** to ensure no corruption or tampering.

---

## **📌 Summary**
✔ **Hashing is used for data integrity, authentication, and security**.  
✔ **A good hash function ensures unique outputs and is irreversible**.  
✔ **MD5 & SHA1 are broken** (DO NOT USE).  
✔ **SHA256 & SHA512 are secure** and recommended for most applications.  
✔ **Collisions should be computationally impractical** for a secure hash function.  

🚀 **Key Takeaway:** Hashing ensures data **integrity, authenticity, and security** across many cryptographic applications! 🔐

---
# 🔐 **2. Secure Password Storage & Data Integrity**

## **⚠️ The Dangers of Poor Password Storage**
Many companies have **suffered data breaches** because of insecure password storage practices.  
Storing passwords **incorrectly** puts **millions of users** at risk, especially if they **reuse passwords** across multiple sites.

### **🚨 Three Insecure Practices for Storing Passwords**
🔴 **1️⃣ Storing Passwords in Plaintext**  
🔴 **2️⃣ Using Weak or Deprecated Encryption**  
🔴 **3️⃣ Using Insecure Hashing Algorithms**

---

## **📌 1️⃣ Storing Passwords in Plaintext**
> **❌ Worst Security Practice**

🚨 **Example: The RockYou Data Breach**  
- **Company:** RockYou (Social Media Widgets)  
- **Breach:** **14 million** plaintext passwords leaked.  
- **Impact:** The **rockyou.txt** password list (widely used in password cracking) originates from this breach.  
- **Lesson:** Never store passwords **in plaintext**.  

```bash
# Location of RockYou wordlist in Kali Linux
cat /usr/share/wordlists/rockyou.txt
````

✅ **Secure Alternative**

- Store **hashed passwords**, not plaintext.
- Use **bcrypt, PBKDF2, or Argon2** for password hashing.

---

## **📌 2️⃣ Using Weak or Deprecated Encryption**

> **❌ Encryption is NOT an alternative to hashing!**

🚨 **Example: The Adobe Data Breach (2013)**

- **Company:** Adobe
- **Breach:** **150+ million** user accounts leaked.
- **Issue:** Passwords were **encrypted, not hashed**.
- **Mistake:** The same encryption key was used across **all passwords**.

✅ **Why is this bad?**

- If an attacker **recovers the encryption key**, **all passwords** are compromised.
- Encryption **is reversible**, whereas hashing **should not be**.

✅ **Secure Alternative**

- Use **one-way hashing algorithms** with **salting and stretching**.
- Recommended hashing functions:
    - **Argon2** (Best Choice 🚀)
    - **bcrypt**
    - **PBKDF2**

---

## **📌 3️⃣ Using Insecure Hashing Algorithms**

> **❌ Weak hashing functions are vulnerable to attacks!**

🚨 **Example: The LinkedIn Data Breach (2012 & 2016)**

- **Company:** LinkedIn
- **Breach:** Initially **6.5 million**, later **165 million** passwords leaked.
- **Issue:** Used **SHA-1** for password hashing (⚠️ Weak!).
- **Mistake:** **No salting**, making cracking much easier.

✅ **Why is SHA-1 bad?**

- **Collisions** found (Google’s **Shattered Attack** 🚨).
- Weak against **rainbow tables** and **brute-force attacks**.

✅ **Secure Alternative**

- Use **strong password hashing functions** with **salting**.
- NEVER use **MD5, SHA-1, or even SHA-256** for password storage.
- Instead, use:
    - **bcrypt**
    - **Argon2** (Winner of the Password Hashing Competition)
    - **PBKDF2** (Used in **LastPass, Apple Keychain, and Wi-Fi WPA2**)

---

## **🔹 What is Password Salting?**

**Salt** = A random value added to the password **before hashing** to prevent attacks.  
Without salting, **identical passwords** will have **identical hashes**, making attacks easier.

✅ **How Salting Prevents Attacks**

|**User**|**Password**|**Salt**|**Hashed Password**|
|---|---|---|---|
|Alice|`Password123`|`X8a!`|`A7D2C9E3F1...`|
|Bob|`Password123`|`Y7b?`|`B9F6A4D8E2...`|

📌 Even if Alice & Bob use the **same password**, the hash **will be different** due to the **unique salt**.

---

## **🔑 Summary**

✔ **Never store passwords in plaintext!**  
✔ **Encryption is NOT an alternative to hashing.**  
✔ **Use strong password hashing functions like Argon2, bcrypt, or PBKDF2.**  
✔ **ALWAYS use salting to prevent attacks.**  
✔ **Avoid MD5, SHA-1, and SHA-256 for password hashing.**

🔐 **Secure password storage is essential in protecting user accounts from cyber attacks!**

---
# 🔐 **3. Secure Password Storage: Hashing vs. Encryption**

## **⚠️ Why You Should NEVER Store Plaintext Passwords**
Storing passwords **in plaintext** is one of the worst security mistakes. If your database is leaked, **attackers get instant access** to every user’s password.

## **🌈 The Danger of Rainbow Tables**
A **rainbow table** is a **precomputed database** of common passwords and their hash values.  
Attackers can use it to quickly **look up** a password **instead of brute-forcing** every possibility.

📌 **Example of a Rainbow Table**  

| **Hash**                                      | **Password**  |
|----------------------------------------------|--------------|
| 02c75fb22c75b23dc963c7eb91a062cc             | zxcvbnm      |
| e10adc3949ba59abbe56e057f20f883e             | 123456       |
| fcea920f7412b5da7be0cf42b8c93759             | 1234567      |
| e99a18c428cb38d5f260853678922e03             | abc123       |
| 4c5923b6a6fac7b7355f53bfe2b8f8c1             | inS3CyourP4$$ |

💡 **Cracking sites like CrackStation use massive rainbow tables to quickly reveal passwords.**

---

## **🛡️ How to Protect Against Rainbow Table Attacks**
To protect against rainbow tables, **add a salt** to each password before hashing.

### **✅ What is a Salt?**
A **salt** is a **randomly generated value** that is **unique per user** and stored alongside the hash.  
It ensures that even **identical passwords** produce **different hashes**.

### **📝 Example of Password Hashing with a Salt**
🔹 **Password:** `AL4RMc10k`  
🔹 **Salt:** `Y4UV*^(=go_!`  
🔹 **Concatenated String:** `AL4RMc10kY4UV*^(=go_!`  
🔹 **Hashed Password:** `e95a3f68c4a8db5a6b789f60b9d239a1`

📌 Even if **two users** have the same password, their stored hashes will be **different** because of the unique salt.

---

## **💡 What Are the Best Hashing Algorithms for Password Storage?**
Not all hash functions are secure!  
Avoid **MD5, SHA-1, and even SHA-256** for password storage.  

🔹 **Recommended Password Hashing Functions:**  
✔ **Argon2** (Best choice! 🚀)  
✔ **Bcrypt**  
✔ **Scrypt**  
✔ **PBKDF2**  

👉 **Why these?** They include built-in salting and key stretching, making brute-force attacks much harder.

---

## **🔑 Why Not Just Encrypt Passwords Instead?**
Encryption might seem like a good idea, but **it requires a decryption key**.  
If an attacker **gets access to the encryption key**, they can **decrypt every password** instantly.

📌 **Password Hashing vs. Encryption**

| **Method** | **Can be reversed?** | **Good for password storage?** |
|-----------|----------------|------------------------|
| 🔑 **Encryption** | ✅ Yes | ❌ No (Needs a key) |
| 🔐 **Hashing** | ❌ No | ✅ Yes (One-way function) |

✔ **Passwords should always be hashed, NOT encrypted!**

---

## **📌 Secure Password Storage Best Practices**
✔ **Always hash passwords using Argon2, bcrypt, Scrypt, or PBKDF2.**  
✔ **NEVER store passwords in plaintext!**  
✔ **ALWAYS use a unique salt for each user.**  
✔ **Avoid insecure algorithms like MD5, SHA-1, or SHA-256 for password hashing.**  
✔ **DO NOT encrypt passwords—use one-way hashing instead!**  

🔐 **Proper password storage ensures users’ accounts remain secure, even if the database is leaked.**

---
# 🔓 **4. Cracking Password Hashes: Offensive Security Perspective

## **🔍 Identifying Hash Types**
If we obtain a **hashed password**, our first step is to **identify the hash type** before attempting to crack it.  

### **💡 Hash Identification Tools**
✔️ **hashID** - Automated hash recognition (not always reliable).  
✔️ **hash-identifier** - Another tool for detecting hash formats.  
✔️ **Manual Analysis** - Using **context** and **prefixes** to determine the type.  

Hash recognition tools **often confuse formats**, so it's important to **verify the context**.

---

## **🔑 Hash Formats in Linux**
Linux stores password hashes in **`/etc/shadow`**, a file **only readable by root**.  

📌 **Linux password hash format:**  
```

$prefix$options$salt$hash

```

### **Common Unix/Linux Hash Prefixes**
| **Prefix**  | **Algorithm** |
|------------|------------------------------|
| **$y$**   | yescrypt (modern default) |
| **$gy$**  | gost-yescrypt |
| **$7$**   | scrypt |
| **$2b$, $2y$, $2a$, $2x$** | bcrypt |
| **$6$**   | SHA-512 (sha512crypt) |
| **$5$**   | SHA-256 (sha256crypt) |
| **$md5$** | SunMD5 |
| **$1$**   | MD5 (md5crypt, outdated) |

💡 **Example from `/etc/shadow`** (modern Linux system):
```

user:$y$j9T$76UzfgEM5PnymhQ7TlJey1$/OOSg64dhfF.TigVPdzqiFang6uZA4QA1pzzegKdVm4:19400:0:99999:7:::

```
🔹 **Algorithm:** `$y$` → yescrypt  
🔹 **Salt:** `76UzfgEM5PnymhQ7TlJey1`  
🔹 **Hash:** `/OOSg64dhfF.TigVPdzqiFang6uZA4QA1pzzegKdVm4`

---

## **🖥️ Hash Formats in Windows**
Windows passwords are stored as **NTLM hashes** in the **SAM (Security Accounts Manager)**.  

💡 **Windows Hash Formats:**

| **Hash Type** | **Description** |
|--------------|----------------|
| **LM Hash**  | **Weak, outdated** (only uppercase, max 14 chars) |
| **NT Hash (NTLM)** | **Modern format** (stored in SAM) |

🔍 **Windows hashes can be extracted with tools like:**
✔️ `mimikatz`  
✔️ `pwdump`  
✔️ `hashdump` (via Metasploit)

🛑 **NTLM hashes visually resemble MD4 and MD5 hashes, so context is key!**

💡 **Example NTLM Hash**
```

AAD3B435B51404EEAAD3B435B51404EE:E52CAC67419A9A22B52202FDF9A8D843

```
🔹 **LM Hash:** `AAD3B435B51404EEAAD3B435B51404EE`  
🔹 **NT Hash:** `E52CAC67419A9A22B52202FDF9A8D843`

---

## **⚡ Cracking Hashes**
Once we identify the hash type, we can attempt to **crack** it using tools like:

### **🔹 Hashcat (GPU-based, fast)**
✔ `hashcat -m 1000 -a 0 hashes.txt rockyou.txt` *(NTLM cracking example)*  
✔ `hashcat -m 1800 -a 0 hashes.txt wordlist.txt` *(SHA-512 example)*  

### **🔹 John the Ripper (CPU-based, flexible)**
✔ `john --wordlist=rockyou.txt hash.txt`  
✔ `john --format=nt hash.txt` *(For NTLM hashes)*  

💡 **John can also brute-force encrypted private SSH keys**:
✔ `ssh2john id_rsa > hash.txt`  
✔ `john --wordlist=rockyou.txt hash.txt`

---

## **🔗 Additional Resources**
✔ **[Hashcat Example Hashes](https://hashcat.net/wiki/doku.php?id=example_hashes)**  
✔ **[Online Hash Lookup](https://hashes.com/en/decrypt/hash)**  

🔐 **Understanding password hashing and cracking techniques helps improve security defenses.**

---
# 🔓 **5. Cracking Password Hashes with GPUs**

## **🚀 Hash Cracking Overview**
Hashes **cannot** be decrypted; they must be **cracked** by **hashing different inputs** (e.g., passwords from `rockyou.txt`), adding a **salt** if necessary, and comparing the output to the **target hash**.

✔ **Common Cracking Tools:**  
- **Hashcat** (GPU-based, fast)
- **John the Ripper** (CPU-based, flexible)

---

## **🎮 Cracking Passwords with GPUs**
Modern **GPUs** are optimised for **parallel mathematical computations**, making them **ideal** for password cracking. Some **hashing algorithms (e.g., Bcrypt)** are **designed to resist GPU acceleration**.

✔ **GPU-Optimised Hashcat Usage**
- Faster than CPU cracking
- Efficient for **MD5, NTLM, SHA-1, SHA-256**, etc.
- Works best when run on the **host OS (not a VM)**

🚫 **Cracking in a Virtual Machine (VM)**
- **VMs lack direct GPU access** (unless GPU passthrough is configured)
- **Performance degradation** due to virtualisation overhead
- **Best practice:** Run cracking tools **on the host OS** for optimal speed

---

## **🛠️ Cracking Hashes with Hashcat**
### **🔹 Basic Hashcat Syntax**
```

hashcat -m <hash_type> -a <attack_mode> hashfile wordlist

```
✔ **Options Breakdown**

| Option         | Description                                                |
| -------------- | ---------------------------------------------------------- |
| **`-m`**       | Hash type (e.g., `1000` for NTLM, `3200` for Bcrypt)       |
| **`-a`**       | Attack mode (`0` for wordlist attack, `3` for brute-force) |
| **`hashfile`** | File containing the hash                                   |
| **`wordlist`** | Wordlist (e.g., `/usr/share/wordlists/rockyou.txt`)        |

---

### **💡 Example Hashcat Usage**
✔ **Crack an NTLM hash (Windows passwords)**
```

hashcat -m 1000 -a 0 hash.txt /usr/share/wordlists/rockyou.txt

```
✔ **Crack a Bcrypt hash**
```

hashcat -m 3200 -a 0 hash.txt /usr/share/wordlists/rockyou.txt

```
✔ **Crack an SHA-256 hash**
```

hashcat -m 1400 -a 0 hash.txt /usr/share/wordlists/rockyou.txt

```

📌 **Pro Tip:** If a hash is salted, ensure you properly format the hash input in **hash:salt** format.

---

## **🛠️ Cracking Hashes with John the Ripper**
### **🔹 Basic John Syntax**
```

john --wordlist=wordlist.txt hash.txt

```
✔ **Example Cracking NTLM Hash**
```

john --format=nt --wordlist=/usr/share/wordlists/rockyou.txt hash.txt

```
✔ **Brute-force a Hash**
```

john --incremental hash.txt

```

📌 **Pro Tip:**  
✔ Convert **SSH Private Keys** for cracking with:
```

ssh2john id_rsa > hash.txt john --wordlist=rockyou.txt hash.txt

```

---

## **🔗 Online Resources for Hash Cracking**
✔ **[Hashcat Example Hashes](https://hashcat.net/wiki/doku.php?id=example_hashes)**
✔ **[Online Hash Lookup](https://hashes.com/en/decrypt/hash)**
✔ **[CrackStation](https://crackstation.net/)** (Not recommended for learning)

---

## **🚀 Summary**
✔ **Use Hashcat** for **GPU-accelerated** cracking  
✔ **Use John the Ripper** for **CPU-based** attacks  
✔ **Avoid using VMs** for GPU-based cracking  
✔ **Salts prevent rainbow table attacks**  
✔ **Experiment with different attack modes** (wordlist, brute-force)

🔐 **Understanding password cracking enhances cybersecurity awareness and helps implement stronger defense mechanisms.**

---
# 🔍 **6. Integrity Checking with Hashing**

## **🔹 Ensuring Data Integrity**
Hashing plays a vital role in ensuring **data integrity**, confirming that a file has not been altered. A single-bit change in a file results in a **drastically different hash**, making it a reliable method for integrity verification.

### **✔ Common Integrity Use Cases**
1. **Verifying Downloads:**  
   - Websites provide hash values for files (e.g., ISO files).  
   - Running a **hash check** ensures the downloaded file is **not corrupted or tampered with**.
2. **Finding Duplicate Files:**  
   - If two files produce the **same hash**, they are identical.  
   - Useful for **deleting redundant files** in storage management.  
3. **Detecting File Modifications:**  
   - Running periodic hash checks can detect **unauthorised changes** to critical system files.

### **✔ Example: Verifying a File with `sha256sum`**
```

sha256sum downloaded.iso

```
Compare the output to the official hash value provided by the website. If they match, the file is intact.

---

## **🔹 HMAC (Keyed-Hash Message Authentication Code)**  
HMAC ensures both **authenticity** (sender verification) and **integrity** (data unchanged).

### **✔ How HMAC Works**
4. A **secret key** (K) is padded and XORed with constants.
5. The **message (M)** is hashed with the XORed key.
6. The result is hashed again with a second key transformation.
7. The final output is the **HMAC value**.

📌 **HMAC Formula**
```

HMAC(K, M) = H((K ⊕ opad) || H((K ⊕ ipad) || M))

````
✔ `M` = Message  
✔ `K` = Secret Key  
✔ `H` = Hash function (e.g., SHA-256)  
✔ `⊕` = XOR operation  
✔ `||` = Concatenation  
✔ `ipad` = Inner padding  
✔ `opad` = Outer padding  

---

## **🔹 Why Use HMAC?**
✔ **Prevents Data Tampering** – Detects even minor changes.  
✔ **Authenticates Sender** – Ensures the message came from the **trusted source** with the correct **secret key**.  
✔ **Used in Security Protocols** – Found in **TLS, HTTPS, JWT authentication, and API security**.

### **✔ Example: Generating an HMAC in Python**
```python
import hmac
import hashlib

message = b"Secure Message"
key = b"SuperSecretKey"

hmac_value = hmac.new(key, message, hashlib.sha256).hexdigest()
print("Generated HMAC:", hmac_value)
````

This ensures **data authenticity** and **prevents tampering**.

---

## **🚀 Summary**

✔ **Hashes ensure file integrity** – Used to verify downloads, detect file tampering, and find duplicates.  
✔ **HMAC provides both integrity & authentication** – Uses a **secret key** to prevent unauthorised modifications.  
✔ **Security Applications** – HMAC is widely used in secure communications, API authentication, and cryptographic protocols.

🔐 **Ensuring data integrity is a fundamental aspect of cybersecurity!**

----
# 🔍 **7. Hashing vs Encoding vs Encryption**

## **🔹 Understanding Hashing**
✔ Hashing is a **one-way process** that takes input data and produces a **fixed-size** output (hash value).  
✔ A **small change** in the input drastically **changes the hash**.  
✔ **Irreversible** – You **cannot retrieve** the original input from the hash.  
✔ Used for **password storage, data integrity, and digital signatures**.  

### **✔ Example: Hashing a String in Python**
```python
import hashlib

data = "Hash Me!"
hashed_value = hashlib.sha256(data.encode()).hexdigest()
print("SHA-256 Hash:", hashed_value)
````

📌 **Key Points:**

- Hashing is **not encryption**.
- Cannot retrieve **original data** from a hash.
- Different input produces a **completely different hash**.

---

## **🔹 Understanding Encoding**

✔ Encoding **converts data into another format** for compatibility or storage.  
✔ **Reversible** – Can be **decoded back** into the original form.  
✔ Common encoding formats:

- **Text Encoding:** ASCII, UTF-8, UTF-16
- **Data Encoding:** Base64, Base32

### **✔ Example: Base64 Encoding & Decoding in Python**

```python
import base64

message = "Encode Me!"
encoded = base64.b64encode(message.encode()).decode()
decoded = base64.b64decode(encoded).decode()

print("Base64 Encoded:", encoded)
print("Base64 Decoded:", decoded)
```

📌 **Key Points:**

- Encoding is **not encryption**.
- Used for **data transport & storage** (e.g., **email attachments, images in HTML**).
- **Does not provide confidentiality** – anyone can decode it.

---

## **🔹 Understanding Encryption**

✔ Encryption **converts plaintext into ciphertext** using a **key** and an **algorithm**.  
✔ **Reversible** – Only **decryptable with the correct key**.  
✔ Used for **secure communication** (e.g., HTTPS, VPNs, messaging apps).  
✔ Common encryption algorithms:

- **Symmetric Encryption:** AES, DES, 3DES
- **Asymmetric Encryption:** RSA, ECC

### **✔ Example: AES Encryption in Python**

```python
from Crypto.Cipher import AES
import base64

key = b'Sixteen byte key'
cipher = AES.new(key, AES.MODE_EAX)
nonce = cipher.nonce
ciphertext, tag = cipher.encrypt_and_digest(b"Encrypt Me!")

print("Ciphertext:", base64.b64encode(ciphertext).decode())
```

📌 **Key Points:**

- **Reversible** with the right **key**.
- Provides **confidentiality** (keeps data private).
- Used in **secure web browsing (TLS), SSH, and data protection**.

---

## **🚀 Summary: Hashing vs Encoding vs Encryption**

|Feature|Hashing 🔑|Encoding 📝|Encryption 🔐|
|---|---|---|---|
|**Purpose**|Verify data integrity|Data compatibility|Data confidentiality|
|**Reversible?**|❌ No|✅ Yes|✅ Yes (with key)|
|**Security?**|✅ Yes (integrity, not secrecy)|❌ No|✅ Yes (confidentiality)|
|**Examples**|SHA-256, MD5|Base64, UTF-8|AES, RSA, ECC|
|**Use Cases**|Password hashing, file integrity|Text transmission, data storage|Secure communication, file encryption|

---

## **🔹 Final Thoughts**

✔ **Hashing** ensures **data integrity** but is **one-way**.  
✔ **Encoding** ensures **data compatibility** but **is not secure**.  
✔ **Encryption** ensures **confidentiality** and is **reversible with a key**.

🔐 **Use the right technique for the right purpose!**