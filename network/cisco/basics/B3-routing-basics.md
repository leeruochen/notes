---
tags: [cisco, basics, routing, ospf]
---
# B3 Routing basics

## Static routes
```
ip route <NET> <MASK> <NEXT_HOP>
ip route <NET> <MASK> <EXIT_INT>
! default route
ip route 0.0.0.0 0.0.0.0 <NEXT_HOP>
! floating static (backup, higher AD)
ip route <NET> <MASK> <NEXT_HOP> 200
```
Every network needs a route **both ways**. The commonest "ping fails" cause is a missing return route.

## OSPF (single area)
```
router ospf 1
 router-id <X.X.X.X>
 network <NET> <WILDCARD> area 0
 passive-interface <LAN_INT>
 default-information originate
```
Needs a default route present for `default-information originate` to work (or add `always`).

## Verify
```
show ip route
show ip route <NET>
show ip protocols
show ip ospf neighbor
show ip ospf interface brief
ping <IP> source <INT>
traceroute <IP>
```
Wildcards: [[R1-placeholders-wildcards]]

Prior: [[B2-vlans-trunks-etherchannel]] · Next: [[B4-dhcp-basics]]
