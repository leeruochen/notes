---
tags: [cisco, scenario, asa, edge-router, nat]
device: R2, ASA
---
# S2 Edge: PC-C web server behind ASA, R2 to the ISP
Past-paper shape: PC-C reaches the Internet and an external attacker reaches the web server, **without NAT** (or with NAT variant), plus NTP, Slowloris defense, anti-spoofing.

## Step 0: addressing (paper rack formulas, confirm in Appendix A)
- R2 G0/0/0 = ISP-facing address, ISP = next address.
- Public block `<PUB_NET>/29`, web server public IP = block base + 5.
- Web server sits in a /30 (`base+4`), so PC-C = `base+5`, ASA inside = `base+6`, mask /30, PC-C gateway = ASA inside.
- R2-to-ASA link: R2 .102, ASA .101 on `192.168.2.100/30` (as in the paper).

## R2
```
interface <TO_ISP>
 ip address <R2_ISP_IP> <MASK>
 no shutdown
interface <TO_FW>
 ip address <R2_FW_IP> <MASK>
 no shutdown
!
ip route 0.0.0.0 0.0.0.0 <ISP_IP>
! route the public /30 to the ASA outside (no NAT)
ip route <PUB_30_NET> <PUB_30_MASK> <FW_OUTSIDE_IP>
```
Anti-spoofing on R2: [[2.4-antispoofing-smurf]] (permit only the public /30 inbound on `<TO_FW>`).

## ASA (no NAT)
```
interface <OUT_IF>
 no switchport
 nameif outside
 security-level 0
 ip address <FW_OUTSIDE_IP> 255.255.255.252
 no shutdown
interface <IN_IF>
 no switchport
 nameif inside
 security-level 100
 ip address <FW_INSIDE_IP> 255.255.255.252
 no shutdown
!
route outside 0.0.0.0 0.0.0.0 <R2_FW_IP>
!
object network obj_any
 no nat (any,outside) dynamic interface
!
access-list OUT_IN extended permit tcp any host <PC_C_IP> eq 80
access-list OUT_IN extended deny ip any any log
access-group OUT_IN in interface outside
```
PC-C gets the public IP directly, gateway is `<FW_INSIDE_IP>`.

## NAT variant (if the question allows NAT)
```
object network WEB-SRV
 host <PC_C_REAL_IP>
 nat (inside,outside) static <PC_C_PUBLIC_IP>
object network INSIDE-NET
 subnet <NET> <MASK>
 nat (inside,outside) dynamic interface
! the ACL still references the REAL IP on ASA 9.x
access-list OUT_IN extended permit tcp any host <PC_C_REAL_IP> eq 80
```

## NTP with key SUPERSECRET (R2 to Internet, ASA to R2)
R2:
```
ntp authentication-key 1 md5 SUPERSECRET
ntp trusted-key 1
ntp server <INTERNET_NTP_IP>
```
ASA:
```
ntp authentication-key 1 md5 SUPERSECRET
ntp authenticate
ntp trusted-key 1
ntp server <R2_FW_IP> key 1 source outside
```
Details and caveat: [[3.5-ntp-syslog]]

## Slowloris / SYN / recon on the ASA
Pick from [[2.6-slowloris-asa]], [[2.5-syn-flood-asa]], [[2.3-recon-defense]] using `<PC_C_IP>` as the web server.

## Verify
```
show route
show conn
show xlate
show access-list
show ntp associations
! R2
show ip route
show ntp associations
! external attacker
curl http://<PC_C_IP>
```
