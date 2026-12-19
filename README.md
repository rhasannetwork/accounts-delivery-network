# Accounts and Delivery Departments Network

A Cisco Packet Tracer project implementing a two-subnet departmental LAN for the Accounts and Delivery departments. The design uses static IPv4 addressing, Cisco Catalyst 2960 switches, and a Cisco 2911 router to provide segmented, inter-department communication.

## Table of Contents

- [Project Overview](#project-overview)
- [Network Objectives](#network-objectives)
- [Network Architecture](#network-architecture)
- [Device Inventory](#device-inventory)
- [IP Addressing](#ip-addressing)
- [Configuration](#configuration)
- [Implementation](#implementation)
- [Connectivity Testing](#connectivity-testing)
- [Repository Structure](#repository-structure)
- [Test Evidence](#test-evidence)
- [Key Outcomes](#key-outcomes)
- [Tools and Technologies](#tools-and-technologies)

## Project Overview

The network separates the organization into two logical departmental segments:

- **Accounts Department:** `192.168.40.0/25`
- **Delivery Department:** `192.168.40.128/25`

A Cisco 2911 router acts as the default gateway for both departments and routes traffic between the subnets. End devices use static IPv4 addresses, and each department has a dedicated Catalyst 2960 access switch.

## Network Objectives

- Build a functioning departmental network using Cisco Packet Tracer.
- Divide `192.168.40.0/24` into two equal `/25` subnets.
- Assign valid, unique IPv4 addresses to all network devices.
- Configure router interfaces as departmental default gateways.
- Connect PCs and printers to their respective departmental switches.
- Verify local and inter-department connectivity using ICMP.
- Document the addressing plan, configuration, topology, and test results.

## Network Architecture

![Network topology](topology/network-topology.png)

```text
                         Cisco 2911 Router0
                         G0/0: 192.168.40.1/25
                         G0/1: 192.168.40.129/25
                              |             |
                  192.168.40.0/25    192.168.40.128/25
                              |             |
                    ACCOUNTS Switch   DELIVERY Switch
                         /   \             /   \
                      PC0  PC1       PC2  PC3
                      Printer0       Printer1
```

## Device Inventory

| Device | Model | Department | Role |
|---|---|---|---|
| Router0 | Cisco 2911 | Shared | Inter-subnet routing and gateways |
| ACCOUNTS | Cisco Catalyst 2960 | Accounts | Local switch connectivity |
| DELIVERY | Cisco Catalyst 2960 | Delivery | Local switch connectivity |
| PC0, PC1 | PC | Accounts | End-user devices |
| PC2, PC3 | PC | Delivery | End-user devices |
| Printer0 | Network Printer | Accounts | Accounts departmental printer |
| Printer1 | Network Printer | Delivery | Delivery departmental printer |

## IP Addressing

The original `192.168.40.0/24` network was divided using a `255.255.255.128` subnet mask.

| Department | Network | CIDR | Usable Range | Broadcast | Gateway |
|---|---|---:|---|---|---|
| Accounts | `192.168.40.0` | `/25` | `.1–.126` | `.127` | `192.168.40.1` |
| Delivery | `192.168.40.128` | `/25` | `.129–.254` | `.255` | `192.168.40.129` |

### Address Assignment

| Device | Interface | IPv4 Address | Subnet Mask | Default Gateway |
|---|---|---|---|---|
| Router0 | GigabitEthernet0/0 | `192.168.40.1` | `255.255.255.128` | N/A |
| PC0 | FastEthernet0 | `192.168.40.2` | `255.255.255.128` | `192.168.40.1` |
| PC1 | FastEthernet0 | `192.168.40.3` | `255.255.255.128` | `192.168.40.1` |
| Printer0 | FastEthernet0 | `192.168.40.4` | `255.255.255.128` | `192.168.40.1` |
| Router0 | GigabitEthernet0/1 | `192.168.40.129` | `255.255.255.128` | N/A |
| PC2 | FastEthernet0 | `192.168.40.130` | `255.255.255.128` | `192.168.40.129` |
| PC3 | FastEthernet0 | `192.168.40.131` | `255.255.255.128` | `192.168.40.129` |
| Printer1 | FastEthernet0 | `192.168.40.132` | `255.255.255.128` | `192.168.40.129` |

For the complete subnet allocation, see [IP Addressing Table](addressing/ip-addressing-table.md).

## Configuration

### Router Interfaces

The Accounts and Delivery LANs are connected directly to separate interfaces on Router0.

```text
interface GigabitEthernet0/0
 description CONNECTION_TO_ACCOUNTS_SWITCH
 ip address 192.168.40.1 255.255.255.128
 no shutdown

interface GigabitEthernet0/1
 description CONNECTION_TO_DELIVERY_SWITCH
 ip address 192.168.40.129 255.255.255.128
 no shutdown
```

Because both networks are directly connected to Router0, the routing table learns both routes automatically when the interfaces are operational.

- [Router configuration](configurations/router-config.txt.txt)
- [Accounts switch configuration](configurations/accounts-switch-config.txt.txt)
- [Delivery switch configuration](configurations/delivery-switch-config.txt.txt)

## Implementation

1. Partitioned the `192.168.40.0/24` address block into two `/25` subnets.
2. Added the Cisco 2911 router and two Catalyst 2960 switches to the Packet Tracer topology.
3. Connected each PC and printer to its departmental switch using Ethernet copper connections.
4. Connected the switch uplinks to Router0's GigabitEthernet0/0 and GigabitEthernet0/1 interfaces.
5. Assigned static IPv4 addresses, subnet masks, and default gateways to the PCs and printers.
6. Configured and enabled both router interfaces.
7. Verified the routing table and interface status.
8. Ran ICMP tests within and between both departmental subnets.

## Connectivity Testing

Verify communication using the Packet Tracer Command Prompt:

```text
ping 192.168.40.2
ping 192.168.40.130
```

### Validation Matrix

| Source | Destination | Purpose | Result |
|---|---|---|---|
| PC0 | PC1 | Accounts local connectivity | Passed |
| PC0 | PC2 | Accounts-to-Delivery routing | Passed |
| PC0 | PC3 | Accounts-to-Delivery routing | Passed |
| PC2 | PC0 | Delivery-to-Accounts routing | Passed |
| PC2 | PC1 | Delivery-to-Accounts routing | Passed |
| PC2 | PC3 | Delivery local connectivity | Passed |

For procedures and additional notes, see [Connectivity Tests](testing/connectivity-tests.md.md).

### Router Validation

```text
show ip interface brief
show ip route
```

The validation confirmed that both router interfaces are active and both departmental networks appear as directly connected routes.

## Repository Structure

```text
.
├── Cisco project.pkt
├── README.md
├── addressing/
│   └── ip-addressing-table.md
├── configurations/
│   ├── accounts-switch-config.txt.txt
│   ├── delivery-switch-config.txt.txt
│   └── router-config.txt.txt
├── screenshots/
├── testing/
│   └── connectivity-tests.md.md
└── topology/
    └── network-topology.png
```

## Test Evidence

The `screenshots` directory contains visual evidence for:

- Network topology
- PC IPv4 configuration
- Successful ping tests
- Router interface status
- Router routing table

## Key Outcomes

- A complete two-department network was successfully designed and documented.
- The `/24` network was allocated without overlap into two usable `/25` subnets.
- Static addressing was applied consistently to all PCs and printers.
- Router0 provided working default-gateway and inter-subnet routing functions.
- Local and cross-department ICMP connectivity was verified successfully.

## Tools and Technologies

- Cisco Packet Tracer
- Cisco IOS
- Cisco 2911 Router
- Cisco Catalyst 2960 Switch
- IPv4 addressing and `/25` subnetting
- Ethernet copper cabling
- ICMP ping testing

<!-- Legacy README content is retained below only for reference and is hidden in rendered Markdown.
````
# Accounts and Delivery Departments Network

A Cisco Packet Tracer implementation of a segmented departmental LAN that provides secure and reliable IPv4 communication between the Accounts and Delivery departments.

## Project Summary

This project demonstrates practical network design, IPv4 subnetting, router-on-a-stick-free inter-VLAN? No VLANs are configured; the design uses routed point-to-point departmental LAN segments. replace

## Table of Contents

1. [Project Overview](#project-overview)
2. [Project Objectives](#project-objectives)
3. [Network Topology](#network-topology)
4. [IP Addressing and Subnetting](#ip-addressing-and-subnetting)
5. [Network Configuration](#network-configuration)
6. [Physical Connectivity](#physical-connectivity)
7. [Connectivity Testing](#connectivity-testing)
8. [Conclusion](#conclusion)
9. [Technologies and Tools](#technologies-and-tools)

---

### 1. Project Overview



This project demonstrates the design and implementation of a small departmental network using Cisco Packet Tracer.



The network connects two departments within an organization



- Accounts Department

- Delivery Department



Each department has its own Cisco Catalyst 2960 switch, two PCs, and one network printer.



A Cisco 2911 router connects both departmental networks and enables communication between the two subnets.



The network uses the IPv4 address range 192.168.40.024, divided into two 25 subnets.



### 2. Project Objectives



The objectives of this project are



- Design a network connecting the Accounts and Delivery departments.

- Provide at least two PCs in each department.

- Use appropriate Cisco routers and switches.

- Divide the assigned network into two subnets.

- Configure IP addresses, subnet masks, and default gateways.

- Connect all devices using appropriate network cables.

- Enable communication between both departments.

- Verify connectivity using ICMP ping tests.



### 3. Network Topology



The network consists of



Device Quantity
--
Cisco 2911 Router 1
Cisco 2960 Switch 2
PCs 4
Network Printers 2



Accounts Department



- Switch ACCOUNTS

- PCs PC0 and PC1

- Printer Printer0

- Router connection Router0 G00

- Network 192.168.40.025



Delivery Department



- Switch DELIVERY

- PCs PC2 and PC3

- Printer Printer1

- Router connection Router0 G01

- Network 192.168.40.12825



Note See 'topologynetwork-topology.png' for the complete network diagram.



### 4. IP Addressing and Subnetting



The assigned network address is



192.168.40.024



The network is divided into two subnets using the subnet mask



255.255.255.128 (25)



Subnet 1 Accounts Department



- Network address 192.168.40.0

- First usable address 192.168.40.1

- Last usable address 192.168.40.126

- Broadcast address 192.168.40.127

- Default gateway 192.168.40.1



Subnet 2 Delivery Department



- Network address 192.168.40.128

- First usable address 192.168.40.129

- Last usable address 192.168.40.254

- Broadcast address 192.168.40.255

- Default gateway 192.168.40.129



Note Detailed device addressing is available in 'addressingip-addressing-table.md'.



### 5. Network Configuration



The Cisco 2911 router uses two Gigabit Ethernet interfaces



- G00 Connected to the Accounts department.

- G01 Connected to the Delivery department.



Each router interface is assigned an IP address that acts as the default gateway for its respective subnet.



Both router interfaces are configured and enabled to allow communication between the two networks.



The switches provide local connectivity between the PCs, printers, and router.



### 6. Physical Connectivity



The network devices are connected using Ethernet connections.



The topology uses



- PC-to-switch connections.

- Printer-to-switch connections.

- Switch-to-router connections.



Appropriate Ethernet cabling is used for the connections.



### 7. Connectivity Testing



Network connectivity is verified using ICMP ping commands.



The primary requirement is to verify that Delivery department PCs can communicate with Accounts department PCs.



The following tests are performed



- PC2 to PC0.

- PC2 to PC1.

- PC3 to PC0.

- PC3 to PC1.



Note Testing results and screenshots are documented in the 'testing' and 'screenshots' directories.



### 8. Conclusion



The project demonstrates the implementation of a basic enterprise network connecting two organizational departments.



Through subnetting, IP addressing, router configuration, and network connectivity testing, the network provides communication between the Accounts and Delivery departments.



The project demonstrates practical understanding of fundamental networking concepts using Cisco Packet Tracer.



### 9. Technologies and Tools



- Cisco Packet Tracer

- Cisco IOS

- IPv4 Addressing

- Subnetting

- Ethernet Networking

- ICMP

- Git and GitHub

-->

