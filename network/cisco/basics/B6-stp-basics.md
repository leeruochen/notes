---
tags: [cisco, basics, stp]
---
# B6 STP basics

## Mode and root placement
```
spanning-tree mode rapid-pvst
spanning-tree vlan <VLANS> root primary
spanning-tree vlan <VLANS> root secondary
! or explicit priority (multiples of 4096, default 32768)
spanning-tree vlan <VLANS> priority 4096
```
Lowest bridge ID (priority, then MAC) becomes root.

## Edge ports
```
interface range <ACCESS_RANGE>
 spanning-tree portfast
 spanning-tree bpduguard enable
```

## Cost / port priority (influence path choice)
```
interface <INT>
 spanning-tree vlan <VLAN> cost <N>
 spanning-tree vlan <VLAN> port-priority <N>
```

## Verify
```
show spanning-tree
show spanning-tree vlan <VLAN>
show spanning-tree summary
show spanning-tree interface <INT> detail
```
Port roles in RSTP: root, designated, alternate, backup. States: discarding, learning, forwarding.

Security features (BPDU guard, root guard): [[1.4-stp-protection]]

Prior: [[B5-hsrp-basics]] · Back to [[B1-device-base-setup]]
