 

---

# Task 3: OSPF Routing, HSRP Redundancy & Network Failover

## 1. Project Overview

Task 3 upgrades the existing two-site office network by replacing static routing with Open Shortest Path First (OSPF) and introducing Hot Standby Router Protocol (HSRP) at the Head Office.

A second Head Office router (R3-HO) was added to provide gateway redundancy. HSRP allows the network to maintain gateway availability if the primary router becomes unavailable.

The implementation includes:
- Dynamic routing using OSPF Process 1, Area 0.
- Two Head Office routers: R1-HO and R3-HO.
- HSRP redundancy for Head Office VLAN gateways.
- A dedicated R3-HO to R2-Branch routing link.
- Failover testing by shutting down the active router's LAN interface.
- Connectivity verification before and after failover.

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

## 3. Updated IP Addressing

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

OSPF was configured using Process ID 1 in Area 0.

The static routes used in Task 2 were removed and replaced with OSPF network advertisements.

### OSPF Configuration Summary

**R1-HO**
- Head Office DEV subnet.
- Head Office SUPPORT subnet.
- Head Office ADMIN subnet.
- R1-HO to R2-Branch link.

**R2-Branch**
- Branch DEV subnet.
- Branch SUPPORT subnet.
- R1-HO to R2-Branch link.
- R3-HO to R2-Branch link.

**R3-HO**
- Head Office DEV subnet.
- Head Office SUPPORT subnet.
- Head Office ADMIN subnet.
- R3-HO to R2-Branch link.
- Head Office VLAN subinterfaces configured as passive OSPF interfaces.

### OSPF Neighbour Verification

The following output was collected from R2-Branch using `show ip ospf neighbor`:

| Neighbour Router ID | Neighbour Address | Interface | State |
|---|---|---|---|
| 10.10.255.1 | 10.10.255.1 | GigabitEthernet0/1 | FULL/DR |
| 10.10.255.5 | 10.10.255.5 | GigabitEthernet0/2 | FULL/DR |

Both OSPF adjacencies reached the FULL state.

## 5. HSRP Gateway Redundancy

HSRP was configured on the three Head Office VLANs to provide virtual default gateways.

### HSRP Configuration

| VLAN | Virtual IP | R1-HO Priority | R3-HO Priority |
|---|---|---:|---:|
| 10 | 10.10.10.1 | 110 | 100 |
| 20 | 10.10.10.65 | 110 | 100 |
| 30 | 10.10.10.129 | 110 | 100 |

Both routers were configured with preemption.

### Normal Operating Condition

- R1-HO: Active for VLANs 10, 20 and 30.
- R3-HO: Standby for VLANs 10, 20 and 30.

### Failover Condition

The G0/0 interface on R1-HO was intentionally shut down to simulate a failure of its Head Office LAN connection.

After the shutdown:
- R3-HO became Active for all three VLANs.
- PC1-Dev temporarily experienced ping timeouts during the transition.
- Successful ping replies resumed after the failover.
- Branch networks remained present in R3-HO's OSPF routing table.

### Recovery Condition

After restoring R1-HO's G0/0 interface:
- R1-HO became Active again.
- R3-HO returned to Standby.
- HSRP preemption restored the original active-router preference.

## 6. Connectivity and Failover Testing

| Test | Verification | Result |
|---|---|---|
| OSPF neighbours | R2-Branch `show ip ospf neighbor` | PASS — Both neighbours FULL |
| HSRP before failover | R1-HO `show standby brief` | PASS — R1 Active |
| HSRP standby state | R3-HO `show standby brief` | PASS — R3 Standby |
| Ping before failover | PC1-Dev to 10.10.20.10 | PASS — 4/4 replies |
| HSRP failover | Shutdown R1-HO G0/0 | PASS — R3 became Active |
| Ping after failover | PC1-Dev to 10.10.20.10 | PASS — Successful replies resumed |
| Routing after failover | R3-HO `show ip route` | PASS — Branch networks learned through OSPF |
| HSRP recovery | R1-HO `show standby brief` | PASS — R1 Active again |

### Before-Failover Ping Results

Destination: 10.10.20.10

- Packets sent: 4
- Packets received: 4
- Packets lost: 0
- Packet loss: 0%
- Minimum round-trip time: 1 ms
- Maximum round-trip time: 22 ms
- Average round-trip time: 13 ms

### After-Failover Results

During the router shutdown, temporary ping timeouts were observed. Successful replies resumed after R3-HO became the active gateway.

The failover test demonstrated automatic gateway role transition and restoration of inter-site connectivity.

## 7. Evidence and Configuration Files

The repository contains the following evidence and configuration folders:

**Configurations/**
- R1-HO.txt
- R2-Branch.txt
- R3-HO.txt

**Test-Evidence/**
- OSPF-Neighbors-R2.txt
- HSRP-Before-R1.txt
- HSRP-Before-R3.txt
- R3-Routing-After-Failover.txt
- HSRP-After-Restore-R1.txt
- Ping-Before-Failover.txt

Additional failover screenshots and video evidence should be added when available.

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

The failover test demonstrated that R3-HO could take over the virtual gateway role when R1-HO's LAN interface was shut down. Successful ping replies resumed, and OSPF routes to the Branch networks remained available through R3-HO.

After restoring R1-HO, HSRP returned the Active role to the primary router.

This implementation demonstrates dynamic routing, gateway redundancy, failover testing and network handover documentation.

