# Multi-Floor Enterprise Network Design

A multi-floor enterprise network designed and simulated using **Cisco Packet Tracer**. This project demonstrates a structured network infrastructure with interconnected routers, department-based VLAN segmentation, and centralized network services.

## 📌 Project Overview

This project focuses on designing a centralized enterprise network infrastructure for an organization with multiple departments distributed across four floors.

Each department operates within a separate VLAN to provide logical network segmentation. Three Cisco routers connect the different floor networks, while a centralized server room provides essential network services.

## 🎯 Project Objectives

- Design a multi-floor enterprise network infrastructure.
- Establish communication between different floor networks.
- Implement department-based VLAN segmentation.
- Connect multiple routers to build an interconnected network.
- Configure centralized network services.
- Organize network resources for easier administration and management.

## 🛠️ Technologies & Tools Used

- Cisco Packet Tracer
- Cisco 2911 Routers
- Cisco 2960-24TT Switches
- VLAN Configuration
- IP Addressing and Subnetting
- NTP Server
- Syslog Server
- TACACS+ Server

## 🏢 Network Architecture

The network infrastructure is distributed across four floors.

### Floor-wise Department Distribution

| Floor | Department | VLAN ID | Network Address |
|---|---|---:|---|
| 1st Floor | Reception | 80 | 192.168.8.0/24 |
| 1st Floor | Store | 70 | 192.168.7.0/24 |
| 2nd Floor | Sales | 30 | 192.168.3.0/24 |
| 2nd Floor | HR | 40 | 192.168.4.0/24 |
| 3rd Floor | IT | 10 | 192.168.10.0/24 |
| 3rd Floor | Admin | 20 | 192.168.20.0/24 |
| 4th Floor | Server Room | — | Centralized Services |

## 🌐 Network Infrastructure

### 1. Router Configuration

The network contains three Cisco 2911 routers:

- F1-Router
- F2-Router
- F3-Router

These routers provide connectivity between the different floor networks.

### 2. Switch Configuration

Cisco 2960-24TT switches are used to connect departmental devices, including computers, printers, and servers.

### 3. Centralized Server Room

The fourth floor contains three dedicated servers:

| Server | Purpose |
|---|---|
| NTP Server | Network Time Synchronization |
| Syslog Server | Centralized Network Log Management |
| TACACS+ Server | Centralized Authentication and Authorization |

## 🔗 Inter-Router Connectivity

The router connections use /30 point-to-point IP networks.

| Network | Subnet Mask |
|---|---|
| 10.10.10.0/30 | 255.255.255.252 |
| 10.10.10.4/30 | 255.255.255.252 |
| 10.10.10.8/30 | 255.255.255.252 |

## 💻 Connected Devices

The network includes:

- Desktop PCs
- Network Printers
- Cisco Routers
- Cisco Switches
- Centralized Network Servers

## 🚀 How to Run the Project

1. Install Cisco Packet Tracer on your computer.
2. Clone or download this repository.
3. Locate the `Thesis.pkt` file.
4. Open the file using Cisco Packet Tracer.
5. Explore the network topology and connected devices.
6. Inspect the router, switch, and server configurations.

## 📂 Project Files

- `Thesis.pkt` – Cisco Packet Tracer network simulation file.
- `README.md` – Project documentation.
- `Screenshots/` – Network topology and configuration screenshots (if included).

## 📚 Learning Outcomes

Through this project, practical experience can be gained in:

- Enterprise network design.
- Multi-floor network architecture.
- VLAN-based network segmentation.
- Router and switch connectivity.
- IP addressing and subnetting.
- Centralized network service concepts.
- Network infrastructure planning.

## 👨‍💻 Author

**Md. Aminul Haque Khan**

Computer Science & Engineering Student

GitHub: [@mdaminulhaquekhan](https://github.com/mdaminulhaquekhan)

---

⭐ If you find this project interesting, feel free to explore the repository!
