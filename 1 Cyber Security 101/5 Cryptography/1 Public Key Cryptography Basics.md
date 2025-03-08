# 🔐 **1. Authentication, Integrity, and Confidentiality in Cryptography**

## **📌 Understanding Cybersecurity Concepts**
To ensure secure communication, cryptography provides solutions for the following key security requirements:

1. **Authentication** 🆔 – Confirming the identity of the entity you are communicating with.
2. **Authenticity** ✅ – Verifying that the received message truly comes from the claimed sender.
3. **Integrity** 🔄 – Ensuring that the message has not been altered in transit.
4. **Confidentiality** 🔏 – Preventing unauthorized access to the message.

These security principles are crucial in both real-world and cyber communications.

---

## **🔑 The Challenge of Secure Key Exchange**
### **Symmetric Encryption vs. Asymmetric Encryption**
- **Symmetric Encryption** is efficient but requires both parties to share a secret key.
- **Asymmetric Encryption** (Public-Key Cryptography) uses two keys: a **public key** for encryption and a **private key** for decryption.

A major challenge in symmetric encryption is **securely exchanging the key** over an insecure channel without attackers intercepting it.

---

## **📦 Secure Key Exchange: A Real-World Analogy**
Imagine you need to send a **secret code** to a friend, but you don’t want anyone else to see it.

1. Your friend sends you a **lock** that only they can open with their key.
2. You place the **secret code** inside a box and lock it with their **lock**.
3. You send the **locked box** to your friend.
4. Your friend unlocks the box with their **key** and reads the **secret code**.

| **Analogy**       | **Cryptographic System**                 |
|-------------------|----------------------------------------|
| Secret Code      | Symmetric Encryption Cipher and Key    |
| Lock            | Public Key                              |
| Lock’s Key      | Private Key                             |

### **🔐 How This Works in Cryptography**
1. The **server** (your friend) has a **public key** (lock) and a **private key** (lock’s key).
2. The **client** (you) uses the **server’s public key** to encrypt a **randomly generated symmetric key**.
3. The **server** uses its **private key** to decrypt the received message and retrieve the symmetric key.
4. The **client and server** now securely share the symmetric key for fast encryption.

By using **asymmetric encryption** only once to exchange a symmetric key, we ensure security without significantly impacting speed.

---

## **🌍 Real-World Cryptographic Applications**
In the digital world, this method is used for:
- **HTTPS (SSL/TLS)** 🔒 – Secure communication between web browsers and servers.
- **SSH (Secure Shell)** 🖥️ – Securely connecting to remote machines.
- **PGP (Pretty Good Privacy)** 📧 – Secure email encryption.
- **Cryptographic Certificates** 🏆 – Ensuring authenticity of websites and software.

In reality, **digital certificates and signatures** are used to verify identities before establishing secure connections, ensuring we are communicating with legitimate entities.

---

## **🔑 Summary**
| **Security Property** | **Definition** |
|----------------------|----------------|
| **Authentication** 🆔 | Confirming the identity of a party. |
| **Authenticity** ✅ | Ensuring a message comes from the intended sender. |
| **Integrity** 🔄 | Preventing message tampering or alteration. |
| **Confidentiality** 🔏 | Keeping data private from unauthorized users. |

💡 **Next Step:** Understanding **Digital Signatures & Certificates** to verify identities online!

---
# 🔑 **2. RSA: Public-Key Cryptography**

RSA is a widely used **public-key encryption algorithm** that ensures **secure data transmission** over **insecure channels** where adversaries might eavesdrop. It is based on the difficulty of **factoring large numbers**.

---

## **📌 Why is RSA Secure?**
The security of RSA relies on the fact that:
- **Multiplying two large prime numbers** is easy.
- **Factorizing a large number** (i.e., breaking it down into its original prime factors) is extremely difficult.

For example:
- Multiplication:  
  \[
  113 \times 127 = 14351
  \]
- Factoring **14351** back into **113** and **127** is much harder.
- Modern RSA implementations use **prime numbers** that are **hundreds of digits long**.

### **🔢 Example with Larger Numbers**
- **Prime 1 (p)** = 982451653031  
- **Prime 2 (q)** = 169743212279  
- **Product (n)** = **166764499494295486767649**  
  - Multiplying these primes is easy for computers.
  - **Factorizing** **166764499494295486767649** is infeasible without advanced cryptanalysis.

---

## **📌 How RSA Works (Step-by-Step Example)**
RSA encryption and decryption rely on **modular arithmetic** and the **Euler totient function**.

1️⃣ **Key Generation**
- Select **two large prime numbers**:
  - \( p = 157 \)
  - \( q = 199 \)
- Compute \( n \) (modulus):
  - \( n = p \times q = 31243 \)
- Compute **Euler’s Totient Function** \( ϕ(n) \):
  - \( ϕ(n) = (p-1) \times (q-1) = (157-1) \times (199-1) = 30888 \)
- Choose **public exponent \( e \)** such that it is **relatively prime to \( ϕ(n) \)**:
  - \( e = 163 \)
- Compute **private exponent \( d \)** such that:
  - \( e \times d \equiv 1 \ (\text{mod} \ ϕ(n)) \)
  - \( d = 379 \)
- **Public Key** = \( (n, e) = (31243, 163) \)  
- **Private Key** = \( (n, d) = (31243, 379) \)  

2️⃣ **Encryption**
- **Message** \( x = 13 \)
- Compute ciphertext:
  - \( y = x^e \mod n \)
  - \( y = 13^{163} \mod 31243 = 16341 \)

3️⃣ **Decryption**
- Compute plaintext:
  - \( x = y^d \mod n \)
  - \( x = 16341^{379} \mod 31243 = 13 \)  
- The original message \( x = 13 \) is recovered!

---

## **📌 RSA in CTF Challenges**
RSA frequently appears in **Capture The Flag (CTF)** challenges, often requiring:
- Calculating missing variables.
- Factoring \( n \) to find \( p \) and \( q \).
- Cracking weak encryption configurations.

### **🔢 Key RSA Variables**
| Variable | Definition |
|----------|------------|
| **p, q** | Large prime numbers |
| **n** | Product of \( p \times q \) |
| **e** | Public exponent (commonly 3, 65537) |
| **d** | Private exponent |
| **m** | Plaintext (original message) |
| **c** | Ciphertext (encrypted message) |

### **🛠️ Useful Tools for RSA in CTFs**
- **RsaCtfTool** – Automates breaking weak RSA configurations.
- **rsatool** – Generates and analyzes RSA key pairs.

🔎 **Pro Tip:** If \( n \) is small or **e** is low (like **3**), you might be able to **factorize n** or **decrypt messages without the private key**!

---

## **🔑 Summary**
| **Step**        | **Operation** |
|----------------|--------------|
| **Key Generation** 🔑 | Choose **p, q**, compute \( n, ϕ(n) \), pick \( e, d \) |
| **Encryption** 🔒 | \( y = x^e \mod n \) |
| **Decryption** 🔓 | \( x = y^d \mod n \) |
| **Security** 🛡️ | Based on the **difficulty of prime factorization** |

RSA is used in **secure communications**, **digital signatures**, and **authentication** but should be replaced with more modern cryptosystems for stronger security.

🚀 **Next Step:** Exploring **practical RSA attacks in CTFs**!

---
# 🔑 **3. Diffie-Hellman Key Exchange**

One of the **biggest challenges** in symmetric encryption is **securely sharing the secret key**. The **Diffie-Hellman Key Exchange** provides a solution by allowing two parties to **establish a shared secret over an insecure channel** **without transmitting** the actual key.

---

## **📌 Why is Key Exchange Important?**
Imagine sending a **password-protected document** to a business partner. The **main problem** is securely sharing the **password** (key) without an adversary intercepting it.

### **💡 Solution: Diffie-Hellman Key Exchange**
Diffie-Hellman enables **two parties (e.g., Alice and Bob)** to **independently generate a shared secret** without ever sending the secret itself. This shared secret can then be used for **symmetric encryption** in further communication.

---

## **📌 How Diffie-Hellman Works**
**Key Concepts:**
- **Publicly agreed values**:  
  - A **large prime number** \( p \)
  - A **generator** \( g \) where \( 0 < g < p \)
- **Private values**:  
  - Each party picks a **random private key** that remains secret.
- **Public keys**:  
  - Each party computes a **public key** using their private key.
- **Key exchange & shared secret**:
  - Each party combines their private key with the received public key to compute the **same shared secret**.

### **🔢 Step-by-Step Example**
💡 *Note: The numbers below are simplified for understanding; real implementations use much larger values.*

1️⃣ **Public Agreement**  
   - Alice and Bob publicly agree on:
     - \( p = 29 \) (a **large prime number**)
     - \( g = 3 \) (a **generator**)
   - These values are **publicly known**.

2️⃣ **Generate Private Keys**  
   - Alice selects **a = 13** (kept private).
   - Bob selects **b = 15** (kept private).

3️⃣ **Compute Public Keys**  
   - Alice computes:  
     \[
     A = g^a \mod p = 3^{13} \mod 29 = 19
     \]
   - Bob computes:  
     \[
     B = g^b \mod p = 3^{15} \mod 29 = 26
     \]
   - These **public keys** (A = 19, B = 26) are **exchanged** over the network.

4️⃣ **Compute Shared Secret**  
   - **Alice computes** using Bob’s public key:  
     \[
     S = B^a \mod p = 26^{13} \mod 29 = 10
     \]
   - **Bob computes** using Alice’s public key:  
     \[
     S = A^b \mod p = 19^{15} \mod 29 = 10
     \]
   - Both **Alice and Bob derive the same shared secret key** **S = 10**.

🎉 **Now, Alice and Bob share a symmetric encryption key without sending it directly!** 🎉

---

## **📌 Security of Diffie-Hellman**
The security of Diffie-Hellman relies on the **Discrete Logarithm Problem**:
- Given \( g, p, \) and \( g^a \mod p \), computing \( a \) (the private key) is **computationally infeasible** with large enough values.
- Real implementations use **very large prime numbers** (e.g., **2048-bit** or higher) to ensure security.

### **🚨 Man-in-the-Middle (MITM) Attack**
Diffie-Hellman **alone does not provide authentication**. An attacker could intercept and **impersonate** Alice and Bob, performing two separate key exchanges.

🛡️ **Solution:** Use **RSA digital signatures** to authenticate each party.

---

## **📌 Diffie-Hellman vs. RSA**
| Feature          | Diffie-Hellman 🔄 | RSA 🔐 |
|-----------------|----------------|------|
| Purpose         | **Key Exchange** | **Authentication & Encryption** |
| Security Basis  | **Discrete Log Problem** | **Factoring Large Primes** |
| Speed          | **Faster** for key agreement | **Slower** for encryption/decryption |
| Common Usage    | **TLS, VPNs, SSH** | **Digital Signatures, Certificates** |

---

## **📌 Summary**
| **Step**        | **Operation** |
|----------------|--------------|
| **Public Agreement** 🌍 | Agree on prime \( p \) and generator \( g \) |
| **Private Keys** 🔐 | Each party chooses a secret number |
| **Public Keys** 📤 | Each party computes & exchanges a public key |
| **Shared Secret** 🔑 | Compute the **same secret key** using exchanged values |
| **Encryption** 🔒 | Use the **shared key** for **symmetric encryption** |

Diffie-Hellman is widely used in **TLS, VPNs, SSH, and secure messaging**. 🚀

---
# 🔑 **4. SSH Authentication: Server & Client**

Secure Shell (**SSH**) is a widely used protocol for **secure remote login and file transfer**. It ensures **confidentiality and integrity** over an insecure network. SSH authentication can occur using **passwords** or **SSH key pairs**, with **key-based authentication** being the more secure method.

---

## **📌 Authenticating the Server**
Before connecting to a remote machine via SSH, your client must **verify the identity of the server**.

### **⚠️ SSH Server Fingerprint Warning**
When connecting to a new server for the first time, you may see a **warning** like this:

```bash
The authenticity of host '192.168.1.10 (192.168.1.10)' can't be established.
ED25519 key fingerprint is SHA256:xxxyyyzzz.
Are you sure you want to continue connecting (yes/no)?
````

This means:

- Your SSH client **does not recognize the server’s fingerprint**.
- It asks if you want to **trust this server** and **store its public key**.

🔹 **If you accept**: The key is stored in `~/.ssh/known_hosts`, and future connections won’t show this warning.  
🔹 **If the fingerprint changes later**: SSH will warn you, which may indicate a **Man-in-the-Middle (MitM) attack**.

---

## **📌 Authenticating the Client**

After verifying the server, you must prove **your identity**.  
SSH supports:

- **Password Authentication** 🔑 (_less secure_)
- **SSH Key-Based Authentication** 🔐 (_recommended_)

### **🛠 Generating SSH Key Pairs**

Instead of using a password, SSH clients can authenticate using **public and private key pairs**.

#### **🔹 Generate an SSH Key Pair**

To generate an **SSH key pair**, use:

```bash
ssh-keygen -t ed25519 -C "your_email@example.com"
```

- `-t ed25519` → Uses **Ed25519** (stronger and shorter than RSA)
- `-C "your_email@example.com"` → Adds a comment to identify the key

You'll see output like:

```bash
Generating public/private ed25519 key pair.
Enter file in which to save the key (/home/user/.ssh/id_ed25519): [Press Enter]
Enter passphrase (empty for no passphrase): ********
```

The key pair is saved as:

- **`id_ed25519.pub`** → **Public key** (safe to share)
- **`id_ed25519`** → **Private key** (MUST be kept secret!)

---

## **📌 Securing the SSH Private Key**

🚨 **Your private key should NEVER be shared!**  
Think of it as a **password**—anyone with your private key can log in **without needing a password**.

To enhance security:

- **Encrypt your private key** with a strong **passphrase**.
- **Restrict permissions** to prevent unauthorized access:
    
    ```bash
    chmod 600 ~/.ssh/id_ed25519
    ```
    

---

## **📌 Setting Up SSH Key Authentication**

Once your key pair is generated, **copy the public key to the remote machine**.

#### **🔹 Using `ssh-copy-id` (Recommended)**

Run the following command:

```bash
ssh-copy-id -i ~/.ssh/id_ed25519.pub user@remote_host
```

This adds your public key to the **`~/.ssh/authorized_keys`** file on the remote machine.

#### **🔹 Manually Adding the Key**

If `ssh-copy-id` is unavailable, manually append the key:

```bash
cat ~/.ssh/id_ed25519.pub | ssh user@remote_host "mkdir -p ~/.ssh && cat >> ~/.ssh/authorized_keys"
```

---

## **📌 Logging in Using SSH Keys**

Once set up, you can log in without a password:

```bash
ssh -i ~/.ssh/id_ed25519 user@remote_host
```

If your private key is **encrypted**, you will be prompted for the **passphrase**.

---

## **📌 SSH Key Storage on the Remote Host**

On the remote machine, SSH keys are stored in:

- **`~/.ssh/authorized_keys`** → Holds a list of **trusted public keys**.
- **`~/.ssh/known_hosts`** → Stores **trusted server fingerprints**.
- **`~/.ssh/config`** → Can be used to **define shortcuts for SSH connections**.

---

## **📌 Upgrading a Reverse Shell via SSH**

During **penetration testing**, you might get a **basic shell** on a compromised machine.  
Instead of dealing with **unstable reverse shells**, use SSH for a **fully interactive** shell.

#### **🔹 Steps to Upgrade a Shell**

1️⃣ **Generate an SSH key on your attacking machine**:

```bash
ssh-keygen -t ed25519 -f my_key
```

2️⃣ **Copy the public key to the target machine**:

```bash
echo "PUBLIC_KEY_HERE" >> ~/.ssh/authorized_keys
```

3️⃣ **Use SSH to log in with the key**:

```bash
ssh -i my_key user@target_machine
```

🎉 Now you have a **stable, fully interactive shell** with **tab completion, history, and no accidental disconnects!** 🚀

---

## **📌 Summary**

|**Feature**|**Description**|
|---|---|
|**Server Authentication**|SSH verifies the **server fingerprint** before connecting.|
|**Client Authentication**|Users can authenticate using **passwords** or **SSH keys**.|
|**SSH Key Pairs**|**Public key** (safe to share) & **Private key** (keep secret).|
|**Copying Public Key**|`ssh-copy-id user@remote_host` or manually add to `authorized_keys`.|
|**SSH Config Files**|`~/.ssh/authorized_keys` stores **approved keys** for login.|
|**Upgrading Reverse Shells**|Place your **public key** in `authorized_keys` to log in via SSH.|

🔐 **Using SSH keys is the most secure and convenient way to authenticate!** 🔐

---
# 📜 **5. Digital Signatures & Certificates**

## **🔑 What is a Digital Signature?**
A **digital signature** is a cryptographic method to:
- **Verify authenticity** → Ensure the document or message comes from the claimed sender.
- **Ensure integrity** → Confirm that the content has not been modified.
- **Provide non-repudiation** → The sender cannot deny signing the document.

### **📝 Analogy to the Physical World**
In the **physical world**, you use a **handwritten signature** to sign contracts, authorize transactions, or acknowledge receipts.  
In the **digital world**, digital signatures **serve the same purpose** but with added security.

### **📌 How Does a Digital Signature Work?**
Digital signatures use **asymmetric encryption** (public-private key pairs).  
Here’s the **signing process**:

1️⃣ **Hash the Document**  
   - A **hash function** (e.g., SHA-256) is applied to the document.
   - This creates a **fixed-length fingerprint** (digest) of the document.

2️⃣ **Encrypt the Hash with the Private Key**  
   - The hash is **encrypted** using the **private key** of the sender.
   - This **encrypted hash** is the **digital signature**.

3️⃣ **Attach the Signature to the Document**  
   - The signed hash is **sent along with the document**.

### **🔍 How is a Digital Signature Verified?**
When the recipient receives the document:
1️⃣ **Hash the Received Document**  
   - The recipient **applies the same hash function** to the document.

2️⃣ **Decrypt the Signature Using the Public Key**  
   - The recipient decrypts the **digital signature** using the **sender’s public key**.

3️⃣ **Compare Both Hashes**  
   - If both hashes **match**, the document is **authentic and unchanged**.
   - If the hashes **don’t match**, the document has been **tampered with**.

📌 **Key takeaway**: Only the sender’s **private key** can generate a valid signature, and anyone with the sender’s **public key** can verify it.

---

## **🔏 Certificates: Verifying Identities**
A **digital certificate** is a special document that **binds a public key to an entity**, such as:
- A **person** (e.g., a government-issued ID).
- A **company** (e.g., verifying an online business).
- A **website** (e.g., HTTPS certificates for secure browsing).

### **📌 What’s Inside a Digital Certificate?**
A **certificate** typically contains:
✅ The **public key** of the entity.  
✅ The **owner's name or domain name**.  
✅ The **Certificate Authority (CA) signature**.  
✅ The **certificate’s expiration date**.  

### **📜 The Chain of Trust**
Certificates rely on a **trust hierarchy**.  
A **Certificate Authority (CA)** is a trusted organization that **issues digital certificates**.

🔹 **Root CA** → A top-level authority (trusted by web browsers).  
🔹 **Intermediate CA** → Issues certificates on behalf of the Root CA.  
🔹 **End-Entity Certificate** → Issued to websites (e.g., `tryhackme.com`).  

### **🔒 How HTTPS Uses Digital Certificates**
1️⃣ A website **sends its certificate** to your browser.  
2️⃣ Your browser **checks if a trusted CA signed the certificate**.  
3️⃣ If the CA is trusted, the browser **verifies the server's identity**.  
4️⃣ A **secure TLS connection is established**.

🔹 **Paid vs. Free Certificates**
- **Paid Certificates**: Issued by **commercial CAs** (e.g., Digicert, Sectigo).
- **Free Certificates**: **Let’s Encrypt** provides free HTTPS certificates.

---

## **📌 Summary**
| **Concept**       | **Explanation** |
|-------------------|----------------|
| **Digital Signature** | Ensures **authenticity**, **integrity**, and **non-repudiation**. |
| **Signing Process** | The **hash** of a document is **encrypted with a private key**. |
| **Verification** | The **public key** is used to **decrypt and verify** the signature. |
| **Digital Certificates** | **Bind a public key to an identity** (e.g., websites, companies). |
| **Certificate Authority (CA)** | A trusted entity that **issues and verifies** certificates. |
| **HTTPS & Certificates** | Websites use **TLS certificates** to prove their identity to browsers. |

📌 **Key Takeaway**: Digital signatures and certificates ensure **secure, authenticated** communications in the digital world. 🔒

---
# 🛡️**6. PGP & GPG: Pretty Good Privacy**

## **🔑 What is PGP?**
PGP (**Pretty Good Privacy**) is a software tool used for **encrypting, decrypting, and digitally signing** data to ensure secure communication.

🔹 **Use Cases**:
- **Email encryption** → Securely send and receive messages.
- **File encryption** → Protect sensitive files.
- **Digital signatures** → Verify the integrity and authenticity of documents.

### **🔓 GPG: The Open-Source Alternative**
GPG (**Gnu Privacy Guard**, also called **GnuPG**) is an **open-source** implementation of the **OpenPGP standard**. It provides **PGP-compatible encryption** for secure communication.

📌 **PGP vs. GPG**

| Feature  | PGP | GPG |
|----------|------|------|
| License  | Proprietary | Open-source |
| Standard | PGP | OpenPGP |
| Usage    | Email & File Encryption | Email, Files, & Code Signing |

---

## **📌 How Does PGP/GPG Work?**
PGP uses **asymmetric encryption** (**public & private keys**) to:
- **Encrypt messages** (Confidentiality)
- **Digitally sign messages** (Authentication & Integrity)

### **📜 Practical Example**
🔹 **1️⃣ Key Generation**  
To use GPG, first generate a key pair:
```bash
gpg --full-generate-key
````

You will be prompted to:

- Choose the **purpose** → Signing, Encrypting, or Both.
- Select the **cryptographic algorithm** (e.g., RSA).
- Choose the **key validity period** (expiry).
- Provide **identity details** (Name, Email, and Comment).

🔹 **2️⃣ Export the Public Key** Once the key is generated, **share your public key** so others can send you encrypted messages:

```bash
gpg --export -a "Your Name" > public_key.asc
```

- The `-a` flag outputs in ASCII format for easy sharing.
- Share `public_key.asc` with your contacts.

🔹 **3️⃣ Encrypt a Message** A sender can encrypt a file using **your public key**:

```bash
gpg --encrypt --recipient "Your Name" secret_file.txt
```

This generates an encrypted file: `secret_file.txt.gpg`

🔹 **4️⃣ Decrypt a Message** When you receive an encrypted message, **use your private key to decrypt**:

```bash
gpg --decrypt secret_file.txt.gpg
```

If the key is **protected with a passphrase**, you must enter it.

🔹 **5️⃣ Digitally Sign a File** To ensure the authenticity of a message, **sign it with your private key**:

```bash
gpg --sign document.txt
```

This generates a **signed** file: `document.txt.gpg`

🔹 **6️⃣ Verify a Digital Signature** To verify the authenticity of a signed file:

```bash
gpg --verify document.txt.gpg
```

If the signature is **valid**, it confirms the document **has not been tampered with**.

---

## **🔍 Cracking PGP Keys in CTFs**

In **Capture The Flag (CTF)** competitions, you may encounter **protected GPG keys**.  
If a GPG private key is protected with a **passphrase**, you can **attempt to crack it** using:

```bash
gpg2john private.key > hash.txt
john --wordlist=/path/to/wordlist.txt hash.txt
```

- **`gpg2john`** extracts the hash from the GPG private key.
- **`john` (John the Ripper)** attempts to brute-force the passphrase.

---

## **🔄 Importing & Backing Up GPG Keys**

To keep access to encrypted data, always **back up your keys**.

🔹 **Export your private key** (keep it safe!):

```bash
gpg --export-secret-keys -a "Your Name" > private_key.asc
```

🔹 **Import your key on a new device**:

```bash
gpg --import private_key.asc
```

---

## **📌 Summary**

|**Command**|**Description**|
|---|---|
|`gpg --full-generate-key`|Generate a new key pair|
|`gpg --export -a "Your Name" > public_key.asc`|Export a public key|
|`gpg --import public_key.asc`|Import a public key|
|`gpg --encrypt --recipient "User" file.txt`|Encrypt a file|
|`gpg --decrypt file.txt.gpg`|Decrypt a file|
|`gpg --sign document.txt`|Digitally sign a file|
|`gpg --verify document.txt.gpg`|Verify a digital signature|
|`gpg --export-secret-keys -a "Your Name" > private_key.asc`|Backup a private key|

📌 **Key Takeaway**: PGP/GPG **encrypts emails, files, and messages** while also enabling **digital signatures** to verify authenticity. 🔒

---
