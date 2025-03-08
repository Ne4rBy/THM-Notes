# 🏛 **1. Web Application Reconnaissance & Site Review**

As a **penetration tester**, your objective is to **identify potentially vulnerable features** in a **website or web application** and attempt to **exploit them** to assess security risks.

## **📌 1.1 Identifying Interactive Features**

✔ **Dynamic elements** → Features that **accept user input or interaction**.  
✔ **Discovery Methods** →  
1️⃣ **Manual Exploration** → Browse the site and document observed features.  
2️⃣ **JavaScript & HTML Analysis** → Check for **hidden endpoints, API calls, and form submissions**.  
3️⃣ **Automated Scanning** → Use tools like **Burp Suite, OWASP ZAP, and Dirb**.

🚨 **Key Takeaway:** Identifying **interactive components** is **crucial for uncovering vulnerabilities**.

---

## **🔎 1.2 Example Web Application Review (Acme IT Support)**

Before diving into **vulnerability testing**, a **structured site review** helps map out **potential attack surfaces**.

|**Feature**|**URL**|**Summary**|
|---|---|---|
|**Home Page**|`/`|General information about Acme IT Support.|
|**Latest News**|`/news`|Lists recent articles with ID-based URLs (`/news/article?id=1`).|
|**News Article**|`/news/article?id=1`|Displays news content; some articles require premium access.|
|**Contact Page**|`/contact`|Contains a **contact form** with name, email, and message fields.|
|**Customers Portal**|`/customers`|Redirects to the login page.|
|**Customer Login**|`/customers/login`|**Login form** with username & password fields.|
|**Customer Signup**|`/customers/signup`|**User registration** form with email, password, and confirmation fields.|
|**Password Reset**|`/customers/reset`|Allows users to **reset passwords via email**.|
|**Customer Dashboard**|`/customers`|Displays **user tickets** with a **"Create Ticket"** button.|
|**Create Ticket**|`/customers/ticket/new`|**Support form** with file upload functionality.|
|**Account Settings**|`/customers/account`|Allows **editing username, email, and password**.|
|**Customer Logout**|`/customers/logout`|Logs users out of their accounts.|

🚨 **Key Takeaway:**  
📌 **Login forms, file uploads, and user input fields** are **high-priority security testing targets**.

---

## **🛠 1.3 Next Steps in Web Security Testing**

After mapping the website, the next step is **analyzing and testing vulnerabilities** in **each interactive feature**:

✔ **Authentication Mechanisms** → Test for **authentication bypass, brute-force vulnerabilities, and session management issues**.  
✔ **User Registration & Password Reset** → Assess **password policies, email enumeration, and account takeover risks**.  
✔ **File Uploads** → Test for **remote code execution, MIME type bypass, and directory traversal**.  
✔ **URL Parameters (`id=1`)** → Evaluate **SQL Injection, IDOR (Insecure Direct Object Reference), and XSS (Cross-Site Scripting)**.

🚀 **Next Steps**: Perform **detailed security testing** on each identified feature!

---
# 🏛 **2. Web Page Source Analysis**

Viewing a website’s **page source** allows penetration testers to **gather useful information** about the web application’s structure, technologies, and potential **security weaknesses**.

---

## **📌 2.1 What is the Page Source?**

✔ **Definition** → The **human-readable code** returned to the browser **when a webpage is loaded**.  
✔ **Languages Used** →

- **HTML** → Defines webpage **content & structure**.
- **CSS** → Controls **visual styling**.
- **JavaScript** → Adds **interactivity & client-side functionality**.

🚨 **Key Takeaway:** Analyzing **page source code** helps **identify sensitive information, hidden pages, and misconfigurations**.

---

## **🔎 2.2 How to View the Page Source?**

✔ **Right-click on the webpage** → Select **"View Page Source"**.  
✔ **Use Browser Shortcuts:**

- `Ctrl + U` (Windows/Linux)
- `Cmd + Option + U` (Mac)  
    ✔ **Use URL Prefix:**
- Enter `view-source:https://example.com/` in the browser.  
    ✔ **Developer Tools:**
- Open the **Developer Console (F12)** and navigate to the **Elements tab**.

🚨 **Key Takeaway:** **Viewing the source code** is a quick method to **uncover hidden data, developer comments, and insecure practices**.

---

## **🕵️ 2.3 Key Information to Look for in the Page Source**

### **1️⃣ Developer Comments (`<!-- -->`)**

- **Description:**
    - Comments **do not appear** on the actual webpage but can contain **developer notes, sensitive information, or debugging details**.
- **Example:**
    
    ```html
    <!-- Temporary homepage while the new one is in development -->
    ```
    
- **Security Risk:**
    - **Might expose non-public URLs** or **internal system details**.
- **Exploit:**
    - Visit the **referenced webpage** to **find hidden content or vulnerabilities**.

---

### **2️⃣ Hidden Links & Sensitive Pages (`<a href="">`)**

- **Description:**
    - Anchor (`<a>`) tags define **links** between different pages.
- **Example:**
    
    ```html
    <a href="/secr-page">Hidden Page</a>
    ```
    
- **Security Risk:**
    - **May expose administrative panels, staff/customer portals, or test environments**.
- **Exploit:**
    - Visit **hidden pages** to check for **access control weaknesses or misconfigurations**.

---

### **3️⃣ Unprotected Directories & File Listings**

- **Description:**
    - External files (CSS, JavaScript, images) are often stored in **public directories**.
- **Example:**
    
    ```html
    <link rel="stylesheet" href="/assets/style.css">
    <script src="/scripts/main.js"></script>
    ```
    
- **Security Risk:**
    - Some web servers **accidentally enable directory listing**, allowing **unauthorized access** to all files in the directory.
- **Exploit:**
    - Visit `/assets/` or `/scripts/` in the browser.
    - If **directory listing is enabled**, **check for sensitive files** (e.g., backups, configuration files, or source code).

🚨 **Key Takeaway:** **Directory listing should be disabled** to **prevent exposure of private files**.

---

### **4️⃣ Identifying Web Frameworks & Versions**

- **Description:**
    - Many websites use **frameworks** (e.g., **WordPress, Laravel, Django**) to simplify development.
- **Example:**
    
    ```html
    <!-- Built with Flask 1.0.2 -->
    ```
    
- **Security Risk:**
    - If the framework is **outdated**, it may have **known vulnerabilities** that attackers can exploit.
- **Exploit:**
    - Visit the **framework’s official site** and check for **security advisories**.
    - Look for **update notices** that **highlight vulnerabilities** in older versions.

🚨 **Key Takeaway:** **Running outdated software exposes websites to publicly known exploits**.

---

## **🛠 2.4 Next Steps in Source Code Analysis**

✔ **Review JavaScript files** → Look for **hidden API endpoints & authentication tokens**.  
✔ **Search for default credentials** → Some applications hardcode **test usernames & passwords** in comments.  
✔ **Scan the source for email addresses** → May expose **developer/admin contacts** for **social engineering attacks**.  
✔ **Check for misconfigured headers** → Identify security **headers missing** in the response.

🚀 **Next Steps**: Use **page source analysis** as the **first step in web penetration testing**, before **dynamic vulnerability assessment**!

---
# 🏛 **3. Using Developer Tools for Web Application Analysis**

Modern web browsers include **Developer Tools**, a **toolkit** that helps developers **debug web applications** and allows penetration testers to **analyze and manipulate webpage elements**.

This section focuses on **three essential features** of Developer Tools:  
1️⃣ **Inspector** → Live view and editing of webpage elements.  
2️⃣ **Debugger** → Step-by-step code execution analysis.  
3️⃣ **Network Monitor** → Captures requests/responses between client and server.

---

## **📌 3.1 How to Open Developer Tools**

✔ **Shortcut Keys:**

- `F12` or `Ctrl + Shift + I` (Windows/Linux)
- `Cmd + Option + I` (Mac)

✔ **Right-Click Method:**

- Right-click any webpage element → Select **"Inspect"**.

✔ **Manual Navigation:**

- In the **browser menu**, go to **More Tools** → **Developer Tools**.

🚨 **Key Takeaway:** Developer Tools provides **real-time access** to webpage **structure, scripts, and network activity**.

---

## **🔍 3.2 Using the Inspector to Modify Webpage Elements**

✔ **Definition** → The **Inspector** allows us to view and modify **HTML & CSS** **in real-time**.  
✔ **Purpose** → Helps identify **hidden content, paywalls, and security flaws**.

### **📖 Example: Bypassing a Paywall Using the Inspector**

On the **Acme IT Support** website:  
1️⃣ Go to the **news section** → Notice the **third article is blocked** with a **"premium customer" paywall**.  
2️⃣ **Right-click the paywall notice** → Select **"Inspect"**.  
3️⃣ In the **Elements tab**, find the **DIV element** with the class `premium-customer-blocker`.  
4️⃣ Locate the **CSS rule**:

```css
display: block;
```

5️⃣ Click on `"block"`, and **change it to `"none"`**:

```css
display: none;
```

6️⃣ The **paywall disappears**, revealing the **hidden content**.

🚨 **Key Takeaway:** The Inspector **only changes content locally**, meaning **a page refresh resets modifications**.

---

## **🛠 3.3 Additional Inspector Techniques for Penetration Testing**

✔ **Edit Forms & Fields** → Modify **input validation** to bypass restrictions.  
✔ **Change Button Actions** → Modify **on-click events** to trigger hidden functions.  
✔ **Reveal Hidden Inputs** → Enable **disabled or invisible** form fields.

🚀 **Next Steps**: Explore **Debugger and Network Monitor** to analyze **JavaScript execution & network traffic**!

---
# 🏛 **4. Using the Debugger for JavaScript Analysis**

The **Debugger panel** in Developer Tools is designed for **debugging JavaScript** and allows **penetration testers** to analyze and manipulate **client-side scripts**.

In **Firefox & Safari**, this panel is called **Debugger**, while in **Google Chrome**, it is called **Sources**.

---

## **📌 4.1 Why Use the Debugger?**

✔ **View & Analyze JavaScript Files** → Identify **hidden functionality & security weaknesses**.  
✔ **Breakpoints** → Pause JavaScript execution to **inspect data & alter behavior**.  
✔ **Deobfuscation** → Use **Pretty Print** to make **minimized JavaScript readable**.

🚨 **Key Takeaway:** JavaScript debugging helps **reveal hidden elements, bypass restrictions, and analyze security flaws**.

---

## **🔍 4.2 Debugging the Acme IT Support Website**

**Scenario:**  
On the **Contact Page**, a **red flash** briefly appears on load. Using the **Debugger**, we will analyze what it is.

### **1️⃣ Locate the JavaScript File**

1️⃣ Open **Developer Tools** (`F12` or `Ctrl + Shift + I`).  
2️⃣ Navigate to the **Debugger/Sources** panel.  
3️⃣ Find the **assets folder** → Click **flash.min.js**.

### **2️⃣ Use Pretty Print for Readability**

✔ JavaScript files are often **minimized & obfuscated**.  
✔ Click the **"{ } Pretty Print"** button to restore formatting.

### **3️⃣ Identify the Code Removing the Red Flash**

✔ Scroll to the bottom of **flash.min.js**.  
✔ Find the line:

```js
flash['remove']();
```

✔ This code **removes** the red popup **immediately after loading**.

### **4️⃣ Use Breakpoints to Stop Execution**

1️⃣ Click **the line number** next to `flash['remove']();`  
2️⃣ It **turns blue**, indicating a **breakpoint** is set.  
3️⃣ **Refresh the page** → The red box **stays visible**, revealing its contents.

🚨 **Key Takeaway:** Breakpoints **pause JavaScript execution**, allowing testers to **inspect hidden elements**.

---

## **🛠 4.3 Additional Debugging Techniques for Pentesters**

✔ **Modify JavaScript Variables** → Change values on-the-fly to **bypass restrictions**.  
✔ **Pause Input Validation** → Stop execution before **form validation** to test **client-side security**.  
✔ **Analyze API Calls** → Identify **hidden endpoints & authentication tokens**.

🚀 **Next Steps**: Use **the Network Monitor** to analyze **requests, responses, and potential data leaks**!

---
# 🏛 **5. Using the Network Monitor for Web Traffic Analysis**

The **Network tab** in Developer Tools tracks **all external requests** made by a webpage. This feature allows **penetration testers** to inspect **HTTP requests, responses, and hidden data transfers**.

---

## **📌 5.1 Why Use the Network Tab?**

✔ **Monitor Requests** → See what **files, APIs, and endpoints** are being accessed.  
✔ **Analyze Form Submissions** → Inspect **user input data sent to the server**.  
✔ **Detect AJAX Calls** → Identify **background requests that don’t reload the page**.

🚨 **Key Takeaway:** The **Network Monitor** reveals **hidden web requests**, **insecure data transmissions**, and **API interactions**.

---

## **🔍 5.2 Analyzing Requests on the Acme IT Support Website**

### **1️⃣ Open the Network Tab**

1️⃣ Open **Developer Tools** (`F12` or `Ctrl + Shift + I`).  
2️⃣ Click the **Network** tab.  
3️⃣ Refresh the page to capture **all requests** made by the website.

✔ If the list gets cluttered, **click the trash can icon** to clear it.

---

### **2️⃣ Capturing a Form Submission Request**

**Scenario:** Submitting a **Contact Form** sends data in the background using **AJAX**.

1️⃣ Fill in the **contact form** with test data.  
2️⃣ Click **"Send Message"**.  
3️⃣ A **new entry appears** in the Network tab → This is the **AJAX request**.  
4️⃣ Click the request to inspect its **details**.

---

### **3️⃣ Viewing Sent Data & Hidden Endpoints**

1️⃣ Look for the **Request URL** → This shows **where the form data is sent**.  
2️⃣ Check the **Request Payload** → This contains **submitted data** (e.g., name, email, message).  
3️⃣ Click **Response** → This **reveals the server’s reply**, which might contain **sensitive information or a flag**.

🚨 **Key Takeaway:** AJAX requests **often expose API endpoints and data leaks**, making them a **critical pentesting target**.

---

## **🛠 5.3 Additional Network Tab Techniques for Pentesters**

✔ **Intercept & Modify Requests** → Change **form values** before sending.  
✔ **Analyze Authentication Tokens** → Find **session tokens & API keys** in request headers.  
✔ **Check for Unencrypted Data** → Identify **sensitive information sent over HTTP instead of HTTPS**.

🚀 **Next Steps**: Use **Burp Suite** or **OWASP ZAP** to **intercept & manipulate requests for deeper analysis**!