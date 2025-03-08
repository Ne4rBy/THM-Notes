# **1. HTTP and HTTPS**

## **What is HTTP? (HyperText Transfer Protocol)**
- **Purpose**: HTTP is the protocol used for communicating with web servers to transmit webpage data, such as HTML, images, videos, etc.
- **History**: Developed by **Tim Berners-Lee** and his team between **1989-1991**.
- **Function**: It defines the rules for how web browsers and servers interact to deliver content over the internet.

---

## **What is HTTPS? (HyperText Transfer Protocol Secure)**
- **Purpose**: HTTPS is the **secure version of HTTP**.
- **Key Features**:
  - **Encryption**: Encrypts data transmitted between the browser and the server, preventing unauthorized parties from viewing the data.
  - **Authentication**: Ensures that you are communicating with the correct web server and not an imposter (e.g., through SSL/TLS certificates).
- **Benefits**:
  - Protects sensitive information (e.g., passwords, credit card details).
  - Provides assurance that the website is legitimate and secure.

---

## **Summary**
- **HTTP**: The standard protocol for transmitting web data, but it is not secure.
- **HTTPS**: The secure version of HTTP, using encryption and authentication to protect data and verify server identity.

---
# **2. URLs and HTTP Requests**

When you access a website, your browser makes requests to a web server for assets like HTML, images, and other resources. To specify how and where to access these resources, **URLs** are used.

---

## **What is a URL? (Uniform Resource Locator)**

A URL is an instruction on how to access a resource on the internet. Below is a breakdown of its components:

### **What is a URL? (Uniform Resource Locator)**

A URL is an instruction on how to access a resource on the internet. It tells your browser where to find the resource and how to retrieve it. Below is a breakdown of the components of a URL:

#### **Components of a URL**

1. **Scheme**: Specifies the protocol to use for accessing the resource (e.g., `http`, `https`, `ftp`).
    
2. **User**: Optional. Includes a username and password for authentication (e.g., `user:password`).
    
3. **Host**: The domain name or IP address of the server you want to access (e.g., `tryhackme.com`).
    
4. **Port**: The port number to connect to (e.g., `80` for HTTP, `443` for HTTPS). This can be any port between 1 and 65535.
    
5. **Path**: The file or location of the resource on the server (e.g., `/blog`).
    
6. **Query String**: Extra information sent to the server (e.g., `?id=1` to request a specific blog post).
    
7. **Fragment**: A reference to a specific part of the page (e.g., `#section2` to jump to a specific section).
    

#### **Example URL**

```bash
http://user:password@tryhackme.com:80/blog?id=1#section2
```

---
### **Making an HTTP Request**

When you access a website, your browser sends an HTTP request to the server. A basic request can be as simple as:

```http
GET / HTTP/1.1
```

However, for a richer web experience, additional data is sent in **headers**. Headers provide extra information to the server, such as the browser being used or the referring page.

#### **Example HTTP Request**

```http
GET / HTTP/1.1
Host: tryhackme.com
User-Agent: Mozilla/5.0 Firefox/87.0
Referer: https://tryhackme.com/
```

#### **Breakdown of the Request**

1. **Line 1**:
    
    - **Method**: `GET` (requesting data).
        
    - **Path**: `/` (homepage).
        
    - **Protocol**: `HTTP/1.1`.
        
2. **Line 2**:
    
    - **Host**: `tryhackme.com` (the server to access).
        
3. **Line 3**:
    
    - **User-Agent**: Identifies the browser (`Firefox 87`).
        
4. **Line 4**:
    
    - **Referer**: The page that referred the request (`https://tryhackme.com/`).
        
5. **Line 5**:
    
    - A blank line indicates the end of the request.
        

---

### **HTTP Response**

The server responds to the request with an HTTP response, which includes status codes, headers, and the requested content.

#### **Example HTTP Response**

```http
HTTP/1.1 200 OK
Server: nginx/1.15.8
Date: Fri, 09 Apr 2021 13:34:03 GMT
Content-Type: text/html
Content-Length: 98

<html>
<head>
    <title>TryHackMe</title>
</head>
<body>
    Welcome To TryHackMe.com
</body>
</html>
```

#### **Breakdown of the Response**

1. **Line 1**:
    
    - **Protocol**: `HTTP/1.1`.
        
    - **Status Code**: `200 OK` (request successful).
        
2. **Line 2**:
    
    - **Server**: `nginx/1.15.8` (web server software and version).
        
3. **Line 3**:
    
    - **Date**: The server's current date and time.
        
4. **Line 4**:
    
    - **Content-Type**: `text/html` (type of content being sent).
        
5. **Line 5**:
    
    - **Content-Length**: `98` (size of the response in bytes).
        
6. **Line 6**:
    
    - A blank line indicates the end of the headers.
        
7. **Lines 7-14**:
    
    - The actual content (e.g., HTML of the homepage).
        

---

### **Summary**

- **URLs** specify how and where to access resources on the internet.
    
- **HTTP Requests** are used to request data from a server, with headers providing additional information.
    
- **HTTP Responses** include status codes, headers, and the requested content.

---

# **3. Understanding HTTP Methods**

HTTP methods define the **intended action** of a client when making a request to a web server. They tell the server **what to do** with the provided data (or whether to retrieve data). While there are **many HTTP methods**, the most commonly used are **GET and POST**.

---

## **Common HTTP Methods**

|**Method**|**Purpose**|**Usage Example**|
|---|---|---|
|**GET**|Retrieve data from a server.|Fetching a web page or an API response.|
|**POST**|Submit data to a server to create a resource.|User registration, form submission.|
|**PUT**|Update an existing resource or create a new one if it doesn’t exist.|Updating user profile information.|
|**DELETE**|Remove a resource from the server.|Deleting a user account or a file.|

---

## **Detailed Breakdown of HTTP Methods**

### **1. GET Request**

- Used to **retrieve** data from a server.
- Does **not modify** server data.
- Data is sent **in the URL as query parameters** (e.g., `?id=123`).
- Can be cached and bookmarked.

#### **Example: Fetching a User Profile**

```bash
GET /users/123 HTTP/1.1
Host: example.com
```

- This request retrieves user **123's** information from the server.

---

### **2. POST Request**

- Used to **submit data** to a server, often to create a new resource.
- Data is sent **in the request body** instead of the URL.
- Cannot be cached or bookmarked.
- Often used in **login forms, registrations, and file uploads**.

#### **Example: Submitting a Form**

```bash
POST /users HTTP/1.1
Host: example.com
Content-Type: application/json

{
    "name": "Alice",
    "email": "alice@example.com"
}
```

- This request **creates a new user** with the provided name and email.

---

### **3. PUT Request**

- Used to **update a resource** (or create one if it doesn’t exist).
- Sends the **entire updated resource** in the request body.
- Unlike POST, PUT is **idempotent** (sending the same request multiple times results in the same outcome).

#### **Example: Updating a User Profile**

```bash
PUT /users/123 HTTP/1.1
Host: example.com
Content-Type: application/json

{
    "name": "Alice Johnson",
    "email": "alice.johnson@example.com"
}
```

- This request **updates user 123’s** name and email.

---

### **4. DELETE Request**

- Used to **remove** a resource from the server.
- Irreversible (permanently deletes data unless a recovery mechanism exists).

#### **Example: Deleting a User**

```bash
DELETE /users/123 HTTP/1.1
Host: example.com
```

- This request **removes user 123** from the server.

---

## **Other HTTP Methods** (Less Common but Important)

|**Method**|**Purpose**|
|---|---|
|**HEAD**|Similar to GET but only retrieves headers, not the body. Useful for checking if a resource exists.|
|**PATCH**|Partially updates an existing resource (modifies only specific fields).|
|**OPTIONS**|Checks which HTTP methods are allowed on a resource (useful for API security).|

---

## **Security Considerations for HTTP Methods**

- **GET requests** should not send sensitive data in the URL (e.g., `?password=1234`).
- **POST/PUT requests** should be validated to prevent **SQL injection and XSS attacks**.
- **DELETE requests** should require authentication to **prevent unauthorized deletions**.
- **CORS (Cross-Origin Resource Sharing)** restrictions should be in place for security.

---
# **4. Understanding HTTP Status Codes**

When a web server responds to a client request, it **always includes a status code** in the first line of the response. This **numeric code** informs the client about the outcome of the request and how to proceed.

These status codes are **divided into five categories**, each representing a different type of response:

---

## **Categories of HTTP Status Codes**

|**Range**|**Category**|**Description**|
|---|---|---|
|**100-199**|_Informational Responses_|The request is received, and the client should continue sending data. These are rarely used today.|
|**200-299**|_Success_|The request was successfully processed.|
|**300-399**|_Redirection_|The client is redirected to another resource (a new URL).|
|**400-499**|_Client Errors_|The request is incorrect due to issues like authentication failures or missing parameters.|
|**500-599**|_Server Errors_|The server encountered an error while processing the request.|

---

## **Common HTTP Status Codes**

Below are the **most frequently encountered HTTP status codes** and their meanings:

### **✅ Success Codes (200-299)**

|**Code**|**Meaning**|**Description**|
|---|---|---|
|**200 OK**|Request successful|The request was completed successfully. Common for retrieving web pages or API responses.|
|**201 Created**|Resource created|A new resource was successfully created (e.g., a new user, post, or database entry).|

---

### **🔀 Redirection Codes (300-399)**

|**Code**|**Meaning**|**Description**|
|---|---|---|
|**301 Moved Permanently**|URL changed permanently|The requested resource has been permanently moved to a new URL. Used for **SEO-friendly** URL changes.|
|**302 Found (Temporary Redirect)**|Temporary URL change|Similar to 301, but the move is **temporary**, meaning the original URL might be restored later.|

---

### **⚠️ Client Error Codes (400-499)**

|**Code**|**Meaning**|**Description**|
|---|---|---|
|**400 Bad Request**|Invalid request|The request was malformed (e.g., missing required parameters, invalid data).|
|**401 Unauthorized**|Authentication required|The client must **log in** or provide **valid credentials** to access the resource.|
|**403 Forbidden**|Access denied|The client **does not have permission** to view the resource, even if authenticated.|
|**404 Not Found**|Resource missing|The requested resource **does not exist** on the server.|
|**405 Method Not Allowed**|Invalid HTTP method|The requested **method (GET, POST, etc.)** is not allowed for the resource.|

---

### **💥 Server Error Codes (500-599)**

|**Code**|**Meaning**|**Description**|
|---|---|---|
|**500 Internal Server Error**|General server failure|The server encountered an **unexpected error** and could not complete the request.|
|**503 Service Unavailable**|Server overload|The server is **temporarily down** due to **high traffic or maintenance**.|

## **Final Thoughts**

HTTP status codes are **essential** for understanding web communication. Whether you're **troubleshooting web applications, debugging APIs, or improving security**, knowing these codes will help you:

- **Identify issues quickly** (e.g., `404 Not Found`, `500 Internal Server Error`).
- **Ensure proper redirections** (`301 Moved Permanently`, `302 Found`).
- **Handle errors effectively** (`401 Unauthorized`, `403 Forbidden`).

---
# **5. Understanding HTTP Headers**

HTTP headers provide **additional information** about requests and responses in web communication. They help define **how data should be processed, stored, or displayed**.

While HTTP requests **can technically work without headers**, they are **essential** for proper website functionality and efficiency.

---

## **What Are HTTP Headers?**

HTTP headers are pieces of metadata that are **sent alongside HTTP requests and responses**. They provide information about the request, client, server, and the data being transferred.

Headers are formatted as **key-value pairs**, for example:

```http
User-Agent: Mozilla/5.0
```

There are **two main types** of headers:

- **Request Headers:** Sent by the client (browser, script, or API).
- **Response Headers:** Sent by the server to the client.

---

## **Common HTTP Request Headers (Sent by the Client)**

These headers **tell the server** about the client's request and capabilities.

|**Header**|**Description**|**Example Value**|
|---|---|---|
|**Host**|Specifies the domain being requested. Useful when multiple websites are hosted on the same server.|`Host: example.com`|
|**User-Agent**|Identifies the browser or software making the request. Helps servers **optimize content** for specific browsers.|`User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64)`|
|**Content-Length**|Indicates the **size (in bytes)** of the request body. Commonly used in `POST` and `PUT` requests.|`Content-Length: 124`|
|**Accept-Encoding**|Lists supported compression formats to **reduce data size** for faster transmission.|`Accept-Encoding: gzip, deflate, br`|
|**Cookie**|Sends stored user data (such as session tokens or preferences) back to the server.|`Cookie: session_id=abc123`|

---

## **Common HTTP Response Headers (Sent by the Server)**

These headers **provide details** about the server’s response to the client.

|**Header**|**Description**|**Example Value**|
|---|---|---|
|**Set-Cookie**|Stores a cookie on the client’s browser for **session management** or tracking.|`Set-Cookie: session_id=xyz456; HttpOnly`|
|**Cache-Control**|Defines **how long** the response can be cached before a new request is needed.|`Cache-Control: max-age=3600` (cache for 1 hour)|
|**Content-Type**|Specifies the **format of the returned data** (HTML, JSON, CSS, etc.).|`Content-Type: text/html; charset=UTF-8`|
|**Content-Encoding**|Indicates the **compression method** used to reduce response size.|`Content-Encoding: gzip`|

---

## **Practical Example of HTTP Headers in Action**

### **Request Example (Client → Server)**

```http
GET /index.html HTTP/1.1
Host: example.com
User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64)
Accept-Encoding: gzip, deflate, br
Cookie: session_id=abc123
```

**Response Example (Server → Client)**

```http
HTTP/1.1 200 OK
Content-Type: text/html; charset=UTF-8
Content-Encoding: gzip
Cache-Control: max-age=3600
Set-Cookie: session_id=xyz456; HttpOnly
```

## **5. Why Are HTTP Headers Important?**

- **Security**: Headers like `Set-Cookie: HttpOnly` help prevent attacks like **Cross-Site Scripting (XSS)**.
- **Performance Optimization**: `Cache-Control` and `Accept-Encoding` improve **loading speed** by caching resources and reducing file sizes.
- **Compatibility**: `User-Agent` helps websites **adjust content** for different browsers.

---
# **6. Understanding HTTP Cookies**

## **What Are Cookies?**

You've probably heard of cookies before—they are **small pieces of data** stored on your computer. When a web server **sends a "Set-Cookie" header** in its response, your browser saves that cookie.

For **every subsequent request**, your browser **automatically sends the cookie** back to the web server.

Since **HTTP is stateless** (it does not remember previous requests), cookies help websites:

- **Remember who you are** across different pages.
- **Store user preferences** (such as dark mode settings or language).
- **Track if you've visited a site before** (for analytics or session tracking).

---

## **How Cookies Work (Example)**

### **Step 1: Server Sends a Cookie**

When you log in or visit a website, the server might respond with:

```http
HTTP/1.1 200 OK
Set-Cookie: session_id=abc123; HttpOnly; Secure
```

Your browser **stores this cookie**.

### **Step 2: Browser Sends the Cookie in Future Requests**

On your next visit to the same website, your browser **automatically includes the cookie** in the request:

```http
GET /dashboard HTTP/1.1
Host: example.com
Cookie: session_id=abc123
```

The server **recognizes you** based on your `session_id` and keeps you logged in.

---

## **3. Common Uses of Cookies**

|**Use Case**|**Description**|**Example**|
|---|---|---|
|**Authentication**|Keeps users logged in without requiring credentials on every page load.|`session_id=abc123`|
|**User Preferences**|Saves settings like language, theme, or layout preferences.|`theme=dark_mode`|
|**Tracking & Analytics**|Tracks user behavior for analytics and ads.|`tracking_id=xyz789`|

> **Note:** Cookie values are often **random session tokens**, not plaintext passwords.

---

## **4. Viewing Cookies in Your Browser**

You can inspect cookies using your **browser’s Developer Tools**.

### **How to Check Cookies in Developer Tools (Chrome, Firefox, Edge):**

1. **Open Developer Tools**
    
    - **Windows/Linux:** Press `F12` or `Ctrl + Shift + I`.
    - **Mac:** Press `Cmd + Option + I`.
2. **Go to the "Network" Tab**
    
    - This section shows all network requests made by the browser.
3. **Select a Request**
    
    - Click on any request to **view request and response details**.
4. **Check the "Cookies" Tab**
    
    - This will display the cookies sent to the website **and** the cookies received.

---

## **5. Important Cookie Attributes**

Cookies come with **security attributes** that affect their behavior:

|**Attribute**|**Description**|**Example**|
|---|---|---|
|`HttpOnly`|Prevents JavaScript from accessing the cookie (protects against XSS attacks).|`Set-Cookie: session=xyz; HttpOnly`|
|`Secure`|Ensures the cookie is only sent over HTTPS connections.|`Set-Cookie: auth=abc; Secure`|
|`SameSite`|Controls if cookies are sent in cross-site requests (helps prevent CSRF attacks).|`Set-Cookie: session=xyz; SameSite=Strict`|
|`Expires/Max-Age`|Determines how long the cookie will persist before expiring.|`Set-Cookie: token=123; Max-Age=3600` (1 hour)|

---

## **6. Key Takeaways**

- **Cookies store session data**, preferences, and tracking information.
- **HTTP is stateless**, so cookies help websites remember users.
- **You can inspect cookies** using browser developer tools.
- **Security attributes like HttpOnly, Secure, and SameSite** improve cookie safety.