
# IP Addressing Table & Subnet Allocation

**Project:** Accounts and Delivery Departments Network  
**Platform:** Cisco Packet Tracer  
**Router:** Cisco 2911  
**Switches:** Cisco Catalyst 2960  
**Network Type:** IPv4 LAN

---

## 1. Network Overview

The network uses the assigned IPv4 network address `192.168.40.0/24`, which is divided into two separate subnets using a `/25` subnet mask.

Each department operates on its own subnet:

- **Accounts Department:** `192.168.40.0/25`
- **Delivery Department:** `192.168.40.128/25`

A Cisco 2911 router connects both departmental networks and enables communication between them.

### General Network Information

| Parameter | Value |
|:---|:---|
| Original Network | `192.168.40.0/24` |
| Original Subnet Mask | `255.255.255.0` |
| New Subnet Mask | `255.255.255.128` |
| CIDR Prefix | `/25` |
| Number of Subnets | 2 |
| Usable Hosts per Subnet | 126 |
| Addressing Method | Static IPv4 |

---

## 2. Subnet Allocation

The original `/24` network is divided into two equal-sized `/25` subnets.

| Network Details | Accounts | Delivery |
|:---|:---|:---|
| Network Address | `192.168.40.0` | `192.168.40.128` |
| Subnet Mask | `255.255.255.128` | `255.255.255.128` |
| CIDR | `/25` | `/25` |
| First Usable IP | `192.168.40.1` | `192.168.40.129` |
| Last Usable IP | `192.168.40.126` | `192.168.40.254` |
| Broadcast Address | `192.168.40.127` | `192.168.40.255` |
| Default Gateway | `192.168.40.1` | `192.168.40.129` |

---

## 3. Accounts Department

**Network Address:** `192.168.40.0/25`

**Subnet Mask:** `255.255.255.128`

**Default Gateway:** `192.168.40.1`

The Accounts department consists of two PCs and one network printer connected to the ACCOUNTS switch.

### Device IP Addressing

| Device | Interface | IP Address | Subnet Mask | Default Gateway |
|:---|:---|:---|:---|:---|
| Router0 | G0/0 | `192.168.40.1` | `255.255.255.128` | N/A |
| PC0 | FastEthernet0 | `192.168.40.2` | `255.255.255.128` | `192.168.40.1` |
| PC1 | FastEthernet0 | `192.168.40.3` | `255.255.255.128` | `192.168.40.1` |
| Printer0 | FastEthernet0 | `192.168.40.4` | `255.255.255.128` | `192.168.40.1` |

### Subnet Summary

- Network ID: `192.168.40.0`
- First Usable Address: `192.168.40.1`
- Last Usable Address: `192.168.40.126`
- Broadcast Address: `192.168.40.127`
- Assigned Devices: 4 (including router interface)

---

## 4. Delivery Department

**Network Address:** `192.168.40.128/25`

**Subnet Mask:** `255.255.255.128`

**Default Gateway:** `192.168.40.129`

The Delivery department consists of two PCs and one network printer connected to the DELIVERY switch.

### Device IP Addressing

| Device | Interface | IP Address | Subnet Mask | Default Gateway |
|:---|:---|:---|:---|:---|
| Router0 | G0/1 | `192.168.40.129` | `255.255.255.128` | N/A |
| PC2 | FastEthernet0 | `192.168.40.130` | `255.255.255.128` | `192.168.40.129` |
| PC3 | FastEthernet0 | `192.168.40.131` | `255.255.255.128` | `192.168.40.129` |
| Printer1 | FastEthernet0 | `192.168.40.132` | `255.255.255.128` | `192.168.40.129` |

### Subnet Summary

- Network ID: `192.168.40.128`
- First Usable Address: `192.168.40.129`
- Last Usable Address: `192.168.40.254`
- Broadcast Address: `192.168.40.255`
- Assigned Devices: 4 (including router interface)

---

## 5. Router Interface Configuration

The Cisco 2911 router (Router0) connects both departmental networks through two Gigabit Ethernet interfaces.

| Router Interface | Connected Department | IP Address | Subnet Mask |
|:---|:---|:---|:---|
| GigabitEthernet0/0 | Accounts | `192.168.40.1` | `255.255.255.128` |
| GigabitEthernet0/1 | Delivery | `192.168.40.129` | `255.255.255.128` |

Both interfaces act as default gateways for their respective departmental networks.

Since both subnets are directly connected to Router0, the router automatically learns both networks as directly connected routes when the interfaces are operational.

---

## 6. Network Addressing Considerations

The following considerations were applied when designing the IP addressing scheme:

1. **Subnet Separation:** Each department operates within a separate subnet.
2. **Default Gateways:** Each subnet uses its corresponding router interface as its default gateway.
3. **Valid Host Addresses:** All assigned IP addresses belong to their respective usable host ranges.
4. **Unique Addresses:** Each network device has a unique IP address.
5. **Network and Broadcast Addresses:** These addresses are reserved and are not assigned to end devices.
6. **Static Addressing:** All PCs and printers use manually assigned IPv4 addresses.

---

## 7. Inter-Department Communication

Communication between the Accounts and Delivery departments is handled by Router0.

When a device sends traffic to another device outside its local subnet, it forwards the traffic to its configured default gateway.

Router0 receives the traffic and forwards it through the appropriate interface to the destination subnet.

### Example Communication Tests

| Source Device | Destination Device | Destination IP |
|:---|:---|:---|
| PC2 (Delivery) | PC0 (Accounts) | `192.168.40.2` |
| PC2 (Delivery) | PC1 (Accounts) | `192.168.40.3` |
| PC3 (Delivery) | PC0 (Accounts) | `192.168.40.2` |
| PC3 (Delivery) | PC1 (Accounts) | `192.168.40.3` |

Connectivity is verified using the ICMP `ping` command.

See the `testing/` directory for connectivity test results.

---

## 8. Conclusion

The IP addressing scheme provides an organized allocation of IPv4 addresses across the Accounts and Delivery departments.

The original `192.168.40.0/24` network is divided into two `/25` subnets, allowing each department to operate within its own network.

The Cisco 2911 router provides communication between the two subnets through its directly connected interfaces.

This addressing plan ensures proper subnet separation, unique device addressing, and appropriate default gateway configuration.

---

**Document:** IP Addressing Table & Subnet Allocation  
**Project:** Accounts and Delivery Departments Network  
**Status:** Addressing Plan Defined
