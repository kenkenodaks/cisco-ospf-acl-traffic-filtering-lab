# Dual-Router OSPF, DHCP & ACL Network Lab

A multi-subnet enterprise network topology built in **SwitchLab** featuring two Cisco ISR 4331 routers running single-area OSPF (Area 0), centralized DHCP services across two LAN segments, Cisco Catalyst 9200L access switches, and standard Access Control Lists (ACLs) enforcing host-level traffic filtering.

---

## Topology Overview

```text
[PC1..PC5] ──(192.168.1.0/24)── [SW1 (C9200L)] ──(Gi1/0/6 Trunk)── [R1 (ISR 4331)]
                                                                         │
                                                                 192.168.2.0/30
                                                                     (OSPF A0)
                                                                         │
[PC6..PC8] ──(192.168.3.0/24)── [SW2 (C9200L)] ──(Gi1/0/1 Access)─ [R2 (ISR 4331)]
```

### Lab Metadata
- **Platform:** SwitchLab (`cisco-ios` / IOS XE 17.9)
- **Topology ID:** `d26933ff-912c-47f1-b039-d4a077225cf1`
- **Routing Protocol:** OSPFv2 (Process ID `1`, Area `0`)
- **Spanning Tree Mode:** Rapid-PVST (`rapid-pvst`)

---

## Network & IP Addressing Plan

| Subnet | Network Address | Subnet Mask | Prefix | Gateway / Router Interface | Purpose |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **LAN 1** | `192.168.1.0` | `255.255.255.0` | `/24` | `192.168.1.1` (`R1 Gi0/0/0`) | Site 1 User Workstations (`PC1`–`PC5`) |
| **WAN / P2P** | `192.168.2.0` | `255.255.255.252` | `/30` | `192.168.2.1` (`R1`) / `192.168.2.2` (`R2`) | Inter-Router Point-to-Point Transit Link |
| **LAN 2** | `192.168.3.0` | `255.255.255.0` | `/24` | `192.168.3.1` (`R2 Gi0/0/1`) | Site 2 User Workstations (`PC6`–`PC8`) |

---

## Device Inventory & Port Mapping

### Routers & Switches

| Device | Model | Role | Interface | Connected To | IP / Mode |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **R1** | Cisco ISR 4331 | Core Router 1 / DHCP Server | `GigabitEthernet0/0/0` | `SW1 Gi1/0/6` | `192.168.1.1/24` (ACL `25` out) |
| | | | `GigabitEthernet0/0/1` | `R2 Gi0/0/0` | `192.168.2.1/30` |
| | | | `GigabitEthernet0/0/2` | — | Administratively Down (`shutdown`) |
| **R2** | Cisco ISR 4331 | Core Router 2 / DHCP Server | `GigabitEthernet0/0/0` | `R1 Gi0/0/1` | `192.168.2.2/30` (ACL `NEK` out) |
| | | | `GigabitEthernet0/0/1` | `SW2 Gi1/0/1` | `192.168.3.1/24` (ACL `NEKNEK` out) |
| | | | `GigabitEthernet0/0/2` | — | Unassigned (`no shutdown`) |
| **SW1** | Cisco C9200L-24T-4G | Access Switch (LAN 1) | `GigabitEthernet1/0/1`–`5` | `PC1`–`PC5` (`eth0`) | Access (Default VLAN 1) |
| | | | `GigabitEthernet1/0/6` | `R1 Gi0/0/0` | `switchport mode trunk` |
| **SW2** | Cisco C9200L-24T-4G | Access Switch (LAN 2) | `GigabitEthernet1/0/1` | `R2 Gi0/0/1` | Access (Default VLAN 1) |
| | | | `GigabitEthernet1/0/2`–`4` | `PC6`–`PC8` (`eth0`) | Access (Default VLAN 1) |

### End Devices (DHCP Clients)

| Host | Switch Port | MAC Address | Assigned IP (DHCP) | Default Gateway | DNS Server |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **PC1** | `SW1 Gi1/0/1` | `02aa.bb8b.5981` | `192.168.1.2/24` | `192.168.1.1` | `8.8.8.8` |
| **PC2** | `SW1 Gi1/0/2` | `02aa.bbe9.c9a5` | `192.168.1.3/24` | `192.168.1.1` | `8.8.8.8` |
| **PC3** | `SW1 Gi1/0/3` | `02aa.bbe0.6ac3` | `192.168.1.4/24` | `192.168.1.1` | `8.8.8.8` |
| **PC4** | `SW1 Gi1/0/4` | `02aa.bbe8.1b77` | `192.168.1.5/24` | `192.168.1.1` | `8.8.8.8` |
| **PC5** | `SW1 Gi1/0/5` | `02aa.bbcf.e628` | `192.168.1.6/24` | `192.168.1.1` | `8.8.8.8` |
| **PC6** | `SW2 Gi1/0/2` | `02aa.bbae.7e25` | `192.168.3.3/24` | `192.168.3.1` | `8.8.8.8` |
| **PC7** | `SW2 Gi1/0/3` | `02aa.bb24.f76a` | `192.168.3.4/24` | `192.168.3.1` | `8.8.8.8` |
| **PC8** | `SW2 Gi1/0/4` | `02aa.bb7b.8aab` | `192.168.3.2/24` | `192.168.3.1` | `8.8.8.8` |

---

## Core Services & Routing Configuration

### 1. Dynamic Routing (OSPFv2)
Both routers run single-area OSPFv2 (`router ospf 1`) in **Area 0** to exchange reachability between LAN 1 and LAN 2:
- **R1 (`router-id 1.1.1.1`):** Advertises `192.168.1.0/24` and `192.168.2.0/30` in Area 0.
- **R2 (`router-id 2.2.2.2`):** Advertises `192.168.3.0/24` and `192.168.2.0/30` in Area 0.

### 2. DHCP Pools
- **R1 Pool (`KENKEN`):**
  - **Network:** `192.168.1.0 255.255.255.0`
  - **Excluded Addresses:** `192.168.1.1`
  - **Default Router:** `192.168.1.1` | **DNS:** `8.8.8.8` | **Lease:** 7 days
- **R2 Pool (`NEKNEK`):**
  - **Network:** `192.168.3.0 255.255.255.0`
  - **Excluded Addresses:** *None configured* (`192.168.3.1` is detected via ARP conflict probe and quarantined)
  - **Default Router:** `192.168.3.1` | **DNS:** `8.8.8.8` | **Lease:** 7 days

### 3. Standard Access Control Lists (ACLs)

| Router | ACL Name / ID | Applied Interface & Direction | Rule Summary |
| :--- | :--- | :--- | :--- |
| **R1** | `25` (Numbered) | `GigabitEthernet0/0/0` (`out`) | Denies traffic sourced from `192.168.3.3` (`PC6`) entering LAN 1; permits all other traffic. |
| **R2** | `NEK` (Named) | `GigabitEthernet0/0/0` (`out`) | Denies source `192.168.3.2` with wildcard `0.0.0.255` (effectively blocking the entire `192.168.3.0/24` subnet outbound toward R1). |
| **R2** | `NEKNEK` (Named) | `GigabitEthernet0/0/1` (`out`) | Denies traffic sourced from `192.168.1.3` (`PC2`) entering LAN 2; permits all other traffic. |

---

## Configuration Notes & Troubleshooting Observations

1. **Over-broad Wildcard Mask in R2 ACL `NEK`:**
   In `R2`, sequence `10` of `ip access-list standard NEK` is configured as `deny 192.168.3.2 0.0.0.255`. Because the wildcard mask `0.0.0.255` ignores the entire fourth octet, this rule matches **all hosts in `192.168.3.0/24`** rather than just `192.168.3.2` (`PC8`), preventing any LAN 2 host from reaching LAN 1 or `192.168.2.1`. To block only `PC8`, change the wildcard mask to `0.0.0.0` (or `host 192.168.3.2`).
2. **Missing DHCP Exclusion on R2:**
   `R2` lacks an `ip dhcp excluded-address 192.168.3.1` command. While DHCP conflict detection quarantined `192.168.3.1` during simulation, adding `ip dhcp excluded-address 192.168.3.1` is recommended best practice.
3. **Trunk vs. Access Port on R1/SW1 Uplink:**
   `SW1 GigabitEthernet1/0/6` is configured as `switchport mode trunk`, while `R1 GigabitEthernet0/0/0` is configured as a standard routed port without subinterfaces. Traffic currently passes over the native VLAN (VLAN 1), though matching both ends as access ports (or configuring 802.1Q subinterfaces) is cleaner for production designs.

---

## Verification Commands

Use the following Cisco IOS commands in the SwitchLab CLI to verify topology health:

```ios
! Verify OSPF neighbor adjacency and routing table
show ip ospf neighbor
show ip route ospf

! Verify DHCP leases and conflict logs
show ip dhcp binding
show ip dhcp conflict

! Verify ACL hit counts and interface bindings
show access-lists
show ip interface brief
```
