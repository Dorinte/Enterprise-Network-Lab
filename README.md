# Enterprise-Network-Lab
Three router enterprise network in Cisco Packet Tracer with VLAN segmentation, inter-VLAN routing, DHCP, OSPF dynamic routing, and modeling for an HQ, branch office, and DMZ/screened subnet

## Phase 1: VLANs and inter-VLAN routing

**Goals:** Segment the main network into staff, servers, guest, and management VLANs and utilize router-on-a-stick for communication between them.

**Achieved:**
- Created VLANs 10-staff, 20-servers, 30-guests, and 99-management on SW1.
- Configured interface f0/1 as an 802.1Q trunk to router 1 (R1) with native VLAN 99; only allowing VLANs 10, 20, 30, and 99.
- Assigned access ports to each VLAN for each endpoint in servers, staff, and guest.
- Configured four subinterfaces on R1's g0/0/0, one for each VLAN acting as each VLANs default gateway.

![Phase 1 Topology](Diagrams/TopologyProof.png)

*Main Topology: SW1 trunks to R1, which routes in-between all VLANs (R2 and R3 are for the branch office and screened subnet respectively).*

**Switch configuration:**

![SW1 VLANS](CiscoProjectScreenshots/Phase1-vlans-routing/VLANProofImage.png)

*"show vlan brief" on SW1 showing VLANs and access ports.*

![SW1 Trunk](CiscoProjectScreenshots/Phase1-vlans-routing/TrunkProof.png)

*"show interface trunk" on SW1 displaying trunking on Fa0/1 with native VLAN 99 and VLANs 10, 20, 30, and 99 allowed.*

**Router configuration:**

![R1 subinterfaces](CiscoProjectScreenshots/Phase1-vlans-routing/SubinterfacingProof.png)

*"show ip interface brief" on R1 showing all subinterfaces up/up with default gateways.*

**Testing:**

![PC1 to PC2 ping](CiscoProjectScreenshots/Phase2-dhcp/PreACLPC1toPC2.png)
![PC1 to PC3 ping](CiscoProjectScreenshots/Phase2-dhcp/PreACLPC1toPC3.png)

*Staff PC can ping server and guest PCs successfully across VLANs.*

**Troubleshooting log:**

- **Hosts could not reach respective gateways:** all PCs on VLAN 1. Found via "show vlan brief", fixed via "switchport access vlan"

## Phase 2: DHCP

**Goals:** Disable static addressing on staff and guest VLANs; replace with DHCP addressing via R1.

**Achieved:**
- Configured DHCP pools on R1 for both VLANs handing out respective gateways and DNS server.
- Excluded .1 - .9 address ranges to avoid IP conflicts with gateway and spare static addresses.
- Staff and guest VLAN endpoints properly receive DHCP assignments.

**Router configuration:**

![R1 DHCP pools](CiscoProjectScreenshots/Phase2-dhcp/01-r1-dhcp-pools.png)

*"show ip dhcp pool" on R1 showing VLAN 10 and 30 pools with gateway, network, and leased counts.*

**Testing:**

![DHCP bindings](CiscoProjectScreenshots/Phase2-dhcp/DHCPLeaseBindingProof.png)

*"show ip dhcp binding" on R1 displaying leases for staff and guest PCs with correct VLANs.*

![DHCP bindings](CiscoProjectScreenshots/Phase2-dhcp/PC1DHCPProof.png)
![DHCP bindings](CiscoProjectScreenshots/Phase2-dhcp/PC3DHCPProof.png)

*"ipconfig /all" on staff and guest PCs proving DHCP assignments.*

![PC1 to PC3 ping](CiscoProjectScreenshots/Phase2-dhcp/PreACLPC1toPC3.png)

*Staff PC pinging guest PC through DHCP assigned address.*

## Phase 3: Linking Routers

**Goals:** Connect routers 1, 2 and 3 giving OSPF a redundant path when set up and providing addresses to each router-router connection.

**Achieved:**
- Assigned addresses to each /30 link between routers: R1-R2 - 10.0.12.0/30. R1-R3 - 10.0.13.0/30, and R2-R3 - 10.0.23.0/30.
- Module interfaces were layer 2, so I configured some connections as an SVI.
  - R1: g0/1/0 in VLAN 13 which is associated with R1-R3 link.
  - R2: g0/1/0 in VLAN 50 which is for the branch LAN gateway.
  - R3: g0/1/0 in VLAN 40 for the screened subnet gateway.
- All three routers can successfully communicate between one another via their assigned link addresses.

**SVI summary table:**

| Router | Interface | VLAN |  SVI address  |
|--------|-----------|------|---------------|
|   R1   |   g0/1/0  |  13  |  10.0.13.1/30 |
|   R2   |   g0/1/0  |  50  |192.168.50.1/24|
|   R3   |   g0/1/0  |  40  | 172.16.0.1/24 |

![Phase 3 topology](Diagrams/TopologyProof2.png)

*Interfaces properly assigned and added branch switch + PC on left and DMZ switch and PC on right.*

**Link addressing table:**

| Link | Subnet | R1 | R2 | R3 |
|---|---|---|---|---|
| R1-R2 | 10.0.12.0/30 | g0/0/1, 10.0.12.1 | g0/0/0, 10.0.12.2 | |
| R1-R3 | 10.0.13.0/30 | Vlan13 (via g0/1/0), 10.0.13.1 | | g0/0/0, 10.0.13.2 |
| R2-R3 | 10.0.23.0/30 | | g0/0/1, 10.0.23.1 | g0/0/1, 10.0.23.2 |

**Router configuration:**

![R1 SVI config](CiscoProjectScreenshots/Phase3-router-links/ActualRunningConfigVlan13Pt1.png)
![VLAN switch brief](CiscoProjectScreenshots/Phase3-router-links/RunningConfigVlan13PT2.png)

*g0/1/0 as access port in VLAN 13, interface Vlan13 has routed IP for the R1-R3 link (Same for the other SVIs just with different VLANs)*

![R1 interface status](CiscoProjectScreenshots/Phase3-router-links/IPinterfaceBriefR1.png)
![R2 interface status](CiscoProjectScreenshots/Phase3-router-links/IPInterfaceBriefR2.png)
![R3 interface status](CiscoProjectScreenshots/Phase3-router-links/IPInterfaceBriefR3.png)

*"show ip interface brief" on R1, R2, and R3; all up/up*

**Testing:**

![Triangle ping 1](CiscoProjectScreenshots/Phase3-router-links/PingR1toR2Proof.png)
![Triangle ping 2](CiscoProjectScreenshots/Phase3-router-links/PingR1toR3Proof.png)
![Triangle ping 3](CiscoProjectScreenshots/Phase3-router-links/PingR2toR3Proof.png)

*Successful pings across R1-R2, R1-R3, and R2-R3. All links work.*

**Troubleshooting log:**

- **Could not assign IP address to router's module ports** the added modules have switch interfaces so I needed to create routed SVIs on each router with their own VLAN.

- **R1-R3 ping failed while R1-R2 worked** R3's g0/0/0 was cable to R2 instead of R1. Switched cables around to fix.

## Phase 4: OSPF Dynamic Routing

**Goals:** Configure dynamic routing between all sites via OSPF and prove redundancy in the case a router link fails.

**Achieved:**

- Configured OSPF on R1, R2, and R3 with router IDs 1.1.1.1, 2.2.2.2, and 3.3.3.3 respectively.
- Advertised all connected networks.
- Set all LAN-side interfaces to passive so OSPF hello packets only go to router-router connections.
- Verified reachability across every network.
- Shut down R1-R3 link to confirm traffic reroute and redundancy.

**Before OSPF:**

![R1 route table before OSPF](CiscoProjectScreenshots/Phase4-ospf/IPRoutePreOSPF.png)
![R1 route table before OSPF](CiscoProjectScreenshots/Phase4-ospf/PC1toBranchPCPingFailBeforeOSPF.png)

*"show ip route" on R1 only showing local routes and PC1 ping to branch PC unable to connect.*

**Router configuration:**

![OSPF neighbors](CiscoProjectScreenshots/Phase4-ospf/NeighborRedundancyProof.png)

*"show ip ospf neighbor" showing two neighbors in full state.*

![R1 OSPF routes](CiscoProjectScreenshots/Phase5-ACL/ACLConfiguration.png)

*"show ip route ospf" on R1 showing the branch (192.168.50.0/24) and DMZ (172.16.0.0/24) learned via OSPF.*

**Testing:**

![Pings after OSPF](CiscoProjectScreenshots/Phase4-ospf/PC1toBranchPCPingSuccesssAfterOSPF.png)
![Pings after OSPF2](CiscoProjectScreenshots/Phase4-ospf/PC1toDMZPCPingSuccessAfterOSPF.png)
![Tracert to DMZ](CiscoProjectScreenshots/Phase4-ospf/PC1TracertToDMZAfterOSPF.png)

*PC1 successfully pinging both DMZ PC and branch PC as well as tracert to DMZ PC showing route through R3.*

**Redundancy Test:**

![R1-R3 link shutdown](CiscoProjectScreenshots/Phase4-ospf/ShutdownRedundancyProof.png)
![Tracert after shutdown](CiscoProjectScreenshots/Phase4-ospf/TracertRedundancyProof.png)

*After shutting down R1's g0/1/0, the neighbor table drops R3 and flows traffic through R2 instead indicated by longer tracert path. Restoring the router link brought back full functionality.*

**Troubleshooting log:*

-**Native VLAN mismatch on branch and DMZ switches:** Both DMZ and branch switches were throwing a mismatched native VLAN port error while configuring. Assigned branch and DMZ switch ports to VLAN 50 and 40 respectively, removing the errors.

## Phase 5: Isolating Guest network with ACLs

**Goals:** Isolate the Guest VLAN from internal resources while allowing access to the DMZ web server and DHCP leases.

**Achieved:**

- Created extended ACL named "GUEST-IN" and applied it to R1's Guest subinterface g0/0/0.30.
- Permitted DHCP and HTTP traffic only to the DMZ web server.
- Denied Guest access to Staff, Management, Server, and Branch as well as anything else that may be inside the DMZ.
- Verified via tests and resulting ACL hit counts.

![Phase 5 topology](Diagrams/TopologyProof3.png)

*Added distinctions to DMZ zone and context to Guest network.*

**Router configuration:**

![GUEST-IN ACL](CiscoProjectScreenshots/Phase5-ACL/ACLConfiguration.png)

*Extended ACL "GUEST-IN" applied on g0/0/0.30.*

**Testing:**

![Guest blocked1](CiscoProjectScreenshots/Phase5-ACL/GuestPingToBranchFail.png)
![Guest blocked2](CiscoProjectScreenshots/Phase5-ACL/GuestPingToServersFail.png)
![Guest blocked3](CiscoProjectScreenshots/Phase5-ACL/GuestPingToStaffFail.png)

*Guest PC fails to ping Branch, Servers, or Staff PCs.*

![Guest to DMZ1](CiscoProjectScreenshots/Phase5-ACL/GuestPingToWebServerSuccess.png)
![Guest to DMZ2](CiscoProjectScreenshots/Phase5-ACL/GuestAccessingWebServerSuccess.png)

*Guest PC successfully able to ping and access the Web Server via web browser.*

![Guest DHCP lease](CiscoProjectScreenshots/Phase5-ACL/DHCPRenewalTest.png)

*After renewing DHCP lease, Guest PC is still receiving IP assignments from DHCP server post ACL.*

![ACL hit counts](CiscoProjectScreenshots/Phase5-ACL/R1ShowAccess-ListPostTest.png)

*"show access-list" showing match counts on the permit/deny rules post testing.*

**Note:** Extended ACLs like this are stateless so pinging from a Staff PC to a Guest one will also fail due to the ACL. This limitation can be remediated if a stateful firewall was in place such as pfSense.

## Phase 6: Network Hardening

**Goals:** Secure management and access layer with encrypted passwords, restricted access, and port security.

**Achieved:** 

- Set "enable secret" and "service password-encryption" on all routers and switches.
- Replaced insecure telnet with SSHv2 with 2048-bit RSA keys on all routers and switches.
- Restricted VTY access to only the Management VLAN (192.168.99.0/24) with an ACL named "MGMT_ONLY".
- Enabled port security (sticky, shutdown, max 1) on interfaces facing Staff, Servers, Management, Branch, and DMZ. (Guest VLAN is supported by the previously defined GUEST_IN extended ACL)
- Shutdown unused ports and placed them within a storage VLAN (999).
- Disabled DNS lookups via "no ip domain-lookup"

![Final topology](Diagrams/TopologyProofFinal.png)

*Final topology after wrapping up hardening.*

### Encrypted management

![SSH R1](CiscoProjectScreenshots/Phase6-hardening/R1showipssh.png)

*SSHv2 enabled on R1 providing an encrypted CLI management platform.*

<details>
  <summary>SSH enabled on all devices (R2, R3, SW1, BranchSW, and DMZSW)</summary>

  ![SSH R21](CiscoProjectScreenshots/Phase6-hardening/R2showipssh.png)
  ![SSH R31](CiscoProjectScreenshots/Phase6-hardening/R3showipssh.png)
  ![SSH SW1](CiscoProjectScreenshots/Phase6-hardening/Sw1showipssh.png)
  ![SSH BranchSW](CiscoProjectScreenshots/Phase6-hardening/Branchshowipssh.png)
  ![SSH DZMSW](CiscoProjectScreenshots/Phase6-hardening/DMZshowipssh.png)
  
</details>

## Management restrictions

| Allowed (MgmtPC) | Blocked (StaffPC) |
|---|---|
| ![MgmtPC SSH success](CiscoProjectScreenshots/Phase6-hardening/Managementpctossh.png) | ![StaffPC1 SSH failure](CiscoProjectScreenshots/Phase6-hardening/staffpcfailstossh.png) |
| *SSH from VLAN 99 succeeds* | *SSH from VLAN 10 fails* |

![MGMT_ONLY hit counts](CiscoProjectScreenshots/Phase6-hardening/R1accesslistsandhitcounts.png)

*MGMT_ONLY hit counts: permits from Management PCs but denies from Staff PC.*

<details>
  <summary>VTY configs for all devices</summary>

  ![R1 VTY](CiscoProjectScreenshots/Phase6-hardening/R1vtyconfig.png)
  ![SW1 VTY](CiscoProjectScreenshots/Phase6-hardening/Sw1vtyconfig.png)
  ![BranchSW VTY](CiscoProjectScreenshots/Phase6-hardening/Branchvtyconfig.png)
  ![DMZhSW VTY](CiscoProjectScreenshots/Phase6-hardening/Sw1showportsecurity.png)
  
</details>

### Port security

![Port security summary](CiscoProjectScreenshots/Phase6-hardening/DMZvtyconfig.png)

*SW1 (Staff, Servers, and Management ports) secured with max 1 and violation mode shutdown*

| Before | After |
|---|---|
| ![Sticky MAC learned](CiscoProjectScreenshots/Phase6-hardening/Sw1showportsecurityinterface.png) | ![Err-disabled](CiscoProjectScreenshots/Phase6-hardening/portsecurityinterfacestatus.png) |
| *Staff port with learned sticky MAC* | *Port err-disabled after a different MAC connected* |


<details>
<summary>Other switches and the Guest port</summary>

![BranchSW port security](CiscoProjectScreenshots/Phase6-hardening/Branchshowportsecurity.png)
![DMZSW port security](CiscoProjectScreenshots/Phase6-hardening/DMZshowportsecurity.png)
![Guest port](CiscoProjectScreenshots/Phase6-hardening/guest-port-security.png)

</details>

## Unused ports

| Before | After |
|---|---|
| ![Ports before](CiscoProjectScreenshots/Phase6-hardening/Sw1showvlanbrief.png) | ![Ports after](CiscoProjectScreenshots/Phase6-hardening/Sw1showvlanbriefafter.png) |
| *Unused ports active in VLAN 1* | *Unused ports shut down in VLAN 999* |

*Moved all unused ports to a storage VLAN and disabled them via shutdown.*

### Troubleshooting log

-Lots of clerical errors e.g. hostname not being set (needed for RSA key generation), switchports being set to dynamic not access causing issues when setting to no negotiate.

-Originally wanted to add port security to the guest network the same way as other interfaces however, guest networks have a high turnover rate and unexpected MAC addresses are common as people come and go from the network. Chose to keep the original GUEST_IN ACL.

-Sticky MAC addresses consistently linking to incorrect devices. Cleared via "clear port-security sticky interface {interface}" and relearned by pinging a host with the correct device.
