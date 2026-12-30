# Mock 1 — worked answers and suggested marking

[Question paper](mock-01.md) · [Mock index](README.md)

Award equivalent correct methods and wording. Give method credit for a correct setup after an earlier arithmetic error. The scores below are for self-assessment.

## Section A — ICT (150 marks)

### A1. Logic design (10 marks)

**6 marks.** Award 2 for the map, 2 for grouping and 2 for the expression.

| A / BC | 00 | 01 | 11 | 10 |
|---|---|---|---|---|
| 0 | 0 | 1 | 1 | 0 |
| 1 | 1 | 1 | 1 | 0 |

The middle two columns form a group of four with C = 1. Pair bottom cells 00 and 01 to cover minterm 4. The overlap is allowed. This gives F = C + AB'.

**4 marks.** Invert B, AND the result with A and OR that output with C (2). At 100 the product is 1 so F = 1. At 110 both terms are zero so F = 0 (1 each).

[Revise logic design](../../../../../resources/digital-logic/boolean-algebra.md)

### A2. Tree operations (10 marks)

**4 marks.** Give 2 for the root and its two subtrees through depth two, 2 for placing 28 as the left child of 30 with the search order preserved.

```text
       40
      /  \
    25    60
   /  \   / \
 10   30 50 70
      /
     28
```

**2 marks.** Root, left, right gives 40, 25, 10, 30, 28, 60, 50, 70.

**4 marks.** The minimum in the right subtree of 25 is 28 (2). Replace 25 with 28 and remove the old leaf (2). The left subtree is now rooted at 28 with children 10 and 30. The entire right subtree of 40 is unchanged.

[Revise tree operations](../../../../../resources/data-structures/trees.md)

### A3. Shortest path (10 marks)

**6 marks.** Start at zero for A and infinity elsewhere (1). Relax edges from each selected vertex (1 per row).

| Selected | A | B | C | D | E |
|---|---:|---:|---:|---:|---:|
| A | 0 | 5 | 2 | ∞ | ∞ |
| C | 0 | 3 | 2 | 10 | 11 |
| B | 0 | 3 | 2 | 9 | 11 |
| D | 0 | 3 | 2 | 9 | 10 |
| E | 0 | 3 | 2 | 9 | 10 |

**2 marks.** A → C → B → D → E costs 2 + 1 + 6 + 1 = 10.

**2 marks.** Dijkstra requires nonnegative edge weights. BFS minimizes hops, so it can choose A → C → E, two hops costing 11.

[Revise shortest path](../../../../../resources/algorithms/graphs.md)

### A4. Structured programming (10 marks)

**6 marks.** Allow one mark each for the array and sum in every row.

| i | Array after subtraction | Sum |
|---|---|---:|
| 1 | 3, 5, 10, 16 | 5 |
| 2 | 3, 5, 5, 16 | 10 |
| 3 | 3, 5, 5, 11 | 21 |

**2 marks.** Output is `5 11 21`. Each subtraction reads the already updated predecessor.

**2 marks.** The array parameter is adjusted to a pointer. Its copied value still addresses the caller's elements. The local sum ceases to exist on return, but its returned value initializes value in main.

[Revise structured programming](../../../../../resources/structured-programming/functions.md)

### A5. Object-oriented design (10 marks)

**6 marks.** Give 2 for the abstract interface and virtual destructor, and 2 for each correct policy.

```cpp
struct Charge {
    virtual int fee(int amount) const = 0;
    virtual ~Charge() = default;
};
struct Flat : Charge {
    int fee(int) const override { return 8; }
};
struct Stepped : Charge {
    int fee(int amount) const override { return 2 * (amount / 100); }
};
int quote(const Charge& c, int amount) {
    return c.fee(amount);
}
```

**4 marks.** Give 1 for the reference-based function, 1 for both outputs and 2 for dispatch. Flat gives 8. Stepped also gives 8 because there are four complete hundreds. Virtual dispatch selects the override according to the actual object. Equal results here can hide different behaviour. At 500 they give 8 and 10.

[Revise object-oriented design](../../../../../resources/object-oriented-programming/polymorphism.md)

### A6. Requirements and tests (10 marks)

**3 marks.** The classes are values below 2, values from 2 through 50, and values above 50.

**4 marks.** Test 1 reject, 2 accept, 3 accept and 49 accept, 50 accept, 51 reject. Give 2 marks per correctly labelled boundary trio.

**3 marks.** Set a known stored quantity such as 20. Submit an invalid amount and verify both rejection and a stored value of 20. Rerun the original failure and valid boundary cases to check the fix and detect regressions.

[Revise requirements and tests](../../../../../resources/software-engineering/testing.md)

### A7. SQL report (10 marks)

**6 marks.** Give 2 for retaining Branch with the correct join key, 2 for restricting matches and counting a non-null ticket column, and 2 for grouping and sorting.

```sql
SELECT b.id, b.name, COUNT(t.id) AS open_count
FROM Branch AS b
LEFT JOIN Ticket AS t
  ON t.branch_id = b.id AND t.status = 'open'
GROUP BY b.id, b.name
ORDER BY b.id;
```

**4 marks.** A WHERE filter on the right-hand status eliminates branches without a qualifying ticket (2). COUNT(*) counts the null-extended row and reports one instead of zero (2). A correlated count or a correctly grouped conditional sum also earns full credit.

[Revise SQL reports](../../../../../resources/database-management/reports.md)

### A8. CPU scheduling (10 marks)

**4 marks.** P1 runs 0–1. P2 runs 1–4 because its remaining 1 ms at time 3 beats P3's 2 ms. P3 runs 4–6. P1 finishes 6–11. Give 1 per interval.

**6 marks.** Completion minus arrival gives turnaround. Subtract the burst for waiting. Give 1 per correct job row, 1 for formulas and 1 per average.

| Job | Completion | Turnaround | Waiting |
|---|---:|---:|---:|
| P1 | 11 | 11 | 5 |
| P2 | 4 | 3 | 0 |
| P3 | 6 | 3 | 1 |

Mean turnaround is 17/3 ≈ 5.67 ms. Mean waiting is 6/3 = 2 ms.

[Revise CPU scheduling](../../../../../resources/operating-systems/scheduling.md)

### A9. Data communication (10 marks)

**2 marks.** Each packet has 10,000 bits. Transmission takes 10,000/5,000,000 s = 2 ms.

**5 marks.** A complete packet spends 2 + 2 = 4 ms per hop. First arrival is 3 × 4 = 12 ms (2). Equal links can pipeline successive packets every 2 ms (2). Last arrival is 12 + 3 × 2 = 18 ms (1).

**3 marks.** One message contains 40,000 bits and takes 8 ms to transmit per link. Each router waits for the entire message. Completion takes 3 × (8 + 2) = 30 ms.

[Revise data communication](../../../../../resources/data-communication/delay.md)

### A10. Subnetting (10 marks)

**9 marks.** Allow 1 each for prefix and network, usable range and broadcast per LAN. Add two reserved addresses and round up to 128, 64 and 32 addresses. All suffixes below follow 192.168.40.

| Demand | Network | Usable | Broadcast |
|---|---|---|---|
| 90 | .0/25 | .1–.126 | .127 |
| 45 | .128/26 | .129–.190 | .191 |
| 20 | .192/27 | .193–.222 | .223 |

**1 mark.** The unassigned range .224–.255 is 192.168.40.224/27.

[Revise subnetting](../../../../../resources/computer-networks/subnetting.md)

### A11. Web request (10 marks)

**6 marks.** DNS resolves the host. TCP establishes a reliable stream, normally to port 443. TLS authenticates the server and protects channel traffic. HTTP expresses the request and response. The service validates the ID and checks permission. The database executes a scoped, parameterized lookup and returns rows. Award 1 per role.

**2 marks.**

```http
GET /summary?id=7 HTTP/1.1
Host: reports.example.org
```

**2 marks.** The browser handles the fragment locally. For an ordinary display element assign `element.textContent = row.label` so the label is treated as text.

[Revise web request](../../../../../resources/web-technologies/architecture.md)

### A12. Security controls (10 marks)

**3 marks.** Confidentiality is affected. Authentication checks the caller's claimed identity through credentials. Authorization determines which data the authenticated caller may retrieve.

**3 marks.** Enforce current branch permissions on the server for every export. Restrict selected fields to those needed by the report. Record export decisions with a request reference and outcome while excluding raw customer details.

**4 marks.** With fictional test records for two branches, an approved export must include only permitted rows and columns (2). After branch permission is removed, an export from the earlier session must return no protected data (2). Accept equivalent positive and negative cases.

[Revise security controls](../../../../../resources/cybersecurity/access.md)

### A13. Recovery and storage (10 marks)

**3 marks.** Two drives' worth of parity leaves (6 − 2) × 3 = 12 TB (2). A healthy set tolerates any two drive failures (1).

**5 marks.** The recoverable point precedes the failure by 9 minutes, within RPO by 1 minute (2). Restoration takes 36 minutes to noon plus 2 minutes, or 38 minutes. RTO is missed by 3 minutes (2). Explain that the first interval measures potential data loss and the second measures service interruption (1).

**2 marks.** A mistaken deletion can propagate across the array. A separate tested historical copy can restore earlier contents.

[Revise recovery and storage](../../../../../resources/data-centres/recovery.md)

### A14. Payments and fintech (10 marks)

**4 marks.** In order, BACPS, BEFTN, NPSB and BD-RTGS.

**2 marks.** Bangladesh Automated Clearing House brings together cheque processing through BACPS and electronic entry processing through BEFTN.

**4 marks.** Authorization records the issuer's decision on a payment request. Settlement discharges the participants' obligations under the applicable rules (2). QR supplies payment information to an application. Determine who owes the underlying balance from the account or wallet arrangement (2).

[Revise payments and fintech](../../../../../resources/fintech-and-banking/bangladesh.md)

### A15. Analytics and AI (10 marks)

**4 marks.** Treat incomplete as positive. Of the 80 flagged, 40 are true positives and 40 false positives. Of 1,920 unflagged, 10 are false negatives and 1,910 true negatives.

**3 marks.** Precision = 40/80 = 50%. Recall = 40/50 = 80%. Accuracy = (40 + 1,910)/2,000 = 97.5%.

**3 marks.** Always predicting complete gives 1,950/2,000 = 97.5% accuracy too, but recall is zero. The classifier catches 40 incomplete forms at the cost of 80 reviews. Compare the review burden with the consequences of missed forms.

[Revise analytics and AI](../../../../../resources/emerging-technologies/ai.md)

## Section B — Focus Writing in English (10 marks)

### A fairer queue

A customer who waits two hours for a routine certificate gains little comfort from a notice announcing a ten-minute average. A public office should first reduce avoidable long waits, while tracking the average to ensure that the change does not slow service for everyone else.

The average is useful for planning. If most applicants arrive shortly after the office opens, assigning more staff to the first hour may reduce the total time people spend in line. Yet an office can also improve its average simply by serving the shortest cases first. People whose applications require a second check might then wait even longer.

A practical alternative is to record when each applicant joins the queue and flag cases that have waited beyond an agreed threshold. A supervisor could find out whether a document is missing, a specialist is unavailable or a file has been sent to the wrong desk. Even when a decision takes time, the applicant should know what is holding it up.

The office should publish both the average wait and the share of applicants waiting beyond the threshold. It should also compare similar services and count people who leave without being served. A shorter queue is an improvement only when people can finish the work they came to do.

**Suggested credit.** Position 2, discussion of the trade-off 3, workable policy and measurement 3, organization and language 2. A reasoned case for optimizing the average can also earn full marks.

[Revise focus writing in English](../../../../../resources/english/focus-writing.md)

## Section C — Bangla to English Translation (10 marks)

More publishers are taking part in this year's book fair than last year. However, rain kept visitor numbers below expectations during the first three days. The organizers have announced that the fair will open two hours earlier on Friday to accommodate readers who cannot attend on working days. Reliable figures for total sales will not be available until the fair ends.

**Suggested credit.** Give 2 each for the comparison with last year, the cause and timing of low attendance, the announced change on Friday, the readers it serves and the qualification about sales figures. Accept natural equivalents. Opening earlier does not necessarily mean closing later.

[Revise Bangla-to-English translation](../../../../../resources/english/translation.md)

## Section D — Fundamentals of Statistics (10 marks)

**3 marks.** Sum = 42, so mean = 7 minutes. Median = (5 + 7)/2 = 6 minutes. Mode = 5 minutes.

**4 marks.** Deviations are −4, −2, −2, 0, 2, 6. Squared deviations sum to 16 + 4 + 4 + 0 + 4 + 36 = 64 (2). Population variance = 64/6 = 32/3 minutes² (1). SD = √(32/3) ≈ 3.27 minutes (1).

**3 marks.** Three observations exceed five. After one qualifying selection only two qualifying observations remain among five. Probability = (3/6)(2/5) = 1/5. See [probability](../../../../../resources/statistics/probability.md).

[Revise fundamentals of statistics](../../../../../resources/statistics/dispersion.md)

## Section E — General Math Problems (20 marks)

**A (5).** The retained fraction is 0.90 × 0.80 = 0.72 (2). Original price = 1,440/0.72 = BDT 2,000 (2). The discount is 28% (1). [Percentages](../../../../../resources/mathematics/percentages.md)

**B (5).** Write fill rate minus drain rate = net rate (2). The drain removes 1/8 − 1/12 = 1/24 tank per hour (2), so it takes 24 hours (1). [Rates](../../../../../resources/mathematics/rates.md)

**C (5).** Write 4x and 7x. Then 8(4x + 9) = 5(7x + 9) (2). Simplify to 3x = 27, giving x = 9 (2). The numbers are 36 and 63. Check 45/72 = 5/8 (1). [Ratios](../../../../../resources/mathematics/ratios.md)

**D (5).** Outer radius = 17.5 m (1). Subtract the two circle areas to obtain π(17.5² − 14²) (2). Factor the difference as 3.5 × 31.5 and multiply by 22/7 to obtain 346.5 m² (2). [Geometry](../../../../../resources/mathematics/geometry.md)

[Revise general math problems](../../../../../resources/mathematics/README.md)
