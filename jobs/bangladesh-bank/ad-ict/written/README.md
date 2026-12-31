# AD (ICT) written preparation

[Role overview](../README.md) · [Syllabus and marks](../syllabus.md) · [Subject map](../../../../resources/README.md)

ICT accounts for 150 of 200 marks. As a starting point, spend three of every four study sessions on ICT. Rotate the fourth session through math, English writing, math, translation and statistics. Adjust after checking your mistakes. This is a suggested routine.

## ICT revision checklist

Use this sequence to build on earlier concepts. Tick a group in your own copy once you can answer its practice questions without notes.

- [ ] [Digital logic](../../../../resources/digital-logic/README.md) → [Data structures](../../../../resources/data-structures/README.md) → [Algorithms](../../../../resources/algorithms/README.md). [Wire a MUX](../../../../resources/digital-logic/map-to-circuit.md), [derive a counter](../../../../resources/digital-logic/counter-design.md) and trace an algorithm by hand.
- [ ] [Structured programming](../../../../resources/structured-programming/README.md) → [Object-oriented programming](../../../../resources/object-oriented-programming/README.md) → [Software engineering](../../../../resources/software-engineering/README.md). Trace code and turn a rule into a design and tests.
- [ ] [Database management systems](../../../../resources/database-management/README.md) → [Operating systems](../../../../resources/operating-systems/README.md). Write a query, analyze a transaction conflict and trace CPU and memory decisions.
- [ ] [Data communication](../../../../resources/data-communication/README.md) → [Computer networks and the Internet](../../../../resources/computer-networks/README.md) → [Web technologies and programming](../../../../resources/web-technologies/README.md). Allocate subnets and trace a report request through a client-server system.
- [ ] [Cybersecurity](../../../../resources/cybersecurity/README.md) → [Data security](../../../../resources/data-security/README.md) → [Secure programming](../../../../resources/secure-programming/README.md) → [Data centres](../../../../resources/data-centres/README.md) → [Cloud computing and virtualization](../../../../resources/cloud-computing/README.md). Explain how a reporting service protects data and recovers from a failure.
- [ ] [Fintech and banking](../../../../resources/fintech-and-banking/README.md) → [Emerging technologies](../../../../resources/emerging-technologies/README.md) → [Big data](../../../../resources/big-data/README.md). Trace payments, compare CBDC with deposits and reconcile event totals.

### First practice session

1. Draw the [K-map circuit](../../../../resources/digital-logic/boolean-algebra.md) from the minterms before checking the diagram.
2. Trace the [queue](../../../../resources/data-structures/linear-structures.md) after every operation. Then use the same FIFO rule to show the [BFS frontier](../../../../resources/algorithms/graphs.md).
3. Compare [insertion and merge sort](../../../../resources/algorithms/sorting.md) for nearly sorted records. Explain the time and space trade-off and how to preserve equal-key order.
4. Draw the [AVL rotation](../../../../resources/data-structures/avl-rotations.md) and [build a heap](../../../../resources/data-structures/heaps.md). Check inorder for the search tree and parent-child order for the heap.
5. [Compare routing and construction on one network](../../../../resources/algorithms/weighted-graph-traces.md). Explain why the fastest route can require a more expensive network.

### Second practice session

The notice names the programming subjects without prescribing a language. These exercises use C17 and C++17 to illustrate the concepts. Follow any language specified in the exam question.

1. Trace the [C pointer example](../../../../resources/structured-programming/functions.md). Predict the three printed values before reading the trace. Then explain why redirecting a local pointer leaves the caller's pointer unchanged.
2. Read the [Account contract](../../../../resources/object-oriented-programming/classes.md). Cover the method body and write your own withdrawal operation. Predict the result and balance after each request.
   Compare the [C batch trace](../../../../resources/structured-programming/batch-trace.md) with the [C++ fee policy](../../../../resources/object-oriented-programming/policy-trace.md). Predict which decisions change when the fee is waived.
3. Turn the same rule into [requirements and data flows](../../../../resources/software-engineering/requirements.md). Draw the [sequence diagram](../../../../resources/software-engineering/design.md) and derive [boundary tests](../../../../resources/software-engineering/testing.md). Explain why checking only the final balance can miss an error.
4. Try the [critical path exercise](../../../../resources/software-engineering/estimation.md). Calculate earliest finishes before looking at the completed table.
5. Work through the [fee change](../../../../resources/software-engineering/fee-change.md). Write the rejection sequence, schedule and acceptance cases before reading the answers.

### Third practice session

These are original exercises. The notice leaves the SQL dialect open. Use the SQLite dataset to check your answers after writing them by hand.

1. Draw the [joint ownership model](../../../../resources/database-management/relational-model.md). Solve the [normalization problem](../../../../resources/database-management/normalization.md) from the dependencies alone. Justify both minimality of the key and losslessness of each split.
2. Use the [practice tables](../../../../resources/database-management/sql.md) to write a [branch report](../../../../resources/database-management/reports.md) including branches with no accounts. Check why summing after a join to Ownership inflates the total.
   Attempt the [eight SQL problems](../../../../resources/database-management/sql-practice.md) before reading the [worked answers](../../../../resources/database-management/sql-answers.md).
3. Trace the [transfer and rollback](../../../../resources/database-management/transactions.md). Draw the [precedence graph](../../../../resources/database-management/concurrency.md) and explain how its cycle differs from a [resource deadlock](../../../../resources/operating-systems/deadlocks.md).
4. Draw the [CPU schedules](../../../../resources/operating-systems/scheduling.md) without looking at the answers. Check that your waiting and turnaround times differ by each job's burst time.
5. Solve the [address translation](../../../../resources/operating-systems/memory.md), [page replacement](../../../../resources/operating-systems/replacement.md) and [disk movement](../../../../resources/operating-systems/storage.md) exercises. Label each answer with its unit.
6. Change one assumption at a time in the [CPU scheduling worksheet](../../../../resources/operating-systems/scheduling-practice.md) and [frame comparison](../../../../resources/operating-systems/frame-practice.md). Identify the first decision that changes.

### Fourth practice session

Start on paper. The notice does not prescribe a web programming language. These original exercises use HTML, CSS, JavaScript and Python with the previous session's fictional SQLite data.

1. Calculate [channel capacity](../../../../resources/data-communication/signals.md) and draw the [two-link timeline](../../../../resources/data-communication/delay.md). State which delay changes if the packet doubles in size. Work the [CRC example](../../../../resources/data-communication/error-control.md) in both directions.
2. Allocate the four [VLSM subnets](../../../../resources/computer-networks/subnetting.md). Mark the first and last usable addresses. Use the [forwarding table](../../../../resources/computer-networks/routing.md) to choose a route and explain which MAC address the sender needs.
3. Draw the [DNS exchange](../../../../resources/computer-networks/services.md) and [TCP handshake](../../../../resources/computer-networks/transport.md). Follow the [client-server request](../../../../resources/web-technologies/architecture.md) and identify the IP address, port, URL path and parameter used at each step.
   Then solve the [unequal-rate timeline](../../../../resources/data-communication/packet-practice.md) and [branch network worksheet](../../../../resources/computer-networks/branch-network.md). Check units, gateway addresses and cumulative ACKs.
4. Write a [GET request and response](../../../../resources/web-technologies/http.md) for an existing branch with no accounts. Explain the difference between [cached data and session state](../../../../resources/web-technologies/state.md).
5. Sketch the [HTML form and JavaScript handler](../../../../resources/web-technologies/browser.md). Predict results for IDs 1, 3 and 9, then compare with the [server-side SQL and response logic](../../../../resources/web-technologies/server.md).

### Fifth practice session

1. Describe a report failure using the [CIA triad](../../../../resources/cybersecurity/risk.md). Explain what a [firewall, IDS and IPS](../../../../resources/cybersecurity/defence.md) can do and what still requires an application decision.
2. Compare [signing and encryption](../../../../resources/data-security/protection.md). The earlier [report handler](../../../../resources/web-technologies/server.md) demonstrates [validation](../../../../resources/secure-programming/validation.md) only. Show where you would add [branch authorization](../../../../resources/secure-programming/web.md) before the lookup.
3. Draw a [data centre power path](../../../../resources/data-centres/facilities.md), calculate [RAID capacity](../../../../resources/data-centres/storage.md) and check [RPO and RTO](../../../../resources/data-centres/recovery.md) on a timeline.
4. Choose a [cloud service model](../../../../resources/cloud-computing/models.md) and explain who maintains each component. Calculate [VM capacity](../../../../resources/cloud-computing/virtualization.md) after one host fails.
5. Attempt the [branch reporting outage case](report-service-case.md) without notes, then use the [separate model answers](report-service-solution.md) for self-marking. The 15 marks are for this original exercise only.

### Sixth practice session

1. Draw a [payment flow](../../../../resources/fintech-and-banking/settlement.md) and label authorization, clearing and settlement. Match payroll, cheques, ATM and urgent transfers to [Bangladesh systems](../../../../resources/fintech-and-banking/bangladesh.md).
2. Explain how a [wallet](../../../../resources/fintech-and-banking/fintech.md), a QR code and a [CBDC](../../../../resources/fintech-and-banking/cbdc.md) differ. In a policy answer, distinguish Bangladesh Bank's February 2026 working paper from an issuance decision.
3. Compare an [AI classifier](../../../../resources/emerging-technologies/ai.md) with [rule-based automation](../../../../resources/emerging-technologies/automation.md). Explain when a [shared ledger](../../../../resources/emerging-technologies/ledgers.md) might justify extra coordination.
4. Calculate [storage volume](../../../../resources/big-data/architecture.md), trace a [MapReduce job](../../../../resources/big-data/distributed.md) and handle [late or duplicate records](../../../../resources/big-data/streams.md).
5. Attempt the [15-mark payment cycle case](payment-case.md) before checking the [separate worked answers](payment-solution.md). The marks are for practice only.

## Non-ICT preparation — 50 marks

The [notice summary](../syllabus.md) gives the section marks. The topics, question types and suggested marking below are practice choices. Follow the instructions printed on the exam paper.

- [ ] [General math](../../../../resources/mathematics/README.md) (20). Show each step and check the result against the original conditions.
- [ ] [Statistics](../../../../resources/statistics/README.md) (10). State the formula, calculate the result and explain its meaning.
- [ ] [Focus writing in English](../../../../resources/english/focus-writing.md) (10). Make a clear claim, support it with an example and conclude.
- [ ] [Bangla to English translation](../../../../resources/english/translation.md) (10). Check names, numbers, tense and meaning against the passage.

### Seventh practice session

1. Solve one [reverse percentage](../../../../resources/mathematics/percentages.md) problem and one [work-rate problem](../../../../resources/mathematics/rates.md). Check the base of each rate.
2. Use a [frequency table](../../../../resources/statistics/averages.md) to find the mean and [standard deviation](../../../../resources/statistics/dispersion.md). Explain how [sampling without replacement](../../../../resources/statistics/probability.md) changes a second draw.
3. Outline one [focus essay](../../../../resources/english/model-essays.md) and translate one [Bangla passage](../../../../resources/english/passages.md) before reading the models.
4. Complete the [50-mark practice set](non-ict-practice.md) without notes. Use the [worked answers and suggested marking](non-ict-solutions.md) to record marks by section. Rewrite the weakest answer before your next attempt.

## Mock practice

Start with [Mock 1](mock-tests/mock-01.md). Mark it using the [first answer key](mock-tests/mock-01-solution.md) and [revision map](mock-tests/README.md). Then attempt [Mock 2](mock-tests/mock-02.md) before opening its [answer key](mock-tests/mock-02-solution.md).

For each attempt record the section, marks lost, reason and topic to revisit. Reattempt missed questions before taking the next paper.
