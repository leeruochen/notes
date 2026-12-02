---
tags: [cisco, index]
---
# Cisco Index: "task says X → open Y"

## Topic 1: LAN / Layer-2 (switches)
| Task says | Open |
|---|---|
| MAC flooding, port security, sticky, err-disable recovery | [[1.1-port-security]] |
| Switch spoofing, DTP, VLAN hopping, unused ports | [[1.2-switch-spoofing-dtp]] |
| Double tagging, native VLAN | [[1.3-double-tagging-native-vlan]] |
| STP attack, root takeover, BPDU guard, root guard, PortFast | [[1.4-stp-protection]] |
| DHCP starvation, rogue DHCP, snooping, option 82 | [[1.5-dhcp-snooping]] |
| ARP poisoning, MitM, DAI | [[1.6-dai-arp-inspection]] |
| IP/MAC address spoofing, IP Source Guard | [[1.7-ip-source-guard]] |

## Topic 2: Perimeter (routers / ASA)
| Task says | Open |
|---|---|
| Standard/extended/named/time-based/object-group ACL | [[2.1-acls]] |
| Enable SSH or HTTP on a device | [[2.1b-ssh-http-setup]] |
| ASA interfaces, nameif, routes, ICMP inspect, factory reset | [[2.2-asa-basics-mpf]] |
| Ping sweep, port scan | [[2.3-recon-defense]] |
| Spoofed IPs out to the Internet, Smurf, amplification | [[2.4-antispoofing-smurf]] |
| SYN flood | [[2.5-syn-flood-asa]] |
| Slowloris | [[2.6-slowloris-asa]] |

## Topic 3: Management, AAA, monitoring
| Task says | Open |
|---|---|
| OOB, VRF, SSH hardening, VTY ACL | [[3.1-oob-vrf-ssh-vty]] |
| Login security, TACACS+/RADIUS authentication, `login block-for` | [[3.2-aaa-authentication]] |
| Privilege levels, `aaa authorization`, parser views | [[3.3-authorization-privilege-views]] |
| Accounting, command logging | [[3.4-accounting]] |
| NTP, NTP authentication, syslog | [[3.5-ntp-syslog]] |
| NetFlow | [[3.6-flexible-netflow]] |
| SPAN / port mirroring | [[3.7-local-span]] |

## Full scenario packs (past-paper shapes)
- [[S1-campus-dhcp-relay-dsw]]: R1 DHCP server, DSW SVIs and relay, single or redundant DSW, R1 behind ASA
- [[S2-edge-asa-r2-internet]]: ASA plus edge router R2, web server reachable from the Internet, with or without NAT
- [[S3-access-switch-bundle]]: one paste block for "DHCP starvation + IP/MAC spoofing, shutdown, recover in 30 s"

## Reference
[[R1-placeholders-wildcards]] · [[R2-verify-cheatsheet]] · [[R3-pitfalls]]
