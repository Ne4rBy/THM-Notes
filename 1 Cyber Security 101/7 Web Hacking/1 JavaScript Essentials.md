# 🚀 **1. Introduction to JavaScript (JS)**

JavaScript (JS) is a **powerful scripting language** used alongside **HTML** and **CSS** to add **interactivity** to web pages. It enables **dynamic behavior**, such as **validations, animations, user interactions, and API requests**.

---

## **📦 JavaScript Variables**
Variables store data, making it easier to manipulate and use later. In JavaScript, there are **three** ways to declare variables:

| **Keyword** | **Scope**          | **Reassignment?** | **Example** |
|------------|-------------------|------------------|------------|
| `var`      | Function-scoped    | ✅ Yes           | `var x = 10;` |
| `let`      | Block-scoped       | ✅ Yes           | `let y = 20;` |
| `const`    | Block-scoped       | ❌ No (constant) | `const z = 30;` |

### Example:
```js
let name = "Alice"; 
const age = 25;
var city = "New York";

console.log(name, age, city);
````

---

## **🔢 Data Types in JavaScript**

JavaScript has **primitive** and **complex** data types:

|**Type**|**Example**|
|---|---|
|`String`|`"Hello, World!"`|
|`Number`|`42`|
|`Boolean`|`true` / `false`|
|`Null`|`null`|
|`Undefined`|`let x; // undefined`|
|`Object`|`{ name: "Alice", age: 25 }`|
|`Array`|`[1, 2, 3, 4, 5]`|

### Example:

```js
let user = {
  name: "Alice",
  age: 25,
  hobbies: ["reading", "coding", "gaming"]
};

console.log(user.name); // Alice
console.log(user.hobbies[1]); // coding
```

---

## **⚡ JavaScript Functions**

Functions **group reusable code** that performs a specific task.

### **Function Declaration**

```js
function greet(name) {
    return "Hello, " + name + "!";
}

console.log(greet("Alice")); // Hello, Alice!
```

### **Arrow Functions (ES6)**

```js
const greet = (name) => `Hello, ${name}!`;

console.log(greet("Bob")); // Hello, Bob!
```

---

## **🔄 JavaScript Loops**

Loops **repeat** a block of code.

### **For Loop**

```js
for (let i = 1; i <= 5; i++) {
    console.log("Count: " + i);
}
```

### **While Loop**

```js
let count = 1;
while (count <= 5) {
    console.log("Count: " + count);
    count++;
}
```

### **Looping Through an Array**

```js
let fruits = ["Apple", "Banana", "Cherry"];
fruits.forEach(fruit => console.log(fruit));
```

---

## **🌍 JavaScript in Web Development**

### **📡 Request-Response Cycle**

- The **browser (client)** sends a request to a **web server**.
- The **server** processes the request and **sends back** the requested data (e.g., a webpage, JSON data).
- This cycle is fundamental to **APIs, fetching data, and dynamic web applications**.

### **Example: Fetching Data from an API**

```js
fetch("https://jsonplaceholder.typicode.com/posts/1")
  .then(response => response.json())
  .then(data => console.log(data));
```

🔹 **fetch()** sends an HTTP request.  
🔹 **.then()** handles the response and converts it to JSON.

---

## **🔥 Summary**

✔ JavaScript makes web pages **interactive and dynamic**.  
✔ It uses **variables, functions, loops, and objects** to manage data.  
✔ The **request-response cycle** enables client-server communication.  
✔ **fetch()** allows retrieving data from APIs.

🚀 **Next Steps:** Practice JavaScript with interactive projects like **form validation, simple calculators, and API integration**!

---
# 🚀 **2. Getting Started with JavaScript**
JavaScript (JS) is an **interpreted language**, meaning it runs **directly in the browser** without needing compilation. Let's start with some **basic concepts** and write our first JS program!

---

## **📜 Writing Your First JS Code**
The simplest way to execute JS is by using the **Console** in **Google Chrome**.

### **Steps to Run JavaScript in Chrome:**
1️⃣ Open **Google Chrome**.  
2️⃣ Press **Ctrl + Shift + I** or right-click and select **Inspect**.  
3️⃣ Click on the **Console** tab.  
4️⃣ Type or paste your JS code and press **Enter**.

---

## **💡 Basic JS Concepts**
Here’s a simple JS script that demonstrates **variables, data types, control flow, and functions**.

### **Example: Basic JS Script**
```js
// Hello, World! program
console.log("Hello, World!");

// Variable and Data Type
let age = 25; // Number type

// Control Flow Statement
if (age >= 18) {
    console.log("You are an adult.");
} else {
    console.log("You are a minor.");
}

// Function
function greet(name) {
    console.log("Hello, " + name + "!");
}

// Calling the function
greet("Bob");
````

---

## **🧮 Adding Two Numbers in JavaScript**

Now, let's create a **simple addition program**.

```js
// Define two numbers
let x = 5;
let y = 10;

// Perform addition
let result = x + y;

// Display the result in the console
console.log("The result is: " + result);
```

### **Output in Console:**

```
The result is: 15
```

---

## **📌 Breaking It Down**

✔ `let x = 5; let y = 10;` → **Declares variables**  
✔ `let result = x + y;` → **Performs addition**  
✔ `console.log("The result is: " + result);` → **Displays output in the console**

---

## **🎯 Summary**

✔ JavaScript is **interpreted** and runs **directly in the browser**.  
✔ Use **Chrome Developer Tools** (Console) to test JavaScript easily.  
✔ `console.log()` **prints output** to the console.  
✔ **Variables, functions, and control flow** are the **building blocks** of JS.

🚀 **Next Steps:** Experiment with different values, modify the function, and explore more features of JavaScript!

---
# 📌 **3. Integrating JavaScript into HTML**
JavaScript (JS) is typically used alongside HTML and CSS to create **interactive** and **dynamic** web applications. There are two main ways to integrate JS into an HTML document:

- **Internal JavaScript** (written directly inside the HTML file)
- **External JavaScript** (stored in a separate `.js` file and linked to the HTML)

---

## **📜 Internal JavaScript**
Internal JS is embedded **directly** within an HTML document using the `<script>` tag. It is usually placed inside the `<head>` (for scripts that should load before rendering) or inside `<body>` (for scripts that interact with elements as they load).

### **Example: Internal JavaScript**
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <title>Internal JS</title>
</head>
<body>
    <h1>Addition of Two Numbers</h1>
    <p id="result"></p>

    <script>
        let x = 5;
        let y = 10;
        let result = x + y;
        document.getElementById("result").innerHTML = "The result is: " + result;
    </script>
</body>
</html>
````

### **Steps to Run the Code:**

1️⃣ **Create a new file** named `internal.html`.  
2️⃣ **Paste the above code** into the file.  
3️⃣ **Save and open** the file in a web browser (Google Chrome).  
4️⃣ The browser will execute the **JavaScript** and display:

```
The result is: 15
```

👉 The script **modifies the `<p>` tag** with the `id="result"` by using `document.getElementById("result").innerHTML`.

---

## **📌 External JavaScript**

External JS involves storing the JavaScript code **in a separate file** (`.js`) and linking it to an HTML document using the `<script>` tag with the `src` attribute.

### **Steps to Set Up External JS**

1️⃣ **Create a JavaScript file** `script.js` with the following content:

```js
let x = 5;
let y = 10;
let result = x + y;
document.getElementById("result").innerHTML = "The result is: " + result;
```

2️⃣ **Create an HTML file** `external.html` and paste the following code:

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>External JS</title>
</head>
<body>
    <h1>Addition of Two Numbers</h1>
    <p id="result"></p>

    <!-- Linking External JS File -->
    <script src="script.js"></script>
</body>
</html>
```

3️⃣ **Save both files** (`script.js` and `external.html`).  
4️⃣ **Open `external.html` in a browser** → The result will be the same:

```
The result is: 15
```

✅ **Benefits of External JS:**

- **Better Code Organization** → Keeps HTML clean.
- **Reusability** → Use the same script across multiple pages.
- **Easier Maintenance** → Modify JS without touching the HTML.

---

## **🔎 Checking for Internal or External JavaScript**

When performing **web application security testing**, it's important to determine **where JavaScript is being executed**.

### **How to Check:**

1️⃣ **Open the webpage in Chrome.**  
2️⃣ **Right-click** anywhere and select **View Page Source**.  
3️⃣ **Look for `<script>` tags:**

- If a `<script>` tag contains **JavaScript code directly**, it's **Internal JS**.
- If a `<script>` tag has a `src="..."` attribute pointing to a `.js` file, it's **External JS**.

### **🕵️ Try it Yourself:**

1️⃣ Open **[https://tryhackme.com](https://tryhackme.com/)** in Chrome.  
2️⃣ Right-click and select **View Page Source**.  
3️⃣ Look for **internal and external JS** being loaded.

---

## **🎯 Summary**

|Feature|Internal JS|External JS|
|---|---|---|
|Location|Inside `<script>` in HTML|Stored in a separate `.js` file|
|Readability|Harder to maintain|Clean and organized|
|Performance|Loads with HTML|Can be cached for faster loading|
|Reusability|Limited|Can be used across multiple pages|

📌 **Best Practice:** Use **external JS** for cleaner code and better performance!

---

🚀 **Next Steps:** Experiment with **modifying the script** and explore **how web applications use JavaScript** for interactivity.

---
# 📌 **4. JavaScript User Interaction: Alert, Prompt, and Confirm**

JavaScript provides built-in **dialogue boxes** to interact with users and dynamically update web pages. These functions include:

1️⃣ **`alert()`** → Displays a simple message.  
2️⃣ **`prompt()`** → Asks for user input.  
3️⃣ **`confirm()`** → Requests confirmation (Yes/No).  

These functions are useful for interaction but **can be abused** by attackers for malicious purposes.

---

## **🚨 1. `alert()` Function**
📌 **Displays a simple pop-up message with an "OK" button.**
### **Example:**
```js
alert("Hello THM");
````

### **Try It:**

1️⃣ Open **Google Chrome**.  
2️⃣ Press `Ctrl + Shift + I` → Open **Developer Console**.  
3️⃣ Type `alert("Hello THM")` and press **Enter**.

🔹 A pop-up will appear with **"Hello THM"**.

---

## **💬 2. `prompt()` Function**

📌 **Asks the user for input and returns the entered value.**

### **Example:**

```js
name = prompt("What is your name?");
alert("Hello " + name);
```

### **Try It:**

1️⃣ Open the **Chrome Console**.  
2️⃣ Copy & paste the code above and press **Enter**.  
3️⃣ A box will appear asking for your **name**.  
4️⃣ After entering your name, an **alert will greet you**.

🔹 If you click "Cancel," it returns `null`.

---

## **✅ 3. `confirm()` Function**

📌 **Displays a Yes/No confirmation dialog.**

### **Example:**

```js
response = confirm("Do you want to proceed?");
alert("User response: " + response);
```

### **Try It:**

1️⃣ Open **Chrome Console**.  
2️⃣ Type `confirm("Do you want to proceed?")` and press **Enter**.  
3️⃣ Click **OK** → returns `true`, Click **Cancel** → returns `false`.

🔹 Can be used for **confirmation before deleting files** or **making changes**.

---

## **⚠️ How Hackers Can Exploit This Functionality**

Attackers **misuse JavaScript pop-ups** to disrupt users' experience or execute malicious scripts.

### **🔴 Example: JavaScript Alert Spam (Annoying Pop-ups)**

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <title>Hacked</title>
</head>
<body>
    <script>
        for (let i = 0; i < 3; i++) {  // Can be set to 500 to trap users
            alert("Hacked!");
        }
    </script>
</body>
</html>
```

### **🚀 Steps to Test:**

1️⃣ **Create a new file** named `invoice.html`.  
2️⃣ **Paste the above code** into the file.  
3️⃣ **Double-click** the file to open in a **browser**.

🔹 You will get **three alert boxes** one after another!  
🔹 **Imagine this running 500 times!** 🤯  
🔹 Attackers can **trap users with infinite pop-ups** or redirect them to malicious sites.

---

## **🛡️ Security Best Practices**

✅ **Never open untrusted `.html` files.**  
✅ **Disable JavaScript** on suspicious websites.  
✅ **Use browser extensions** like NoScript for protection.  
✅ **Be cautious with pop-ups and prompts.**

---

## **🔎 Summary**

|Function|Purpose|Example|
|---|---|---|
|`alert()`|Shows a message|`alert("Hello!");`|
|`prompt()`|Asks for input|`prompt("Enter your name:");`|
|`confirm()`|Gets Yes/No confirmation|`confirm("Are you sure?");`|

🔹 **Use with caution!** These functions **can be exploited** for spam, phishing, and XSS attacks.  
🔹 **Always verify JavaScript sources** before executing them in a browser.

🚀 **Next Steps:** Learn **Cross-Site Scripting (XSS)** to understand how attackers abuse JavaScript!

---
# 📌 **5. JavaScript Control Flow & Bypassing Login Forms**

## **🔄 What is Control Flow?**
**Control flow** in JavaScript determines the **order** in which statements are executed based on conditions. JS provides **conditional statements** (`if-else`, `switch`) and **loops** (`for`, `while`, `do...while`) to **control execution flow**.

---

## **🔍 1. Conditional Statements in Action**
A **conditional statement** executes different blocks of code based on whether a condition is `true` or `false`.

### **📝 Example: Age Verification (if-else)**
### **🚀 Steps to Test**
1️⃣ **Create a new file** named `age.html`.  
2️⃣ **Paste the following code** inside it.  
3️⃣ **Save and double-click** to open it in **Google Chrome**.

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <title>Age Verification</title>
</head>
<body>
    <h1>Age Verification</h1>
    <p id="message"></p>

    <script>
        age = prompt("What is your age?");
        if (age >= 18) {
            document.getElementById("message").innerHTML = "You are an adult.";
        } else {
            document.getElementById("message").innerHTML = "You are a minor.";
        }
    </script>
</body>
</html>
````

### **🛠 How it Works**

- **`prompt("What is your age?")`** → Asks for user input.
- **`if (age >= 18)`** → If the entered age is **18 or more**, display **"You are an adult."**
- **`else`** → Otherwise, display **"You are a minor."**

---

## **🚪 2. Bypassing JavaScript Login Forms**

Many **poorly coded login forms** rely **only on JavaScript validation**, making them **vulnerable to bypassing**.

### **🔍 Example: JavaScript-Based Login (Insecure)**

1️⃣ **Open the `login.html` file** (provided in exercises).  
2️⃣ **Enter username** → `admin`  
3️⃣ **Enter password** → (Predefined in JavaScript)  
4️⃣ **If correct, it logs in**; otherwise, access is denied.

### **📝 Vulnerable JavaScript Code**

```html
<script>
    var username = prompt("Enter Username:");
    var password = prompt("Enter Password:");

    if (username == "admin" && password == "letmein") {
        alert("Login Successful!");
        document.body.innerHTML = "<h1>Welcome, Admin!</h1>";
    } else {
        alert("Access Denied!");
    }
</script>
```

---

## **🕵️‍♂️ Exploit: How to Bypass the Login**

### **Method 1: Modifying JavaScript in the Browser**

1️⃣ **Open `login.html` in Google Chrome**.  
2️⃣ **Press `Ctrl + Shift + I`** → Opens **Developer Console**.  
3️⃣ **Go to "Console" tab**.  
4️⃣ **Type and execute the following**:

```js
username = "admin";
password = "letmein";
alert("Login Successful!");
document.body.innerHTML = "<h1>Welcome, Admin!</h1>";
```

5️⃣ **Boom!** You bypassed the login!

### **Method 2: Manually Editing JavaScript Code**

1️⃣ **Right-click on the webpage** → Click **"Inspect"**.  
2️⃣ **Find the JavaScript code handling login validation**.  
3️⃣ **Modify the code to automatically set `username = "admin"` and `password = "letmein"`**.  
4️⃣ **Save changes & refresh page** → **Instant access!** 😈

---

## **⚠️ Why is This a Security Issue?**

❌ **Client-side JavaScript validation is weak!**  
❌ Users can **edit JavaScript in the browser**.  
❌ Hackers can **bypass authentication easily**.

---

## **🛡️ How to Secure JavaScript Authentication**

✅ **Use server-side authentication (PHP, Node.js, etc.)**.  
✅ **Hash passwords instead of storing them in plain text**.  
✅ **Use HTTP authentication, not JavaScript validation alone**.  
✅ **Never store credentials inside JavaScript** (easily viewable!).  
✅ **Disable client-side JavaScript login logic**.

---

## **🔎 Summary**

|**Concept**|**Description**|**Security Concern**|
|---|---|---|
|**`if-else` statements**|Executes different code blocks based on conditions.|N/A|
|**JavaScript login validation**|Authenticates users using client-side JavaScript.|Easily bypassed by editing JS in the browser.|
|**Prompt-based login**|Asks for username/password in JS prompt.|Passwords stored in plaintext.|
|**Fixing the issue**|Move validation to **server-side** (PHP, Node.js).|Prevents tampering.|

🚀 **Next Steps:** Learn about **Cross-Site Scripting (XSS)** and other JavaScript vulnerabilities!

---
# 🔍 **8. Understanding JavaScript Minification & Obfuscation**

## 📌 **What is Minification & Obfuscation?**
- **Minification**: Removes unnecessary characters (spaces, comments, line breaks) to reduce file size and improve load times.
- **Obfuscation**: Intentionally **modifies JS code** to make it harder to read, renaming variables and inserting dummy code.

### 🎯 **Why is it Used?**
✅ **Improves website performance** (faster loading).  
✅ **Makes it harder for attackers to analyze code**.  
✅ **Prevents easy access to sensitive logic**.

---

## **🛠 Practical Example: Testing JavaScript Obfuscation**
### **1️⃣ Step 1: Create an HTML & JavaScript File**
🔹 **Create a file named `hello.html`** and paste this code:

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <title>Obfuscated JS Code</title>
</head>
<body>
    <h1>Obfuscated JS Code</h1>
    <script src="hello.js"></script>
</body>
</html>
````

🔹 **Create another file named `hello.js`** and add this **simple function**:

```js
function hi() {
  alert("Welcome to THM");
}
hi();
```

🚀 **Open `hello.html` in Chrome** → An alert box will pop up saying `"Welcome to THM"`.

---

### **2️⃣ Step 2: Obfuscate the JavaScript Code**

1️⃣ **Copy the `hello.js` code** and visit an online **JavaScript obfuscator** like:

- [https://obfuscator.io](https://obfuscator.io/)
- [https://beautifier.io](https://beautifier.io/)

2️⃣ **Paste the code** into the tool and **click "Obfuscate"**.  
3️⃣ The **output will look unreadable** like this:

```js
(function(_0x114713,_0x2246f2){var _0x51a830=_0x33bf,_0x4ce60b=_0x114713();
while(!![]){try{var _0x51ecd3=...}}}(_0x11ed,-0x17d11*-0x1+...));
function hi(){var _0x48257e=_0x33bf,_0xab1127={'xMVHQ':function(_0x4eefa0,_0x4e5f74)
{return _0x4eefa0(_0x4e5f74);},'FvtWc':_0x48257e(0x96)+_0x48257e(0x92)};
```

4️⃣ **Copy the obfuscated code** and replace the content of `hello.js` with it.  
5️⃣ **Reload `hello.html` in Chrome** → The **alert still works**, but the JS **code is unreadable**.

---

### **3️⃣ Step 3: Deobfuscating JavaScript**

🔹 **Visit an online JavaScript deobfuscator**, such as:

- [https://beautifier.io](https://beautifier.io/)
- [https://deobfuscate.io](https://deobfuscate.io/)

🔹 **Paste the obfuscated code** → **Click "Deobfuscate"** → You get **readable** JavaScript again.

---

## **⚠️ Security Risks of JavaScript Obfuscation**

❌ **Obfuscation is NOT encryption** → Can be reversed.  
❌ **Attackers can still analyze obfuscated code** (using deobfuscators).  
❌ **Sensitive logic (like authentication tokens) should never be in JS**.

### ✅ **Best Practices**

✔ **Use server-side authentication (PHP, Node.js)** instead of JavaScript validation.  
✔ **Minify but don't rely on obfuscation for security**.  
✔ **Use Content Security Policy (CSP)** to prevent malicious JS execution.

🚀 **Next Steps**: Learn about **JavaScript Security & XSS Attacks**!

---
# 🔍 **9. Best Practices for Secure JavaScript Development**

When developing a web application, **JavaScript (JS) security** is crucial to **reduce the attack surface** and **minimize vulnerabilities**. Below are the **best practices** to follow when writing secure JS code.

---

## 🚫 **1. Avoid Relying on Client-Side Validation Only**
- **Problem**: JavaScript is executed **on the client side**, meaning users can **disable or manipulate it**.
- **Solution**: Always perform **server-side validation** in addition to **client-side validation**.

### ❌ **Bad Example (Client-Side Only)**
```js
document.getElementById("login-form").onsubmit = function() {
    let password = document.getElementById("password").value;
    if (password.length < 8) {
        alert("Password too short!");
        return false;
    }
    return true;
}
````

⚠ **Issue**: Users can **disable JavaScript** and bypass this validation.

### ✅ **Good Example (Server-Side Validation)**

```python
# Flask server-side validation
from flask import request, jsonify

@app.route("/login", methods=["POST"])
def login():
    password = request.form.get("password")
    if len(password) < 8:
        return jsonify({"error": "Password too short!"}), 400
    return jsonify({"message": "Login successful!"})
```

🔒 **Why?** Even if JS is bypassed, the **server will still validate the password**.

---

## ⚠️ **2. Avoid Untrusted JavaScript Libraries**

- **Problem**: Attackers create **malicious libraries** with names similar to legitimate ones (**typosquatting**).
- **Solution**: Always **verify the source** before including a JS library.

### ❌ **Bad Example (Including an Untrusted Library)**

```html
<script src="https://randomlibrary.com/unknown.js"></script>
```

⚠ **Issue**: If this library is compromised, it can **inject malicious code**.

### ✅ **Good Example (Using Trusted Sources)**

```html
<script src="https://cdnjs.cloudflare.com/ajax/libs/jquery/3.6.0/jquery.min.js" integrity="sha384-KyZXEAg3QhqLMpG8r+Knujsl5+5hb7V9V+UV5z5z5Xf5c5l5u5F5J5h5L5+5J5a5H5" crossorigin="anonymous"></script>
```

🔒 **Why?**

- Use **official sources** like **Google CDN, Cloudflare**.
- Use **Subresource Integrity (SRI)** to prevent tampering.

---

## 🔑 **3. Avoid Hardcoding Secrets in JavaScript**

- **Problem**: Any hardcoded secret (API keys, passwords, tokens) can be **easily extracted** from JS files.
- **Solution**: Store secrets **securely** on the **server**.

### ❌ **Bad Example (Hardcoded API Key)**

```js
const privateAPIKey = "pk_TryHackMe-1337";
fetch(`https://api.example.com/data?key=${privateAPIKey}`);
```

⚠ **Issue**: Attackers can find this in **browser DevTools → Sources**.

### ✅ **Good Example (Server-Side Key Storage)**

```python
# Store API key securely on the server
import os
API_KEY = os.getenv("PRIVATE_API_KEY")

@app.route("/getData")
def get_data():
    return requests.get(f"https://api.example.com/data?key={API_KEY}")
```

🔒 **Why?**

- API key **never reaches the client**.
- Use **environment variables** to store secrets.

---

## 🛡️ **4. Minify & Obfuscate JavaScript**

- **Problem**: Readable JS code makes it **easy for attackers** to understand logic and find vulnerabilities.
- **Solution**: **Minify & obfuscate** JS code before deploying to production.

### ✅ **How to Minify JavaScript**

- **Use an online minifier** like:
    - [Terser](https://terser.org/)
    - [UglifyJS](https://www.npmjs.com/package/uglify-js)
- **Example**:
    
    ```bash
    npx terser script.js -o script.min.js
    ```
    

### ✅ **How to Obfuscate JavaScript**

- Use [Obfuscator.io](https://obfuscator.io/) to make code harder to read.

🔒 **Why?**

- Makes **reverse engineering** harder.
- Reduces **attack vectors** by **hiding logic**.

---

## 🏆 **Final Takeaways**

✅ **Validate inputs on the server, not just on the client**.  
✅ **Use trusted JS libraries & enable integrity checks**.  
✅ **Never store API keys, passwords, or tokens in JavaScript**.  
✅ **Minify & obfuscate JS before deploying to production**.

🚀 **Next Steps**: Learn about **JavaScript Security & XSS Prevention**!