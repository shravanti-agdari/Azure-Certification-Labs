# Azure Virtual Machine Scaling and Elasticity Lab

This project demonstrates Azure virtual machine scaling concepts using a temporary Windows Server virtual machine.

## Lab objectives

- Perform vertical scaling by resizing an existing Azure VM.
- Validate the updated VM configuration in the Azure portal.
- Review basic Azure Monitor platform metrics.
- Explain horizontal scaling and autoscaling, including the role of Azure Virtual Machine Scale Sets (VMSS).

## Lab status

| Area | Status |
|---|---|
| VM deployment and initial configuration | Completed |
| Vertical scaling | Completed |
| Basic performance review | Completed |
| Horizontal scaling | Theory reviewed; no additional instances deployed |
| Autoscaling | Theory reviewed; no VMSS deployed |
| Cleanup | Pending |

## Lab environment

- Resource group: `rg-day04-scaling-lab`
- Region: Canada East
- VM: `vm-day04-scaling-lab`
- Operating system: Windows Server 2022 Datacenter (Azure Edition)
- Final VM size: `Standard_B2ls_v2` (2 vCPUs, 4 GiB RAM)

No subscription identifiers, credentials, or other sensitive account details are included in this documentation.

## Documentation

- [Vertical scaling validation and scaling concepts](03-Vertical-Scaling/Vertical-Scaling-and-Scaling-Concepts.md)

## Cost and scope notes

The VM was resized in the existing temporary lab resource group. A VM Scale Set was not created. The Azure portal displayed a subscription spending-limit/payment-method restriction during the VMSS creation workflow, and no deployment was submitted.

The standalone VM can demonstrate vertical resizing and host-level CPU monitoring. It cannot automatically add or remove VM instances. Genuine instance-level autoscaling requires an autoscale-capable service such as Azure Virtual Machine Scale Sets.

Delete temporary lab resources after all required validation and evidence collection are complete. Verify the target resource group carefully before deletion so unrelated infrastructure is not affected.
