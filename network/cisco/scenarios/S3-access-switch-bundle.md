---
tags: [cisco, scenario, access-switch, bundle]
device: access switch (SW1 / S2)
---
# S3 Access-switch bundle
One paste for: DHCP starvation, IP and MAC spoofing, shutdown on attack, auto-recover after 30 s. Past-paper wording: "If an attack is detected, the interface should be shutdown, but recover after 30 seconds."

```
ip dhcp snooping
ip dhcp snooping vlan <VLANS>
no ip dhcp snooping information option
!
interface <UPLINK>
 ip dhcp snooping trust
!
interface range <ACCESS_RANGE>
 switchport mode access
 switchport access vlan <VLAN>
 switchport nonegotiate
 spanning-tree portfast
 spanning-tree bpduguard enable
 ip dhcp snooping limit rate <RATE>
 switchport port-security
 switchport port-security maximum 1
 switchport port-security violation shutdown
 switchport port-security mac-address sticky
 ip verify source mac-check
!
errdisable recovery cause dhcp-rate-limit
errdisable recovery cause psecure-violation
errdisable recovery cause bpduguard
errdisable recovery interval 30
```
Add if ARP poisoning is also asked: [[1.6-dai-arp-inspection]]
(`ip arp inspection vlan <VLANS>`, trust the uplink, `errdisable recovery cause arp-inspection`)

> [!note] Syntax
> IP-only spoofing: `ip verify source`. IP+MAC on older platforms: `ip verify source port-security`. `no ip dhcp snooping information option` is only needed when the DHCP server is behind a relay/router and option 82 breaks DHCP.

## Verify
```
show ip dhcp snooping
show ip dhcp snooping binding
show port-security interface <INT>
show ip verify source
show errdisable recovery
show interfaces status err-disabled
```
Parts: [[1.1-port-security]] · [[1.4-stp-protection]] · [[1.5-dhcp-snooping]] · [[1.7-ip-source-guard]]
