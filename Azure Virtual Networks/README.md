# 02. Azure Virtual Networks

Azure Virtual Network (VNet) is the fundamental building block of private networking in Microsoft Azure. It enables Azure resources to communicate securely with each other, the internet, on-premises infrastructure, and other virtual networks.

This module covers virtual network design, IP addressing, subnet configuration, network interfaces, VNet peering, outbound connectivity, and enterprise network architectures.

---

## 📚 Table of Contents

| # | Topic | Description |
| :---: | :--- | :--- |
| 2.1 | [Azure Virtual Network Fundamentals](./Azure%20Virtual%20Network%20Fundamentals/README.md) | VNet architecture, address spaces and core concepts |
| 2.2 | [Virtual Networks and Subnets](./Virtual%20Networks%20and%20Subnets/README.md) | VNet creation, subnet configuration and network segmentation |
| 2.3 | [Public and Private IP Addresses](./Public%20and%20Private%20IP%20Addresses/README.md) | IP allocation, public IP SKUs, static and dynamic addressing |
| 2.4 | [Network Interfaces](./Network%20Interfaces/README.md) | NIC configuration, IP configurations and accelerated networking |
| 2.5 | [Virtual Network Peering](./Virtual%20Network%20Peering/README.md) | Private connectivity between virtual networks |
| 2.6 | [Global VNet Peering](./Global%20VNet%20Peering/README.md) | Cross-region virtual network connectivity |
| 2.7 | [Azure NAT Gateway](./Azure%20NAT%20Gateway/README.md) | Secure and scalable outbound internet connectivity |
| 2.8 | [Azure Virtual Network Manager](./Azure%20Virtual%20Network%20Manager/README.md) | Centralized network management, connectivity and security configurations |
| 2.9 | [Hub-and-Spoke Architecture](./Hub-and-Spoke%20Architecture/README.md) | Centralized connectivity and enterprise network design |

---

## 🎯 Learning Objectives

By completing this module, learners will be able to:

- Understand Azure Virtual Network architecture.
- Design virtual networks and subnet address spaces.
- Configure public and private IP addresses.
- Manage network interfaces and IP configurations.
- Establish connectivity between virtual networks.
- Implement cross-region network connectivity.
- Configure outbound connectivity using Azure NAT Gateway.
- Centrally manage networks using Azure Virtual Network Manager.
- Design and implement hub-and-spoke network architectures.

---

## 🔧 Azure Services Covered

| Service | Purpose |
| :--- | :--- |
| Azure Virtual Network | Provides an isolated logical network in Azure |
| Subnet | Divides a virtual network into smaller network segments |
| Public IP Address | Provides public network connectivity |
| Private IP Address | Enables private network communication |
| Network Interface | Connects virtual machines to virtual networks |
| VNet Peering | Connects separate virtual networks privately |
| Azure NAT Gateway | Provides scalable outbound internet connectivity |
| Azure Virtual Network Manager | Centrally manages virtual network connectivity and security configurations |

---

## 🏗️ Basic Virtual Network Architecture

```mermaid
flowchart TD
    A[Internet]

    subgraph VNET["Azure VNet - 10.0.0.0/16"]
        subgraph WEB["Web Subnet - 10.0.1.0/24"]
            B[Web Server]
        end

        subgraph APP["App Subnet - 10.0.2.0/24"]
            C[Application Server]
        end

        subgraph DB["DB Subnet - 10.0.3.0/24"]
            D[Database Server]
        end
    end

    A -->|Public IP| B
    B --> C
    C --> D

    classDef network fill:#0078D4,stroke:#005A9E,color:#ffffff
    classDef server fill:#e0f2fe,stroke:#0078D4,color:#000000

    class A network
    class B,C,D server
```

The architecture demonstrates how virtual networks and subnets can separate application workloads into different network tiers.

Network Security Groups can be used to restrict communication between these tiers.

---

## 🧪 Hands-On Labs

| Lab | Practical Exercise | Method |
| :---: | :--- | :---: |
| 01 | Create a Virtual Network and Multiple Subnets | Azure Portal |
| 02 | Configure Public and Private IP Addresses | Azure Portal |
| 03 | Configure Multiple IP Addresses on a Network Interface | Azure Portal |
| 04 | Implement Virtual Network Peering | Azure Portal |
| 05 | Implement Global VNet Peering | Azure Portal |
| 06 | Configure Outbound Connectivity Using NAT Gateway | Azure Portal |
| 07 | Configure Azure Virtual Network Manager | Azure Portal |
| 08 | Implement Hub-and-Spoke Network Architecture | Azure Portal |

Each lab includes:

- Lab objective
- Architecture diagram
- Prerequisites
- Step-by-step configuration
- Network traffic flow
- Testing and verification
- Troubleshooting
- Resource cleanup

---

## 👨‍💻 Prerequisites

- Azure account and active subscription
- Basic Azure Portal knowledge
- Basic virtual machine knowledge
- IPv4 addressing and subnetting
- CIDR notation
- Basic routing and networking concepts

> [!WARNING]
> Azure Virtual Machines, Public IP Addresses, NAT Gateway, VNet Peering and Azure Virtual Network Manager may incur charges. Delete unnecessary resources after completing each lab.

---

## 📖 Official References

- [Azure Virtual Network Documentation](https://learn.microsoft.com/en-us/azure/virtual-network/)
- [Azure Virtual Network Overview](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-networks-overview)
- [Azure Public IP Addresses](https://learn.microsoft.com/en-us/azure/virtual-network/ip-services/public-ip-addresses)
- [Azure Network Interfaces](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-network-network-interface)
- [Azure Virtual Network Peering](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-network-peering-overview)
- [Azure NAT Gateway](https://learn.microsoft.com/en-us/azure/nat-gateway/nat-overview)
- [Azure Virtual Network Manager](https://learn.microsoft.com/en-us/azure/virtual-network-manager/overview)
- [Hub-and-Spoke Network Architecture](https://learn.microsoft.com/en-us/azure/architecture/networking/architecture/hub-spoke)

---

<div align="center">

**Azure Networking — Zero to Hero | AZ-700**

**Connect. Route. Secure. Deliver.**

[Back to Main Repository](../README.md)

</div>
