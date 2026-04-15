# pek-university-network-project
Campus network design using VLANs, VLSM, and Router-on-a-Stick in Cisco Packet Tracer
# 🌐 PEK University Network Project

## 📌 Overview
This project demonstrates the design, configuration, and testing of a campus network for PEK University using Cisco Packet Tracer.

The network was designed based on real enterprise networking concepts including VLAN segmentation, inter-VLAN routing, and efficient IP addressing.

---

## 🎯 Objectives
- Design a scalable campus network
- Implement VLAN segmentation for departments
- Configure inter-VLAN routing using Router-on-a-Stick
- Apply VLSM for efficient IP addressing
- Test connectivity across the network

---

## 🏗️ Network Design
- Two buildings connected via trunk link
- Core switches for each building
- Router configured for inter-VLAN routing
- Dedicated VLANs for departments

According to the topology diagram (page 8), the network connects all departments across two buildings with centralized routing and segmented VLAN communication. :contentReference[oaicite:0]{index=0}

---

## 🧩 VLANs Implemented
- VLAN 10 – Students
- VLAN 20 – Faculty
- VLAN 30 – IT
- VLAN 40 – Admin
- VLAN 50 – HR
- VLAN 60 – Student Affairs
- VLAN 70 – Servers
- VLAN 99 – Management

---

## 🌍 IP Addressing
- Used VLSM for subnetting
- Base network: 169.69.0.0/22
- Each VLAN assigned a dedicated subnet

The subnetting table (page 3) shows how each department received optimized IP ranges using VLSM. :contentReference[oaicite:1]{index=1}

---

## 🔧 Technologies Used
- Cisco Packet Tracer
- VLAN Configuration
- Router-on-a-Stick
- VLSM Subnetting

---

## 📊 Key Features
- Inter-VLAN communication
- Network segmentation for security
- Scalable architecture
- Successful connectivity testing


---
