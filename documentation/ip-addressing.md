
# IP Addressing Plan

## 1. Overview

This document defines the IPv4 addressing architecture for the Nexus Technologies enterprise network, supporting 150 employees across two locations.

The addressing design uses Variable Length Subnet Masking (VLSM) to optimize address utilization, support network segmentation, and accommodate future expansion.

**Design Status:** Planned — pending implementation and validation.

## 2. Address Space Allocation

| Network | Address Block | Purpose |
|---|---|---|
| Tampa Headquarters | 10.10.0.0/16 | Headquarters LAN |
| Miami Branch | 10.20.0.0/16 | Branch LAN |
| Internal Transit | 10.255.0.0/24 | Layer 3 point-to-point links |
| ISP Transit | 203.0.113.0/24 | Simulated ISP connectivity |
| External Services | 198.51.100.0/24 | Simulated public services |

Private addressing follows RFC 1918. Simulated public addressing uses RFC 5737 documentation ranges.

## 3. Addressing Standards

The following addressing conventions are used throughout the enterprise network:

- First usable IP: HSRP virtual gateway.
- Second usable IP: Distribution switch 01.
- Third usable IP: Distribution switch 02.
- Fourth usable IP onward: DHCP clients or static infrastructure.
- Management and server networks use static addressing.
- Employee and guest networks use centralized DHCP.
- Point-to-point routed links use /30 subnets.
- VLAN 999 is reserved as the native and blackhole VLAN and has no Layer 3 addressing.

## 4. VLAN Subnet Allocation

### Tampa Headquarters

| VLAN | Name | Subnet | Subnet Mask | Usable Hosts | Broadcast |
|---|---|---|---|---:|---|
| 10 | IT | 10.10.0.128/26 | 255.255.255.192 | 62 | 10.10.0.191 |
| 20 | HR | 10.10.0.192/27 | 255.255.255.224 | 30 | 10.10.0.223 |
| 30 | FINANCE | 10.10.0.64/26 | 255.255.255.192 | 62 | 10.10.0.127 |
| 40 | OPERATIONS | 10.10.0.0/26 | 255.255.255.192 | 62 | 10.10.0.63 |
| 60 | SERVERS | 10.10.1.0/28 | 255.255.255.240 | 14 | 10.10.1.15 |
| 99 | MANAGEMENT | 10.10.0.224/27 | 255.255.255.224 | 30 | 10.10.0.255 |

### Miami Branch

| VLAN | Name | Subnet | Subnet Mask | Usable Hosts | Broadcast |
|---|---|---|---|---:|---|
| 40 | OPERATIONS | 10.20.0.64/26 | 255.255.255.192 | 62 | 10.20.0.127 |
| 50 | SALES | 10.20.0.0/26 | 255.255.255.192 | 62 | 10.20.0.63 |
| 70 | GUEST | 10.20.0.128/26 | 255.255.255.192 | 62 | 10.20.0.191 |
| 99 | MANAGEMENT | 10.20.0.192/27 | 255.255.255.224 | 30 | 10.20.0.223 |

## 5. HSRP and SVI Addressing

HSRP provides first-hop redundancy through a shared virtual IP address between the distribution switches at each location.

### Tampa Headquarters

| VLAN | Department | HSRP Virtual IP | HQ-DSW-01 | HQ-DSW-02 |
|---|---|---|---|---|
| 10 | IT | 10.10.0.129 | 10.10.0.130 | 10.10.0.131 |
| 20 | HR | 10.10.0.193 | 10.10.0.194 | 10.10.0.195 |
| 30 | Finance | 10.10.0.65 | 10.10.0.66 | 10.10.0.67 |
| 40 | Operations | 10.10.0.1 | 10.10.0.2 | 10.10.0.3 |
| 60 | Servers | 10.10.1.1 | 10.10.1.2 | 10.10.1.3 |
| 99 | Management | 10.10.0.225 | 10.10.0.226 | 10.10.0.227 |

### Miami Branch

| VLAN | Department | HSRP Virtual IP | BR-DSW-01 | BR-DSW-02 |
|---|---|---|---|---|
| 40 | Operations | 10.20.0.65 | 10.20.0.66 | 10.20.0.67 |
| 50 | Sales | 10.20.0.1 | 10.20.0.2 | 10.20.0.3 |
| 70 | Guest | 10.20.0.129 | 10.20.0.130 | 10.20.0.131 |
| 99 | Management | 10.20.0.193 | 10.20.0.194 | 10.20.0.195 |

## 6. Internal Routed Links

All internal point-to-point links use a /30 subnet mask (255.255.255.252).

| Device A | Interface | IP Address | Device B | Interface | IP Address | Subnet |
|---|---|---|---|---|---|---|
| HQ-RTR-01 | G0/1 | 10.255.0.1 | HQ-DSW-01 | G0/1 | 10.255.0.2 | 10.255.0.0/30 |
| HQ-RTR-01 | G0/2 | 10.255.0.5 | HQ-DSW-02 | G0/1 | 10.255.0.6 | 10.255.0.4/30 |
| BR-RTR-01 | G0/1 | 10.255.0.9 | BR-DSW-01 | G0/1 | 10.255.0.10 | 10.255.0.8/30 |
| BR-RTR-01 | G0/2 | 10.255.0.13 | BR-DSW-02 | G0/1 | 10.255.0.14 | 10.255.0.12/30 |
| HQ-RTR-01 | S0/3/0 | 10.255.0.17 | BR-RTR-01 | S0/3/0 | 10.255.0.18 | 10.255.0.16/30 |

Internal routing will use OSPF Area 0.

## 7. ISP and External Network Addressing

| Device | Interface | IP Address | Prefix |
|---|---|---|---|
| ISP-RTR-01 | G0/0 | 203.0.113.1 | /30 |
| HQ-RTR-01 | G0/0 | 203.0.113.2 | /30 |
| ISP-RTR-01 | G0/1 | 203.0.113.5 | /30 |
| BR-RTR-01 | G0/0 | 203.0.113.6 | /30 |
| ISP-RTR-01 | G0/2 | 198.51.100.1 | /24 |
| ISP-SRV-01 | Fa0 | 198.51.100.10 | /24 |

### Default Routes

| Device | Destination | Next Hop |
|---|---|---|
| HQ-RTR-01 | 0.0.0.0/0 | 203.0.113.1 |
| BR-RTR-01 | 0.0.0.0/0 | 203.0.113.5 |

NAT/PAT will be implemented on both enterprise edge routers to provide simulated internet connectivity.

## 8. Access Switch Management

All access switches use VLAN 99 for remote management.

| Device | Management IP | Prefix | Default Gateway |
|---|---|---|---|
| HQ-ASW-01 | 10.10.0.228 | /27 | 10.10.0.225 |
| HQ-ASW-02 | 10.10.0.229 | /27 | 10.10.0.225 |
| HQ-ASW-03 | 10.10.0.230 | /27 | 10.10.0.225 |
| BR-ASW-01 | 10.20.0.196 | /27 | 10.20.0.193 |
| BR-ASW-02 | 10.20.0.197 | /27 | 10.20.0.193 |

Management access will be restricted to authorized administrators using SSH and access control lists.

## 9. Static Server Addressing

| Server | IP Address | Prefix | Default Gateway | Services |
|---|---|---|---|---|
| HQ-SRV-01 | 10.10.1.4 | /28 | 10.10.1.1 | DHCP, DNS |
| HQ-SRV-02 | 10.10.1.5 | /28 | 10.10.1.1 | NTP, Syslog, HTTP |
| ISP-SRV-01 | 198.51.100.10 | /24 | 198.51.100.1 | External HTTP |

Internal servers will use HQ-SRV-01 for DNS resolution.

## 10. DHCP Pool Allocation

Centralized DHCP services are hosted on HQ-SRV-01 (10.10.1.4).

DHCP relay will be configured on the client-facing distribution switch SVIs at both locations.

| Pool Name | VLAN | Starting IP | Ending IP | Default Gateway | Maximum Users |
|---|---|---|---|---|---:|
| HQ-IT | 10 | 10.10.0.132 | 10.10.0.190 | 10.10.0.129 | 59 |
| HQ-HR | 20 | 10.10.0.196 | 10.10.0.222 | 10.10.0.193 | 27 |
| HQ-FINANCE | 30 | 10.10.0.68 | 10.10.0.126 | 10.10.0.65 | 59 |
| HQ-OPERATIONS | 40 | 10.10.0.4 | 10.10.0.62 | 10.10.0.1 | 59 |
| BR-OPERATIONS | 40 | 10.20.0.68 | 10.20.0.126 | 10.20.0.65 | 59 |
| BR-SALES | 50 | 10.20.0.4 | 10.20.0.62 | 10.20.0.1 | 59 |
| BR-GUEST | 70 | 10.20.0.132 | 10.20.0.190 | 10.20.0.129 | 59 |

### DHCP Options

- DNS server: 10.10.1.4
- Default gateway: Respective HSRP virtual IP
- Subnet mask: Respective VLAN subnet mask
- DHCP relay destination: 10.10.1.4

The management and server VLANs are excluded from dynamic address allocation.

## 11. Capacity and Scalability

| Location | Department | Planned Clients | DHCP Capacity | Available Expansion |
|---|---|---:|---:|---:|
| Tampa | IT | 20 | 59 | 39 |
| Tampa | HR | 15 | 27 | 12 |
| Tampa | Finance | 25 | 59 | 34 |
| Tampa | Operations | 40 | 59 | 19 |
| Miami | Sales | 30 | 59 | 29 |
| Miami | Operations | 20 | 59 | 39 |
| Miami | Guest | 20 | 59 | 39 |
| **Total** | | **170** | **381** | **211** |

The addressing architecture accommodates the initial 150 employees and 20 guest devices while providing additional capacity for future expansion within each VLAN.

## 12. Design Considerations

- VLANs provide logical network segmentation.
- VLSM optimizes IPv4 address utilization.
- HSRP provides default gateway redundancy.
- OSPF provides dynamic internal routing.
- Centralized DHCP simplifies address administration.
- Static infrastructure addressing ensures consistent service accessibility.
- NAT/PAT enables simulated external connectivity.
- Extended ACLs enforce guest network isolation.
- Guest access to internal services is restricted to explicitly authorized DHCP and DNS traffic.
- Identical VLAN IDs at separate locations use independent IP subnets and broadcast domains.
- Unused address space is reserved for future expansion.

## 13. Validation Plan

The following checks will be performed after implementation:

- [ ] Verify VLAN subnet assignments.
- [ ] Verify SVI addressing.
- [ ] Verify HSRP virtual gateway availability.
- [ ] Verify HSRP failover.
- [ ] Verify routed interface connectivity.
- [ ] Verify OSPF neighbor relationships.
- [ ] Verify DHCP address allocation at both locations.
- [ ] Verify DNS resolution.
- [ ] Verify access switch management connectivity.
- [ ] Verify inter-site routing.
- [ ] Verify NAT/PAT translations.
- [ ] Verify external web server accessibility.
- [ ] Verify guest network isolation.
- [ ] Verify absence of duplicate IP addresses.
