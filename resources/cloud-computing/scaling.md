# Scaling, resilience and cloud cost

[Cloud computing and virtualization](README.md) · [Core resources](../README.md)

## Essential — distinguish the objectives

**Scalability** is the ability to handle increased work by adding resources. **Elasticity** includes adjusting capacity as demand rises and falls. A system may support manual expansion and still react too slowly to short peaks.

| Choice | Example | Constraint |
|---|---|---|
| Vertical scaling | Increase RAM or CPU on one server | A machine has a maximum size and resizing may interrupt service |
| Horizontal scaling | Add report service instances behind a load balancer | Shared state and downstream capacity can limit throughput |
| Queue-based processing | Place long-running report requests on a queue for workers | Completion is delayed and retries need duplicate handling |
| Caching | Reuse a valid public directory response | Staleness and access scope must be considered |

A load balancer distributes requests to eligible instances. Health checks should reflect the ability to deliver the required operation. If session state exists only in one process, routing to a different instance can interrupt a workflow. See [state and caching](../web-technologies/state.md).

## Worked capacity problem — one failed instance

A fictional service receives 360 requests per second at peak. Each instance sustains 100 requests per second in a test, but the design target is no more than 75% of that rate per instance.

- Planned load per instance = 100 × 0.75 = 75 requests/s.
- Healthy instances required = ceiling(360/75) = 5. Four would carry only 300 requests/s at the target.
- To retain five after one failure, deploy at least six. With five remaining the per-instance load under equal distribution is 360/5 = 72 requests/s.

If a single database handles only 300 of these requests per second and each request requires one database operation, six application instances cannot deliver the full peak rate. The database is a bottleneck. Measure the slowest required dependency before buying more application capacity.

## Important — failure domains and availability

A failure domain is a group of components that can become unavailable together, such as everything connected to one power path. Active-active instances serve requests concurrently. Active-passive operation keeps a standby ready to take over. Either arrangement must account for shared dependencies, data consistency and the time needed to redirect work.

For a probability exercise, assume independent component states and perfect failover. Two identical instances each have availability 0.99. If one instance can handle the required load, the pair fails only when both fail.

```text
P(both unavailable) = 0.01 × 0.01 = 0.0001
Pair availability  = 1 − 0.0001 = 0.9999 = 99.99%
```

Add an independent database with availability 0.999 that every request requires. End-to-end availability becomes 0.9999 × 0.999 = 0.9989001, or 99.89001%. A shared power outage can violate independence. A single surviving instance unable to carry the load also invalidates the first calculation.

A service level indicator (SLI) is a measurement such as the proportion of successful requests. A service level objective (SLO) sets a target over a defined window. A service level agreement (SLA) records commitments and applicable terms. A request-based measure may differ from the [time-based availability calculation](../data-centres/recovery.md).

## Worked cost problem — metered usage

Use fictional rates in BDT and a 30-day, 720-hour month. Two instances run continuously. Four **additional** instances run for three hours on each of ten busy days. Ignore taxes, discounts and minimum charges.

| Item | Calculation | Monthly cost in BDT |
|---|---|---:|
| Base compute | 2 × 720 hours × 12 | 17,280 |
| Extra compute | 4 × 3 hours × 10 days × 12 | 1,440 |
| Average stored data | 500 GB-month × 2 | 1,000 |
| Billable outbound traffic | 150 GB × 4 | 600 |
| **Total** | 17,280 + 1,440 + 1,000 + 600 | **20,320** |

Keeping all six running for the entire month would cost 6 × 720 × 12 + 1,600 = BDT 53,440. The difference is BDT 33,120 under the given rates and traffic. The comparison assumes the shorter schedule still meets service requirements. Real estimates also need support, software, backup and migration costs.

## Original written practice

**Question 1.** Six instances are split evenly across two zones. Repeat the 360 requests/s calculation for loss of an entire zone. How many instances should each zone contain if either must carry the full peak immediately?

**Model answer.** A zone loss leaves three instances, supporting 3 × 75 = 225 requests/s at the target. Each zone requires five instances for the full peak, for a total of ten across two zones. This assumes the remaining database and network can support the demand.

**Question 2.** A team doubles the number of application instances but completes the same number of reports each minute. Give two explanations and one measurement for each.

**Model answer.** The shared database may be saturated. Compare query completion rate and queue delay under both loads. Alternatively a worker may serialize all jobs through one exclusive operation. Measure the time spent waiting for that operation. Select the change that addresses the measured limit.
