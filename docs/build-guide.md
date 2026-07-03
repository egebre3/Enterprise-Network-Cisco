# Enterprise Network — Step-by-Step Build Guide (Packet Tracer)

Follow this top to bottom. Every step is a checkbox. Estimated time: **45–75 minutes** the first time.

Keep [`../configs/`](../configs) open in another window — you'll copy-paste those files.

---

## Legend for the Packet Tracer screen
- **Workspace** = the big white area in the middle where you drop devices.
- **Device toolbar** = bottom-LEFT. It has two rows:
  - Top row = **categories** (Routers, Switches, End Devices, Connections…).
  - Bottom row = the **specific models** for the category you clicked.
- To place a device: click its **category**, click the **model**, then click on the **workspace**.
- To open a device: **single-click it** → a window opens with tabs (Physical / Config / **CLI** / Desktop).

---

## STAGE 0 — Save the file first
- [ ] `File → Save As` → save as `Enterprise-Network.pkt` in the repository root folder.
- [ ] Press `Ctrl+S` every few steps so you never lose work.

---

## STAGE 1 — Place the devices

You need **8 devices total**. Place them roughly like the topology (HQ on the left, Branch on the right).

### Routers (3×)
- [ ] Click the **Routers** category (icon looks like a router).
- [ ] Find and click the **2911** model.
- [ ] Click the workspace **3 times** in different spots to drop 3 routers.
- They'll auto-name `Router0/1/2` — that's fine, our configs rename them to R1, R2, ISP.

Suggested layout:
```
   R1 (left-center)     R2 (right)
        |
       ISP (below R1)
```

### Switches (2×)
- [ ] Click the **Switches** category.
- [ ] Click the **2960** model (labeled `2960` / `PT-Switch` — pick the **2960-24TT**).
- [ ] Drop **2** onto the workspace: one above R1 (SW1), one above R2 (SW2).

### End devices (PCs + Server)
- [ ] Click the **End Devices** category.
- [ ] Click **PC**, then drop **at least 3 PCs near SW1** and **2 PCs near SW2**.
- [ ] Click **Server**, then drop **1 Server** near the ISP router.

> Minimum PCs to test everything: 1 SALES, 1 ENG, 1 MGMT (at HQ) + 1 branch PC. More is fine.

**Which device is which?** Click each router and rename mentally, or just remember position. After you paste configs, their CLI prompt will show `R1`, `R2`, `ISP`, so you'll always know.

---

## STAGE 2 — Cable everything

- [ ] Click the **Connections** category (looks like a **lightning bolt** ⚡).
- Two cable types you'll use:
  - **Copper Straight-Through** (solid line icon) → device-to-*different*-type (router↔switch, PC↔switch).
  - **Copper Cross-Over** (dashed line icon) → device-to-*same*-type (router↔router).

**How to connect:** click the cable type → click the **first device** → a menu of its ports pops up → pick the port → click the **second device** → pick its port.

### Cabling table — follow exactly
| # | Cable | Device A | Port A | Device B | Port B |
|---|-------|----------|--------|----------|--------|
| 1 | Straight-Through | R1 | GigabitEthernet0/0 | SW1 | GigabitEthernet0/1 |
| 2 | Cross-Over | R1 | GigabitEthernet0/1 | R2 | GigabitEthernet0/1 |
| 3 | Cross-Over | R1 | GigabitEthernet0/2 | ISP | GigabitEthernet0/0 |
| 4 | Straight-Through | R2 | GigabitEthernet0/0 | SW2 | GigabitEthernet0/1 |
| 5 | Cross-Over | ISP | GigabitEthernet0/1 | Server | FastEthernet0 |
| 6 | Straight-Through | SW1 | FastEthernet0/1 | SALES PC | FastEthernet0 |
| 7 | Straight-Through | SW1 | FastEthernet0/3 | ENG PC | FastEthernet0 |
| 8 | Straight-Through | SW1 | FastEthernet0/5 | MGMT PC | FastEthernet0 |
| 9 | Straight-Through | SW2 | FastEthernet0/1 | Branch PC | FastEthernet0 |

> **Port matters!** The access-VLAN assignments in the switch configs are tied to specific ports
> (Fa0/1-2 = SALES, Fa0/3-4 = ENG, Fa0/5 = MGMT on SW1). Plug PCs into the ports above.

- [ ] After cabling, link lights will be **red or amber** at first (interfaces are still shut / negotiating). They turn **green** after you apply configs and interfaces come up. Don't panic if they're red now.

---

## STAGE 3 — Configure the routers

Do R1, then R2, then ISP. Same procedure each time.

### 3a. Open the CLI
- [ ] Single-click the router → click the **CLI** tab.
- [ ] If you see **"Continue with configuration dialog? [yes/no]:"**, type `no` and press **Enter**.
- [ ] Press **Enter** until you get the `Router>` prompt.

### 3b. Paste the config
- [ ] Open the matching file, select **all** text, copy (`Ctrl+C`):
  - R1 → [`../configs/R1-HQ.txt`](../configs/R1-HQ.txt)
  - R2 → [`../configs/R2-Branch.txt`](../configs/R2-Branch.txt)
  - ISP → [`../configs/ISP.txt`](../configs/ISP.txt)
- [ ] Click into the Packet Tracer CLI, then **paste** (`Ctrl+V`, or right-click → Paste).
- [ ] Let it run. It will scroll through all commands.

**Things you'll see (all normal):**
- After `crypto key generate rsa modulus 1024` it prints `[OK]` and may say SSH enabled.
- The prompt changes from `Router#` to `R1#` etc. once the hostname applies.
- `write memory` at the end prints `[OK]` — that saves the config.

- [ ] Repeat 3a–3b for **R2** and **ISP**.

> **If paste stalls or a line errors:** press Enter, then paste just the remaining lines. A common cause is pasting before the `Router>` prompt is ready.

---

## STAGE 4 — Configure the switches

- [ ] Open **SW1** → CLI tab → get to the `Switch>` prompt.
- [ ] Copy all of [`../configs/SW1-HQ.txt`](../configs/SW1-HQ.txt) and paste into SW1's CLI.
- [ ] Open **SW2** → paste [`../configs/SW2-Branch.txt`](../configs/SW2-Branch.txt).

That's it — VLANs, trunk, access ports, and SSH management are all in those files.

---

## STAGE 5 — Configure the PCs (DHCP)

For **each PC**:
- [ ] Single-click the PC → **Desktop** tab → **IP Configuration**.
- [ ] Select the **DHCP** radio button.
- [ ] Wait 2–3 seconds. It should say **"DHCP request successful"** and fill in an IP:
  - SALES PC → `192.168.10.11+`
  - ENG PC → `192.168.20.11+`
  - MGMT PC → **static** (DHCP is off for VLAN 30): set IP `192.168.30.10`, mask `255.255.255.0`, gateway `192.168.30.1`, DNS `8.8.8.8`.
  - Branch PC → `192.168.40.11+`

> If a PC says "DHCP request failed," give it 10 seconds and click DHCP again — OSPF/interfaces
> may still be converging. If it keeps failing, see Troubleshooting below.

---

## STAGE 6 — Configure the Server (simulated internet)

- [ ] Single-click the **Server** → **Desktop** tab → **IP Configuration** → **Static**:
  - IP Address: `8.8.8.8`
  - Subnet Mask: `255.255.255.0`
  - Default Gateway: `8.8.8.9`
  - DNS: leave blank
- [ ] Close the window.

---

## STAGE 7 — Verify it works

Do these in order. Full command list is in [`verification.md`](./verification.md); the essentials:

### 7a. Interfaces & OSPF up
- [ ] On **R1** CLI: `show ip interface brief` → subinterfaces and g0/1, g0/2 show **up/up**.
- [ ] On **R1**: `show ip ospf neighbor` → you should see R2 as **FULL**.
- [ ] On **R2**: `show ip route ospf` → you should see HQ networks and `O*E2 0.0.0.0/0` (the default route).

### 7b. Inter-VLAN + DHCP
- [ ] SALES PC → **Desktop → Command Prompt** → `ping 192.168.30.1` (MGMT gateway) → **success**.

### 7c. End-to-end (Branch → HQ over OSPF)
- [ ] Branch PC → Command Prompt → `ping 192.168.10.1` → **success**.

### 7d. NAT to the internet
- [ ] Any PC → `ping 8.8.8.8` → **success**.
- [ ] On **R1**: `show ip nat translations` → you'll see translation entries.

### 7e. Security (ACLs)
- [ ] SALES PC → `ping 192.168.20.11` (an ENG PC) → **should FAIL** (blocked by ACL — this is correct!).
- [ ] On **R1**: `show access-lists` → the `DEPT-ISOLATION` deny counter increments.

If all of the above behave as described, **the network is complete and correct.** ✅

---

## STAGE 8 — Capture proof
- [ ] `Ctrl+S` to save the `.pkt`.
- [ ] Take a screenshot of the full topology (all green links) → save as
      `screenshots/topology.png`.
- [ ] Screenshot the `show ip ospf neighbor` and `show ip nat translations` outputs too — they're
      great evidence in documentation or an interview.

---

## Troubleshooting

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Link light stays **red** | Wrong cable type or shut interface | Router↔router = **cross-over**; router↔switch/PC = **straight**. Check the interface has `no shutdown` (routers only). |
| PC "DHCP request failed" | PC on wrong switch port, or router subinterface down | Confirm the PC is on the port from the cabling table; on the router run `show ip interface brief`. |
| `ping 8.8.8.8` fails but internal pings work | NAT or default route issue | On R1: `show ip nat statistics`, and confirm `ip route 0.0.0.0 0.0.0.0 203.0.113.1` exists (`show ip route static`). |
| Branch can't reach HQ | OSPF not adjacent | On both routers: `show ip ospf neighbor` should be **FULL**. Check the WAN link is up and both are in `area 0`. |
| SALES **can** reach ENG (should be blocked) | ACL not applied to subinterface | On R1: `show ip interface g0/0.10` → should list `Inbound access list is DEPT-ISOLATION`. |
| Can't paste into CLI | Focus not in the CLI window | Click once inside the black CLI area first, then paste. |
| `%Invalid input` on a line | Pasted at wrong prompt | Get to the base prompt (`R1#`), type `configure terminal`, then re-paste the interface section. |

---

## What "done" looks like
- All links green.
- OSPF neighbors FULL between R1 and R2.
- PCs get DHCP addresses.
- Internal PCs can ping `8.8.8.8` (NAT works).
- SALES↔ENG blocked; MGMT reachable.
- SSH works only from the MGMT PC.

When you hit that, the enterprise network is fully built, verified, and documented.
