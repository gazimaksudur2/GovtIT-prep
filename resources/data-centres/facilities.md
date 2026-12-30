# Data centre facilities, redundancy and efficiency

[Data centres and recovery](README.md) · [Core resources](../README.md)

## Essential — trace a service dependency

A server rack depends on more than its processors. An application can fail even when its servers remain powered if shared storage, networking, cooling or a required identity service fails.

```text
Utility supply ──┐
                  ├─ Source transfer → UPS → Distribution → Rack → IT equipment
Generator ───────┘
Cooling and airflow → Remove heat from IT equipment
Network paths       → Connect workloads, users and storage
Monitoring          → Observe load, temperature, power and alarms
```

This diagram illustrates dependencies in one simplified path. Actual installations vary.

| Component | Purpose | Question for a design answer |
|---|---|---|
| Uninterruptible power supply (UPS) | Bridge short supply interruptions and condition power | Is available runtime sufficient for the planned transition? |
| Generator and transfer arrangement | Provide an alternate source during a longer utility outage | Has transfer been tested under expected load? |
| Power distribution unit (PDU) | Distribute power to equipment | Do both server feeds share one upstream dependency? |
| Cooling equipment and airflow | Remove waste heat | Can the remaining cooling units handle the design load during maintenance? |
| Network paths | Connect services and sites | Do apparently separate links share a single route or device? |

In a hot-aisle/cold-aisle layout, equipment intakes face the cool aisle while exhausts face the hot aisle. Separating supply air from exhaust reduces recirculation. Monitor temperature, moisture, water ingress and power conditions. Physical protections include restricted entry, visitor records, environmental alarms and appropriate fire protection.

## Worked calculation — N, N+1 and 2N

The design cooling demand is 310 kW of heat removal. Each identical unit can deliver 100 kW under the stated operating conditions.

- **N** is the minimum capacity needed. Round 310/100 up to four units.
- **N+1** supplies five units. With one unavailable, four provide 400 kW and still cover the demand.
- **2N** supplies two complete capacity sets, each with four units. The design needs eight units in this example.

The calculation concerns equipment capacity. Five units sharing one failed distribution path can still leave the load unsupported. A **single point of failure** is a dependency whose failure alone interrupts the service. A common upstream supply can defeat apparently redundant paths.

## Important — compare facility Tiers

The [Uptime Institute Tier Classification System](https://uptimeinstitute.com/tiers) distinguishes infrastructure capabilities. Use the specific criterion in the question.

| Tier | Key concept | Meaning for a written comparison |
|---|---|---|
| I | Basic capacity | Basic support for the IT environment, with planned shutdowns possible |
| II | Redundant capacity components | Spare equipment improves maintenance options, but the distribution path can still interrupt service |
| III | Concurrent maintainability | Planned removal of a required component or path for maintenance need not interrupt the IT load |
| IV | Fault tolerance | Adds protection against specified unplanned infrastructure failures |

Concurrent maintainability concerns planned work. Fault tolerance concerns failure during operation. Counting spare units alone cannot establish a facility's Tier. A facility classification also does not determine application uptime, backup quality or the recovery time of a database.

## Worked calculation — power usage effectiveness

Power usage effectiveness (PUE) = total facility energy / IT equipment energy for the same measurement boundary and period. Total facility energy includes IT energy. See the [US Department of Energy data centre design guide, page 38](https://www.energy.gov/sites/default/files/2024-07/best-practice-guide-data-center-design.pdf#page=38).

A centre consumes 1,500,000 kWh in one year, of which IT equipment uses 1,000,000 kWh. PUE = 1.50. Non-IT overhead is 500,000 kWh. Reducing overhead to 300,000 kWh at the same IT load gives PUE = 1.30 and saves 200,000 kWh per year. This is a 13.33% reduction of the original total facility energy.

A lower PUE can accompany higher total energy if IT demand grows. Always report the denominator when comparing two periods.

## Original written practice

**Question 1.** Two network links terminate on one switch. Does losing either link have the same consequence as losing the switch?

**Model answer.** With a tested alternate route, a single link loss can be tolerated. A switch failure affects both links. Provide independent switching paths and confirm that the rest of the route also avoids common dependencies.

**Question 2.** Annual IT energy is 600 MWh and PUE is 1.4. Find total facility energy and non-IT energy.

**Model answer.** Total = 600 × 1.4 = 840 MWh. Non-IT energy = 840 − 600 = 240 MWh. Multiplying by 1.4 gives the entire facility consumption.
