# Azure Virtual Networks

Azure Virtual Network (VNet) is the fundamental building block of networking in Microsoft Azure. It provides an isolated logical network where Azure resources can communicate securely with each other, the internet, and on-premises infrastructure.

---

## 2.1 Azure Virtual Network Fundamentals

Azure Virtual Network is a software-defined network that allows organizations to create and manage their own private network in Azure.

### Key Features

- Logical network isolation
- Custom IP address spaces
- Public and private connectivity
- Network traffic control
- Network segmentation
- Hybrid cloud connectivity
- Integration with Azure networking services

### VNet Components

| Component | Purpose |
| :--- | :--- |
| Address Space | Defines the IP address range of the VNet |
| Subnet | Divides the VNet into smaller network segments |
| Network Interface | Connects virtual machines to the network |
| Route Table | Controls network traffic routing |
| NSG | Controls inbound and outbound traffic |
| DNS | Provides name resolution |

### Important Points

- A VNet belongs to a specific Azure region.
- A VNet can contain multiple subnets.
- Resources in different subnets can communicate by default unless restricted by security rules.
- Virtual networks are isolated from other virtual networks by default.
- VNet peering enables private communication between separate VNets.

---

## 2.2 Virtual Networks and Subnets

A subnet is a smaller network segment created within a virtual network's address space.

Subnets help organize resources, isolate workloads, and apply network security controls.

### Example Address Space

| Network | CIDR |
| :--- | :--- |
| Virtual Network | 10.0.0.0/16 |
| Web Subnet | 10.0.1.0/24 |
| Application Subnet | 10.0.2.0/24 |
| Database Subnet | 10.0.3.0/24 |

### Architecture

```mermaid
flowchart TD
    A["VNet: 10.0.0.0/16"]
    B["Web Subnet"]
    C["App Subnet"]
    D["DB Subnet"]

    A --> B
    A --> C
    A --> D

    classDef blue fill:#0078D4,stroke:#005A9E,color:#ffffff
    classDef subnet fill:#DBEAFE,stroke:#0078D4,color:#000000

    class A blue
    class B,C,D subnet
```

### Azure Reserved IP Addresses

Azure reserves five IP addresses in every subnet.

For example, in `10.0.1.0/24`:

| IP Address | Purpose |
| :--- | :--- |
| 10.0.1.0 | Network address |
| 10.0.1.1 | Default gateway |
| 10.0.1.2 | Azure DNS mapping |
| 10.0.1.3 | Azure DNS mapping |
| 10.0.1.255 | Reserved broadcast address |

A `/24` subnet contains 256 total IP addresses, of which 251 are available for resource allocation.

### 🧪 Lab 01 — Create a Virtual Network and Subnets

#### Step 1: Create a Resource Group

1. Login to Azure Portal.
2. Search for **Resource groups**.
3. Click **Create**.
4. Enter the following details:

| Configuration | Value |
| :--- | :--- |
| Resource Group | az700-network-rg |
| Region | Central India |

5. Click **Review + create**.
6. Click **Create**.

#### Step 2: Create a Virtual Network

1. Search for **Virtual networks**.
2. Click **Create**.
3. Configure the following:

| Configuration | Value |
| :--- | :--- |
| Resource Group | az700-network-rg |
| VNet Name | az700-vnet |
| Region | Central India |
| Address Space | 10.0.0.0/16 |

4. Navigate to the **IP addresses** section.
5. Configure the following subnets:

| Subnet Name | Address Range |
| :--- | :--- |
| web-subnet | 10.0.1.0/24 |
| app-subnet | 10.0.2.0/24 |
| db-subnet | 10.0.3.0/24 |

6. Click **Review + create**.
7. Click **Create**.

#### Step 3: Verify

1. Open `az700-vnet`.
2. Navigate to **Settings → Subnets**.
3. Verify that all three subnets are available.

---

## 2.3 Public and Private IP Addresses

Azure resources use IP addresses to communicate with other resources and external networks.

### Public IP Address

A public IP address enables supported Azure resources to communicate with the internet.

Common use cases:

- Public-facing virtual machines
- Public Load Balancer
- Application Gateway
- Azure Firewall
- VPN Gateway
- NAT Gateway

### Private IP Address

A private IP address enables communication within a virtual network and connected private networks.

Common use cases:

- Internal application servers
- Database servers
- Internal Load Balancer
- Private Endpoints
- Hybrid network connectivity

### Public IP vs Private IP

| Feature | Public IP | Private IP |
| :--- | :--- | :--- |
| Internet Reachability | Possible with appropriate configuration | Not directly reachable |
| Network Communication | External connectivity | Internal connectivity |
| Allocation | Static for Standard public IP | Static or Dynamic |
| Example | 20.10.15.25 | 10.0.1.4 |

### Static vs Dynamic IP Allocation

| Allocation | Description |
| :--- | :--- |
| Static | IP address is explicitly assigned and retained until changed or released |
| Dynamic | Azure automatically assigns an available private IP address |

> [!NOTE]
> Standard SKU public IP addresses use static allocation. Basic SKU public IP addresses have been retired.

### 🧪 Lab 02 — Configure Public and Private IP Addresses

#### Step 1: Create a Virtual Machine

1. Search for **Virtual machines**.
2. Click **Create → Azure virtual machine**.
3. Configure the following:

| Configuration | Value |
| :--- | :--- |
| VM Name | network-vm |
| Resource Group | az700-network-rg |
| Region | Central India |
| Image | Ubuntu Server 24.04 LTS |
| Size | Available low-cost VM size |
| Virtual Network | az700-vnet |
| Subnet | web-subnet |
| Public IP | Create new |

4. Configure SSH authentication.
5. Restrict inbound SSH access to your public IP address.
6. Create the virtual machine.

#### Step 2: Configure a Static Private IP

1. Open the virtual machine.
2. Navigate to **Networking → Network settings**.
3. Open the attached network interface.
4. Select **IP configurations**.
5. Open `ipconfig1`.
6. Change private IP allocation to **Static**.
7. Enter an available address, such as `10.0.1.10`.
8. Click **Save**.

#### Step 3: Verify

Connect to the virtual machine using SSH.

```bash
ip addr
```

Check the public outbound IP address:

```bash
curl https://api.ipify.org
```

The private IP is configured on the network interface, while Azure handles public IP translation outside the guest operating system.

---

## 2.4 Network Interfaces

A Network Interface (NIC) connects an Azure virtual machine to a virtual network.

### NIC Components

- Private IP address
- Optional public IP address
- MAC address
- IP configurations
- Network Security Group
- DNS configuration
- IP forwarding
- Accelerated Networking

### Architecture

```mermaid
flowchart TD
    A["Virtual Machine"]
    B["Network Interface"]
    C["Subnet"]
    D["Virtual Network"]

    A --> B --> C --> D

    classDef node fill:#DBEAFE,stroke:#0078D4,color:#000000
    class A,B,C,D node
```

### Accelerated Networking

Accelerated Networking uses Single Root I/O Virtualization (SR-IOV) to reduce network latency, CPU utilization, and networking overhead.

It is supported on compatible virtual machine sizes and operating systems.

### IP Forwarding

IP forwarding allows a network interface to receive and forward traffic that is not specifically addressed to its own IP address.

It is commonly used with:

- Network Virtual Appliances
- Virtual firewalls
- Virtual routers

The guest operating system must also be configured to forward packets.

### 🧪 Lab 03 — Configure Multiple Private IP Addresses

1. Open the network interface attached to `network-vm`.
2. Navigate to **IP configurations**.
3. Click **Add**.
4. Configure:

| Configuration | Value |
| :--- | :--- |
| Name | ipconfig2 |
| Private IP Allocation | Static |
| Private IP Address | 10.0.1.20 |

5. Click **Add**.
6. Verify that the NIC contains two IP configurations.

For a Linux VM, temporarily configure the secondary IP inside the guest operating system:

```bash
ip -br addr
```

Identify the network interface name and replace `eth0` if necessary.

```bash
sudo ip addr add 10.0.1.20/24 dev eth0
```

Verify:

```bash
ip addr show eth0
```

> [!NOTE]
> The secondary IP must be configured in the guest operating system as required. The Linux command above is temporary and does not persist after reboot.

---

## 2.5 Virtual Network Peering

Virtual Network Peering connects two Azure virtual networks through Microsoft's private backbone network.

Resources in peered VNets can communicate using private IP addresses without requiring a VPN Gateway.

### Key Features

- Private network connectivity
- Low-latency communication
- High-bandwidth connectivity
- No VPN Gateway required
- Cross-subscription connectivity
- Cross-tenant connectivity with appropriate permissions

### Architecture

```mermaid
flowchart LR
    A["VNet A"]
    B["VNet B"]

    A <-->|Peering| B

    classDef vnet fill:#0078D4,stroke:#005A9E,color:#ffffff
    class A,B vnet
```

### Important Points

- VNet address spaces must not overlap.
- Peering must be configured in both directions.
- VNet peering is non-transitive by default.
- NSGs can restrict traffic between peered VNets.
- Peering traffic may incur data transfer charges.

### 🧪 Lab 04 — Configure Virtual Network Peering

#### Step 1: Create Two Virtual Networks

| Configuration | VNet A | VNet B |
| :--- | :--- | :--- |
| Name | vnet-a | vnet-b |
| Region | Central India | Central India |
| Address Space | 10.10.0.0/16 | 10.20.0.0/16 |
| Subnet | 10.10.1.0/24 | 10.20.1.0/24 |

#### Step 2: Create Virtual Machines

Create one Ubuntu virtual machine in each virtual network.

| VM | Virtual Network |
| :--- | :--- |
| vm-a | vnet-a |
| vm-b | vnet-b |

Configure NSG rules to permit the required test traffic between the two networks.

#### Step 3: Configure Peering

1. Open `vnet-a`.
2. Navigate to **Peerings**.
3. Click **Add**.
4. Configure the local peering name as `vnet-a-to-vnet-b`.
5. Select `vnet-b` as the remote virtual network.
6. Configure the remote peering name as `vnet-b-to-vnet-a`.
7. Enable virtual network access in both directions.
8. Click **Add**.

#### Step 4: Verify

Check that both peering connections show **Connected**.

Connect to `vm-a` and test connectivity to the private IP of `vm-b`.

```bash
ping -c 4 10.20.1.4
```

Replace the example IP with the actual private IP of `vm-b`.

If ping fails, verify the NSG rules and operating system firewall.

---

## 2.6 Global VNet Peering

Global VNet Peering connects Azure virtual networks located in different Azure regions.

Traffic travels through Microsoft's private backbone network rather than the public internet.

### Regional vs Global VNet Peering

| Feature | Regional Peering | Global Peering |
| :--- | :--- | :--- |
| Region | Same region | Different regions |
| Connectivity | Private | Private |
| Network | Microsoft Backbone | Microsoft Backbone |
| VPN Required | No | No |
| Use Case | Regional applications | Multi-region applications |

### 🧪 Lab 05 — Configure Global VNet Peering

#### Step 1: Create Virtual Networks

| Configuration | VNet A | VNet B |
| :--- | :--- | :--- |
| Name | india-vnet | singapore-vnet |
| Region | Central India | Southeast Asia |
| Address Space | 10.30.0.0/16 | 10.40.0.0/16 |
| Subnet | 10.30.1.0/24 | 10.40.1.0/24 |

#### Step 2: Configure Peering

1. Open `india-vnet`.
2. Navigate to **Peerings → Add**.
3. Select `singapore-vnet` as the remote virtual network.
4. Configure peering names for both directions.
5. Enable virtual network access.
6. Click **Add**.

#### Step 3: Verify

Deploy one virtual machine in each VNet and test communication using their private IP addresses.

> [!NOTE]
> Global VNet Peering uses the same configuration process as regional VNet Peering. The main difference is that the virtual networks belong to different Azure regions.

---

## 2.7 Azure NAT Gateway

Azure NAT Gateway provides scalable outbound internet connectivity for resources inside a subnet.

Virtual machines can access the internet without requiring individual public IP addresses.

### Key Features

- Outbound internet connectivity
- Static public outbound IP
- Source Network Address Translation (SNAT)
- Subnet-level association
- Scalable outbound connections
- No unsolicited inbound internet connections

### Traffic Flow

```mermaid
flowchart TD
    A["Private VM"]
    B["Subnet"]
    C["NAT Gateway"]
    D["Public IP"]
    E["Internet"]

    A --> B --> C --> D --> E

    classDef node fill:#DBEAFE,stroke:#0078D4,color:#000000
    classDef gateway fill:#0078D4,stroke:#005A9E,color:#ffffff

    class A,B,D,E node
    class C gateway
```

### How NAT Gateway Works

1. A private virtual machine initiates an outbound internet connection.
2. NAT Gateway translates the private source IP to its associated public IP.
3. The request reaches the internet destination.
4. Response traffic returns through NAT Gateway.
5. NAT Gateway translates the response and delivers it to the originating virtual machine.

NAT Gateway is associated with a subnet. It does not require a custom route pointing to the NAT Gateway.

### 🧪 Lab 06 — Configure Azure NAT Gateway

#### Step 1: Create NAT Gateway

1. Search for **NAT gateways**.
2. Click **Create**.
3. Configure:

| Configuration | Value |
| :--- | :--- |
| Resource Group | az700-network-rg |
| Name | az700-nat-gateway |
| Region | Central India |

#### Step 2: Configure Outbound IP

1. Navigate to the **Outbound IP** section.
2. Create a Standard SKU public IP address.
3. Name it `nat-public-ip`.

#### Step 3: Associate Subnet

1. Navigate to the **Subnet** section.
2. Select `az700-vnet`.
3. Select `app-subnet`.
4. Click **Review + create**.
5. Click **Create**.

#### Step 4: Create a Private Virtual Machine

Create an Ubuntu VM inside `app-subnet` without a public IP address.

#### Step 5: Verify Outbound Connectivity

Open the private VM using Azure Portal **Run command → RunShellScript**.

Execute:

```bash
curl https://api.ipify.org
```

Expected result:

The output should display the public IP address associated with the NAT Gateway.

> [!WARNING]
> NAT Gateway incurs hourly and data processing charges. Delete it after completing the lab.

---

## 2.8 Azure Virtual Network Manager

Azure Virtual Network Manager (AVNM) is a centralized network management service that enables organizations to manage multiple virtual networks across subscriptions and regions.

### Key Components

| Component | Purpose |
| :--- | :--- |
| Network Manager | Centralized network management resource |
| Scope | Defines the subscriptions or management groups managed |
| Network Group | Logical collection of virtual networks |
| Connectivity Configuration | Defines network connectivity topology |
| Security Admin Configuration | Applies centralized security rules |
| Deployment | Applies configurations to selected regions |

### Supported Connectivity Topologies

- Hub-and-Spoke
- Mesh

### Security Admin Rules

Security admin rules are evaluated before Network Security Group rules.

| Action | Purpose |
| :--- | :--- |
| Allow | Allows traffic to continue to NSG evaluation |
| Always Allow | Allows traffic without further NSG evaluation |
| Deny | Blocks traffic before NSG evaluation |

### 🧪 Lab 07 — Configure Azure Virtual Network Manager

#### Step 1: Create Network Manager

1. Search for **Network managers**.
2. Click **Create**.
3. Enter the name `az700-network-manager`.
4. Select the resource group and region.
5. Configure the management scope.
6. Enable the Connectivity and Security admin features.
7. Create the Network Manager.

#### Step 2: Create Network Group

1. Open the Network Manager.
2. Navigate to **Network groups**.
3. Click **Create**.
4. Enter the name `production-networks`.
5. Add `vnet-a` and `vnet-b` using static membership.

#### Step 3: Create Connectivity Configuration

1. Navigate to **Configurations**.
2. Create a connectivity configuration.
3. Enter the name `mesh-connectivity`.
4. Select **Mesh** topology.
5. Select `production-networks`.
6. Create the configuration.

#### Step 4: Deploy Configuration

1. Navigate to **Deployments**.
2. Select the connectivity configuration.
3. Select the region containing the virtual networks.
4. Deploy the configuration.

#### Step 5: Verify

Verify that the configuration is deployed successfully and test private connectivity between virtual machines in the managed virtual networks.

---

## 2.9 Hub-and-Spoke Architecture

Hub-and-Spoke is an enterprise network architecture that uses a centralized virtual network called the Hub and multiple connected virtual networks called Spokes.

### Hub Virtual Network

The Hub typically contains shared networking services:

- Azure Firewall
- VPN Gateway
- ExpressRoute Gateway
- Azure Bastion
- DNS Private Resolver
- Network Virtual Appliances

### Spoke Virtual Networks

Spokes contain application workloads separated by:

- Environment
- Application
- Department
- Business unit

### Architecture

```mermaid
flowchart TD
    A["On-Premises"]
    B["Hub VNet"]
    C["Dev Spoke"]
    D["Prod Spoke"]
    E["Test Spoke"]

    A --> B
    B <--> C
    B <--> D
    B <--> E

    classDef hub fill:#0078D4,stroke:#005A9E,color:#ffffff
    classDef spoke fill:#DBEAFE,stroke:#0078D4,color:#000000

    class B hub
    class A,C,D,E spoke
```

### Benefits

- Centralized network security
- Centralized hybrid connectivity
- Workload isolation
- Simplified network management
- Shared networking services
- Scalable enterprise architecture

### 🧪 Lab 08 — Implement Hub-and-Spoke Architecture

#### Step 1: Create Virtual Networks

| VNet Name | Address Space | Subnet |
| :--- | :--- | :--- |
| hub-vnet | 10.100.0.0/16 | 10.100.1.0/24 |
| dev-spoke-vnet | 10.110.0.0/16 | 10.110.1.0/24 |
| prod-spoke-vnet | 10.120.0.0/16 | 10.120.1.0/24 |

Create all three virtual networks in the same Azure region.

#### Step 2: Configure VNet Peering

Create bidirectional peering between:

- `hub-vnet` and `dev-spoke-vnet`
- `hub-vnet` and `prod-spoke-vnet`

Do not create direct peering between the spoke virtual networks.

#### Step 3: Create Virtual Machines

| VM Name | Virtual Network |
| :--- | :--- |
| hub-vm | hub-vnet |
| dev-vm | dev-spoke-vnet |
| prod-vm | prod-spoke-vnet |

Configure the required NSG rules for connectivity testing.

#### Step 4: Test Connectivity

Test communication using the private IP addresses of the virtual machines.

| Source | Destination | Expected Result |
| :--- | :--- | :--- |
| Hub VM | Dev VM | Successful |
| Hub VM | Prod VM | Successful |
| Dev VM | Hub VM | Successful |
| Prod VM | Hub VM | Successful |
| Dev VM | Prod VM | Failed |
| Prod VM | Dev VM | Failed |

### Why Does Spoke-to-Spoke Communication Fail?

Azure VNet Peering is non-transitive by default.

Even though both spokes are connected to the Hub, the Hub does not automatically forward traffic between them.

Spoke-to-spoke connectivity can be implemented using:

- Direct VNet Peering
- Azure Firewall with appropriate routing
- Network Virtual Appliances with IP forwarding
- Azure Virtual Network Manager direct connectivity

> [!NOTE]
> This lab demonstrates the basic Hub-and-Spoke topology. Centralized firewall inspection and custom routing will be covered in the Azure Network Routing and Azure Firewall modules.

---

## 🧹 Resource Cleanup

After completing the labs:

1. Delete Azure Virtual Network Manager deployments and configurations before deleting the Network Manager.
2. Delete unnecessary virtual machines and associated disks.
3. Delete NAT Gateway and its public IP address.
4. Delete unused public IP addresses.
5. Delete VNet peering connections.
6. Delete the lab resource groups when no longer required.

> [!WARNING]
> Virtual Machines, managed disks, NAT Gateway, public IP addresses, VNet Peering traffic and Azure Virtual Network Manager may incur charges. Review Azure pricing before performing the labs.

---

## 📌 Key Takeaways

- Azure Virtual Network provides isolated cloud networking.
- Subnets enable logical network segmentation.
- Network interfaces connect virtual machines to virtual networks.
- VNet Peering provides private connectivity between virtual networks.
- Global VNet Peering enables cross-region connectivity.
- NAT Gateway provides scalable outbound internet connectivity.
- Azure Virtual Network Manager provides centralized network management.
- Hub-and-Spoke is a widely used enterprise networking architecture.

---

## 📖 Official References

- [Azure Virtual Network](https://learn.microsoft.com/en-us/azure/virtual-network/)
- [Azure IP Addresses](https://learn.microsoft.com/en-us/azure/virtual-network/ip-services/)
- [Azure Network Interfaces](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-network-network-interface)
- [Azure Virtual Network Peering](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-network-peering-overview)
- [Azure NAT Gateway](https://learn.microsoft.com/en-us/azure/nat-gateway/nat-overview)
- [Azure Virtual Network Manager](https://learn.microsoft.com/en-us/azure/virtual-network-manager/overview)
- [Hub-and-Spoke Architecture](https://learn.microsoft.com/en-us/azure/architecture/networking/architecture/hub-spoke)

---

<div align="center">

**Azure Networking — Zero to Hero | AZ-700**

**Connect. Route. Secure. Deliver.**

[Back to Main Repository](../README.md)

</div>
