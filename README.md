# 🌍 World Cultural Preservation Alliance (WCPA) Network Infrastructure

![Cisco](https://img.shields.io/badge/Cisco-Packet%20Tracer-blue?style=for-the-badge&logo=cisco)
![Status](https://img.shields.io/badge/Status-Complete-success?style=for-the-badge)

## 📋 Project Overview
As the **Chief Network Architect**, I designed and implemented a scalable, high-availability network infrastructure for the WCPA, an international organization managing museums and data centers across **6 countries**. The project integrates legacy branch sites with modern high-speed campuses using a **3-Tier Hierarchical Architecture**.

**Key Objectives:**
* Connect 6 international branches (Rome, Toronto, Bangkok, Cairo, Peru, Oslo).
* Ensure 99.9% availability for critical Data Center operations.
* Implement a **Zero-Trust Security Model** to protect artifact data.

---

## 🏗️ Network Architecture

### **Topology Design**
* **Core Sites (Rome, Toronto, Bangkok):** Utilized a **3-Tier Architecture** (Core, Distribution, Access) with redundant EtherChannel links to prevent single points of failure.
* **Branch Sites (Cairo, Peru, Oslo):** Implemented a **Collapsed Core** design for cost-efficiency while maintaining VLAN segmentation.

![Global Topology](WCPA-Enterprise-Network/screenshots/01_global_topology.png)
*Figure 1: Global Network Topology showing EIGRP and BGP domains.*

### **Routing Strategy**
A **Hybrid Routing Protocol** approach was used to optimize WAN performance:
* **EIGRP (AS 100):** Handles rapid internal convergence for operational branches (Rome, Peru, Bangkok).
* **eBGP (AS 65001/65002):** Connects Headquarters (Toronto) to the Disaster Recovery site (Oslo) for enterprise-grade reliability.
* **Redistribution:** Mutual redistribution between EIGRP and BGP ensures seamless global connectivity.

---

## 🛡️ Security & Services

### **1. Scalable "Sparse Allocation" IP Plan**
To ensure long-term scalability, I implemented a custom **VLSM** scheme:
* **Strategy:** Management Gateways are pinned to the **end of the subnet block** (e.g., `.241` on a `/28`), while User VLANs populate from the start.
* **Impact:** Preserves contiguous address space, allowing User VLANs to expand (e.g., `/26` to `/24`) without network-wide re-addressing.

### **2. Zero-Trust Security**
* **Visitor Isolation:** ACLs restrict Guest Wi-Fi (VLAN 50) to Internet-only access, strictly blocking RFC1918 private paths.
* **Micro-Segmentation:** Strict ACLs prevent sensitive departments (Curators) from accessing high-security zones (Restoration Labs).
* **Port Security:** "Sticky MAC" learning limits access to authorized hardware only.

---

## 📸 Verification

### **Global Connectivity (Peru to Oslo)**
Successfully traced a packet from South America to Northern Europe, traversing multiple routing domains.
![Connectivity Proof](WCPA-Enterprise-Network/screenshots/03_connectivity_proof.png)

### **Routing Table (Hybrid Protocol)**
Evidence of **BGP (B)**, **EIGRP (D)**, and **Static (S)** routes populating the routing table at HQ.
![Routing Table](WCPA-Enterprise-Network/screenshots/02_routing_proof.png)

### **Security Enforcement (ACLs)**
Demonstration of **Visitor Isolation**: A ping from the Guest Wi-Fi to the Internal Staff network is rejected.
![Security Proof](WCPA-Enterprise-Network/screenshots/04_security_proof.png)

---

## 🛠️ Technologies Used
* **Simulation:** Cisco Packet Tracer 8.2
* **Routing:** EIGRP, BGP, Static Routing, Inter-VLAN Routing
* **Switching:** VTP v2, VLANs, Trunking (802.1Q), STP
* **Security:** Standard/Extended ACLs, Port Security
* **Services:** DHCP (Scope-based), Wireless LAN (WLC)

---

*Designed by Duneth Widanapathirana*
