# Static-Default-Routing-Lab
This project demonstrates a simple network topology built in Cisco Packet Tracer using two routers and two PCs connected across three subnets.   The configuration showcases both **static routing** and a **default route** to enable communication between the networks.
## 🖥 Topology
- Two routers (ISR4331 models)
- Two PCs connected to edge subnets
- Serial link between routers
- Ethernet links between PCs and routers

## 🌐 IP Addressing
Net 1  
- Default Gateway: 192.168.1.1  
- PC1: 192.168.1.2  
- Subnet Mask: 255.255.255.192  

Net 2  
- Router1: 192.168.1.65  
- Router2: 192.168.1.66  
- Subnet Mask: 255.255.255.192  

Net 3  
- Default Gateway: 192.168.1.129  
- PC2: 192.168.1.130  
- Subnet Mask: 255.255.255.192  

## ⚙️ Routing Configuration
- **Static routes** configured on both routers for known subnets.  
- **Default route** added to simplify routing for unknown destinations.  

## 🎯 Learning Outcomes
- Practice with subnetting (/26 mask).  
- Understanding static vs default routing.  
- Building and testing connectivity in Packet Tracer.  

## 📂 Files
- `static_default_routing.pkt` → Packet Tracer project file.  
- `IP_Addressing_Table.txt` → Addressing scheme and notes.  

---

### ✅ Author
Created by Amobi as part of networking practice labs.
