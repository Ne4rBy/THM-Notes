---
tags:
  - LAN
  - Topologies
  - Subnetting
  - ARP
  - DHCP
---

# **1. Local Area Network (LAN) Topologies**

Over the years, various network designs have been experimented with and implemented. In networking, the term **"topology"** refers to the design or layout of a network. Below, we’ll discuss the advantages and disadvantages of common LAN topologies.

---

## **Star Topology**

### **Overview**
- Devices are individually connected to a **central networking device** (e.g., a switch or hub).
- This is the **most common topology** today due to its reliability and scalability, despite higher costs.

![[startopo.png]]

### **How It Works**
- Data sent to any device passes through the central device.

### **Advantages**
- **Scalability**: Easy to add more devices as the network grows.
- **Reliability**: Reduced risk of failure compared to other topologies.

### **Disadvantages**
- **Cost**: Requires more cabling and dedicated networking equipment.
- **Maintenance**: Increased maintenance and troubleshooting complexity as the network scales.
- **Single Point of Failure**: If the central device fails, the entire network is affected.

---

## **Bus Topology**

### **Overview**
- Devices are connected to a **single backbone cable**.
- Similar to a tree branch, where devices (leaves) stem from the cable.

![[bustopo.png]]

### **Advantages**
- **Cost-Effective**: Requires less cabling and no dedicated networking equipment.
- **Easy Setup**: Simple to install and configure.

### **Disadvantages**
- **Bottlenecks**: Prone to slowdowns as all data travels along the same cable.
- **Troubleshooting**: Difficult to identify faults due to shared data paths.
- **Single Point of Failure**: If the backbone cable breaks, the entire network fails.

---

## **Ring Topology**

### **Overview**
- Devices are connected in a **loop**, forming a ring.
- Data travels in one direction around the loop until it reaches the destination.
![[ringtopo.png]]

### **How It Works**
- Devices forward data only if they don’t have their own data to send.
- If a device has data to send, it prioritizes its own data before forwarding others’.

### **Advantages**
- **Efficient Troubleshooting**: Easy to identify faults due to the unidirectional flow.
- **Reduced Bottlenecks**: Less network traffic compared to bus topologies.

### **Disadvantages**
- **Inefficient Data Travel**: Data may pass through multiple devices before reaching its destination.
- **Single Point of Failure**: A broken cable or device can disrupt the entire network.

---

## **What is a Switch?**

### **Overview**
- A **switch** is a dedicated networking device that aggregates multiple devices (e.g., computers, printers) using Ethernet.
- Commonly used in larger networks like businesses or schools.
![[switch.png]]

### **Key Features**
- **Ports**: Switches come with varying numbers of ports (e.g., 4, 8, 16, 24, 32, 64).
- **Efficiency**: Unlike hubs, switches send data only to the intended device, reducing network traffic.

### **Redundancy**
- Switches can be connected to other switches or routers to increase network reliability.
- Multiple paths for data ensure no downtime, though performance may slightly decrease.

---

## **What is a Router?**

### **Overview**
- A **router** connects networks and passes data between them using **routing**.
- Routing involves creating paths for data to travel across interconnected networks.

![[router.png]]

### **Key Features**
- **Path Selection**: Routers determine the best path for data to reach its destination.
- **Redundancy**: Routers can use multiple paths to ensure data delivery, even if one path fails.

---

## **Summary**
- **Star Topology**: Reliable and scalable but costly and maintenance-intensive.
- **Bus Topology**: Cost-effective but prone to bottlenecks and single points of failure.
- **Ring Topology**: Efficient troubleshooting but inefficient data travel and single points of failure.
- **Switches**: Efficiently connect multiple devices and reduce network traffic.
- **Routers**: Connect networks and ensure data delivery through routing.

----
# **2. Subnetting: Dividing Networks**

As we’ve discussed, networks come in all shapes and sizes, from small to large. **Subnetting** is the process of dividing a network into smaller, more manageable subnetworks. Think of it like slicing a cake: there’s only so much cake to go around, and subnetting ensures everyone gets their fair share.

---

## **Why Subnetting is Necessary**

In real-world scenarios, such as businesses, different departments (e.g., Accounting, Finance, Human Resources) need their own dedicated network segments. Subnetting allows network administrators to categorize and assign specific parts of a network to reflect these needs.

![[departaments.png]]

---

## **How Subnetting Works**

Subnetting is achieved by splitting the number of **hosts** (devices) that can fit within a network. This is represented by a number called a **subnet mask**.

### **IP Address and Subnet Mask**
- An **IP address** is made up of four octets (e.g., `192.168.1.1`).
- A **subnet mask** is also represented as four bytes (32 bits), ranging from `0` to `255` (e.g., `255.255.255.0`).

---

## **Uses of IP Addresses in Subnets**

Subnets use IP addresses in three primary ways:

| **Type**          | **Purpose**                                                                 | **Explanation**                                                                 | **Example**       |
|--------------------|-----------------------------------------------------------------------------|---------------------------------------------------------------------------------|-------------------|
| **Network Address** | Identifies the start of the network and its existence.                      | For example, a device with the IP `192.168.1.100` is on the network `192.168.1.0`. | `192.168.1.0`     |
| **Host Address**    | Identifies a specific device on the subnet.                                 | For example, a device may have the IP `192.168.1.1`.                            | `192.168.1.100`   |
| **Default Gateway** | A special address for sending data to devices outside the subnet.           | Usually the first or last host address in the network (e.g., `.1` or `.254`).   | `192.168.1.254`   |

---

## **Subnetting in Practice**

### **Small Networks (e.g., Home Networks)**
- Typically use **one subnet** since there’s rarely a need for more than 254 connected devices.

### **Large Networks (e.g., Businesses)**
- Require **multiple subnets** to accommodate many devices (e.g., PCs, printers, cameras, sensors).

---

## **Benefits of Subnetting**

Subnetting provides several advantages, including:

1. **Efficiency**: Optimizes network performance by reducing congestion.
2. **Security**: Isolates sensitive data and devices from unauthorized access.
3. **Full Control**: Allows administrators to manage network traffic and resources effectively.

---

### **Example: Café Network**
A typical café might have two separate networks:
4. **Employee Network**: For cash registers, employee devices, and internal systems.
5. **Public Hotspot**: For customers to access the internet.

Subnetting allows these two networks to operate independently while still being connected to larger networks like the internet.

---

## **Summary**
- Subnetting divides a network into smaller, more manageable subnetworks.
- It is essential for organizing devices, improving efficiency, and enhancing security.
- Subnetting is particularly useful in large networks, such as businesses, where multiple departments and devices need dedicated segments.

---
# **3. Address Resolution Protocol (ARP)**

As previously discussed, devices on a network have two identifiers: a **MAC address** and an **IP address**. The **Address Resolution Protocol (ARP)** is the technology that allows devices to associate their MAC address with an IP address on the network.

---

## **What is ARP?**

ARP enables devices to identify and communicate with each other by mapping **IP addresses** to **MAC addresses**. Each device maintains a log (called an **ARP cache**) of the MAC addresses associated with other devices on the network.

---

## **How ARP Works**

### **ARP Cache**
- Every device on a network has a **cache** (a ledger) that stores the mappings of IP addresses to MAC addresses.
- This cache is used to quickly retrieve the MAC address of a device when needed.

### **ARP Messages**
ARP uses two types of messages to map IP addresses to MAC addresses:
1. **ARP Request**:
   - A device sends a **broadcast message** to the entire network, asking, "Who has this IP address?"
   - This message is received by all devices on the network.
2. **ARP Reply**:
   - Only the device that owns the requested IP address responds with its **MAC address**.
   - The requesting device stores this mapping in its **ARP cache** for future use.

![[arp.png]]

---

### **Example: ARP in Action**
1. **Device A** wants to communicate with **Device B** but only knows its IP address.
2. **Device A** sends an **ARP Request** to the network, asking, "Who has this IP address?"
3. **Device B** responds with an **ARP Reply**, providing its MAC address.
4. **Device A** stores the IP-to-MAC mapping in its ARP cache and uses it for communication.

---

## **Why ARP is Important**
- ARP is essential for **device communication** on a network.
- It ensures that devices can find each other’s **physical identifiers (MAC addresses)** using their **logical identifiers (IP addresses)**.
- ARP helps reduce network traffic by storing mappings in the ARP cache, avoiding repeated requests.

---

## **Summary**
- ARP maps **IP addresses** to **MAC addresses** for device communication.
- It uses **ARP Requests** and **ARP Replies** to discover and store these mappings.
- The **ARP cache** on each device stores these mappings for efficient future communication.

---
# **4. Dynamic Host Configuration Protocol (DHCP)**

Devices on a network require an **IP address** to communicate. These addresses can be assigned **manually** (static assignment) or **automatically** using the **Dynamic Host Configuration Protocol (DHCP)**. DHCP is the most common method for assigning IP addresses dynamically.

---

## **What is DHCP?**

DHCP is a protocol that automates the process of assigning **IP addresses**, ensuring devices can communicate efficiently without requiring manual configuration. When a device joins a network, it can request an IP address from a **DHCP server**, which then provides it with the necessary network information.

---

## **How DHCP Works**

### **DHCP Lease Process**

When a device connects to a network, it follows a four-step process to obtain an IP address from a **DHCP server**:

1. **DHCP Discover**:
    
    - The device sends a **broadcast message** across the network, asking if any DHCP servers are available.
        
2. **DHCP Offer**:
    
    - The DHCP server responds with an available IP address and other network configuration details (e.g., subnet mask, default gateway, DNS server).
        
3. **DHCP Request**:
    
    - The device replies to the DHCP server, indicating it accepts the offered IP address.
        
4. **DHCP Acknowledgment (ACK)**:
    
    - The DHCP server confirms the assignment, and the device can now use the provided IP address.
        

---

### **Example: DHCP in Action**

1. **Device A** connects to a new network and does not have an IP address.
    
2. **Device A** sends a **DHCP Discover** message, looking for a DHCP server.
    
3. A **DHCP Server** on the network replies with a **DHCP Offer**, suggesting an available IP address.
    
4. **Device A** responds with a **DHCP Request**, confirming it wants to use the offered IP address.
    
5. The **DHCP Server** sends a **DHCP ACK**, finalizing the assignment.
    
6. **Device A** can now use the assigned IP address to communicate on the network.
    

![[dhcp.png]]

---

## **Why DHCP is Important**

- **Simplifies Network Management**: Automates IP address assignment, reducing administrative overhead.
    
- **Efficient IP Allocation**: Ensures that IP addresses are dynamically assigned and reused when no longer needed.
    
- **Reduces Configuration Errors**: Minimizes manual input errors that can occur with static IP assignments.
    
- **Supports Large Networks**: Ideal for environments with many devices, as it prevents IP conflicts and streamlines connectivity.
    

---

## **Summary**

- **DHCP** automatically assigns IP addresses to devices, simplifying network configuration.
    
- It operates using a **four-step process**: **DHCP Discover**, **DHCP Offer**, **DHCP Request**, and **DHCP ACK**.
    
- **Benefits of DHCP** include automated network management, efficient IP allocation, and reduced configuration errors.