# **Connectivity Tests**



#### **1. Test Overview**



The purpose of these tests is to verify connectivity between the Accounts and Delivery departments through Router0.



|Item|Details|
|-|-|
|Project|Accounts and Delivery Departments Network|
|Tool|Cisco Packet Tracer|
|Router|Router0|
|Accounts Network|192.168.40.0/25|
|Delivery Network|192.168.40.128/25|





#### **2. Connectivity Test Results**



The following tests should be performed using the 'ping' command from the PCs.



|No.|Source Device|Destination Device|Destination IP|Expected Result|Status|
|-|-|-|-|-|-|
|1|PC0|PC1|192.168.40.3|Successful|Passed|
|2|PC0|PC2|192.168.40.130|Successful|Passed|
|3|PC0|PC3|192.168.40.131|Successful|Passed|
|4|PC2|PC0|192.168.40.2|Successful|Passed|
|5|PC2|PC1|192.168.40.3|Successful|Passed|
|6|PC2|PC3|192.168.40.131|Successful|Passed|





#### **3. How to Perform the Tests**



1\. Open a PC in Cisco Packet Tracer.

2\. Select 'Desktop'.

3\. Open 'Command Prompt'.

4\. Enter the 'ping' command followed by the destination IP address.



Example:



```bash

ping 192.168.40.130

```



A successful test should return replies from the destination device.



#### **4. Router Verification**



The following commands can be used on Router0 to verify its interfaces and routing table.



```bash

show ip interface brief

show ip route

```



Both router interfaces should be up, and the routing table should contain the two directly connected networks.



#### **5. Final Result**



Test Status: Passed



