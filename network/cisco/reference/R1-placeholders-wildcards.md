---
tags: [cisco, reference]
---
# Placeholders, subnetting, wildcards

## Standard placeholders
| Placeholder | Meaning |
|---|---|
| `<ACCESS_RANGE>` | e.g. `g1/0/2-24` |
| `<UPLINK>` / `<TRUNK>` | trunk or uplink interface(s) |
| `<VLAN>` / `<VLANS>` | e.g. `10` / `10,20` |
| `<NET>` `<MASK>` `<WILDCARD>` | network, subnet mask, wildcard mask |
| `<GW>` | default gateway / SVI address |
| `<R1_IP>` | DHCP server address (helper address) |
| `<TACACS_IP>` `<RADIUS_IP>` `<NTP_IP>` `<SYSLOG_IP>` | servers |
| `<KEY>` | shared secret (NTP key in the paper is `SUPERSECRET`) |
| `<WEB_IP>` | web server address as the ASA sees it |

## Derive the subnet from the gateway (past-paper trap)
Given host mask and gateway, the network is **not** always `.0`.
Example: gateway `192.168.10.254`, mask `/26` (block size 64): blocks are .0, .64, .128, **.192**, so the network is `192.168.10.192/26`, usable .193-.254, broadcast .255.

Block size = 256 minus the interesting octet of the mask. Network = largest multiple of block size that is ≤ the gateway octet.

## Mask / wildcard table
| Prefix | Mask | Wildcard | Block |
|---|---|---|---|
| /24 | 255.255.255.0 | 0.0.0.255 | 256 |
| /25 | 255.255.255.128 | 0.0.0.127 | 128 |
| /26 | 255.255.255.192 | 0.0.0.63 | 64 |
| /27 | 255.255.255.224 | 0.0.0.31 | 32 |
| /28 | 255.255.255.240 | 0.0.0.15 | 16 |
| /29 | 255.255.255.248 | 0.0.0.7 | 8 |
| /30 | 255.255.255.252 | 0.0.0.3 | 4 |

/30 has 2 usable hosts, /29 has 6.
