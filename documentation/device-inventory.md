
# Device Inventory

## 1. Overview

- **Company:** Nexus Technologies (Fictional)
- **Project:** Enterprise Network Infrastructure
- **Author:** Lorenzo Marquez
- **Environment:** Cisco Packet Tracer
- **Status:** Planned

This document defines the proposed network equipment,
device naming conventions, and infrastructure
responsibilities for both office locations.

## 2. Device Naming Convention

All infrastructure devices follow a standardized
hostname format:

`LOCATION-ROLE-ID`

Example: `HQ-DSW-01`

### Location Identifiers

| Identifier | Location |
|------------|----------|
| HQ | Tampa Headquarters |
| BR | Miami Branch |
| ISP | Internet Service Provider |

### Device Role Identifiers

| Identifier | Device Role |
|------------|-------------|
| RTR | Router |
| DSW | Distribution Switch |
| ASW | Access Switch |
| SRV | Server |
| PC | Workstation |

Device identifiers use two-digit sequential numbering
to maintain consistency and support future expansion.

## 3. Tampa Headquarters

| Hostname | Model | Responsibility |
|----------|-------|----------------|
| HQ-RTR-01 | Cisco 2911 | WAN and Internet connectivity |
| HQ-DSW-01 | Cisco 3560 | Layer 3 routing and redundancy |
| HQ-DSW-02 | Cisco 3560 | Layer 3 routing and redundancy |
| HQ-ASW-01 | Cisco 2960 | IT and HR connectivity |
| HQ-ASW-02 | Cisco 2960 | Finance and Operations connectivity |
| HQ-ASW-03 | Cisco 2960 | Server infrastructure |
| HQ-SRV-01 | Server-PT | DHCP and DNS services |
| HQ-SRV-02 | Server-PT | NTP and Syslog services |

## 4. Miami Branch

| Hostname | Model | Responsibility |
|----------|-------|----------------|
| BR-RTR-01 | Cisco 2911 | WAN and Internet connectivity |
| BR-DSW-01 | Cisco 3560 | Layer 3 routing and redundancy |
| BR-DSW-02 | Cisco 3560 | Layer 3 routing and redundancy |
| BR-ASW-01 | Cisco 2960 | Sales and Operations connectivity |
| BR-ASW-02 | Cisco 2960 | Guest network connectivity |

## 5. Internet Infrastructure

| Hostname | Model | Responsibility |
|----------|-------|----------------|
| ISP-RTR-01 | Cisco 2911 | Simulated Internet routing |
| ISP-SRV-01 | Server-PT | External web services |

## 6. Equipment Summary

| Device Type | Model | Quantity |
|-------------|-------|----------|
| Router | Cisco 2911 | 3 |
| Multilayer Switch | Cisco 3560 | 4 |
| Access Switch | Cisco 2960 | 5 |
| Server | Server-PT | 3 |
| Workstation | PC-PT | TBD |
| **Total Infrastructure Devices** | | **15** |

## 7. Device Responsibilities

### Routers

- WAN connectivity
- OSPF dynamic routing
- NAT and PAT
- Internet connectivity
- Traffic filtering

### Distribution Switches

- Inter-VLAN routing
- Switched Virtual Interfaces (SVIs)
- HSRP gateway redundancy
- OSPF dynamic routing
- Access Control Lists (ACLs)
- Spanning Tree root bridge placement
- EtherChannel

### Access Switches

- VLAN assignment
- IEEE 802.1Q trunking
- Port security
- DHCP snooping
- Dynamic ARP Inspection
- PortFast
- BPDU Guard

### Servers

- Dynamic Host Configuration Protocol (DHCP)
- Domain Name System (DNS)
- Network Time Protocol (NTP)
- Centralized Syslog
- External HTTP services

## 8. Simulation Limitations

The equipment listed represents a simulated enterprise
environment and is not a production hardware recommendation.

Representative workstations will be deployed to validate
network connectivity, security policies, and redundancy.

Device models and feature support will be verified
during implementation in Cisco Packet Tracer.

## 9. Implementation Status

- [x] Device naming convention established
- [x] Proposed device inventory documented
- [ ] Device compatibility verified
- [ ] Devices deployed
- [ ] Interfaces assigned
- [ ] Devices configured
- [ ] Connectivity validated
