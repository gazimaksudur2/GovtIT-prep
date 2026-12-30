# IoT, edge computing and automation

[Emerging technologies](README.md) · [Core resources](../README.md)

## Essential — trace a physical event

The Internet of Things (IoT) connects physical devices that sense conditions, communicate measurements or act on commands. A sensor measures a property. An actuator changes the environment. A gateway can translate device protocols and buffer messages when an upstream connection fails.

```text
Temperature sensor → Local gateway → Central event store → Dashboard
                            ↓
                       Local alert
```

A sensor observation should identify the device, time, value and unit. A local gateway checks the reading, evaluates an alert rule and stores pending events. The central service aggregates trends across sites. Loss of the central link should be distinguishable from a normal reading.

| Location | Good fit | Trade-off |
|---|---|---|
| Device or edge gateway | Low-delay alert and temporary buffering | Limited compute and more devices to maintain |
| Intermediate site or fog node | Combine readings from nearby gateways | Additional processing layer |
| Cloud or central system | Historical analysis and cross-site comparison | Network delay and connectivity dependence |

A digital twin is a model linked to the state of a physical asset or process. For example, measured cooling demand can update a virtual representation used to compare capacity scenarios. Its estimates are only as reliable as the inputs and assumptions.

## Worked numerical — data volume

Forty sensors each emit a 100-byte reading every 10 seconds. Ignore protocol overhead. Each emits 86,400/10 = 8,640 readings per day. Together they generate 40 × 8,640 × 100 = 34,560,000 bytes, or 34.56 decimal MB.

If each sensor instead contributes one 100-byte summary per minute to central storage, the daily total is 40 × 1,440 × 100 = 5.76 MB. Traffic falls by five-sixths, about 83.33%. Averages could hide a short high reading. Keep relevant maxima, missing-reading counts and immediate exceptions. Extra exception traffic is outside the estimate.

## Important — distinguish OCR, RPA and APIs

Optical character recognition (OCR) converts document images into text. Robotic process automation (RPA) follows prescribed steps in a software interface. A documented API lets applications exchange structured requests directly. A workflow can use all three without permitting automatic approval.

For example, OCR extracts a reference from a scanned form. Validation checks the expected format. A low-confidence result goes to a person. A service checks the reference against approved records and files the result through an API. If a legacy program lacks an interface, a supervised RPA step may enter the verified data. Changes in screen layout can interrupt the automation. Reconcile the number of submitted, accepted and rejected records.

## Original written practice

**Question 1.** A gateway has had no new reading for 20 minutes. Its last temperature was within range. How should the dashboard represent it?

**Model answer.** Mark the last value as stale, show its observation time and indicate a telemetry gap. A previous normal value cannot establish the current condition. Investigate the device and connection separately.

**Question 2.** How much raw storage buffers the 40 sensors for two hours during a link failure?

**Model answer.** Two hours contain 7,200 seconds. Each sensor produces 720 readings. Required payload storage is 40 × 720 × 100 = 2,880,000 bytes, or 2.88 MB. Actual provisioning needs room for metadata, retries and margin.
