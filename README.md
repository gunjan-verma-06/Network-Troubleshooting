📌 Project Overview
======================================================================================================
Automated Network Troubleshooting Lab is an enterprise-style Cisco networking project built in Cisco Packet Tracer to practice structured network troubleshooting and failure analysis.
The lab simulates a multi-router, multi-switch enterprise network and introduces real-world failures such as VLAN mismatches, OSPF adjacency issues, incorrect IP addressing, ACL filtering, DHCP/DNS failures, and routing problems.
Troubleshooting methodology: Problem → Symptoms → Commands Used → Root Cause → Fix → Verification

🎯 Objectives
======================================================================================================
- Design and configure an enterprise-style routed and switched network.
- Implement **VLAN segmentation**, **802.1Q trunking**, and **inter-VLAN routing**.
- Configure **OSPF dynamic routing** between routers.
- Simulate and troubleshoot **Layer 2 and Layer 3 failures**.
- Document troubleshooting cases for GitHub and interview reference.

🧰 Tech Stack
=======================================================================================================
Cisco Packet Tracer
Cisco IOS
Routing & Switching
VLAN
802.1Q Trunking
Router-on-a-Stick
OSPF
STP
ACL
DHCP
DNS
TCP/IP
WSL/Linux
Git/GitHub

🏗️ Topology
========================================================================================================
- 3 Routers: R0, R1, R2
- 3 Switches: SW0, SW1, SW2
- 4–6 PCs
- 1 Server
- Triangle router topology using OSPF


🧪 Troubleshooting Case Studies
========================================================================================================
### 1. VLAN Mismatch
Symptoms:Devices expected to communicate cannot reach each other.  
Commands:`show vlan brief`  
Root Cause:Incorrect VLAN assignment.  
Fix:
```cisco
interface fa0/1
 switchport mode access
 switchport access vlan 10
```

### 2. Wrong Subnet Mask
Symptoms:Host cannot reach expected networks.  
Commands:`ipconfig`, `ping <gateway>`  
Root Cause:Incorrect subnet mask.  
Fix: Correct the host subnet mask to match its network.

### 3. OSPF Adjacency Failure
Symptoms:Remote routes are missing.  
Commands:`show ip ospf neighbor`, `show ip interface brief`  
Root Cause: Incorrect OSPF network statement, interface state, or addressing.  
Fix:
```cisco
router ospf 1
network 10.0.0.0 0.0.0.3 area 0
```

### 4. STP Blocking Port
Symptoms:Redundant path is blocked or traffic follows an unexpected path.  
Commands:`show spanning-tree`  
Root Cause:STP selected a redundant port for blocking.  
Fix:Verify STP root and port roles; correct topology/configuration as required.

### 5. DNS Failure
Symptoms:IP connectivity works but hostname resolution fails.  
Commands:`nslookup <hostname>`, `ping <hostname>`  
Root Cause:Incorrect DNS server configuration.  
Fix:Configure the correct DNS server IP.

### 6. Gateway Misconfiguration
Symptoms: Host can communicate locally but cannot reach remote networks.  
Commands: `ipconfig`, `ping <gateway>`  
Root Cause: Incorrect default gateway.  
Fix: Configure the correct VLAN gateway.

### 7. DHCP Not Assigning IP
Symptoms: Client does not receive an expected address.  
Commands: `ipconfig /all`  
Root Cause: DHCP scope, relay, server, or connectivity problem.  
Fix: Verify DHCP pool, gateway, exclusions, and relay configuration.

### 8. ACL Blocking Traffic
Symptoms: Specific traffic is denied while other traffic works.  
Commands: `show access-lists`, `show running-config`  
Root Cause: ACL deny statement blocks intended traffic.  
Fix:
```cisco
access-list 100 deny ip 192.168.10.0 0.0.0.255 192.168.30.0 0.0.0.255
```
Then correct ACL entries/order according to the intended policy.

### 9. Routing Loop
Symptoms: Traffic follows an incorrect/repeating path or TTL expires.  
Commands: `traceroute <destination>`, `show ip route`  
Root Cause: Incorrect routing information.  
Fix: Correct routing configuration and verify the routing table.

🧠 Troubleshooting Methodology
=======================================================================================================
Identify Problem
       ↓
Collect Symptoms
       ↓
Run Diagnostic Commands
       ↓
Isolate Layer 2 / Layer 3 Issue
       ↓
Identify Root Cause
       ↓
Apply Fix
       ↓
Verify Connectivity
       ↓
Document Resolution


🏆 Project Outcome
========================================================================================================
Designed and validated a multi-router enterprise network with VLAN segmentation, inter-VLAN routing, OSPF dynamic routing, server connectivity and structured troubleshooting workflows.

The project demonstrates the ability to identify network failures, analyze symptoms, isolate root causes, apply configuration fixes and verify connectivity.

👨‍💻 Author
=========================================================================================================
Gunjan Verma