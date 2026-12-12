# TechVision Corporation
## Enterprise Multi-Branch Network Design & Implementation

### Project Overview
Designed and implemented an enterprise network infrastructure for TechVision Corporation using Cisco Packet Tracer. The network connects the Head Office (HQ) with two remote branches through a routed WAN architecture.

The project focuses on network segmentation, dynamic routing, gateway redundancy, centralized services, secure device management, and end-to-end connectivity.

### Network Architecture

The infrastructure consists of:

- **3 Cisco 2911 Routers:** HQ, Branch 1, and Branch 2.
- **2 Cisco 3560 Multilayer Switches:** Core-SW1 and Core-SW2.
- **6 Cisco 2960 Access Switches:** Four at HQ and one at each branch.
- **3 Servers:** DHCP/DNS, Web/FTP, and Backup.
- **12 End Devices:** Distributed across HQ and both branches.

### Technologies Implemented

| Technology | Implementation |
|---|---|
| VLANs | Departmental and management segmentation |
| VTP | Centralized VLAN management |
| IEEE 802.1Q | VLAN trunking |
| EtherChannel | LACP-based link aggregation |
| STP | Rapid PVST+ |
| Inter-VLAN Routing | Layer 3 switching |
| HSRP | Default gateway redundancy |
| OSPF | Dynamic routing, Area 0 |
| DHCP | Centralized IP address assignment |
| DNS | Internal name resolution |
| HTTP/HTTPS | Internal web hosting |
| FTP | File transfer and backup services |
| SSH | Secure remote device management |
| ACLs | Restricting administrative access |

### Network Segmentation

**Head Office (HQ)**

| VLAN | Department | Network |
|---|---|---|
| 10 | HR | 10.10.10.0/24 |
| 20 | Finance | 10.10.20.0/24 |
| 30 | IT | 10.10.30.0/24 |
| 40 | Sales | 10.10.40.0/24 |
| 50 | Servers | 10.10.50.0/24 |
| 60 | Management | 10.10.60.0/24 |

**Branch 1**

| VLAN | Purpose | Network |
|---|---|---|
| 110 | Users | 10.20.10.0/24 |
| 120 | Management | 10.20.20.0/24 |

**Branch 2**

| VLAN | Purpose | Network |
|---|---|---|
| 210 | Users | 10.30.10.0/24 |
| 220 | Management | 10.30.20.0/24 |

### Core Network Services

- Centralized DHCP server providing dynamic IP addresses to HQ departments.
- Internal DNS server resolving `www.techvision.local`.
- Web server hosting the internal company website.
- FTP server for file transfer.
- Dedicated backup server for storing transferred files.

### Network Security

- SSH Version 2 for secure remote administration.
- Local username and password authentication.
- Standard ACL 15 restricting SSH management access to the IT subnet (10.10.30.0/24) on configured switches.
- Separate management VLANs.
- Dedicated server VLAN.

### High Availability and Routing

- HSRP configured between Core-SW1 and Core-SW2 for HQ VLAN default gateways.
- Core-SW1 configured as the preferred Active router and Core-SW2 as Standby.
- HSRP failover and failback verified for VLAN 10.
- LACP EtherChannel configured between the two core switches.
- Rapid PVST+ used to prevent Layer 2 switching loops.
- OSPF Area 0 provides dynamic routing between HQ and both branches.

**Note:** HSRP data-plane failover was specifically verified for VLAN 10. The design provides local gateway redundancy, but does not implement a fully redundant WAN path through both core switches.

### Testing and Verification

The following tests were performed:

- DHCP address assignment.
- DNS name resolution.
- Internal web server access.
- FTP file uploads and downloads.
- Backup server file transfer.
- SSH administrative access from the IT department.
- SSH access restriction from unauthorized departments.
- Inter-VLAN connectivity.
- HQ-to-branch connectivity.
- Inter-branch connectivity.
- OSPF neighbor adjacency and route verification.
- HSRP gateway failover and recovery.


### Project Structure

```text
TechVision-Enterprise-Network/
├── Documentation/
│   └── TechVision-Enterprise-Technical-Report.docx
├── Screenshots/
├── Testing/
└── README.md
```

Note: Device configurations and the original Cisco Packet Tracer project are maintained locally and are not included in this public repository for security reasons.


### Tools and Platforms

- Cisco Packet Tracer
- Cisco IOS CLI
- Cisco 2911 Routers
- Cisco Catalyst 3560 Multilayer Switches
- Cisco Catalyst 2960 Access Switches

### Project Objective

This project demonstrates practical knowledge of enterprise networking concepts, Cisco device configuration, multi-branch connectivity, network security, dynamic routing, and high availability in a simulated enterprise environment.

**Project:** TechVision Corporation – Enterprise Multi-Branch Network Design & Implementation
