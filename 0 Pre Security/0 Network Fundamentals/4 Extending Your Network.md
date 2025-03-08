# **1. Port Forwarding**

Port forwarding is a crucial technique for enabling **applications and services** (e.g., web servers) to be accessible over the **Internet**. Without port forwarding, these services are only available to devices within the same local network (intranet).

---

## **How Port Forwarding Works**

### **Local Network Example**
- A server with the IP address `192.168.1.10` runs a **webserver on port 80**.
- Only devices within the same local network (e.g., two other computers) can access this webserver.

### **Enabling Public Access**
- To make the webserver accessible to the **public Internet**, **port forwarding** must be configured on the network's router.
- Port forwarding allows external devices to access the webserver using the **public IP address** of the network (e.g., `82.62.51.70`).

---

## **Port Forwarding vs. Firewalls**

- **Port Forwarding**: Opens specific ports to allow external traffic to reach a device on the local network.
- **Firewalls**: Determine whether traffic is allowed to pass through these ports, even if they are open via port forwarding.

---

## **Configuring Port Forwarding**

Port forwarding is configured on the **router** of a network. The steps typically involve:
1. Accessing the router's configuration interface.
2. Specifying the **internal IP address** of the device (e.g., `192.168.1.10`).
3. Defining the **port number** to forward (e.g., port 80 for a webserver).
4. Assigning the **external port** (if different from the internal port).

---

## **Example: Port Forwarding in Action**

1. A webserver runs on `192.168.1.10:80` within a local network.
2. Port forwarding is configured on the router to forward traffic from the public IP `82.62.51.70:80` to `192.168.1.10:80`.
3. External devices can now access the webserver by navigating to `http://82.62.51.70`.

---

## **Summary**
- **Port forwarding** enables external access to services running on a local network.
- It is configured on the **router** and maps external traffic to specific devices and ports.
- Unlike **firewalls**, which control traffic flow, port forwarding simply opens ports for communication.

---

# **2. Firewalls**

A **firewall** is a network device responsible for **controlling traffic** entering and exiting a network. Think of it as **border security** for a network. Firewalls determine whether traffic is allowed or denied based on specific rules and criteria.

---

## **How Firewalls Work**

Firewalls inspect traffic and make decisions based on factors such as:
- **Source of Traffic**: Is the traffic coming from a trusted or blocked network?
- **Destination of Traffic**: Is the traffic going to a permitted or restricted network?
- **Port**: Is the traffic destined for an allowed port (e.g., port 80 for HTTP)?
- **Protocol**: Is the traffic using an allowed protocol (e.g., TCP, UDP)?

---

## **Types of Firewalls**

Firewalls can be categorized into two primary types:

| **Type**       | **Description**                                                                 |
|-----------------|---------------------------------------------------------------------------------|
| **Stateful**    | - Analyzes the **entire connection** rather than individual packets.            |
|                | - Dynamically determines behavior based on the connection state.                |
|                | - Consumes more resources but provides better security.                         |
|                | - Example: Blocks an entire device if the connection is deemed malicious.       |
| **Stateless**   | - Uses **static rules** to evaluate individual packets.                         |
|                | - Consumes fewer resources but is less flexible.                               |
|                | - Effective only if traffic matches predefined rules.                           |
|                | - Example: Useful for handling large amounts of traffic (e.g., DDoS attacks).   |

---

## **Firewall Categories**

Firewalls come in various forms, including:
1. **Hardware Firewalls**: Dedicated devices used in large networks (e.g., businesses).
2. **Software Firewalls**: Applications like **Snort** or firewalls built into operating systems.
3. **Residential Firewalls**: Found in home routers to protect personal networks.

---

## **Summary**
- Firewalls act as **gatekeepers** for network traffic, allowing or denying traffic based on rules.
- They inspect packets and connections to ensure security.
- Firewalls can be **stateful** (dynamic, resource-intensive) or **stateless** (static, resource-efficient).
- They are essential for protecting networks from unauthorized access and malicious traffic.

---
# **3. Virtual Private Network (VPN)**

A **Virtual Private Network (VPN)** is a technology that allows devices on separate networks to communicate securely by creating a **dedicated path** (or tunnel) over the Internet. Devices connected within this tunnel form their own **private network**.

---

## **How VPNs Work**

### **Creating a Secure Tunnel**
- A VPN establishes an **encrypted connection** between devices across different networks.
- This tunnel ensures that data transmitted between devices is **secure** and **private**, protecting it from interception.

### **Example: Connecting Offices**
- Consider three networks:
  1. **Network #1 (Office #1)**
  2. **Network #2 (Office #2)**
  3. **Network #3 (Devices connected via VPN)**
- Devices on **Network #3** are part of both **Network #1** and **Network #2** but also form a **private network** (Network #3) that only VPN-connected devices can access.
- This setup allows offices in different locations to share resources securely.

---

## **Benefits of VPNs**

| **Benefit**                              | **Description**                                                                 |
|------------------------------------------|---------------------------------------------------------------------------------|
| **Connects Geographically Separate Networks** | Enables businesses with multiple offices to access shared resources (e.g., servers, infrastructure). |
| **Provides Privacy**                     | Uses **encryption** to protect data, making it unreadable to unauthorized parties. This is especially useful on public Wi-Fi networks, where no encryption is provided by the network itself. |
| **Ensures Anonymity**                    | Protects user identity and activity from ISPs and intermediaries. Journalists and activists often rely on VPNs to safely report on global issues in countries where freedom of speech is restricted. |
| **Enhances Security**                    | Securely connects users to resources (e.g., TryHackMe machines) without exposing them to the public Internet. This prevents ISPs from flagging activity as suspicious and ensures compliance with terms of service. |

---

## **VPN Technologies**

### **1. PPP (Point-to-Point Protocol)**
- Used by **PPTP** for authentication and data encryption.
- Requires a **private key** and **public certificate** to establish a connection.
- **Limitation**: Cannot leave a network on its own (non-routable).

### **2. PPTP (Point-to-Point Tunneling Protocol)**
- Allows PPP data to travel across networks.
- **Advantages**:
  - Easy to set up.
  - Supported by most devices.
- **Disadvantages**:
  - Weak encryption compared to alternatives.

### **3. IPSec (Internet Protocol Security)**
- Encrypts data using the existing **IP framework**.
- **Advantages**:
  - Strong encryption.
  - Supported on many devices.
- **Disadvantages**:
  - Difficult to set up compared to other VPN technologies.

---

## **Summary**
- VPNs create **secure, encrypted tunnels** between devices on separate networks, enabling private communication.
- They provide **privacy**, **anonymity**, and **security**, making them essential for businesses, journalists, and individuals.
- Common VPN technologies include **PPP**, **PPTP**, and **IPSec**, each with its own strengths and weaknesses.

---

# **4. LAN Networking Devices**
## **What is a Router?**

A **router** is a dedicated networking device that connects networks and passes data between them. It operates at **Layer 3** of the OSI model and uses **routing** to determine the best path for data delivery.

---

## **How Routers Work**

### **Routing**
- Routing is the process of determining the most efficient path for data to travel between networks.
- Routers use **routing protocols** to decide the optimal path based on factors such as:
  - **Shortest Path**: The path with the fewest hops.
  - **Reliability**: The most stable and consistent path.
  - **Medium Speed**: The path with the fastest connection (e.g., fiber vs. copper).

### **Configuration**
- Routers often feature an **interactive interface** (e.g., a web-based dashboard or console) for configuring rules such as:
  - **Port Forwarding**
  - **Firewalling**
  - **Routing Protocols**

---

## **Example: Routing in Action**

In the diagram below, **Computer A** and **Computer B** are connected via two routers. The routers determine the most optimal path for data to travel based on the factors mentioned above.+

![[router.png]]

---

# **What is a Switch?**

A **switch** is a dedicated networking device that connects multiple devices within a network. Switches can operate at **Layer 2** or **Layer 3** of the OSI model, but not both simultaneously.

---

## **Layer 2 Switches**
- **Function**: Forward **frames** (not packets) to connected devices using their **MAC addresses**.
- **Responsibility**: Ensure frames are sent to the correct device.
- **Example**: In the diagram below, a Layer 2 switch forwards frames to devices based on their MAC addresses.

![[swich.svg]]

---

## **Layer 3 Switches**
- **Function**: Combine the capabilities of **Layer 2 switches** and **routers**.
  - Forward frames to devices using MAC addresses.
  - Route **packets** to other devices using **IP addresses**.
- **Example**: In the diagram below, a Layer 3 switch routes packets between two IP addresses (`192.168.1.1` and `192.168.2.1`).

![[vlan.svg]]


---

## **VLANs (Virtual Local Area Networks)**

### **What is a VLAN?**
- A **VLAN** is a technology that virtually splits devices within a network into separate groups.
- Devices in different VLANs can share resources (e.g., an Internet connection) but are treated as separate networks.

### **Benefits of VLANs**
- **Security**: Devices in different VLANs cannot communicate with each other unless explicitly allowed.
- **Efficiency**: Reduces unnecessary traffic and improves network performance.

### **Example: VLAN in Action**
- In the diagram below, the **Sales Department** and **Accounting Department** are connected to the same switch but are placed in separate VLANs.
  - Both departments can access the Internet.
  - They cannot communicate with each other, ensuring security and segregation.

![[vlan.svg]]

---

## **Summary**
- **Routers** connect networks and determine the best path for data delivery using routing protocols.
- **Switches** connect devices within a network and can operate at **Layer 2** (MAC addresses) or **Layer 3** (IP addresses).
- **VLANs** provide network segmentation, improving security and efficiency by isolating devices into virtual groups.

---
