# **1. Introduction to How Websites Work**

By the end of this guide, you'll understand **how websites are created** and be introduced to **basic security issues** related to web development.

## **1. How Do Websites Work?**

When you visit a website, your **browser** (such as Google Chrome, Firefox, or Safari) makes an **HTTP request** to a **web server**, asking for information about the page you want to visit.

The **web server** then responds with the necessary data, which your browser **processes and renders** to display the webpage.

At its core, a website consists of two main components:

### **2. The Two Major Parts of a Website**

|**Component**|**Description**|**Example Technologies**|
|---|---|---|
|**Front End (Client-Side)**|The part of the website you see and interact with. Your browser processes this data to display the webpage.|HTML, CSS, JavaScript|
|**Back End (Server-Side)**|The server that processes user requests, retrieves data, and generates responses.|PHP, Python, Node.js, SQL Databases|

### **3. The Request-Response Cycle**

When you interact with a website, this is what happens behind the scenes:

1. **Your Browser Sends a Request:**
    
    - You enter a URL or click a link.
    - Your browser sends an **HTTP request** to the server.
2. **The Web Server Processes the Request:**
    
    - The server checks the request and retrieves the necessary data.
    - If needed, the server might **query a database** to fetch information.
3. **The Server Sends a Response:**
    
    - The response contains the requested data (HTML, CSS, JavaScript, etc.).
    - The browser receives the data and **renders the page** for you.
4. **You Interact with the Website:**
    
    - Clicking buttons, filling out forms, and submitting data trigger **new requests**.
    - The process repeats as needed.

---

### **4. Additional Processes Behind a Web Request**

Beyond just sending and receiving data, several other processes help websites function:

- **DNS Resolution:** Converts human-readable domain names (e.g., `example.com`) into an IP address.
- **Caching:** Stores frequently used data to improve load times.
- **Authentication & Authorization:** Ensures only the right users can access certain parts of a site.
- **Encryption (HTTPS):** Protects data in transit using SSL/TLS.

---
# **2. Building Websites: HTML, CSS, and JavaScript**

Websites are primarily created using three key technologies:

- **HTML (HyperText Markup Language):** Defines the structure of a webpage.
- **CSS (Cascading Style Sheets):** Adds styling to make websites visually appealing.
- **JavaScript:** Implements interactive and dynamic features on a webpage.

## **1. Understanding HTML: The Foundation of Webpages**

HTML is the backbone of every website. It consists of **elements** (also known as tags) that tell the browser how to display content. Below is a simple HTML document, which follows the same basic structure used by all websites:

### **2. The Basic Structure of an HTML Document**

An HTML page typically includes the following components:

|**Element**|**Description**|
|---|---|
|`<!DOCTYPE html>`|Defines the document as an HTML5 page, ensuring browser compatibility.|
|`<html>`|The root element of the page. All other elements are nested inside it.|
|`<head>`|Contains metadata about the webpage, such as the title and linked stylesheets.|
|`<title>`|Defines the page title (shown on the browser tab).|
|`<body>`|Contains the visible content of the page.|
|`<h1>`|Represents a main heading.|
|`<p>`|Defines a paragraph of text.|

### **3. Common HTML Elements and Attributes**

HTML elements can include **attributes** that modify their behavior or appearance.

#### **3.1 Common Attributes**

- **`class` Attribute:** Used to apply CSS styles to multiple elements.
```html
<p class="bold-text">This is a styled paragraph.</p>
```

- **`id` Attribute:** Provides a unique identifier for an element. Unlike `class`, each `id` must be unique.
```html
<p id="example">This paragraph has a unique ID.</p>
```

- **`src` Attribute:** Specifies the source of an image.
```html
<img src="img/cat.jpg" alt="A cute cat">
```

- **`href` Attribute:** Used in links to specify the destination URL.
```html
<a href="https://example.com">Visit Example</a>
```

### **4. Viewing the HTML of a Webpage**

You can inspect the HTML structure of any website by:

- **Chrome:** Right-click → "View Page Source" or use Developer Tools (`Ctrl + Shift + I`).
- **Safari:** Right-click → "Show Page Source".
- **Firefox:** Right-click → "View Page Source" or use Developer Tools (`F12`)

---
# **3. JavaScript: Adding Interactivity to Webpages**

JavaScript (JS) is one of the most widely used programming languages for web development. It enables webpages to become interactive and dynamic.

- **HTML** defines the structure and content of a webpage.
- **JavaScript** controls functionality, allowing real-time updates, animations, and user interactions.

## **1. How JavaScript Works**

JavaScript can dynamically update webpage content, such as:

- Changing styles when a user interacts with an element (e.g., clicking a button).
- Displaying animations or modifying the page in real-time.

## **2. Adding JavaScript to a Webpage**

JavaScript can be included in two ways:

1. **Inline within `<script>` tags** inside the HTML document.
```js
<script>
    document.getElementById("demo").innerHTML = "Hack the Planet";
</script>
```

1. **Externally by linking a JavaScript file** using the `src` attribute.
```js
<script src="scripts/main.js"></script>
```

## **3. JavaScript Event Handling**

HTML elements can trigger JavaScript functions when certain events occur, such as clicking or hovering.

### **3.1 Inline Event Handling**

The example below changes the text inside an element with the ID `demo` when the button is clicked:

```js
<p id="demo">Original Text</p>
<button onclick='document.getElementById("demo").innerHTML = "Button Clicked";'>Click Me!</button>
```

### **3.2 Defining Events in JavaScript**

Instead of defining the event inside the HTML element, it can be handled within a script:

```js
<p id="demo">Original Text</p>
<button id="myButton">Click Me!</button>

<script>
    document.getElementById("myButton").onclick = function() {
        document.getElementById("demo").innerHTML = "Button Clicked";
    };
</script>
```

## **4. Common JavaScript Events**

|**Event**|**Description**|
|---|---|
|`onclick`|Triggered when an element is clicked.|
|`onmouseover`|Triggered when the mouse hovers over an element.|
|`onmouseout`|Triggered when the mouse leaves an element.|
|`onload`|Runs when the page has fully loaded.|

JavaScript plays a crucial role in modern web development, allowing developers to create engaging and dynamic user experiences.

---
# **4. Sensitive Data Exposure**

Sensitive Data Exposure occurs when a website improperly handles or exposes sensitive information in clear text, typically within its frontend source code.

## **1. How Sensitive Data Exposure Happens**

Websites are built using HTML, JavaScript, and other frontend technologies, which are visible to anyone by viewing the page source. Developers may accidentally leave behind:

- **Login credentials** (e.g., usernames and passwords in HTML comments or JavaScript).
- **Hidden links** to private areas of the website.
- **API keys or tokens** embedded in JavaScript files.

## **2. Why Is This a Security Risk?**

Exposed sensitive data can be exploited by attackers to gain unauthorized access to various parts of a web application. For example:

- Temporary login credentials found in HTML comments could allow an attacker to log in.
- Hidden URLs might lead to sensitive admin panels or confidential resources.
- API keys can be used to interact with backend services without authorization.

## **3. How to Identify Sensitive Data Exposure**

When assessing a web application for security risks, a key step is reviewing its **page source code** for exposed sensitive data.

### **3.1 Viewing the Page Source**

Right-click anywhere on the webpage and select:

- **Chrome:** "View Page Source"
- **Firefox:** "View Page Source"
- **Safari:** "Show Page Source"

### **3.2 Checking JavaScript Files**

- Use the **Developer Tools** (F12 or Ctrl+Shift+I in most browsers).
- Navigate to the **Sources** tab to inspect JavaScript files.
- Look for exposed credentials, API keys, or comments containing sensitive information.

### **3.3 Searching for Sensitive Keywords**

Use **Ctrl + F** (Find) in the source code and search for terms like:

- `password`
- `apikey`
- `secret`
- `admin`

## **4. Preventing Sensitive Data Exposure**

To mitigate this issue, developers should:  
✅ **Never store credentials or API keys in frontend code.**  
✅ **Use environment variables to manage sensitive data securely.**  
✅ **Remove unnecessary comments before deploying a website.**  
✅ **Restrict access to admin panels and sensitive URLs.**

---
# **5. HTML Injection**

## **1. What is HTML Injection?**

HTML Injection is a **client-side vulnerability** that occurs when a website fails to **sanitize** user input before displaying it. This allows an attacker to inject HTML code into a web page, altering its content or appearance.

### **1.1 How Does It Happen?**

- The website accepts **unfiltered input** from a user.
- This input is displayed directly on the page **without validation**.
- The browser interprets this input as legitimate **HTML code** rather than plain text.

### **1.2 Example Scenario**

Consider a website with a simple form that asks for a user's name and then displays it on the page:

```html
<form onsubmit="sayHi(); return false;">
  <input type="text" id="name">
  <button type="submit">Submit</button>
</form>

<p id="output"></p>

<script>
  function sayHi() {
    var name = document.getElementById("name").value;
    document.getElementById("output").innerHTML = "Hello, " + name + "!";
  }
</script>
```

### **1.3 Exploiting the Vulnerability**

An attacker could input:
```html
<h1>Hacked!</h1>
```

Since the input is **not sanitized**, the output will render:

```html
Hello, <h1>Hacked!</h1>!
```

Instead of displaying plain text, the page will **execute the injected HTML**, changing the appearance of the website.

---

## **2. Risks of HTML Injection**

HTML Injection can be used to:  
❌ **Deface a website** (e.g., inserting large text, images, or altered content).  
❌ **Modify page layout** to mislead users.  
❌ **Phish users** by injecting fake login forms.  
❌ **Combine with JavaScript** to perform more advanced attacks, such as **Cross-Site Scripting (XSS)**.

---

## **3. Preventing HTML Injection**

✅ **Input Sanitization:** Strip or encode special characters (`<`, `>`, `"`, `'`, `&`).  
✅ **Use Secure Output Functions:** Instead of `.innerHTML`, use `.textContent` to display user input safely.  
✅ **Use a Web Application Firewall (WAF):** Helps block malicious input.  
✅ **Server-Side Validation:** Don't rely only on frontend validation—sanitize input at the backend.

### **Example of Secure Code**

```js
function sayHi() {
  var name = document.getElementById("name").value;
  var safeName = name.replace(/</g, "&lt;").replace(/>/g, "&gt;");
  document.getElementById("output").textContent = "Hello, " + safeName + "!";
}
```

Here, `<` and `>` are replaced with their HTML-safe equivalents (`&lt;` and `&gt;`), preventing HTML Injection.

