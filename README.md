# Task 3: OSPF Routing, HSRP Redundancy & Network Failover

## 1. Project Overview

Task 3 upgrades the existing two-site office network by replacing static routing with Open Shortest Path First (OSPF) and introducing Hot Standby Router Protocol (HSRP) at the Head Office.

A second Head Office router (R3-HO) was added to provide gateway redundancy. HSRP provides a virtual default gateway that can be taken over by the standby router if the active router's LAN interface becomes unavailable.

The implementation includes:

- Dynamic routing using OSPF Process 1, Area 0.
- Two Head Office routers: R1-HO and R3-HO.
- HSRP redundancy for Head Office VLAN gateways.
- A dedicated R3-HO to R2-Branch routing link.
- Failover testing by shutting down the active router's LAN interface.
- Connectivity and routing verification before and after failover.

## 2. Updated Network Topology

![Task 3 Network Topology](Topology/Task3-Topology.png)

The updated network consists of:

- 3 Cisco 2911 routers.
- 2 Cisco 2960 switches.
- 5 end devices.
- 3 Head Office VLANs.
- 2 Branch Office VLANs.
- OSPF dynamic routing.
- HSRP gateway redundancy.

### Devices

**Head Office**
- R1-HO — Primary router and HSRP Active router under normal conditions.
- R3-HO — Secondary router and HSRP Standby router under normal conditions.
- SW1-HO — Head Office switch.
- PC1-Dev
- PC2-Support
- PC3-Admin

**Branch Office**
- R2-Branch — Branch router.
- SW2-Branch — Branch switch.
- PC4-Team1
- PC5-Extra

## 3. IP Addressing Scheme

### Head Office VLANs

| VLAN | Department | Network | Subnet Mask | HSRP Virtual Gateway |
|---|---|---|---|---|
| 10 | DEV | 10.10.10.0/26 | 255.255.255.192 | 10.10.10.1 |
| 20 | SUPPORT | 10.10.10.64/26 | 255.255.255.192 | 10.10.10.65 |
| 30 | ADMIN | 10.10.10.128/27 | 255.255.255.224 | 10.10.10.129 |

### Head Office Router Addresses

| Router | Interface | IP Address |
|---|---|---|
| R1-HO | G0/0.10 | 10.10.10.2/26 |
| R1-HO | G0/0.20 | 10.10.10.66/26 |
| R1-HO | G0/0.30 | 10.10.10.130/27 |
| R3-HO | G0/0.10 | 10.10.10.3/26 |
| R3-HO | G0/0.20 | 10.10.10.67/26 |
| R3-HO | G0/0.30 | 10.10.10.131/27 |

### Branch Office VLANs

| VLAN | Department | Network | Subnet Mask | Default Gateway |
|---|---|---|---|---|
| 10 | DEV | 10.10.20.0/26 | 255.255.255.192 | 10.10.20.1 |
| 20 | SUPPORT | 10.10.20.64/26 | 255.255.255.192 | 10.10.20.65 |

### Router-to-Router Links

| Connection | Interface | IP Address | Network |
|---|---|---|---|
| R1-HO to R2-Branch | R1 G0/1 | 10.10.255.1/30 | 10.10.255.0/30 |
| R1-HO to R2-Branch | R2 G0/1 | 10.10.255.2/30 | 10.10.255.0/30 |
| R3-HO to R2-Branch | R3 G0/1 | 10.10.255.5/30 | 10.10.255.4/30 |
| R3-HO to R2-Branch | R2 G0/2 | 10.10.255.6/30 | 10.10.255.4/30 |

## 4. OSPF Dynamic Routing

OSPF (Open Shortest Path First) was configured using Process ID 1 in Area 0.

The static routes previously used in Task 2 were removed and replaced with dynamic OSPF routing.

### OSPF Configuration Summary

**R1-HO**

The following networks are advertised through OSPF:

| Network | Wildcard Mask | Area |
|---|---|---|
| 10.10.10.0 | 0.0.0.63 | Area 0 |
| 10.10.10.64 | 0.0.0.63 | Area 0 |
| 10.10.10.128 | 0.0.0.31 | Area 0 |
| 10.10.255.0 | 0.0.0.3 | Area 0 |

**R2-Branch**

The following networks are advertised through OSPF:

| Network | Wildcard Mask | Area |
|---|---|---|
| 10.10.20.0 | 0.0.0.63 | Area 0 |
| 10.10.20.64 | 0.0.0.63 | Area 0 |
| 10.10.255.0 | 0.0.0.3 | Area 0 |
| 10.10.255.4 | 0.0.0.3 | Area 0 |

**R3-HO**

The following networks are advertised through OSPF:

| Network | Wildcard Mask | Area |
|---|---|---|
| 10.10.10.0 | 0.0.0.63 | Area 0 |
| 10.10.10.64 | 0.0.0.63 | Area 0 |
| 10.10.10.128 | 0.0.0.31 | Area 0 |
| 10.10.255.4 | 0.0.0.3 | Area 0 |

The Head Office VLAN subinterfaces on R3-HO were configured as passive OSPF interfaces to prevent OSPF neighbour formation on user-facing VLANs while still advertising their networks.

### OSPF Neighbour Verification

The following output was collected from R2-Branch using `show ip ospf neighbor`.

| Neighbour Router ID | Neighbour Address | Interface | State |
|---|---|---|---|
| 10.10.255.1 | 10.10.255.1 | GigabitEthernet0/1 | FULL/BDR |
| 10.10.255.5 | 10.10.255.5 | GigabitEthernet0/2 | FULL/BDR |

Both OSPF adjacencies reached the FULL state, confirming successful OSPF neighbour relationships between the three routers.

## 5. HSRP Gateway Redundancy

HSRP was configured on the three Head Office VLANs to provide virtual default gateways.

### HSRP Configuration

| VLAN | Virtual IP | R1-HO Priority | R3-HO Priority |
|---|---|---:|---:|
| 10 | 10.10.10.1 | 110 | 100 |
| 20 | 10.10.10.65 | 110 | 100 |
| 30 | 10.10.10.129 | 110 | 100 |

Both routers were configured with HSRP preemption.

### Normal Operating Condition

- R1-HO: Active for VLANs 10, 20 and 30.
- R3-HO: Standby for VLANs 10, 20 and 30.

### Failover Condition

The G0/0 interface on R1-HO was intentionally shut down to simulate a failure of its Head Office LAN connection.

After the shutdown:

- R3-HO became Active for all three VLANs.
- PC1-Dev temporarily experienced ping timeouts during the transition.
- Successful ping replies resumed after the failover.
- Branch networks remained available in R3-HO's OSPF routing table.

### Recovery Condition

After restoring R1-HO's G0/0 interface:

- R1-HO regained the Active role for all three VLANs.
- The original HSRP active-router preference was restored through preemption.

## 6. Connectivity and Failover Testing

| Test | Verification | Result |
|---|---|---|
| OSPF neighbours | R2-Branch `show ip ospf neighbor` | PASS — Both neighbours FULL |
| HSRP before failover | R1-HO `show standby brief` | PASS — R1 Active |
| HSRP standby state | R3-HO `show standby brief` | PASS — R3 Standby |
| Ping before failover | PC1-Dev to 10.10.20.10 | PASS — 4/4 replies |
| HSRP failover | Shutdown R1-HO G0/0 | PASS — R3 became Active |
| Ping during failover | PC1-Dev to 10.10.20.10 | PASS — Replies resumed after temporary timeouts |
| Routing after failover | R3-HO `show ip route` | PASS — Branch networks learned through OSPF |
| HSRP recovery | R1-HO `show standby brief` | PASS — R1 Active again |
| Ping after recovery | PC1-Dev to 10.10.20.10 | PASS — Successful replies |

### Before-Failover Ping Results

**Source:** PC1-Dev  
**Destination:** 10.10.20.10

| Metric | Result |
|---|---:|
| Packets Sent | 4 |
| Packets Received | 4 |
| Packets Lost | 0 |
| Packet Loss | 0% |
| Minimum Round-Trip Time | 1 ms |
| Maximum Round-Trip Time | 22 ms |
| Average Round-Trip Time | 13 ms |

### During-Failover Ping Results

**Source:** PC1-Dev  
**Destination:** PC4-Team1 (10.10.20.10)

| Metric | Result |
|---|---:|
| Packets Sent | 66 |
| Packets Received | 62 |
| Packets Lost | 4 |
| Packet Loss | 7% |
| Minimum Round-Trip Time | 0 ms |
| Maximum Round-Trip Time | 105 ms |
| Average Round-Trip Time | 14 ms |

During the R1-HO interface shutdown, temporary ping timeouts were observed. Successful replies resumed after R3-HO became the Active gateway.

### HSRP Failover Verification

After R1-HO's GigabitEthernet0/0 interface was shut down, R3-HO became Active for all three Head Office VLANs:

- VLAN 10 — 10.10.10.1
- VLAN 20 — 10.10.10.65
- VLAN 30 — 10.10.10.129

### Recovery Verification

After R1-HO's GigabitEthernet0/0 interface was restored, R1-HO returned to the Active Gateway role for all three VLANs with priority 110.

A final ping test from PC1-Dev to PC4-Team1 confirmed that connectivity was successful after recovery.

The tests demonstrated HSRP failover, OSPF routing continuity, and restoration of the original Active Gateway. A temporary packet loss of 7% was recorded during the failover test.

## 7. Evidence and Configuration Files

The repository includes configuration files and test evidence.

### Configurations

- [R1-HO Configuration](configs/R1-HO.txt)
- [R2-Branch Configuration](configs/R2-Branch.txt)
- [R3-HO Configuration](configs/R3-HO.txt)

### Test Evidence

- [OSPF Neighbours — R2](outputs/OSPF-Neighbors-R2.txt)
- [HSRP Before Failover — R1](outputs/HSRP-Before-R1.txt)
- [HSRP Before Failover — R3](outputs/HSRP-Before-R3.txt)
- [Ping Before Failover](outputs/Ping-Before-Failover.txt)
- [Continuous Ping During Failover](outputs/Failover-PC1-to-PC4.txt)
- [HSRP During Failover — R3](outputs/HSRP-During-Failover-R3.txt)
- [R3 Routing Table After Failover](outputs/R3-Routing-After-Failover.txt)
- [HSRP After R1 Restoration](outputs/HSRP-After-Restore-R1.txt)
- [Ping After Recovery](outputs/Ping-After-Recovery-PC1-to-PC4)

### Video Demonstration

The failover demonstration video documents the continuous ping test and the HSRP gateway transition.

- Before Failover: `Video/Task3-Before-Failover.mp4`
- After Failover: `Video/Task3-After-Failover.mp4`

*Update these two paths if the actual uploaded video filenames are different.*

## 8. Technologies Used

- Cisco Packet Tracer
- Cisco IOS CLI
- OSPF Dynamic Routing
- OSPF Area 0
- HSRP Gateway Redundancy
- VLANs
- VLSM Subnetting
- IEEE 802.1Q Trunking
- Router-on-a-Stick
- Ping and Routing Table Verification

## 9. Conclusion

Task 3 enhanced the original two-site office network by replacing static routing with OSPF and introducing HSRP gateway redundancy at the Head Office.

The failover test demonstrated that R3-HO could take over the virtual gateway role when R1-HO's LAN interface was shut down. Temporary ping timeouts occurred during the transition, after which successful replies resumed. The R2-Branch routing table confirmed that the Head Office VLAN routes were then available through R3-HO.

After restoring R1-HO, HSRP returned the Active role to the primary router.

This implementation demonstrates dynamic routing, gateway redundancy, failover testing and structured network handover documentation.

## 10. Test Results — Handover Summary

| Test | Expected | Actual | Pass/Fail |
|---|---|---|---|
| OSPF neighbours before shutdown — `OSPF-Neighbors-Before-Shutdown.txt` | R2-Branch forms FULL adjacencies with R1-HO and R3-HO | Both neighbours were FULL/BDR: 10.10.255.1 on G0/1 and 10.10.255.5 on G0/2 | PASS |
| Routing table before shutdown — `Routing-Before-Shutdown-R2.txt` | All three Head Office VLAN routes are available through both Head Office routers | 10.10.10.0/26, 10.10.10.64/26 and 10.10.10.128/27 each had next hops through 10.10.255.1 and 10.10.255.5 | PASS |
| OSPF neighbours after R1 LAN shutdown — `OSPF-Neighbors-After-Shutdown-R2.txt` | Router-to-router OSPF adjacencies remain up because R1 G0/1 remains enabled | Both neighbours remained FULL/BDR; the test shut down R1 G0/0, not the R1–R2 routing link | PASS |
| Routing table after R1 LAN shutdown — `Routing-After-Shutdown-R2.txt` | Head Office VLAN routes remain reachable through the surviving R3 path | All three Head Office VLAN routes were present through 10.10.255.5 only | PASS |
| HSRP failover — `HSRP-During-Failover-R3.txt` | R3-HO becomes Active for all Head Office VLANs when R1-HO G0/0 is shut down | R3-HO was Active for VLANs 10, 20 and 30 | PASS |
| PC1-to-PC4 continuous ping during failover — `Failover-PC1-to-PC4.txt` | Ping resumes after the gateway transition | 66 packets sent, 62 received and 4 lost (7% packet loss); successful replies resumed | PASS |
| HSRP recovery — `HSRP-After-Restore-R1.txt` | R1-HO regains the Active role after its LAN interface is restored | R1-HO was Active for VLANs 10, 20 and 30 | PASS |
| Routing after failover on R3 — `R3-Routing-After-Failover.txt` | R3-HO has OSPF routes to both Branch VLANs | 10.10.20.0/26 and 10.10.20.64/26 were present through 10.10.255.6 | PASS |

**Evidence folder note:** The repository's required folder names are `configs/` and `outputs/`. Save the evidence files listed in this table under `outputs/` and ensure the matching files exist before submission. The OSPF neighbour adjacencies between R2 and both Head Office routers are expected to remain FULL during this specific test because only R1-HO G0/0 was shut down; R1-HO G0/1 remained operational.
