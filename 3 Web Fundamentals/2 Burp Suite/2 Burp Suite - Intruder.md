# **1. Introduction to Burp Suite Intruder**

---

## **📌 1.1 What is Burp Suite Intruder?**

Burp Suite **Intruder** is a built-in **fuzzing and automation tool** that allows **automated request modification** for repetitive testing with different input values.

### **🔹 Common Uses of Intruder:**

✅ **Brute-forcing login credentials** by testing different usernames/passwords.  
✅ **Fuzzing web application inputs** to find vulnerabilities like **SQL Injection (SQLi), Cross-Site Scripting (XSS), or Server-Side Request Forgery (SSRF)**.  
✅ **Discovering hidden endpoints and directories** using wordlists.  
✅ **Testing virtual hosts and subdomains** for misconfigurations.

🔴 **Limitations of Burp Community Edition:**

- **Rate-limited**, making **Intruder slow** compared to **Burp Suite Professional**.
- Alternative **command-line tools like ffuf, Wfuzz, or Gobuster** might be more efficient for brute-force testing.

---

## **📌 1.2 Understanding the Intruder Interface**

When you open Intruder, you'll see a **target field** and four main tabs:

### **🔹 1. Positions Tab**

**Purpose:**

- Defines where **payloads** (input variations) will be inserted in the request.
- Uses **§ symbols** to highlight replaceable values.

**Example Request (Before Setting Positions):**

```http
POST /login HTTP/1.1
Host: target.thm
Content-Type: application/x-www-form-urlencoded
Content-Length: 42

username=admin&password=PASSWORD
```

**Example Request (After Setting Positions):**

```http
POST /login HTTP/1.1
Host: target.thm
Content-Type: application/x-www-form-urlencoded
Content-Length: 42

username=§admin§&password=§PASSWORD§
```

Intruder will **replace the §-marked words** with payload values from a wordlist.

---

### **🔹 2. Payloads Tab**

**Purpose:**

- Selects **wordlists** or **custom values** to insert into the positions set in the previous step.
- Options include:
    - **Simple List:** Loads a **text file** of payloads (e.g., usernames, passwords).
    - **Numbers:** Generates a **sequence of numbers** (useful for ID enumeration).
    - **Date Strings:** Creates **date-based payloads** (e.g., timestamps).
    - **Character Substitutions:** Modifies payloads by replacing characters (useful for bypassing filters).

Example **Simple List** (for password brute-forcing):

```
password123
admin123
qwerty
letmein
```

---

### **🔹 3. Resource Pool Tab**

**Purpose:**

- Controls **how system resources** are allocated for Intruder attacks.
- **Only useful in Burp Suite Professional** (ignored in the Community Edition).

---

### **🔹 4. Settings Tab**

**Purpose:**

- Defines how Burp handles **responses** and **filters attack results**.
- Options include:
    - **Marking requests with specific words** (e.g., "Invalid password").
    - **Handling HTTP redirects** (following or ignoring 3xx responses).
    - **Modifying concurrency settings** (only in the Professional version).

---

## **📌 1.3 What is Fuzzing?**

🔍 **Fuzzing** = **Automated testing** by sending a variety of inputs to identify vulnerabilities.

### **🔹 Example: Directory Fuzzing**

Sending a wordlist of **common directories** to a web server to **find hidden pages**:

```http
GET /WORD_GOES_HERE HTTP/1.1
Host: 10.10.25.35
```

💡 **Example Payloads:**

```
admin
backup
config
private
robots.txt
```

💡 **Example Requests Sent by Intruder:**

```
GET /admin HTTP/1.1
GET /backup HTTP/1.1
GET /config HTTP/1.1
```

---

## **📌 1.4 Summary**

📌 **Burp Intruder** is an **automated fuzzing tool** for **brute-force attacks, endpoint discovery, and vulnerability testing**.  
📌 **Positions define where payloads are inserted**, and **Payloads control input variations**.  
📌 **Burp Community Edition is rate-limited**, making tools like **ffuf** or **Wfuzz** more efficient for large-scale fuzzing.

🚀 **Next, we will explore attack types in Intruder and practical use cases.**

---
# **2. Configuring Attack Positions in Burp Suite Intruder**

---

## **📌 2.1 Understanding Attack Positions**

Before launching an attack in **Burp Suite Intruder**, we need to define where **payloads** (test inputs) will be inserted in the request. These locations are called **positions**.

### **🔹 How to Set Positions**

- **Burp Suite automatically detects** possible injection points and marks them using **§ symbols**.
- **We can manually add or remove positions** to refine our attack.

---

## **📌 2.2 Navigating the Positions Tab**

In the **Positions tab**, Burp provides **three key options** for managing positions:

### **🔹 1. Add §**

- **Manually add positions** by highlighting text and clicking **"Add §"**.
- Example:
    
    ```http
    POST /login HTTP/1.1
    Host: target.thm
    Content-Type: application/x-www-form-urlencoded
    Content-Length: 42
    
    username=§admin§&password=§password123§
    ```
    
    - Intruder will replace `§admin§` and `§password123§` with **payloads**.

---

### **🔹 2. Clear §**

- **Removes all defined positions**, allowing you to start fresh.
- Useful if **Burp's automatic detection is incorrect**.

---

### **🔹 3. Auto §**

- **Burp automatically detects injection points** and adds § symbols.
- Works well for:
    - **Login forms** (username & password fields).
    - **GET requests with query parameters**.
    - **Headers and cookies that may contain injectable values**.

---

## **📌 2.3 Practical Example**

### **🔹 Request Before Setting Positions**

```http
POST /login HTTP/1.1
Host: target.thm
Content-Type: application/x-www-form-urlencoded
Content-Length: 42

username=admin&password=password123
```

### **🔹 Request After Setting Positions**

```http
POST /login HTTP/1.1
Host: target.thm
Content-Type: application/x-www-form-urlencoded
Content-Length: 42

username=§admin§&password=§password123§
```

- **Intruder will replace `admin` and `password123`** with values from a **wordlist**.

---

## **📌 2.4 Summary**

✅ **Positions define where Intruder injects test inputs (payloads).**  
✅ **Use "Add §" for manual selection, "Clear §" to reset, and "Auto §" for automatic detection.**  
✅ **Ensure positions are correctly set before running an attack.**

🚀 **Next, we will explore different attack types and payload configurations.**

---
# **3. Configuring Payloads in Burp Suite Intruder**

---

## **📌 3.1 Understanding the Payloads Tab**

In **Burp Suite Intruder**, the **Payloads tab** allows us to: ✅ Select the **attack positions** we defined earlier.  
✅ Choose **payload types** for the attack.  
✅ Load **wordlists** or generate dynamic payloads.  
✅ Apply **processing rules** and **encoding options**.

The **Payloads tab** is divided into four main sections:

---

## **📌 3.2 Payload Sets**

This section allows us to:

- **Select the attack position** where the payload will be inserted.
- **Assign payloads to specific fields** based on the attack type.

### **🔹 Payload Sets and Attack Types**

|**Attack Type**|**Number of Payload Sets**|**Use Case**|
|---|---|---|
|**Sniper**|1|Brute-force attacks on a single input.|
|**Battering Ram**|1|Repeating the same payload in multiple positions.|
|**Pitchfork**|**One per position**|Testing multiple fields with different payloads at the same time.|
|**Cluster Bomb**|**One per position**|Testing combinations of multiple payloads in multiple positions.|

🔹 **Example: Login Form with Pitchfork**

```http
POST /login HTTP/1.1
Host: target.thm
Content-Type: application/x-www-form-urlencoded
Content-Length: 42

username=§admin§&password=§password123§
```

- **Payload Set 1** → `admin`, `user1`, `test`
- **Payload Set 2** → `password123`, `123456`, `qwerty`

Burp will try each username **with its corresponding** password.

---

## **📌 3.3 Payload Settings**

This section allows us to:

- **Manually add payloads** or **import wordlists**.
- Modify payloads **based on the attack type**.

### **🔹 Options for Managing Payloads**

- **Add text box** → Manually enter payloads.
- **Paste lines** → Copy-paste a list.
- **Load from file** → Import a **wordlist**.
- **Remove/Clear** → Delete payloads.

🚀 **Pro Tip:** Be cautious when loading large wordlists as **Burp Suite Community Edition is rate-limited**.

---

## **📌 3.4 Payload Processing**

Allows **modifications before sending** the request.

🔹 **Common processing rules**:

- **Capitalize words** → `admin` → `Admin`
- **Add a prefix/suffix** → `password` → `password123`
- **Regex-based filtering** → Skip unwanted payloads.
- **Encode or hash payloads** → Base64 encode, URL encode, MD5 hash, etc.

---

## **📌 3.5 Payload Encoding**

Ensures payloads are sent **correctly formatted**.

🔹 **Options include**:

- **URL Encoding (default)** → Converts special characters (e.g., space → `%20`, `/` → `%2F`).
- **Custom Encoding** → Modify specific characters.
- **Disable Encoding** → Send payloads **as is**.

🚀 **Pro Tip:** If an attack fails, **try disabling encoding** in case the application expects raw input.

---

## **📌 3.6 Summary**

✅ **Payload Sets** → Assign attack positions based on attack type.  
✅ **Payload Settings** → Add wordlists, manual entries, or dynamic payloads.  
✅ **Payload Processing** → Modify payloads before sending.  
✅ **Payload Encoding** → Ensure payloads are transmitted correctly.

🚀 **Next, we will explore different attack types and how to execute Intruder attacks.**

---
# **4. Attack Types in Burp Suite Intruder**

---

## **📌 4.1 Selecting the Right Attack Type**

Burp Suite Intruder provides **four attack types**, each designed for specific **fuzzing scenarios**.

|**Attack Type**|**Payload Insertion**|**Use Case**|
|---|---|---|
|**Sniper**|One payload at a time, iterating through each position.|Testing a **single input field** (e.g., username enumeration).|
|**Battering Ram**|Same payload inserted in multiple positions.|Testing when **multiple parameters** should have the **same** value.|
|**Pitchfork**|Different payloads inserted into different positions simultaneously.|Testing **login forms** where username and password require **separate** payloads.|
|**Cluster Bomb**|Tests every combination of payloads in multiple positions.|**Comprehensive brute-force attacks** (e.g., username + password permutations).|

---

## **📌 4.2 Attack Type Breakdown**

### **🔹 Sniper Attack (Default)**

✅ Inserts **one** payload at a time in a **single** position.  
✅ Iterates through all payloads **sequentially**.  
✅ Best for **testing individual fields** like login usernames or fuzzing HTTP parameters.

🚀 **Example: Username Enumeration**

```http
POST /login HTTP/1.1
Host: target.thm
Content-Type: application/x-www-form-urlencoded

username=§admin§&password=12345
```

**Payloads:**

- `admin`
- `administrator`
- `root`
- `test`

---

### **🔹 Battering Ram Attack**

✅ Uses **one** payload set across **multiple** positions.  
✅ Best for **testing race conditions** or parameters that must contain the **same value**.

🚀 **Example: API Key Testing**

```http
POST /api/auth HTTP/1.1
Host: target.thm
Content-Type: application/x-www-form-urlencoded

key=§APIKEY§&verify=§APIKEY§
```

**Payloads:**

- `1234ABCD`
- `5678EFGH`
- `ADMINKEY`

📌 Since both fields are **identical**, Battering Ram **tests them together**.

---

### **🔹 Pitchfork Attack**

✅ Uses **different** payload sets for **multiple positions**.  
✅ Best for **simultaneous** testing of **separate parameters**.  
✅ Great for **login brute-force attacks**.

🚀 **Example: Testing Username & Passwords Together**

```http
POST /login HTTP/1.1
Host: target.thm
Content-Type: application/x-www-form-urlencoded

username=§admin§&password=§password123§
```

**Payload Set 1 (Usernames)**:

- `admin`
- `root`
- `test`

**Payload Set 2 (Passwords)**:

- `password123`
- `123456`
- `qwerty`

📌 **Each row in the payload list is tested together** (`admin:password123`, `root:123456`, etc.).

---

### **🔹 Cluster Bomb Attack**

✅ **Tests every combination** of payloads across **multiple positions**.  
✅ Best for **exhaustive brute-force** scenarios.  
✅ Great for **multi-factor authentication testing**.

🚀 **Example: Testing Username, Password, and Token Combinations**

```http
POST /login HTTP/1.1
Host: target.thm
Content-Type: application/x-www-form-urlencoded

username=§admin§&password=§password123§&2fa_token=§123456§
```

**Payload Set 1 (Usernames)**:

- `admin`
- `root`

**Payload Set 2 (Passwords)**:

- `password123`
- `123456`

**Payload Set 3 (2FA Tokens)**:

- `123456`
- `654321`

📌 **Burp will test every combination**:

- `admin:password123:123456`
- `admin:password123:654321`
- `admin:123456:123456`
- `root:password123:123456`, etc.

---

## **📌 4.3 Summary**

✅ **Sniper** → Best for testing **one field at a time** (e.g., usernames, HTTP parameters).  
✅ **Battering Ram** → Best when **all positions need the same payload** (e.g., API keys).  
✅ **Pitchfork** → Best when **different positions need separate payloads** (e.g., login brute-force).  
✅ **Cluster Bomb** → Best for **comprehensive testing of all payload combinations**.

🚀 **Next, we will execute an Intruder attack using one of these methods!**

---
# **5. Sniper Attack Type in Burp Suite Intruder**

---

## **📌 5.1 Overview of Sniper Attack**

The **Sniper attack type** in Burp Suite Intruder is used for **single-position attacks**, where we replace **one parameter at a time** with different values from a payload list.

✅ **Best for:**

- **Brute-forcing login credentials** (e.g., testing usernames or passwords).
- **Testing API parameters** (e.g., looking for valid session tokens or API keys).
- **Discovering input validation issues** (e.g., fuzzing form inputs for XSS or SQLi).

---

## **📌 5.2 How Sniper Attack Works**

A Sniper attack works by:

1. Selecting **one** position at a time.
2. Replacing it with **each payload** in the wordlist.
3. Moving to the **next position** and repeating the process.

### **🔹 Example HTTP Request**

```http
POST /support/login/ HTTP/1.1
Host: 10.10.25.35
User-Agent: Mozilla/5.0 (X11; Ubuntu; Linux x86_64; rv:80.0) Gecko/20100101 Firefox/80.0
Content-Type: application/x-www-form-urlencoded
Content-Length: 37
Connection: close
Referer: http://10.10.25.35/support/login/

username=§pentester§&password=§Expl01ted§
```

Here, **§pentester§** and **§Expl01ted§** are **fuzzing positions** where we insert our payloads.

---

## **📌 5.3 Example Sniper Attack Execution**

Assume we have a **wordlist** with three words:

```
burp
suite
intruder
```

Intruder will **substitute each payload into one position at a time**:

|**Request #**|**Request Body**|
|---|---|
|**1**|`username=burp&password=Expl01ted`|
|**2**|`username=suite&password=Expl01ted`|
|**3**|`username=intruder&password=Expl01ted`|
|**4**|`username=pentester&password=burp`|
|**5**|`username=pentester&password=suite`|
|**6**|`username=pentester&password=intruder`|

🔹 **Formula to Calculate Requests:**

```
Total Requests = Number of Words * Number of Positions
```

📌 **Example Calculation:**  
If we have **3 words** and **2 positions**, we get **3 × 2 = 6 requests**.

---

## **📌 5.4 When to Use Sniper Attack**

|**Scenario**|**Example Payloads**|**Use Case**|
|---|---|---|
|**Username enumeration**|`admin, user, test`|Checking for valid usernames.|
|**Password brute-force**|`123456, password, letmein`|Guessing weak passwords.|
|**Testing API keys**|`APIKEY1, APIKEY2, APIKEY3`|Checking valid API keys.|
|**Fuzzing HTTP parameters**|`<script>alert(1)</script>`|Testing for XSS vulnerabilities.|

---

## **📌 5.5 Steps to Perform a Sniper Attack in Burp Suite**

4. **Capture a request** in **Burp Proxy** (e.g., login request).
5. **Send the request to Intruder** (`Ctrl + I` or Right-click → "Send to Intruder").
6. **Go to the "Positions" tab** and select **one parameter** for fuzzing.
7. **Choose "Sniper" as the attack type**.
8. **Go to the "Payloads" tab** and load a **wordlist**.
9. **Start the attack** and analyze responses.

---

## **📌 5.6 Summary**

✅ **Sniper attacks modify one parameter at a time** using a payload list.  
✅ Best for **brute-forcing, fuzzing, and testing** input validation.  
✅ Can be used for **username enumeration, password attacks, and API testing**.  
✅ Total requests = **number of words × number of positions**.

🚀 **Next, we will explore Battering Ram attacks in Intruder!**

---
# **6. Battering Ram Attack Type in Burp Suite Intruder**

---

## **📌 6.1 Overview of Battering Ram Attack**

The **Battering Ram attack type** in Burp Suite Intruder **simultaneously replaces all marked positions with the same payload**. This differs from Sniper, which replaces **one position at a time**.

✅ **Best for:**

- **Brute-forcing login credentials** where username and password are the same (e.g., `admin:admin`).
- **Testing repeated tokens or session IDs** (e.g., JWT, CSRF tokens).
- **Identifying vulnerabilities in mirrored input fields** (e.g., forms that expect identical values).

---

## **📌 6.2 How Battering Ram Works**

Battering Ram **takes a single payload list** and **inserts the same value into all marked positions**.

### **🔹 Example HTTP Request**

```http
POST /support/login/ HTTP/1.1
Host: 10.10.25.35
User-Agent: Mozilla/5.0 (X11; Ubuntu; Linux x86_64; rv:80.0) Gecko/20100101 Firefox/80.0
Content-Type: application/x-www-form-urlencoded
Content-Length: 37
Connection: close
Referer: http://10.10.25.35/support/login/

username=§pentester§&password=§Expl01ted§
```

Here, **§pentester§** and **§Expl01ted§** are **fuzzing positions** where we insert our payloads.

---

## **📌 6.3 Example Battering Ram Execution**

Assume we have a **wordlist** with three words:

```
burp
suite
intruder
```

Intruder will **insert the same value into all positions at once**:

|**Request #**|**Request Body**|
|---|---|
|**1**|`username=burp&password=burp`|
|**2**|`username=suite&password=suite`|
|**3**|`username=intruder&password=intruder`|

🔹 **Formula to Calculate Requests:**

```
Total Requests = Number of Words
```

📌 **Example Calculation:**  
If we have **3 words**, we get **3 total requests**.

---

## **📌 6.4 When to Use Battering Ram Attack**

|**Scenario**|**Example Payloads**|**Use Case**|
|---|---|---|
|**Brute-forcing identical credentials**|`admin, root, user`|Checking for `admin:admin`, `root:root`, etc.|
|**Testing session tokens**|`sessionID1, sessionID2`|Checking if a session token is used twice.|
|**Mirrored input validation**|`test123, welcome`|Testing if input fields require the same value.|
|**Finding CSRF token reuse**|`token123, token456`|Checking if a CSRF token is reused.|

---

## **📌 6.5 Steps to Perform a Battering Ram Attack in Burp Suite**

1. **Capture a request** in **Burp Proxy** (e.g., login request).
2. **Send the request to Intruder** (`Ctrl + I` or Right-click → "Send to Intruder").
3. **Go to the "Positions" tab** and select **multiple parameters** for fuzzing.
4. **Choose "Battering Ram" as the attack type**.
5. **Go to the "Payloads" tab** and load a **single wordlist**.
6. **Start the attack** and analyze responses.

---

## **📌 6.6 Summary**

✅ **Battering Ram replaces all positions with the same payload**.  
✅ Best for **brute-forcing identical credentials, testing token reuse, and mirrored input fields**.  
✅ Faster than Sniper for **same-value testing**.  
✅ Total requests = **number of words in the payload list**.

🚀 **Next, we will explore Pitchfork attacks in Intruder!**

---
# **7. Pitchfork Attack Type in Burp Suite Intruder**

---

## **📌 7.1 Overview of Pitchfork Attack**

The **Pitchfork attack type** in Burp Suite Intruder allows for **parallel testing of multiple positions using different payloads**.

✅ **Best for:**

- **Credential stuffing attacks** (e.g., `username:password` pairs).
- **Testing multiple input fields with separate wordlists**.
- **Simultaneously testing multiple API parameters**.

---

## **📌 7.2 How Pitchfork Works**

Pitchfork **uses multiple payload sets**—one per position—and **iterates through them in parallel**.

### **🔹 Example HTTP Request**

```http
POST /support/login/ HTTP/1.1
Host: 10.10.25.35
User-Agent: Mozilla/5.0 (X11; Ubuntu; Linux x86_64; rv:80.0) Gecko/20100101 Firefox/80.0
Content-Type: application/x-www-form-urlencoded
Content-Length: 37
Connection: close
Referer: http://10.10.25.35/support/login/

username=§pentester§&password=§Expl01ted§
```

Here, **§pentester§** and **§Expl01ted§** are fuzzing positions where we insert **different** payloads from two **separate** lists.

---

## **📌 7.3 Example Pitchfork Execution**

Assume we have two **wordlists**:

- **Usernames:**
    
    ```
    joel
    harriet
    alex
    ```
    
- **Passwords:**
    
    ```
    J03l
    Emma1815
    Sk1ll
    ```
    

**Intruder generates:**

|**Request #**|**Request Body**|
|---|---|
|**1**|`username=joel&password=J03l`|
|**2**|`username=harriet&password=Emma1815`|
|**3**|`username=alex&password=Sk1ll`|

🔹 **Important:** If one wordlist is shorter than the other, **Intruder stops testing once the shorter list is exhausted**.

---

## **📌 7.4 When to Use Pitchfork Attack**

|**Scenario**|**Example Payloads**|**Use Case**|
|---|---|---|
|**Credential stuffing**|`usernames.txt` + `passwords.txt`|Testing login credentials.|
|**Testing multiple form fields**|`names.txt` + `emails.txt`|Checking different inputs.|
|**Multi-parameter API fuzzing**|`param1.txt` + `param2.txt`|Testing multiple API parameters.|

---

## **📌 7.5 Steps to Perform a Pitchfork Attack in Burp Suite**

1. **Capture a request** in **Burp Proxy** (e.g., login request).
2. **Send the request to Intruder** (`Ctrl + I` or Right-click → "Send to Intruder").
3. **Go to the "Positions" tab** and select **multiple parameters** for fuzzing.
4. **Choose "Pitchfork" as the attack type**.
5. **Go to the "Payloads" tab**:
    - Select **Payload Set 1** and load the **first wordlist** (e.g., usernames).
    - Select **Payload Set 2** and load the **second wordlist** (e.g., passwords).
6. **Start the attack** and analyze responses.

---

## **📌 7.6 Summary**

✅ **Pitchfork uses separate payload sets for each position**.  
✅ Best for **credential stuffing, multi-field testing, and API fuzzing**.  
✅ **Stops when the shortest wordlist is exhausted**.  
✅ Total requests = **number of words in the shortest payload list**.

🚀 **Next, we will explore the Cluster Bomb attack type!**

---
# **8. Cluster Bomb Attack Type in Burp Suite Intruder**

---

## **📌 8.1 Overview of Cluster Bomb Attack**

The **Cluster Bomb attack type** in Burp Suite Intruder tests **every possible combination of payloads** across multiple positions.

✅ **Best for:**

- **Brute-forcing login credentials** when username-password mappings are unknown.
- **Testing multiple form fields with different wordlists**.
- **Fuzzing API endpoints with multiple variable inputs**.

---

## **📌 8.2 How Cluster Bomb Works**

Cluster Bomb **takes multiple payload sets** and **tests all possible combinations**.

### **🔹 Example HTTP Request**

```http
POST /support/login/ HTTP/1.1
Host: 10.10.25.35
User-Agent: Mozilla/5.0 (X11; Ubuntu; Linux x86_64; rv:80.0) Gecko/20100101 Firefox/80.0
Content-Type: application/x-www-form-urlencoded
Content-Length: 37
Connection: close
Referer: http://10.10.25.35/support/login/

username=§pentester§&password=§Expl01ted§
```

Here, **§pentester§** and **§Expl01ted§** are fuzzing positions where different payload sets will be inserted.

---

## **📌 8.3 Example Cluster Bomb Execution**

Assume we have **two wordlists**:

- **Usernames:**
    
    ```
    joel
    harriet
    alex
    ```
    
- **Passwords:**
    
    ```
    J03l
    Emma1815
    Sk1ll
    ```
    

**Intruder generates:**

|**Request #**|**Request Body**|
|---|---|
|**1**|`username=joel&password=J03l`|
|**2**|`username=harriet&password=J03l`|
|**3**|`username=alex&password=J03l`|
|**4**|`username=joel&password=Emma1815`|
|**5**|`username=harriet&password=Emma1815`|
|**6**|`username=alex&password=Emma1815`|
|**7**|`username=joel&password=Sk1ll`|
|**8**|`username=harriet&password=Sk1ll`|
|**9**|`username=alex&password=Sk1ll`|

🔹 **Important:**

- **Total requests =** _(Number of values in Payload Set 1) × (Number of values in Payload Set 2)_
- With **large wordlists**, the **number of requests can grow exponentially**, causing long execution times.

---

## **📌 8.4 When to Use Cluster Bomb Attack**

|**Scenario**|**Example Payloads**|**Use Case**|
|---|---|---|
|**Credential brute-forcing**|`usernames.txt` + `passwords.txt`|When the username-password pairs are unknown.|
|**Multi-field form testing**|`emails.txt` + `passwords.txt`|Checking multiple parameters in login forms.|
|**API fuzzing**|`methodList.txt` + `paramList.txt`|Testing different API parameters and methods.|

---

## **📌 8.5 Steps to Perform a Cluster Bomb Attack in Burp Suite**

1. **Capture a request** in **Burp Proxy** (e.g., login request).
2. **Send the request to Intruder** (`Ctrl + I` or Right-click → "Send to Intruder").
3. **Go to the "Positions" tab** and select **multiple parameters** for fuzzing.
4. **Choose "Cluster Bomb" as the attack type**.
5. **Go to the "Payloads" tab**:
    - Select **Payload Set 1** and load the **first wordlist** (e.g., usernames).
    - Select **Payload Set 2** and load the **second wordlist** (e.g., passwords).
6. **Start the attack** and analyze responses.

---

## **📌 8.6 Summary**

✅ **Cluster Bomb tests every combination of multiple payload sets**.  
✅ Best for **credential brute-forcing, multi-field testing, and API fuzzing**.  
✅ **Scales exponentially**—be cautious with large wordlists.  
✅ **Total requests = Number of values in Payload Set 1 × Number of values in Payload Set 2**.

🚀 **Next, we will explore further applications and optimizations for Intruder attacks!**

---
# **9. Advanced Credential Stuffing with Burp Macros**

---

## **📌 9.1 Overview**

In this challenge, we will **bypass anti-brute force mechanisms** by automating the retrieval of dynamic **session cookies** and **CSRF tokens (loginToken)** using **Burp Macros**.

✅ **Key challenges:**

1. **Session-based login** (unique session cookie per request).
2. **CSRF protection** (loginToken changes per request).
3. **Login attempts require fresh tokens & cookies for every request**.

---

## **📌 9.2 Catching the Request**

First, capture the **login request** using Burp Proxy:

🔹 **Request captured:**

```http
POST /admin/login/ HTTP/1.1
Host: 10.10.25.35
Content-Type: application/x-www-form-urlencoded
Cookie: session=eyJ0b2tlbklEIjoiMzUyNTQ5ZjgxZDRhOTM5YjVlMTNlMjIzNmI0ZDlkOGEifQ.YSA-mQ.ZaKKsUnNsIb47sjlyux_LN8Qst0
Content-Length: 120

username=§pentester§&password=§Expl01ted§&loginToken=84c6358bbf1bd8000b6b63ab1bd77c5e
```

### **🔹 Key Observations:**

- **Session Cookie (`session`)** changes with each login attempt.
- **CSRF Token (`loginToken`)** must be retrieved dynamically.

---

## **📌 9.3 Configuring Intruder**

### **1️⃣ Capture and Send Request to Intruder**

- **In Burp Proxy**, capture the **POST /admin/login/** request.
- **Right-click** → **Send to Intruder** (`Ctrl + I`).

### **2️⃣ Set Attack Type to "Pitchfork"**

- **Go to "Positions" tab** in Intruder.
- **Clear all predefined positions** (`Clear §` button).
- **Manually select only:**
    - `username=§pentester§`
    - `password=§Expl01ted§`

---

## **📌 9.4 Using Burp Macros**

### **1️⃣ Create a Macro to Capture CSRF Token & Session Cookie**

4. **Go to Burp "Settings"** → **"Sessions"**.
5. Scroll to **"Macros"** section → Click **Add**.
6. Select a **GET request to `/admin/login/`**.
    - If no request exists, **visit the login page** to generate one.
7. Click **OK** and name the macro **Login Token Fetch**.

### **2️⃣ Define Session Handling Rules**

8. **Go to "Session Handling Rules"** → Click **Add Rule**.
9. **Under "Details" tab**, name it **Login Token Replacement**.
10. **Switch to "Scope" tab**:
    - **Deselect everything except "Intruder"**.
    - **Set URL scope to** `http://10.10.25.35/`.

### **3️⃣ Link Macro to the Rule**

11. **Go back to "Details" tab**.
12. Click **"Add" → "Run a Macro"**.
13. Select **Login Token Fetch**.
14. **Limit updates to:**
    - **Parameters:** `loginToken`
    - **Cookies:** `session`
15. Click **OK** to save changes.

---

## **📌 9.5 Launching the Attack**

16. **Switch back to Intruder**.
17. **Load username & password wordlists** in **Payloads tab**.
18. **Start Attack** 🚀.

---

## **📌 9.6 Identifying Valid Credentials**

- **Sort responses by "Length"**.
- **Valid login will have a shorter response (successful redirect).**
- If all responses show **403 Forbidden**, **recheck macro configuration**.

---

## **📌 9.7 Summary**

✅ **Bypasses anti-brute force protections** using **session cookies & CSRF tokens**.  
✅ **Uses Burp Macros** to dynamically fetch values for each request.  
✅ **Utilizes Intruder's "Pitchfork" mode** for simultaneous fuzzing.  
✅ **Final credentials will have a distinct response length**.

🚀 **Now use the cracked credentials to log in!**