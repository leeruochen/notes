---
tags: [cisco, basics, dhcp]
---
# B4 DHCP basics

## Router as DHCP server
```
ip dhcp excluded-address <GW>
ip dhcp excluded-address <START> <END>
!
ip dhcp pool <NAME>
 network <NET> <MASK>
 default-router <GW>
 dns-server <DNS_IP>
 lease 1
```
Exclude addresses **before** creating the pool. `lease 1` = 1 day.

## Relay (client VLAN is on a different device from the server)
```
interface vlan <VLAN>
 ip helper-address <DHCP_SERVER_IP>
```
Relay on the interface facing the clients, not the one facing the server. The server needs a route back to the client subnet.

## Interface as DHCP client
```
interface <INT>
 ip address dhcp
```

## Static reservation
```
ip dhcp pool <HOST_NAME>
 host <IP> <MASK>
 client-identifier 01<MAC_WITH_DOTS_REMOVED>
```

## Verify
```
show ip dhcp binding
show ip dhcp pool
show ip dhcp server statistics
show ip dhcp conflict
clear ip dhcp binding *
```
Securing it: [[1.5-dhcp-snooping]] (including the option 82 trap)
Full build: [[S1-campus-dhcp-relay-dsw]]

Prior: [[B3-routing-basics]] · Next: [[B5-hsrp-basics]]
