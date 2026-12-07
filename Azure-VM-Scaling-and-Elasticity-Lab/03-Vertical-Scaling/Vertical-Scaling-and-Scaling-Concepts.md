# Vertical Scaling Validation and Scaling Concepts

**Project:** Azure Virtual Machine Scaling and Elasticity Lab  
**Date:** 2026-12-06  
**Platform:** Microsoft Azure  
**Region:** Canada East

## 1. Objective

Perform a vertical scale-up of an existing Windows Server virtual machine, verify the resulting compute capacity, review basic platform metrics, and document the distinction between vertical scaling, horizontal scaling, and autoscaling.

## 2. Environment

| Property | Value |
|---|---|
| Resource group | `rg-day04-scaling-lab` |
| Virtual machine | `vm-day04-scaling-lab` |
| Operating system | Windows Server 2022 Datacenter (Azure Edition) |
| Azure region | Canada East |
| Public IP | None |
| Initial VM size | `Standard_B2ts_v2` |
| Initial compute capacity | 2 vCPUs, 1 GiB RAM |
| Final VM size | `Standard_B2ls_v2` |
| Final compute capacity | 2 vCPUs, 4 GiB RAM |

## 3. Vertical scaling — hands-on implementation

Vertical scaling (scaling up or down) changes the compute capacity of an existing virtual machine by selecting a different VM size.

### Work performed

1. Opened the existing VM in the Azure portal.
2. Reviewed the available VM sizes.
3. Selected a size providing 4 GiB of memory while retaining 2 vCPUs.
4. Submitted the resize operation.
5. Waited for the VM to return to the Running state.
6. Verified the resulting size and hardware specifications on the VM Overview page.

### Validation result

**Result: Successful.**

The VM Overview showed:

- Status: Running
- Size: `Standard_B2ls_v2`
- vCPUs: 2
- Memory: 4 GiB

The VM was therefore resized from 1 GiB to 4 GiB RAM without changing its vCPU count.

### Learning outcome

Vertical scaling increases or decreases the resources assigned to one VM. It is useful when an application needs more CPU or memory but can continue running on a single server. Depending on the VM size and platform conditions, resizing may require the VM to restart or be deallocated.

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

## 6. Autoscaling — theory

Autoscaling automatically adjusts the instance count according to configured rules and observed demand.

A typical CPU-based policy may include:

- Minimum instance count: 1
- Default instance count: 1
- Maximum instance count: 2
- Scale-out rule: add an instance when average CPU remains above a defined threshold for a specified duration.
- Scale-in rule: remove an instance when average CPU remains below a lower threshold for a specified duration.
- Cooldown or stabilization periods to reduce rapid repeated scaling.

Thresholds and durations must be selected for the workload; they should not be treated as universal defaults.

### Azure implementation requirement

A standalone Azure VM does not automatically create or delete additional VM instances based on CPU utilization. VM-level resizing is vertical scaling.

For genuine instance-level autoscaling, use an autoscale-capable service such as **Azure Virtual Machine Scale Sets (VMSS)** and configure its instance capacity and autoscale rules. A load-balancing design may also be required for application traffic.

### VMSS deployment decision

A VMSS creation wizard was opened to review the setup. The Azure portal displayed a subscription spending-limit/payment-method restriction. No VMSS deployment was submitted and no additional instances were created. To avoid unexpected charges or changes to the subscription, the lab continued with conceptual coverage rather than attempting to bypass the restriction.

## 7. Final results

- Vertical scale-up completed and verified.
- VM returned to the Running state.
- Basic CPU and availability metrics reviewed.
- Horizontal scaling and autoscaling concepts documented.
- No VMSS or additional VM instances deployed.
- Cleanup of the temporary lab resource group remains pending.

## 8. Evidence to attach

Capture and add redacted screenshots for:

1. VM Overview showing the final VM size, vCPU count, memory, and Running status.
2. VM size selection or resize confirmation, if retained.
3. Azure Monitor overview showing availability and outage status.
4. CPU metric panel showing the observed CPU value.

Before publishing screenshots, redact subscription IDs, account identifiers, email addresses, public IP addresses, and any credentials or other sensitive information. The screenshots from this session have not been uploaded to the repository as binary evidence.

## 9. Cleanup checklist

- [ ] Confirm all required screenshots and documentation are saved.
- [ ] Verify that `rg-day04-scaling-lab` contains only resources created for this temporary lab.
- [ ] Confirm that no unrelated infrastructure is in the resource group.
- [ ] Delete the temporary resource group only after verification.
- [ ] Confirm the resource group and its temporary resources are removed.

**Important:** Do not delete or modify the user's separate existing infrastructure resource groups or VMs.
