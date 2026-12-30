# Cloud service and deployment models

[Cloud computing and virtualization](README.md) · [Core resources](../README.md)

## Essential — recognize a cloud service

The [NIST definition of cloud computing, SP 800-145](https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-145.pdf) identifies five characteristics, three service models and four deployment models. The following examples apply that classification to a fictional report service.

| Characteristic | What it means in practice |
|---|---|
| On-demand self-service | An authorized team provisions an instance through a portal or API without a separate operator action for every request |
| Broad network access | Standard network interfaces allow suitable clients to use the service |
| Resource pooling | Provider capacity serves multiple consumers with logical separation and dynamic assignment |
| Rapid elasticity | Instances can be added for month-end processing and released afterwards |
| Measured service | Usage such as instance-hours, storage or requests can be monitored and reported |

A fixed server rented remotely might be hosting without all five properties. A private cloud may be accessible only through an organization's network. Broad network access does not require anonymous public access.

## Essential — what does the customer manage?

| Model | Provider supplies | Customer typically manages | Example |
|---|---|---|---|
| Infrastructure as a Service (IaaS) | Compute, underlying network and storage infrastructure | Guest OS, installed software, data and permitted network settings | Install a database and application on rented VMs |
| Platform as a Service (PaaS) | Managed application platform, runtime and underlying infrastructure | Application code, inputs, permissions and service configuration | Deploy a report handler to a managed runtime |
| Software as a Service (SaaS) | A complete application operated by the provider | Users, business configuration and appropriate use of data | Use a hosted document collaboration application |

A managed database can move patching and some backup tasks to a provider. The customer still decides what information belongs in the database, what identities may read it and whether the recovery configuration meets the service goal. Confirm the actual division in the service agreement. See [Microsoft's shared responsibility example](https://learn.microsoft.com/en-us/azure/security/fundamentals/shared-responsibility).

**Serverless computing** lets a team deploy functions or services while the provider manages server provisioning. Servers still execute the code. Event-driven work can suit short report jobs. Consider startup time, execution limits and where persistent state lives. The term describes an operating approach and does not add a fourth service model to the cited NIST classification.

## Important — who shares the environment?

| Deployment | Distinction | Example |
|---|---|---|
| Public | Offered for use by the general public under provider terms | A provider offers storage to unrelated subscribers |
| Private | Exclusive use by one organization, possibly across several departments | One organization operates a self-service pool for its own teams |
| Community | Exclusive use by organizations sharing defined concerns | Several institutions jointly use a platform governed by common requirements |
| Hybrid | Distinct cloud environments remain separate but are connected to enable data or application portability | A private cloud moves an approved workload to a public cloud for peak demand |

Service and deployment are different axes. A provider can deliver IaaS in a public or private environment. Running unrelated services at two providers is often called multi-cloud. That fact alone does not demonstrate the integration expected of a hybrid design.

## Worked choice — move one workload

A team wants to retain control over an application that uses a specific OS driver. It also runs a standard document editor and a newly written report API compatible with a managed runtime.

1. **Driver-dependent application.** Consider IaaS if the required guest and device support are available. The team retains guest OS maintenance.
2. **Document editor.** Consider SaaS where the application and access rules meet requirements. The provider maintains the application.
3. **Report API.** Consider PaaS to reduce runtime maintenance. Check supported libraries, data location, backup and export options before moving data.

Compare candidate designs on control, operating effort, dependence on provider-specific interfaces, latency, total cost, recovery evidence and applicable organizational requirements. These choices illustrate technical fit. They do not imply permission to move any particular institution's data.

## Original written practice

**Question 1.** A department operates a self-service pool on its own premises. Developers request VMs, install Linux and patch their applications. Usage is metered and capacity is pooled and elastic. Classify the service and deployment if the pool serves only that organization.

**Model answer.** The customer operates the guest system, so the service is IaaS. Exclusive organizational use makes it private cloud under the stated characteristics. The building location alone does not determine the deployment model.

**Question 2.** An institution adopts SaaS and stops reviewing user permissions because the provider maintains the servers. Identify the reasoning error.

**Model answer.** The provider's infrastructure responsibility does not determine which employees need a role. The customer must maintain appropriate assignments, withdraw obsolete access and review data-sharing settings under its agreement.
