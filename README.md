# Company Network Design — Dual-Core, Dual-ISP

A redundant three-layer campus network built in Cisco Packet Tracer: six departments on three floors, two core routers, two multilayer switches, and two ISPs, with no single point of failure from the access switches upward.

## Table of contents

1. [Overview](#1-overview)
2. [Requirements traceability](#2-requirements-traceability)
3. [Topology](#3-topology)
4. [Device inventory](#4-device-inventory)
5. [IP addressing plan](#5-ip-addressing-plan)
6. [VLAN and switching design](#6-vlan-and-switching-design)
7. [Routing design](#7-routing-design)
8. [Internet edge: PAT](#8-internet-edge-pat-requirement-16)
9. [Redundancy and failover](#9-redundancy-and-failover)
10. [Network services](#10-network-services)
11. [Security](#11-security)
12. [Verification and test plan](#12-verification-and-test-plan-requirement-17)

---

## 1. Overview

This network connects six departments across three floors to the internet through two core routers and two ISPs, with no single point of failure from the access switches upward. It is built in Cisco Packet Tracer as a three-layer hierarchical design.

**Scope.** Covers the core routers, multilayer (distribution) switches, access switches, department VLANs, wireless access points, server room services, OSPF routing, PAT to the ISPs, and device security. The ISP routers are treated as external: they are configured only enough to answer on their public /30 links. The DNS and Email servers service will not be included in configuration.

**Design summary.**

- **Core:** CORE-R1 and CORE-R2 (Cisco 2911), each with one serial link to ISP-1 and one to ISP-2 (Cisco 2811).
- **Distribution:** Multilayer1 and Multilayer2 (Catalyst 3650-24PS) do inter-VLAN routing, share each VLAN gateway through HSRP, and connect to both core routers over routed /30 links.
- **Access:** one Catalyst 2960-24TT per department, uplinked to both multilayer switches.
- **Addressing:** departments are subnetted from 172.16.1.0 onward; public links use 195.136.17.0/28, split into four /30s.
- **Routing and NAT:** OSPF inside, default routes toward the ISPs, PAT to the address of whichever interface the traffic leaves on.

## 2. Requirements traceability

Every one of the 17 lab requirements maps to a design element below; the section column points to where it is documented.

| # | Requirement | How it is met | Section |
| --- | --- | --- | --- |
| 1 | Use Cisco Packet Tracer | Whole network built and tested in Packet Tracer | 3 |
| 2 | Hierarchical model, redundancy at every layer | Core (2 routers), distribution (2 multilayer switches), access; every access switch dual-homed; HSRP shares each VLAN gateway; rapid-PVST | 3, 9 |
| 3 | At least two ISPs, each router connected to both | CORE-R1 and CORE-R2 each have one serial link to ISP-1 and one to ISP-2 | 3, 5.3 |
| 4 | Wireless network in each department | One access point per department VLAN, SSID `<Department>-AP` with WPA2-PSK | 10.3 |
| 5 | Each department in its own VLAN and subnet | VLANs 10–60, one subnet each | 5.1, 6 |
| 6 | Subnet the base network 172.16.1.0 | /25 per department, /28 for the server room, /30 for internal links | 5 |
| 7 | Public addresses 195.136.17.0/30, .4/30, .8/30, .12/30 | Used on the four core-to-ISP serial links | 5.3 |
| 8 | Basic settings: hostname, console and enable passwords, banner, no domain lookup | Applied to every router and switch | 11.1 |
| 9 | Inter-VLAN routing on the multilayer switches | SVIs for every VLAN on Multilayer1 and Multilayer2 | 6.2 |
| 10 | Multilayer switches route and switch, with IP addresses | Routed uplinks to the core plus VLAN SVIs | 5.2, 6.2 |
| 11 | All devices get addresses from the DHCP server in the server room | DHCP pools on DHCP-Server, `ip helper-address` on each SVI | 10.1 |
| 12 | Server room devices use static addresses | VLAN 60 hosts configured manually | 10.2 |
| 13 | OSPF on routers and multilayer switches | OSPF area 0 on CORE-R1, CORE-R2, Multilayer1, Multilayer2 | 7 |
| 14 | SSH on all routers and layer 3 switches | SSH v2 with local user, VTY limited to SSH | 11.2 |
| 15 | Port security on Finance: 1 device per port, sticky, shutdown | Applied to Finance access switch ports, except Fa0/4 (Finance-AP), which carries several wireless clients | 11.3 |
| 16 | PAT using the outbound router interface address, with ACL | One PAT rule per serial interface on each core router | 8 |
| 17 | Test communication | Test plan and results | 12 |

## 3. Topology

The network follows a three-layer hierarchical model (core, distribution, access), with two devices at the core and distribution layers and every link between layers duplicated.

![Network topology](Design.png)

Each core router has one serial link to each ISP, each multilayer switch has one routed link to each core router, and each access switch trunks to both multilayer switches.

- **Core:** CORE-R1, CORE-R2. Connect to the ISPs, run PAT, inject the default route into OSPF.
- **Distribution:** Multilayer1, Multilayer2. Inter-VLAN routing, HSRP gateways, DHCP relay, OSPF.
- **Access:** one 2960 per department, with wired hosts, a printer and an access point (servers in the server room).

## 4. Device inventory

The network has 2 ISP routers, 2 core routers, 2 multilayer switches, 6 access switches and 5 access points, plus end devices.

### 4.1 Network devices

| Device | Hostname | Model | Layer / role | Location |
| --- | --- | --- | --- | --- |
| ISP-1 | ISP-1 | Cisco 2811 | Internet provider 1 (external) | ISP |
| ISP-2 | ISP-2 | Cisco 2811 | Internet provider 2 (external) | ISP |
| CORE-R1 | CORE-R1 | Cisco 2911 | Core router, PAT, OSPF | Core |
| CORE-R2 | CORE-R2 | Cisco 2911 | Core router, PAT, OSPF | Core |
| Multilayer1 | Mlt-SW1 | Catalyst 3650-24PS | Distribution, inter-VLAN routing, HSRP active, OSPF | Distribution |
| Multilayer2 | Mlt-SW2 | Catalyst 3650-24PS | Distribution, inter-VLAN routing, HSRP standby, OSPF | Distribution |
| SALES | Sales-SW | Catalyst 2960-24TT | Access switch, VLAN 10 | First floor |
| HR | HR-SW | Catalyst 2960-24TT | Access switch, VLAN 20 | First floor |
| FINANCE | Finance-SW | Catalyst 2960-24TT | Access switch, VLAN 30, port security | Second floor |
| ADMIN | Admin-SW | Catalyst 2960-24TT | Access switch, VLAN 40 | Second floor |
| ICT | ICT-SW | Catalyst 2960-24TT | Access switch, VLAN 50 | Third floor |
| SERVER-ROOM | ServerRoom-SW | Catalyst 2960-24TT | Access switch, VLAN 60 | Third floor |

### 4.2 End devices per department

| Department | Wired | Wireless (via AP) |
| --- | --- | --- |
| Sales & Marketing | Sales-PC, Sales-Printer | Sales-AP: Sales-Laptop, Sales-Tablet |
| HR & Logistics | HR-PC, HR-Printer | HR-AP: HR-Laptop, HR-Tablet |
| Finance & Accounts | Finance-PC, Finance-Printer | Finance-AP: Finance-Laptop, Finance-Tablet |
| Admin & Public Relations | Admin-PC, Admin-Printer | Admin-AP: Admin-Laptop, Admin-Tablet |
| ICT | ICT-PC, ICT-Printer | ICT-AP: ICT-Laptop, ICT-Tablet |
| Server Room | SysAdmin-PC, DHCP-Server, DNS-Server, Email-Server | none |

## 5. IP addressing plan

All internal addresses come from one contiguous block, 172.16.1.0 to 172.16.3.159, so one wildcard (`172.16.0.0 0.0.3.255`) covers the whole inside network in ACLs. 172.16.3.160 to 172.16.3.255 is left free for growth.

### 5.1 Department VLAN subnets

Each department gets a /25 (126 usable hosts). The server room only needs a few static hosts, so it gets a /28 (14 usable hosts).

| VLAN | Department | Network | Mask | Usable range | Broadcast | Default gateway |
| --- | --- | --- | --- | --- | --- | --- |
| 10 | Sales & Marketing | 172.16.1.0/25 | 255.255.255.128 | .1 – .126 | 172.16.1.127 | 172.16.1.1 |
| 20 | HR & Logistics | 172.16.1.128/25 | 255.255.255.128 | .129 – .254 | 172.16.1.255 | 172.16.1.129 |
| 30 | Finance & Accounts | 172.16.2.0/25 | 255.255.255.128 | .1 – .126 | 172.16.2.127 | 172.16.2.1 |
| 40 | Admin & Public Relations | 172.16.2.128/25 | 255.255.255.128 | .129 – .254 | 172.16.2.255 | 172.16.2.129 |
| 50 | ICT | 172.16.3.0/25 | 255.255.255.128 | .1 – .126 | 172.16.3.127 | 172.16.3.1 |
| 60 | Server Room | 172.16.3.128/28 | 255.255.255.240 | .129 – .142 | 172.16.3.143 | 172.16.3.129 |

Each default gateway is an HSRP virtual IP shared by Mlt-SW1 and Mlt-SW2; the switches' own addresses are in [6.3](#63-gateway-redundancy).

### 5.2 Core-to-distribution links (/30)

| Network | Link | Switch end | Router end |
| --- | --- | --- | --- |
| 172.16.3.144/30 | CORE-R1 ↔ Multilayer1 | Mlt-SW1 Gi1/0/1 — 172.16.3.145 | CORE-R1 G0/0 — 172.16.3.146 |
| 172.16.3.148/30 | CORE-R2 ↔ Multilayer1 | Mlt-SW1 Gi1/0/2 — 172.16.3.149 | CORE-R2 G0/0 — 172.16.3.150 |
| 172.16.3.152/30 | CORE-R1 ↔ Multilayer2 | Mlt-SW2 Gi1/0/1 — 172.16.3.153 | CORE-R1 G0/1 — 172.16.3.154 |
| 172.16.3.156/30 | CORE-R2 ↔ Multilayer2 | Mlt-SW2 Gi1/0/2 — 172.16.3.157 | CORE-R2 G0/1 — 172.16.3.158 |

The switch takes the lower address of each /30. G0/2 on both core routers is unused.

### 5.3 Public WAN links (/30)

| Network | Core end | ISP end |
| --- | --- | --- |
| 195.136.17.0/30 | CORE-R1 Se0/2/0 — 195.136.17.1 | ISP-1 Se0/3/0 — 195.136.17.2 |
| 195.136.17.4/30 | CORE-R1 Se0/2/1 — 195.136.17.5 | ISP-2 Se0/3/0 — 195.136.17.6 |
| 195.136.17.8/30 | CORE-R2 Se0/2/0 — 195.136.17.9 | ISP-1 Se0/3/1 — 195.136.17.10 |
| 195.136.17.12/30 | CORE-R2 Se0/2/1 — 195.136.17.13 | ISP-2 Se0/3/1 — 195.136.17.14 |

All WAN links use mask 255.255.255.252.

## 6. VLAN and switching design

Each department is one VLAN on its own access switch. Both multilayer switches route between VLANs, so losing either one leaves every department reachable.

### 6.1 VLANs and trunks

| VLAN ID | Name | Access switch | Uplinks |
| --- | --- | --- | --- |
| 10 | SALES | Sales-SW | Trunk to Mlt-SW1 and Mlt-SW2 |
| 20 | HR | HR-SW | Trunk to Mlt-SW1 and Mlt-SW2 |
| 30 | FINANCE | Finance-SW | Trunk to Mlt-SW1 and Mlt-SW2 |
| 40 | ADMIN | Admin-SW | Trunk to Mlt-SW1 and Mlt-SW2 |
| 50 | ICT | ICT-SW | Trunk to Mlt-SW1 and Mlt-SW2 |
| 60 | SERVER-ROOM | ServerRoom-SW | Trunk to Mlt-SW1 and Mlt-SW2 |
| 99 | Unused ports | All six access switches | None: unused Gigabit ports are assigned here and shut down ([11.4](#114-unused-ports)) |

- Ports facing PCs, printers, access points and servers are access ports in the department VLAN.
- Uplinks from each access switch to both multilayer switches are 802.1Q trunks (Gi1/0/3 to Gi1/0/8 on each multilayer switch). They allow all VLANs (the default, 1–1005) with native VLAN 1. On the access switches the uplinks are Fa0/1 and Fa0/2.
- All six VLANs are created on both multilayer switches.
- Spanning tree runs in rapid-PVST mode on all eight switches. Mlt-SW1 is root primary and Mlt-SW2 root secondary for VLANs 10–60, matching the HSRP active and standby roles, so each access switch forwards straight toward the active gateway. Rapid-PVST reconverges in seconds, so a failover is not held up by classic STP's 30 to 50 seconds.

```
! Mlt-SW1
spanning-tree vlan 10,20,30,40,50,60 root primary
! Mlt-SW2
spanning-tree vlan 10,20,30,40,50,60 root secondary
! All eight switches
spanning-tree mode rapid-pvst
```

### 6.2 Inter-VLAN routing (requirements 9, 10)

Each multilayer switch has `ip routing` enabled, one SVI per VLAN, and routed (`no switchport`) uplinks to the core routers.

```
ip routing
!
interface Vlan10
 ip address 172.16.1.2 255.255.255.128
 ip helper-address 172.16.3.130
 standby 10 ip 172.16.1.1
!
interface GigabitEthernet1/0/1
 no switchport
 ip address 172.16.3.145 255.255.255.252
```

### 6.3 Gateway redundancy

Mlt-SW1 and Mlt-SW2 share each VLAN's gateway through HSRP. Mlt-SW1 is active for all six groups; Mlt-SW2 takes over in about 10 seconds if it fails. The virtual IPs are the original gateway addresses, so the DHCP pools and server gateways did not change.

| VLAN | HSRP group | Virtual IP (gateway) | Mlt-SW1 (active, priority 110) | Mlt-SW2 (standby, priority 100) |
| --- | --- | --- | --- | --- |
| 10 | 10 | 172.16.1.1 | 172.16.1.2 | 172.16.1.3 |
| 20 | 20 | 172.16.1.129 | 172.16.1.130 | 172.16.1.131 |
| 30 | 30 | 172.16.2.1 | 172.16.2.2 | 172.16.2.3 |
| 40 | 40 | 172.16.2.129 | 172.16.2.130 | 172.16.2.131 |
| 50 | 50 | 172.16.3.1 | 172.16.3.2 | 172.16.3.3 |
| 60 | 60 | 172.16.3.129 | 172.16.3.141 | 172.16.3.142 |

VLAN 60 uses .141 and .142 because .130 to .133 belong to the servers. Elsewhere the switch addresses sit below the DHCP pool start (.6 or .134). Group numbers match VLAN IDs, so the virtual MAC is `0000.0C07.ACxx` with xx = the VLAN in hex (0a, 14, 1e, 28, 32, 3c).

Configuration for VLAN 10; the other VLANs follow the table:

```
! Mlt-SW1 (active)
interface Vlan10
 ip address 172.16.1.2 255.255.255.128
 standby 10 ip 172.16.1.1
 standby 10 priority 110
 standby 10 preempt
!
! Mlt-SW2 (standby)
interface Vlan10
 ip address 172.16.1.3 255.255.255.128
 standby 10 ip 172.16.1.1
```

`preempt` returns the active role to Mlt-SW1 once it recovers.

**Why HSRP.** A host has one default gateway. Before HSRP, both switches used the gateway address as their own SVI address, so every department VLAN had a duplicate IP: hosts used whichever switch answered ARP last, and failover depended on ARP caches expiring. HSRP gives each switch its own address and lets only the active switch answer for the shared virtual IP and MAC, so hosts keep the same gateway through a failover.

## 7. Routing design

OSPF process 10, single area 0, carries every internal route between the core routers and the multilayer switches. Both core routers inject their static default route into OSPF, so the multilayer switches send any unknown destination to whichever core router is up. The core routers also advertise their public WAN /30s. The ISPs do not run OSPF.

### 7.1 OSPF

| Device | Router ID | Process / area | Networks advertised |
| --- | --- | --- | --- |
| Mlt-SW1 | 1.1.1.1 | 10 / area 0 | VLAN 10–60 subnets, 172.16.3.144/30, 172.16.3.148/30 |
| Mlt-SW2 | 2.2.2.2 | 10 / area 0 | VLAN 10–60 subnets, 172.16.3.152/30, 172.16.3.156/30 |
| CORE-R1 | 3.3.3.3 | 10 / area 0 | 172.16.3.144/30, 172.16.3.152/30, 195.136.17.0/30, 195.136.17.4/30 |
| CORE-R2 | 4.4.4.4 | 10 / area 0 | 172.16.3.148/30, 172.16.3.156/30, 195.136.17.8/30, 195.136.17.12/30 |

All four routers use `log-adjacency-changes`. CORE-R1's configuration:

```
router ospf 10
 router-id 3.3.3.3
 log-adjacency-changes
 network 172.16.3.144 0.0.0.3 area 0
 network 172.16.3.152 0.0.0.3 area 0
 network 195.136.17.0 0.0.0.3 area 0
 network 195.136.17.4 0.0.0.3 area 0
 default-information originate
```

> **Design note — OSPF hellos go out to the ISPs.** The serial interfaces are covered by network statements, so OSPF sends hellos to ISP-1 and ISP-2, which never answer. `passive-interface Serial0/2/0` and `passive-interface Serial0/2/1` keep the subnets advertised without the hellos. Making the VLAN SVIs on the multilayer switches passive does the same for hosts.

### 7.2 Default routes to the ISPs

Each core router has a primary static default route out Se0/2/0 to ISP-1 and a floating backup out Se0/2/1 to ISP-2 (administrative distance 70), which only takes over if the ISP-1 link goes down. Both routers use the same configuration.

| Router | Primary default (AD 1) | Backup default (AD 70) |
| --- | --- | --- |
| CORE-R1 | Se0/2/0 to ISP-1 (195.136.17.2) | Se0/2/1 to ISP-2 (195.136.17.6) |
| CORE-R2 | Se0/2/0 to ISP-1 (195.136.17.10) | Se0/2/1 to ISP-2 (195.136.17.14) |

```
ip route 0.0.0.0 0.0.0.0 Serial0/2/0
ip route 0.0.0.0 0.0.0.0 Serial0/2/1 70
```

Both core routers advertise their default route into OSPF:

```
router ospf 10
 default-information originate
```

The multilayer switches therefore learn two defaults, one through each core router:

- **A core router fails:** its default disappears from OSPF and the switches use the other core router.
- **A core router loses both ISP links:** its static defaults go down, so it stops advertising (no `always` keyword) and traffic moves to the other core router.
- **One ISP link fails:** the floating default keeps the router advertising, and it sends traffic out its other ISP link.

Verify with `show ip route` on Mlt-SW1: two `O*E2 0.0.0.0/0` routes, one via CORE-R1 (172.16.3.146) and one via CORE-R2 (172.16.3.150).

The multilayer switches carry no static default route of their own. A leftover `ip route 0.0.0.0 0.0.0.0 GigabitEthernet1/0/1` (administrative distance 1) had been hiding the OSPF defaults (distance 110) and was removed.

Traffic to addresses beyond the ISPs now reaches the core routers, but the destination-based PAT in [8.2](#82-translation-rules) does not translate it yet.

## 8. Internet edge: PAT (requirement 16)

Each core router has one PAT rule per serial interface, so traffic is always translated to the address of the interface it actually leaves on. A single PAT rule tied to one interface breaks the other ISP link (see [8.3](#83-issue-found-during-testing)).

### 8.1 NAT interfaces

| Router | `ip nat inside` | `ip nat outside` |
| --- | --- | --- |
| CORE-R1 | G0/0, G0/1 (links to Mlt-SW1 and Mlt-SW2) | Se0/2/0, Se0/2/1 |
| CORE-R2 | G0/0, G0/1 (links to Mlt-SW1 and Mlt-SW2) | Se0/2/0, Se0/2/1 |

### 8.2 Translation rules

| Router | Traffic leaving | Translated to |
| --- | --- | --- |
| CORE-R1 | Se0/2/0 toward ISP-1 | 195.136.17.1 |
| CORE-R1 | Se0/2/1 toward ISP-2 | 195.136.17.5 |
| CORE-R2 | Se0/2/0 toward ISP-1 | 195.136.17.9 |
| CORE-R2 | Se0/2/1 toward ISP-2 | 195.136.17.13 |

Traffic is split by destination with two extended ACLs per router, each tied to one serial interface. CORE-R2's configuration is below; CORE-R1 uses the same structure with 195.136.17.0/30 (Se0/2/0) and 195.136.17.4/30 (Se0/2/1). Each ACL lists only the six VLAN subnets, so the core-to-switch /30 links are never translated.

```
ip access-list extended NAT-TO-ISP1
 10 permit ip 172.16.1.0 0.0.0.127 195.136.17.8 0.0.0.3
 20 permit ip 172.16.1.128 0.0.0.127 195.136.17.8 0.0.0.3
 30 permit ip 172.16.2.0 0.0.0.127 195.136.17.8 0.0.0.3
 40 permit ip 172.16.2.128 0.0.0.127 195.136.17.8 0.0.0.3
 50 permit ip 172.16.3.0 0.0.0.127 195.136.17.8 0.0.0.3
 60 permit ip 172.16.3.128 0.0.0.15 195.136.17.8 0.0.0.3
!
ip access-list extended NAT-TO-ISP2
 10 permit ip 172.16.1.0 0.0.0.127 195.136.17.12 0.0.0.3
 20 permit ip 172.16.1.128 0.0.0.127 195.136.17.12 0.0.0.3
 30 permit ip 172.16.2.0 0.0.0.127 195.136.17.12 0.0.0.3
 40 permit ip 172.16.2.128 0.0.0.127 195.136.17.12 0.0.0.3
 50 permit ip 172.16.3.0 0.0.0.127 195.136.17.12 0.0.0.3
 60 permit ip 172.16.3.128 0.0.0.15 195.136.17.12 0.0.0.3
!
ip nat inside source list NAT-TO-ISP1 interface Serial0/2/0 overload
ip nat inside source list NAT-TO-ISP2 interface Serial0/2/1 overload
```

> **Limitation.** These rules only match traffic going to the router's own two ISP /30s. That meets requirement 16 for the lab's ping tests. Traffic to any address beyond the ISPs matches neither ACL, so it would leave with a private source address and be dropped. For the same reason, failover to the backup default route ([7.2](#72-default-routes-to-the-isps)) would not work for such traffic. If the network later needs real internet access with failover, the route-map form translates by outgoing interface instead of destination:

```
route-map NAT-ISP1 permit 10
 match ip address INSIDE-NETS
 match interface Serial0/2/0
route-map NAT-ISP2 permit 10
 match ip address INSIDE-NETS
 match interface Serial0/2/1
!
ip nat inside source route-map NAT-ISP1 interface Serial0/2/0 overload
ip nat inside source route-map NAT-ISP2 interface Serial0/2/1 overload
```

Here `INSIDE-NETS` permits the six VLAN subnets with any destination. Packet Tracer may not accept this form.

### 8.3 Issue found during testing

Hosts could ping ISP-1 (195.136.17.2, .10) but not ISP-2 (195.136.17.6, .14).

- **Cause:** each core router had one rule, `ip nat inside source list 1 interface Serial0/2/0 overload`. Traffic routed out Se0/2/1 was still translated to Se0/2/0's address (.1 or .9). ISP-2 has no route to those subnets, so it dropped the replies.
- **Fix:** two extended ACLs that split traffic by destination ISP /30, each with its own PAT rule on the matching serial interface ([8.2](#82-translation-rules)).
- **Verified with:** `show ip nat translations` shows 195.136.17.5 and .13 as the inside global address for traffic to ISP-2.

## 9. Redundancy and failover

Any single core router, multilayer switch, ISP or uplink can fail and departments keep both internal and internet connectivity. The access switches and the hosts behind them are the only single points of failure.

| Failure | Expected behavior | How to test | Result |
| --- | --- | --- | --- |
| CORE-R1 down | Multilayer switches send all ISP-bound traffic to CORE-R2 | Shut CORE-R1's links to both multilayer switches, ping 195.136.17.10 from Sales-PC | Not yet tested |
| CORE-R2 down | Mirror of the above, all traffic via CORE-R1 | Shut CORE-R2's links to both multilayer switches, ping 195.136.17.2 | Not yet tested |
| ISP-1 link down on one core router | Floating default via ISP-2 takes over; PAT uses the ISP-2 interface address | Shut Se0/2/0 on CORE-R1, ping 195.136.17.6 | Not yet tested |
| ISP-1 completely down | Both core routers fail over to ISP-2 | Shut both ISP-1 serial interfaces | Not yet tested |
| Multilayer1 down | HSRP: Mlt-SW2 becomes active for all six groups in about 10 s, and rapid-PVST moves the access trunks to Mlt-SW2 | Power off Multilayer1, ping between VLANs and to the ISPs | Not yet tested |
| Access switch uplink down | Traffic uses the uplink to the other multilayer switch | Delete one uplink from an access switch, ping from that department | Not yet tested |

Section [12.3](#123-hsrp-and-spanning-tree) has the step-by-step HSRP failover test.

## 10. Network services

One DHCP server in the server room serves every department VLAN through `ip helper-address` relays on the multilayer switches. Server room devices are addressed statically.

### 10.1 DHCP (requirement 11)

| Pool | VLAN | Default gateway | DNS server | Start address | Mask | Max users | Address range |
| --- | --- | --- | --- | --- | --- | --- | --- |
| SalesPool | 10 | 172.16.1.1 | 172.16.3.131 | 172.16.1.6 | 255.255.255.128 | 120 | .6 – .125 |
| HRPool | 20 | 172.16.1.129 | 172.16.3.131 | 172.16.1.134 | 255.255.255.128 | 120 | .134 – .253 |
| FinancePool | 30 | 172.16.2.1 | 172.16.3.131 | 172.16.2.6 | 255.255.255.128 | 120 | .6 – .125 |
| AdminPool | 40 | 172.16.2.129 | 172.16.3.131 | 172.16.2.134 | 255.255.255.128 | 120 | .134 – .253 |
| ICTPool | 50 | 172.16.3.1 | 172.16.3.131 | 172.16.3.6 | 255.255.255.128 | 120 | .6 – .125 |

The first five addresses of each subnet stay out of the pools, leaving room for the gateway and the two HSRP switch addresses ([6.3](#63-gateway-redundancy)). Every pool fits inside its /25 without reaching the broadcast address.

The server also has Packet Tracer's built-in `serverPool` (start 172.16.3.128, mask 255.255.255.240, 512 users, no gateway or DNS). Every server room device is static, so nothing uses it. If a DHCP client is ever plugged into VLAN 60, it would get an unusable lease starting at the network address. Editing the pool to start at 172.16.3.134 with the 172.16.3.129 gateway, or simply turning it off, avoids that.

### 10.2 Server room static addresses (requirement 12)

| Device | IP address | Mask | Gateway |
| --- | --- | --- | --- |
| DHCP-Server | 172.16.3.130 | 255.255.255.240 | 172.16.3.129 |
| DNS-Server | 172.16.3.131 | 255.255.255.240 | 172.16.3.129 |
| SysAdmin-PC | 172.16.3.132 | 255.255.255.240 | 172.16.3.129 |
| Email-Server | 172.16.3.133 | 255.255.255.240 | 172.16.3.129 |

172.16.3.134 to 172.16.3.140 remain free for more servers (.141 and .142 are the HSRP switch addresses). The `ip helper-address` on every department SVI points to DHCP-Server, 172.16.3.130.

### 10.3 Wireless (requirement 4)

Each department has one access point bridging its wireless clients into the department VLAN, so laptops and tablets get DHCP addresses from the same pool as wired hosts.

| Access point | VLAN | SSID | Security | Passphrase |
| --- | --- | --- | --- | --- |
| Sales-AP | 10 | Sales-AP | WPA2-PSK | Sales-AP123 |
| HR-AP | 20 | HR-AP | WPA2-PSK | HR-AP123 |
| Finance-AP | 30 | Finance-AP | WPA2-PSK | Finance-AP123 |
| Admin-AP | 40 | Admin-AP | WPA2-PSK | Admin-AP123 |
| ICT-AP | 50 | ICT-AP | WPA2-PSK | ICT-AP123 |

SSID and security are set on each access point's Port 1. Finance-AP connects to the FINANCE switch on Fa0/4, which is excluded from port security ([11.3](#113-port-security-on-finance-requirement-15)).

## 11. Security

Every router and switch has the same baseline hardening, the routers and multilayer switches accept SSH only for remote access, and Finance ports allow one learned device each.

### 11.1 Basic device settings (requirement 8)

Applied to every router and switch except the ISP routers. The enable password is stored as a salted hash with `enable secret`. The console line has no secret option, so its password is hidden by `service password-encryption`. Both passwords are `cisco`:

```
hostname CORE-R1
no ip domain-lookup
enable secret cisco
banner motd # NO UNAUTHORIZED ACCESS!!! #
!
line console 0
 password cisco
 login
!
service password-encryption
```

### 11.2 SSH (requirement 14)

Applied identically to CORE-R1, CORE-R2, Mlt-SW1 and Mlt-SW2. All 16 VTY lines accept SSH version 2 only and authenticate against the local user `admin`, whose password is stored as a hash:

```
ip domain-name cisco.net
username admin secret cisco
crypto key generate rsa
  (modulus 1024)
ip ssh version 2
!
line vty 0 15
 login local
 transport input ssh
```

Any reachable interface address works as the SSH target, for example `ssh -l admin 172.16.3.145` for Mlt-SW1 or `ssh -l admin 172.16.3.146` for CORE-R1 from SysAdmin-PC.

### 11.3 Port security on Finance (requirement 15)

Applied to the Finance-SW ports that face end devices:

```
interface range FastEthernet0/3, FastEthernet0/5 - 24
 switchport mode access
 switchport access vlan 30
 switchport port-security
 switchport port-security maximum 1
 switchport port-security mac-address sticky
 switchport port-security violation shutdown
!
interface FastEthernet0/4
 description Finance-AP (no port security)
 switchport mode access
 switchport access vlan 30
```

- **Exception: Fa0/4 (Finance-AP).** Finance-Laptop and Finance-Tablet reach the switch through the access point, so several MAC addresses arrive on this one port. A one-device limit would shut it down as soon as a second wireless client sends traffic, so it is left out of port security.
- **Excluded: Fa0/1 and Fa0/2.** These are the 802.1Q trunks to Mlt-SW1 and Mlt-SW2; `switchport mode access` on them would cut Finance off from both multilayer switches.
- Recover a shut-down port with `shutdown` then `no shutdown` on the interface. Check with `show port-security interface`.

### 11.4 Unused ports

On every department switch, the unused Gigabit ports are moved into VLAN 99 and shut down. A device plugged into one gets no link, and even if a port is re-enabled by mistake, it lands in a VLAN with no gateway or DHCP instead of a department VLAN.

```
interface range GigabitEthernet0/1 - 2
 switchport mode access
 switchport access vlan 99
 shutdown
```

## 12. Verification and test plan (requirement 17)

Failover scenarios are listed in [section 9](#9-redundancy-and-failover); results are logged in [12.4](#124-results).

### 12.1 Connectivity

1. Every wired and wireless host receives a DHCP address in its own VLAN subnet (`ipconfig` on each PC, laptop, tablet).
2. Sales-PC pings HR-PC, Finance-PC, Admin-PC, ICT-PC (inter-VLAN routing).
3. Every department pings DHCP-Server, DNS-Server and Email-Server.
4. Hosts resolve server names through DNS-Server.
5. A host pings 195.136.17.2 and 195.136.17.10 (ISP-1).
6. A host pings 195.136.17.6 and 195.136.17.14 (ISP-2).

### 12.2 Device checks

| Check | Command | Expected result |
| --- | --- | --- |
| OSPF neighbors | `show ip ospf neighbor` | Each core router has 2 FULL neighbors (both multilayer switches), and the reverse |
| Routes | `show ip route` | Multilayer switches show two `O*E2 0.0.0.0/0` routes and all VLAN subnets |
| PAT | `show ip nat translations` | Inside global address matches the interface the traffic left on (.1, .5, .9 or .13) |
| DHCP relay | `show run interface vlan 10` | `ip helper-address` points at DHCP-Server |
| Trunks | `show interfaces trunk` | Both uplinks of each access switch are trunking |
| SSH | `ssh -l admin <address>` from SysAdmin-PC; `show ip ssh` | Login succeeds, Telnet is refused, SSH version 2.0 |
| Port security | `show port-security` | Finance ports secure, one sticky MAC each |
| Basic settings | Console login, `show banner motd` | Password prompt and banner appear |

### 12.3 HSRP and spanning tree

1. `show standby brief` on Mlt-SW1: all six groups Active, Mlt-SW2's address as Standby, virtual IPs as in [6.3](#63-gateway-redundancy).
2. `show standby brief` on Mlt-SW2: all six groups Standby.
3. `show spanning-tree vlan 10` on Mlt-SW1: "This bridge is the root", mode rapid-PVST.
4. Sales-PC: `arp -d`, `ping 172.16.1.1`, then `arp -a` shows 172.16.1.1 at `0000.0c07.ac0a`.
5. Sales-PC: `tracert 195.136.17.2` shows 172.16.1.2 (Mlt-SW1) as the first hop.
6. Failover: continuous ping from Sales-PC, then `shutdown` on Vlan10 of Mlt-SW1. Replies resume within about 10 s, Mlt-SW2 shows group 10 Active, and the `tracert` first hop is 172.16.1.3.
7. Recovery: `no shutdown` on Vlan10 of Mlt-SW1. It preempts back to Active and `tracert` shows 172.16.1.2 again.
8. Whole-switch failure: shut Gi1/0/3–8 on Mlt-SW1 and repeat the ping from several departments.
9. Regression: rerun [12.1](#121-connectivity) (DHCP renewal, inter-VLAN and ISP pings).

### 12.4 Results

| Date | Test | Outcome | Fix |
| --- | --- | --- | --- |
| 2026-11-22 | `show ip route` on the multilayer switches | `S* 0.0.0.0/0` directly connected via Gi1/0/1; OSPF defaults not installed | Removed the static default; two `O*E2 0.0.0.0/0` routes now appear, one via each core router ([7.2](#72-default-routes-to-the-isps)) |
| 2026-11-21 | Ping ISP-2 (195.136.17.6, .14) from hosts | Failed: traffic out Se0/2/1 translated to the Se0/2/0 address | One PAT rule per serial interface ([8.3](#83-issue-found-during-testing)) |