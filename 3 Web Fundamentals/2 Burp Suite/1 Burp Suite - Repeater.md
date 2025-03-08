# **1. Burp Suite Repeater Overview**

---

## **📌 1.1 What is Burp Suite Repeater?**

Burp Suite **Repeater** is a **manual testing tool** used to **modify and resend intercepted HTTP requests** to a target. It allows penetration testers to **experiment with different inputs** and analyze the corresponding **server responses**.

✅ **Key Features:**

- Modify and **resend HTTP requests**.
- Automate repeated testing of a specific endpoint.
- Observe and analyze **server responses**.
- Supports **both intercepted and manually created requests**.

---

## **📌 1.2 Why Use Repeater?**

Burp Suite Repeater is useful for:

- **Testing authentication mechanisms**.
- **Manipulating form data and query parameters**.
- **Bypassing security measures (e.g., filters, rate limits, or validation checks)**.
- **Exploiting web vulnerabilities like SQLi, XSS, or IDOR**.

---

## **📌 1.3 Burp Suite Repeater Interface**

### **🖥️ Six Main Sections:**

1️⃣ **Request List**

- Displays a list of all **requests sent to Repeater**.
- Allows switching between **multiple ongoing requests**.

2️⃣ **Request Controls**

- Buttons to **send, cancel, or navigate request history**.

3️⃣ **Request and Response View**

- **Left Panel:** Edit and modify **HTTP request details**.
- **Right Panel:** View and analyze **server responses**.

4️⃣ **Layout Options**

- Customize the **layout of the Request and Response panels**.
- Options: **Side-by-side (default), vertical, or tab view**.

5️⃣ **Inspector Panel**

- Helps **analyze and modify request parameters** (headers, cookies, body).
- Allows easier **injection of payloads**.

6️⃣ **Target Field**

- Displays the **destination IP or domain** of the request.
- Auto-filled when requests are forwarded from **Burp Proxy**.

---

## **📌 1.4 Summary**

✅ **Burp Suite Repeater allows manual modification and resending of HTTP requests.**  
✅ **It is useful for security testing, parameter manipulation, and vulnerability exploitation.**  
✅ **The interface includes request lists, controls, views, inspector tools, and target settings.**

🚀 **Next, we will explore how to send and modify requests using Burp Suite Repeater.**

---
# **2. Capturing and Sending Requests to Burp Suite Repeater**

---

## **📌 2.1 Capturing Requests with Burp Proxy**

Before sending a request to **Repeater**, we first need to **intercept it** using Burp Suite’s **Proxy module**. Here’s how:

### **🔹 Steps to Capture a Request:**

1️⃣ **Enable Intercept Mode:**

- Open **Burp Suite** → **Proxy** tab → **Intercept** tab.
- Ensure **"Intercept is on"** is enabled.

2️⃣ **Trigger a Request:**

- In your web browser (configured with Burp), perform an action (e.g., submit a form, log in, or navigate to a page).

3️⃣ **Intercepted Request Appears in Burp Proxy:**

- The request details (headers, body, etc.) will be displayed in the **Proxy** tab.

---

## **📌 2.2 Sending Requests to Burp Suite Repeater**

Once we have **captured a request**, we can send it to **Repeater** for further analysis.

### **🔹 Methods to Send Requests to Repeater:**

✅ **Right-Click Method:**

- Right-click on the captured request → **Select "Send to Repeater"**.

✅ **Keyboard Shortcut:**

- Press **Ctrl + R** (Windows/Linux) or **Cmd + R** (Mac).

---

## **📌 2.3 Working with Requests in Burp Repeater**

Once the request is in **Repeater**, we can start **modifying and resending** it.

### **🔹 Steps to Modify and Resend a Request:**

1️⃣ **Go to the Repeater Tab:**

- The request is now available in **Repeater’s Request View**.

2️⃣ **Analyze the Request:**

- Observe the **Target** (destination IP/domain).
- Check the **HTTP method** (GET, POST, etc.).
- Review the **headers and parameters**.

3️⃣ **Send the Request:**

- Click the **Send button** to execute the request.
- The **Response View** will populate with the server's response.

4️⃣ **Modify the Request:**

- Edit any **header, parameter, or body value** directly in the Request View.
- Click **Send** again to analyze the new response.

5️⃣ **Track Changes with History Buttons:**

- Use the **history buttons** (next to Send) to **navigate back and forth** between previous request versions.

---

## **📌 2.4 Example Modification**

### **🔹 Scenario: Modifying the Connection Header**

1️⃣ **Original Request:**

```
GET / HTTP/1.1
Host: example.com
Connection: close
```

2️⃣ **Modify the "Connection" Header to:**

```
Connection: keep-alive
```

3️⃣ **Send the request again.**  
4️⃣ **Observe the new response:**

- The **Connection** header in the response should now read `"keep-alive"` instead of `"close"`.

---

## **📌 2.5 Summary**

✅ **Use Burp Proxy to capture live requests.**  
✅ **Send requests to Burp Repeater using right-click or Ctrl + R.**  
✅ **Modify request headers, parameters, and bodies in the Request View.**  
✅ **Send the request and observe changes in the Response View.**  
✅ **Use history buttons to track modifications.**

🚀 **Next, we will explore different types of attacks and testing techniques using Burp Suite Repeater.**

---
# **3. Burp Suite Repeater Response Views**

---

## **📌 3.1 Understanding Response Display Options**

When analyzing responses in **Burp Suite Repeater**, we can choose different **view formats** to better interpret server responses.

At the **top of the Response View**, we have four **view buttons** that allow us to **switch between display modes**:

### **🔹 Available Display Options:**

1️⃣ **Pretty** (Default View)

- Formats and highlights the response to enhance **readability**.
- Useful for **analyzing HTML, JSON, and XML** responses.
- Example:
    
    ```json
    {
      "status": "success",
      "message": "Welcome, user!"
    }
    ```
    

2️⃣ **Raw**

- Displays the **unmodified** HTTP response **exactly as received**.
- Useful for checking **original headers, cookies, and response metadata**.
- Example:
    
    ```
    HTTP/1.1 200 OK
    Content-Type: application/json
    Content-Length: 47
    {"status":"success","message":"Welcome, user!"}
    ```
    

3️⃣ **Hex**

- Shows the **binary representation** of the response.
- Useful for analyzing **file transfers, encoded data, and non-text responses**.
- Example (Hex format of an HTTP response):
    
    ```
    0000   48 54 54 50 2f 31 2e 31 20 32 30 30 20 4f 4b 0d   HTTP/1.1 200 OK.
    0010   0a 43 6f 6e 74 65 6e 74 2d 54 79 70 65 3a 20 61   .Content-Type: a
    ```
    

4️⃣ **Render**

- **Renders** the response as a **fully visualized webpage**.
- Useful for analyzing **client-side attacks, HTML rendering issues, and XSS payload execution**.

---

## **📌 3.2 Displaying Non-Printable Characters**

Next to the **view buttons**, there is an option to **show non-printable characters** (`\n` button).

### **🔹 Why is this Useful?**

- **Displays special characters** (e.g., `\r\n` for **line breaks** in HTTP headers).
- Helps in **analyzing hidden whitespace issues** in headers.
- Useful in detecting **extra spaces, unexpected characters, or malformed responses**.

---

## **📌 3.3 When to Use Each View**

|**View Mode**|**Best Use Case**|
|---|---|
|**Pretty**|Default for most **readable** responses (JSON, XML, HTML).|
|**Raw**|Reviewing **exact** responses, including headers and status codes.|
|**Hex**|Analyzing **binary** responses, such as file transfers.|
|**Render**|Viewing how the response **appears in a browser** (useful for testing **XSS**).|

---

## **📌 3.4 Summary**

✅ **Use "Pretty"** for **formatted JSON/XML/HTML** responses.  
✅ **Use "Raw"** for **exact HTTP responses** (including headers).  
✅ **Use "Hex"** for **binary data analysis**.  
✅ **Use "Render"** for **visualizing** how the page looks in a browser.  
✅ **Enable non-printable characters (`\n`)** to inspect **hidden response details**.

🚀 **Next, we will explore using Burp Suite Repeater for manual testing and request modifications.**

---
# **4. Burp Suite Repeater Inspector**

---

## **📌 4.1 What is the Inspector in Burp Suite?**

The **Inspector** is an **interactive tool** within **Burp Suite Repeater** (and **Proxy**) that provides a **structured view** of the components inside **HTTP requests and responses**.

It allows us to: ✅ **Analyze** the structure of a request and response.  
✅ **Modify** key parameters **without editing raw text**.  
✅ **Experiment** with changes and observe how they affect the request.

### **🔹 Where is the Inspector Located?**

📌 The **Inspector** is found **on the right side** of the **Repeater window**.

---

## **📌 4.2 Components of the Inspector**

The Inspector **breaks down** an HTTP request and response into structured sections.

### **🔹 Request Components (Editable)**

These sections **can be modified** before resending the request.

1️⃣ **Request Attributes**

- Modify the **method (GET, POST, etc.)**, URL path, and protocol (HTTP/1.1 or HTTP/2).
- Example: Change
    
    ```
    GET /index.php HTTP/1.1  
    ```
    
    to
    
    ```
    POST /index.php HTTP/2  
    ```
    

2️⃣ **Query Parameters**

- Displays parameters **sent in the URL** (for **GET** requests).
- Example: In the request
    
    ```
    https://admin.tryhackme.com/?redirect=false
    ```
    
    The parameter is:
    
    ```
    redirect = false
    ```
    
- We can **modify or remove** query parameters to **test behavior changes**.

3️⃣ **Body Parameters**

- Displays parameters **sent in a POST request body**.
- Example: For a **login request**:
    
```http
    POST /login HTTP/1.1
    Content-Type: application/x-www-form-urlencoded
    
    username=admin&password=123456
```
    
- We can **edit the username/password** directly in the Inspector.

4️⃣ **Cookies**

- Shows **cookies** sent with the request.
- We can **modify or remove cookies** to test **authentication bypass** or **session fixation attacks**.

5️⃣ **Request Headers**

- Displays **headers** sent in the request.
- Example headers:
    
    ```
    User-Agent: Mozilla/5.0
    Referer: https://example.com
    X-Forwarded-For: 127.0.0.1
    ```
    
- We can **add, remove, or modify** headers to test **server responses**.

---

### **🔹 Response Components (Read-Only)**

The **response** sections are visible **only after sending a request** and **cannot be modified**.

1️⃣ **Response Headers**

- Displays **headers received** from the server.
- Example:
    
    ```
    HTTP/1.1 200 OK
    Content-Type: application/json
    Set-Cookie: session=abcd1234
    ```
    
- Useful for analyzing **session handling, content types, and security headers**.

2️⃣ **Response Body**

- Shows **the actual content of the response** (e.g., HTML, JSON, or XML).
- Can be **viewed in different formats** (Pretty, Raw, Hex, Render).

---

## **📌 4.3 Benefits of Using the Inspector**

✅ **Easier parameter editing** without manually modifying raw text.  
✅ **Quick header manipulation** to test different request behaviors.  
✅ **Visual representation** of request components, improving clarity.  
✅ **Efficient payload injection** for security testing (e.g., XSS, SQLi, authentication bypass).

---

## **📌 4.4 Summary**

📌 **Use the Inspector** to modify **requests**, analyze **responses**, and perform **security testing** efficiently.  
📌 **Editable components** include **query parameters, body parameters, cookies, and headers**.  
📌 **Response headers and body** are **read-only** but useful for analysis.  
📌 Helps in **experimenting with request modifications** without manually editing raw data.

🚀 **Next, we will explore using Repeater for practical security testing scenarios.**

---
# **5. Using Burp Suite Repeater for Modifying Requests**

---

## **📌 5.1 When to Use Repeater?**

Burp Suite **Repeater** is useful when we need to **send similar requests repeatedly** while making **small modifications**. This is beneficial for: ✅ **Testing for vulnerabilities** like **SQL Injection (SQLi)** and **Cross-Site Scripting (XSS)**.  
✅ **Bypassing Web Application Firewalls (WAFs)** by tweaking request headers, parameters, or cookies.  
✅ **Manually modifying form submissions** to test how the web application handles unexpected inputs.

---

## **📌 5.2 Capturing and Sending a Request to Repeater**

Let's perform a basic **header modification** test using Repeater.

### **🔹 Step 1: Capture a Request Using Proxy**

1️⃣ Open **Burp Suite** and ensure **Intercept** is **on** in the **Proxy** tab.  
2️⃣ In your browser, **navigate to**:

```
http://10.10.195.67/
```

3️⃣ Burp will **capture the request**.  
4️⃣ **Right-click** on the request and select **Send to Repeater** (or use **Ctrl + R**).  
5️⃣ Switch to the **Repeater tab**, where the request is now visible.

---

### **🔹 Step 2: Send the Request and View the Response**

1️⃣ Click **Send** to forward the original request.  
2️⃣ Observe the **Response** in **Pretty, Raw, Hex, or Render view**.

- Pretty: **Formatted response (HTML, JSON, etc.).**
- Raw: **Exact response text from the server.**
- Hex: **Byte-level representation.**
- Render: **Graphical representation of the response.** 3️⃣ Switch between views to explore how the response appears.

---

### **🔹 Step 3: Modify the Request Headers**

Now, let’s **add a new header** and test if it triggers a different response.

1️⃣ In the **Request view**, navigate to the **Headers section**.  
2️⃣ Add the following header manually or using **Inspector**:

```
FlagAuthorised: True
```

The modified request should look like:

```http
GET / HTTP/1.1
Host: 10.10.195.67
User-Agent: Mozilla/5.0 (X11; Ubuntu; Linux x86_64; rv:80.0) Gecko/20100101 Firefox/80.0
Accept: text/html,application/xhtml+xml,application/xml;q=0.9,image/webp,*/*;q=0.8
Accept-Language: en-US,en;q=0.5
Accept-Encoding: gzip, deflate
Connection: close
Upgrade-Insecure-Requests: 1
FlagAuthorised: True
```

3️⃣ Click **Send** again and observe the **Response view**.

---

## **📌 5.3 What Are We Testing?**

Adding headers is often useful for: ✅ **Bypassing security restrictions** (e.g., accessing admin pages).  
✅ **Triggering hidden features** (e.g., unlocking debug or developer modes).  
✅ **Manipulating API requests** (e.g., changing authentication tokens).

---

## **📌 5.4 Key Takeaways**

📌 **Repeater allows rapid testing** of modified requests without needing to refresh the browser.  
📌 **Adding custom headers** can reveal hidden application logic or bypass security measures.  
📌 **Switching between different response views** can help in analyzing web responses effectively.

🚀 **Next, we will explore using Repeater for SQL Injection and WAF bypass testing.**

---
