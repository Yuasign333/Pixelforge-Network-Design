# Network Design and Implementation for Pixel Forge Game Studio

> A VLAN-segmented office network designed and simulated in Cisco Packet Tracer by **Group Kosmos**.

![Tool](https://img.shields.io/badge/Tool-Cisco%20Packet%20Tracer-1BA0D7)
![Routing](https://img.shields.io/badge/Routing-Router--on--a--Stick-orange)
![Type](https://img.shields.io/badge/Type-Academic%20Project-lightgrey)

## Table of Contents

- [Overview](#overview)
- [Objectives](#objectives)
- [Network at a Glance](#network-at-a-glance)
- [Topology](#topology)
- [IP Addressing](#ip-addressing)
- [Server Services](#server-services)
- [Security](#security)
- [Project Cost](#project-cost)
- [How to Run](#how-to-run)
- [Testing](#testing)
- [Limitations](#limitations)
- [Future Improvements](#future-improvements)
- [Team](#team)

## Overview

Pixel Forge Game Studio is a fictional game development company relocating to a larger office. This project covers its network plan: physical topology, cabling, IP addressing, routing, security, services, and cost. Kosmos is the group's fictional networking company.

## Objectives

- **Performance:** enough bandwidth for development and creative file transfers
- **Scalability:** spare ports and reserved address space for growth
- **Security:** segmentation, access control, and physical security
- **Documentation:** a design that can be implemented, maintained, and audited

## Network at a Glance

| Component | Quantity |
|---|---|
| Router (Cisco ISR4331) | 1 |
| Switches (Cisco CBS220-48T-4X) | 2 |
| Access points (Cisco Business 140AC) | 5 |
| Servers | 2 |
| Workstations | 53 |
| Shared printer | 1 |
| VLANs | 6 |

## Topology

Physical star topology centered in the Server Room, using 802.1Q trunks and router-on-a-stick inter-VLAN routing.

```text
                    RTR-01
                      |
                    SW-01 ===== SW-02
                      |           |
          IT, Creative, APs     Developer, Finance, Servers, APs
```

> **Simulation note:** Packet Tracer only offers 24-port Catalyst 2960 switches, so the `.pkt` file uses four 2960-24TT switches paired as two 48-port logical stacks.

## IP Addressing

| VLAN | Name | Subnet | Gateway |
|---|---|---|---|
| 10 | IT | 192.168.0.128/27 | 192.168.0.129 |
| 20 | Creative | 192.168.0.64/27 | 192.168.0.65 |
| 30 | Finance and Marketing | 192.168.0.96/27 | 192.168.0.97 |
| 40 | Developer | 192.168.0.0/26 | 192.168.0.1 |
| 50 | Servers | 192.168.0.160/28 | 192.168.0.161 |
| 60 | Wireless | 192.168.1.0/24 | 192.168.1.1 |

Reserved: `192.168.0.176/28` (CCTV) and `192.168.0.192/26` (new departments).

**Static hosts:** SRV-01 `192.168.0.162`, SRV-02 `192.168.0.163`, PRN-01 `192.168.0.98`

## Server Services

| Server | Services |
|---|---|
| SRV-01 | DHCP, DNS, NTP, HTTP/HTTPS intranet, Email (SMTP/POP3) |
| SRV-02 | Backup |

## Security

- VLAN segmentation per department
- Five inbound extended ACLs on RTR-01
- WPA2-PSK wireless
- Enable secret, console and VTY passwords, password encryption, and login banner
- Unused ports shut down
- Biometric lock on the Server Room (design proposal)

| Source | Can access |
|---|---|
| IT | All internal networks |
| Creative, Finance, Developer | SRV-01, printer, external networks |
| Wireless | SRV-01 and external networks only |

## Project Cost

| Item | Cost |
|---|---|
| Materials | ₱384,668.00 |
| Salaries (3 months) | ₱1,020,000.00 |
| **Total** | **₱1,404,668.00** |

## How to Run

1. Install [Cisco Packet Tracer](https://www.netacad.com/cisco-packet-tracer).
2. Clone the repository:
   ```bash
   git clone https://github.com/<your-username>/pixelforge-network-design.git
   ```
3. Open the `.pkt` file in Packet Tracer.
4. Wait for the links to come up and DHCP to assign addresses.

## Testing

| Test | Command or action | Expected result |
|---|---|---|
| Routing | `show ip route` on RTR-01 | Six directly connected VLAN subnets |
| DHCP | `ipconfig` on a PC | Address from its VLAN pool |
| DNS and web | Open `www.pixelforge.local` | Intranet loads |
| Email | Send between departments | Message received |
| ACL | Ping another department from a non-IT PC | Blocked |
| IT access | Ping any department from an IT PC | Successful |
| NTP | `show ntp status` on RTR-01 | Synchronized |

The first ping may time out while ARP resolves.

## Limitations

- DHCP depends on SRV-01 alone
- All inter-VLAN traffic shares one router trunk
- NAT and internet access are not simulated
- No management VLAN for the switches

## Future Improvements

- HSRP or VRRP redundancy
- Dedicated firewall and IPS
- Wireless LAN Controller
- 802.1X and an isolated guest VLAN
- DHCP failover and IPv6

## Team

| Member | Role |
|---|---|
| Yuan Miguel V. Mendoza | Network Engineer (IP Addressing and Routing) |
| Iram Azul | Network Designer (Physical Topology) |
| Justin Fabiculanan | Founder and Lead Security Engineer |
| Ivan Gaspar | Security and Troubleshooting Specialist |
| Jerzey Tajo | Project Planner and Cost Analyst |
| Mikhaela Viray | Network Designer (Physical Topology) |

**Course:** Data Communications and Networking 2, Southville International School and Colleges
**Submitted to:** Sir Dean Mark M. Molde
**Date:** December 9, 2026

See PDF for documentation and slides





