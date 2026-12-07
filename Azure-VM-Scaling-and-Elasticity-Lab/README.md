# Azure Virtual Machine Scaling and Elasticity Lab

This project demonstrates Azure virtual machine scaling concepts using a reusable Windows Server virtual machine.

## Lab objectives

- Perform vertical scaling by resizing an existing Azure VM.
- Validate the updated VM configuration in the Azure portal.
- Review basic Azure Monitor platform metrics.
- Explain horizontal scaling and autoscaling, including the role of Azure Virtual Machine Scale Sets (VMSS).

## Lab status

| Area | Status |
|---|---|
| VM deployment and initial configuration | Completed |
| Vertical scale-up | Completed |
| Restore to original VM size | Completed |
| Basic performance review | Completed |
| Horizontal scaling | Theory reviewed; no additional instances deployed |
| Autoscaling | Theory reviewed; no VMSS deployed |
| VM retention | Retained as a reusable lab environment |

## Lab environment

- Resource group: `RG-DAY04-SCALING-LAB`
- Region: Canada East
- VM: `vm-day04-scaling-lab`
- Operating system: Windows Server 2022 Datacenter (Azure Edition)
- Final VM size: `Standard_B2ts_v2` (2 vCPUs, 1 GiB RAM)
- Network: no public IP; private IP observed as `172.16.0.4`
- Auto-shutdown: enabled for 10:00 PM Mountain Standard Time (as displayed in the Azure portal)

No subscription identifiers, credentials, or other sensitive account details are included in this documentation.

## Documentation

- [Vertical scaling validation and scaling concepts](03-Vertical-Scaling/Vertical-Scaling-and-Scaling-Concepts.md)

## Cost and scope notes

The VM was temporarily resized from `Standard_B2ts_v2` (2 vCPUs, 1 GiB RAM) to `Standard_B2ls_v2` (2 vCPUs, 4 GiB RAM), then successfully restored to its original size. The VM and resource group are intentionally being retained for future labs; **do not delete this resource group as part of this lab's cleanup**.

A VM Scale Set was not created. The Azure portal displayed a subscription spending-limit/payment-method restriction during the VMSS creation workflow, and no deployment was submitted.

The standalone VM can demonstrate vertical resizing and host-level CPU monitoring. It cannot automatically add or remove VM instances. Genuine instance-level autoscaling requires an autoscale-capable service such as Azure Virtual Machine Scale Sets.

When the VM is not needed, stop (deallocate) it to avoid ongoing VM compute charges. Managed disks and other retained resources may still incur charges. Auto-shutdown is enabled, but its operation should be periodically verified.
