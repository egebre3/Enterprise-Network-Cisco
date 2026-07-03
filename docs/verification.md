# Verification & Test Plan

Run these after pasting the configs. Each check maps to a skill this network demonstrates.

## 1. VLANs & trunking
On **SW1**:
```
show vlan brief            ! VLANs 10,20,30,99 present with correct ports
show interfaces trunk      ! Gig0/1 trunking, native 99, allowed 10,20,30,99
```

## 2. Inter-VLAN routing (router-on-a-stick)
On **R1**:
```
show ip interface brief    ! g0/0.10/.20/.30 up with correct IPs
```
From a **SALES PC** (VLAN 10), ping the **MGMT gateway**:
```
ping 192.168.30.1          ! success = routing between VLANs works
```

## 3. DHCP
On a **SALES PC** set NIC to DHCP → should get a 192.168.10.11+ address.
On **R1**:
```
show ip dhcp binding       ! leases handed out
```

## 4. OSPF
On **R1** and **R2**:
```
show ip ospf neighbor      ! FULL adjacency across the WAN (10.0.0.x)
show ip route ospf         ! R1 sees 192.168.40.0/24; R2 sees 192.168.10/20/30 + default (O*E2)
```
From a **Branch PC** (VLAN 40) ping an **HQ** address:
```
ping 192.168.10.1          ! proves end-to-end routing over OSPF
```

## 5. NAT/PAT
From any internal PC:
```
ping 8.8.8.8               ! success = NAT working
```
On **R1**:
```
show ip nat translations   ! inside-local -> inside-global (203.0.113.2) entries
show ip nat statistics
```

## 6. ACLs — department isolation
From a **SALES PC** (VLAN 10):
```
ping 192.168.20.11         ! should FAIL (blocked)  -> ENG host
ping 192.168.30.1          ! should SUCCEED         -> MGMT allowed
```
On **R1**:
```
show access-lists          ! watch DEPT-ISOLATION deny counters increment
```

## 7. ACLs — management hardening (SSH)
- From a **MGMT PC** (VLAN 30): `ssh -l admin 192.168.30.1` → **succeeds**.
- From a **SALES PC** (VLAN 10): SSH to any device → **rejected** by `access-class 10 in`.
- Confirm Telnet is disabled (`transport input ssh` only).

## Expected result summary
| Test | Expected |
|------|----------|
| Intra-site inter-VLAN ping | Pass |
| DHCP lease | Pass |
| OSPF neighbor | FULL |
| Branch → HQ ping | Pass |
| Internal → 8.8.8.8 (NAT) | Pass |
| SALES → ENG ping | **Blocked** |
| SALES → MGMT ping | Pass |
| SSH from MGMT | Pass |
| SSH from non-MGMT | **Rejected** |
