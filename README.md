# NetWithHiru-blog-series
A blog-driven network engineering project using Packet Tracer, highlighting topology design, configurations, and practical insights.

# 🌐 My First Networking Project: Accounts & Delivery Network

## 📌 Introduction
This project demonstrates the design and implementation of an inter-departmental network using Cisco Packet Tracer. The network connects two departments—**Accounts** and **Delivery**—ensuring efficient communication through proper IP addressing and routing.

It highlights fundamental networking concepts such as subnetting, device configuration, and connectivity testing in a simulated environment.

---

## 🎯 Objectives
- Design a network connecting Accounts and Delivery departments  
- Configure IP addresses, subnet masks, and default gateways  
- Implement routing between two networks using a router  
- Connect devices using appropriate network cables  
- Verify connectivity using the `ping` command  
- Gain hands-on experience with Cisco Packet Tracer  

---

## 🧩 Network Requirements
- Two departments: **Accounts** and **Delivery**  
- Minimum of two PCs per department  
- Use of switches and a router  
- IP network: **192.168.40.0**  
- Proper IP addressing and gateway configuration  
- Full connectivity between departments  

---

## 🗺️ Network Topology
<img width="959" height="501" alt="cisco" src="https://github.com/user-attachments/assets/fb646ee7-1a6b-41be-b0cb-308795f775d4" />

---

## ⚙️ Device Configuration

### 🔌 Router Configuration
```bash<img width="959" height="501" alt="cisco" src="https://github.com/user-attachments/assets/0ae484ca-753a-4500-a865-2ebc8ec24adb" />

enable
configure terminal

interface g0/0
ip address 192.168.40.1 255.255.255.192
no shutdown

interface g0/1
ip address 192.168.40.65 255.255.255.192
no shutdown

💻 PC Configuration

Each PC was manually configured with:

IP Address
Subnet Mask
Default Gateway

🔗 Cabling Details
Straight-through cables used between PCs and switches
Proper connections ensured for all devices

🧪 Connectivity Testing

Open Command Prompt on any PC
Run the command:
ping [IP address]

Successful replies confirm network connectivity

✅ Results

All devices in both Accounts and Delivery departments successfully communicated with each other.
The network was properly configured with correct IP addressing, routing, and cabling.

⚠️ Challenges Faced
Router Configuration:
Initial difficulty assigning correct IPs to interfaces
Subnetting Confusion:
Splitting the 192.168.40.0 network into subnets required careful calculation

📚 What I Learned
Basics of IP addressing and subnetting
Router configuration
Network troubleshooting
Practical use of Cisco Packet Tracer

🚀 Future Improvements
VLAN configuration
DHCP setup
Network security simulations
More detailed guides and screenshots

✍️ Conclusion

This project marks the beginning of my networking journey.
Building and troubleshooting this network helped me gain practical skills and confidence in core networking concepts.

I look forward to expanding this repository with more advanced networking projects and tutorials.

🌐 Blog Link
Read the full detailed blog here:  
https://netwithhiru.blogspot.com/2026/04/my-first-networking-project-connecting.html
