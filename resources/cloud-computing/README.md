# Cloud computing and virtualization

[Core resources](../README.md)

Virtualization separates a workload from details of its physical hardware. Cloud computing describes how resources are provisioned, shared, measured and delivered. A virtual machine on a single desktop demonstrates virtualization. It does not by itself establish a cloud service.

## Study sequence

- [ ] [Service and deployment models](models.md) — classify IaaS, PaaS and SaaS and explain who controls each layer.
- [ ] [Virtual machines, hypervisors and containers](virtualization.md) — compare isolation boundaries and calculate host capacity.
- [ ] [Scaling, resilience and cost](scaling.md) — size a service, identify shared dependencies and estimate metered cost.

## Quick revision

| Prompt | Answer from |
|---|---|
| Which service model? | The highest layer the customer must operate |
| Which deployment model? | Who can use the infrastructure and how distinct environments are connected |
| VM or container? | Whether a separate guest kernel is needed and how the workload is packaged |
| How many instances? | Peak rate, safe rate per instance, failure assumptions and rounding |
| Does failover meet business needs? | [Recovery time and recovery point](../data-centres/recovery.md), checked separately |

Use [client-server architecture](../web-technologies/architecture.md) to explain load balancers and service paths. Use the [data security lessons](../data-security/README.md) to explain the handling of stored records and keys.
