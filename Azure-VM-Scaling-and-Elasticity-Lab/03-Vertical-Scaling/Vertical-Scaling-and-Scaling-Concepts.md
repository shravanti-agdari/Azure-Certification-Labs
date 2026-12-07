# Vertical Scaling Validation and Scaling Concepts

**Project:** Azure Virtual Machine Scaling and Elasticity Lab  
**Date:** 2026-12-06  
**Platform:** Microsoft Azure  
**Region:** Canada East

## 1. Objective

Perform a vertical scale-up of an existing Windows Server virtual machine, verify the resulting compute capacity, restore the VM to its original size, review basic platform metrics, and document the distinction between vertical scaling, horizontal scaling, and autoscaling.

## 2. Environment

| Property | Value |
|---|---|
| Resource group | `RG-DAY04-SCALING-LAB` |
| Virtual machine | `vm-day04-scaling-lab` |
| Operating system | Windows Server 2022 Datacenter (Azure Edition) |
| Azure region | Canada East |
| Public IP | None |
| Initial VM size | `Standard_B2ts_v2` |
| Initial compute capacity | 2 vCPUs, 1 GiB RAM |
| Temporary scale-up size | `Standard_B2ls_v2` |
| Temporary scale-up capacity | 2 vCPUs, 4 GiB RAM |
| Final restored VM size | `Standard_B2ts_v2` |
| Final restored capacity | 2 vCPUs, 1 GiB RAM |
| Auto-shutdown | Enabled; 10:00 PM Mountain Standard Time as displayed in the portal |

## 3. Vertical scaling — hands-on implementation

Vertical scaling (scaling up or down) changes the compute capacity assigned to an existing virtual machine by selecting a different VM size.

### Work performed

1. Opened the existing VM in the Azure portal.
2. Reviewed available VM sizes in Canada East.
3. Selected `Standard_B2ls_v2`, providing 4 GiB of memory while retaining 2 vCPUs.
4. Submitted the resize operation.
5. Waited for the VM to return to the Running state.
6. Verified the temporary size and hardware specifications on the VM Overview page.
7. Reopened the VM size selector and selected the original `Standard_B2ts_v2` size.
8. Submitted the restore resize operation.
9. Verified that the VM returned to Running with 2 vCPUs and 1 GiB RAM.

### Validation result

**Result: Successful.**

The VM was temporarily scaled from 1 GiB to 4 GiB RAM without changing its vCPU count, then successfully restored to its original 1 GiB configuration.

Final Azure portal verification showed:

- Status: Running
- Size: `Standard_B2ts_v2`
- vCPUs: 2
- Memory: 1 GiB
- Region: Canada East
- Public IP: None
- Private IP displayed: `172.16.0.4`

### Learning outcome

Vertical scaling increases or decreases the resources assigned to one VM. It is useful when an application needs more CPU or memory but can continue running on a single server. Resizing a running VM can cause a restart.

## 4. Basic performance review

Azure Monitor was opened to review the available platform metrics. No additional monitoring agent, VM Insights, or Performance Diagnostics installation was performed.

Observed values in the portal during the review:

| Metric | Observation |
|---|---|
| VM availability | 1 (available) |
| CPU utilization | 0.32% displayed |
| Memory utilization | No metrics detected |
| Azure outages | No outages displayed |
| Health events in Azure Monitor overview | No events displayed |

The CPU value represents the observation shown at that time; it is not a stress-test result. Guest memory and per-process metrics were unavailable because detailed monitoring was not configured. No controlled CPU workload was generated as part of this validation.

## 5. Horizontal scaling — theory

Horizontal scaling (scaling out or scaling in) changes the **number of application instances** rather than increasing the resources of one instance.

- **Scale out:** Add more VM instances to share incoming workload.
- **Scale in:** Remove instances when demand decreases.
- A load balancer or application gateway can distribute requests across healthy instances.
- Application data and session handling must be designed so that multiple instances can serve requests reliably.

Example: instead of increasing one application VM from 2 vCPUs to 4 vCPUs, an architecture could run two or more equivalent application VMs behind a load balancer.

**This lab did not deploy additional VMs.** The horizontal-scaling section is conceptual only.

## 6. Azure Virtual Machine Scale Sets (VMSS) — theory

Azure Virtual Machine Scale Sets let you create and manage a group of load-balanced VM instances. A scale set helps maintain a consistent VM configuration across instances and can work with autoscale rules.

Key components include:

- **VM instances:** Individual machines that run the application.
- **Scale set:** Manages the group of VM instances.
- **Load balancer:** Distributes incoming traffic across backend instances when configured.
- **Health probes:** Help identify instances that are healthy to receive traffic.
- **Autoscale:** Adjusts instance count according to configured metrics, thresholds, and schedules.

A load balancer and autoscale serve different purposes: the load balancer distributes traffic, while autoscale changes the number of instances.

### VMSS deployment decision

A VMSS creation wizard was opened to review the setup. The Azure portal displayed a subscription spending-limit/payment-method restriction. No VMSS deployment was submitted and no additional instances were created. To avoid unexpected charges or changes to the subscription, the lab continued with conceptual coverage rather than attempting to bypass the restriction.

## 7. Autoscaling — theory

Autoscaling automatically adjusts the instance count according to configured rules and observed demand.

- **Scale out:** Add instances when demand rises.
- **Scale in:** Remove instances when demand falls.
- **Minimum instance count:** Lowest permitted number of instances.
- **Maximum instance count:** Highest permitted number of instances.
- **Default instance count:** Baseline instance count.
- **Metric threshold:** A monitored value that can trigger a scaling rule.
- **Cooldown/stabilization period:** A waiting period that helps avoid repeated rapid scaling actions.

Illustrative CPU-based policy (not deployed):

| Condition | Example action |
|---|---|
| Average CPU above 70% for 10 minutes | Add 1 instance |
| Average CPU below 30% for 15 minutes | Remove 1 instance |
| Minimum instances | 2 |
| Maximum instances | 5 |

Thresholds and durations must be selected for the workload; they are not universal defaults.

A standalone Azure VM does not automatically create or delete additional VM instances based on CPU utilization. VM-level resizing is vertical scaling. Genuine instance-level autoscaling requires an autoscale-capable service such as VMSS and appropriately configured rules.

## 8. Load balancing — theory

A load balancer distributes incoming network traffic across configured backend instances.

Important terms:

| Term | Meaning |
|---|---|
| Frontend IP | Entry point for incoming traffic |
| Backend pool | Group of VM instances receiving traffic |
| Health probe | Checks whether an instance is healthy |
| Load-balancing rule | Defines how traffic is distributed |

If an instance becomes unhealthy, a correctly configured load balancer can stop directing new traffic to it. A load balancer does not itself create or remove VM instances.

## 9. Real-world scaling scenarios

| Scenario | Suitable approach | Reason |
|---|---|---|
| VM needs more RAM | Vertical scale up | Increase capacity of one VM |
| Website traffic increases | Horizontal scale out | Add application instances |
| Traffic drops overnight | Horizontal scale in | Reduce unnecessary instances |
| Database VM needs more CPU | Vertical scale up | Increase compute capacity |
| Seasonal shopping traffic | VMSS with autoscale | Adjust instance count with demand |

Horizontal scaling works best when applications are designed to run across multiple instances. Sessions, uploaded files, and application state may need shared storage or external services so users can move between instances without losing their state.

## 10. Cost and operational considerations

- Larger VM sizes generally cost more while running.
- More VM instances generally increase compute costs.
- Load balancers, managed disks, networking, and monitoring can have separate charges.
- Autoscaling needs sensible minimum and maximum limits.
- Deallocating a VM stops its compute billing, but retained disks and other resources may still incur charges.
- Auto-shutdown is enabled on this VM for 10:00 PM Mountain Standard Time as displayed in the Azure portal; periodically verify the schedule.

## 11. Final results

- Vertical scale-up completed and verified.
- VM successfully restored to its original `Standard_B2ts_v2` size.
- VM verified Running with 2 vCPUs and 1 GiB RAM.
- Basic CPU and availability metrics reviewed.
- Horizontal scaling, VMSS, autoscaling, and load-balancing concepts reviewed.
- No VMSS or additional VM instances deployed.
- VM and resource group intentionally retained for future practical labs.

## 12. Evidence to attach

Capture and add redacted screenshots for:

1. VM Overview showing the final VM size, vCPU count, memory, and Running status.
2. VM size selection or resize confirmation, if retained.
3. Azure Monitor overview showing availability and outage status.
4. CPU metric panel showing the observed CPU value.
5. VM Overview/properties showing auto-shutdown enabled and its scheduled time.

Before publishing screenshots, redact subscription IDs, account identifiers, email addresses, public IP addresses, and any credentials or other sensitive information. The screenshots from this session have not been uploaded to the repository as binary evidence.

## 13. Resource retention and next use

The VM `vm-day04-scaling-lab` and resource group `RG-DAY04-SCALING-LAB` are intentionally retained as a reusable lab environment.

**Do not delete this resource group as part of this lab's cleanup.** Before future labs, verify the VM's state and current configuration. When the VM is not needed, stop (deallocate) it to avoid ongoing VM compute charges; the OS disk and other retained resources may still incur charges.

Do not modify or delete the user's separate existing infrastructure resource groups or VMs.
