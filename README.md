# TaskFlow Two-Site Office Network

## Project Overview
This project demonstrates a basic two-site office network for TaskFlow Software using Cisco Packet Tracer.

The network connects the Head Office (HO) and Branch Office through two Cisco routers. Each office has its own LAN, switch, and two PCs.

## Network Topology

### Devices
- Head Office Router: R1-HO (Cisco 2911)
- Branch Office Router: R2-Branch (Cisco 2911)
- Head Office Switch: SW1-HO (Cisco 2960)
- Branch Office Switch: SW2-Branch (Cisco 2960)
- End Devices: Four PCs

### Network Connections and Interfaces
- PC1-Dev and PC2-Support are connected to SW1-HO.
- SW1-HO is connected to R1-HO through GigabitEthernet0/0.
- R1-HO GigabitEthernet0/1 is connected to R2-Branch GigabitEthernet0/1.
- R2-Branch GigabitEthernet0/0 is connected to SW2-Branch.
- PC3-Team1 and PC4-Team2 are connected to SW2-Branch.

**Note:** Switch port numbers are not listed here because they need to be confirmed from the Packet Tracer topology.

## IP Addressing Plan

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

## Routing
Static routing is configured between the two office networks.

**R1-HO:**
`ip route 10.10.20.0 255.255.255.0 10.10.255.2`

**R2-Branch:**
`ip route 10.10.10.0 255.255.255.0 10.10.255.1`

## Connectivity Testing
Connectivity was tested between PCs at both offices.

- PC1-Dev to PC3-Team1: 4 packets sent, 4 received, 0% packet loss.
- PC3-Team1 to PC1-Dev: 4 packets sent, 4 received, 0% packet loss.
- Router-to-router connectivity: 5 successful ping replies.

## Technologies Used
- Cisco Packet Tracer
- Cisco 2911 Routers
- Cisco 2960 Switches
- IPv4 Addressing and Subnetting
- Static Routing
- ICMP Ping Testing

## Project Structure
- `TaskFlow-Network.pkt` – Packet Tracer project file
- `configs/` – Device configuration files
- `outputs/` – Ping test results

## Future Improvements
- VLAN Configuration
- Trunking and Inter-VLAN Routing
- OSPF Dynamic Routing
- HSRP Gateway Redundancy
- Network Failover Testing

## Author
Muhammad Jamal

## Project Status
Task 1 – Basic Two-Site Network Connectivity: Completed.
