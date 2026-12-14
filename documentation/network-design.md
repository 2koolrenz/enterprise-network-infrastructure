
# Enterprise Network Design

## 1. Overview

- **Company:** Nexus Technologies (Fictional)
- **Author:** Lorenzo Marquez
- **Architecture:** Two-Tier Collapsed Core
- **Environment:** Cisco Packet Tracer
- **Status:** In Development

## 2. Architecture Selection

Nexus Technologies will implement a two-tier hierarchical
network architecture that combines the core and distribution
layers into a single collapsed core layer.

This architecture was selected based on the organization's
size, operational requirements, scalability needs, and
infrastructure complexity.

### Design Justification

- Reduced infrastructure costs
- Simplified network management
- High availability through redundant multilayer switches
- Improved network scalability
- Efficient inter-VLAN routing
- Centralized network policy enforcement
- Reduced operational complexity

## 3. Network Locations

| Location | Employees | Function |
|----------|-----------|----------|
| Tampa, FL | 100 | Headquarters |
| Miami, FL | 50 | Branch Office |

## 4. Network Layers

### 4.1 Collapsed Core Layer

The collapsed core layer combines the functionality of
the traditional core and distribution layers.

Responsibilities:

- Inter-VLAN routing
- Layer 3 connectivity
- HSRP gateway redundancy
- Access control enforcement
- OSPF dynamic routing
- Spanning Tree root bridge placement
- Aggregation of access layer connections

### 4.2 Access Layer

The access layer provides network connectivity to
end-user devices and servers.

Responsibilities:

- VLAN assignment
- IEEE 802.1Q trunking
- Port security
- DHCP snooping
- Dynamic ARP Inspection
- PortFast and BPDU Guard

### 4.3 WAN and Internet Edge

The WAN and Internet edge provides connectivity between
the headquarters, branch office, and external networks.

Responsibilities:

- Inter-site connectivity
- OSPF routing
- NAT and PAT
- Internet access
- Traffic filtering

## 5. High Availability

The network will implement the following technologies
to improve availability:

- Hot Standby Router Protocol (HSRP)
- Link Aggregation Control Protocol (LACP)
- Rapid Per-VLAN Spanning Tree Plus (Rapid PVST+)
- Redundant access layer uplinks
- Redundant multilayer switches

## 6. Design Limitations

The simulated environment will use representative
end-user devices instead of deploying 150 individual
workstations.

Cisco Packet Tracer hardware and feature limitations
may affect certain implementation decisions.

A single edge router per location is initially proposed,
which introduces a WAN and Internet edge single point
of failure.

## 7. Design Status

- [x] Business requirements defined
- [x] Network architecture selected
- [ ] Device inventory finalized
- [ ] Logical topology completed
- [ ] Physical topology completed
- [ ] VLAN assignments completed
- [ ] IP addressing scheme completed
- [ ] Network implementation completed
- [ ] Network validation completed
