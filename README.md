# TaskFlow Two-Site Office Network

## 1. Project Overview

This project demonstrates a basic two-site office network for TaskFlow Software using Cisco Packet Tracer.

The network connects the Head Office (HO) and Branch Office through two Cisco 2911 routers. Each office has its own LAN, one Cisco 2960 switch, and two PCs.

Static routing is configured to enable communication between both office networks.

## 2. Network Devices

| Device | Model | Location |
|---|---|---|
| R1-HO | Cisco 2911 Router | Head Office |
| R2-Branch | Cisco 2911 Router | Branch Office |
| SW1-HO | Cisco 2960 Switch | Head Office |
| SW2-Branch | Cisco 2960 Switch | Branch Office |
| PC1-Dev | PC | Head Office |
| PC2-Support | PC | Head Office |
| PC3-Team1 | PC | Branch Office |
| PC4-Team2 | PC | Branch Office |

## 3. Network Topology and Connections

### Head Office Connections

| Connected Device | Interface / Port | Connected To |
|---|---|---|
| R1-HO | GigabitEthernet0/0 | SW1-HO Fa0/24 |
| PC1-Dev | Fa0 | SW1-HO Fa0/1 |
| PC2-Support | Fa0 | SW1-HO Fa0/2 |

### Branch Office Connections

| Connected Device | Interface / Port | Connected To |
|---|---|---|
| R2-Branch | GigabitEthernet0/0 | SW2-Branch Fa0/24 |
| PC3-Team1 | Fa0 | SW2-Branch Fa0/1 |
| PC4-Team2 | Fa0 | SW2-Branch Fa0/2 |

### Router-to-Router Connection

| Router | Interface | Connected Router | Interface |
|---|---|---|---|
| R1-HO | GigabitEthernet0/1 | R2-Branch | GigabitEthernet0/1 |

The two routers are directly connected through their GigabitEthernet0/1 interfaces.

## 4. IP Addressing Plan

| Device | Interface | IP Address | Subnet Mask | Default Gateway |
|---|---|---|---|---|
| R1-HO | G0/0 | 10.10.10.1 | 255.255.255.0 | N/A |
| R1-HO | G0/1 | 10.10.255.1 | 255.255.255.252 | N/A |
| R2-Branch | G0/0 | 10.10.20.1 | 255.255.255.0 | N/A |
| R2-Branch | G0/1 | 10.10.255.2 | 255.255.255.252 | N/A |
| PC1-Dev | NIC | 10.10.10.10 | 255.255.255.0 | 10.10.10.1 |
| PC2-Support | NIC | 10.10.10.11 | 255.255.255.0 | 10.10.10.1 |
| PC3-Team1 | NIC | 10.10.20.10 | 255.255.255.0 | 10.10.20.1 |
| PC4-Team2 | NIC | 10.10.20.11 | 255.255.255.0 | 10.10.20.1 |

## 5. Network Design

The network is divided into three subnets:

- Head Office LAN: 10.10.10.0/24 — Subnet Mask: 255.255.255.0
- Branch Office LAN: 10.10.20.0/24 — Subnet Mask: 255.255.255.0
- Router-to-Router Link: 10.10.255.0/30 — Subnet Mask: 255.255.255.252

Each office uses its router as the default gateway. The routers communicate through a point-to-point connection.

## 6. Routing Configuration

Static routing is configured between the two office LANs. These are specific network routes, not default routes.

**R1-HO:**
`ip route 10.10.20.0 255.255.255.0 10.10.255.2`

This route allows R1-HO to reach the Branch Office LAN (10.10.20.0/24) through R2-Branch.

**R2-Branch:**
`ip route 10.10.10.0 255.255.255.0 10.10.255.1`

This route allows R2-Branch to reach the Head Office LAN (10.10.10.0/24) through R1-HO.

No default route is configured in this project.

## 7. Connectivity Testing

Connectivity was tested using ICMP ping commands.

| Source | Destination | Result |
|---|---|---|
| PC1-Dev | PC3-Team1 | Successful (4/4 replies) |
| PC3-Team1 | PC1-Dev | Successful (4/4 replies) |
| R1-HO | R2-Branch | Successful (5/5 replies) |

All listed connectivity tests were successful with 0% packet loss.

## 8. Technologies Used

- Cisco Packet Tracer
- Cisco 2911 Routers
- Cisco 2960 Switches
- IPv4 Addressing and Subnetting
- Static Routing
- Ethernet Connectivity
- ICMP Ping Testing

## 9. Project Structure

- `TaskFlow-Network.pkt` – Cisco Packet Tracer project file
- `configs/` – Router and switch configuration files
- `outputs/` – PC-to-PC and router-to-router ping test results
- `README.md` – Project documentation, topology and IP addressing details

## 10. Future Improvements

- VLAN Configuration
- Trunking and Inter-VLAN Routing
- OSPF Dynamic Routing
- HSRP Gateway Redundancy
- Network Failover Testing

## 11. Author

Muhammad Jamal

## 12. Project Status

**Task 1 – Basic Two-Site Network Connectivity: Completed**
