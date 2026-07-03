# Topology & Design Rationale

## Devices
| Device | Model (Packet Tracer) | Role |
|--------|----------------------|------|
| R1  | 2911 Router | HQ edge router: inter-VLAN routing (router-on-a-stick), DHCP, NAT/PAT, OSPF, edge ACLs |
| R2  | 2911 Router | Branch router: inter-VLAN routing, DHCP, OSPF |
| ISP | 2911 Router | Simulated ISP / internet gateway |
| SW1 | 2960 Switch | HQ access switch (VLANs 10/20/30, trunk to R1) |
| SW2 | 2960 Switch | Branch access switch (VLAN 40, trunk to R2) |
| Server | Server-PT | Simulated internet host 8.8.8.8 |
| PCs | PC-PT | End hosts in each VLAN |

## Cabling
| From | Interface | To | Interface | Link type |
|------|-----------|----|-----------|-----------|
| R1 | Gig0/0 | SW1 | Gig0/1 | 802.1Q trunk (router-on-a-stick) |
| R1 | Gig0/1 | R2  | Gig0/1 | WAN /30 (copper cross / straight in PT) |
| R1 | Gig0/2 | ISP | Gig0/0 | Public /30 |
| R2 | Gig0/0 | SW2 | Gig0/1 | 802.1Q trunk |
| ISP | Gig0/1 | Server | FastEthernet0 | Server segment (8.8.8.8) |
| SW1 | Fa0/1..0/5 | PCs | — | access ports (VLAN 10/20/30) |
| SW2 | Fa0/1..0/5 | PCs | — | access ports (VLAN 40) |

> In Packet Tracer, use **Copper Straight-Through** for router↔switch and PC↔switch,
> and **Copper Cross-Over** (or GigE, PT auto-negotiates) for router↔router links.

## Design decisions
- **Router-on-a-stick** for inter-VLAN routing: keeps the lab to standard 2911/2960 gear
  everyone has in Packet Tracer. (A multilayer 3560 with SVIs is a documented future upgrade —
  scaling this out is exactly the kind of task automation handles well.)
- **Single OSPF area 0**: the network is small; a single area keeps the routing table clean and
  is the correct choice at this scale. Area design (ABR/stub) is a natural CCNP-level extension.
- **Default route originated by R1** (`default-information originate`): the Branch learns how to
  reach the internet dynamically instead of a hand-typed static route on every router.
- **NAT/PAT on R1 only**: one public IP, all internal sites (including Branch, via the WAN) share it.
- **Security-by-default**: SSH only (Telnet disabled), VTY locked to the MGMT subnet, and an ACL
  enforcing least-privilege between departments.

## Traffic flow examples
- **Branch PC → internet:** PC(VLAN40) → R2 → OSPF default route → R1 → NAT/PAT → ISP → 8.8.8.8.
- **Sales PC → Eng PC:** blocked by ACL on R1 (deny 192.168.10.0 ↔ 192.168.20.0).
- **Admin → any device SSH:** allowed only from a host in VLAN 30 (MGMT).
