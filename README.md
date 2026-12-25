# Enterprise Network Configuration & Troubleshooting Lab

A CCNA-aligned Cisco Packet Tracer lab design for a small, segmented office network. This repository focuses on networking configurations, IP addressing, routing, switching, DHCP, DNS, troubleshooting, and L1 support documentation. It contains **no Python source code**.

![Logical topology of two switches, one router, four workstations and a server](diagrams/topology.png)

## Objectives

- Configure departmental VLANs and 802.1Q trunk links.
- Configure router-on-a-stick inter-VLAN routing.
- Plan IPv4 subnets using /26, /27 and /28 prefixes.
- Configure DHCP for endpoint VLANs, static server/management addresses, and lab DNS/HTTP.
- Diagnose Layer 1, Layer 2, Layer 3 and application connectivity faults.
- Document incident evidence, resolution and escalation.
- Optionally restrict Operations traffic to the management subnet using an IPv4 ACL.

## Lab inventory

| Device | Model | Quantity |
|---|---|---:|
| Router | Cisco 2911 | 1 |
| L2 access switch | Catalyst 2960-24TT | 2 |
| End user | PC-PT | 4 |
| DNS/HTTP server | Server-PT | 1 |

## IPv4 addressing plan

| VLAN | Department | Network | Gateway | Address allocation |
|---|---|---|---|---|
| 10 | IT Support | 192.168.10.0/26 | 192.168.10.1 | DHCP .20–.62 |
| 20 | Operations | 192.168.20.0/26 | 192.168.20.1 | DHCP .20–.62 |
| 30 | Servers | 192.168.30.0/27 | 192.168.30.1 | Server .10 |
| 99 | Management | 192.168.99.0/28 | 192.168.99.1 | SW1 .11; SW2 .12 |
| 999 | Native / unused | No IP subnet | None | Unused access ports shut down |

DNS server: 192.168.30.10. Lab hostname: `helpdesk.lab.test`.

## Build the lab

1. Install/open Cisco Packet Tracer using your authorized Cisco account.
2. Add the devices and connect the ports listed in [cabling.csv](docs/cabling.csv).
3. Follow the [Packet Tracer build guide](docs/packet-tracer-build-guide.md).
4. Copy the appropriate configuration files into each device CLI from privileged EXEC mode.
5. Configure the server's static address and enable DNS and HTTP services.
6. Set all four PCs to DHCP.
7. Complete the [verification checklist](docs/verification-checklist.md). Capture actual evidence and save your completed Packet Tracer project as `enterprise-network-lab.pkt`.
8. Practice fault isolation using the [incident playbook](troubleshooting/incident-playbook.md) and [controlled fault exercises](troubleshooting/fault-injection-lab.md).

## Repository contents

| Path | Contents |
|---|---|
| configs/ | Router, two switches, optional ACL and rollback commands |
| diagrams/ | Original topology diagram and editable Graphviz source |
| docs/ | Addressing and cabling plans, lab build steps and verification checklist |
| troubleshooting/ | Incident handling playbook and editable evidence register |
| scripts/ | Optional Windows CMD and Linux shell diagnostics for authorized lab access |

## Status and limitations

**Design and configuration package, not a completed simulator file.** A Packet Tracer installation was unavailable when the package was authored. The source configurations, addressing ranges, topology and command sequence were reviewed; device-level simulation and connectivity still need to be performed. All results in the checklist are expected outcomes, not actual results. No .pkt file or fabricated screenshots are provided.

The device models and interface names assume the inventory above. Adjust interface identifiers if your simulator/device differs. This is an isolated learning topology; do not deploy the configurations on production equipment. Baseline inter-VLAN routing is deliberately unrestricted. The optional ACL is only a learning exercise and not a full security architecture.

## References

- Cisco, [Configure Inter-VLAN Routing with an External Router](https://www.cisco.com/c/en/us/support/docs/lan-switching/inter-vlan-routing/14976-50.html).
- Cisco, [Configuring the Cisco IOS XE DHCP Server](https://www.cisco.com/c/en/us/td/docs/routers/ios/config/17-x/ip-addressing/b-ip-addressing/m_config-dhcp-server-xe.pdf) (for DHCP concepts; availability depends on IOS version).

## Skills demonstrated

Cisco IOS · VLAN · 802.1Q trunking · Inter-VLAN routing · IPv4 subnetting · DHCP · DNS · TCP/IP · Access control lists · Network troubleshooting · Ticket documentation
