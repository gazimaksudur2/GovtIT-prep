# Network and endpoint protection

[Cybersecurity](README.md) · [Core resources](../README.md)

## Essential — recognize the threat

| Term | Distinguishing feature | Example of a defensive measure |
|---|---|---|
| Virus | Attaches to a host file or program and spreads when it runs | Control software installation and monitor endpoints |
| Worm | Can propagate independently across systems | Maintain patches and limit communication between zones |
| Trojan | Presents harmful functionality as an apparently legitimate program | Verify software provenance and allow approved applications |
| Ransomware | Denies access to data or services as part of extortion | Keep isolated recovery copies and rehearse restoration |
| Phishing | Uses a deceptive message to persuade a person to act | Verify sensitive requests independently and provide a reporting channel |
| Denial of service | Exhausts capacity or disrupts access | Monitor capacity, limit excess requests and coordinate upstream protection |

A distributed denial of service involves multiple sources. A targeted phishing message is often called spear phishing. Deceptive voice calls and text messages are commonly called vishing and smishing. These labels can describe different aspects of one incident.

## Essential — compare controls

| Control | Main decision or observation | Limitation |
|---|---|---|
| Packet filter | Permit or deny traffic based on fields such as addresses, ports and protocol | A permitted connection can still carry an unauthorized request |
| Stateful firewall | Track connection state to decide which packets belong to allowed exchanges | Connection state does not establish the user's business permissions |
| Web application firewall (WAF) | Apply rules to visible HTTP requests and responses | Cannot replace application-specific authorization |
| Intrusion detection system (IDS) | Analyze activity and raise alerts | Alerting alone does not stop an event |
| Intrusion prevention system (IPS) | Intervene in suspicious traffic when configured to do so | A false positive may interrupt valid work |
| Endpoint detection and response (EDR) | Record and investigate device activity and support containment | Coverage depends on monitored devices and retained evidence |
| Security information and event management (SIEM) | Collect and correlate events across sources | Missing or poorly timed records weaken correlation |

Signature-based detection looks for known patterns. Anomaly-based detection compares activity with an expected baseline. A change in normal business activity can generate false alerts. See the NIST guides on [firewall policy](https://csrc.nist.gov/pubs/sp/800/41/r1/final) and [intrusion detection and prevention](https://csrc.nist.gov/pubs/sp/800/94/final) for the underlying distinctions.

## Worked design — protect a report service

```text
Staff device → Access gateway → Report application → Reporting database
                     ↓                  ↓                     ↓
                Access events     Decision events       Database events
                     └──────────────────┴─────────────────────┘
                               Restricted log service
```

In this exercise the gateway handles approved entry to the service. The application checks the requested branch. The database identity can read just the report data it needs. Central collection lets a reviewer join events by time and request reference.

Network segmentation separates systems with different duties. A perimeter segment, often called a DMZ, can hold an externally reachable gateway while application and data services remain in separate zones. A virtual private network (VPN) protects communication over an intervening network. Being connected to a VPN alone does not decide who may approve a report.

With **defence in depth**, an error at one layer leaves other safeguards. With **zero trust**, a network location alone confers no automatic right to a resource. Evaluate access for the particular user, device and resource. See [NIST SP 800-207](https://csrc.nist.gov/pubs/sp/800/207/final).

## Important — interpret alerts

A fictional evaluation contains 1,000 labelled events. Of 20 actual incidents, the detector flags 18. It also flags 42 ordinary events.

| Actual class | Alert | No alert |
|---|---:|---:|
| Incident | 18 true positives | 2 false negatives |
| Ordinary event | 42 false positives | 938 true negatives |

- Recall = detected incidents / actual incidents = 18/20 = 90%.
- Precision = correct alerts / all alerts = 18/60 = 30%.
- False positive rate = false alerts / ordinary events = 42/980 ≈ 4.29%.

An analyst can see many false alerts even with a modest false positive rate because ordinary events are much more common. The fraction of alerts that are false, 42/60, has a different denominator.

## Original written practice

**Question.** A second configuration detects 16 of the same 20 incidents and raises eight false alerts. Compare precision and recall. Is the second choice automatically preferable?

**Model answer.** Precision is 16/24 ≈ 66.67% and recall is 16/20 = 80%. Review workload drops from 60 to 24 alerts, but missed incidents rise from two to four. Compare the harm of missed incidents with the cost and capacity of review before recommending a setting.
