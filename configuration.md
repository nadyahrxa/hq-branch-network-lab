# Configuration notes

[Back to project overview](README.md)

These excerpts document the settings used in the lab. Interface names can be abbreviated in Packet Tracer.

## Switching and inter-VLAN routing

The SWITCH-HQ Gi0/1 trunk connects to R-HQ Gi0/0 and carries VLANs 10 and 20. The two trunks between SWITCH-HQ and SWITCH-HQ-2 carry VLAN 10. SWITCH-HQ-2 uses Fa0/1 as an access port for PC-IT-2 and Fa0/23 and Fa0/24 for its inter-switch trunks. SWITCH-BR connects the branch PC, portal, and router interface in VLAN 30.

R-HQ subinterfaces and the Operations ACL:

```text
interface GigabitEthernet0/0.10
 encapsulation dot1Q 10
 ip address 192.168.10.1 255.255.255.0
!
interface GigabitEthernet0/0.20
 encapsulation dot1Q 20
 ip address 192.168.20.1 255.255.255.0
 ip access-group OPS-PORTAL in
!
ip access-list extended OPS-PORTAL
 deny ip 192.168.20.0 0.0.0.255 host 192.168.30.20
 permit ip any any
```

## OSPF and the default route

| Router | Router ID | OSPF interfaces and configured cost | LAN routes |
| --- | --- | --- | --- |
| R-HQ | `1.1.1.1` | Gi0/1 cost 10, Gi0/2 cost 50 | `192.168.10.0/24`, `192.168.20.0/24` |
| R-BR | `2.2.2.2` | Gi0/1 cost 10, Gi0/2 cost 50 | `192.168.30.0/24` |
| R-TRANSIT | `3.3.3.3` | Gi0/0 cost 50, Gi0/1 cost 50 | Originates the default route |

OSPF process 1 runs in area 0, with LAN interfaces passive. R-TRANSIT uses these settings to originate the default route:

```text
ip route 0.0.0.0 0.0.0.0 10.0.0.14
!
router ospf 1
 default-information originate
```

## DHCP and relay

| Pool on R-HQ | Network and mask | Default router | Excluded addresses |
| --- | --- | --- | --- |
| HQ-IT | `192.168.10.0 255.255.255.0` | `192.168.10.1` | `192.168.10.1` through `192.168.10.20` |
| HQ-OPS | `192.168.20.0 255.255.255.0` | `192.168.20.1` | `192.168.20.1` through `192.168.20.20` |
| BRANCH | `192.168.30.0 255.255.255.0` | `192.168.30.1` | `192.168.30.1` through `192.168.30.20` |

R-BR relays client requests on Gi0/0:

```text
interface GigabitEthernet0/0
 ip address 192.168.30.1 255.255.255.0
 ip helper-address 192.168.10.1
```

## ISP routing and PAT

R-TRANSIT peers with `10.0.0.14` in AS 65020 and advertises its Loopback0 `198.51.100.1/32`. R-ISP peers with `10.0.0.13` in AS 65010 and advertises its Loopback0 `203.0.113.1/32`. Client traffic to WEB-ISP uses the default route through R-TRANSIT.

R-TRANSIT uses the following roles and PAT rule:

```text
interface GigabitEthernet0/0
 ip nat inside
!
interface GigabitEthernet0/1
 ip nat inside
!
interface GigabitEthernet0/2
 ip nat outside
!
ip access-list standard NAT-INTERNAL
 permit 192.168.10.0 0.0.0.255
 permit 192.168.20.0 0.0.0.255
 permit 192.168.30.0 0.0.0.255
!
ip nat inside source list NAT-INTERNAL interface GigabitEthernet0/2 overload
```

## Verification commands

| Device | Command | What to check |
| --- | --- | --- |
| HQ and Branch switches | `show vlan brief` | Correct access VLANs |
| HQ switches | `show interfaces trunk`, `show spanning-tree vlan 10` | Trunk VLANs and the forwarding port |
| R-HQ, R-BR, R-TRANSIT | `show ip ospf neighbor`, `show ip ospf interface`, `show ip route` | Neighbor state, interface cost, and selected next hop |
| R-HQ | `show ip interface GigabitEthernet0/0.20`, `show access-lists` | Inbound portal ACL and deny matches |
| R-HQ | `show ip dhcp pool`, `show ip dhcp binding` | DHCP pools and client leases |
| R-TRANSIT and R-ISP | `show ip bgp summary`, `show ip bgp`, `show ip route bgp` | Peering status and learned loopback prefix |
| R-TRANSIT | `show ip nat translations` | TCP session from PC-BR to WEB-ISP and its translated address and port |
| PC-IT-1 | `tracert 203.0.113.10` | Compare the hop sequence before and after restoring the HQ–Transit link |
