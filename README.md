# HQ and Branch Network Lab

Cisco Packet Tracer lab connecting a head office (HQ) and a branch. IT and Operations use separate VLANs, and both sites can reach a web server on a simulated ISP network. The lab tests how traffic reroutes when a switch trunk or router link fails.

### Key results

- All four PCs could open the simulated ISP web server, WEB-ISP.
- When the direct HQ–Transit link went down, traffic from HQ reached WEB-ISP through the branch in five hops. The direct path returned to four hops after recovery.
- During the backup-path test, the Operations PC could still reach WEB-ISP. The access control list (ACL) blocked its traffic to the internal branch portal.

## Contents

- [Topology](#topology)
- [Devices and addressing](#devices-and-addressing)
- [Implementation](#implementation)
- [Repository files](#repository-files)
- [Verification](#verification)
- [End-to-end testing](#end-to-end-testing)
- [Troubleshooting and lessons](#troubleshooting-and-lessons)
- [Open the lab](#open-the-lab)

## Topology

![Final Packet Tracer topology showing HQ, Branch, Transit, ISP, and both web servers](images/topology.png)

The HQ LAN uses VLAN 10 for IT and VLAN 20 for Operations. The branch LAN uses VLAN 30 for the branch PC and its internal portal. R-HQ, R-BR, and R-TRANSIT form the OSPF triangle. R-TRANSIT connects to R-ISP, and WEB-ISP sits on a separate subnet behind R-ISP.

## Devices and addressing

| Device | Role |
| --- | --- |
| R-HQ | Default gateway for VLANs 10 and 20, DHCP server, and inbound Operations ACL |
| R-BR | Default gateway for VLAN 30 and DHCP relay |
| R-TRANSIT | Advertises the default route in OSPF, translates outbound traffic using PAT, and peers with R-ISP using eBGP |
| R-ISP | Simulated ISP router and gateway for WEB-ISP |
| SWITCH-HQ and SWITCH-HQ-2 | HQ access switching and redundant VLAN 10 trunks |
| SWITCH-BR | Access switching for the branch LAN |

| Segment | Network | Gateway | Final test addresses |
| --- | --- | --- | --- |
| HQ IT, VLAN 10 | `192.168.10.0/24` | `192.168.10.1` | PC-IT-1 `192.168.10.21`, PC-IT-2 `192.168.10.22` |
| HQ Operations, VLAN 20 | `192.168.20.0/24` | `192.168.20.1` | PC-OPS `192.168.20.21` |
| Branch, VLAN 30 | `192.168.30.0/24` | `192.168.30.1` | PC-BR `192.168.30.21`, SERVER-BR-PORTAL `192.168.30.20` |
| ISP web LAN | `203.0.113.8/29` | `203.0.113.9` | WEB-ISP `203.0.113.10` |

| Router link | Subnet | Endpoints |
| --- | --- | --- |
| HQ to Branch | `10.0.0.0/30` | R-HQ Gi0/1 `.1`, R-BR Gi0/1 `.2` |
| HQ to Transit | `10.0.0.4/30` | R-HQ Gi0/2 `.5`, R-TRANSIT Gi0/0 `.6` |
| Transit to Branch | `10.0.0.8/30` | R-TRANSIT Gi0/1 `.9`, R-BR Gi0/2 `.10` |
| Transit to ISP | `10.0.0.12/30` | R-TRANSIT Gi0/2 `.13`, R-ISP Gi0/0 `.14` |

## Implementation

| Feature | Configuration in this lab |
| --- | --- |
| VLANs and inter-VLAN routing | The HQ switch-to-router trunk carries VLANs 10 and 20. R-HQ routes between them using 802.1Q subinterfaces Gi0/0.10 and Gi0/0.20. |
| STP | Two trunks carry VLAN 10 between the HQ switches. When the forwarding trunk was disabled, STP moved the backup trunk into forwarding state. |
| OSPF area 0 | Process 1 runs over the internal router triangle. The direct HQ–Branch link has cost 10. Each leg through R-TRANSIT has cost 50. |
| DHCP and relay | R-HQ hosts the three DHCP pools. R-BR Gi0/0 relays requests to `192.168.10.1`. |
| Branch portal ACL | `OPS-PORTAL` is inbound on R-HQ Gi0/0.20. It drops IP traffic from `192.168.20.0/24` to `192.168.30.20` and permits other IP traffic. |
| Default routing and PAT | R-TRANSIT originates the OSPF default and forwards outbound traffic to R-ISP at `10.0.0.14`. Inside client traffic shares `10.0.0.13` using PAT. |
| eBGP | R-TRANSIT (AS 65010) advertises `198.51.100.1/32`. R-ISP (AS 65020) advertises `203.0.113.1/32`. |

[Selected configuration and verification commands](configuration.md)

## Repository files

| Path | Contents |
| --- | --- |
| `README.md` | Topology, addressing plan, and lab results |
| [HQ-Branch-OSPF-Failover-Final.pkt](HQ-Branch-OSPF-Failover-Final.pkt) | Final Cisco Packet Tracer lab file |
| `configuration.md` | Configuration excerpts and device verification commands |
| `images/` | Cropped Packet Tracer evidence linked below |

## Verification

The three early switching and routing captures were taken before the final DHCP tests. They show PC-OPS at `192.168.20.11` (inter-VLAN ping), PC-BR at `192.168.30.11` (HQ–Branch traceroute), and PC-IT-1 at `192.168.10.11` (STP ping). The addressing table lists the later leases ending in `.21` and `.22`, as shown in the [DHCP bindings](images/dhcp-bindings.png).

| Test | Observed result | Evidence |
| --- | --- | --- |
| Inter-VLAN connectivity | The IT PC reached the Operations PC after routing was configured. | [Before and after](images/inter-vlan.png) |
| HQ–Branch OSPF failover | The route to the branch moved through R-TRANSIT when the direct link was down and returned to R-BR after recovery. | [Route changes](images/ospf-branch-failover.png) |
| STP failover | The backup trunk entered forwarding state. PC-IT-2 reached PC-IT-1 after the change. | [Port-state change](images/stp-failover.png) |
| DHCP and relay | R-HQ showed four leases, including `192.168.30.21` for PC-BR. | [DHCP bindings](images/dhcp-bindings.png) |
| OSPF default routes | R-HQ installed `O*E2` via `10.0.0.6`. R-BR installed it via `10.0.0.9`. | [HQ](images/default-route-hq.png), [Branch](images/default-route-branch.png) |
| eBGP route exchange | Each router learned the other router's loopback and received all five ping replies. | [R-TRANSIT](images/bgp-transit.png), [R-ISP](images/bgp-isp.png) |
| Branch PAT and web access | PC-BR opened WEB-ISP. R-TRANSIT translated `192.168.30.21:1026` to `10.0.0.13:1029` for `203.0.113.10:80`. | [Browser](images/branch-web.png), [PAT table](images/branch-pat.png) |
| Portal access policy | PC-IT-1 reached the internal portal. PC-OPS timed out on the portal and opened WEB-ISP during the backup-path test. The ACL logged deny matches. | [ACL and counters](images/portal-acl.png) |
| HQ–Transit link failover and recovery | PC-IT-1 reached WEB-ISP in five hops over the backup path and four hops after the direct link returned. | [Traceroute comparison](images/isp-failover.png) |

## End-to-end testing

### 1. PC-BR receives a DHCP lease

R-HQ lists the four client leases, including `192.168.30.21` for PC-BR.

![R-HQ DHCP bindings for all four PCs](images/dhcp-bindings.png)

### 2. HQ and Branch install an OSPF default route

R-HQ reaches R-TRANSIT via `10.0.0.6`. R-BR uses `10.0.0.9`.

**R-HQ**

![R-HQ OSPF default route via 10.0.0.6](images/default-route-hq.png)

**R-BR**

![R-BR OSPF default route via 10.0.0.9](images/default-route-branch.png)

### 3. PC-BR opens WEB-ISP through PAT

The browser loaded `203.0.113.10`. On R-TRANSIT, the TCP entry shows `192.168.30.21:1026` mapped to `10.0.0.13:1029` for destination port 80.

![PC-BR browser showing the WEB-ISP address and loaded page](images/branch-web.png)

![R-TRANSIT TCP translations with Branch client and WEB-ISP destination](images/branch-pat.png)

### 4. HQ–Transit link failover

With the direct HQ–Transit link down, the upper trace reaches WEB-ISP in five hops via R-BR. The lower trace returns to four hops after that link is restored.

![Both traceroutes to WEB-ISP, with five hops during failover and four after recovery](images/isp-failover.png)

## Troubleshooting and lessons

- **OSPF neighbor check.** During the first HQ–Branch failover test, R-TRANSIT could ping R-BR on the directly connected subnet while the OSPF neighbor entry was still missing. After correcting the OSPF configuration on that link, the next hop and end-to-end reachability were verified again.
- **ACL placement.** Applying the ACL inbound on Gi0/0.20 kept the access policy in effect when the WAN path changed. The tests confirmed that Operations traffic to the branch portal was blocked and traffic to WEB-ISP was allowed.
- **Client and router verification.** The DHCP binding confirmed the branch PC’s address. The PAT table showed how R-TRANSIT translated that PC’s TCP connection to WEB-ISP.

### Lab limitations

R-TRANSIT uses the private IP address `10.0.0.13` for PAT on the link to the simulated ISP. The translation demonstrates reachability within the lab. Public IPv4 egress was outside the scope.

The lab has a single Transit–ISP uplink. The failover test covers the internal HQ–Transit link and verifies reachability after OSPF settles. Convergence time, throughput, and packet loss during the transition were outside the scope.

## Open the lab

> **Startup configuration verification pending.** Open the `.pkt` in Cisco Packet Tracer and compare `show startup-config` with `show running-config` on each router and switch. From privileged EXEC mode, save the intended configuration with `copy running-config startup-config` or `write memory`. Save the `.pkt`, reopen it, then repeat the routing and web access checks below.

Download [HQ-Branch-OSPF-Failover-Final.pkt](HQ-Branch-OSPF-Failover-Final.pkt) from this repository and open it in Cisco Packet Tracer. Start with `show ip route` on R-HQ and R-BR, then open `http://203.0.113.10` from PC-BR and check `show ip nat translations` on R-TRANSIT. The [verification command list](configuration.md#verification-commands) maps the other checks to their devices.
