
# Physical Interface Connections

## 1. Overview

This document defines the physical interface assignments and cabling topology for the Nexus Technologies enterprise network.

The topology consists of 29 devices and 38 physical connections across Tampa Headquarters, Miami Branch, and a simulated ISP network.

**Status:** Physical topology built. Interface-level validation pending.

## 2. ISP Connectivity

| Source Device | Interface | Destination Device | Interface | Cable Type |
|---|---|---|---|---|
| ISP-RTR-01 | G0/0 | HQ-RTR-01 | G0/0 | Copper Crossover |
| ISP-RTR-01 | G0/1 | BR-RTR-01 | G0/0 | Copper Crossover |
| ISP-RTR-01 | G0/2 | ISP-SRV-01 | Fa0 | Copper Crossover |

## 3. Inter-Site WAN

| Source Device | Interface | Destination Device | Interface | Cable Type |
|---|---|---|---|---|
| HQ-RTR-01 | S0/3/0 | BR-RTR-01 | S0/3/0 | Serial DCE/DTE |

The Tampa router is planned as the DCE endpoint and the Miami router as the DTE endpoint.

The serial clocking assignment will be verified during implementation.

## 4. Router-to-Distribution Connections

These connections operate as Layer 3 routed links and participate in OSPF Area 0.

| Source Device | Interface | Destination Device | Interface | Cable Type |
|---|---|---|---|---|
| HQ-RTR-01 | G0/1 | HQ-DSW-01 | G0/1 | Copper Straight-Through |
| HQ-RTR-01 | G0/2 | HQ-DSW-02 | G0/1 | Copper Straight-Through |
| BR-RTR-01 | G0/1 | BR-DSW-01 | G0/1 | Copper Straight-Through |
| BR-RTR-01 | G0/2 | BR-DSW-02 | G0/1 | Copper Straight-Through |

## 5. Distribution EtherChannel Connections

Redundant physical links between distribution switches will be bundled using LACP.

Each EtherChannel will operate as an IEEE 802.1Q trunk.

| Source Device | Interface | Destination Device | Interface | Cable Type |
|---|---|---|---|---|
| HQ-DSW-01 | Fa0/23 | HQ-DSW-02 | Fa0/23 | Copper Crossover |
| HQ-DSW-01 | Fa0/24 | HQ-DSW-02 | Fa0/24 | Copper Crossover |
| BR-DSW-01 | Fa0/23 | BR-DSW-02 | Fa0/23 | Copper Crossover |
| BR-DSW-01 | Fa0/24 | BR-DSW-02 | Fa0/24 | Copper Crossover |

### Planned EtherChannel Configuration

| Location | Port Channel | Protocol | Mode |
|---|---|---|---|
| Tampa | Po1 | LACP | Layer 2 Trunk |
| Miami | Po1 | LACP | Layer 2 Trunk |

## 6. Distribution-to-Access Connections

Each access switch has redundant uplinks to both distribution switches at its respective location.

Rapid PVST+ will prevent Layer 2 switching loops.

### Tampa Headquarters

| Source Device | Interface | Destination Device | Interface | Cable Type |
|---|---|---|---|---|
| HQ-DSW-01 | Fa0/1 | HQ-ASW-01 | Fa0/23 | Copper Crossover |
| HQ-DSW-02 | Fa0/1 | HQ-ASW-01 | Fa0/24 | Copper Crossover |
| HQ-DSW-01 | Fa0/2 | HQ-ASW-02 | Fa0/23 | Copper Crossover |
| HQ-DSW-02 | Fa0/2 | HQ-ASW-02 | Fa0/24 | Copper Crossover |
| HQ-DSW-01 | Fa0/3 | HQ-ASW-03 | Fa0/23 | Copper Crossover |
| HQ-DSW-02 | Fa0/3 | HQ-ASW-03 | Fa0/24 | Copper Crossover |

### Miami Branch

| Source Device | Interface | Destination Device | Interface | Cable Type |
|---|---|---|---|---|
| BR-DSW-01 | Fa0/1 | BR-ASW-01 | Fa0/23 | Copper Crossover |
| BR-DSW-02 | Fa0/1 | BR-ASW-01 | Fa0/24 | Copper Crossover |
| BR-DSW-01 | Fa0/2 | BR-ASW-02 | Fa0/23 | Copper Crossover |
| BR-DSW-02 | Fa0/2 | BR-ASW-02 | Fa0/24 | Copper Crossover |

All distribution-to-access connections will operate as independent 802.1Q trunks.

VLAN 999 will be used as the native VLAN.

## 7. Internal Server Connections

| Access Switch | Interface | Server | Interface | VLAN |
|---|---|---|---|---:|
| HQ-ASW-03 | Fa0/1 | HQ-SRV-01 | Fa0 | 60 |
| HQ-ASW-03 | Fa0/2 | HQ-SRV-02 | Fa0 | 60 |

Both server connections use copper straight-through cables.

## 8. End-User Device Connections

All end-user connections use copper straight-through cables and static access VLAN assignments.

### Tampa Headquarters

| Access Switch | Interface | End Device | Interface | VLAN |
|---|---|---|---|---:|
| HQ-ASW-01 | Fa0/1 | HQ-IT-PC01 | Fa0 | 10 |
| HQ-ASW-01 | Fa0/2 | HQ-IT-PC02 | Fa0 | 10 |
| HQ-ASW-01 | Fa0/3 | HQ-HR-PC01 | Fa0 | 20 |
| HQ-ASW-01 | Fa0/4 | HQ-HR-PC02 | Fa0 | 20 |
| HQ-ASW-02 | Fa0/1 | HQ-FIN-PC01 | Fa0 | 30 |
| HQ-ASW-02 | Fa0/2 | HQ-FIN-PC02 | Fa0 | 30 |
| HQ-ASW-02 | Fa0/3 | HQ-OPS-PC01 | Fa0 | 40 |
| HQ-ASW-02 | Fa0/4 | HQ-OPS-PC02 | Fa0 | 40 |

### Miami Branch

| Access Switch | Interface | End Device | Interface | VLAN |
|---|---|---|---|---:|
| BR-ASW-01 | Fa0/1 | BR-SALES-PC01 | Fa0 | 50 |
| BR-ASW-01 | Fa0/2 | BR-SALES-PC02 | Fa0 | 50 |
| BR-ASW-01 | Fa0/3 | BR-OPS-PC01 | Fa0 | 40 |
| BR-ASW-01 | Fa0/4 | BR-OPS-PC02 | Fa0 | 40 |
| BR-ASW-02 | Fa0/1 | BR-GUEST-PC01 | Fa0 | 70 |
| BR-ASW-02 | Fa0/2 | BR-GUEST-PC02 | Fa0 | 70 |

## 9. Interface Configuration Standards

| Interface Role | Configuration |
|---|---|
| ISP uplinks | Layer 3 routed interface |
| Router-to-distribution | Layer 3 routed interface |
| Inter-site WAN | Serial point-to-point |
| Distribution interconnect | LACP EtherChannel trunk |
| Distribution-to-access | 802.1Q trunk |
| End-user ports | Static access mode |
| Server ports | Static access mode |
| Unused switch ports | VLAN 999 and administratively disabled |

## 10. Physical Connection Summary

| Connection Category | Quantity |
|---|---:|
| ISP connectivity | 3 |
| Inter-site WAN | 1 |
| Router-to-distribution | 4 |
| Distribution EtherChannel | 4 |
| Distribution-to-access | 10 |
| Internal server connections | 2 |
| End-user connections | 14 |
| **Total** | **38** |

### Cable Inventory

| Cable Type | Quantity |
|---|---:|
| Copper Straight-Through | 20 |
| Copper Crossover | 17 |
| Serial DCE/DTE | 1 |
| **Total** | **38** |

## 11. Physical Validation Checklist

- [ ] Verify interface assignments using CDP.
- [ ] Verify physical interface status.
- [ ] Verify serial DCE/DTE assignments.
- [ ] Verify interface descriptions.
- [ ] Verify trunk connectivity.
- [ ] Verify EtherChannel member interfaces.
- [ ] Verify access port VLAN assignments.
- [ ] Verify unused interfaces are administratively disabled.

## 12. Verification Commands

The following Cisco IOS commands will be used during implementation and troubleshooting:

- `show cdp neighbors`
- `show cdp neighbors detail`
- `show interfaces status`
- `show ip interface brief`
- `show interfaces description`
- `show interfaces trunk`
- `show etherchannel summary`
- `show spanning-tree`
- `show vlan brief`
- `show controllers serial 0/3/0`

## 13. Related Documentation

- [Business Requirements](business-requirements.md)
- [Network Design](network-design.md)
- [Device Inventory](device-inventory.md)
- [IP Addressing Plan](ip-addressing.md)
