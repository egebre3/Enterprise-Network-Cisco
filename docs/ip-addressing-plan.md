# IP Addressing Plan

## VLANs (HQ site)
| VLAN | Name   | Subnet            | Gateway (R1)     | DHCP | Purpose            |
|------|--------|-------------------|------------------|------|--------------------|
| 10   | SALES  | 192.168.10.0/24   | 192.168.10.1     | Yes  | Sales department   |
| 20   | ENG    | 192.168.20.0/24   | 192.168.20.1     | Yes  | Engineering        |
| 30   | MGMT   | 192.168.30.0/24   | 192.168.30.1     | No (static) | Network mgmt / SSH source |
| 99   | NATIVE | 192.168.99.0/24   | —                | No   | Native/trunk only  |

## VLAN (Branch site)
| VLAN | Name  | Subnet          | Gateway (R2)  | DHCP | Purpose        |
|------|-------|-----------------|---------------|------|----------------|
| 40   | USERS | 192.168.40.0/24 | 192.168.40.1  | Yes  | Branch users   |
| 99   | NATIVE| 192.168.99.0/24 | —             | No   | Native/trunk   |

## Point-to-point links
| Link          | Subnet          | R1            | R2            | ISP           |
|---------------|-----------------|---------------|---------------|---------------|
| HQ ↔ Branch (WAN) | 10.0.0.0/30 | 10.0.0.1 (g0/1) | 10.0.0.2 (g0/1) | — |
| HQ ↔ ISP (public) | 203.0.113.0/30 | 203.0.113.2 (g0/2) | — | 203.0.113.1 (g0/0) |

## Simulated internet host
| Device | IP        | Notes                    |
|--------|-----------|--------------------------|
| Server | 8.8.8.8   | Reached via NAT from R1  |

## DHCP details
- **R1 pool SALES:** network 192.168.10.0/24, default-gw 192.168.10.1, dns 8.8.8.8, exclude .1–.10
- **R1 pool ENG:** network 192.168.20.0/24, default-gw 192.168.20.1, dns 8.8.8.8, exclude .1–.10
- **R2 pool USERS:** network 192.168.40.0/24, default-gw 192.168.40.1, dns 8.8.8.8, exclude .1–.10
- MGMT (VLAN 30) hosts use **static** IPs so management addresses are predictable.

## Management IPs (static, VLAN 30 or device SVI)
| Device | Mgmt IP        |
|--------|----------------|
| R1     | 192.168.30.1   |
| SW1    | 192.168.30.2   |
| R2     | 192.168.40.1   |
| SW2    | 192.168.40.2   |

## Addressing rationale
- **/24 per VLAN** — simple, room to grow, easy to read on a resume/diagram.
- **/30 on WAN links** — only 2 usable hosts needed point-to-point; conserves space and is best practice.
- **203.0.113.0/24** and **8.8.8.8** are used only to *simulate* public space in the lab (203.0.113.0/24 is the TEST-NET-3 documentation range).
