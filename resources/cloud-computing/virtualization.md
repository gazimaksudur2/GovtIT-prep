# Virtual machines, hypervisors and containers

[Cloud computing and virtualization](README.md) · [Core resources](../README.md)

## Essential — draw the execution stack

A hypervisor presents virtual processors, memory and devices to guest operating systems and mediates access to physical resources. A virtual machine (VM) has its own guest operating system. Several VMs can share one physical host.

```text
Type 1                    Type 2                     Typical containers
Applications              Applications               App A       App B
Guest operating systems   Guest operating systems    Libraries   Libraries
Hypervisor                Hosted hypervisor          Container runtime
                          Host operating system      Shared host kernel
Hardware                  Hardware                   Hardware
```

A Type 1 or bare-metal hypervisor runs directly on the hardware in the textbook model. A Type 2 or hosted hypervisor operates through a host OS. The distinction concerns where the virtualization layer runs. A Type 1 platform can still have a management operating environment.

**Full virtualization** presents a machine interface that supports an unmodified guest OS. **Paravirtualization** uses guest awareness or specialized interfaces to cooperate with the virtualization layer. A VM can use hardware-assisted CPU virtualization and paravirtualized I/O drivers together. [NIST SP 800-125](https://csrc.nist.gov/pubs/sp/800/125/final) describes full virtualization and its management considerations.

## Essential — compare VMs and containers

| Criterion | Virtual machine | Typical OS-level container |
|---|---|---|
| OS boundary | Own guest kernel | Shares a host kernel with other containers on that host |
| Packaging | Virtual machine image with guest system | Application image with required user-space dependencies |
| Startup | Typically boots a guest OS | Typically starts application processes |
| Resource use | Includes a guest OS per VM | Can avoid much of the repeated guest overhead |
| Design consideration | Supports different guest OS families when compatible with the hypervisor | Requires a compatible kernel and a suitable process isolation policy |

An image is a packaged template. A container is an instance of that image with runtime state. Several containers can run in one VM. The VM provides its guest kernel to those containers. A container orchestrator can schedule instances, replace failed ones and manage desired replica counts. Persistent data needs its own storage and recovery design. See [NIST SP 800-190](https://csrc.nist.gov/pubs/sp/800/190/final).

## Important — identify the shared resource

A virtual switch connects virtual network interfaces. A virtual disk represents storage presented to a guest. Thin provisioning lets logical allocations exceed present physical consumption. If all guests grow at once, the underlying pool can fill. Monitor both allocated and actually consumed capacity.

Live migration transfers a running VM between suitable hosts with limited interruption. It can support planned maintenance. A snapshot captures a point-in-time state, often using the same storage as the original. Neither operation alone provides independent disaster recovery.

## Worked numerical — size a host and cluster

Each host has 128 GiB of RAM and 24 physical CPU cores. Reserve 16 GiB and four cores for the host. Each identical VM requires 12 GiB and four vCPUs. Assume one dedicated physical core per vCPU, no memory overcommit, other overhead included in the reserve and no storage or network bottleneck.

1. Memory limit = floor((128 − 16)/12) = floor(112/12) = 9 VMs.
2. CPU limit = floor((24 − 4)/4) = 5 VMs.
3. Both limits must hold. The host can run **five VMs**.
4. Three hosts can normally run 15. After one host fails, two remain, supporting at most 10 under these assumptions. To keep 12 VMs running after one failure, provide ceiling(12/5) + 1 = four hosts.

Capacity is necessary for restart. A working failover arrangement must also have accessible storage, compatible hosts, network access and a tested restart process. A vCPU is a schedulable virtual processor. The one-to-one mapping is an exercise assumption, not a universal rule.

## Original written practice

**Question 1.** A host has 96 GiB of RAM, reserves 12 GiB and allocates 10 GiB to each VM. CPU capacity supports 12 VMs. How many fit? How much memory remains after placement?

**Model answer.** Available RAM is 84 GiB. Eight VMs use 80 GiB, leaving 4 GiB of allocatable RAM. The physical host has 16 GiB outside the guests, including 12 GiB reserved for the host. Memory binds before CPU.

**Question 2.** Three copies of a report service run as containers in one VM. Can the design survive loss of that VM without interruption?

**Model answer.** All three copies depend on the same guest and host path. Losing the VM removes every running copy. Spread replicas across independent failure domains, retain adequate capacity and test routing to the surviving instances.
