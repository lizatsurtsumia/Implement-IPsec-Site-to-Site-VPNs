# Implement-IPsec-Site-to-Site-VPNs

Project Overview

This lab demonstrates a Site-to-Site IPsec VPN between two Cisco routers (R1 and R3) over an intermediate ISP router (R2).

The main objective is to establish secure communication between private networks while allowing both sites to access the Internet using PAT (NAT Overload).

Technologies

OSPF (Process 123, Area 0)

Site-to-Site IPsec VPN

NAT / PAT (NAT Overload)

Extended ACLs

Key Configurations

OSPF routing between internal networks.

IPsec VPN using interesting traffic ACLs.

NAT exemption for VPN traffic.

PAT for Internet-bound traffic.

Separate ACLs for NAT traffic classification and IPsec encryption.

Traffic Handling

Traffic

Private LAN ↔ Remote LAN  IPsec encrypted
Private LAN → Internet  PAT translated
VPN traffic Excluded from NAT


Verification Commands

show crypto isakmp sa
show crypto ipsec sa
show ip nat translations
show ip nat statistics
show access-lists
show ip route
show ip ospf neighbor

Learning Objectives

Understand Site-to-Site IPsec VPN operation.

Differentiate NAT ACLs from IPsec interesting traffic ACLs.

Configure NAT exemption to prevent VPN traffic translation.

Understand how VPN encryption and PAT coexist on the same router.

Verify IPsec encryption and NAT translations using Cisco IOS commands.
