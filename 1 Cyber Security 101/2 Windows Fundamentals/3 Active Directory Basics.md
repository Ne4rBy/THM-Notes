# **1. Active Directory (AD) - The Backbone of Corporate IT**

## **1. Introduction to Active Directory**
### **🔹 What is Active Directory (AD)?**
Active Directory (AD) is **Microsoft’s directory service** for **centralized management** of users, computers, and resources in a **corporate environment**. It is used to:
- Manage **users** and **devices** efficiently
- Enforce **security policies**
- Provide **authentication and authorization**
- Enable **domain-based access control**

### **🔹 Why is AD Important?**
AD is **widely used** in enterprises, making it a crucial topic in:
- **System administration**
- **Cybersecurity**
- **Penetration testing (Red Team)**
- **Incident response (Blue Team)**

---

## **2. Understanding Active Directory Domains**
### **🔹 What is an Active Directory Domain?**
A **domain** in AD is a **group of networked devices and users** managed centrally under a **Domain Controller (DC)**.

**Key Features of an AD Domain:**
✔ **Single sign-on (SSO)** – Users authenticate once to access multiple resources  
✔ **Centralized management** – Policies and configurations applied to all users  
✔ **Hierarchical structure** – Organizes users, groups, and computers  

### **🔹 Active Directory Objects**
AD consists of multiple **objects**, each playing a unique role.

| **Object** | **Description** |
|------------|----------------|
| **User** | Represents an individual user account |
| **Group** | Collection of users for applying policies/permissions |
| **Computer** | Workstations & servers managed in the domain |
| **Organizational Unit (OU)** | Logical grouping of objects for management |
| **Domain Controller (DC)** | The server that manages AD operations |

---

## **3. Components of an Active Directory Domain**
### **🔹 Key AD Components**
| **Component**  | **Description** |
|---------------|----------------|
| **Domain Controllers (DCs)** | Servers that authenticate users & manage AD |
| **Global Catalog** | Stores a **read-only** copy of all AD objects for fast searches |
| **Group Policy Objects (GPOs)** | Define security policies, user settings, and system configurations |
| **Kerberos Authentication** | Secure authentication protocol used in AD |
| **LDAP (Lightweight Directory Access Protocol)** | Protocol used to query AD for directory information |

### **🔹 Active Directory Database (NTDS.dit)**
- The **AD database** is stored in **NTDS.dit** on a Domain Controller
- Contains **user credentials, group policies, and domain objects**
- Can be **exploited** using attacks like **DCSync, Pass-the-Hash, and Golden Ticket attacks**

---

## **4. Understanding Active Directory Forests and Domain Trusts**
### **🔹 What is an AD Forest?**
A **forest** is the **highest level** of an AD structure and consists of **multiple domains**. It provides:
✔ **A security boundary** for an organization  
✔ **Global Catalog** to locate objects across domains  
✔ **Trust relationships** between domains  

### **🔹 Domain Trusts in AD**
Trusts allow **users from one domain** to access **resources in another domain**.

| **Trust Type** | **Description** |
|--------------|----------------|
| **One-Way Trust** | Only one domain trusts the other |
| **Two-Way Trust** | Both domains trust each other |
| **Transitive Trust** | Trust extends to connected domains |
| **Non-Transitive Trust** | Limited to two domains only |

### **🔹 AD Forest Models**
| **Model** | **Use Case** |
|-----------|------------|
| **Single Forest, Single Domain** | Small organizations with simple needs |
| **Single Forest, Multiple Domains** | Larger enterprises with different departments |
| **Multiple Forests** | Used when multiple companies merge |

---

## **5. Summary**
✔ **Active Directory** is a critical component of corporate IT  
✔ **Domains** organize and manage users, computers, and security policies  
✔ **Domain Controllers (DCs)** handle authentication and directory services  
✔ **Forests** and **Trusts** allow **cross-domain collaboration**  

💡 **Next Steps:**  
- Explore **Active Directory Security**  
- Learn **AD enumeration techniques** (LDAP queries, BloodHound, PowerView)  
- Practice **AD attacks & defenses** (Pass-the-Hash, Kerberoasting, NTDS extraction)

---
# **2. Introduction to Windows Domains and Active Directory (AD)**

## **1. The Challenge of Growing Networks**
Imagine managing a **small business network** with **five computers** and **five employees**:
✔ You can manually configure **each computer separately**  
✔ You create **user accounts** directly on each computer  
✔ You fix **issues on-site** without much trouble  

### **🔹 What Happens When the Business Grows?**
Now imagine your business expands to **157 computers and 320 users** across **four offices**:
- Manually managing user accounts becomes **impractical**
- Enforcing **security policies** on each computer is inefficient
- Providing **on-site support** for all users is no longer possible

💡 **Solution:** Implement a **Windows Domain** with **Active Directory (AD).**  

---

## **2. What is a Windows Domain?**
A **Windows Domain** is a **group of users and computers** managed centrally under a **Domain Controller (DC)** using **Active Directory (AD).**

✔ **Centralized Management:** All **user accounts, computers, and security settings** are managed from one place.  
✔ **Domain Controller (DC):** A server running **Active Directory services** that handles authentication and policies.  

### **🔹 Key Benefits of a Windows Domain**
| **Feature** | **Description** |
|------------|----------------|
| **Centralized Identity Management** | Users can log into **any computer** in the domain using the same credentials. |
| **Security Policies** | Security settings can be enforced **across all computers** via Group Policy. |
| **Scalability** | Easily manage **hundreds or thousands** of users. |
| **Remote Management** | Administrators can manage users, computers, and policies **remotely**. |

---

## **3. Real-World Example of Active Directory**
Chances are you've **already interacted with AD** at **school, university, or work**:

✔ **Single Login Across Campus**  
- You receive a **username and password** that works on **all school/university computers**  
- No need to create a separate account on each machine  

✔ **Restricted Access to Settings**  
- AD enforces **security policies** (e.g., preventing students from accessing **Control Panel** or **Command Prompt**)  
- Users **cannot install unauthorized software** or change critical settings  

---

## **4. How Authentication Works in a Windows Domain**
When a user logs into a **domain computer**:
1️⃣ The computer **forwards the login request** to the **Domain Controller (DC)**  
2️⃣ The **DC checks credentials** against the **Active Directory database**  
3️⃣ If credentials are **valid**, the user is **granted access**  
4️⃣ Security **policies are applied** (e.g., **password policies, software restrictions**)  

---

## **5. Summary**
✔ **Windows Domains** allow centralized management of **users, computers, and security policies**  
✔ **Active Directory (AD)** provides **authentication and access control**  
✔ **Domain Controllers (DCs)** handle login requests and apply security settings  
✔ **Group Policies** enforce **restrictions and security configurations**  

💡 **Next Steps:**  
- Learn about **Active Directory Components** (OUs, GPOs, Trusts)  
- Explore **Common AD Attacks & Defenses**  
- Practice **Windows Domain Administration**

---
# **3. Active Directory Domain Service (AD DS) Overview**

## **1. What is AD DS?**
Active Directory Domain Services (**AD DS**) is the **core component** of a **Windows Domain** that acts as a **centralized directory** for managing all **users, groups, machines, printers, shares**, and other network objects.

🔹 **Key Features of AD DS**
- Stores information about **users, computers, and resources**  
- Allows **centralized authentication** across the network  
- Provides **Group Policy** to enforce security settings  
- Supports **security groups** to control access to resources  

---

## **2. Key Objects in Active Directory**
### **🔹 Users**
- **Users are security principals** (i.e., they can be authenticated and granted permissions).  
- Two main types of **user accounts**:  
  ✔ **People** – Represents employees, students, etc.  
  ✔ **Services** – Used by **applications** like **IIS, MSSQL**, etc.  
- Users **authenticate** with the **Domain Controller (DC)** for access.  

### **🔹 Machines**
- Each **computer** that joins the **Active Directory Domain** gets a **machine object**.  
- **Machine accounts**:
  ✔ Act as security principals (like user accounts).  
  ✔ Have **automatic password rotation** (typically **120 random characters**).  
  ✔ Follow a naming scheme: **MachineName$ (e.g., `DC01$`).  

### **🔹 Security Groups**
- **Groups** help manage **permissions efficiently** by assigning privileges to **multiple users or computers** at once.  
- **Security groups are security principals**, meaning they can own permissions to files, folders, and resources.  
- **Groups can contain**:
  ✔ Users  
  ✔ Machines  
  ✔ Other groups  

---

## **3. Common Default Security Groups**
| **Security Group**   | **Description** |
|----------------------|----------------|
| **Domain Admins**    | Full administrative access over the entire domain. |
| **Server Operators** | Can administer **Domain Controllers** but **cannot modify admin groups**. |
| **Backup Operators** | Can access **all files**, even if permissions would normally prevent it (used for backup purposes). |
| **Account Operators** | Can **create and modify** accounts within the domain. |
| **Domain Users**     | Includes **all users** in the domain. |
| **Domain Computers** | Includes **all computers** joined to the domain. |
| **Domain Controllers** | Includes **all Domain Controllers** in the network. |

📌 **For a full list of default security groups, check the [Microsoft documentation](https://docs.microsoft.com).**

---

## **4. Managing AD Objects: Active Directory Users and Computers (ADUC)**
### **🔹 What is ADUC?**
**Active Directory Users and Computers (ADUC)** is the graphical tool used to manage **users, groups, and machines** in an AD environment.

To open ADUC, log into the **Domain Controller (DC)** and run:  
```cmd
dsa.msc
````

### **🔹 Organizational Units (OUs)**

- **OUs are containers** used to **organize users, computers, and groups**.
- They **mirror business structure** (e.g., IT, HR, Sales).
- **Users can only belong to one OU at a time**.
- OUs allow **Group Policy Objects (GPOs)** to apply settings to users/computers.

📌 **Example OU structure:**

```
THM (Root OU)
├── IT
├── Management
├── Marketing
└── Sales
```

📌 **You can create a custom OU:**  
Right-click the **THM OU** → **New** → **Organizational Unit** → Name it **Students**.

---

## **5. Default AD Containers**

|**Container**|**Purpose**|
|---|---|
|**Builtin**|Default security groups for all Windows hosts.|
|**Computers**|New **machines** that join the domain **are placed here by default**.|
|**Domain Controllers**|Stores **all DCs in the domain**.|
|**Users**|Contains **default users and groups**.|
|**Managed Service Accounts**|Holds **service accounts** used by applications.|

---

## **6. Security Groups vs. Organizational Units (OUs)**

|**Feature**|**Security Groups**|**Organizational Units (OUs)**|
|---|---|---|
|**Purpose**|Grant **permissions to resources**.|Apply **policies** to users/computers.|
|**Users in Multiple?**|Yes, a user can be in **multiple groups**.|No, a user **belongs to only one OU**.|
|**Use Case**|**File & printer access, application permissions**.|**Applying security policies, login scripts**.|

---

## **7. Summary**

✔ **AD DS** is the backbone of a **Windows Domain** and manages **users, computers, and security policies**.  
✔ **Users & machines** are security principals that can authenticate and be assigned permissions.  
✔ **Security Groups** provide **access control** across network resources.  
✔ **OUs** organize objects and apply **Group Policy** settings.  
✔ **Active Directory Users and Computers (ADUC)** is used to **manage objects** in a Windows Domain.

💡 **Next Steps:**

- Learn about **Group Policy Objects (GPOs)** to enforce **security settings**.
- Explore **Active Directory Trusts** for multi-domain environments.
- Understand **Active Directory attack techniques** and **defenses**.

---
# **4. Active Directory OU & User Management**

## **1. Deleting Extra OUs and Users**
### **🔹 Identifying Extra OUs**
- Compare the **existing AD OUs** with the **organizational chart**.
- Identify **OUs** that do not match the **business structure**.

### **🔹 Deleting an Organizational Unit (OU)**
1. Open **Active Directory Users and Computers (ADUC)**.
2. **Enable Advanced Features**:
   - Click on **View** → **Advanced Features**.
3. Right-click the **OU to be deleted** → **Properties**.
4. Navigate to the **Object** tab.
5. **Uncheck** `Protect object from accidental deletion`.
6. Click **OK** and **delete** the OU.
7. Confirm the deletion (all **users, groups, and child OUs** inside the OU will be deleted).

### **🔹 Creating & Deleting Users**
- Check if **existing users** match the **organizational chart**.
- **To delete a user**:
  1. Right-click the user account.
  2. Select **Delete** and confirm.

- **To create a new user**:
  1. Right-click the target **OU** → **New** → **User**.
  2. Fill in:
     - **First Name**
     - **Last Name**
     - **User logon name** (e.g., `jdoe@thm.local`).
  3. Set an **initial password** and ensure:
     - `[✔] User must change password at next logon` is checked.
  4. Click **Finish**.

---

## **2. Delegating Control**
### **🔹 What is Delegation?**
- **Delegation** allows non-administrative users to **manage specific tasks** in AD.
- Common delegation tasks:
  ✔ Resetting passwords  
  ✔ Unlocking user accounts  
  ✔ Managing group memberships  

### **🔹 Delegating Password Resets to IT Support (Phillip)**
1. Open **Active Directory Users and Computers**.
2. Navigate to the **Sales OU**.
3. **Right-click** the OU → **Delegate Control**.
4. In the **Delegation Wizard**, add:
   - Type `"phillip"` and click **Check Names**.
   - Click **OK**.
5. Select **"Reset user passwords and force password change at next logon"**.
6. Click **Next** → **Finish**.

📌 **Repeat the process** for:
- **Marketing OU**
- **Management OU**

---

## **3. Resetting a User’s Password via PowerShell**
### **🔹 Logging in as Phillip via RDP**
1. Open **Remote Desktop Connection (RDP)**.
2. Enter:
```

THM\phillip

````
3. Use **Phillip's credentials** to log in.

### **🔹 Reset Sophie’s Password**
Once logged in as Phillip, open **PowerShell** and use the following command:

```powershell
Set-ADAccountPassword -Identity sophie -NewPassword (ConvertTo-SecureString "NewP@ssw0rd!" -AsPlainText -Force)
````

### **🔹 Force Password Change at Next Logon**

To ensure Sophie **resets her password** upon the next login:

```powershell
Set-ADUser -Identity sophie -ChangePasswordAtLogon $true
```

---

## **4. Summary**

✔ **Deleted unnecessary OUs** and removed outdated users.  
✔ **Created new users** to match the **business structure**.  
✔ **Delegated password reset privileges** to **Phillip**.  
✔ **Used PowerShell** to reset **Sophie’s password** and force a reset at next login.

💡 **Next Steps:**

- Explore **Group Policy Objects (GPOs)** to enforce domain-wide security settings.
- Learn **AD auditing** to track changes in the domain.
- Investigate **Privileged Access Management (PAM)** for secure delegation.

---
# **5. Organizing Machines in Active Directory**

## **1. Understanding Default Machine Placement**
- By default, **all non-DC machines** that join an **Active Directory domain** are placed in the **"Computers" container**.
- This is **not ideal** since:
  - **Workstations** (regular user machines) need **different policies** than **servers**.
  - **Servers** may require **stricter security policies**.
  - **Domain Controllers (DCs)** already have their own **OU** (`Domain Controllers`).

## **2. Creating Organizational Units (OUs)**
We will create two **new OUs** to separate **Workstations** and **Servers**:
- **Workstations OU** → Holds all **PCs and laptops** used by regular users.
- **Servers OU** → Holds all **server machines** in the domain.

### **🔹 Steps to Create OUs**
1. **Open Active Directory Users and Computers (ADUC)**.
2. Navigate to the **thm.local** domain container.
3. **Right-click** `thm.local` → **New** → **Organizational Unit**.
4. Name the first **OU**: `Workstations`.
5. Repeat step **3-4** and create another **OU**: `Servers`.

Now, your **OU structure** should look like this:

```
thm.local │ ├── Domain Controllers ├── Workstations 👈 New └── Servers 👈 New
```

---

## **3. Moving Machines to the Correct OUs**
Now that we have the **Workstations** and **Servers** OUs, we need to **move the devices** from the `Computers` container.

### **🔹 Moving Workstations**
6. Open **Active Directory Users and Computers**.
7. Expand `Computers` → Identify **PCs and Laptops**.
8. **Right-click** each **workstation** → **Move**.
9. Select **Workstations** OU → Click **OK**.

### **🔹 Moving Servers**
10. Identify **servers** inside the `Computers` container.
11. **Right-click** each **server** → **Move**.
12. Select **Servers** OU → Click **OK**.

After moving the machines, the **Computers container** should now be **empty**, and devices will be correctly categorized.

---

## **4. Why is This Important?**
- **Better policy enforcement**: We can apply **Group Policy Objects (GPOs)** to enforce **different security rules** for Workstations and Servers.
- **Easier administration**: It helps **IT teams** quickly locate and manage devices.
- **Security enhancement**: Reduces the risk of **workstations being compromised** and affecting servers.
- **Scalability**: As more machines join the domain, they can be easily **categorized** into their respective OUs.

---

## **5. Next Steps**
✔ **Created Workstations and Servers OUs.**  
✔ **Moved machines into the correct OUs.** 

---
# **6. Implementing Group Policy Objects (GPOs) in Active Directory**

## **1. Introduction to Group Policy Objects (GPOs)**
Group Policy Objects (**GPOs**) allow administrators to configure and enforce settings on users and computers in an Active Directory (AD) environment. 

### **🔹 GPO Key Concepts**
- **GPOs apply settings to**:
  - **Users** (User Configuration).
  - **Computers** (Computer Configuration).
- **Linked to OUs**: GPOs are applied to **Organizational Units (OUs)**.
- **Inherited Settings**: Child OUs inherit policies from their parent OUs.
- **Security Filtering**: GPOs can be filtered to apply only to specific users/groups.

---

## **2. Accessing Group Policy Management**
1. **Open Group Policy Management** from the Start Menu.
2. The tool displays:
   - **OU Hierarchy**.
   - **Existing GPOs** linked to OUs.

### **🔹 Default GPOs**
- **Default Domain Policy**: Applied to all objects in the domain.
- **Default Domain Controllers Policy**: Applied only to Domain Controllers.

---

## **3. Editing a GPO**
1. **Right-click a GPO** → **Edit**.
2. The Group Policy Editor opens.
3. Navigate to:
   - **Computer Configuration** → Policies → Windows Settings → Security Settings.
   - **User Configuration** → Policies → Administrative Templates.

---

## **4. Creating and Applying New GPOs**
We need to implement **two new GPOs**:

### **🔹 GPO 1: Restrict Control Panel Access**
- **Goal**: Block access to the **Control Panel** for all users **except IT**.
- **Steps**:
  1. **Create a new GPO**: `Restrict Control Panel Access`.
  2. **Edit the GPO**:
     - Navigate to:
       ```
       User Configuration → Policies → Administrative Templates → Control Panel
       ```
     - Enable:
       ```
       Prohibit Access to Control Panel and PC settings
       ```
  3. **Link the GPO to OUs**:
     - Drag and link to:
       - **Marketing OU**
       - **Management OU**
       - **Sales OU**
  4. **Effect**:
     - Users in these OUs **cannot access the Control Panel**.
     - IT users retain access.

---

### **🔹 GPO 2: Auto Lock Screen**
- **Goal**: Lock workstations and servers after **5 minutes** of inactivity.
- **Steps**:
  1. **Create a new GPO**: `Auto Lock Screen`.
  2. **Edit the GPO**:
     - Navigate to:
       ```
       Computer Configuration → Policies → Windows Settings → Security Settings → Local Policies → Security Options
       ```
     - Configure:
       ```
       Interactive logon: Machine inactivity limit → 300 seconds (5 minutes)
       ```
  3. **Link the GPO**:
     - **Apply to the entire domain (thm.local)**.
  4. **Effect**:
     - All **workstations and servers** will automatically lock after **5 minutes**.

---

## **5. Verifying the GPOs**
4. **Test Restricted Control Panel Access**
   - Log in as `THM\Mark` (Sales department).
   - Try opening **Control Panel** → **Access Denied**.

5. **Test Auto Lock Screen**
   - Log in to a workstation.
   - Leave it idle for **5 minutes**.
   - The session should **lock automatically**.

---

## **6. Forcing GPO Updates**
By default, **GPO changes take up to 2 hours** to propagate. To apply them immediately:

```powershell
gpupdate /force
````

- Run on the affected machine.
- Ensures all GPO settings take effect **immediately**.

---

## **7. Summary**

✔ **Created and applied GPOs for security enforcement.**  
✔ **Restricted Control Panel access for non-IT users.**  
✔ **Implemented automatic screen lock for all workstations/servers.**  
✔ **Verified that the policies work as expected.**  
✔ **Used `gpupdate /force` to immediately apply changes.**

---
# **7. Windows Authentication Protocols: Kerberos and NetNTLM**

## **1. Introduction**
Windows domains rely on authentication protocols to verify users and services. Two primary authentication protocols exist:

1. **Kerberos** (Default in modern Windows versions).
2. **NetNTLM** (Legacy protocol, still present for compatibility).

Understanding these protocols is crucial for security, administration, and penetration testing.

---

## **2. Kerberos Authentication**
Kerberos is a **ticket-based authentication protocol** that allows users to authenticate securely across a network without repeatedly sending their passwords.

### **🔹 Kerberos Authentication Workflow**
1. **User Requests a Ticket Granting Ticket (TGT)**
   - The user sends their **username** and a **timestamp**, encrypted using a key derived from their **password hash**, to the **Key Distribution Center (KDC)** (which resides on the Domain Controller).
   - The KDC validates the request and responds with:
     - **TGT (Ticket Granting Ticket)** (Encrypted using the `krbtgt` account's password hash).
     - **Session Key** (Used for future authentication requests).

2. **User Requests a Ticket Granting Service (TGS)**
   - When the user wants to access a **network service** (e.g., file share, database, website), they:
     - Send the **TGT**, a **timestamp**, and the **Service Principal Name (SPN)** to the KDC.
     - The KDC responds with:
       - **TGS (Service-Specific Ticket)** (Encrypted with the service’s account password hash).
       - **Service Session Key**.

3. **User Authenticates to the Service**
   - The **TGS** is presented to the service.
   - The service decrypts the **TGS** using its password hash and validates the **Service Session Key**.
   - If valid, the user is **granted access** to the service.

### **🔹 Key Security Considerations**
- The **krbtgt account** is critical; if compromised, attackers can forge tickets (**Golden Ticket Attack**).
- Kerberos authentication prevents password exposure over the network.

---

## **3. NetNTLM Authentication (Legacy)**
NetNTLM is a **challenge-response** authentication protocol that does not use tickets.

### **🔹 NetNTLM Authentication Workflow**
4. **Client Requests Authentication**
   - The client (user) sends an authentication request to a server.

5. **Server Sends a Challenge**
   - The server generates a **random challenge** (nonce) and sends it to the client.

6. **Client Responds to the Challenge**
   - The client encrypts the challenge using their **NTLM password hash** and sends it back.

7. **Server Forwards to the Domain Controller**
   - The server does not verify the response itself.
   - It forwards the challenge-response pair to the **Domain Controller**.

8. **Domain Controller Verifies the Response**
   - The DC **calculates the expected response** using the stored password hash.
   - If the **calculated response** matches the one from the client, authentication **succeeds**.

9. **Server Grants or Denies Access**
   - The server receives the authentication result from the DC and grants or denies access.

### **🔹 Key Security Considerations**
- **No Password Transmission**: Only challenge-response data is sent, but:
- **Susceptible to Relay Attacks**: Attackers can intercept and relay authentication responses (**NTLM Relay Attacks**).
- **Weak to Cracking**: Captured **NetNTLMv2 hashes** can be brute-forced using tools like **John the Ripper** or **Hashcat**.

---

## **4. Comparing Kerberos vs. NetNTLM**
| Feature          | **Kerberos** | **NetNTLM** |
|----------------|------------|------------|
| **Type** | Ticket-based | Challenge-response |
| **Password Sent Over Network?** | ❌ No | ❌ No |
| **Authentication Process** | Uses **TGT and TGS** tickets | Uses **challenge-response** |
| **Security Strength** | ✅ Stronger | ❌ Weaker (Relay attacks possible) |
| **Offline Hash Cracking Risk** | ❌ No (unless TGT is stolen) | ✅ Yes (Hashes can be brute-forced) |
| **Relay Attack Risk** | ❌ Low | ✅ High |
| **Default in Windows Domains?** | ✅ Yes | ❌ No (Legacy, used for compatibility) |

---

## **5. Summary**
✔ **Kerberos** is the **default authentication** method in modern Windows domains. It relies on **ticket-based authentication** to ensure secure user verification.  
✔ **NetNTLM** is **legacy**, **challenge-response** based, and susceptible to **relay attacks** and **offline cracking**.  
✔ **Kerberos is more secure** because it prevents password exposure and supports mutual authentication.  
✔ **NetNTLM should be disabled where possible** to reduce security risks.

---
# **8. Active Directory: Trees, Forests, and Trust Relationships**

## **1. Expanding Beyond a Single Domain**
As companies grow, a **single domain** may not be enough. With expansion comes new challenges, such as:
- Different regulations requiring separate **Group Policies (GPOs)**.
- Multiple IT teams needing **independent administration** over different resources.
- **Security segmentation** to prevent unauthorized access.

Active Directory (AD) provides **Trees and Forests** to manage multiple domains efficiently.

---

## **2. Trees: Structuring Multiple Domains Under One Namespace**
A **Tree** in AD consists of multiple domains that **share the same namespace**.  
For example, if a company expands internationally, it can structure domains as follows:

```

Root Domain: thm.local ├── UK Branch: uk.thm.local ├── US Branch: us.thm.local

```

### **🔹 Benefits of a Tree**
- **Autonomous Management**: Each domain has its own **Domain Controllers (DCs)** and administrators.
- **Granular Security**: UK admins can **only manage UK users** and resources.
- **Independent GPOs**: Each domain has its **own policies** for compliance.

### **🔹 Enterprise Admins vs. Domain Admins**
| **Group**          | **Scope** |
|--------------------|----------|
| **Enterprise Admins** | Can manage **all** domains in the enterprise. |
| **Domain Admins** | Can manage **only their specific domain** (e.g., UK Admins manage `uk.thm.local`). |

---

## **3. Forests: Managing Multiple Domain Trees**
A **Forest** is a collection of **multiple domain trees** with **different namespaces**.  
For example, after acquiring another company (MHT Inc.), the **new domain tree** may look like:

```

Forest: Active Directory Enterprise ├── Tree 1: thm.local │ ├── uk.thm.local │ ├── us.thm.local │ ├── Tree 2: mht.local │ ├── asia.mht.local │ ├── eu.mht.local

```

### **🔹 Benefits of a Forest**
- **Independent Trees**: Each company **retains its domain structure** but can still communicate.
- **Shared Security Policies**: Some policies can apply across the entire forest.
- **Resource Sharing via Trust Relationships**.

---

## **4. Trust Relationships: Enabling Cross-Domain Access**
By default, **domains within the same tree or forest do NOT automatically share resources**.  
To allow controlled access across domains, **Trust Relationships** must be established.

### **🔹 Types of Trust Relationships**
| **Trust Type**      | **Description** |
|---------------------|----------------|
| **One-Way Trust**  | Domain A **trusts** Domain B, but **B does not trust A**. (Users in B can access A's resources, but not vice versa.) |
| **Two-Way Trust**  | Domains **mutually trust each other**, allowing users from both domains to access shared resources. |

#### **🔸 Example of One-Way Trust**
```

Domain A → (Trusts) → Domain B Result: Users in **Domain B** can access **Domain A's** resources.

```

#### **🔸 Example of Two-Way Trust**
```

Domain A ↔ Domain B (Mutual Trust) Result: Users in both domains **can access each other's resources**.

```

### **🔹 Trust Direction vs. Access Direction**
- **Trust is given** → Access is **granted to the trusted domain**.
- Example:
  - If **thm.local trusts mht.local**, then **MHT users can access THM resources**.
  - But **THM users cannot access MHT resources unless a reciprocal trust exists**.

---

## **5. Summary**
✔ **Trees** allow multiple domains to share the same **namespace** (e.g., `uk.thm.local`, `us.thm.local`).  
✔ **Forests** allow multiple domain trees with **different namespaces** (e.g., `thm.local` and `mht.local`).  
✔ **Trust Relationships** enable **controlled access** between different domains.  
✔ **One-Way Trusts** allow **limited access**, while **Two-Way Trusts** allow **mutual access**.

---
