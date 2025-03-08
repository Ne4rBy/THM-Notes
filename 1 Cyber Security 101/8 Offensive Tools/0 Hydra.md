# 📚 **1. Introduction to Hydra**

**Hydra** is an **online brute-force password cracking tool** that automates login attempts against various authentication services.

✔ **Used for penetration testing to test weak passwords.**  
✔ **Supports a wide range of protocols (SSH, FTP, HTTP, RDP, etc.).**

---

## 🏛 **1️⃣ What is Hydra?**

Hydra **automates the process of brute-forcing login credentials** by attempting multiple password combinations against a target service.

📌 **Brute Force in Action**

- Manually guessing passwords is **time-consuming**.
- Hydra **automates this process**, allowing for **rapid login attempts** using **predefined wordlists**.

📌 **Commonly Targeted Protocols**  
✔ **Remote Services** → SSH, FTP, Telnet, RDP  
✔ **Email Services** → SMTP, POP3, IMAP  
✔ **Web Applications** → HTTP(S) Forms, HTTP Basic Auth  
✔ **Databases** → MySQL, PostgreSQL, MSSQL, Oracle  
✔ **Network Services** → SNMP, LDAP, SMB

---

## 🔹 **2️⃣ Installing Hydra**

✔ **Kali Linux & AttackBox:** Hydra **comes pre-installed**.  
✔ **Other Linux Distributions:** Install using:

```bash
sudo apt install hydra  # Debian-based
sudo dnf install hydra  # Fedora-based
```

✔ **Source Installation:** Available at the **[official THC-Hydra repository](https://github.com/vanhauser-thc/thc-hydra)**.

---

## 🔹 **3️⃣ The Importance of Strong Passwords**

✔ Weak passwords **are easily guessed** using large password lists.  
✔ **Common default credentials** (e.g., `admin:password`) are **routinely exploited**.  
✔ **Best Practices:**

- Use **long, complex passwords** (uppercase, lowercase, numbers, special characters).
- **Change default credentials** immediately.
- Implement **multi-factor authentication (MFA)** to prevent brute-force attacks.

---
# 📚 **2. Hydra Commands & Usage**

**Hydra** can perform **brute-force attacks** against various **services and web applications** by automating login attempts.

✔ **Requires knowledge of the target service and authentication method.**  
✔ **Can brute-force remote services (SSH, FTP) and web login forms (HTTP POST).**

---

## 🏛 **1️⃣ Brute-Forcing SSH with Hydra**

**Basic syntax:**

```bash
hydra -l <username> -P <password_list> <MACHINE_IP> -t 4 ssh
```

📌 **Breakdown of Options**

|Option|Description|
|---|---|
|`-l`|Specifies the username for login.|
|`-P`|Indicates the **password list** to use.|
|`-t`|Sets the number of **parallel threads**.|
|`ssh`|Defines the target **protocol** (SSH).|

📌 **Example: Brute-Forcing SSH**

```bash
hydra -l root -P passwords.txt MACHINE_IP -t 4 ssh
```

✔ Uses **root** as the username.  
✔ Tries passwords from **passwords.txt**.  
✔ Runs **4 concurrent threads** for faster brute force attempts.

---

## 🔹 **2️⃣ Brute-Forcing Web Login Forms (POST Method)**

**Basic syntax:**

```bash
sudo hydra -l <username> -P <password_list> <MACHINE_IP> http-post-form "<path>:<login_credentials>:<invalid_response>"
```

📌 **Breakdown of Options**

|Option|Description|
|---|---|
|`-l`|Specifies the username for login.|
|`-P`|Indicates the password list.|
|`http-post-form`|Defines the **type of form** being attacked (POST).|
|`<path>`|The **login page URL** (e.g., `login.php`).|
|`<login_credentials>`|The username & password fields (`username=^USER^&password=^PASS^`).|
|`<invalid_response>`|The **failure message** when login fails (e.g., `"Incorrect password"`).|
|`-V`|Enables **verbose mode** (shows each attempt).|

📌 **Example: Brute-Forcing a Web Login Form**

```bash
hydra -l admin -P passwords.txt MACHINE_IP http-post-form "/:username=^USER^&password=^PASS^:F=incorrect" -V
```

✔ The login page is **`/`** (main page).  
✔ Replaces **`^USER^`** and **`^PASS^`** with credentials from the wordlist.  
✔ Stops when the server does **not** return `"incorrect"`.

---

## 🔹 **3️⃣ Finding Login Form Details**

✔ Use **browser developer tools** (Network tab) to inspect the **login request type (GET/POST)**.  
✔ Check **HTML source code** for form **input fields (`username`, `password`)**.  
✔ Identify **failed login messages** (e.g., `"Invalid credentials"`).

---

## 🔹 **4️⃣ Summary**

✔ Hydra can **brute-force login attempts** on **SSH, FTP, and web forms**.  
✔ Requires **target username**, **password list**, and **login form structure**.  
✔ **Parallel threads (`-t`) speed up brute-force attacks**.  
✔ **Verbose mode (`-V`) shows real-time attempts and results**.