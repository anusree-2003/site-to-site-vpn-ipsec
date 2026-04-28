# 🔐 Site-to-Site VPN using IPsec (Cisco Packet Tracer)

This project demonstrates how to configure a secure **Site-to-Site VPN using IPsec** between two branch networks over an insecure WAN. It ensures **confidentiality, integrity, and authentication** of data using encryption.

---

## 🌐 Network Topology
![Topology](topology.png)

---

## 🎯 Objectives
- Connect two geographically separated LANs  
- Secure communication over public WAN  
- Implement IPsec VPN tunneling  
- Verify secure connectivity  

---

## 🧰 Tools & Technologies
- Cisco Packet Tracer  
- IPsec (Internet Protocol Security)  
- Networking (LAN & WAN)  
- Static Routing  

---

## 🏗️ Network Design
The network consists of two branch offices. Each branch includes:
- 1 Router  
- 1 Switch  
- 1 PC  

The routers are connected using a **serial WAN link (DCE–DTE)**.  
A secure **IPsec VPN tunnel** is established between the routers.

---

## ⚙️ Configuration

### 🖥️ PC Configuration

PC0:
IP Address: 100.1.1.2
Subnet Mask: 255.255.255.0
Gateway: 100.1.1.1

PC1:
IP Address: 10.0.0.2
Subnet Mask: 255.255.255.0
Gateway: 10.0.0.1


---

### 🌐 Router Configuration

enable
configure terminal

interface fastethernet0/0
ip address 100.1.1.1 255.255.255.0
no shutdown

interface serial0/3/0
ip address 192.168.1.1 255.255.255.252
clock rate 64000
no shutdown


---

### 🔁 Static Routing

ip route 10.0.0.0 255.255.255.0 192.168.1.2


---

### 🔐 ISAKMP (Phase 1)

crypto isakmp policy 10
encryption aes
authentication pre-share
group 2

crypto isakmp key cisco address 192.168.1.2


---

### 🔐 IPsec (Phase 2)

crypto ipsec transform-set TS esp-aes esp-sha-hmac

crypto map VPN-MAP 10 ipsec-isakmp
set peer 192.168.1.2
set transform-set TS
match address 100


---

### 🔗 Apply Crypto Map

interface serial0/3/0
crypto map VPN-MAP


---

## 🔍 Verification Commands

show ip interface brief
show crypto map
show crypto ipsec sa


---

## ⚡ Working
1. Data is sent from Branch A PC  
2. Router A encrypts the data using IPsec  
3. Encrypted data travels through VPN tunnel  
4. Router B decrypts the data  
5. Data reaches Branch B securely  

---

## 📊 Results
- Successful ping between branch PCs  
- Secure VPN tunnel established  
- Encrypted data transmission  
- Reliable inter-branch communication  

---

## 🌍 Applications
- Banking networks  
- Corporate offices  
- Government communication  
- Educational institutions  
- Healthcare systems  

---

## 📁 Project Files
- `vpn-ipsec.pkt` → Cisco Packet Tracer file  
- `topology.png` → Network diagram  
- `README.md` → Documentation  

---

## 🚀 Future Improvements
- Implement dynamic routing (OSPF/EIGRP)  
- Add multiple branch networks  
- Use GRE over IPsec  
- Apply firewall and ACL security policies  

---

## 📌 Conclusion
This project successfully demonstrates secure communication between two remote networks using **Site-to-Site VPN with IPsec**, ensuring data protection over an insecure WAN.

---
