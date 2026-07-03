<h1 align="center">🌐 Enterprise Network — Cisco</h1>

<p align="center">
  <em>A multi-site enterprise network designed, configured, and verified in Cisco Packet Tracer.</em>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Cisco-Packet%20Tracer-1BA0D7?logo=cisco&logoColor=white" alt="Packet Tracer">
  <img src="https://img.shields.io/badge/Routing-OSPF-blue" alt="OSPF">
  <img src="https://img.shields.io/badge/Services-DHCP%20%7C%20NAT%20%7C%20ACL-green" alt="Services">
  <img src="https://img.shields.io/badge/Security-SSH%20%7C%20ACLs-orange" alt="Security">
  <img src="https://img.shields.io/badge/Status-Complete%20%26%20Verified-success" alt="Status">
</p>

---

## 📖 Overview

A two-site company network (**Headquarters + Branch office**) connected over a WAN link, with a
simulated ISP providing internet access. The design covers the core competencies of enterprise
routing and switching — segmentation, dynamic routing, addressing services, address translation,
and security — and every capability is **tested and proven** (see [results](#-verified-results)).

**Author:** Eyob Berihun · 📫 eyobberihungebreselassie@gmail.com

---

## 🏗️ Architecture

```
   [PCs VLAN 10/20/30]                        [PCs VLAN 40]
          |                                          |
        SW1 (2960)                                 SW2 (2960)
          | 802.1Q trunk                            | 802.1Q trunk
        R1 (2911) ==== WAN 10.0.0.0/30 ==== R2 (2911)
          |
   203.0.113.0/30  (public)
          |
        ISP (2911) ---- Server 8.8.8.8  (simulated internet)
```

<p align="center">
  <img src="./screenshots/topology.png" alt="Network topology in Packet Tracer" width="720">
</p>

---

## 🛠️ Skills demonstrated

| Area | Implementation |
|------|----------------|
| 🔀 **VLAN segmentation** | Per-department broadcast domains (Sales, Engineering, Management, Users) |
| 🧭 **Inter-VLAN routing** | Router-on-a-stick with 802.1Q subinterfaces |
| 🛰️ **OSPF** | Single-area dynamic routing between sites + default-route origination |
| 📡 **DHCP** | Automatic per-VLAN addressing with reserved static ranges |
| 🌍 **NAT / PAT** | Internal networks share one public IP to reach the internet |
| 🔒 **ACLs** | Least-privilege isolation between departments |
| 🔑 **Secure management** | SSHv2 only (Telnet disabled), management access restricted by ACL |

---

## ✅ Verified results

Every capability was tested — full plan in [`docs/verification.md`](./docs/verification.md).

<p align="center">
  <img src="./screenshots/verification.png" alt="OSPF neighbor and NAT translation output" width="720">
</p>

| Test | Result |
|------|--------|
| OSPF adjacency (R1 ↔ R2) | ✅ `FULL` |
| Routes shared + default route | ✅ `O*E2 0.0.0.0/0` |
| DHCP addressing | ✅ Leases issued |
| Inter-VLAN routing | ✅ Ping success |
| Branch → HQ over WAN | ✅ Ping success |
| Internet via NAT/PAT | ✅ Ping `8.8.8.8` + active translations |
| ACL isolation (Sales ⇋ Eng) | ✅ Correctly **blocked** |

---

## 📂 Repository structure

```
.
├── Enterprise-Network.pkt      # the Packet Tracer file — open and explore
├── configs/                    # copy-paste-ready IOS configuration per device
│   ├── R1-HQ.txt
│   ├── R2-Branch.txt
│   ├── ISP.txt
│   ├── SW1-HQ.txt
│   └── SW2-Branch.txt
├── docs/
│   ├── ip-addressing-plan.md   # every subnet, VLAN, and interface IP
│   ├── topology.md             # device roles, cabling, design rationale
│   ├── build-guide.md          # step-by-step build instructions
│   └── verification.md         # test plan with expected results
└── screenshots/                # proof it works
```

---

## 🚀 How to run it

1. Open `Enterprise-Network.pkt` in **Cisco Packet Tracer**, **or**
2. Rebuild from scratch using [`docs/build-guide.md`](./docs/build-guide.md) — place the devices,
   cable them per [`docs/topology.md`](./docs/topology.md), and paste each file from [`configs/`](./configs).
3. Validate with the checks in [`docs/verification.md`](./docs/verification.md).

---

## 🗺️ Possible enhancements
- Migrate inter-VLAN routing to a Layer-3 switch (SVIs) — a CCNP-level upgrade
- Multi-area OSPF as the network grows
- Automate configuration and auditing with Python (Netmiko) / Ansible

---

<p align="center"><sub>Built with Cisco Packet Tracer · Documentation-first, verification-driven.</sub></p>
