---
tags: [cisco, basics, hsrp, redundancy]
---
# B5 HSRP basics (first-hop redundancy)

Two L3 devices share a virtual gateway IP. Hosts use the virtual IP as their default gateway.

## Config (per VLAN interface)
```
! Active (DSW1)
interface vlan <VLAN>
 ip address <SVI_IP_1> <MASK>
 standby version 2
 standby <GROUP> ip <VIRTUAL_GW>
 standby <GROUP> priority 110
 standby <GROUP> preempt
!
! Standby (DSW2)
interface vlan <VLAN>
 ip address <SVI_IP_2> <MASK>
 standby version 2
 standby <GROUP> ip <VIRTUAL_GW>
 standby <GROUP> priority 100
 standby <GROUP> preempt
```
- Highest priority wins (default 100). Without `preempt`, a recovered higher-priority router does not take back the Active role.
- Hellos use multicast and must pass at L2 between the two devices, so the VLAN has to be allowed on the path between them.

## Optional
```
 standby <GROUP> authentication md5 key-string <KEY>
 standby <GROUP> track <OBJECT_OR_INT> decrement 20
 standby <GROUP> timers 1 3
```
Match each VLAN's active role to its STP root ([[B6-stp-basics]]) so traffic does not take a detour.

## Verify
```
show standby brief
show standby vlan <VLAN>
```
Redundant campus build: [[S1-campus-dhcp-relay-dsw]]

Prior: [[B4-dhcp-basics]] · Next: [[B6-stp-basics]]
