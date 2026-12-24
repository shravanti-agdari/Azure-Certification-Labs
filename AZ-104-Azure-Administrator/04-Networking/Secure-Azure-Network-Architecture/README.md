# Project 3 – Secure Azure Network Architecture

## Overview
This project records AZ-104 networking learning and practical work across Azure Virtual Networks, subnetting, peering, NSGs, Application Security Groups (ASGs), user-defined routes, Network Watcher diagnostics, Private Link, Service Endpoints, and Azure DNS.

## Scope and practical work

### Day 21 – Virtual Network foundations
- Reviewed VNet address spaces, subnet CIDR ranges, subnet sizing, and address-range overlap rules.
- Reviewed VNet peering, regional and global peering, and the fact that peering is not transitive by default.
- Inspected existing peering and observed a connected, fully synchronized peering.

### Day 22 – NSGs, ASGs, routing, and diagnostics
- Reviewed NSG inbound/outbound rules, priorities, and default rules.
- Created the Application Security Group `asg-web-servers` in `rg-azure-certification-labs`, Canada East. It had no network interfaces associated at the time of inspection.
- Created route table `rt-azcert-web` in Canada East.
- Added custom route `route-lab-example` for destination `192.168.100.0/24` with next hop type `None` (matching traffic is discarded).
- Selected a subnet association for VNet `vnet-azcert-lab`, subnet `snet-management`.
- Reviewed Network Watcher tools: IP Flow Verify, Next Hop, Effective Security Rules, and NSG Diagnostics.
- VM-based diagnostic execution was limited because the selected VM was deallocated.

### Day 23 – Private Endpoints, Service Endpoints, and Azure DNS
Inspected storage account `stazcertlab2026`:
- Public network access was enabled from all networks.
- No Private Endpoint connections were displayed.
- Microsoft network routing was selected; Internet routing was not selected.
- No Public DNS Zones or Private DNS Zones were displayed in the selected subscription.
- Studied Private Link, private endpoint NIC/private IP allocation, Service Endpoint subnet identity, Private DNS Zone links, and DNS resolution.

## Architecture and security observations
This is a learning and inspection project, not a deployed production-secure architecture. The storage account remained publicly reachable at the network layer during inspection. No Private Endpoint or DNS Zone was created. The ASG had no NIC members at inspection time. The custom route with next hop type `None` is a discard route. These limitations are explicitly recorded rather than represented as production controls.

## Cost and change control
Existing resources were inspected and the recorded ASG and route table learning resources were created. No VM was started, resized, or modified. No Private Endpoint, DNS Zone, NAT Gateway, or firewall was deployed during the Day 23 inspection.

## Evidence
The consolidated evidence PDF contains actual Day 23 Azure Portal screenshots and the project observations.

**Evidence PDF:** [Project 3 – Secure Azure Network Architecture Evidence](../../../../Lab-Evidence/Project_3_Secure_Azure_Network_Architecture_Evidence.pdf)

## Skills demonstrated
- Azure VNet and subnet design concepts
- VNet peering
- NSG and ASG concepts
- User-defined routing
- Network Watcher troubleshooting tools
- Azure Private Link and Private Endpoint concepts
- Service Endpoints
- Azure Private and Public DNS concepts
- Safe, cost-conscious Azure administration
