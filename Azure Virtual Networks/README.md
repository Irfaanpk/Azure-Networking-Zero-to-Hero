# 02. Azure Virtual Networks

Azure Virtual Network (VNet) is the foundation of private networking in Microsoft Azure. It provides a logically isolated network environment where Azure resources can communicate securely with each other, on-premises infrastructure, the internet, and other cloud environments.

Azure Virtual Networks use Software-Defined Networking (SDN) to provide network isolation, routing, security, address management, and connectivity without requiring customers to manage physical networking infrastructure.

---

## 2.1 Azure Virtual Network Fundamentals

An Azure Virtual Network represents a logical network within the Azure cloud.

Customers can control:

- IP address spaces
- Subnet configurations
- Network routing
- Network security
- DNS configuration
- Public and private connectivity
- Hybrid connectivity
- Outbound internet access

### Characteristics

- A VNet belongs to a single Azure region.
- A VNet spans availability zones within its region.
- A VNet can contain multiple address spaces.
- A VNet can contain multiple subnets.
- Virtual networks are isolated from one another by default.
- Azure VNets operate as Layer 3 network overlays.
- Traditional Layer 2 broadcast and multicast are not supported.
- Communication between VNets requires an appropriate connectivity mechanism.

### Core Components

| Component | Purpose |
| :--- | :--- |
| Address Space | Defines available network IP ranges |
| Subnet | Divides the VNet into smaller network segments |
| Network Interface | Connects a VM to the VNet |
| Route Table | Controls traffic forwarding |
| NSG | Filters inbound and outbound traffic |
| DNS | Provides hostname resolution |
| NAT Gateway | Provides explicit outbound connectivity |
| VNet Peering | Connects separate virtual networks |

### Basic Architecture

```mermaid
flowchart TD
    A["Azure Virtual Network"]
    B["Web Subnet"]
    C["Application Subnet"]
    D["Database Subnet"]
    E["Web VM"]
    F["Application VM"]
    G["Database VM"]

    A --> B
    A --> C
    A --> D
    B --> E
    C --> F
    D --> G

    classDef node fill:#DBEAFE,stroke:#0078D4,color:#000000
    class A,B,C,D,E,F,G node
```

---

## 2.2 Virtual Network Planning and Design

Virtual network planning involves designing address spaces, subnets, connectivity, security, and future expansion before deploying resources.

Poor network planning can result in:

- Overlapping IP addresses
- IP address exhaustion
- Complex routing
- Security vulnerabilities
- Connectivity limitations
- Difficult network expansion

### Supported Private Address Ranges

| Address Range | CIDR |
| :--- | :--- |
| 10.0.0.0 - 10.255.255.255 | 10.0.0.0/8 |
| 172.16.0.0 - 172.31.255.255 | 172.16.0.0/12 |
| 192.168.0.0 - 192.168.255.255 | 192.168.0.0/16 |
| Shared Address Space | 100.64.0.0/10 |

RFC 1918 private address ranges are generally preferred for enterprise network design.

### Restricted Address Ranges

The following ranges cannot be added as Azure VNet address spaces:

| Address Range | Purpose |
| :--- | :--- |
| 224.0.0.0/4 | Multicast |
| 255.255.255.255/32 | Broadcast |
| 127.0.0.0/8 | Loopback |
| 169.254.0.0/16 | Link-local |
| 168.63.129.16/32 | Azure platform address |

### Enterprise Address Planning

| Network | Address Space |
| :--- | :--- |
| Hub VNet | 10.0.0.0/16 |
| Development VNet | 10.10.0.0/16 |
| Testing VNet | 10.20.0.0/16 |
| Production VNet | 10.30.0.0/16 |
| Disaster Recovery VNet | 10.40.0.0/16 |
| On-Premises Network | 192.168.0.0/16 |

### Planning Considerations

- Number of workloads
- Expected infrastructure growth
- Hybrid network connectivity
- Multi-region deployment
- Private endpoint requirements
- Container networking
- Dedicated service subnets
- Security boundaries
- Disaster recovery requirements

### IP Address Management

IP Address Management (IPAM) provides centralized management of network address allocation.

Azure Virtual Network Manager supports IPAM capabilities that help organizations allocate non-overlapping address spaces from centrally managed pools.

---

## 2.3 Virtual Networks and Subnets

A subnet is a logical subdivision of a virtual network address space.

Subnets are used to organize resources and apply network-level configurations.

### Subnet Configuration

A subnet can contain:

- Address prefixes
- Network Security Group association
- Route Table association
- NAT Gateway association
- Service Endpoints
- Subnet delegation
- Private Endpoint network policies
- Private Link Service network policies

### Example Network Design

| Resource | Address Space |
| :--- | :--- |
| Production VNet | 10.30.0.0/16 |
| Web Subnet | 10.30.1.0/24 |
| Application Subnet | 10.30.2.0/24 |
| Database Subnet | 10.30.3.0/24 |
| Private Endpoint Subnet | 10.30.4.0/24 |
| Management Subnet | 10.30.5.0/24 |

### Azure Subnet Sizes

| CIDR | Total IPv4 Addresses | Usable IPv4 Addresses |
| :--- | ---: | ---: |
| /24 | 256 | 251 |
| /25 | 128 | 123 |
| /26 | 64 | 59 |
| /27 | 32 | 27 |
| /28 | 16 | 11 |
| /29 | 8 | 3 |

Azure reserves five IPv4 addresses in each subnet.

The smallest generally supported IPv4 subnet is `/29`. Individual Azure services may require larger subnets.

IPv6 subnets must use a `/64` prefix.

### Multiple Address Spaces

A VNet can contain multiple non-overlapping address spaces.

Example:

```text
10.10.0.0/16
10.20.0.0/16
```

Subnets can be created within these address spaces.

Azure also supports multiple address prefixes within a subnet for supported scenarios.

### Dedicated Service Subnets

Certain Azure networking services require dedicated subnets.

| Service | Subnet Name | Size Guidance |
| :--- | :--- | :--- |
| VPN Gateway | GatewaySubnet | /27 or larger recommended |
| ExpressRoute Gateway | GatewaySubnet | /27 or larger recommended |
| Azure Firewall | AzureFirewallSubnet | /26 or larger |
| Firewall Management | AzureFirewallManagementSubnet | /26 or larger |
| Azure Bastion | AzureBastionSubnet | /26 or larger for dedicated deployments |
| Application Gateway | Custom dedicated subnet | /24 recommended for v2 |
| DNS Private Resolver | Dedicated delegated subnet | /28 or larger |

Service-specific requirements must be reviewed before deployment.

### Subnet Communication

Azure automatically creates system routes that enable communication between subnets within the same VNet.

Subnets are not automatically isolated from each other.

NSGs, firewalls, and routing configurations are required to enforce workload isolation.

---

## 2.4 Public and Private IP Addresses

Azure supports public and private IP addresses for virtual machines and networking services.

### Private IP Address

A private IP address enables communication within Azure virtual networks and connected private networks.

Private IP addresses are allocated from the subnet address range.

### Private IP Allocation Methods

| Method | Description |
| :--- | :--- |
| Dynamic | Azure selects an available IP address |
| Static | The customer selects an available IP address |

Dynamic allocation does not mean the private IP changes every time a VM restarts.

The address generally remains associated with the NIC IP configuration until it is changed, released, or deleted.

### Public IP Address

An Azure Public IP Address is a networking resource that provides a publicly routable IP address for supported services.

### Supported Use Cases

- Virtual Machines
- Azure Load Balancer
- Application Gateway
- Azure Firewall
- NAT Gateway
- VPN Gateway
- Azure Bastion

### Public IP SKUs

| SKU | Description |
| :--- | :--- |
| Standard | Static allocation, secure-by-default behavior, availability zone support where applicable |
| Standard v2 | Used with supported newer networking services, including Standard v2 NAT Gateway |
| Basic | Retired legacy SKU |

SKU compatibility depends on the associated Azure service.

### Availability Zone Configuration

Supported public IP resources can use:

- Zonal configuration
- Zone-redundant configuration
- Non-zonal configuration where supported

### Public IP Translation

```mermaid
flowchart TD
    A["Internet Client"]
    B["Azure Public IP"]
    C["Azure Network Translation"]
    D["VM Private IP"]

    A --> B --> C --> D

    classDef node fill:#DBEAFE,stroke:#0078D4,color:#000000
    class A,B,C,D node
```

The public IP address is normally not configured directly inside the VM operating system.

Azure performs the required address translation through its networking infrastructure.

### Public IP DNS Label

Azure Public IP resources support DNS labels in supported configurations.

Example:

```text
myapp.centralindia.cloudapp.azure.com
```

This provides a hostname associated with the public IP address.

---

## 2.5 Public IP Prefixes

An Azure Public IP Prefix represents a reserved range of contiguous public IP addresses.

Instead of allocating unrelated public IP addresses individually, organizations can reserve a public address block.

### Common IPv4 Prefix Sizes

| Prefix | Number of Addresses |
| :--- | ---: |
| /28 | 16 |
| /29 | 8 |
| /30 | 4 |
| /31 | 2 |

Availability depends on SKU, subscription limits, and service support.

### Benefits

- Predictable public IP ranges
- Simplified external firewall allowlisting
- Centralized public IP management
- Consistent outbound connectivity
- Simplified partner network integration

### Use Cases

- NAT Gateway outbound connectivity
- Public Load Balancer
- Enterprise firewall allowlisting
- Applications requiring predictable public addresses

### Public IP Prefix vs Public IP Address

| Public IP Prefix | Public IP Address |
| :--- | :--- |
| Reserves an address range | Represents an individual address |
| Contains contiguous IPs | Contains one IP |
| Useful for multiple resources | Useful for individual resources |
| Supports centralized allocation | Supports resource-level association |

---

## 2.6 IPv4 and IPv6 Dual-Stack Networking

Dual-stack networking allows supported Azure resources to communicate using both IPv4 and IPv6.

### Example Address Configuration

| Resource | IPv4 | IPv6 |
| :--- | :--- | :--- |
| VNet | 10.50.0.0/16 | fd00:50::/48 |
| Subnet | 10.50.1.0/24 | fd00:50:1::/64 |
| VM | 10.50.1.4 | fd00:50:1::10 |

### Benefits

- Supports modern internet addressing
- Reduces dependency on IPv4 address availability
- Supports IPv6-enabled applications
- Enables gradual IPv6 adoption

### Important Considerations

- Azure IPv6 subnets must use `/64` prefixes.
- IPv6 support varies by service and SKU.
- IPv4 and IPv6 security rules must be considered separately.
- Applications must support IPv6.
- IPv6 outbound connectivity requires a compatible networking solution.

---

## 2.7 Network Interfaces and IP Configurations

A Network Interface (NIC) connects an Azure Virtual Machine to a virtual network.

### NIC Components

- Primary IP configuration
- Secondary IP configurations
- Private IP addresses
- Optional public IP addresses
- MAC address
- DNS settings
- Network Security Group
- IP forwarding
- Accelerated Networking

### Architecture

```mermaid
flowchart TD
    A["Virtual Machine"]
    B["Network Interface"]
    C["Primary IP"]
    D["Secondary IP"]
    E["Azure Subnet"]

    A --> B
    B --> C
    B --> D
    C --> E
    D --> E

    classDef node fill:#DBEAFE,stroke:#0078D4,color:#000000
    class A,B,C,D,E node
```

### Primary IP Configuration

The primary IP configuration contains the main private IPv4 address used by the NIC.

### Secondary IP Configuration

Secondary IP configurations provide additional IP addresses.

Use cases:

- Multiple applications on a VM
- Virtual appliances
- Multiple application endpoints
- IP-based application configurations

### Multiple NICs

Supported VM sizes can have multiple network interfaces.

Example:

| NIC | Subnet | Purpose |
| :--- | :--- | :--- |
| NIC-1 | Management Subnet | Administration |
| NIC-2 | Application Subnet | Application Traffic |
| NIC-3 | Inspection Subnet | Network Inspection |

All NICs attached to a VM must belong to the same VNet, although they can belong to different subnets within that VNet.

The number of supported NICs depends on the VM size.

### NIC DNS Configuration

DNS servers can be configured at:

- VNet level
- NIC level

NIC-level custom DNS settings override inherited VNet DNS settings for that interface.

---

## 2.8 Accelerated Networking

Azure Accelerated Networking uses Single Root I/O Virtualization (SR-IOV) to improve network performance on supported virtual machines.

Without Accelerated Networking, packets pass through additional host software networking processing.

With Accelerated Networking, supported traffic uses a hardware-accelerated data path.

### Traditional Networking

```mermaid
flowchart TD
    A["Virtual Machine"]
    B["Virtual NIC"]
    C["Host Software Switch"]
    D["Physical Network"]

    A --> B --> C --> D

    classDef node fill:#DBEAFE,stroke:#0078D4,color:#000000
    class A,B,C,D node
```

### Accelerated Networking

```mermaid
flowchart TD
    A["Virtual Machine"]
    B["SR-IOV Virtual Function"]
    C["Hardware Accelerated Path"]
    D["Physical Network"]

    A --> B --> C --> D

    classDef node fill:#DBEAFE,stroke:#0078D4,color:#000000
    class A,B,C,D node
```

### Benefits

- Lower network latency
- Reduced CPU utilization
- Reduced jitter
- Improved packet processing performance
- Higher achievable network throughput

### Requirements

- Supported VM size
- Supported operating system
- Compatible network drivers
- Supported Azure deployment configuration

Enabling Accelerated Networking on an existing VM may require stopping and deallocating the VM.

Azure networking policies remain enforced even when Accelerated Networking is enabled.

---

## 2.9 IP Forwarding

IP forwarding allows an Azure network interface to receive or send packets that are not specifically addressed to its own configured IP addresses.

It is primarily used when a VM operates as a network appliance.

### Common Use Cases

- Virtual firewalls
- Network Virtual Appliances
- Virtual routers
- Traffic inspection appliances
- Custom NAT appliances

### Requirements

IP forwarding must be enabled at two levels:

1. Azure Network Interface
2. Guest operating system or appliance software

### Linux IP Forwarding

Check the current configuration:

```bash
sysctl net.ipv4.ip_forward
```

Enable IP forwarding temporarily:

```bash
sudo sysctl -w net.ipv4.ip_forward=1
```

### Traffic Flow

```mermaid
flowchart TD
    A["Source VM"]
    B["User-Defined Route"]
    C["NVA with IP Forwarding"]
    D["Destination VM"]

    A --> B --> C --> D

    classDef node fill:#DBEAFE,stroke:#0078D4,color:#000000
    class A,B,C,D node
```

Enabling IP forwarding alone does not redirect network traffic.

Appropriate routes, operating system forwarding, firewall policies, and return-path configurations are also required.

---

## 2.10 Virtual Network Peering

Virtual Network Peering connects separate Azure virtual networks using Microsoft's private networking infrastructure.

Resources in connected VNets can communicate using private IP addresses.

### Features

- Private connectivity
- Low-latency communication
- High-bandwidth connectivity
- Cross-subscription connectivity
- Cross-tenant connectivity with appropriate permissions
- No VPN Gateway required for direct peering

### Architecture

```mermaid
flowchart LR
    A["VNet-A"]
    B["VNet-B"]

    A <-->|Private Peering| B

    classDef node fill:#DBEAFE,stroke:#0078D4,color:#000000
    class A,B node
```

### Peering Configuration Options

| Option | Purpose |
| :--- | :--- |
| Allow Virtual Network Access | Permits communication between peered networks |
| Allow Forwarded Traffic | Permits supported traffic forwarded by another resource |
| Allow Gateway Transit | Allows a local gateway to be shared with a peered network |
| Use Remote Gateways | Allows a VNet to use a gateway in the peered network |

### Peering Connection States

| State | Description |
| :--- | :--- |
| Initiated | One side of the peering exists |
| Connected | Both sides are configured successfully |
| Disconnected | The corresponding remote peering is missing or removed |

### Peering Requirements

- Address spaces must not overlap.
- Appropriate permissions are required.
- Both peering directions must be configured.
- NSG and routing configurations must permit communication.

### Non-Transitive Peering

```mermaid
flowchart LR
    A["VNet-A"]
    B["VNet-B"]
    C["VNet-C"]

    A <--> B
    B <--> C

    classDef node fill:#DBEAFE,stroke:#0078D4,color:#000000
    class A,B,C node
```

In this architecture:

- VNet-A can communicate with VNet-B.
- VNet-B can communicate with VNet-C.
- VNet-A cannot automatically communicate with VNet-C.

Additional routing, direct connectivity, or a forwarding appliance is required.

### Gateway Transit

Gateway transit enables a spoke VNet to use a VPN Gateway or ExpressRoute Gateway located in a connected hub VNet.

This reduces the requirement to deploy separate gateways in every spoke network.

Gateway transit and advanced routing are covered in Module 04.

---

## 2.11 Global VNet Peering

Global VNet Peering connects virtual networks located in different Azure regions.

Traffic uses Microsoft's backbone network rather than traversing the public internet.

### Regional vs Global Peering

| Feature | Regional Peering | Global Peering |
| :--- | :--- | :--- |
| Regions | Same region | Different regions |
| Connectivity | Private | Private |
| Network | Microsoft Backbone | Microsoft Backbone |
| Latency | Generally lower | Depends on geographical distance |
| Data Transfer | Regional peering charges | Global peering charges |
| Use Case | Regional workloads | Multi-region workloads |

### Architecture

```mermaid
flowchart LR
    A["Central India VNet"]
    B["Microsoft Backbone"]
    C["Southeast Asia VNet"]

    A <--> B
    B <--> C

    classDef node fill:#DBEAFE,stroke:#0078D4,color:#000000
    class A,B,C node
```

### Use Cases

- Multi-region applications
- Disaster recovery
- Global enterprise connectivity
- Cross-region application communication
- Regional shared services

Global VNet Peering does not automatically provide application failover or data replication.

---

## 2.12 Subnet Peering

Subnet peering provides granular connectivity between selected subnets in separate virtual networks.

Traditional VNet Peering establishes connectivity at the virtual network level.

Subnet peering enables organizations to restrict peering connectivity to selected subnet address spaces.

### Example

```mermaid
flowchart LR
    subgraph A["VNet-A"]
        A1["Web Subnet"]
        A2["DB Subnet"]
    end

    subgraph B["VNet-B"]
        B1["App Subnet"]
        B2["Management Subnet"]
    end

    A1 <-->|Subnet Peering| B1

    classDef node fill:#DBEAFE,stroke:#0078D4,color:#000000
    class A1,A2,B1,B2 node
```

### Benefits

- Granular network connectivity
- Reduced unnecessary route exposure
- Improved network segmentation
- Application-specific connectivity

Subnet peering does not replace NSGs or application-level security.

Review Microsoft documentation for current feature availability, supported configurations, and limitations.

---

## 2.13 VNet Address Space Modification

Azure allows customers to modify virtual network address spaces after deployment.

Supported operations include:

- Adding address ranges
- Removing unused address ranges
- Expanding address spaces
- Modifying subnet address ranges where supported
- Creating additional subnets

### Example

Original VNet:

```text
10.10.0.0/16
```

Additional address space:

```text
10.11.0.0/16
```

Updated VNet:

```text
10.10.0.0/16
10.11.0.0/16
```

### Peering Synchronization

When a peered VNet address space changes, the corresponding peering connections may require synchronization.

This ensures that remote networks receive updated routing information.

### Important Considerations

- New address ranges must not overlap connected networks.
- Existing subnets must remain within valid address spaces.
- Address ranges containing deployed resources cannot simply be removed.
- Subnet resizing may require removing dependent resources.
- Review effective routes after modification.

---

## 2.14 Azure NAT Gateway

Azure NAT Gateway provides managed outbound internet connectivity for resources within associated subnets.

It allows private workloads to access the internet without requiring individual public IP addresses.

### Components

- NAT Gateway resource
- Public IP address or Public IP Prefix
- Associated subnet
- SNAT port mappings

### Architecture

```mermaid
flowchart TD
    A["Private VM"]
    B["Private Subnet"]
    C["NAT Gateway"]
    D["Public IP"]
    E["Internet"]

    A --> B --> C --> D --> E

    classDef node fill:#DBEAFE,stroke:#0078D4,color:#000000
    class A,B,C,D,E node
```

### How NAT Gateway Works

1. A private VM initiates an internet connection.
2. NAT Gateway translates the source private IP address.
3. A public IP address and SNAT port are assigned.
4. Traffic reaches the internet destination.
5. Response traffic returns to NAT Gateway.
6. NAT Gateway translates the response and forwards it to the originating VM.

### SNAT Port Allocation

A Standard NAT Gateway public IPv4 address provides 64,512 SNAT ports.

Additional public IP addresses increase the available SNAT capacity.

NAT Gateway dynamically allocates SNAT ports across workloads in associated subnets.

### NAT Gateway Characteristics

- Subnet-level association
- No individual VM public IP required
- Supports TCP and UDP
- Does not accept unsolicited inbound internet connections
- Does not require a UDR pointing directly to NAT Gateway
- Can serve multiple subnets within the same VNet
- Cannot directly serve subnets in separate VNets through one association

### NAT Gateway SKUs

| SKU | Description |
| :--- | :--- |
| Standard | Managed IPv4 outbound connectivity |
| Standard v2 | Enhanced availability, performance and additional supported networking capabilities |

Review SKU-specific region, public IP, IPv6, availability zone, and feature compatibility before deployment.

### NAT Gateway and Routing

NAT Gateway provides outbound translation for eligible internet-bound traffic.

If a UDR redirects traffic to a firewall or virtual appliance, the traffic follows that configured next hop instead.

NAT Gateway does not override custom routing decisions.

### NAT Gateway vs Azure Firewall

| NAT Gateway | Azure Firewall |
| :--- | :--- |
| Outbound address translation | Centralized traffic inspection |
| Does not provide application filtering | Supports application and network rules |
| No inbound DNAT | Supports DNAT |
| Subnet-level association | Routing-based traffic forwarding |
| Predictable outbound public IP | Security and traffic control |

---

## 2.15 Default Outbound Access and Private Subnets

Default outbound access is a legacy Azure mechanism that can provide implicit internet connectivity to certain virtual machines without an explicitly configured outbound solution.

### Limitations of Default Outbound Access

- Public outbound IP is not customer-controlled.
- Outbound IP can change.
- Unsuitable for predictable enterprise connectivity.
- Not recommended for production workloads.

Azure is moving toward private subnets and explicit outbound connectivity.

New deployments should not depend on implicit outbound internet access.

### Explicit Outbound Connectivity Methods

| Method | Purpose |
| :--- | :--- |
| NAT Gateway | Managed subnet-level outbound connectivity |
| VM Public IP | Resource-level public connectivity |
| Standard Load Balancer Outbound Rules | Explicit outbound SNAT |
| Azure Firewall | Inspected outbound connectivity |
| Network Virtual Appliance | Custom outbound routing and translation |

### Private Subnet

A private subnet disables default outbound access for resources within that subnet.

A private subnet can still access the internet through an explicitly configured outbound mechanism.

### Important Difference from AWS

Azure does not classify subnets as public or private solely based on the presence of an Internet Gateway route.

Azure internet connectivity depends on:

- Effective routes
- Public IP configuration
- Explicit outbound connectivity
- Network security rules
- Private subnet configuration

An Azure subnet can contain resources with different public connectivity configurations.

---

## 2.16 Subnet Delegation

Subnet delegation grants a supported Azure service permission to manage specific networking configurations within a subnet.

It enables Platform-as-a-Service resources to integrate with customer-managed virtual networks.

### Common Delegated Services

| Service | Delegation |
| :--- | :--- |
| App Service VNet Integration | Microsoft.Web/serverFarms |
| PostgreSQL Flexible Server | Microsoft.DBforPostgreSQL/flexibleServers |
| Azure Container Instances | Microsoft.ContainerInstance/containerGroups |
| Azure DNS Private Resolver | Microsoft.Network/dnsResolvers |
| Azure Container Apps Workload Profiles | Microsoft.App/environments |

### How Delegation Works

1. A subnet is created.
2. A supported service delegation is configured.
3. The Azure service deploys or integrates networking resources.
4. Service-specific network requirements are enforced.

### Important Considerations

- Delegation does not automatically provide internet connectivity.
- Delegation does not replace NSGs or routing.
- Some delegated subnets must be dedicated to one service.
- Supported resources depend on the delegation type.
- Delegation removal may require deleting associated service resources.

### Subnet Delegation vs Private Endpoint

| Subnet Delegation | Private Endpoint |
| :--- | :--- |
| Enables service integration with a subnet | Provides a private IP for a service endpoint |
| Service manages required network configuration | Creates a private endpoint network interface |
| Used for supported service deployments | Used to access supported services privately |

---

## 2.17 Azure Virtual Network Manager

Azure Virtual Network Manager (AVNM) provides centralized administration of virtual networks across Azure regions, subscriptions, and supported tenant configurations.

It is designed for organizations managing large-scale network infrastructure.

### Core Components

| Component | Purpose |
| :--- | :--- |
| Network Manager | Centralized management resource |
| Scope | Defines managed subscriptions or management groups |
| Network Group | Logical collection of virtual networks |
| Connectivity Configuration | Defines network topology |
| Security Admin Configuration | Defines centralized security rules |
| Routing Configuration | Manages user-defined routes at scale |
| IPAM | Centrally manages address allocation |
| Deployment | Applies configurations to target regions |

### Architecture

```mermaid
flowchart TD
    A["Network Manager"]
    B["Network Groups"]
    C["Connectivity"]
    D["Security Admin"]
    E["Routing"]
    F["Managed VNets"]

    A --> B
    B --> C
    B --> D
    B --> E
    C --> F
    D --> F
    E --> F

    classDef node fill:#DBEAFE,stroke:#0078D4,color:#000000
    class A,B,C,D,E,F node
```

### Network Groups

Virtual networks can be added to network groups using:

#### Static Membership

Virtual networks are manually selected.

#### Dynamic Membership

Azure Policy evaluates conditions and automatically manages network group membership.

Example conditions:

- Subscription
- Resource group
- Resource tags
- Region

### Connectivity Configurations

#### Mesh Topology

Virtual networks in a network group receive direct connectivity according to the deployed configuration.

```mermaid
flowchart LR
    A["VNet-A"]
    B["VNet-B"]
    C["VNet-C"]

    A <--> B
    B <--> C
    C <--> A

    classDef node fill:#DBEAFE,stroke:#0078D4,color:#000000
    class A,B,C node
```

#### Hub-and-Spoke Topology

A central hub provides connectivity to multiple spoke virtual networks.

AVNM can also enable direct spoke connectivity when configured.

### Security Admin Rules

Security admin rules are evaluated before applicable NSG rules.

| Action | Behavior |
| :--- | :--- |
| Allow | Continues to NSG evaluation |
| Always Allow | Bypasses subsequent NSG evaluation |
| Deny | Blocks traffic before NSG evaluation |

Other applicable network and application security controls may still affect traffic.

### Routing Configuration

AVNM routing configurations enable centralized orchestration of user-defined routes across managed networks.

Use cases:

- Centralized firewall routing
- Standardized routing policies
- Consistent network traffic paths
- Large-scale hub-and-spoke deployments

### IP Address Management

AVNM IPAM provides centralized address pools.

Benefits:

- Automated address allocation
- Prevention of overlapping address spaces
- Centralized address utilization tracking
- Improved enterprise network planning

### Reachability Verification

Reachability verification analyzes network configurations to identify whether a supported source can reach a destination.

It helps identify policies and configurations that prevent connectivity.

### Deployment Process

1. Define the management scope.
2. Create network groups.
3. Create required configurations.
4. Deploy configurations to target regions.
5. Verify deployment status.
6. Monitor network connectivity.

Creating a configuration alone does not apply it to the target networks.

---

## 2.18 Virtual Network Encryption

Azure Virtual Network Encryption provides encryption for supported VM-to-VM network traffic using platform-managed encryption capabilities.

It helps protect eligible traffic within supported virtual network configurations.

### Benefits

- Encryption in transit
- Reduced dependency on application-managed network encryption
- Improved compliance capabilities
- Additional network protection

### Requirements

- Supported VM sizes
- Accelerated Networking support
- Compatible virtual network configuration
- Supported regional and platform capabilities

### Important Considerations

- Encryption coverage depends on the supported traffic path.
- Not all Azure services and endpoints are covered.
- Unsupported resources may behave differently depending on enforcement configuration.
- VNet encryption does not replace HTTPS, TLS, or application-level encryption.

Review current Microsoft documentation before enabling encryption in production networks.

---

## 2.19 Azure Platform IP Address

Azure uses the following special virtual IP address:

```text
168.63.129.16
```

This address provides communication with Azure platform services.

### Functions

- Azure-provided DNS
- VM agent communication
- DHCP-related platform functionality
- Azure Load Balancer health probes

### Characteristics

- Azure-managed virtual IP address
- Consistent across Azure regions
- Special platform routing behavior
- Not subject to ordinary user-defined route handling

### Important Considerations

Blocking required platform communication can affect:

- VM provisioning
- VM extensions
- DNS resolution
- Load Balancer health probes
- Azure management operations

Azure provides service tags such as `AzurePlatformDNS` and `AzureLoadBalancer` for supported security rule scenarios.

---

## 2.20 DHCP in Azure Virtual Networks

Azure provides managed DHCP functionality for virtual machines.

DHCP supplies:

- Private IP configuration
- Subnet information
- Default gateway
- DNS configuration

### Static Private IP in Azure

When a static private IP is configured on an Azure NIC, Azure reserves the selected address for that IP configuration.

The guest operating system generally continues receiving its primary network configuration through DHCP.

### Recommended Configuration

```mermaid
flowchart TD
    A["Azure NIC Configuration"]
    B["Azure DHCP"]
    C["Guest Operating System"]

    A --> B --> C

    classDef node fill:#DBEAFE,stroke:#0078D4,color:#000000
    class A,B,C node
```

Avoid manually configuring a different primary private IP address inside the operating system.

An incorrect guest IP configuration can cause loss of connectivity.

### Custom DHCP Server

Azure supports specific scenarios where a DHCP server deployed on an Azure VM serves on-premises clients through a DHCP relay agent.

Azure VNets do not provide traditional unrestricted broadcast-based networking.

A custom DHCP server should not be treated as a direct replacement for Azure-managed DHCP for Azure virtual machines.

---

## 2.21 MTU and TCP/IP Performance Tuning

Azure network performance depends on multiple factors.

### Performance Factors

- VM size
- VM network bandwidth limits
- Accelerated Networking
- Packet size
- Connection count
- TCP window size
- Network latency
- Packet loss
- Application behavior

### Maximum Transmission Unit

MTU defines the maximum IP packet size supported by a network interface without fragmentation.

A common Ethernet MTU is 1500 bytes.

Larger MTU configurations are supported in certain Azure networking scenarios.

### Maximum Segment Size

For a standard IPv4 TCP connection:

```text
MTU = 1500 bytes

IPv4 Header = 20 bytes
TCP Header  = 20 bytes

TCP MSS = 1460 bytes
```

Additional encapsulation and protocol headers can reduce the effective payload size.

### TCP Performance Tuning

Common optimization techniques include:

- Enabling Accelerated Networking
- Using appropriate VM sizes
- Optimizing TCP receive and send buffers
- Reusing network connections
- Configuring appropriate MTU values
- Monitoring packet loss
- Reducing unnecessary network hops

### Linux Verification Commands

```bash
ip link show
```

```bash
ss -ti
```

```bash
ip -s link
```

```bash
sysctl net.ipv4.tcp_rmem
```

```bash
sysctl net.ipv4.tcp_wmem
```

### Important Consideration

Adding multiple NICs does not automatically multiply the aggregate network bandwidth available to a VM.

VM-level networking limits must be considered.

---

## 2.22 Hub-and-Spoke Architecture

Hub-and-Spoke is a widely used enterprise network topology in Azure.

A centralized hub VNet contains shared networking services, while spoke VNets contain application workloads.

### Architecture

```mermaid
flowchart TD
    A["On-Premises"]
    B["Hub VNet"]
    C["Development Spoke"]
    D["Production Spoke"]
    E["Testing Spoke"]

    A <--> B
    B <--> C
    B <--> D
    B <--> E

    classDef node fill:#DBEAFE,stroke:#0078D4,color:#000000
    class A,B,C,D,E node
```

### Hub Components

- Azure Firewall
- VPN Gateway
- ExpressRoute Gateway
- Azure Bastion
- DNS Private Resolver
- Network Virtual Appliances

### Spoke Components

- Virtual Machines
- Application workloads
- AKS clusters
- Private Endpoints
- Databases
- Internal Load Balancers

### Benefits

- Centralized security
- Centralized hybrid connectivity
- Shared networking services
- Workload isolation
- Simplified enterprise network management
- Scalable infrastructure

### North-South Traffic

Traffic entering or leaving the enterprise network.

Example:

```text
On-Premises
    |
VPN Gateway
    |
Hub VNet
    |
Spoke VNet
    |
Application
```

### East-West Traffic

Traffic between internal workloads or spoke networks.

Example:

```text
Development Spoke
    |
Azure Firewall
    |
Production Spoke
```

### Spoke-to-Spoke Connectivity

Spoke-to-spoke connectivity can be implemented using:

- Direct VNet Peering
- Azure Firewall with appropriate UDRs
- Network Virtual Appliances
- AVNM direct connectivity

Basic hub-and-spoke peering is not automatically transitive.

### Hub-and-Spoke vs Mesh

| Hub-and-Spoke | Mesh |
| :--- | :--- |
| Centralized topology | Distributed connectivity |
| Supports centralized inspection | Supports direct connectivity |
| Simplifies shared services | Reduces intermediary network hops |
| Suitable for enterprise security | Suitable for direct workload communication |

---

## 2.23 Virtual Network Limits and Quotas

Azure networking resources have platform limits and subscription quotas.

### Important Limits to Review

- Virtual networks per subscription and region
- Subnets per virtual network
- Address prefixes per virtual network
- Peerings per virtual network
- Private IP addresses per NIC
- Public IP addresses per subscription
- NICs per virtual machine
- NSG rules
- Route table entries
- NAT Gateway public IP capacity
- Network Manager configuration limits
- VM network bandwidth

### Fixed Limits vs Adjustable Quotas

| Type | Description |
| :--- | :--- |
| Fixed Limit | Platform-defined restriction |
| Adjustable Quota | May be increased through a quota request |

### Checking Azure Quotas

Navigate to:

Azure Portal → Quotas

Select the relevant subscription, region, and resource provider.

> [!IMPORTANT]
> Azure limits can change and may differ by SKU, region, subscription, and enabled features. Always verify the official networking limits documentation before designing production infrastructure.

---

## 2.24 Virtual Network Monitoring

Azure provides monitoring and diagnostic services for network infrastructure.

### Monitoring Services

| Service | Purpose |
| :--- | :--- |
| Azure Monitor | Centralized metrics and monitoring |
| Network Watcher | Network diagnostics |
| Connection Monitor | Continuous connectivity monitoring |
| VNet Flow Logs | Network flow visibility |
| Traffic Analytics | Network traffic analysis |
| Log Analytics | Log querying and analysis |
| Azure Resource Health | Resource health information |

### Virtual Network Flow Logs

VNet Flow Logs provide information about network flows associated with supported virtual network resources.

Flow information can include:

- Source IP address
- Destination IP address
- Source port
- Destination port
- Protocol
- Traffic direction
- Flow state
- Traffic statistics

Flow logs can be stored in Azure Storage and analyzed using supported analytics integrations.

### NSG Flow Logs

NSG Flow Logs are a legacy capability being retired.

New deployments should use Virtual Network Flow Logs.

### Connection Monitor

Connection Monitor continuously tests network connectivity between supported source and destination endpoints.

It helps monitor:

- Reachability
- Latency
- Packet loss
- Connectivity changes

Detailed monitoring configuration is covered in Module 16.

---

## 2.25 Virtual Network Troubleshooting

Azure networking troubleshooting involves identifying failures across routing, security, DNS, connectivity, and application layers.

### Common Connectivity Problems

| Problem | Possible Cause |
| :--- | :--- |
| VM cannot access internet | Missing explicit outbound connectivity |
| VM cannot communicate with another VM | NSG, routing or guest firewall |
| VNet Peering fails | Overlapping address spaces or permissions |
| Peered VNet unreachable | Peering configuration or route issue |
| DNS resolution fails | Incorrect DNS configuration |
| Public IP unreachable | NSG or application configuration |
| Slow network performance | VM bandwidth, latency or packet loss |
| Subnet cannot be deleted | Existing resource dependencies |
| VNet cannot be deleted | Connected resources or service associations |
| SMTP connection fails | Azure outbound SMTP restrictions |

### Troubleshooting Tools

| Tool | Purpose |
| :--- | :--- |
| IP Flow Verify | Evaluates applicable NSG rules |
| Next Hop | Identifies the selected route next hop |
| Effective Routes | Displays combined routing information |
| Effective Security Rules | Displays applicable security rules |
| Connection Troubleshoot | Diagnoses supported connectivity paths |
| Packet Capture | Captures network packets |
| Connection Monitor | Continuously monitors connectivity |
| AVNM Reachability Verification | Analyzes network reachability configurations |

### Linux Troubleshooting Commands

```bash
ip addr
ip route
ip neigh
ping -c 4 DESTINATION_IP
tracepath DESTINATION_IP
ss -tuln
resolvectl status
curl -v http://DESTINATION_IP
```

Some commands may require additional operating system packages.

### Recommended Troubleshooting Sequence

```mermaid
flowchart TD
    A["Check IP Configuration"]
    B["Check Effective Routes"]
    C["Check NSG Rules"]
    D["Check Guest Firewall"]
    E["Check Application Port"]
    F["Check DNS"]

    A --> B --> C --> D --> E --> F

    classDef node fill:#DBEAFE,stroke:#0078D4,color:#000000
    class A,B,C,D,E,F node
```

---

## 2.26 Virtual Network Best Practices

### Network Design

- Use non-overlapping IP address spaces.
- Reserve address space for future growth.
- Use centralized IP address management.
- Design separate workload subnets.
- Plan dedicated networking service subnets.
- Consider multi-region and hybrid connectivity.

### Security

- Avoid unnecessary public IP addresses.
- Use least privilege NSG rules.
- Use private endpoints for supported sensitive services.
- Implement centralized inspection where required.
- Protect management access.
- Encrypt sensitive application traffic.

### Connectivity

- Use explicit outbound connectivity.
- Use NAT Gateway for scalable outbound connectivity where appropriate.
- Implement hub-and-spoke architectures for shared services.
- Review gateway transit and routing requirements.
- Avoid unintended transitive connectivity assumptions.

### Performance

- Use Accelerated Networking where supported.
- Select appropriate VM sizes.
- Monitor latency and packet loss.
- Optimize application connection reuse.
- Review MTU requirements.

### Operations

- Use Infrastructure as Code.
- Maintain network architecture documentation.
- Monitor effective routes and security rules.
- Enable appropriate network logging.
- Review service limits and quotas.
- Use standardized resource naming and tagging.
- Monitor networking and data transfer costs.

---

# 🧪 Integrated Lab — Enterprise Azure Virtual Network Architecture

## Lab Objective

Build an enterprise-style Azure network environment that demonstrates virtual network planning, subnet configuration, network interfaces, private connectivity, centralized network management, outbound connectivity, and network troubleshooting.

The lab uses the Azure Portal for infrastructure configuration and Linux commands for verification.

---

## Lab Architecture

```mermaid
flowchart TD
    A["Administrator"]
    B["Hub VM"]
    C["Hub VNet"]
    D["Dev VNet"]
    E["Prod VNet"]
    F["Private Dev VM"]
    G["Private Prod VM"]
    H["NAT Gateway"]
    I["Internet"]
    J["Network Manager"]

    A -->|SSH| B
    B --- C
    C <-->|Peering| D
    C <-->|Peering| E
    D --- F
    E --- G
    G --> H
    H --> I
    J -.-> C
    J -.-> D
    J -.-> E

    classDef node fill:#DBEAFE,stroke:#0078D4,color:#000000
    class A,B,C,D,E,F,G,H,I,J node
```

---

## Lab Resource Configuration

### Virtual Networks

| VNet | Region | Address Space |
| :--- | :--- | :--- |
| hub-vnet | Central India | 10.0.0.0/16 |
| dev-vnet | Central India | 10.10.0.0/16 |
| prod-vnet | Central India | 10.20.0.0/16 |
| dr-vnet | Southeast Asia | 10.30.0.0/16 |

### Subnets

| VNet | Subnet | CIDR |
| :--- | :--- | :--- |
| hub-vnet | management-subnet | 10.0.1.0/24 |
| dev-vnet | dev-app-subnet | 10.10.1.0/24 |
| prod-vnet | prod-app-subnet | 10.20.1.0/24 |
| prod-vnet | prod-db-subnet | 10.20.2.0/24 |
| prod-vnet | private-endpoint-subnet | 10.20.3.0/24 |
| prod-vnet | delegated-subnet | 10.20.4.0/26 |
| dr-vnet | dr-app-subnet | 10.30.1.0/24 |

### Virtual Machines

| VM | VNet | Public IP |
| :--- | :--- | :--- |
| hub-vm | hub-vnet | Yes |
| dev-vm | dev-vnet | No |
| prod-vm | prod-vnet | No |

The DR VNet does not require a VM unless cross-region application connectivity testing is required.

---

## Step 1: Create Resource Group

Navigate to:

Azure Portal → Resource groups → Create

| Configuration | Value |
| :--- | :--- |
| Resource Group | az700-vnet-lab-rg |
| Region | Central India |

Click **Review + create → Create**.

---

## Step 2: Create Virtual Networks

Navigate to:

Azure Portal → Virtual networks → Create

Create all four virtual networks using the address spaces and subnet configurations defined above.

For the production VNet, configure the workload subnets as private subnets.

Ensure that default outbound access is disabled where applicable.

Keep Azure-provided DNS enabled.

---

## Step 3: Configure Network Security Groups

Create the following NSGs:

| NSG | Associated Subnet |
| :--- | :--- |
| hub-nsg | management-subnet |
| dev-nsg | dev-app-subnet |
| prod-nsg | prod-app-subnet |

### Hub NSG

Allow SSH only from your public IP address.

| Setting | Value |
| :--- | :--- |
| Source | Your Public IP/32 |
| Destination Port | 22 |
| Protocol | TCP |
| Priority | 100 |
| Action | Allow |

### Development and Production NSGs

Configure the following inbound rules in both NSGs:

| Name | Source | Port | Protocol | Action | Priority |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Allow-Lab-SSH | 10.0.1.0/24 | 22 | TCP | Allow | 100 |
| Allow-Lab-HTTP | 10.0.0.0/8 | 80 | TCP | Allow | 110 |
| Allow-Lab-ICMP | 10.0.0.0/8 | * | ICMP | Allow | 120 |
| Deny-Other-Inbound | Any | * | Any | Deny | 200 |

The broad private source range is used only for controlled lab connectivity testing.

Production rules should use narrowly scoped source ranges.

Associate each NSG with its corresponding subnet.

---

## Step 4: Create Virtual Machines

Navigate to:

Azure Portal → Virtual machines → Create

Create the three virtual machines.

### Common Configuration

| Configuration | Value |
| :--- | :--- |
| Image | Ubuntu Server 24.04 LTS |
| Authentication | SSH Public Key |
| Username | azureuser |
| Size | Available low-cost VM size |
| NIC NSG | None |

Subnet-level NSGs provide network security.

Enable Accelerated Networking only if supported by the selected VM size.

Record all assigned private IP addresses.

Example:

```text
hub-vm  = 10.0.1.4
dev-vm  = 10.10.1.4
prod-vm = 10.20.1.4
```

Use actual assigned IP addresses throughout the lab.

---

## Step 5: Configure Static Private IP Addresses

Open:

Virtual machines → prod-vm → Networking → Network settings

Select the attached network interface.

Navigate to:

IP configurations → ipconfig1

Configure:

| Setting | Value |
| :--- | :--- |
| Allocation | Static |
| Private IP | 10.20.1.10 |

Ensure the selected IP is available.

Save the configuration.

Restart or renew guest network configuration if required.

---

## Step 6: Configure a Secondary IP Address

Open the production VM network interface.

Navigate to:

IP configurations → Add

| Configuration | Value |
| :--- | :--- |
| Name | ipconfig2 |
| Private IP Allocation | Static |
| Private IP | 10.20.1.20 |
| Public IP | None |

Save the configuration.

The NIC now contains two private IP configurations.

After connectivity is established in the following steps, configure the secondary IP inside the Linux guest if required.

---

## Step 7: Configure Regional VNet Peering

Open `hub-vnet`.

Navigate to:

Peerings → Add

Create bidirectional peering between:

```text
hub-vnet <--> dev-vnet
hub-vnet <--> prod-vnet
```

Enable virtual network access in both directions.

Leave gateway transit and forwarded traffic options disabled for this basic topology.

Verify that all peering connections show:

```text
Connected
```

---

## Step 8: Configure Global VNet Peering

Open `hub-vnet`.

Create bidirectional peering between:

```text
hub-vnet <--> dr-vnet
```

Verify that the connection status is **Connected**.

Inspect the hub VM NIC effective routes and verify that the DR network address space is present.

An optional DR VM can be deployed to test cross-region communication.

---

## Step 9: Test Hub-and-Spoke Connectivity

Connect to the hub VM.

```bash
ssh -i azure-key.pem azureuser@HUB_PUBLIC_IP
```

Test development connectivity:

```bash
ping -c 4 10.10.1.4
```

Test production connectivity:

```bash
ping -c 4 10.20.1.10
```

Both connections should succeed.

### Test Spoke-to-Spoke Connectivity

Use Azure Portal Run Command on `dev-vm`:

```bash
ping -c 4 -W 2 10.20.1.10
```

Expected result:

```text
Destination unreachable or packet loss
```

This demonstrates that VNet Peering is non-transitive by default.

---

## Step 10: Verify Secondary Private IP Configuration

Open `prod-vm` in Azure Portal.

Navigate to:

Operations → Run command → RunShellScript

Identify the network interface:

```bash
ip -br addr
```

Configure the secondary address temporarily.

Replace `eth0` with the actual interface name.

```bash
sudo ip addr add 10.20.1.20/24 dev eth0
```

Verify:

```bash
ip addr show eth0
```

From the hub VM:

```bash
ping -c 4 10.20.1.20
```

The secondary address should be reachable when the Azure NIC, guest configuration, and security rules are correct.

The temporary Linux IP configuration does not persist after reboot.

---

## Step 11: Create Public IP Prefix

Navigate to:

Azure Portal → Public IP prefixes → Create

| Configuration | Value |
| :--- | :--- |
| Name | prod-public-prefix |
| Region | Central India |
| SKU | Standard |
| IP Version | IPv4 |
| Prefix Size | /31 |

Use compatible availability zone settings.

Create the public IP prefix.

This reserves a small contiguous public IPv4 address range for the lab.

> [!WARNING]
> Public IP prefixes incur charges for reserved addresses.

---

## Step 12: Create Azure NAT Gateway

Navigate to:

Azure Portal → NAT gateways → Create

| Configuration | Value |
| :--- | :--- |
| Name | prod-nat-gateway |
| Region | Central India |
| SKU | Standard |
| Resource Group | az700-vnet-lab-rg |

Under outbound IP configuration, select the compatible public IP prefix created previously.

Associate NAT Gateway with:

```text
prod-vnet → prod-app-subnet
```

Click **Review + create → Create**.

---

## Step 13: Verify NAT Gateway Connectivity

Open `prod-vm`.

Navigate to:

Operations → Run command → RunShellScript

Execute:

```bash
curl --max-time 15 https://api.ipify.org
```

Expected result:

The output should be one of the public IP addresses within the configured NAT Gateway public IP prefix.

Check the VM's private IP:

```bash
ip -br addr
```

Observe that:

- The VM has private IP addresses.
- The VM has no individual public IP resource.
- Internet traffic uses the NAT Gateway public IP range.

---

## Step 14: Configure Subnet Delegation

Open `prod-vnet`.

Navigate to:

Subnets → delegated-subnet

Under subnet delegation, select:

```text
Microsoft.Web/serverFarms
```

Save the configuration.

This prepares the subnet for supported Azure App Service VNet Integration.

No App Service deployment is required for this configuration exercise.

Verify the delegation in the subnet properties.

---

## Step 15: Modify VNet Address Space

Open `dev-vnet`.

Navigate to:

Address space → Add

Add:

```text
10.11.0.0/16
```

Save the configuration.

Create an additional subnet:

| Configuration | Value |
| :--- | :--- |
| Subnet Name | dev-expansion-subnet |
| Address Range | 10.11.1.0/24 |

Open the corresponding peering connections and synchronize them where required.

Verify that the updated address range appears in the effective routes of the hub VM.

---

## Step 16: Configure IPv6 Dual-Stack Networking

Create an additional empty virtual network for this exercise.

| Configuration | Value |
| :--- | :--- |
| VNet Name | dualstack-vnet |
| IPv4 Address Space | 10.50.0.0/16 |
| IPv6 Address Space | fd00:50::/48 |
| Subnet Name | dualstack-subnet |
| IPv4 Subnet | 10.50.1.0/24 |
| IPv6 Subnet | fd00:50:1::/64 |

Verify both IPv4 and IPv6 address spaces in the VNet and subnet properties.

For an optional full connectivity test, deploy a supported dual-stack VM and configure an IPv6 NIC IP configuration.

The basic exercise does not require an additional VM.

---

## Step 17: Configure Subnet Peering

Create two empty virtual networks.

| VNet | Address Space | Subnet |
| :--- | :--- | :--- |
| subnet-peer-a | 10.60.0.0/16 | 10.60.1.0/24 |
| subnet-peer-b | 10.70.0.0/16 | 10.70.1.0/24 |

Add an additional subnet to each VNet.

Navigate to the peering configuration.

Where subnet peering is supported, select only the required subnets instead of the entire virtual network.

Verify the selected subnet connectivity configuration.

> [!NOTE]
> Perform this exercise only when subnet peering is available in your subscription and region. Otherwise, review the official configuration documentation.

---

## Step 18: Create Azure Virtual Network Manager

Navigate to:

Azure Portal → Network managers → Create

| Configuration | Value |
| :--- | :--- |
| Name | az700-network-manager |
| Region | Central India |
| Scope | Current Subscription |
| Features | Connectivity and Security Admin |

Create the Network Manager.

---

## Step 19: Create a Network Group

Open the Network Manager.

Navigate to:

Network groups → Create

| Configuration | Value |
| :--- | :--- |
| Name | application-spokes |
| Membership | Static |

Add:

- dev-vnet
- prod-vnet

Save the network group.

---

## Step 20: Configure Managed Hub-and-Spoke Connectivity

Navigate to:

Network Manager → Configurations → Create connectivity configuration

Configure:

| Setting | Value |
| :--- | :--- |
| Name | managed-hub-spoke |
| Topology | Hub-and-Spoke |
| Hub | hub-vnet |
| Network Group | application-spokes |
| Direct Spoke Connectivity | Enabled |

Review how the configuration handles existing manual peerings.

Retain existing peerings unless the documented configuration workflow requires otherwise.

Create the configuration.

Navigate to:

Deployments → Deploy configuration

Select:

```text
Region: Central India
Configuration: managed-hub-spoke
```

Deploy and wait for successful completion.

---

## Step 21: Verify Direct Spoke Connectivity

Open `dev-vm` using Azure Portal Run Command.

Execute:

```bash
ping -c 4 10.20.1.10
```

Expected result:

```text
Successful communication
```

The managed direct connectivity configuration enables communication between the selected spoke networks.

This differs from the earlier basic non-transitive hub-and-spoke peering topology.

---

## Step 22: Configure Security Admin Rules

Open the Network Manager.

Navigate to:

Configurations → Create security admin configuration

Create a configuration named:

```text
enterprise-security
```

Create a rule collection targeting `application-spokes`.

Add a security admin rule:

| Configuration | Value |
| :--- | :--- |
| Name | Deny-Telnet |
| Direction | Inbound |
| Protocol | TCP |
| Source | Any |
| Destination | Any |
| Destination Port | 23 |
| Action | Deny |
| Priority | 100 |

Deploy the configuration to Central India.

Verify the deployment status.

This demonstrates centralized enforcement of network security policies across multiple VNets.

---

## Step 23: Explore IP Address Management

Open Azure Virtual Network Manager.

Navigate to its IP Address Management section.

Where supported, create a root IP address pool:

```text
Pool Name: enterprise-address-pool
Address Space: 10.80.0.0/16
```

Create a child pool:

```text
Pool Name: development-pool
Address Space: 10.80.0.0/20
```

Review:

- Allocated address space
- Available address space
- Parent and child pool relationships
- Supported VNet allocation options

Do not allocate ranges that overlap existing enterprise networks.

---

## Step 24: Inspect Accelerated Networking

Open the network interface of `prod-vm`.

Navigate to the NIC properties and inspect Accelerated Networking status.

If the VM size supports Accelerated Networking:

1. Stop and deallocate the VM if required.
2. Enable Accelerated Networking.
3. Start the VM.
4. Verify the configuration.

Inside the Linux VM:

```bash
ip link show
```

```bash
ls /sys/class/net
```

If available:

```bash
lspci
```

Inspect the available network interfaces and hardware devices.

Skip activation if the selected low-cost VM size does not support the feature.

---

## Step 25: Verify IP Forwarding

Open the production VM NIC.

Inspect the IP forwarding setting.

Inside the VM:

```bash
sysctl net.ipv4.ip_forward
```

For a temporary configuration demonstration:

1. Enable IP forwarding on the Azure NIC.
2. Enable forwarding inside Linux.

```bash
sudo sysctl -w net.ipv4.ip_forward=1
```

Verify the setting:

```bash
sysctl net.ipv4.ip_forward
```

Restore the original setting after verification.

```bash
sudo sysctl -w net.ipv4.ip_forward=0
```

Disable IP forwarding on the NIC.

A complete NVA forwarding and custom routing implementation will be covered in Module 04.

---

## Step 26: Explore Virtual Network Encryption

Open the virtual network settings and locate the supported encryption configuration.

Review:

- Encryption availability
- Supported VM requirements
- Enforcement options
- Accelerated Networking requirements

Do not enable encryption on the existing lab VNets unless all required resources are compatible.

A full encryption deployment may require different VM sizes and additional charges.

---

## Step 27: Verify Azure Platform Networking

From the hub VM:

```bash
ip addr
```

```bash
ip route
```

```bash
resolvectl status
```

Retrieve Azure VM metadata:

```bash
curl --noproxy "*" \
  -H "Metadata:true" \
  "http://169.254.169.254/metadata/instance/compute/name?api-version=2021-02-01&format=text"
```

Expected result:

```text
hub-vm
```

Review the Azure-provided DNS configuration associated with:

```text
168.63.129.16
```

This demonstrates Azure-managed network configuration and platform communication.

---

## Step 28: Verify Network Performance

From the hub VM:

```bash
ping -c 10 10.20.1.10
```

Check MTU:

```bash
ip link show
```

Check interface statistics:

```bash
ip -s link
```

Inspect TCP connection information:

```bash
ss -ti
```

Observe:

- Network latency
- Packet loss
- Interface MTU
- Interface statistics
- TCP connection characteristics

---

## Step 29: Configure Virtual Network Flow Logs

Create a compatible Standard Storage Account.

Navigate to:

Network Watcher → Flow logs → Create

Configure:

| Configuration | Value |
| :--- | :--- |
| Flow Log Type | Virtual Network |
| Target Resource | prod-vnet |
| Storage Account | Lab Storage Account |

Enable the flow log.

Generate traffic between the virtual machines.

After the required collection interval, inspect the flow log files in the Storage Account.

Traffic Analytics can optionally be enabled using a compatible Log Analytics workspace.

Additional monitoring charges may apply.

---

## Step 30: Troubleshoot Network Connectivity

### Effective Routes

Open the production VM NIC.

Navigate to:

Effective routes

Verify:

- Local VNet routes
- Peered VNet routes
- Default routes
- Managed connectivity routes

### Effective Security Rules

Navigate to:

Effective security rules

Review applicable NSG rules.

### IP Flow Verify

Open Network Watcher.

Configure an inbound TCP test:

| Configuration | Value |
| :--- | :--- |
| Virtual Machine | prod-vm |
| Local IP | 10.20.1.10 |
| Local Port | 80 |
| Remote IP | 10.0.1.4 |
| Remote Port | 52000 |
| Protocol | TCP |

Verify whether the applicable NSG rules allow the connection.

### Next Hop

Configure:

| Configuration | Value |
| :--- | :--- |
| Source VM | hub-vm |
| Destination IP | 10.20.1.10 |

Verify the selected next hop.

### Connection Troubleshoot

Use Network Watcher Connection Troubleshoot to inspect supported connectivity paths between the hub and production virtual machines.

---

## Lab Verification

| Test | Expected Result |
| :--- | :--- |
| VNet and Subnet Creation | Successful |
| Static Private IP | Configured |
| Secondary Private IP | Reachable |
| Regional VNet Peering | Connected |
| Global VNet Peering | Connected |
| Hub-to-Spoke Connectivity | Successful |
| Initial Spoke-to-Spoke Connectivity | Blocked by missing connectivity path |
| NAT Gateway Outbound Access | Successful |
| Public IP Prefix | Configured |
| Subnet Delegation | Configured |
| Address Space Expansion | Successful |
| Peering Synchronization | Successful |
| Dual-Stack Address Configuration | Verified |
| Subnet Peering | Configured where supported |
| AVNM Network Group | Created |
| Managed Spoke Connectivity | Successful |
| Security Admin Rules | Deployed |
| IPAM | Configured where supported |
| Accelerated Networking | Verified where supported |
| IP Forwarding | Verified |
| VNet Encryption | Configuration reviewed |
| Azure Platform Communication | Verified |
| Network Performance | Inspected |
| Virtual Network Flow Logs | Configured |
| Network Watcher Diagnostics | Verified |

---

## Resource Cleanup

Perform cleanup in the following order:

1. Disable and delete Virtual Network Flow Logs.
2. Delete optional Traffic Analytics configurations.
3. Remove Network Manager deployments.
4. Delete Network Manager configurations.
5. Remove IPAM allocations and pools.
6. Delete Network Manager network groups.
7. Delete Azure Virtual Network Manager.
8. Delete virtual machines and managed disks.
9. Remove NAT Gateway subnet associations.
10. Delete NAT Gateway.
11. Delete Public IP Prefix and unused Public IP resources.
12. Delete VNet Peering connections.
13. Delete the lab resource group.
14. Verify that all lab resources have been removed.

> [!WARNING]
> Virtual Machines, Public IP Addresses, Public IP Prefixes, NAT Gateway, Azure Virtual Network Manager, peering traffic, storage, and monitoring services may incur charges.
>
> Complete the lab in stages and remove chargeable resources immediately after testing.

---

## 📌 Key Takeaways

- Azure Virtual Networks provide logical network isolation.
- Address planning is essential for scalable network architecture.
- Subnets support routing, security, delegation, and connectivity configurations.
- Network interfaces support multiple IP configurations.
- Accelerated Networking improves supported VM network performance.
- IP forwarding enables virtual network appliance scenarios.
- VNet Peering provides private connectivity but is non-transitive by default.
- Global VNet Peering enables cross-region connectivity.
- Subnet peering provides granular connectivity.
- NAT Gateway provides explicit outbound internet connectivity.
- Azure Virtual Network Manager centralizes enterprise network management.
- Hub-and-Spoke supports centralized network services and workload isolation.
- Network Watcher and Virtual Network Flow Logs provide network visibility.

---

## 📖 Official References

- [Azure Virtual Network Documentation](https://learn.microsoft.com/en-us/azure/virtual-network/)
- [Azure Virtual Network Overview](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-networks-overview)
- [Azure Virtual Network FAQ](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-networks-faq)
- [Manage Virtual Networks](https://learn.microsoft.com/en-us/azure/virtual-network/manage-virtual-network)
- [Manage Subnets](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-network-manage-subnet)
- [Azure IP Addressing](https://learn.microsoft.com/en-us/azure/virtual-network/ip-services/)
- [Public IP Prefixes](https://learn.microsoft.com/en-us/azure/virtual-network/ip-services/public-ip-address-prefix)
- [Azure IPv6 Overview](https://learn.microsoft.com/en-us/azure/virtual-network/ip-services/ipv6-overview)
- [Network Interfaces](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-network-network-interface)
- [Accelerated Networking](https://learn.microsoft.com/en-us/azure/virtual-network/accelerated-networking-overview)
- [Virtual Network Peering](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-network-peering-overview)
- [Azure NAT Gateway](https://learn.microsoft.com/en-us/azure/nat-gateway/nat-overview)
- [Default Outbound Access](https://learn.microsoft.com/en-us/azure/virtual-network/ip-services/default-outbound-access)
- [Subnet Delegation](https://learn.microsoft.com/en-us/azure/virtual-network/subnet-delegation-overview)
- [Azure Virtual Network Manager](https://learn.microsoft.com/en-us/azure/virtual-network-manager/overview)
- [Virtual Network Encryption](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-network-encryption-overview)
- [Azure Platform IP Address](https://learn.microsoft.com/en-us/azure/virtual-network/what-is-ip-address-168-63-129-16)
- [Hub-and-Spoke Architecture](https://learn.microsoft.com/en-us/azure/architecture/networking/architecture/hub-spoke)
- [Azure Network Watcher](https://learn.microsoft.com/en-us/azure/network-watcher/)
- [Virtual Network Flow Logs](https://learn.microsoft.com/en-us/azure/network-watcher/vnet-flow-logs-overview)
- [Azure Networking Limits and Quotas](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/azure-subscription-service-limits)
- [Azure Pricing Calculator](https://azure.microsoft.com/en-us/pricing/calculator/)

---

<div align="center">

**Azure Networking — Zero to Hero | AZ-700**

**Connect. Route. Secure. Deliver.**

[Back to Main Repository](../README.md)

</div>
