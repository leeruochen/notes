---
tags: [cisco, exodia, paste-sheet]
---
# EXODIA: paste sheet for every device

**How to use**
1. Work out the addressing first ([[R1-placeholders-wildcards]], [[R4-rack-ip-table]]).
2. Copy **one block** into a text editor, find/replace every `<PLACEHOLDER>`, then paste into the device.
3. Paste about 20-30 lines at a time, or set a per-line delay in PuTTY/Tera Term.
4. Lines starting with `!` are comments. Lines starting with `! >>` are **optional**: remove the `! >>` to use them.
5. Run the VERIFY block of the same section and screenshot it.
6. Never apply AAA, VTY ACLs or VRF changes without a second session or the console open.

**Sections**

| # | Section | Use for |
|---|---|---|
| 1 | EXODIA SWITCH | access / layer 2 switch (SW1, SW2, S2) |
| 2 | EXODIA LAYER 3 SWITCH | distribution switch (DSW1, DSW2, S3) |
| 3 | EXODIA ROUTER | R1 (DHCP), R2 (edge) |
| 4 | EXODIA FIREWALL | Cisco ASA (FW1) |
| 5 | EXODIA COMMON | SSH, AAA, NTP, syslog, NetFlow, SPAN: paste on **any** IOS device |

**Platform:** Catalyst 9200L/9300L (IOS-XE), ISR routers, ASA 9.x on Firepower 1010. If a command is rejected, use `?`.

**Common placeholders**

| Placeholder | Meaning |
|---|---|
| `<INT>` `<UPLINK>` `<TRUNK>` | interface names |
| `<ACCESS_RANGE>` `<UNUSED_RANGE>` | e.g. `g1/0/2-24` |
| `<VLAN>` `<VLANS>` `<NATIVE_VLAN>` | e.g. `10` / `10,20` / `500` |
| `<NET>` `<MASK>` `<WILDCARD>` `<GW>` | network, mask, wildcard, gateway |
| `<DHCP_SERVER_IP>` | address of the DHCP server (R1) |
| `<NTP_IP>` `<SYSLOG_IP>` `<TACACS_IP>` `<KEY>` | servers and shared secrets |
| `<NAMEIF>` | ASA interface name (outside, inside, dmz) |
| `<WEB_IP>` | web server address as the ASA sees it |

---

# 1. EXODIA SWITCH
Layer 2 access switch. Order: base, VLANs/ports, STP, port security, DHCP snooping, DAI, IPSG, errdisable.

### 1.1 Base
```
hostname <HOSTNAME>
no ip domain-lookup
enable secret <PASSWORD>
username <USER> privilege 15 secret <PASSWORD>
service password-encryption
line console 0
 logging synchronous
 exit
!
! management address (L2 switch)
interface vlan <MGMT_VLAN>
 ip address <IP> <MASK>
 no shutdown
ip default-gateway <GW>
```

### 1.2 VLANs, access, trunk
```
vlan <VLAN>
!
interface range <ACCESS_RANGE>
 switchport mode access
 switchport access vlan <VLAN>
!
interface <TRUNK>
 switchport mode trunk
 switchport trunk allowed vlan <VLANS>
 switchport trunk native vlan <NATIVE_VLAN>
```

### 1.3 Switch spoofing (DTP) and double tagging
```
! turn DTP off on every port that is hard-coded
interface range <ACCESS_RANGE>
 switchport nonegotiate
interface <TRUNK>
 switchport nonegotiate
!
! unused ports: park in a dead VLAN and shut
interface range <UNUSED_RANGE>
 switchport mode access
 switchport access vlan 100
 shutdown
!
! >> vlan dot1q tag native
! (tag the native VLAN: both ends of every trunk must match)
```

### 1.4 STP protection
```
spanning-tree mode rapid-pvst
spanning-tree vlan <VLANS> priority <4096|24576>
!
interface range <ACCESS_RANGE>
 spanning-tree portfast
 spanning-tree bpduguard enable
!
! on ports facing switches that must never become root
interface <DOWNLINK>
 spanning-tree guard root
!
errdisable recovery cause bpduguard
```

### 1.5 Port security (MAC flooding)
```
interface range <ACCESS_RANGE>
 switchport port-security
 switchport port-security maximum 1
 switchport port-security mac-address sticky
 switchport port-security violation shutdown
!
errdisable recovery cause psecure-violation
! other violation modes: restrict, protect
! >> switchport port-security mac-address <MAC>
```

### 1.6 DHCP snooping (starvation and rogue server)
```
ip dhcp snooping
ip dhcp snooping vlan <VLANS>
! if DHCP server is across a relay/router (see option 82 below)
no ip dhcp snooping information option
!
interface <UPLINK_OR_SERVER_PORT>
 ip dhcp snooping trust
!
interface range <ACCESS_RANGE>
 ip dhcp snooping limit rate <RATE>
!
errdisable recovery cause dhcp-rate-limit
errdisable recovery interval 30
```
Option 82 trap: pick one fix, either `no ip dhcp snooping information option` here, or `ip dhcp relay information trust-all` on the relay/DSW.

### 1.7 Dynamic ARP Inspection (ARP poisoning)
Needs 1.6 first.
```
ip arp inspection vlan <VLANS>
ip arp inspection validate src-mac dst-mac ip
!
interface <UPLINK>
 ip arp inspection trust
!
interface range <ACCESS_RANGE>
 ip arp inspection limit rate 15
!
errdisable recovery cause arp-inspection
!
! static-IP hosts (not in the snooping table)
! >> arp access-list STATIC-HOSTS
! >>  permit ip host <HOST_IP> mac host <HOST_MAC>
! >> ip arp inspection filter STATIC-HOSTS vlan <VLAN>
```

### 1.8 IP Source Guard (IP/MAC spoofing)
Needs 1.6, and port security (1.5) for the MAC check.
```
interface range <ACCESS_RANGE>
 ip verify source mac-check
!
! IP address only:
! >> ip verify source
! older platforms for IP+MAC:
! >> ip verify source port-security
! static host binding:
! >> ip source binding <MAC> vlan <VLAN> <IP> interface <INT>
```

### 1.9 One-shot: DHCP starvation + IP/MAC spoofing, shutdown, recover in 30 s
```
ip dhcp snooping
ip dhcp snooping vlan <VLANS>
no ip dhcp snooping information option
interface <UPLINK>
 ip dhcp snooping trust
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
errdisable recovery cause dhcp-rate-limit
errdisable recovery cause psecure-violation
errdisable recovery cause bpduguard
errdisable recovery interval 30
```

### 1.10 EtherChannel (optional)
```
interface range <INT1>, <INT2>
 channel-group <N> mode active
interface port-channel <N>
 switchport mode trunk
 switchport trunk allowed vlan <VLANS>
```

### 1.11 Management on the switch
Paste from **5. EXODIA COMMON**: 5.1 SSH/VTY, 5.2 AAA, 5.5 NTP client, 5.6 syslog, 5.8 SPAN.

### 1.12 VERIFY (switch)
```
show vlan brief
show interfaces trunk
show interfaces <INT> switchport
show spanning-tree summary
show spanning-tree inconsistentports
show port-security
show port-security interface <INT>
show ip dhcp snooping
show ip dhcp snooping binding
show ip dhcp snooping statistics
show ip arp inspection
show ip arp inspection interfaces
show ip verify source
show ip source binding
show errdisable recovery
show interfaces status err-disabled
```

---

# 2. EXODIA LAYER 3 SWITCH
Distribution switch. Paste the **1. SWITCH** blocks for its L2 side (VLANs, trunks, STP, snooping) first, then this section.

### 2.1 Routing, routed ports, SVIs
```
ip routing
!
interface <INT>
 no switchport
 ip address <IP> <MASK>
 no shutdown
!
vlan <VLAN>
!
interface vlan <VLAN>
 ip address <GW> <MASK>
 no shutdown
```
The VLAN must exist and have an active port or trunk, or the SVI stays down.

### 2.2 DHCP relay
```
! dhcp relay if needed
interface vlan <VLAN>
 ip helper-address <DHCP_SERVER_IP>
!
! if access switches run DHCP snooping (option 82):
ip dhcp relay information trust-all
```
The DHCP server needs a route back to each client subnet.

### 2.3 Static and default routes
```
ip route 0.0.0.0 0.0.0.0 <NEXT_HOP>
ip route <NET> <MASK> <NEXT_HOP>
```

### 2.4 OSPF (optional)
```
router ospf 1
 router-id <X.X.X.X>
 network <NET> <WILDCARD> area 0
 passive-interface vlan <VLAN>
 default-information originate
```

### 2.5 HSRP (redundant DSW pair)
```
! DSW1 (active)
interface vlan <VLAN>
 ip address <SVI_IP_1> <MASK>
 ip helper-address <DHCP_SERVER_IP>
 standby version 2
 standby <GROUP> ip <VIRTUAL_GW>
 standby <GROUP> priority 110
 standby <GROUP> preempt
!
! DSW2 (standby): own SVI IP, priority 100
! interface vlan <VLAN>
!  ip address <SVI_IP_2> <MASK>
!  ip helper-address <DHCP_SERVER_IP>
!  standby version 2
!  standby <GROUP> ip <VIRTUAL_GW>
!  standby <GROUP> priority 100
!  standby <GROUP> preempt
!
! make STP root match the HSRP active device
spanning-tree vlan <VLANS> root primary
```
HSRP hellos travel through the access switch, so allow the VLANs on both uplinks.

### 2.6 DHCP server on the L3 switch (optional)
```
ip dhcp excluded-address <GW>
ip dhcp pool <NAME>
 network <NET> <MASK>
 default-router <GW>
 dns-server <DNS_IP>
```

### 2.7 ACL between VLANs and anti-spoofing
```
ip access-list extended <ACL_NAME>
 permit ip <NET> <WILDCARD> any
 deny ip any any log
interface vlan <VLAN>
 ip access-group <ACL_NAME> in
!
! >> interface vlan <VLAN>
! >>  ip verify unicast source reachable-via rx
```

### 2.8 Management, monitoring
Paste from **5. EXODIA COMMON**: 5.1 to 5.8. NetFlow (5.7) works on SVIs and routed ports.

### 2.9 VERIFY (L3 switch)
```
show ip interface brief
show ip route
show vlan brief
show interfaces trunk
show standby brief
show ip ospf neighbor
show ip dhcp binding
show ip dhcp snooping binding
show access-lists
```

---

# 3. EXODIA ROUTER
R1 (DHCP server), R2 (edge router to ISP).

### 3.1 Initial setup
```
! initial setup
hostname <HOSTNAME>
no ip domain-lookup
enable secret <PASSWORD>
username <USER> privilege 15 secret <PASSWORD>
service password-encryption
line console 0
 logging synchronous
 exit
!
interface <INT>
 ip address <IP> <MASK>
 no shutdown
```

### 3.2 DHCP server
```
! dhcp
ip dhcp excluded-address <GW>
ip dhcp excluded-address <START> <END>
!
ip dhcp pool <NAME>
 network <NET> <MASK>
 default-router <GW>
 dns-server <DNS_IP>
 lease 1
!
! return routes to client subnets (do not forget)
ip route <NET> <MASK> <DSW_OR_FW_IP>
!
! >> ip dhcp relay information trust-all
```
Network address: derive it from the gateway and mask, e.g. gw `192.168.10.254/26` gives `192.168.10.192/26`.

EXAMPLE from the 7C paper Q1 (edit before use):
```
interface g0/0/0
 ip address 10.1.1.1 255.255.255.252
 no shutdown
ip route 192.168.10.192 255.255.255.192 10.1.1.2
```

### 3.3 Routing
```
! default route to ISP / next hop
ip route 0.0.0.0 0.0.0.0 <ISP_IP>
! public block routed to the firewall (no NAT design)
ip route <PUBLIC_NET> <PUBLIC_MASK> <FW_OUTSIDE_IP>
!
! >> router ospf 1
! >>  router-id <X.X.X.X>
! >>  network <NET> <WILDCARD> area 0
! >>  default-information originate
!
! >> router-on-a-stick
! >> interface <INT>.<VLAN>
! >>  encapsulation dot1Q <VLAN>
! >>  ip address <GW> <MASK>
```

### 3.4 NAT on the edge router (only if the question uses NAT)
```
access-list 1 permit <NET> <WILDCARD>
interface <INSIDE_INT>
 ip nat inside
interface <OUTSIDE_INT>
 ip nat outside
ip nat inside source list 1 interface <OUTSIDE_INT> overload
! >> ip nat inside source static <INSIDE_IP> <PUBLIC_IP>
```

### 3.5 Anti-spoofing: stop internal users spoofing out to the Internet
```
ip access-list extended ANTISPOOF-IN
 permit ip <INSIDE_NET> <WILDCARD> any
 permit ip <LINK_NET> <LINK_WILDCARD> any
 deny ip any any log
!
interface <INSIDE_FACING_INT>
 ip access-group ANTISPOOF-IN in
!
! alternative: uRPF (needs a return route out the same interface)
! >> interface <INSIDE_FACING_INT>
! >>  ip verify unicast source reachable-via rx
```
Do not forget the `<LINK_NET>` permit, otherwise the ASA's own packets get dropped.

### 3.6 Ingress: bogons, spoofed own space, ping sweep and scan defense
```
ip access-list extended OUTSIDE-IN
 permit ip <ISP_NET> <ISP_WILDCARD> any
 deny ip 10.0.0.0 0.255.255.255 any
 deny ip 172.16.0.0 0.15.255.255 any
 deny ip 192.168.0.0 0.0.255.255 any
 deny ip 127.0.0.0 0.255.255.255 any
 deny ip 0.0.0.0 0.255.255.255 any
 deny ip 224.0.0.0 15.255.255.255 any
 deny ip <INSIDE_NET> <WILDCARD> any
 permit tcp any <INSIDE_NET> <WILDCARD> established
 permit icmp any <INSIDE_NET> <WILDCARD> echo-reply
 permit icmp any <INSIDE_NET> <WILDCARD> unreachable
 permit icmp any <INSIDE_NET> <WILDCARD> time-exceeded
 deny icmp any any echo
 permit ip any any
!
interface <OUTSIDE_INT>
 ip access-group OUTSIDE-IN in
 no ip unreachables
 no ip directed-broadcast
```
The `permit ip <ISP_NET>` line is first because an ISP link in 172.16.0.0/12 (e.g. `172.17.x.x`, `172.27.47.x`) would otherwise be blocked. If a firewall protects the inside, drop the `established` line and the final `permit ip any any` if the question wants a strict list.

### 3.7 ACL templates
```
! standard
access-list 1 permit <NET> <WILDCARD>
! extended
ip access-list extended <NAME>
 10 permit tcp any host <DST_IP> eq 80
 20 permit tcp any host <DST_IP> eq 443
 30 deny ip any any log
interface <INT>
 ip access-group <NAME> in
!
! edit later
! >> ip access-list extended <NAME>
! >>  no 20
! >>  15 permit icmp any any echo-reply
! >> ip access-list resequence <NAME> 10 10
```
```
! time-based (needs NTP)
time-range <TR>
 periodic weekdays 08:00 to 18:00
ip access-list extended <NAME>
 permit tcp any host <DST_IP> eq 80 time-range <TR>
!
! object-group
object-group network <SERVERS>
 host <IP1>
 <NET> <MASK>
object-group service <WEB>
 tcp eq 80
 tcp eq 443
ip access-list extended <NAME2>
 permit object-group <WEB> any object-group <SERVERS>
```

### 3.8 SYN flood: TCP Intercept (IOS)
```
access-list 150 permit tcp any host <WEB_IP> eq 80
ip tcp intercept list 150
ip tcp intercept mode intercept
ip tcp intercept max-incomplete high 1000 low 800
ip tcp intercept one-minute high 1000 low 800
```
`mode watch` instead of `intercept` only monitors and resets half-open connections. Check `show tcp intercept statistics`.

### 3.9 Management, monitoring
Paste from **5. EXODIA COMMON**: 5.1 to 5.8. NTP server for downstream devices is in 5.5.

### 3.10 VERIFY (router)
```
show ip interface brief
show ip route
show access-lists
show ip interface <INT> | include access list
show ip dhcp binding
show ip dhcp pool
show ip nat translations
show ip verify statistics
show tcp intercept statistics
show ntp associations
```

---

# 4. EXODIA FIREWALL
Cisco ASA (Firepower 1010). Check port names with `show interface ip brief`. E1/1 is routed; E1/2-8 are switchports, so use `no switchport`.

### 4.1 Factory-default cleanup (do this first)
```
object network obj_any
 no nat (any,outside) dynamic interface
 exit
interface Vlan1
 no nameif inside
 exit
no dhcpd enable inside
```
Check with `show run nat` and `show run interface`. Skip any line that does not apply.

### 4.2 Base
```
hostname <HOSTNAME>
enable password <PASSWORD>
username <USER> password <PASSWORD> privilege 15
```

### 4.3 Interfaces and routes
```
interface Ethernet1/<N>
 no switchport
 nameif <outside|inside|dmz>
 security-level <0|100|50>
 ip address <IP> <MASK>
 no shutdown
!
interface Ethernet1/<N2>
 no switchport
 nameif <NAMEIF2>
 security-level <LEVEL2>
 ip address <IP2> <MASK2>
 no shutdown
!
route outside 0.0.0.0 0.0.0.0 <NEXT_HOP>
route <NAMEIF> <NET> <MASK> <NEXT_HOP>
```
Levels: outside 0, dmz 50, inside 100. Higher to lower is allowed by default. ASA masks are **subnet masks**, not wildcards.

Same-level interfaces (e.g. R1 behind the ASA, both at 50 or 100):
```
same-security-traffic permit inter-interface
```

### 4.4 No-NAT edge (public block routed through the ASA)
```
! public IP configured directly on PC-C, ASA port is in the same subnet
interface Ethernet1/<N>
 nameif dmz
 security-level 50
 ip address <PUBLIC_BASE+2> <PUBLIC_MASK>
!
! verify no NAT remains
! show run nat
```

### 4.5 Inbound ACL to the web server
```
access-list OUT_IN extended permit tcp any host <WEB_IP> eq 80
access-list OUT_IN extended deny icmp any any echo
access-list OUT_IN extended deny ip any any log
access-group OUT_IN in interface outside
!
! >> access-list OUT_IN extended permit icmp any any echo-reply
```
The ACL uses the real/dmz address of the server when no NAT is used, and the **real (private)** address on ASA 9.x even with static NAT.

### 4.6 NAT variants (only if the question uses NAT)
```
! PAT for the inside
object network INSIDE-NET
 subnet <NET> <MASK>
 nat (inside,outside) dynamic interface
!
! static NAT for the web server
object network WEB-SRV
 host <REAL_IP>
 nat (inside,outside) static <PUBLIC_IP>
```

### 4.7 ICMP: ping through and to the ASA
```
policy-map global_policy
 class inspection_default
  inspect icmp
!
! allow pings to the ASA's own interface
! >> icmp permit any <NAMEIF>
```
Do not add `inspect icmp` if external pings must be blocked.

### 4.8 Recon defense (ping sweep, port scan)
```
threat-detection basic-threat
threat-detection scanning-threat shun
threat-detection scanning-threat shun duration 3600
! >> threat-detection scanning-threat shun except ip-address <IP> <MASK>
```
Pair with 4.5 (only the web port open, echo denied).

### 4.9 SYN flood
```
access-list SYN-ACL extended permit tcp any host <WEB_IP> eq 80
class-map SYN-CLASS
 match access-list SYN-ACL
policy-map global_policy
 class SYN-CLASS
  set connection embryonic-conn-max <TOTAL>
  set connection per-client-embryonic-max <PER_CLIENT>
threat-detection statistics tcp-intercept
```

### 4.10 Slowloris
```
access-list WEB-ACL extended permit tcp any host <WEB_IP> eq 80
class-map WEB-CLASS
 match access-list WEB-ACL
policy-map global_policy
 class WEB-CLASS
  set connection conn-max <TOTAL> per-client-max <PER_CLIENT>
  set connection timeout idle 0:00:30
  set connection timeout half-closed 0:00:30
```
`global_policy` is already applied globally, so only the class is added. Use `set connection ?` if an option is rejected.

### 4.11 Anti-spoofing on the ASA
```
ip verify reverse-path interface <NAMEIF>
```

### 4.12 DHCP relay / server on the ASA (optional)
```
! relay: clients on one interface, server on another
dhcprelay server <DHCP_SERVER_IP> <SERVER_NAMEIF>
dhcprelay enable <CLIENT_NAMEIF>
!
! >> dhcpd address <START>-<END> <NAMEIF>
! >> dhcpd dns <DNS_IP>
! >> dhcpd enable <NAMEIF>
```

### 4.13 OSPF (optional)
```
router ospf 1
 router-id <X.X.X.X>
 network <NET> <MASK> area 0
 passive-interface <NAMEIF>
 default-information originate
```
OSPF crossing the ASA needs an ACL permit for IP protocol 89, or equal security levels with `same-security-traffic permit inter-interface`.

### 4.14 NTP, syslog, SSH, AAA on the ASA
```
ntp authentication-key 1 md5 <KEY>
ntp authenticate
ntp trusted-key 1
ntp server <NTP_IP> key 1 source <NAMEIF>
!
logging enable
logging timestamp
logging trap warnings
logging host <NAMEIF> <SYSLOG_IP>
!
crypto key generate rsa modulus 2048
ssh version 2
ssh <NET> <MASK> <NAMEIF>
aaa authentication ssh console LOCAL
!
! >> aaa-server TACSRV protocol tacacs+
! >> aaa-server TACSRV (<NAMEIF>) host <TACACS_IP>
! >>  key <KEY>
! >> aaa authentication ssh console TACSRV LOCAL
```

### 4.15 VERIFY (ASA)
```
show interface ip brief
show nameif
show route
show run nat
show access-list
show conn
show conn count
show xlate
show service-policy
show threat-detection scanning-threat attackers
show threat-detection shun
show threat-detection statistics top tcp-intercept
show ntp associations
```

---

# 5. EXODIA COMMON
Paste on any IOS device: switch, L3 switch, router.

### 5.1 SSH and VTY
```
ip domain-name <DOMAIN>
crypto key generate rsa modulus 2048
ip ssh version 2
ip ssh authentication-retries 3
ip ssh time-out 60
username <USER> privilege 15 secret <PASSWORD>
!
line vty 0 15
 login local
 transport input ssh
 exec-timeout 5 0
!
! VTY ACL: second session open first
! >> ip access-list standard VTY-ONLY
! >>  permit <JUMP_NET> <WILDCARD>
! >>  deny any log
! >> line vty 0 15
! >>  access-class VTY-ONLY in vrf-also
!
! >> ip http server
```

### 5.2 Login hardening and AAA (TACACS+ / RADIUS)
```
login block-for 120 attempts 3 within 60
login on-failure log
login on-success log
!
aaa new-model
!
tacacs server <TAC1>
 address ipv4 <TACACS_IP>
 key <KEY>
!
aaa authentication login default group tacacs+ local
aaa authentication login CON-LOCAL local
line con 0
 login authentication CON-LOCAL
!
! >> radius server <RAD1>
! >>  address ipv4 <RADIUS_IP> auth-port 1812 acct-port 1813
! >>  key <KEY>
! >> aaa authentication login default group tacacs+ group radius local
```
Always keep `local` at the end. Test with `test aaa group tacacs+ <USER> <PASSWORD> new-code`.

### 5.3 Authorization: privilege levels and views
```
privilege exec level 5 ping
privilege exec level 5 show ip interface brief
enable secret level 5 <PASSWORD>
username <USER5> privilege 5 secret <PASSWORD>
!
! >> aaa authorization exec default group tacacs+ local
! >> aaa authorization commands 15 default group tacacs+ local
```
```
! CLI views (needs aaa new-model, enable secret, then enable view)
enable view
parser view <SHOW_VIEW>
 secret <VIEW_PW>
 commands exec include all show
 commands exec include ping
parser view <SUPER_VIEW> superview
 secret <VIEW_PW>
 view <SHOW_VIEW>
username <VIEW_USER> view <SHOW_VIEW> secret <PASSWORD>
```

### 5.4 Accounting
```
aaa accounting exec default start-stop group tacacs+ group radius
aaa accounting commands 15 default stop-only group tacacs+
aaa accounting commands 1 default stop-only group tacacs+
```
Command accounting is TACACS+ only.

### 5.5 NTP
```
! client
ntp server <NTP_IP>
!
! master for the lab (downstream devices sync to this)
! >> clock set <hh:mm:ss> <day> <month> <year>
! >> ntp master 5
!
! authentication key ____ between two lab devices
ntp authentication-key 1 md5 <KEY>
ntp trusted-key 1
```
```
! authenticated CLIENT of a lab NTP server
ntp authentication-key 1 md5 <KEY>
ntp authenticate
ntp trusted-key 1
ntp server <NTP_SERVER_IP> key 1
!
! >> ip domain-lookup
! >> ip name-server <DNS_IP>
! >> ntp server vrf <OOB> <NTP_IP>

! public ntp server
ip domain-lookup
ip name-server 8.8.8.8
ntp server pool.ntp.org

ip domain lookup
ip name-server 8.8.8.8
ntp server 0.sg.pool.ntp.org
```
A public Internet NTP server will not know your key. If R2 syncs to the Internet, give that `ntp server` line **no key** and skip `ntp authenticate` on R2; use the key only toward the ASA or downstream devices. Check `show ntp associations` for a `*`.

### 5.6 Syslog
```
service timestamps log datetime msec
logging host <SYSLOG_IP>
logging trap warnings
logging buffered 16384 informational
logging source-interface <INT>
line console 0
 logging synchronous
!
! >> logging host <SYSLOG_IP> vrf <OOB>
! >> no logging console
```

### 5.7 Flexible NetFlow
```
flow record <REC_NAME>
 match ipv4 source address
 match ipv4 destination address
 match ipv4 protocol
 match transport source-port
 match transport destination-port
 match interface input
 collect counter bytes
 collect counter packets
!
flow exporter <EXP_NAME>
 destination <COLLECTOR_IP>
 transport udp 9999
 export-protocol netflow-v9
 source <INT>
!
flow monitor <MON_NAME>
 record <REC_NAME>
 exporter <EXP_NAME>
!
interface <INT>
 ip flow monitor <MON_NAME> input
```
Predefined record alternative: `record netflow ipv4 original-input` under the monitor.

### 5.8 SPAN and OOB VRF
```
! local SPAN
monitor session 1 source interface <SRC_INT> both
monitor session 1 destination interface <DST_INT>
!
! OOB management VRF
! >> vrf definition <OOB>
! >>  address-family ipv4
! >>  exit-address-family
! >> interface <OOB_INT>
! >>  vrf forwarding <OOB>
! >>  ip address <IP> <MASK>
! >>  no shutdown
! >> ip route vrf <OOB> 0.0.0.0 0.0.0.0 <NEXT_HOP>
```
`vrf forwarding` removes the old IP address, so re-enter it.

### 5.9 VERIFY (common)
```
show ip ssh
show ssh
show running-config | section aaa
show login
show privilege
show parser view all
show ntp associations
show ntp status
show clock
show logging
show flow record
show flow exporter
show flow monitor
show monitor session 1
show ip route vrf <OOB>
```
