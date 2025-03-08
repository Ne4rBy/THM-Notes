# 🛠 **1. Introduction to CyberChef: The Cyber Swiss Army Knife**

**CyberChef** is a **web-based tool** that simplifies **data manipulation, encoding, encryption, and analysis** through an **intuitive drag-and-drop interface**.

---

## 🔍 **What is CyberChef?**

📌 **CyberChef is a flexible tool for processing data using "recipes," which are sequences of operations executed in order.**

✔ Designed for **cybersecurity, forensic analysis, and data transformation**.  
✔ Performs **encoding, encryption, compression, and data extraction**.  
✔ Runs **entirely in the browser** – **no installation required**.  
✔ Uses **modular "operations" that can be chained together** into workflows.

✅ **CyberChef simplifies complex data operations using a user-friendly interface.**

---

## 🚀 **CyberChef Features & Use Cases**

📌 **CyberChef supports a wide range of operations, including:**

|**Feature**|**Description**|**Example Use Case**|
|---|---|---|
|**Encoding & Decoding**|Converts data into formats like **Base64, URL encoding, XOR, etc.**|Decoding **Base64-encoded text** from captured network traffic.|
|**Encryption & Decryption**|Supports **AES, RSA, DES, XOR, etc.**|Decrypting **AES-encrypted data** with a known key.|
|**Hashing**|Generates **MD5, SHA-256, SHA-1 hashes** for data integrity checks.|**Verifying file integrity** using hash comparison.|
|**Compression & Decompression**|Works with **Gzip, ZIP, bzip2, etc.**|Extracting **compressed data** from logs or malware samples.|
|**Text Manipulation**|Supports **Find & Replace, Case Conversion, Reverse Strings, etc.**|**Extracting specific data** from log files.|
|**Binary & Hex Analysis**|Converts between **ASCII, Hex, Binary, and Octal formats**.|**Reversing obfuscated malware code**.|
|**Networking & IP Tools**|Converts IP addresses, extracts domains, and parses DNS records.|Analyzing **URL redirects or suspicious IPs**.|

✅ **CyberChef makes cybersecurity tasks easier by automating data processing operations.**

---

## ⚙ **How CyberChef Works**

📌 **CyberChef uses a "Recipe" system, where operations are added step-by-step to process data.**

### **🔹 Example: Decoding Base64 & Extracting a Hidden Message**

1️⃣ **Input:**

```plaintext
U29tZSBzZWNyZXQgbWVzc2FnZQ==
```

2️⃣ **Recipe:**  
✔ **"From Base64"** operation  
✔ **"Extract Strings"** operation

3️⃣ **Output:**

```plaintext
Some secret message
```

✅ **CyberChef processes data step-by-step, making decoding and analysis straightforward.**

---

## 🌐 **Accessing CyberChef**

📌 **CyberChef runs entirely in the browser and can be accessed via:**

🔹 **Official CyberChef Website:**

```plaintext
https://gchq.github.io/CyberChef/
```

🔹 **Offline Version:**  
Download the **CyberChef HTML file** for **offline use** from the GitHub repository.

✅ **No installation required – simply open CyberChef in a browser and start processing data.**

---

## 🎯 **Summary**

✅ **CyberChef is a powerful web-based tool for encoding, encryption, decryption, hashing, and text analysis.**  
✅ **Uses "recipes" to execute multiple operations in sequence.**  
✅ **Supports Base64, XOR, AES, MD5, SHA-256, and many other operations.**  
✅ **Works entirely in the browser, making it fast and easy to use.**  
✅ **Ideal for cybersecurity professionals, forensic analysts, and developers.**

---
# 🛠 **2. CyberChef Interface: Understanding the Four Key Areas**

CyberChef is designed with an **intuitive layout** consisting of four main areas:

1️⃣ **Operations Area** – A collection of functions to manipulate data.  
2️⃣ **Recipe Area** – A space to arrange and customize operations.  
3️⃣ **Input Area** – Where raw data is entered for processing.  
4️⃣ **Output Area** – Displays the transformed result after applying operations.

---

## 🔹 **1. Operations Area**

📌 **The Operations Area is a library of built-in functions that CyberChef can perform.**  
✔ Operations are **categorized** (e.g., Encoding, Hashing, Encryption, Text Manipulation).  
✔ Users can **search** for specific operations using the **search bar**.  
✔ Hovering over an operation provides a **description and example**.

### **🔍 Common CyberChef Operations**

|**Operation**|**Description**|**Example Input**|**Example Output**|
|---|---|---|---|
|**From Morse Code**|Converts Morse Code to text.|`.... . .-.. .-.. ---`|`HELLO`|
|**URL Encode**|Encodes URLs into a safe format.|`https://example.com`|`https%3A%2F%2Fexample%2Ecom`|
|**To Base64**|Encodes raw data into Base64.|`This is fun!`|`VGhpcyBpcyBmdW4h`|
|**To Hex**|Converts text to hexadecimal format.|`CyberChef`|`43 79 62 65 72 43 68 65 66`|
|**ROT13**|A simple Caesar cipher shift by 13.|`CyberChef`|`PlorePurs`|

✅ **Operations can be combined into a sequence to automate data transformations.**

---

## 🔹 **2. Recipe Area**

📌 **The Recipe Area is where users drag, arrange, and configure operations.**

✔ Users can **build a sequence of operations** (called a "Recipe").  
✔ Operations can be **customized with parameters** (e.g., setting a Base64 encoding format).  
✔ The **"BAKE!" button** runs the recipe and processes the data.

### **🔍 Recipe Area Features**

|**Feature**|**Description**|
|---|---|
|**Save Recipe**|Saves a set of operations for future use.|
|**Load Recipe**|Loads a previously saved operation sequence.|
|**Clear Recipe**|Clears all selected operations.|
|**Auto Bake**|Automatically applies transformations without clicking "BAKE!".|

✅ **The Recipe Area allows users to automate data processing with minimal effort.**

---

## 🔹 **3. Input Area**

📌 **The Input Area is where users enter text, files, or folders for processing.**

✔ Users can **paste, type, or drag-and-drop** data.  
✔ Supports **multiple input tabs** for handling different datasets.  
✔ Can **import files or entire folders** as input sources.

### **🔍 Input Area Features**

|**Feature**|**Description**|
|---|---|
|**Add a new input tab**|Allows multiple datasets to be processed in one session.|
|**Open folder as input**|Loads all files in a folder for bulk processing.|
|**Open file as input**|Uploads a single file for processing.|
|**Clear input and output**|Removes all input and output values.|
|**Reset pane layout**|Restores the CyberChef interface to default settings.|

✅ **The Input Area makes it easy to work with different data formats.**

---

## 🔹 **4. Output Area**

📌 **The Output Area displays the processed results after running the recipe.**

✔ Provides a **real-time preview** of transformations.  
✔ Supports **copying, saving, and replacing** data.  
✔ Can be **expanded to maximize the viewing area**.

### **🔍 Output Area Features**

|**Feature**|**Description**|
|---|---|
|**Save output to file**|Exports the processed data as a `.dat` file.|
|**Copy raw output to clipboard**|Copies the transformed data for use elsewhere.|
|**Replace input with output**|Overwrites the input with the processed output.|
|**Maximize output pane**|Expands the output display for better visibility.|

✅ **The Output Area ensures efficient handling of processed data.**

---

## **🎯 Summary**

✅ **CyberChef consists of four main areas:** 1️⃣ **Operations Area** – A categorized list of all available functions.  
2️⃣ **Recipe Area** – Allows users to build and save automation workflows.  
3️⃣ **Input Area** – Accepts text, files, and folders for processing.  
4️⃣ **Output Area** – Displays transformed results and supports exporting.

✅ **Users can combine operations into "Recipes" to streamline data transformations.**  
✅ **The Auto Bake feature allows real-time processing without manual execution.**  
✅ **CyberChef is a powerful tool for encoding, encryption, decryption, and data manipulation.**

---
# 🛠 **3. CyberChef Workflow: Thought Process for Effective Use**

Before diving into CyberChef’s tools, it is crucial to **follow a structured thought process** when using it for data analysis and transformation.

---

## 🔍 **CyberChef Workflow: The Four-Step Process**

CyberChef's workflow consists of **four essential steps** to **process and analyze data efficiently**:

1️⃣ **Define the Objective** – What are you trying to accomplish?  
2️⃣ **Provide Input Data** – Enter the raw data for processing.  
3️⃣ **Select and Apply Operations** – Choose the right operations to transform the data.  
4️⃣ **Analyze the Output** – Check if the result meets your objective.

---

## **1️⃣ Define the Objective**

📌 **Start with a clear and specific goal.**  
✔ Helps guide the **data transformation process**.  
✔ Answers **"What do I want to achieve?"**

### **🔹 Example Scenario:**

🎯 **"I found a gibberish string in a security investigation. I want to determine if it contains a hidden message."**

✅ **A well-defined objective helps in choosing the right operations later.**

---

## **2️⃣ Provide Input Data**

📌 **Enter the raw data into CyberChef’s Input Area.**  
✔ Paste, type, or upload **text, files, or binary data**.  
✔ CyberChef supports **multiple input tabs** for working with different datasets.

### **🔹 Example Input:**

```plaintext
VGhpcyBpcyBhIHNlY3JldCBtZXNzYWdlIQ==
```

📌 **This looks encoded, but in what format?**

✅ **The input data provides the foundation for further processing.**

---

## **3️⃣ Select and Apply Operations**

📌 **Choose the right CyberChef operations to analyze or transform the input.**  
✔ Start by **categorizing the data** (e.g., Encoding, Encryption, Hashing).  
✔ Use the **search function** in the Operations Area to find relevant operations.  
✔ **Experiment with different transformations** until you get meaningful results.

### **🔹 Example Thought Process for Operations Selection:**

- **Step 1:** The text looks encoded → **Try decoding techniques**
- **Step 2:** Base64 encoding is common → **Use "From Base64" operation**
- **Step 3:** Check output for readable text

✅ **Choosing the right operations is crucial for accurate data transformation.**

---

## **4️⃣ Analyze the Output**

📌 **Evaluate if the processed output meets your objective.**  
✔ Check if the output **makes sense or needs further transformations**.  
✔ If unsuccessful, **repeat the steps with different operations**.  
✔ Use the **"Auto Bake" feature** for real-time adjustments.

### **🔹 Example Output After Applying "From Base64":**

```plaintext
This is a secret message!
```

📌 **Success! We have extracted the hidden message.**

✅ **If the output is not as expected, refine the process by trying alternative operations.**

---

## 📊 **CyberChef Workflow Summary**

|**Step**|**Description**|**Example**|
|---|---|---|
|**1️⃣ Define the Objective**|Identify the goal of data processing.|"I need to decode a suspicious string."|
|**2️⃣ Provide Input Data**|Paste, type, or upload the data.|`VGhpcyBpcyBhIHNlY3JldCBtZXNzYWdlIQ==`|
|**3️⃣ Select Operations**|Choose the right CyberChef functions.|`"From Base64"`|
|**4️⃣ Analyze Output**|Verify if the result meets the objective.|`"This is a secret message!"`|

✅ **Following this structured thought process ensures efficient use of CyberChef for cybersecurity, forensic analysis, and data manipulation.**

---
# 🛠 **4. Common CyberChef Operations and Categories**

Understanding CyberChef's **operation categories** helps users efficiently select the right tools for **data extraction, encoding, decoding, and analysis**.

---

## 🔍 **1. Extractors: Extracting Specific Data from Input**

📌 **Extractors are operations designed to find and extract structured data from input.**  
✔ Useful in **security investigations** to extract **IP addresses, emails, and URLs**.

|**Operation**|**Description**|**Example Input**|**Example Output**|
|---|---|---|---|
|**Extract IP Addresses**|Finds IPv4/IPv6 addresses from text.|`User logged in from 192.168.1.100`|`192.168.1.100`|
|**Extract URLs**|Extracts URLs from text.|`Visit https://tryhackme.com`|`https://tryhackme.com`|
|**Extract Email Addresses**|Finds email addresses in text.|`Contact: user@example.com`|`user@example.com`|

✅ **Extractors simplify data gathering from logs, emails, and network traffic.**

---

## 🕒 **2. Date and Time: Handling Timestamps**

📌 **Date/Time operations help convert and manipulate timestamps.**  
✔ Useful for **log analysis, forensic investigations, and timeline reconstruction**.

|**Operation**|**Description**|**Example Input**|**Example Output**|
|---|---|---|---|
|**From UNIX Timestamp**|Converts UNIX timestamps to human-readable dates.|`1725654622`|`Fri Sep 6 20:30:22 +04 2024`|
|**To UNIX Timestamp**|Converts date-time to a UNIX timestamp.|`Fri Sep 6 20:30:22 +04 2024`|`1725654622`|

✅ **These operations are useful for translating timestamps in forensic logs.**

---

## 📜 **3. Data Format: Encoding and Decoding**

📌 **Converts data between different formats (Base64, Base85, Base58, Base62, and URL encoding).**  
✔ Essential for **CTF challenges, malware analysis, and reversing encoded messages**.

|**Operation**|**Description**|**Example Input**|**Example Output**|
|---|---|---|---|
|**From Base64**|Decodes Base64-encoded text.|`V2VsY29tZSB0byB0cnloYWNrbWUh`|`Welcome to TryHackMe!`|
|**URL Decode**|Decodes percent-encoded URLs.|`https%3A%2F%2Fgchq.github.io%2FCyberChef%2F`|`https://gchq.github.io/CyberChef/`|
|**From Base85**|Decodes Base85 text.|`BOu!rD]j7BEbo7`|`hello world`|
|**From Base58**|Decodes Base58 text.|`AXLU7qR`|`Thm58`|
|**To Base62**|Encodes data in Base62 format.|`Thm62`|`6NiRkOY`|

✅ **Base encodings are commonly used in URL encoding, cryptography, and data transmission.**

---

## 🔢 **4. Base64 Encoding: Manual Breakdown**

📌 **Base64 encodes binary data using a set of 64 ASCII characters.**  
✔ Used for **data transmission, cryptography, and encoding binary data in text format**.

### **🔹 Example: Encoding "THM" in Base64 (Manual Steps)**

1️⃣ **Convert each letter to binary:**

- `T` → `01010100`
- `H` → `01001000`
- `M` → `01001101`
- **Concatenate:** `010101000100100001001101`

2️⃣ **Break into 6-bit segments & convert to decimal:**

|**Binary**|**Decimal (Base 10)**|**Base64 Character**|
|---|---|---|
|`010101`|21|`V`|
|`000100`|4|`E`|
|`100001`|33|`h`|
|`001101`|13|`N`|

✅ **Final Base64 encoding of "THM" is:**

```plaintext
VEhN
```

🚀 **CyberChef automates this process using the "To Base64" operation.**

---

## 🌐 **5. URL Encoding & Decoding**

📌 **URL encoding replaces special characters with percent-encoded equivalents.**  
✔ Used to **make URLs safe for transmission**.

|**Character**|**Encoded Form**|
|---|---|
|`:`|`%3A`|
|`/`|`%2F`|
|`.`|`%2E`|
|`=`|`%3D`|
|`#`|`%23`|

✅ **Use "URL Decode" in CyberChef to revert encoded URLs back to readable format.**

---

## 🎯 **Summary**

✅ **CyberChef’s operation categories simplify data analysis and transformation:**  
1️⃣ **Extractors** – Extract IPs, emails, and URLs.  
2️⃣ **Date and Time** – Convert UNIX timestamps and format dates.  
3️⃣ **Data Format** – Encode/decode Base64, Base85, Base58, Base62, and URLs.  
4️⃣ **Base64 Encoding** – Converts binary data into readable text format.  
5️⃣ **URL Encoding/Decoding** – Converts special characters into safe URL formats.

🚀 **Next Step:** Use CyberChef to encode/decode data and extract meaningful information!