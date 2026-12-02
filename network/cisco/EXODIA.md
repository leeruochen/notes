# EXODIA SWITCH
```
vlan <VLAN>
 name <NAME>
interface <INT>
 switchport mode access
 switchport access vlan <VLAN>
interface <INT>
 switchport mode trunk
 switchport trunk allowed vlan <VLANS>
 switchport trunk native vlan <NATIVE>

! dhcp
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

# EXODIA LAYER 3 SWITCH
```
interface <INT>
 no switchport
 ip address <IP> <MASK>
 
! dhcp relay if needed
interface vlan <VLAN>
 ip helper-address <DHCP_SERVER_IP>
```

# EXODIA ROUTER
```
! initial setup
interface <INT>
 ip address <IP> <MASK>
 no shutdown

! dhcp
ip dhcp excluded-address <GW>
ip dhcp excluded-address <START> <END>
!
ip dhcp pool <NAME>
 network <NET> <MASK>
 default-router <GW>
 dns-server <DNS_IP>
 
interface g0/0/0
 ip address 10.1.1.1 255.255.255.252
ip route 192.168.10.192 255.255.255.192 10.1.1.2
```