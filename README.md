# Smart Campus Network Design Using LAN, VLAN and Network Topologies

A Cisco Packet Tracer project that models a multi-department university campus using a hierarchical LAN design, VLAN segmentation, dual multilayer core switches, first-hop redundancy, dynamic routing, EtherChannel, wireless access, and an ASA firewall edge.

> **This repository intentionally contains only two files:**
> - `SCN.pkt` — the Cisco Packet Tracer project.
> - `README.md` — this project guide and technical overview.

## 1. Project overview

The Smart Campus Network (SCN) is designed to connect academic departments, research facilities, administrative teams, and campus visitors through a structured and manageable network. The project was created in Cisco Packet Tracer 9.0 as a practical demonstration of LAN technologies, network topologies, VLANs, switching, routing, redundancy, and the OSI/TCP-IP models.

The campus is separated into distinct logical networks for:

- Computer / Cyber Security (CYS)
- Data Science (DS)
- Research
- Management (IT Cell, Administration, Examination, and Admission & Fees)
- Voice devices
- Guest wireless users

The campus uses a three-layer switching model:

1. **Core layer:** CORE-SW1 and CORE-SW2 provide Layer-3 switching, inter-VLAN routing, HSRP gateway redundancy, OSPF, and the inter-core EtherChannel.
2. **Distribution layer:** CYS-DIST, DS-DIST, RESEARCH-DIST, and MANAGEMENT-DIST aggregate the department access switches and wireless access points.
3. **Access layer:** Cisco 2960 switches connect end devices such as PCs, printers, servers, access points, and selected Management IP phones.

The security and upstream network edge consists of two ASA firewalls (FW1 and FW2), EDGE-SW, an ISP router, and a Cloud-PT provider symbol.

## 2. Main capabilities and technologies

| Technology / component | How it is used in this project | Why it is used |
|---|---|---|
| VLANs | Separate CYS, Data Science, Research, Management, Voice, and Guest traffic | Reduce the size of broadcast domains and organize users by function |
| 802.1Q trunking | Carry selected VLANs between distribution and core switches | Allow multiple logical networks to share an uplink |
| SVIs | Provide Layer-3 interfaces for the user VLANs on both core switches | Enable routing between VLANs |
| Inter-VLAN routing | Route traffic between departmental subnets at the multilayer core | Allow permitted communication between separate VLANs |
| HSRP | Provide a virtual default gateway for each deployed user VLAN | Keep the gateway address stable if the active core becomes unavailable |
| OSPF | Exchange routing information between CORE-SW1 and CORE-SW2 over a dedicated routed link | Demonstrate dynamic routing and simplify route advertisement as the topology grows |
| LACP EtherChannel | Bundle two physical core-to-core links into Port-channel1 (Po1) | Provide a single logical trunk and continued link operation if one member fails |
| Spanning Tree Protocol | Control redundant Layer-2 paths | Prevent switching loops and broadcast storms |
| Wireless LAN | Provide CYS, Data Science, and Guest wireless access | Support mobile endpoints in the corresponding VLANs |
| ASA firewall edge | Place FW1 and FW2 between the campus cores and EDGE-SW | Establish an inside/outside security boundary |
| ISP simulation | Connect EDGE-SW to an ISP router and Cloud-PT symbol | Represent the upstream network edge in Packet Tracer |

## 3. VLAN and subnet plan

The implemented user VLANs use a consistent `/24` addressing scheme with subnet mask `255.255.255.0`. Each `/24` has 254 usable host addresses. This simple pattern makes the project easier to configure, demonstrate, and troubleshoot. It is not a VLSM-optimized design; tighter VLSM sizing is a possible later improvement that would require an address-plan change.

| VLAN ID | VLAN name | IPv4 subnet | HSRP virtual gateway | Purpose / state |
|---:|---|---|---|---|
| 10 | CYS | `10.10.10.0/24` | `10.10.10.1` | CYS department; configured |
| 20 | DS | `10.10.20.0/24` | `10.10.20.1` | Data Science department; configured |
| 30 | RESEARCH | `10.10.30.0/24` | `10.10.30.1` | Research department; configured |
| 40 | MANAGEMENT | `10.10.40.0/24` | `10.10.40.1` | IT, Admin, Examination, and Admission; configured |
| 60 | VOICE | `10.10.60.0/24` | `10.10.60.1` | Voice VLAN prepared; IP phones retained in Management for the current demonstration |
| 90 | GUEST | `10.10.90.0/24` | `10.10.90.1` | Guest wireless network; configured |
| 100 | SERVER | `10.10.100.0/24` | Planned | Future central server network; not yet implemented |

### Addressing convention

For each user VLAN:

- `.1` is the HSRP virtual default gateway.
- `.2` is the CORE-SW1 SVI address.
- `.3` is the CORE-SW2 SVI address.
- Department endpoints use the `.11` and above host ranges according to the departmental allocation below.

The planned DNS address used in endpoint settings is `10.10.100.10`. The central Server VLAN 100 and its DNS service are future work, so this address should not be treated as a currently operational DNS server.

## 4. Department endpoint address allocation

All listed endpoint subnets use mask `255.255.255.0` and the department's HSRP gateway. The current lab uses static addressing on most endpoints.

### CYS — VLAN 10

- Network: `10.10.10.0/24`
- Gateway: `10.10.10.1`
- Students: `10.10.10.11`–`10.10.10.19`
- Faculty: `10.10.10.21`–`10.10.10.29`
- Lab devices: `10.10.10.31`–`10.10.10.39`
- Library devices: `10.10.10.41`–`10.10.10.49`
- Printers: `10.10.10.50`, `10.10.10.51`
- Backup server: `10.10.10.60`
- Wireless laptops: `10.10.10.71`, `10.10.10.72`

### Data Science — VLAN 20

- Network: `10.10.20.0/24`
- Gateway: `10.10.20.1`
- Students: `10.10.20.11`–`10.10.20.13`
- Faculty: `10.10.20.21`, `10.10.20.22`
- Lab devices: `10.10.20.31`, `10.10.20.32`
- Library devices: `10.10.20.41`, `10.10.20.42`
- Printers: `10.10.20.50`, `10.10.20.51`
- Backup server: `10.10.20.60`
- Wireless laptops: `10.10.20.71`, `10.10.20.72`

### Research — VLAN 30

- Network: `10.10.30.0/24`
- Gateway: `10.10.30.1`
- Faculty PCs: `10.10.30.21`, `10.10.30.22`
- Research Lab 1 PCs: `10.10.30.31`, `10.10.30.32`
- Research Lab 2 PCs: `10.10.30.41`, `10.10.30.42`
- Printer: `10.10.30.50`
- Research server: `10.10.30.60`

### Management — VLAN 40

- Network: `10.10.40.0/24`
- Gateway: `10.10.40.1`
- **IT Cell:** PCs `10.10.40.11`, `10.10.40.12`; printer `10.10.40.50`; server `10.10.40.60`
- **Admin Cell:** PCs `10.10.40.21`, `10.10.40.22`; server `10.10.40.61`
- **Examination Cell:** PCs `10.10.40.31`, `10.10.40.32`; printer `10.10.40.52`; server `10.10.40.62`
- **Admission & Fees:** PCs `10.10.40.41`, `10.10.40.42`; printer `10.10.40.53`; server `10.10.40.63`

### Guest — VLAN 90

- Network: `10.10.90.0/24`
- Gateway: `10.10.90.1`
- Guest laptops: `10.10.90.11`, `10.10.90.12`
- Guest smartphones: `10.10.90.21`, `10.10.90.22`
- Guest tablets: `10.10.90.31`, `10.10.90.32`

## 5. HSRP gateway redundancy

HSRP (Hot Standby Router Protocol) allows two Layer-3 devices to present one virtual default gateway to endpoints. Clients use the virtual `.1` address and do not need to change their gateway if the active core is replaced by the standby core.

| VLAN | Virtual gateway | Preferred Active core | Standby core |
|---:|---|---|---|
| 10 — CYS | `10.10.10.1` | CORE-SW1 | CORE-SW2 |
| 20 — Data Science | `10.10.20.1` | CORE-SW2 | CORE-SW1 |
| 30 — Research | `10.10.30.1` | CORE-SW1 | CORE-SW2 |
| 40 — Management | `10.10.40.1` | CORE-SW2 | CORE-SW1 |
| 60 — Voice | `10.10.60.1` | CORE-SW1 | CORE-SW2 |
| 90 — Guest | `10.10.90.1` | CORE-SW2 | CORE-SW1 |

The preferred Active roles are distributed between the two core switches: CORE-SW1 is preferred for VLANs 10, 30, and 60; CORE-SW2 is preferred for VLANs 20, 40, and 90. This shares gateway forwarding responsibility across both cores during normal operation.

## 6. OSPF and the three core-to-core cables

OSPF (Open Shortest Path First) runs between the two core switches over a dedicated Layer-3 `/30` link in Area 0.

- CORE-SW1 router ID: `1.1.1.1`
- CORE-SW2 router ID: `2.2.2.2`
- CORE-SW1 Fa0/2: `10.255.10.1/30`
- CORE-SW2 Fa0/2: `10.255.10.2/30`

There are three physical cables between the cores, but they do not all serve the same purpose:

| Link | CORE-SW1 port | CORE-SW2 port | Role |
|---|---|---|---|
| 1 | Fa0/2 | Fa0/2 | Dedicated Layer-3 routed link for OSPF |
| 2 | Fa0/7 | Fa0/6 | First LACP member of Port-channel1 |
| 3 | Fa0/8 | Fa0/7 | Second LACP member of Port-channel1 |

The two Layer-2 member links form `Port-channel1` (`Po1`), an 802.1Q trunk carrying VLANs `10,20,30,40,60,90`. The separate routed link keeps the OSPF adjacency distinct from the VLAN trunk. LACP combines the two physical Ethernet links into one logical EtherChannel.

## 7. Department distribution uplinks

| Distribution switch | Distribution port | Connected core | Core port | VLANs allowed in the current demo configuration |
|---|---|---|---|---|
| CYS-DIST | Fa0/1 | CORE-SW1 | Fa0/4 | 10, 60 |
| DS-DIST | Fa0/1 | CORE-SW1 | Fa0/5 | 20, 60 |
| DS-DIST | Fa0/2 | CORE-SW2 | Fa0/5 | 20, 60 |
| RESEARCH-DIST | Fa0/2 | CORE-SW1 | Fa0/6 | 30, 60 |
| RESEARCH-DIST | Fa0/1 | CORE-SW2 | Fa0/3 | 30, 60 |
| MANAGEMENT-DIST | Fa0/1 | CORE-SW2 | Fa0/4 | 40, 60, 90 |

Data Science and Research are dual-homed to both core switches. CYS and Management currently use one primary distribution-to-core uplink each. Guest access is attached through the Management distribution branch. STP controls redundant Layer-2 paths, and Research VLAN 30 was verified with CORE-SW1 as the preferred root and the alternate path toward CORE-SW2 blocked at the Research distribution switch.

## 8. Firewall, edge, and ISP addressing

The campus edge uses separate point-to-point inside links from each core to its corresponding ASA firewall, and a shared outside segment between both firewalls and EDGE-SW.

| Device / interface | IPv4 address | Network / connection |
|---|---|---|
| CORE-SW1 Fa0/1 | `10.255.1.1/30` | FW1 inside transit |
| FW1 Gi1/2 | `10.255.1.2/30` | CORE-SW1 |
| CORE-SW2 Fa0/1 | `10.255.2.1/30` | FW2 inside transit |
| FW2 Gi1/2 | `10.255.2.2/30` | CORE-SW2 |
| EDGE-SW VLAN 253 | `172.16.253.1/29` | Firewall outside segment |
| FW1 Gi1/1 | `172.16.253.2/29` | EDGE-SW outside segment |
| FW2 Gi1/1 | `172.16.253.3/29` | EDGE-SW outside segment |
| ISP Fa0/0 | `203.0.113.1/30` | EDGE-SW uplink |
| EDGE-SW Fa0/1 | `203.0.113.2/30` | ISP router |

`203.0.113.0/24` is reserved for documentation and examples, so it is used here as an ISP-side simulation range, not a real public Internet allocation. The Packet Tracer Cloud-PT icon is a provider representation and does not by itself demonstrate public Internet access.

## 9. Wireless design

The project has three wireless service areas, mapped to the same VLAN as the corresponding user group:

| Area | SSID | VLAN | Gateway |
|---|---|---:|---|
| CYS | `CYS-WIFI` | 10 | `10.10.10.1` |
| Data Science | `DS-WIFI` | 20 | `10.10.20.1` |
| Guest | `CAMPUS-GUEST` | 90 | `10.10.90.1` |

WPA2 security is configured for the wireless networks. Wireless pre-shared keys are deliberately not published in this README. Review and replace lab credentials in the Packet Tracer file before making a public repository available.

## 10. Verification and demonstration commands

Run these commands on the relevant Cisco switches and routers to inspect the project state:

```text
show vlan brief
show interfaces trunk
show standby brief
show ip ospf neighbor
show ip route
show etherchannel summary
show interfaces port-channel 1
show spanning-tree vlan 30
show spanning-tree vlan 40
show spanning-tree vlan 90
show ip interface brief
show cdp neighbors
```

Expected observations from the configured lab include:

- HSRP Active/Standby roles distributed across CORE-SW1 and CORE-SW2.
- OSPF neighbor adjacency between router IDs `1.1.1.1` and `2.2.2.2` reaching `FULL` when the routed link is up.
- EtherChannel summary showing `Po1(SU)` with its member ports bundled (`P`).
- Department trunk interfaces carrying the VLANs listed in the uplink table.
- Research VLAN 30 STP showing the preferred path toward CORE-SW1 and an alternate blocked path toward CORE-SW2.

Example endpoint gateway checks:

```text
ping 10.10.10.1
ping 10.10.20.1
ping 10.10.30.1
ping 10.10.40.1
ping 10.10.90.1
```

Use a gateway belonging to the endpoint's VLAN for a local gateway test. For cross-VLAN testing, ping a known destination host or service rather than assuming that every gateway address is a destination application.

## 11. Current implementation status and limitations

### Configured / demonstrated in the project

- Departmental VLANs 10, 20, 30, and 40, plus Voice VLAN 60 and Guest VLAN 90.
- SVI-based Layer-3 gateways and inter-VLAN routing on the multilayer cores.
- HSRP virtual gateways with Active/Standby roles split between the cores.
- OSPF core-to-core adjacency over the dedicated routed link.
- LACP EtherChannel `Po1` using two physical links.
- 802.1Q trunking between core and distribution switches.
- STP loop prevention and Research VLAN 30 root/path selection.
- Wired and wireless endpoint configuration and selected connectivity tests.
- ASA firewall interfaces and routing toward the edge, with ICMP inspection / test policy used during connectivity verification.
- ISP-facing transit addressing between EDGE-SW and the ISP router.

### Planned / not yet completed (do not treat as working features)

- Central Server VLAN 100 and its DNS, DHCP, or file services.
- NAT/PAT for complete routed Internet access.
- Guest isolation ACL blocking Guest VLAN 90 from internal departmental networks.
- Full end-to-end Internet validation through the ISP/Cloud path.
- Comprehensive failure testing for every redundant link and gateway.
- Final address optimization using VLSM. The current VLANs use `/24` networks.

Guest VLAN 90 is a separate Layer-2 network, but full access-control isolation from internal VLANs has not yet been applied. Treat this as a known security limitation in the current lab.

## 12. Design benefits

- **Organization:** departments use separate broadcast domains and consistent IP ranges.
- **Manageability:** the hierarchical core/distribution/access model makes faults easier to locate.
- **Gateway resilience:** HSRP provides a stable virtual default gateway backed by two core switches.
- **Dynamic routing:** OSPF demonstrates route exchange between the core switches.
- **Link resilience:** LACP EtherChannel groups two physical links into one logical trunk.
- **Loop protection:** STP manages redundant Layer-2 paths.
- **Expandability:** new VLANs and department access blocks can be added with a planned addressing and trunk policy.
- **Security foundation:** ASA placement, WPA2 wireless security, and a separate Guest VLAN establish a basis for additional controls.

## 13. How to open and explore

1. Install Cisco Packet Tracer 9.0 or a compatible release.
2. Download `SCN.pkt` from this repository.
3. Open Cisco Packet Tracer.
4. Select **File → Open** and choose `SCN.pkt`.
5. Use the **Logical** workspace to inspect the complete topology and links.
6. Open individual switches, routers, and ASA devices to inspect their CLI configuration.
7. Use **Simulation** mode and create test PDUs to observe actual Packet Tracer packet events. The packet events generated in your own simulation are the evidence of live behavior; this README does not claim the presentation animation is a Packet Tracer capture.


**Project:** Smart Campus Network Design Using LAN, VLAN and Network Topologies  
**Platform:** Cisco Packet Tracer 9.0  
**Course:** BTY59116 — Network Fundamentals and Practical Applications  
**Group:** 1 — Brainware University
