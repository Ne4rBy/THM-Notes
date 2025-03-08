# 📚 **1. Introduction to Databases**
Databases are essential to **cybersecurity**, **web applications**, **malware analysis**, **authentication systems**, and more. Understanding databases is crucial for both **offensive (SQL Injection, database exploitation)** and **defensive (log analysis, security monitoring)** cybersecurity roles.

---

## 🏛 **What is a Database?**
A **database** is an **organized collection of data** that allows for efficient storage, retrieval, and manipulation.

### 🔹 **Real-World Examples of Databases**
- **User Authentication Data**: Websites like TryHackMe store **usernames & passwords**.
- **Social Media**: Platforms like Facebook store **posts, comments, likes**.
- **Streaming Services**: Netflix tracks **watch history & recommendations**.

---

## 🔍 **Types of Databases**
There are two **primary types** of databases:

### **1️⃣ Relational Databases (SQL)**
📌 **Structure**: Stores data in **tables** (rows & columns).  
📌 **Data Integrity**: Data must **follow a predefined structure**.  
📌 **Relationships**: Tables can be **linked using keys**.  
📌 **Example Use Case**: **E-commerce transactions** (accurate product & customer data).  

#### 🔹 **Example - Relational Database Table (Books)**
| id | Name | Published_Date |
|----|------------------------|---------------|
| 1  | Android Security Internals | 2014-10-14 |
| 2  | SQL Injection Attacks   | 2020-08-05  |

---

### **2️⃣ Non-Relational Databases (NoSQL)**
📌 **Structure**: Stores data in a **flexible, non-tabular format** (e.g., JSON, key-value pairs).  
📌 **Unstructured Data**: Can store **varying data formats**.  
📌 **Example Use Case**: **Social Media Platforms** (user posts, images, metadata).  

#### 🔹 **Example - NoSQL Database Entry (MongoDB)**
```json
{
    "_id": ObjectId("4556712cd2b2397ce1b47661"),
    "name": { "first": "Thomas", "last": "Anderson" },
    "date_of_birth": "1964-09-02",
    "occupation": ["The One"],
    "steps_taken": 4738947387743977493
}
````

🚀 **When to Use?**  
✔ **SQL** → When data is structured, well-defined, and requires **accurate relationships**.  
✔ **NoSQL** → When data varies in format and **flexibility** is needed.

---

## 🔑 **Core Database Concepts**

### **📂 Tables, Rows, and Columns (Relational Databases)**

- **Tables**: Store data in structured **rows & columns**.
- **Columns**: Define the **type of data** (e.g., `id`, `name`, `date`).
- **Rows**: Individual **records** inside a table.

### **🆔 Primary & Foreign Keys**

|Key Type|Description|Example|
|---|---|---|
|**Primary Key**|Uniquely identifies a record in a table|`id` in the **Books** table|
|**Foreign Key**|References a primary key in another table|`author_id` in the **Books** table references `id` in the **Authors** table|

**Example Relationship: Books & Authors** 📘 **Books Table**

|id|Name|Author_id|
|---|---|---|
|1|SQL Injection Guide|101|
|2|Hacking Web Apps|102|

🧑‍🎓 **Authors Table**

|id|Name|
|---|---|
|101|John Doe|
|102|Alice Smith|

🔗 **The `author_id` in the Books table references the `id` column in the Authors table.**

---

## **📌 Summary**

✅ **Databases** store, manage, and retrieve structured/unstructured data.  
✅ **SQL Databases** → Structured, table-based, with strong relationships.  
✅ **NoSQL Databases** → Flexible, document-based, for unstructured data.  
✅ **Primary Key** → Unique identifier per record.  
✅ **Foreign Key** → Links tables together.

🚀 **Next Steps**: Learn **SQL Queries** to interact with databases! 🔍

---
# 🚀 **2. Introduction to SQL (Structured Query Language)**

## **📌 What is SQL?**
**SQL (Structured Query Language)** is a **programming language** used to **query, define, and manipulate** data in a **relational database**. It allows users to **retrieve, insert, update, and delete** data from databases efficiently.

### **📂 How Do Databases Work?**
Databases are managed using **DBMS (Database Management Systems)**, which act as an interface between the **user** and the **database**.

### **🛠 Examples of DBMSs**
| DBMS | Description |
|------|------------|
| **MySQL** | Open-source relational DBMS, widely used. |
| **MariaDB** | A fork of MySQL, offering better performance. |
| **PostgreSQL** | Open-source, known for advanced features. |
| **Oracle DB** | Enterprise-grade database for large-scale applications. |
| **MongoDB** | A NoSQL document-based DBMS. |

---

## **⚡ Benefits of SQL and Relational Databases**
✔ **Fast** → SQL databases process massive data batches **quickly**.  
✔ **Easy to Learn** → SQL is written in **plain English** syntax.  
✔ **Reliable** → Ensures **data integrity** with structured formats.  
✔ **Flexible** → Allows **complex queries and data analysis**.  

---

## **📌 SQL in Action: Hands-On Learning**
### **🔹 Basic SQL Commands**
| Command | Purpose |
|---------|---------|
| `SELECT` | Retrieve data from a database. |
| `INSERT` | Add new data to a table. |
| `UPDATE` | Modify existing data. |
| `DELETE` | Remove data from a table. |
| `CREATE TABLE` | Create a new table. |
| `DROP TABLE` | Delete a table. |

---

## **🛠 Example: Creating & Querying a Database**
### **1️⃣ Create a Table**
```sql
CREATE TABLE Users (
    id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(50),
    email VARCHAR(100),
    age INT
);
````

### **2️⃣ Insert Data**

```sql
INSERT INTO Users (name, email, age)
VALUES ('Alice', 'alice@example.com', 25);
```

### **3️⃣ Retrieve Data**

```sql
SELECT * FROM Users;
```

### **4️⃣ Update Data**

```sql
UPDATE Users
SET age = 26
WHERE name = 'Alice';
```

### **5️⃣ Delete Data**

```sql
DELETE FROM Users WHERE name = 'Alice';
```

---

## **🎯 Summary**

✅ SQL is the **standard language** for managing relational databases.  
✅ Used with **DBMSs** like MySQL, PostgreSQL, Oracle, and MariaDB.  
✅ SQL is **fast, flexible, and easy to learn**.  
✅ Basic SQL commands include **SELECT, INSERT, UPDATE, DELETE**.  
✅ Understanding SQL is crucial for **cybersecurity, database management, and data analysis**.

🚀 **Next Step** → Learn advanced SQL queries & database security! 🔍

---
Here's your structured and formatted note following the reference style:

---

# 📚 **3. Database & Table Statements in SQL**

Now that we understand the fundamentals of databases, it's time to **interact with them using SQL**. In this section, we’ll explore **database and table statements**, which allow us to **create, manage, and remove** databases and tables.

---

## 🏛 **Database Statements**

A **database statement** allows us to create, list, use, and delete databases.

### **📌 1️⃣ CREATE DATABASE**

To create a new database, we use the `CREATE DATABASE` statement. The syntax is:

```sql
CREATE DATABASE thm_bookmarket_db;
```

📌 This will create a new database named **`thm_bookmarket_db`**.

---

### **📌 2️⃣ SHOW DATABASES**

Once a database is created, we can **list all existing databases** using:

```sql
SHOW DATABASES;
```

📌 This will display a list of databases, including the one we just created. Some system databases such as `mysql`, `information_schema`, `performance_schema`, and `sys` will also be listed.

---

### **📌 3️⃣ USE DATABASE**

Before interacting with a database, we must **select it as the active database** using:

```sql
USE thm_bookmarket_db;
```

📌 This tells MySQL that all subsequent queries will be run **against this database**.

---

### **📌 4️⃣ DROP DATABASE**

If a database is no longer needed, it can be **deleted** using:

```sql
DROP DATABASE thm_bookmarket_db;
```

📌 **⚠ WARNING:** This **permanently deletes** the database and all its tables. Use with caution!

---

## 📂 **Table Statements**

Tables **store actual data** inside a database. Let’s look at how to create, modify, and delete tables.

### **📌 1️⃣ CREATE TABLE**

Once a database is selected (`USE` statement), we can create a **table** inside it.

```sql
CREATE TABLE book_inventory (
    book_id INT AUTO_INCREMENT PRIMARY KEY,
    book_name VARCHAR(255) NOT NULL,
    publication_date DATE
);
```

📌 **Breakdown of Table Structure:**

- **`book_id INT AUTO_INCREMENT PRIMARY KEY`** → Unique identifier for each book, automatically incremented.
- **`book_name VARCHAR(255) NOT NULL`** → Book name, limited to **255 characters**, cannot be empty.
- **`publication_date DATE`** → Stores the **publication date** in YYYY-MM-DD format.

---

### **📌 2️⃣ SHOW TABLES**

To **list all tables** in the currently active database:

```sql
SHOW TABLES;
```

📌 This will display all tables, including the **`book_inventory`** table we just created.

---

### **📌 3️⃣ DESCRIBE TABLE**

To **view the structure** of a specific table, use:

```sql
DESCRIBE book_inventory;
```

📌 This will show **column names, data types, constraints**, and **other table properties**.

**Example Output:**

|Field|Type|Null|Key|Default|Extra|
|---|---|---|---|---|---|
|book_id|INT|NO|PRI|NULL|AUTO_INCREMENT|
|book_name|VARCHAR(255)|NO||NULL||
|publication_date|DATE|YES||NULL||

---

### **📌 4️⃣ ALTER TABLE**

If we need to **modify an existing table**, we use `ALTER TABLE`. For example, if we want to **add a new column** (`page_count`), we run:

```sql
ALTER TABLE book_inventory
ADD COLUMN page_count INT;
```

📌 This **adds a new column** named `page_count` that stores **integer values**.

---

### **📌 5️⃣ DROP TABLE**

To **delete a table**, use:

```sql
DROP TABLE book_inventory;
```

📌 **⚠ WARNING:** This **permanently deletes** the table and all its data.

---

## **📌 Summary**

✅ **CREATE DATABASE** → Creates a new database.  
✅ **SHOW DATABASES** → Lists available databases.  
✅ **USE DATABASE** → Sets the active database.  
✅ **DROP DATABASE** → Deletes a database (⚠ permanent).  
✅ **CREATE TABLE** → Creates a new table inside a database.  
✅ **SHOW TABLES** → Lists tables in the active database.  
✅ **DESCRIBE** → Shows table structure.  
✅ **ALTER TABLE** → Modifies an existing table.  
✅ **DROP TABLE** → Deletes a table (⚠ permanent).

🚀 **Next Step** → Learn how to **insert, retrieve, and update** data in tables! 🔍

---
# 📚 **4. CRUD Operations in MySQL**

CRUD stands for **Create, Read, Update, and Delete**, which are the **four fundamental operations** in database management. These operations enable us to **manage and manipulate data** efficiently.

In this section, we will use the **`books`** table from the **`thm_books`** database. Before running any queries, ensure you have selected the correct database:

```sql
USE thm_books;
```

---

## 🔹 **1️⃣ Create Operation (INSERT)**

The **Create operation** inserts new records into a table using the `INSERT INTO` statement.

### **📌 Syntax**

```sql
INSERT INTO books (id, name, published_date, description)
VALUES (1, 'Android Security Internals', '2014-10-14', 
'Android Security Internals provides a complete understanding of the security internals of Android devices');
```

📌 **Breakdown:**

- **`INSERT INTO books`** → Specifies the table where the new record will be inserted.
- **Columns `(id, name, published_date, description)`** → Specifies which fields are being populated.
- **`VALUES (...)`** → Provides the values for each column.

✅ This **adds a new book** with an `id` of `1`, a title of `"Android Security Internals"`, and a publication date of `"2014-10-14"`.

---

## 🔹 **2️⃣ Read Operation (SELECT)**

The **Read operation** retrieves data from a table using the `SELECT` statement.

### **📌 Retrieve All Columns**

```sql
SELECT * FROM books;
```

📌 This fetches **all columns** from the `books` table.

---

### **📌 Retrieve Specific Columns**

```sql
SELECT name, description FROM books;
```

📌 This fetches only the **`name`** and **`description`** columns.

---

## 🔹 **3️⃣ Update Operation (UPDATE)**

The **Update operation** modifies existing records in a table using the `UPDATE` statement.

### **📌 Syntax**

```sql
UPDATE books
SET description = 'Updated description about Android security'
WHERE id = 1;
```

📌 **Breakdown:**

- **`UPDATE books`** → Specifies the table to update.
- **`SET description = 'Updated description'`** → Updates the `description` field.
- **`WHERE id = 1`** → Ensures only the record **with `id = 1`** is updated.

✅ **Without a `WHERE` clause, all records would be updated**, so use it carefully!

---

## 🔹 **4️⃣ Delete Operation (DELETE)**

The **Delete operation** removes records from a table using the `DELETE FROM` statement.

### **📌 Syntax**

```sql
DELETE FROM books WHERE id = 1;
```

📌 **Breakdown:**

- **`DELETE FROM books`** → Specifies the table.
- **`WHERE id = 1`** → Ensures only the record **with `id = 1`** is deleted.

⚠ **WARNING:** If you **omit the `WHERE` clause**, all records in the table will be deleted!

---

## **📌 Summary of CRUD Operations**

|Operation|SQL Statement|Purpose|
|---|---|---|
|**Create**|`INSERT INTO`|Adds a new record to the table|
|**Read**|`SELECT`|Retrieves records from the table|
|**Update**|`UPDATE`|Modifies existing records|
|**Delete**|`DELETE`|Removes records from the table|

---

🚀 **Next Step** → Learn advanced SQL operations like filtering, sorting, and joining tables! 🔍

---
# 📚 **5. SQL Clauses: Filtering & Organizing Data**

A **clause** is a part of a SQL statement that **specifies criteria for data manipulation**. Clauses help define **which data to retrieve**, **how to filter it**, and **how to sort or group results**.

We've already encountered some clauses:

- **`FROM`** → Specifies the table we are querying.
- **`WHERE`** → Filters specific records.

In this section, we’ll explore **four additional clauses**:  
✅ `DISTINCT` → Removes duplicate results.  
✅ `GROUP BY` → Aggregates and groups data.  
✅ `ORDER BY` → Sorts query results.  
✅ `HAVING` → Filters grouped results.

---

## 🔹 **1️⃣ DISTINCT Clause**

The `DISTINCT` clause **removes duplicate values** in a query result.

### **📌 Example**

```sql
SELECT DISTINCT name FROM books;
```

📌 **Before using `DISTINCT`**, a query like `SELECT * FROM books;` may return **duplicate book names** (e.g., `"Ethical Hacking"` appearing twice).  
📌 **After using `DISTINCT`**, **only unique book names** are returned.

✅ **Use Case:** When retrieving **a list of unique categories, authors, or years**.

---

## 🔹 **2️⃣ GROUP BY Clause**

The `GROUP BY` clause **aggregates data** from multiple records and **groups them** based on specified columns.

### **📌 Example**

```sql
SELECT name, COUNT(*) AS book_count
FROM books
GROUP BY name;
```

📌 This groups books **by name** and **counts occurrences** of each book.  
📌 If `"Ethical Hacking"` appears **twice**, the output will show:

|name|book_count|
|---|---|
|Ethical Hacking|2|
|SQL Essentials|1|

✅ **Use Case:** Useful for **counting occurrences**, **finding averages**, and **aggregating results**.

---

## 🔹 **3️⃣ ORDER BY Clause**

The `ORDER BY` clause **sorts query results** in **ascending (`ASC`) or descending (`DESC`) order**.

### **📌 Sort by Published Date (Ascending)**

```sql
SELECT name, published_date FROM books
ORDER BY published_date ASC;
```

📌 **ASC (default)** → Sorts results **from oldest to newest**.

---

### **📌 Sort by Published Date (Descending)**

```sql
SELECT name, published_date FROM books
ORDER BY published_date DESC;
```

📌 **DESC** → Sorts results **from newest to oldest**.

✅ **Use Case:** When **sorting books by publication date, prices, or ratings**.

---

## 🔹 **4️⃣ HAVING Clause**

The `HAVING` clause filters **grouped results**, whereas `WHERE` filters **individual records before aggregation**.

### **📌 Example: Filter Books with Multiple Entries**

```sql
SELECT name, COUNT(*) AS book_count
FROM books
GROUP BY name
HAVING COUNT(*) > 1;
```

📌 This **groups books by name** and **filters only those that appear more than once**.

✅ **Use Case:** When filtering **aggregated data**, such as **books with multiple copies**, **authors with multiple books**, or **high-sales products**.

---

## **📌 Summary of SQL Clauses**

|Clause|Purpose|
|---|---|
|**DISTINCT**|Returns only unique records in a query.|
|**GROUP BY**|Groups records and performs aggregate functions.|
|**ORDER BY**|Sorts query results in **ascending** or **descending** order.|
|**HAVING**|Filters grouped data after aggregation.|

---

🚀 **Next Step** → Learn about **SQL joins** to combine data from multiple tables! 🔍

---
# 📚 **6. SQL Operators: Logical & Comparison Operators**

When working with SQL, **operators** allow us to **filter and manipulate data effectively**. Operators help create **precise and powerful queries** by applying **conditions and comparisons** to our data.

We will explore **two main types of operators**:  
✅ **Logical Operators** → Used to **filter records based on conditions**.  
✅ **Comparison Operators** → Used to **compare values in a query**.

We will be using the **`books`** table from the **`thm_books2`** database. Before running queries, ensure you have selected the correct database:

```sql
USE thm_books2;
```

---

## 🔹 **1️⃣ Logical Operators**

Logical operators test conditions and return a **boolean value (`TRUE` or `FALSE`)**.

|Operator|Description|
|---|---|
|**LIKE**|Matches patterns within text values.|
|**AND**|Returns `TRUE` only if **all conditions** are met.|
|**OR**|Returns `TRUE` if **at least one condition** is met.|
|**NOT**|Reverses a condition (excludes values).|
|**BETWEEN**|Checks if a value is within a specific range.|

---

### **📌 LIKE Operator**

The `LIKE` operator is used with `WHERE` to **filter data based on a pattern**.

```sql
SELECT * FROM books
WHERE name LIKE '%guide%';
```

📌 This query **returns books whose names contain the word "guide"**.  
📌 **`%`** is a wildcard that matches **any characters before or after** the word.

---

### **📌 AND Operator**

The `AND` operator requires **both conditions** to be `TRUE`.

```sql
SELECT * FROM books
WHERE name = 'Bug Bounty Bootcamp' AND category = 'Offensive Security';
```

📌 **Both conditions must be met** for a record to be included.

---

### **📌 OR Operator**

The `OR` operator returns `TRUE` if **at least one condition** is met.

```sql
SELECT * FROM books
WHERE name LIKE '%Android%' OR name LIKE '%IOS%';
```

📌 This query returns **books that mention either "Android" or "IOS"**.

---

### **📌 NOT Operator**

The `NOT` operator **reverses a condition**, excluding results that match it.

```sql
SELECT * FROM books
WHERE description NOT LIKE '%guide%';
```

📌 **Excludes books** whose descriptions contain the word `"guide"`.

---

### **📌 BETWEEN Operator**

The `BETWEEN` operator **filters values within a range**.

```sql
SELECT * FROM books
WHERE id BETWEEN 2 AND 4;
```

📌 This query returns **books whose `id` is between 2 and 4** (inclusive).

---

## 🔹 **2️⃣ Comparison Operators**

Comparison operators **compare values** in a query.

|Operator|Description|
|---|---|
|**=**|Checks if two values are **equal**.|
|**!=**|Checks if two values are **not equal**.|
|**<**|Checks if a value is **less than** another.|
|**>**|Checks if a value is **greater than** another.|
|**<=**|Checks if a value is **less than or equal to** another.|
|**>=**|Checks if a value is **greater than or equal to** another.|

---

### **📌 Equal To (`=`)**

The `=` operator **retrieves exact matches**.

```sql
SELECT * FROM books
WHERE name = 'Designing Secure Software';
```

📌 **Returns the book titled "Designing Secure Software"**.

---

### **📌 Not Equal To (`!=`)**

The `!=` operator **excludes specific values**.

```sql
SELECT * FROM books
WHERE category != 'Offensive Security';
```

📌 **Returns all books except those categorized under "Offensive Security"**.

---

### **📌 Less Than (`<`)**

The `<` operator **retrieves values less than a given value**.

```sql
SELECT * FROM books
WHERE published_date < '2020-01-01';
```

📌 **Returns books published before January 1, 2020**.

---

### **📌 Greater Than (`>`)**

The `>` operator **retrieves values greater than a given value**.

```sql
SELECT * FROM books
WHERE published_date > '2020-01-01';
```

📌 **Returns books published after January 1, 2020**.

---

### **📌 Less Than or Equal To (`<=`)**

```sql
SELECT * FROM books
WHERE published_date <= '2021-11-15';
```

📌 **Returns books published on or before November 15, 2021**.

---

### **📌 Greater Than or Equal To (`>=`)**

```sql
SELECT * FROM books
WHERE published_date >= '2021-11-02';
```

📌 **Returns books published on or after November 2, 2021**.

---

## **📌 Summary of SQL Operators**

|Operator|Type|Purpose|
|---|---|---|
|**LIKE**|Logical|Finds text matching a pattern.|
|**AND**|Logical|Ensures all conditions are `TRUE`.|
|**OR**|Logical|Ensures at least one condition is `TRUE`.|
|**NOT**|Logical|Reverses the condition.|
|**BETWEEN**|Logical|Checks if a value falls within a range.|
|**=**|Comparison|Checks if values are equal.|
|**!=**|Comparison|Checks if values are not equal.|
|**<**|Comparison|Checks if a value is less than another.|
|**>**|Comparison|Checks if a value is greater than another.|
|**<=**|Comparison|Checks if a value is less than or equal to another.|
|**>=**|Comparison|Checks if a value is greater than or equal to another.|

---

🚀 **Next Step** → Learn about **SQL JOINs** to combine data from multiple tables! 🔍

---

# 📚 **7. SQL Functions: String & Aggregate Functions**

SQL **functions** help streamline queries, manipulate data, and perform calculations. They can be categorized into two main types:

✅ **String Functions** → Perform operations on **text values**.  
✅ **Aggregate Functions** → Aggregate **multiple rows into a single result**.

We will use the **`books`** table for examples.

```sql
USE thm_books3;
```

---

## 🔹 **1️⃣ String Functions**

String functions **manipulate text data** within queries.

|Function|Purpose|
|---|---|
|**CONCAT()**|Combines multiple strings.|
|**GROUP_CONCAT()**|Concatenates multiple values into one string.|
|**SUBSTRING()**|Extracts part of a string.|
|**LENGTH()**|Returns the number of characters in a string.|

---

### **📌 CONCAT() Function**

The `CONCAT()` function **joins multiple strings together**.

```sql
SELECT CONCAT(name, ' - ', category) AS book_info
FROM books;
```

📌 **Combines `name` and `category` into a new column `book_info`**.  
📌 Example output:  
**"Hacking: The Art of Exploitation - Cybersecurity"**.

---

### **📌 GROUP_CONCAT() Function**

The `GROUP_CONCAT()` function **combines values from multiple rows** into a single field.

```sql
SELECT category, GROUP_CONCAT(name SEPARATOR ', ') AS books_list
FROM books
GROUP BY category;
```

📌 **Groups books by category and lists all book titles within each category**.  
📌 Example output:

|category|books_list|
|---|---|
|Security|"Hacking, Cyber Defense"|
|Offensive Security|"Bug Bounty, Pentesting Guide"|

---

### **📌 SUBSTRING() Function**

The `SUBSTRING()` function **extracts part of a string**.

```sql
SELECT name, SUBSTRING(published_date, 1, 4) AS published_year
FROM books;
```

📌 **Extracts the first four characters** from `published_date`, returning the year.  
📌 Example output:  
**"Hacking for Dummies - 2019"**.

---

### **📌 LENGTH() Function**

The `LENGTH()` function **counts characters in a string**.

```sql
SELECT name, LENGTH(name) AS name_length
FROM books;
```

📌 **Returns the number of characters (including spaces & punctuation) in `name`**.  
📌 Example output:

|name|name_length|
|---|---|
|"Hacking: The Art of Exploitation"|33|
|"Bug Bounty Bootcamp"|20|

---

## 🔹 **2️⃣ Aggregate Functions**

Aggregate functions **summarize multiple rows into a single value**.

|Function|Purpose|
|---|---|
|**COUNT()**|Counts total records.|
|**SUM()**|Adds up values in a column.|
|**MAX()**|Finds the highest value.|
|**MIN()**|Finds the lowest value.|

---

### **📌 COUNT() Function**

The `COUNT()` function **counts the number of rows in a table**.

```sql
SELECT COUNT(*) AS total_books FROM books;
```

📌 **Returns the total number of books**.  
📌 Example output:  
**total_books = 5**.

---

### **📌 SUM() Function**

The `SUM()` function **adds up values from a column**.

```sql
SELECT SUM(price) AS total_price FROM books;
```

📌 **Returns the total price of all books**.  
📌 Example output:  
**total_price = $120.00**.

---

### **📌 MAX() Function**

The `MAX()` function **returns the highest value** in a column.

```sql
SELECT MAX(published_date) AS latest_book FROM books;
```

📌 **Finds the most recently published book**.  
📌 Example output:  
**latest_book = 2021-12-21**.

---

### **📌 MIN() Function**

The `MIN()` function **returns the lowest value** in a column.

```sql
SELECT MIN(published_date) AS earliest_book FROM books;
```

📌 **Finds the earliest published book**.  
📌 Example output:  
**earliest_book = 2014-10-14**.

---

## **📌 Summary of SQL Functions**

|Function|Type|Purpose|
|---|---|---|
|**CONCAT()**|String|Joins strings together.|
|**GROUP_CONCAT()**|String|Concatenates multiple rows into one.|
|**SUBSTRING()**|String|Extracts part of a string.|
|**LENGTH()**|String|Counts characters in a string.|
|**COUNT()**|Aggregate|Counts total records.|
|**SUM()**|Aggregate|Adds up column values.|
|**MAX()**|Aggregate|Finds the highest value.|
|**MIN()**|Aggregate|Finds the lowest value.|

---

🚀 **Next Step** → Learn about **SQL JOINS to combine tables efficiently!** 🔍

