# **1. Networks: An Overview**

Networks are simply **connections between things**. For example, your friendship circle is a network where everyone is connected through shared interests, hobbies, skills, and other commonalities.

## **Networks in Everyday Life**

Networks exist in various aspects of life, such as:

- **Public Transportation Systems**: A city's buses, trains, and subways form a network.
- **Infrastructure**: The national power grid that delivers electricity to homes and businesses.
- **Social Connections**: Meeting and greeting your neighbors creates a local social network.
- **Postal Systems**: Networks that enable the delivery of letters and parcels.

## **Computing Networks**

In computing, **networking** follows the same principle but applies to **technological devices**. For example, your phone is part of a network because it connects to other devices and services to access information.

### **Key Points About Computing Networks:**
- Networks can range from **2 devices** to **billions of devices**.
- Devices in a network include:
  - Personal devices (laptops, phones, tablets).
  - Infrastructure devices (security cameras, traffic lights).
  - Industrial systems (farming equipment, weather sensors).

### **Importance of Networks in Modern Life**
Networks are deeply integrated into our daily lives. Examples include:
- Gathering weather data.
- Delivering electricity to homes.
- Managing traffic systems (e.g., determining right-of-way at intersections).

Because networks are so pervasive, understanding **networking** is a **critical concept in cybersecurity**.

---

### **Example: A Simple Network**

Consider the diagram below, where **Alice**, **Bob**, and **Jim** form a network. We'll explore this concept further later on.

![[NetworkingOverview.png]]

# **2. The Internet: A Giant Network**

Now that we've learned what a network is and how it is defined in computing (devices connected), let's explore **the Internet**.

---

## **What is the Internet?**

The Internet is one **giant network** that consists of many, many smaller networks within itself. To understand this better, let's revisit our earlier example with Alice, Bob, and Jim.

---

![[Internet.png]]

### **Alice's Expanded Network**

Imagine that Alice made new friends named **Zayn** and **Toby**, whom she wants to introduce to Bob and Jim. However, there's a problem: **Alice is the only one who speaks the same language as Zayn and Toby**. This means Alice must act as the **messenger** between the two groups.

Because Alice can speak both languages, she enables communication between Zayn, Toby, Bob, and Jim — forming a **new, expanded network**.

---

## **The History of the Internet**

### **ARPANET: The First Iteration**
- The first iteration of the Internet began with the **ARPANET** project in the late 1960s.
- Funded by the **United States Defense Department**, ARPANET was the first documented network in action.

### **The Birth of the Modern Internet**
- In **1989**, **Tim Berners-Lee** invented the **World Wide Web (WWW)**.
- This marked the beginning of the Internet as we know it today — a **repository for storing and sharing information**.

---

## **The Internet as a Network of Networks**

The Internet is essentially a **much larger version** of Alice's network of friends. Here's how it works:

- The Internet is made up of **many small networks** joined together.
  - These small networks are called **private networks**.
  - The networks that connect these small networks are called **public networks** — or the **Internet** itself.

![[Internet2.png]]

---

### **Types of Networks**
To recap, a network can be one of two types:
1. **Private Network**: A smaller, localized network (e.g., a home or office network).
2. **Public Network**: A larger network that connects private networks (e.g., the Internet).

---

# **3. Device Identification on Networks**

To communicate and maintain order, devices must be **identifiable** on a network. Without identification, it’s impossible to know who or what you’re communicating with.

---

## **How Devices Are Identified**

Devices on a network are similar to humans in that they have **two primary means of identification**:

1. **Name**: A changeable identifier (e.g., a device name).
2. **Fingerprint**: A unique, unchangeable identifier (e.g., a MAC address).

For devices, these identifiers are:
- **IP Address**: A changeable identifier.
- **MAC Address**: A unique, unchangeable identifier (similar to a serial number).

---

## **IP Addresses**

### **What is an IP Address?**
- An **IP (Internet Protocol) address** is used to identify a device on a network for a period of time.
- IP addresses can be reassigned to different devices, but they cannot be active simultaneously on the same network.

### **Structure of an IP Address**
- An IP address is a set of numbers divided into **four octets** (e.g., `192.168.1.1`).
- Each octet is a value between 0 and 255, and the combination of these values forms the device’s IP address.
- IP addressing and subnetting are techniques used to calculate and assign these addresses.

![[ID.png]]

### **Types of IP Addresses**
- **Private IP Address**: Used to identify a device within a **private network** (e.g., a home or office network).
- **Public IP Address**: Used to identify a device on the **Internet**.

#### **Example: Private vs. Public IP Addresses**
| Device Name       | Private IP Address | Public IP Address |
|-------------------|--------------------|-------------------|
| DESKTOP-KJE57FD   | 192.168.1.77       | 86.157.52.21      |
| CMNatic-PC        | 192.168.1.74       | 86.157.52.21      |

![[ID2.png]]

- Devices on the same private network can communicate using their **private IP addresses**.
- When communicating over the Internet, devices use their **public IP address**, which is assigned by the **Internet Service Provider (ISP)**.

![[ID3.png]]

---

### **IPv4 vs. IPv6**
- **IPv4**:
  - Uses a 32-bit addressing scheme (`2^32` addresses ≈ 4.29 billion).
  - Faces a shortage of available addresses due to the growing number of connected devices.
- **IPv6**:
  - Uses a 128-bit addressing scheme (`2^128` addresses ≈ 340 trillion+).
  - Solves the address shortage issue and introduces more efficient methodologies.

![[ID4.png]]

---

## **MAC Addresses**

### **What is a MAC Address?**
- A **MAC (Media Access Control) address** is a **unique identifier** assigned to a device’s **network interface** at the factory.
- It is a **12-character hexadecimal number**, separated by colons (e.g., `a4:c3:f0:85:ac:2d`).
  - The first six characters represent the **manufacturer**.
  - The last six characters are a **unique identifier** for the device.

![[ID5.png]]

### **MAC Address Spoofing**
- MAC addresses can be **spoofed** (faked), where a device pretends to have another device’s MAC address.
- This can bypass poorly implemented security systems that rely on MAC addresses for trust.
- Example: A firewall allowing communication based on a trusted MAC address could be tricked by a spoofed address.

---

### **Use Cases for MAC Addresses**
- **Public Wi-Fi Networks**: Cafes, hotels, and coffee shops often use MAC address control for their guest Wi-Fi.
  - They may offer better services (e.g., faster connections) for a fee, tied to a specific device’s MAC address.

---
# **4. Ping: A Fundamental Network Tool**

Ping is one of the most essential tools for diagnosing and testing network connections. It uses **ICMP (Internet Control Message Protocol)** packets to determine the performance and reliability of a connection between devices.

---

## **How Ping Works**

- Ping sends **ICMP echo request packets** to a target device.
- The target device responds with **ICMP echo reply packets**.
- The time taken for these packets to travel between devices is measured, providing insights into the connection's performance.

---

### **Key Uses of Ping**
1. **Check Connectivity**: Determine if a device or resource is reachable on a network.
2. **Measure Latency**: Calculate the time taken for packets to travel between devices.
3. **Test Reliability**: Assess the stability of a connection by monitoring packet loss.

---

## **Using Ping**

Ping is pre-installed on most operating systems, including **Linux** and **Windows**. The basic syntax for using ping is:

```bash
ping <IP address or website URL>
```

---

### **Example: Pinging a Device**
In the example below, we ping a device with the private IP address `192.168.1.254`:

```bash
ping 192.168.1.254
```

![[ping.png]]

#### **Output Interpretation**
- **Packets Sent**: 6 ICMP packets were sent.
- **Packets Received**: All 6 packets were received.
- **Average Latency**: The average round-trip time was **4.16 milliseconds**.

---

### **Practical Applications**
- **Home Networks**: Ping devices on your local network to troubleshoot connectivity issues.
- **Websites**: Ping a website’s URL to check if it’s reachable and measure response times.

---

## **ICMP: The Protocol Behind Ping**

- **ICMP (Internet Control Message Protocol)** is a network layer protocol used for diagnostic and error-reporting purposes.
- It is essential for tools like ping, which rely on ICMP packets to test connectivity and measure performance.

---

### **ICMP Packet Types**
1. **Echo Request**: Sent by the source device to test connectivity.
2. **Echo Reply**: Sent by the target device in response to an echo request.

---

## **Summary**
- Ping is a simple yet powerful tool for testing network connections.
- It uses ICMP packets to measure latency, check connectivity, and assess reliability.
- Ping is widely available and easy to use, making it a go-to tool for network troubleshooting.
