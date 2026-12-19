# Accounts and Delivery Departments Network



#### 1. Project Overview



This project demonstrates the design and implementation of a small departmental network using Cisco Packet Tracer.



The network connects two departments within an organization



- Accounts Department

- Delivery Department



Each department has its own Cisco Catalyst 2960 switch, two PCs, and one network printer.



A Cisco 2911 router connects both departmental networks and enables communication between the two subnets.



The network uses the IPv4 address range 192.168.40.024, divided into two 25 subnets.



#### 2. Project Objectives



The objectives of this project are



- Design a network connecting the Accounts and Delivery departments.

- Provide at least two PCs in each department.

- Use appropriate Cisco routers and switches.

- Divide the assigned network into two subnets.

- Configure IP addresses, subnet masks, and default gateways.

- Connect all devices using appropriate network cables.

- Enable communication between both departments.

- Verify connectivity using ICMP ping tests.



#### 3. Network Topology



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



#### 4. IP Addressing and Subnetting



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



#### 5. Network Configuration



The Cisco 2911 router uses two Gigabit Ethernet interfaces



- G00 Connected to the Accounts department.

- G01 Connected to the Delivery department.



Each router interface is assigned an IP address that acts as the default gateway for its respective subnet.



Both router interfaces are configured and enabled to allow communication between the two networks.



The switches provide local connectivity between the PCs, printers, and router.



#### 6. Physical Connectivity



The network devices are connected using Ethernet connections.



The topology uses



- PC-to-switch connections.

- Printer-to-switch connections.

- Switch-to-router connections.



Appropriate Ethernet cabling is used for the connections.



#### 7. Connectivity Testing



Network connectivity is verified using ICMP ping commands.



The primary requirement is to verify that Delivery department PCs can communicate with Accounts department PCs.



The following tests are performed



- PC2 to PC0.

- PC2 to PC1.

- PC3 to PC0.

- PC3 to PC1.



Note Testing results and screenshots are documented in the 'testing' and 'screenshots' directories.



#### 8. Conclusion



The project demonstrates the implementation of a basic enterprise network connecting two organizational departments.



Through subnetting, IP addressing, router configuration, and network connectivity testing, the network provides communication between the Accounts and Delivery departments.



The project demonstrates practical understanding of fundamental networking concepts using Cisco Packet Tracer.



#### 9. Technologies and Tools



- Cisco Packet Tracer

- Cisco IOS

- IPv4 Addressing

- Subnetting

- Ethernet Networking

- ICMP

- Git and GitHub

