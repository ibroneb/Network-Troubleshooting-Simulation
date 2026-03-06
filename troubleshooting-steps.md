# Network Troubleshooting Lab

Scenario:

A user reports that PC3 cannot communicate with other devices on the network.  
The network administrator must diagnose and resolve the connectivity issue.

Network topology includes:

- 1 Router
- 1 Switch
- 3 PCs

All devices should be on the **192.168.10.0/24** network.


## Troubleshooting Methodology

The following troubleshooting process was used:

1. Identify the problem
2. Establish a theory of probable cause
3. Test the theory
4. Establish a plan of action
5. Implement the solution
6. Verify full system functionality
7. Document findings

This structured methodology helps network engineers diagnose issues efficiently while minimizing downtime and avoiding unnecessary configuration changes.


# Step 1 — Verify the Problem

First, test connectivity from PC3.

Command:

ping 192.168.10.1

Result:

Request timed out.

PC3 cannot reach the default gateway.



# Step 2 — Test Connectivity to Another Host

Command:

ping 192.168.10.10

Result:

Request timed out.

PC3 cannot communicate with other hosts on the LAN.



# Step 3 — Check Local IP Configuration

Command:

ipconfig

Output:

IP Address: 192.168.20.30  
Subnet Mask: 255.255.255.0  
Default Gateway: 192.168.10.1

Observation:

The IP address belongs to the **192.168.20.0/24 network**, which does not match the rest of the network.

The network uses **192.168.10.0/24**.



# Step 4 — Diagnose the Issue

PC3 was configured with an **incorrect IP address**.

Because the host was on the wrong subnet, it could not reach the gateway or communicate with other devices.



# Step 5 — Fix the Configuration

Corrected the IP configuration for PC3.

New configuration:

IP Address: 192.168.10.30  
Subnet Mask: 255.255.255.0  
Default Gateway: 192.168.10.1



# Step 6 — Verify Connectivity

Command:

ping 192.168.10.1

Result:

Reply from 192.168.10.1

Command:

ping 192.168.10.10

Result:

Reply from 192.168.10.10

Connectivity was successfully restored.



# Conclusion

The connectivity issue was caused by an incorrect IP address configuration on PC3.

By verifying connectivity, inspecting IP configuration, and correcting the address, normal network communication was restored.


## Verification Commands

The following commands were used to diagnose and verify connectivity.

ipconfig
ping
tracert

ipconfig — verifies the host IP configuration  
ping — tests connectivity between hosts  
tracert — identifies packet path to destination  

Tools Used:
- Cisco Packet Tracer