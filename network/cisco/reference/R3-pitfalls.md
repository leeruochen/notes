---
tags: [cisco, reference, pitfalls]
---
# Pitfalls that cost marks

- **Option 82:** snooping on the access switch plus a relay or router DHCP server often means silent DHCP failure. Fix: `no ip dhcp snooping information option` on the switch, or `ip dhcp relay information trust-all` on the relay. See [[1.5-dhcp-snooping]].
- **Trust ports first:** turn on snooping/DAI only after the uplink and server ports are trusted, otherwise DHCP/ARP dies.
- **Return routes:** the DHCP server and any router behind the DSW needs routes back to the VLAN subnets.
- **Subnet from gateway:** see [[R1-placeholders-wildcards]].
- **ASA factory-default leftovers (Firepower 1010):** auto-NAT on `obj_any`, VLAN1 inside 192.168.1.1, `dhcpd` on inside, E1/2-8 are switchports (`no switchport` to route them). See [[2.2-asa-basics-mpf]].
- **ASA interface names differ per paper** (E1/1 vs G0/1). Check `show interface ip brief`.
- **Public block, no NAT:** both R2 and the ASA need static routes for the public subnet. See [[S2-edge-asa-r2-internet]].
- **Lockout:** never apply AAA, VTY ACLs or VRF changes without a second session or console open. Always create a local user first.
- **Private-range deny on the Internet side:** an ISP link in `172.16.0.0/12` gets blocked by a naive bogon ACL. See [[2.4-antispoofing-smurf]].
- **Err-disable recovery:** `errdisable recovery interval` minimum is 30 s; each cause needs its own `errdisable recovery cause ...` line.
- **IPSG on Cat 9200L/9300L:** `ip verify source mac-check` (course notes); older platforms use `ip verify source port-security`.
- **Save:** `write memory` before the demo if a power cycle is possible.
- **Paste buffers:** about 20 lines per paste, or add a line delay.
