# FAST University Inter-Campus Network (Cisco Packet Tracer)

Computer Networks Project 2: an 8-router inter-campus network for a university, built and tested in **Cisco Packet Tracer 9.0**. It upgrades an earlier static-routing network (Assignment 02) with OSPF, redundant links with automatic failover, DHCP, DNS, access control lists, and, as bonus work, a GRE tunnel and IPv6 dual-stack.

**Author:** Mohammad Abdul Hadi (24I-6538), Data Communication and Computer Networks

## Files

| File | Description |
|------|-------------|
| `24I-6538_CN_Project2.pkt` | The Packet Tracer network |
| `24I-6538_CN_Project_report.pdf` | Full report with topology screenshots, configurations and test results |
| `images/TOPO_left.png`, `images/TOPO_right.png` | Topology screenshots shown below |

## Opening the project

1. Install **Cisco Packet Tracer 9.0** or later (free with a Cisco Networking Academy account at <https://www.netacad.com>). Older versions may not open a file saved in 9.0.
2. Open Packet Tracer, choose **File > Open**, and select `24I-6538_CN_Project2.pkt`.
3. Wait for the links to turn green (or press **Fast Forward Time** at the bottom right) so OSPF and DHCP can converge.

### Router login

All 8 routers use the same passwords (stored encrypted with `service password-encryption`):

| Prompt | Password |
|--------|----------|
| Console | `Console@6538` |
| Enable secret | `Enable@6538` |

## Topology

![Left side of the topology](images/TOPO_left.png)

*Figure 1: Left side of the topology: Head Office, External, Islamabad (with servers), Lahore and Karachi*

![Right side of the topology](images/TOPO_right.png)

*Figure 2: Right side of the topology: Lahore, Karachi, Peshawar, Multan and Faisalabad*

Eight routers connected over serial and Ethernet WAN links:

**Head Office, External, Islamabad, Lahore, Karachi, Multan, Faisalabad, Peshawar**

Head Office, Faisalabad and Peshawar are Cisco 2911 routers (needed for GRE and IPv6); the others are generic Router-PT. Islamabad also hosts the server subnet with the Flex and Numun web servers and a DNS server. The External router has its own LAN with two External-PCs that represent users outside the university.

### Addressing

| Purpose | Range |
|---------|-------|
| Private campus LANs (behind NAT) | `10.38.0.0/16`, one `/24` per LAN, gateway `.1` |
| WAN links | `/30` subnets from `198.51.100.0/24` |
| Islamabad public servers | `203.0.113.0/29` |
| External LAN | `192.0.2.0/24` |
| GRE tunnel (bonus) | `172.16.0.0/30` |
| IPv6 (bonus) | `2001:DB8:38::/48` |

| Site | LAN | Network |
|------|-----|---------|
| Head Office | Administration | 10.38.61.0/24 |
| Islamabad | Academic / Administration / Labs | 10.38.1.0/24, 10.38.2.0/24, 10.38.3.0/24 |
| Lahore | Academic / Administration / Labs | 10.38.11.0/24, 10.38.12.0/24, 10.38.13.0/24 |
| Karachi | Academic / Administration / Labs | 10.38.21.0/24, 10.38.22.0/24, 10.38.23.0/24 |
| Peshawar | LAN | 10.38.31.0/24 |
| Faisalabad | LAN | 10.38.41.0/24 |
| Multan | LAN | 10.38.51.0/24 |

| Server | Address | Name |
|--------|---------|------|
| Flex web server | 203.0.113.2 | `flex.fast.edu.pk` |
| Numun web server | 203.0.113.3 | `numun.fast.edu.pk` |
| DNS server (also DHCP for Islamabad Labs) | 203.0.113.4 | `dns.fast.edu.pk` |

## What is configured

### OSPF
- OSPF process 1, area 0, on all 8 routers, with router IDs `1.1.1.1` (Head Office) to `8.8.8.8` (Peshawar).
- Only public networks are advertised: WAN links, the server subnet, the External LAN and the Peshawar loopback. Private LANs stay behind NAT and never appear in OSPF.
- LAN-facing interfaces are passive.

### Redundant links and failover
- **Lahore to Karachi:** serial primary link (OSPF cost 10) plus a FastEthernet backup (cost 100).
- **Faisalabad to Peshawar:** serial primary link (cost 10) plus a GigabitEthernet backup (cost 100).
- **Peshawar** uses a default route plus a floating static default route (administrative distance 120) over the backup link.
- Tested with `tracert` before and after shutting down each primary link; traffic moves to the backup path and connectivity is kept.

### DHCP
- Every PC gets its address by DHCP. Each router has one pool per LAN with the gateway and DNS server `203.0.113.4`; the gateway address is excluded.
- Islamabad Labs is served by the DHCP service on the DNS server, reached through `ip helper-address 203.0.113.4`.

### DNS
- A records for `flex.fast.edu.pk`, `numun.fast.edu.pk` and `dns.fast.edu.pk`.
- Both web pages open by name from every campus and from the External-PC.

### Access control lists
- **ACL 110 (Lahore):** blocks the Labs LAN from reaching the Administration LAN. Applied inbound on the Labs interface; all other traffic is allowed.
- **ACL 120 (Islamabad):** protects the server subnet. From outside Islamabad it allows only HTTP, HTTPS, DNS, and ping from the Head Office NAT address `198.51.100.2`. Applied inbound on both Islamabad WAN interfaces.

### Bonus
- **GRE tunnel** between Head Office and Faisalabad (`172.16.0.0/30`) so the two private LANs reach each other directly without NAT.
- **IPv6 dual-stack** between Faisalabad and Peshawar on both WAN links and both LANs, routed with OSPFv3 (same 10/100 costs). PCs get IPv6 addresses by SLAAC, and IPv6 fails over to the backup link too.

## Quick tests to try

| Test | Where | Expected |
|------|-------|----------|
| `show ip ospf neighbor` | Any router | Neighbors in FULL state |
| `ipconfig /all` | Any campus PC | DHCP address, gateway `.1`, DNS `203.0.113.4` |
| `nslookup flex.fast.edu.pk` | Any PC | `203.0.113.2` |
| Web browser `http://numun.fast.edu.pk` | Any PC or External-PC | Page loads |
| `ping 10.38.12.2` | Lahore Labs PC | Blocked by ACL 110 |
| `ping 203.0.113.2` | Head Office PC | Succeeds; from External-PC it is blocked |
| `tracert 10.38.41.2` | Head Office PC | Goes through the tunnel (`172.16.0.2`) |
| `shutdown` on Lahore `Serial2/0`, then `tracert` | Islamabad Labs PC to `198.51.100.41` | Path switches to the backup link |

See `24I-6538_CN_Project_report.pdf` for full configurations, screenshots of every test, and the problems faced during the build.
