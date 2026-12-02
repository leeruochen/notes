# LAYER 2

**attack: prevent MAC flooding (macof)**
**defense: port-security**
in an access switch or (d-switch with switchport mode access)
```console
in config t
int g1/0/1 or whatever port facing end users!
	switchport port-security
	switchport port-security max <number>
	switchport port-security violation <shutdown|restrict|protect>
	
errdisable recovery cause all
errdisable recovery interval <time in seconds>
```

defaults for port security are
max: 1
violation: shutdown, port shuts down
	restrict: drops only mac traffic, port stays up
	protect: same as restrict, no counter increments
dynamic learning
	choose between static or sticky, but usually stick to dynamic


**attack: prevent SWITCH spoofing**
**defense: dont use dynamic auto and set nonegotiate, shutdown unused ports**
```
in config t
int g1/0/1
	switchport mode access|trunk
	switchport nonegotiate
```

**attack: prevent end user from being able to take over as root bridge (STP)**
**defense: bpduguard on end user facing ports, rootguard on root bridge ports**
extremely unlikely to test, requires the adapter to allow laptop to connect two ethernet cables to the switches.
```
in config t of switch connected to end users
int g1/0/1
	spanning-tree bpduguard enable
```

**attack: prevent dhcp starvation**
**defense: ip dhcp snooping, port-security**
```
in config t of switch connected to end users
ip dhcp snooping
ip dhcp snooping vlan <10,20,30,etc.>
no ip dhcp snooping information option
int g1/0/1
	ip dhcp snooping limit rate 10
	spanning-tree portfast (faster link)
	switchport port-security
	switchport port-security max <number>
	switchport port-security violation <shutdown|restrict|protect>
int g1/0/2 (link towards the dhcp server)
	ip dhcp snooping trust
```
**lets say prof wingkeong decides to put a firewall between the dhcp server and end user instead of a typical dswitch where we would use ip helper-address**
```
show run dhcpd, verify if inbuilt dhcp is enabled
no dhcpd enable <nameif>, to remove the dhcp

in firewall
dhcprelay server <dhcp ip> outside
dhcprelay enable inside
	this places the helper-address on the inside interface
dhcprelay timeout 60
```

**attack: prevent arp poisoning**
**defense: arp inspection, usually combined with dhcp snooping**
```
in config t of switch connected to end users
ADD ON TO "PREVENT DHCP STARVATION", arp poisoning does not need port-security however, so if they ask for arp inspection only, in dhcp env, just add on.
ip arp inspection vlan <10,20,30,etc.>
int g1/0/1
	ip arp inspection limit rate 15
int g1/0/2 (link towards the dhcp server)
	ip arp inspection trust
```

in non-dhcp environment for arp poisoning: we need to create an access list that matches the mac address of the computer
windows ipconfig: physical address of Ethernet
kali ip a: look for link/ether
```
in config t
arp access-list myarp
	permit ip host 192.168.2.30 mac host aaaa.bbbb.cccc
	permit ip ...
ip arp inspection filter myarp vlan 1
ip arp inspection vlan 1
ip arp inspection trust still needed on uplinks towards switches
```

**attack: IP ADDRESS spoofing**
**defense: ip source guard**
in dhcp environment
```
in config t of switch facing end users
ip dhcp snooping
ip dhcp snooping vlan <10,20,30,etc.>
no ip dhcp snooping information option
int g1/0/1, facing end users
	ip verify source mac-check, verifies both ip and mac address
int g1/0/2, facing dhcp server
	ip dhcp snooping trust
```
in non dhcp environment
```
we need to bind the mac and ip address and vlan to the interface
ip source binding <mac> vlan <vlan number> <ip add> interface <g1/0/2>

ports still require ip verify source mac-check
```
**they ask for ip address spoofing, but the end user like a server is connected to a firewall instead, we cant do ipsg here, instead, we use ACL**
```
we assume the interface connected to the end user is either dmz or inside.

int e1/1, assume e1/1 is connected to a web server, so we name it dmz
	no switchport
	nameif dmz
	ip add 192.168.10.1 255.255.255.0
	security-level 50
	no shut

access-list <name like nospoof> extended permit ip <enduser ip> <mask> any
access-group <name like nospoof> in interface <inside|dmz|whatever you nameif>
```
**assume they want us to configure internet access without NAT, we apply the public address to the web server instead**
```
int e1/1
	no switchport
	nameif dmz
	ip add 129.126.143.57 255.255.255.248
		this is the public address block for rack 7C, webserver will receive the ip 129.126.143.58
		
access-list nospoof extended permit ip 129.126.143.56 255.255.255.248 any
access-group nospoof in interface dmz

this allows direct connection from internet to web server, vice versa, without nat.
they would also require people from internet to access the web server, so use ACL

int e1/2
	no switchport
	nameif outside
	ip add <ip address connected to edge router> <mask>
	security-level 0
	no shut

access-list <name like outsidein> extended permit tcp any host 129.126.143.58 eq 80
access-group outsidein in interface outside
```


# LAYER 3

**attack: ping sweep and port scanning**
**defense: acls**
```
config t of firewall, if they ask to do in router, then reference lab 2.3
access-list outsidein extended permit tcp any host <serverip> eq 80
access-group outsidein in interface outside

allows people outside to access the server through port 80, hence nmap only shows port 80 up

class-map inspection_default
	match default-inspection-traffic
policy-map global_policy
	class inspection_default
		inspect icmp
service-policy global_policy global

allows internal to ping outside and get the echo reply back
```

**attack: prevent TCP SYN flood/slowloris**
**defense: embryonic for tcp syn, conn-max for slowloris**
```
config t of firewall
access-list outsidein extended permit tcp any host <serverip> eq 80
access-group outsidein in interface outside

class-map cm_syn_protect
	match access-list outsidein, take note of name used, same as acl
policy-map pm_syn_protect
	class cm_syn_protect
		set connection embryonic-conn max 50 per-client-embryonic-max 5,for tcp syn
		set connection per-client-max 10 conn-max 100, for slowloris
service-policy pm_syn_protect interface outside
```

**attack: ntp authentication**
**defense: ntp key and shit**
``` 
config t of server device like edge router, do isp config first
int g0/0/0
	ip add 172.17.9.141 255.255.255.252
	no shut
ip route 0.0.0.0 0.0.0.0 172.17.9.142

ip name-server 8.8.8.8, needed to resolve external ntp source
ntp server 0.sg.pool.ntp.org
ntp authentication-key 1 md5 PASSWORD
ntp trusted-key 1
access-list 10 permit <ntp-ip>
	use show ntp associations, to get ip address of 0.sg.pool.ntp.org
	or use show run | include ntp server
access-list 20 permit host <client ip>
ntp access-group peer 10
ntp access-group serve-only 20
```

```
config t of client, like switches, firewall, dswitch

ntp authentication-key 1 md5 PASSWORD
ntp trusted-key 1
ntp authenticate
ntp server <router ip> key 1
```