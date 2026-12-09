# TaskFlow Two-Site Office Network
## Task 2: VLANs, VLSM Subnetting, Trunking & Inter-VLAN Routing

### 1. Project Overview
This project demonstrates the implementation of a two-site enterprise network connecting a Head Office (HO) and a Branch Office using Cisco routers and switches.

The network is designed with VLAN segmentation, VLSM subnetting, IEEE 802.1Q trunk links, Router-on-a-Stick configuration, and static routing to provide communication between departments and across both sites.

### 2. Network Topology

The network consists of:

- 2 Cisco 2911 Routers
- 2 Cisco 2960 Switches
- 5 End Devices (PCs)
- 3 VLANs at Head Office
- 2 VLANs at Branch Office

**Head Office Devices**
- R1-HO
- SW1-HO
- PC1-Dev
- PC2-Support
- PC3-Admin

**Branch Office Devices**
- R2-Branch
- SW2-Branch
- PC4-Team1
- PC5-Extra

### 3. VLAN Configuration

| Site | VLAN ID | VLAN Name | Department |
|---|---:|---|---|
| Head Office | 10 | DEV | Development |
| Head Office | 20 | SUPPORT | Support |
| Head Office | 30 | ADMIN | Administration |
| Branch | 10 | DEV | Development |
| Branch | 20 | SUPPORT | Support |

VLANs logically separate departments and reduce unnecessary broadcast traffic.
VLAN IDs are locally significant at each site. Although VLAN 10 is used at both Head Office and Branch, each site has its own separate IP subnet (10.10.10.0/26 at Head Office and 10.10.20.0/26 at Branch). The same VLAN ID does not mean the VLAN is extended between the two sites.

### 4. VLSM Subnetting

VLSM (Variable Length Subnet Masking) is used to allocate IP addresses efficiently according to departmental requirements.

| Site | VLAN | Network Address | Prefix | Subnet Mask | Usable Hosts |
|---|---|---|---|---|---:|
| HO | DEV | 10.10.10.0 | /26 | 255.255.255.192 | 62 |
| HO | SUPPORT | 10.10.10.64 | /26 | 255.255.255.192 | 62 |
| HO | ADMIN | 10.10.10.128 | /27 | 255.255.255.224 | 30 |
| Branch | DEV | 10.10.20.0 | /26 | 255.255.255.192 | 62 |
| Branch | SUPPORT | 10.10.20.64 | /26 | 255.255.255.192 | 62 |

#### VLSM Calculation

**For /26:**
- Total IP addresses = 2⁶ = 64
- Usable host addresses = 64 − 2 = 62
- Subnet mask = 255.255.255.192
- Block size = 64

**For /27:**
- Total IP addresses = 2⁵ = 32
- Usable host addresses = 32 − 2 = 30
- Subnet mask = 255.255.255.224
- Block size = 32

### 5. IP Addressing Table

| Device | VLAN | IP Address | Subnet Mask | Default Gateway |
|---|---:|---|---|---|
| R1-HO G0/0.10 | 10 | 10.10.10.1 | 255.255.255.192 | — |
| R1-HO G0/0.20 | 20 | 10.10.10.65 | 255.255.255.192 | — |
| R1-HO G0/0.30 | 30 | 10.10.10.129 | 255.255.255.224 | — |
| R2-Branch G0/0.10 | 10 | 10.10.20.1 | 255.255.255.192 | — |
| R2-Branch G0/0.20 | 20 | 10.10.20.65 | 255.255.255.192 | — |
| R1-HO G0/1 | — | 10.10.255.1 | 255.255.255.252 | — |
| R2-Branch G0/1 | — | 10.10.255.2 | 255.255.255.252 | — |
| PC1-Dev | 10 | 10.10.10.10 | 255.255.255.192 | 10.10.10.1 |
| PC2-Support | 20 | 10.10.10.70 | 255.255.255.192 | 10.10.10.65 |
| PC3-Admin | 30 | 10.10.10.130 | 255.255.255.224 | 10.10.10.129 |
| PC4-Team1 | 10 | 10.10.20.10 | 255.255.255.192 | 10.10.20.1 |
| PC5-Extra | 20 | 10.10.20.70 | 255.255.255.192 | 10.10.20.65 |

### 6. Switch Port Configuration

**SW1-HO**
| Interface | Connected Device | Configuration |
|---|---|---|
| Fa0/1 | PC1-Dev | Access VLAN 10 |
| Fa0/2 | PC2-Support | Access VLAN 20 |
| Fa0/3 | PC3-Admin | Access VLAN 30 |
| Fa0/24 | R1-HO G0/0 | 802.1Q Trunk |

**SW2-Branch**
| Interface | Connected Device | Configuration |
|---|---|---|
| Fa0/1 | PC4-Team1 | Access VLAN 10 |
| Fa0/2 | PC5-Extra | Access VLAN 20 |
| Fa0/24 | R2-Branch G0/0 | 802.1Q Trunk |

### 7. Router-on-a-Stick Configuration

Router-on-a-Stick is implemented using subinterfaces on the routers. Each subinterface is assigned to a VLAN using IEEE 802.1Q encapsulation.

**R1-HO**
- G0/0.10 — VLAN 10 (DEV)
- G0/0.20 — VLAN 20 (SUPPORT)
- G0/0.30 — VLAN 30 (ADMIN)

**R2-Branch**
- G0/0.10 — VLAN 10 (DEV)
- G0/0.20 — VLAN 20 (SUPPORT)

The physical G0/0 interfaces carry tagged VLAN traffic through trunk links.

### 8. Static Routing

Static routes are configured between R1-HO and R2-Branch to enable communication between all VLAN subnets.

**R1-HO Routes**
- 10.10.20.0/25 via 10.10.255.2

**R2-Branch Routes**
- 10.10.10.0/25 via 10.10.255.1
- 10.10.10.128/27 via 10.10.255.1

The /25 summary routes cover two adjacent /26 subnets. A separate /27 route on R2-Branch provides connectivity to the Head Office ADMIN VLAN.

### 9. Connectivity Testing

Connectivity was verified using ping and traceroute commands.

**Gateway Testing**
- PC1-Dev to 10.10.10.1
- PC2-Support to 10.10.10.65
- PC3-Admin to 10.10.10.129
- PC4-Team1 to 10.10.20.1
- PC5-Extra to 10.10.20.65

**Inter-Site Testing**
- PC1-Dev to PC4-Team1 (10.10.20.10)

**Router-to-Router Testing**
- R1-HO to R2-Branch (10.10.255.2)
- R2-Branch to R1-HO (10.10.255.1)

**Traceroute**
- PC1-Dev to 10.10.20.10

Gateway and inter-site ping screenshots, along with router ping and ping test records, are stored in the `outputs/` directory.

### Project Structure

```text
TaskFlow-Two-Site-Network/
│
├── configs/
│   ├── R1-HO.txt
│   ├── R2-Branch.txt
│   ├── SW1-HO.txt
│   └── SW2-Branch.txt
│
├── outputs/
│   ├── PC1-Gateway-Ping.png
│   ├── PC2-Gateway-Ping.png
│   ├── PC3-Gateway-Ping.png
│   ├── PC4-Gateway-Ping.png
│   ├── PC5-Gateway-Ping.png
│   ├── Cross-Site-Ping.png
│   ├── Traceroute-Test.png
│   ├── ping-tests.txt
│   └── router-ping.txt
│
├── README.md
└── TaskFlow-Network.pkt
```

### 11. Technologies Used

- Cisco Packet Tracer
- Cisco IOS CLI
- VLAN Configuration
- VLSM Subnetting
- IEEE 802.1Q Trunking
- Router-on-a-Stick
- Static Routing
- Ping and Traceroute

### 12. Conclusion

The project demonstrates a segmented two-site office network using VLANs, VLSM, trunk links, Router-on-a-Stick, and static routing. The design provides logical departmental separation and enables communication between Head Office and Branch Office networks.

### What I Would Change at Scale

If a fourth VLAN is added at the Head Office, I would first review the remaining unused IP address space in the existing VLSM plan. The new VLAN could be assigned a suitable subnet from the available leftover block, depending on its host requirements. I would ensure that the new subnet does not overlap with existing DEV, SUPPORT, or ADMIN subnets. I would also configure a new router subinterface, assign the corresponding VLAN ID and gateway IP, and update the routing and documentation where required.
