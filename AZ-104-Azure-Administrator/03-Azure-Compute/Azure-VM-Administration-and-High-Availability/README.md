# Project 2 – Azure VM Administration and High Availability

## Overview
This project documents practical AZ-104 learning across Days 18–20 using an existing Azure Windows Server virtual machine and read-only inspection of the subscription's compute and load-balancing inventories.

**Scope:** VM administration, managed disks, VM extensions, operating-system configuration, VM diagnostics, resizing options, Availability Sets, Availability Zones, VM Scale Sets and Azure Load Balancer.

## Learning objectives
- Understand VM architecture and the roles of OS, data and temporary disks.
- Inspect managed disk performance and redundancy properties.
- Understand VM extensions and the Azure VM Agent.
- Review Windows Server image, update and security configuration.
- Use Boot Diagnostics and serial logs for troubleshooting.
- Distinguish vertical scaling, horizontal scaling, Availability Sets and Availability Zones.
- Understand VM Scale Sets, autoscaling, Load Balancer backend pools and health probes.

## Practical environment and observations

### Day 18 – VM administration
Inspected the existing VM `vm-windows-server-lab01`:
- OS disk: Standard SSD LRS, 127 GiB; portal showed 500 maximum IOPS and 100 MB/s maximum throughput.
- No data disks were attached at the time of inspection.
- One extension was listed: `enablevmAccess` (type `VMAccessAgent`), version `2.*`. Extension details were unavailable while the VM was stopped/deallocated; this was not treated as proof of extension failure.
- Operating system image: Windows Server 2022 Datacenter Azure Edition (Hotpatch SKU); VM Agent showed Provisioned; Windows automatic updates were enabled.
- Configuration inspection showed JIT VM access was not enabled, no proximity placement group or dedicated host group was found, and Trusted Launch was selected in the displayed security type field.
- Boot Diagnostics showed a Windows lock-screen screenshot and a serial log with AMD64 architecture, OS version 10.0 and build 20348.

### Day 19 – Resizing and availability
- VM was observed as Stopped (deallocated), in Canada East, with size `Standard_B2ts_v2`.
- Available size options were reviewed; no resize was selected or applied.
- No Availability Zone assignment was shown.
- Azure explicitly stated that the VM was not part of an Availability Set.
- Fault Domain and Update Domain values were not assigned/displayed for this standalone VM.
- The VM was not attached to a VM Scale Set; no migration or attachment workflow was initiated.

### Day 20 – VM Scale Sets and Load Balancer inventory
- The Virtual Machine Scale Sets inventory displayed no scale sets in the selected subscription view.
- The Load Balancers inventory displayed no load balancers in the selected subscription view.
- No VM Scale Set or Load Balancer was created.

## Architecture and design takeaways
A production high-availability design for a stateless web workload could use multiple VM instances distributed across Availability Zones, a suitable Azure Load Balancer with health probes, and VM Scale Set autoscaling with carefully selected minimum, default and maximum instance counts. The application and data layers must also be designed for zone failure and state consistency; VM placement alone does not guarantee application failover.

## Safety and cost controls
- All practical activities documented here were read-only.
- No VM was resized, started, restarted, stopped, deallocated, migrated or redeployed as part of these exercises.
- No disks or extensions were attached, detached, modified or deleted.
- No VM Scale Set, Load Balancer, public IP or other billable resource was created.
- No paid security feature was enabled.
- Screenshots and observations represent the inspected environment at the time of the lab; they are not a claim that a production high-availability architecture was deployed.

## Evidence
Consolidated screenshots and observations:
- [Project 2 evidence PDF](../../../Lab-Evidence/Project_2_Azure_VM_Administration_and_High_Availability_Evidence.pdf)

## Related learning
- Day 18 – VM administration, disks, extensions and diagnostics.
- Day 19 – VM resizing, Availability Sets and Availability Zones.
- Day 20 – VM Scale Sets, autoscaling and Azure Load Balancer.

