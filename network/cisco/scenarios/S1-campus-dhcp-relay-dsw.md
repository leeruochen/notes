---
tags: [cisco, scenario, dhcp, dsw, campus]
device: DSW, SW1/SW2, R1
---
# S1 Campus: R1 DHCP server, DSW relay, VLAN 10/20
Past-paper shape: PC on any port of SW1 (VLAN 10) gets DHCP from R1 and pings PC-B (VLAN 20, static).

## Step 0: addressing
- Derive the VLAN 10 subnet from the gateway ([[R1-placeholders-wildcards]]). Paper 7E example: gw `192.168.10.254/26` means network `192.168.10.192/26`.
- VLAN 20 e.g. `192.168.20.1/24`.
- Point-to-point links: /29 or /30 as the table says.

## DSW (L3 switch)
```
ip routing
vlan 10
vlan 20
!
interface vlan 10
 ip address <GW10> <MASK10>
 ip helper-address <R1_IP>
interface vlan 20
 ip address <GW20> <MASK20>
!
interface <TO_R1>
 no switchport
 ip address <DSW_IP> <P2P_MASK>
!
interface range <TO_SW1_SW2>
 switchport mode trunk
 switchport nonegotiate
 switchport trunk allowed vlan 10,20
!
ip route 0.0.0.0 0.0.0.0 <R1_IP>
! if snooping is on the access switch (option 82):
ip dhcp relay information trust-all
```

## Access switches
```
vlan 10
vlan 20
interface <UPLINK>
 switchport mode trunk
 switchport nonegotiate
 switchport trunk allowed vlan 10,20
interface range <ACCESS_RANGE>
 switchport mode access
 switchport access vlan <VLAN>
```
Security: [[S3-access-switch-bundle]].

## R1 (DHCP server)
```
interface <TO_DSW>
 ip address <R1_IP> <P2P_MASK>
 no shutdown
!
ip dhcp excluded-address <GW10>
ip dhcp pool VLAN10
 network <NET10> <MASK10>
 default-router <GW10>
 dns-server 8.8.8.8
!
ip route <NET10> <MASK10> <DSW_IP>
ip route <NET20> <MASK20> <DSW_IP>
```
The return route is what people forget.

## Redundant DSW1/DSW2 variant
Each DSW has its own link to R1 (different /29s). Put each SVI on its own IP plus HSRP, and add helper on both:
```
! DSW1
interface vlan 10
 ip address <SVI10_DSW1> <MASK10>
 ip helper-address <R1_IP_ON_DSW1_LINK>
 standby 10 ip <GW10>
 standby 10 priority 110
 standby 10 preempt
! DSW2: own SVI IP, priority 100, helper to R1's address on the DSW2 link
```
Do the same for VLAN 20. HSRP hellos cross the access switch, so allow VLAN 10/20 on both uplinks. On R1 add routes to the VLAN subnets via **both** DSWs, and a default route on each DSW. Make SW1's STP root deterministic: [[1.4-stp-protection]].

## R1 behind the ASA (paper 7C)
R1 on FW E1/1, DSW1 on FW E1/3. The relayed DHCP traffic crosses the ASA.
```
interface Ethernet1/1
 no switchport
 nameif r1net
 security-level 50
 ip address <FW_R1_IP> <MASK>
 no shutdown
interface Ethernet1/3
 no switchport
 nameif dswnet
 security-level 50
 ip address <FW_DSW_IP> <MASK>
 no shutdown
same-security-traffic permit inter-interface
route r1net <R1_SUBNET_IF_NOT_CONNECTED> ...
route dswnet <NET10> <MASK10> <DSW_IP>
route dswnet <NET20> <MASK20> <DSW_IP>
object network obj_any
 no nat (any,outside) dynamic interface
```
Equal levels plus `same-security-traffic` means no ACL is needed. R1 needs routes to the VLANs via the ASA; DSW needs a route to R1 via the ASA.

## Verify
```
show ip dhcp binding          ! R1
show ip dhcp snooping binding ! access switch
ping <PC-B>                    ! from PC-A
show ip route
```
Prior notes: [[1.5-dhcp-snooping]] · [[2.2-asa-basics-mpf]]
