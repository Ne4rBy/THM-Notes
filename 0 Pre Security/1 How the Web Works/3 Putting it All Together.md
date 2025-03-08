# **1. Summary: How the Web Works**

By now, you've learned about various components that make up a website and how they function together. Let's summarize the process that happens when you request a webpage in your browser.

---

## **1. Steps of a Web Request**

### **1.1 DNS Resolution**

- Your computer first needs to determine the **IP address** of the server that hosts the website.
- It does this by querying a **Domain Name System (DNS) server**, which translates human-readable domain names (e.g., `example.com`) into IP addresses.

### **1.2 Establishing a Connection**

- Your browser sends a request to the web server **using the HTTP or HTTPS protocol**.
- If HTTPS is used, an encrypted connection is established using **SSL/TLS** for security.

### **1.3 Server Processing**

- The web server receives the request and processes it.
- The server may interact with **databases** or **backend applications** to retrieve dynamic content.

### **1.4 Sending a Response**

- The server sends **HTML, CSS, JavaScript, and media files** back to the browser.
- HTTP headers may also include **cookies**, which help the server track sessions or store user preferences.

### **1.5 Rendering the Page**

- The browser parses the received files and builds the **Document Object Model (DOM)**.
- JavaScript may modify the page dynamically.
- CSS is applied to style the page, making it visually appealing.

---

## **2. Other Important Web Components**

✔ **Cookies** – Store small pieces of data to track sessions, preferences, and authentication.  
✔ **Web Caching** – Helps improve performance by storing frequently accessed resources.  
✔ **Content Delivery Networks (CDN)** – Distribute website files across multiple servers worldwide to improve speed.  
✔ **Load Balancers** – Distribute traffic across multiple web servers to prevent overload.  
✔ **Web Application Firewalls (WAFs)** – Protect against attacks such as SQL Injection and Cross-Site Scripting (XSS).

---

## **3. Security Considerations**

- **Sensitive Data Exposure** – Ensure personal data is not stored or displayed insecurely.
- **HTML Injection** – Prevent malicious user input from altering webpage content.
- **Input Validation & Sanitization** – Always validate and sanitize user input to prevent security vulnerabilities.

---
# **2. Additional Web Infrastructure Components**

In addition to the core components of the web, there are various technologies that help improve website **performance, security, and scalability**. Here’s a breakdown of some essential infrastructure elements:

---

## **1. Load Balancers**

When a website receives high traffic or requires high availability, a single web server may not be enough. Load balancers help distribute traffic across multiple servers to improve **performance** and provide **failover** support.

### **1.1 How Load Balancers Work**

- The **load balancer receives all incoming traffic** before forwarding requests to available servers.
- It ensures **even distribution of requests** across multiple backend servers.
- It **monitors server health** and reroutes traffic if a server fails.

### **1.2 Load Balancing Algorithms**

- **Round Robin** – Assigns each new request to the next server in a loop.
- **Weighted Load Balancing** – Assigns more traffic to more powerful or less busy servers.
- **Least Connections** – Sends requests to the server handling the fewest active connections.

---

## **2. Content Delivery Networks (CDN)**

A **CDN (Content Delivery Network)** is a distributed system of servers that **caches and serves static content** like images, JavaScript, and CSS from locations **closer to the user**.

### **2.1 Benefits of a CDN**

✔ **Faster Load Times** – Content is served from a **nearby** server rather than a central location.  
✔ **Reduced Server Load** – Offloads static content from the main web server.  
✔ **DDoS Mitigation** – Some CDNs provide protection against Distributed Denial of Service (DDoS) attacks.

---

## **3. Databases**

Most websites need a **database** to store and retrieve information such as user accounts, blog posts, or product details.

### **3.1 Common Types of Databases**

- **Relational Databases (SQL-based)**: Use structured tables and relationships.
    - Examples: **MySQL, PostgreSQL, MSSQL**
- **NoSQL Databases**: Store data in a flexible format (JSON, key-value pairs, etc.).
    - Examples: **MongoDB, Redis, Cassandra**

### **3.2 Web Server & Database Communication**

- The **web application queries the database** for information.
- The database **returns the requested data** for display on the website.

---

## **4. Web Application Firewall (WAF)**

A **WAF (Web Application Firewall)** sits between the **user’s request and the web server**, filtering out malicious traffic.

### **4.1 WAF Functions**

✔ **Blocks SQL Injection, XSS, and other attacks** before they reach the webserver.  
✔ **Implements Rate Limiting** to prevent excessive requests from a single IP.  
✔ **Detects and blocks bot traffic** to prevent automated attacks.

---

## **Final Thoughts**

These components work together to ensure a website is:

- **Scalable** (handles high traffic)
- **Fast** (reduces latency)
- **Secure** (protects against attacks)

---
# **3. How Web Servers Work**

A **web server** is responsible for handling requests from users and serving web content using the **HTTP protocol**. Below is an in-depth breakdown of its key functionalities.

---

## **1. What is a Web Server?**

A **web server** is software that:  
✔ Listens for **incoming connections** on a specific port (usually **port 80 for HTTP** and **port 443 for HTTPS**).  
✔ Uses the **HTTP protocol** to process requests.  
✔ Delivers files from its **root directory** to users.

### **1.1 Common Web Server Software**

- **Apache** (Used in Linux, highly configurable)
- **Nginx** (Efficient, often used as a reverse proxy)
- **IIS** (Microsoft's web server for Windows)
- **Node.js** (JavaScript runtime that can act as a web server)

### **1.2 Default Root Directories**

|Web Server|Default Root Directory|
|---|---|
|Apache / Nginx|`/var/www/html` (Linux)|
|IIS|`C:\inetpub\wwwroot` (Windows)|

For example, if a user requests `http://example.com/picture.jpg`, the web server retrieves the file from `/var/www/html/picture.jpg` and sends it to the client.

---

## **2. Virtual Hosts**

A **virtual host** allows a single web server to host multiple websites under different **domain names**.

✔ The server checks the **hostname** in the HTTP request headers.  
✔ It matches it against its **virtual host configuration files**.  
✔ If a match is found, the corresponding website is served.

### **2.1 Example Configuration (Apache)**

A web server hosting two different websites:

- `one.com → /var/www/website_one`
- `two.com → /var/www/website_two`

```
<VirtualHost *:80>
    ServerName one.com
    DocumentRoot /var/www/website_one
</VirtualHost>

<VirtualHost *:80>
    ServerName two.com
    DocumentRoot /var/www/website_two
</VirtualHost>
```

If a request comes in for `one.com`, it will be served from `/var/www/website_one`.

---

## **3. Static vs. Dynamic Content**

### **3.1 Static Content**

✔ **Does not change** based on user requests.  
✔ Includes **HTML, CSS, JavaScript, images, videos**.  
✔ Directly served by the web server without modifications.

### **3.2 Dynamic Content**

✔ **Changes based on user input or other factors.**  
✔ Typically generated by a **backend language** (PHP, Python, Node.js, etc.).  
✔ Often retrieves **data from a database** before displaying results.

Example: A blog homepage that shows **new posts** each time an article is published.

---

## **4. Backend Scripting & Languages**

A **backend** language allows a website to be interactive. These languages handle:  
✔ **Database queries**  
✔ **User input processing**  
✔ **Business logic**

### **4.1 Common Backend Languages**

- **PHP**
- **Python**
- **Ruby**
- **Node.js**
- **Perl**

### **4.2 Example of a PHP Backend**

If a user requests `http://example.com/index.php?name=adam`, and the `index.php` file contains:

```php
<html><body>Hello <?php echo $_GET["name"]; ?></body></html>
```

The browser will receive:

```html
<html><body>Hello adam</body></html>
```

📌 **Important:** The client does **not** see the PHP code because it runs on the **server side**.

---

## **Final Thoughts**

Web servers form the foundation of modern websites. Understanding how they process **requests, serve files, and handle dynamic content** is crucial for **web development, cybersecurity, and penetration testing**.

---
