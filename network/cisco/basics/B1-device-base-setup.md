---
tags: [cisco, basics, base]
---
# B1 Device base setup and housekeeping

## First minutes on any IOS device
```
enable
configure terminal
hostname <HOSTNAME>
no ip domain-lookup
enable secret <PASSWORD>
service password-encryption
banner motd # Authorized access only #
!
line console 0
 logging synchronous
 exec-timeout 0 0
 login local
!
username <USER> privilege 15 secret <PASSWORD>
```
`no ip domain-lookup` stops the device hanging on mistyped commands. Revert `exec-timeout 0 0` for real hardening.

## Interfaces
```
interface <INT>
 ip address <IP> <MASK>
 no shutdown
!
interface range g1/0/1-24
 shutdown
```
Layer 2 switch management address:
```
interface vlan <MGMT_VLAN>
 ip address <IP> <MASK>
 no shutdown
ip default-gateway <GW>
```


## VLANs
```
vlan <VLAN>
 name <NAME>
```

## Access port
```
interface <INT>
 switchport mode access
 switchport access vlan <VLAN>
```

## Trunk port
```
interface <INT>
 switchport mode trunk
 switchport trunk allowed vlan <VLANS>
 switchport trunk native vlan <NATIVE>
```
Older platforms also need `switchport trunk encapsulation dot1q` first; Cat 9200L/9300L reject it. Add `switchport nonegotiate` to turn DTP off ([[1.2-switch-spoofing-dtp]]).

Modify the allowed list: `switchport trunk allowed vlan add 30` / `remove 30`.

## EtherChannel (LACP)
```
interface range <INT1>, <INT2>
 channel-group <N> mode active
!
interface port-channel <N>
 switchport mode trunk
 switchport trunk allowed vlan <VLANS>
```
Modes: LACP `active`/`passive`, PAgP `desirable`/`auto`, static `on`. Both ends need compatible modes and identical port settings.

## Inter-VLAN routing: L3 switch (SVI)
```
ip routing
interface vlan <VLAN>
 ip address <GW> <MASK>
 no shutdown
```
The VLAN must exist and have an active port (or trunk) for the SVI to come up.

## Inter-VLAN routing: router-on-a-stick
```
interface g0/0/0
 no shutdown
interface g0/0/0.<VLAN>
 encapsulation dot1Q <VLAN>
 ip address <GW> <MASK>
```
Native VLAN subinterface: `encapsulation dot1Q <VLAN> native`.

## Routed (L3) port on a switch
```
interface <INT>
 no switchport
 ip address <IP> <MASK>
```

## Verify
```
show vlan brief
show interfaces trunk
show interfaces <INT> switchport
show etherchannel summary
show ip interface brief
```
 Next: [[B3-routing-basics]]

## Save / reset / inspect
```
write memory
copy running-config startup-config
show running-config
show running-config | section <WORD>
show running-config | include <WORD>
show ip interface brief
show interfaces status
show version
!
erase startup-config
delete vlan.dat
reload
```
Cat 9k VLANs live in `vlan.dat` on flash; delete it too for a clean reset.

## Console / remote access
SSH setup: [[2.1b-ssh-http-setup]]. Hardening: [[3.1-oob-vrf-ssh-vty]].
