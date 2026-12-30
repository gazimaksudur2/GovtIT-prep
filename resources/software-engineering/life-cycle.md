# Life cycles, change and maintenance

[Software engineering](README.md) · [Core resources](../README.md)

## Essential — connect phases to evidence

The software development life cycle (SDLC) describes work from identifying a need through retirement. Activities may repeat or overlap. A useful written answer names the result of each activity.

| Activity | Question | Example output |
|---|---|---|
| Feasibility and planning | Can this solve the problem within constraints? | Cost estimate, schedule and major risks |
| Requirements | What must users be able to do? | Agreed rules and acceptance criteria |
| Design | How will responsibilities be divided? | Component interfaces and data model |
| Implementation | How will the design run? | Reviewed source code and unit checks |
| Integration and testing | Do the parts work together and meet the need? | Test results and defect reports |
| Deployment | How do we switch safely? | Release, migration and rollback plan |
| Maintenance | What needs to change after delivery? | Approved fixes, enhancements and regression results |

A feasibility study should consider technical capability, economic value, legal constraints, operational readiness and schedule. A system can be affordable yet unusable if staff cannot operate it within their workflow.

## Essential — select a development model

| Model | Organizing idea | Suitable situation | Trade-off |
|---|---|---|---|
| Waterfall | Establish a baseline for each successive phase | Stable, well-understood scope with formal handoffs | Late feedback makes revisions expensive |
| V-model | Pair development activities with planned tests | Strong traceability between specifications and evidence | Changes can require revisions on both sides |
| Incremental | Deliver useful subsets in stages | Early value needed from a subset | Interfaces and integration need coordination |
| Prototyping | Let users explore a tentative solution | Unclear workflow or user interface | A rushed prototype may be mistaken for production code |
| Spiral | Address major risks in recurring cycles | Expensive project with uncertain technology | Requires skilled risk assessment |
| Agile approaches | Work in short feedback cycles and adapt priorities | Users can review frequent changes | Limited stakeholder access weakens feedback |

Iteration revises an existing solution. An increment adds a usable capability. A team may refine an existing report layout while adding spreadsheet export in the same cycle.

In a V-model answer, pair user needs with acceptance testing, system requirements with system testing, architectural interfaces with integration testing and detailed unit designs with unit testing. Test planning begins while specifications are being written.

## Worked choice — changing reports

A team has six weeks to deliver a basic report. Users know which totals they need but disagree about grouping and layout. An external import format is already fixed.

Start with a disposable report prototype and review it with users. Build the import and total calculation as the first tested increment. Add grouping and export in later increments. Keep sample import files as repeatable checks. The benefit is early feedback on layout while protecting the stable format. The cost is frequent review and integration.

**Scrum vocabulary.** The Product Owner orders the Product Backlog. Developers plan and build the Increment. The Scrum Master helps the team apply Scrum and improve effectiveness. Sprint Planning establishes a goal and plan. The Daily Scrum lets Developers adapt the plan. The Sprint Review examines outcomes with stakeholders. The Retrospective examines how the team can work better. See Schwaber and Sutherland, *The Scrum Guide*, November 2020 edition.

## Important — maintain a released system

| Type | Reason | Example |
|---|---|---|
| Corrective | Repair a defect | Fix a report that omits the final day |
| Adaptive | Respond to an environmental change | Accommodate a replacement file format |
| Perfective | Improve usefulness or performance | Add a requested filter |
| Preventive | Reduce likelihood of future faults | Refactor duplicated validation logic |

Configuration management identifies the approved versions of code, requirements, test data and release settings. For a changed requirement, record the request, assess affected items, approve or reject it, update the baseline and run regression tests. Version history helps recover earlier work. It cannot establish by itself whether a change was approved or correct.

## Original written practice

**Question.** A replacement system must use an unfamiliar scanner. A late discovery that the device cannot read older forms would invalidate the design. Choose a model and outline the first cycle.

**Model answer.** Use a risk-driven spiral cycle. Define the objective and alternatives, then test the riskiest assumption using representative old forms. Measure read failures against an agreed threshold, compare devices or a manual fallback, and review the evidence before committing to the next cycle. Extra evaluation effort is justified by the cost of a late redesign.
