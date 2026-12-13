# Business Requirements

## Project Overview

- **Company:** Nexus Technologies (Fictional)
- **Project:** Enterprise Network Infrastructure
- **Author:** Lorenzo Marquez
- **Environment:** Cisco Packet Tracer
- **Status:** In Development

## Business Background

Nexus Technologies is a growing technology company with
150 employees distributed across two office locations.

The organization requires a scalable, secure, and reliable
network infrastructure that supports departmental
communication, centralized services, and business continuity.

## Office Locations

| Location | Employees | Role |
|---|---:|---|
| Tampa, FL | 100 | Headquarters |
| Miami, FL | 50 | Branch Office |

## Departments

### Tampa Headquarters

- Information Technology
- Human Resources
- Finance
- Operations
- Server Infrastructure

### Miami Branch

- Sales
- Operations
- Guest Network

## Network Requirements

| ID | Requirement | Proposed Technology |
|---|---|---|
| BR-01 | Departmental segmentation | VLANs, 802.1Q |
| BR-02 | Inter-department communication | Inter-VLAN Routing |
| BR-03 | Multi-site connectivity | OSPF |
| BR-04 | Automatic IP assignment | DHCP, DHCP Relay |
| BR-05 | Internet connectivity | NAT/PAT |
| BR-06 | Default gateway redundancy | HSRP |
| BR-07 | Redundant switching infrastructure | STP, EtherChannel |
| BR-08 | Network access restrictions | ACLs |
| BR-09 | Layer 2 security | Port Security, DHCP Snooping, DAI |
| BR-10 | Secure remote management | SSH |
| BR-11 | Centralized network services | DNS, NTP, Syslog |
| BR-12 | Guest network isolation | VLANs, ACLs |

## Design Objectives

- Scalability
- High availability
- Network security
- Efficient IP address allocation
- Centralized management
- Ease of troubleshooting

## Project Deliverables

- Logical network topology
- Physical network topology
- IP addressing and subnetting plan
- VLAN assignment table
- Router and switch configurations
- Cisco Packet Tracer simulation
- Connectivity testing results
- Security validation results
- Failover testing results

## Success Criteria

- Authorized devices can communicate across both sites.
- End devices receive IP addresses automatically.
- Internal users can access simulated external services.
- Guest devices cannot access internal corporate resources.
- Redundant paths maintain connectivity during supported
  failure scenarios.
- Network devices can be securely managed through SSH.

## Project Scope

This project is an independent network engineering lab
designed to simulate an enterprise environment.

All configurations, network addresses, and business
requirements are created for educational purposes.