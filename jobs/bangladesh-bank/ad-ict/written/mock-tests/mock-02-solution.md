# Mock 2 — worked answers and suggested marking

[Question paper](mock-02.md) · [Mock index](README.md)

Award equivalent correct methods and wording. Give method credit for a correct setup after an earlier arithmetic error. The scores below are for self-assessment.

## Section A — ICT (150 marks)

### A1. Digital counter and arithmetic (15 marks)

**6 marks.** Award 1 per transition and 2 for the excitation columns. A T input is 1 when that bit must change.

| Present Q1Q0 | Next | T1 | T0 |
|---|---|---:|---:|
| 00 | 11 | 1 | 1 |
| 11 | 10 | 0 | 1 |
| 10 | 01 | 1 | 1 |
| 01 | 00 | 0 | 1 |

**4 marks.** T0 = 1 because the low bit always changes. T1 = Q0' because decrement borrows when the old low bit is zero. Tie T0 high, drive T1 from inverted Q0 and clock both together. Initialize both outputs to zero.

**5 marks.** The sum is 1011 (1). Unsigned 6 + 5 = 11 fits with no carry out (2). Signed range is −8 to 7. Two positives produced a sign bit of 1, so signed overflow occurred. The stored pattern reads −8 + 2 + 1 = −5 (2).

[Revise digital counter and arithmetic](../../../../../resources/digital-logic/circuits.md)

### A2. Data structures and algorithms (15 marks)

**6 marks.** After removal only 2 remains in slot 3. Insert into slots 4, 0, 1, 2. Physical slots are [1,8,5,2,6] (2). Logical order is [2,6,1,8,5] (2). Front = rear = 3 and count = 5, so the queue is full (2).

**5 marks.** Start with a one-item sorted prefix (1). Insert each subsequent item by shifting larger predecessors right (1 per pass).

```text
2 6 1 8 5
1 2 6 8 5
1 2 6 8 5
1 2 5 6 8
```

**4 marks.** Already sorted input requires Θ(n) comparisons overall. Reverse order gives Θ(n²) work. Shift only strictly greater keys so earlier equal items retain their order (2).

[Revise data structures and algorithms](../../../../../resources/algorithms/sorting.md)

### A3. Programming and testing (15 marks)

**8 marks.** Allow 2 for empty handling and initialization, 3 for extending or restarting the run, 2 for maintaining the maximum and 1 for meeting the cost bounds.

```c
#include <stddef.h>

size_t longest(const int *a, size_t n) {
    if (n == 0) return 0;
    size_t current = 1, best = 1;
    for (size_t i = 1; i < n; ++i) {
        current = a[i] == a[i-1] ? current + 1 : 1;
        if (current > best) best = current;
    }
    return best;
}
```

**3 marks.** Current lengths are 1,2,1,2,3,1. Best lengths are 1,2,2,2,3,3. The answer is 3 because the final 4 starts a new run.

**4 marks.** Empty gives 0. [7] gives 1. [2,3,4] gives 1. [1,5,5,5] gives 3, catching a solution that updates the best only when a run ends at a different value. Award 1 per meaningful test and result.

[Revise programming and testing](../../../../../resources/structured-programming/written-programs.md)

### A4. Database design (15 marks)

**4 marks.** S and C never appear on the right, so both are required. SC determines N and T, then O and G. Neither S nor C alone determines all attributes. SC is the sole candidate key.

**6 marks.** The relation is in 1NF. S → N and C → T are partial dependencies of non-prime attributes (2). Split into Student(S,N), Course(C,T), Teacher(T,O) and Grade(S,C,G) (1 each). In each projection every nontrivial determinant is a superkey.

**5 marks.** First separate (T,O) using common T, then (C,T) using common C, then (S,N) using common S. Each intersection determines the detached relation, giving three lossless splits (3). Each stated dependency can be checked in a single resulting table, so their consequences are preserved too (2).

[Revise database design](../../../../../resources/database-management/normalization.md)

### A5. Operating systems (15 marks)

**10 marks.** Give 3 per correct trace and 1 each for the four counts. Entries show slots, F denotes a fault and H a hit.

| Reference | FIFO | LRU |
|---:|---|---|
| 1 | 1-- F | 1-- F |
| 2 | 12- F | 12- F |
| 3 | 123 F | 123 F |
| 1 | 123 H | 123 H |
| 4 | 423 F | 143 F |
| 2 | 423 H | 142 F |
| 5 | 453 F | 542 F |
| 1 | 451 F | 512 F |
| 2 | 251 F | 512 H |

Both have seven faults and four evictions because the first three faults fill empty frames. The first hit on 1 changes recency only in LRU.

**5 marks.** Page size = 4,096 bytes. Address 13,000 = 3 × 4,096 + 712, so the offset is 712. Physical address = 7 × 4,096 + 712 = 29,384 (3). A TLB miss means the cached translation is absent. A page-table lookup may find a resident page. A valid nonresident page requires fault handling (2).

[Revise operating systems](../../../../../resources/operating-systems/replacement.md)

### A6. Routing and transport (15 marks)

**5 marks.** Mask 255.255.248.0 gives blocks of eight in the third octet. The interval containing 46 is 40–47. Network = 172.20.40.0, broadcast = 172.20.47.255. Eleven host bits give 2¹¹ − 2 = 2,046 ordinary usable addresses.

**4 marks.** The first destination is local, so resolve 172.20.47.8 directly. The second lies outside the block, so resolve 172.20.40.1, retaining the remote destination IP. Give 2 per decision with reason.

**6 marks.** Bytes 301–500 advance the ACK to 501. Bytes 601–700 leave a gap, so ACK remains 501. Bytes 501–600 close the gap and ACK advances to 701. Give 2 per range and result.

[Revise routing and transport](../../../../../resources/computer-networks/routing.md)

### A7. Software engineering and secure web design (15 marks)

**5 marks.** The browser submits a correction reference through an authenticated session. The service obtains the caller's current grant and loads the correction from the database. It checks pending state, branch, role and creator. On denial it records the decision and returns a limited response without posting. On approval it commits the change before returning confirmation. Give 1 per step.

**6 marks.** Award 2 per control tied to a specific failure. A conditional update or lock ensures only a pending item can transition under concurrency. A unique posting reference prevents a second posting for the same correction. An atomic transaction commits the state, posting and stored outcome together. Also accept a justified idempotency key bound to caller and request data.

**4 marks.** A creator seeking self-approval receives a denial and the record stays pending (2). For two concurrent eligible checkers only one transition and one posting are committed, and the other sees the completed or conflicting state (2).

[Revise software engineering and secure web design](../../../../../resources/software-engineering/design.md)

### A8. Cloud and data security (15 marks)

**3 marks.** The managed runtime points to PaaS. The customer still controls its application logic and user permissions. Accept relevant data-handling responsibilities.

**6 marks.** Ceiling(310/80) = 4 workers are needed after a zone loss. Place four VMs in each zone for eight total, assuming independent zones and adequate downstream capacity (4). Four containers in one VM share a failure domain. Loss of that VM removes them together, even if their normal capacity suffices (2).

**6 marks.** Give 2 per state with example. Stored backups are at rest and need restricted encrypted storage with recoverable keys. Network traffic is in transit and can use authenticated TLS. A displayed or processed report is in use and needs scoped permissions and field minimization.

[Revise cloud and data security](../../../../../resources/cloud-computing/scaling.md)

### A9. Settlement and digital currency (15 marks)

**6 marks.** Gross value = 90 + 30 + 55 + 65 = 240 (1). Use receipts minus payments. A = 65 − 120 = −55, B = 90 − 55 = +35, C = 85 − 65 = +20 (3). These sum to zero and net debits total 55 thousand taka (2).

**3 marks.** Clearing offsets individual obligations. The resulting settlement instructions can then be processed individually in RTGS. The original customer payments did not each settle as individual gross transfers. See [Bangladesh payment infrastructure](../../../../../resources/fintech-and-banking/bangladesh.md).

**6 marks.** A deposit is a claim on a commercial bank. Retail CBDC is a digital liability of the central bank. An app provides access to a balance and alone cannot identify the issuer (3). In the hypothetical conversion the customer's deposit falls by 500 and CBDC rises by 500. Combined value is unchanged, while the institutions owing it change (3). See [CBDC](../../../../../resources/fintech-and-banking/cbdc.md).

[Revise settlement and digital currency](../../../../../resources/fintech-and-banking/settlement.md)

### A10. Big data and emerging technology (15 marks)

**6 marks.** At 09:00 North has 30 and East 80. Ignore the second X (3). Z belongs to this window despite arriving late. W is exactly on the excluded boundary. Corrected North = 50, East = 80 (3).

**5 marks.** After filtering by time and deduplicating by event ID, emit (North,30), (East,80), (North,20) (2). Group North → [30,20] and East → [80] (1). Sum to 50 and 80, checking the combined 130 against the three accepted events (2).

**4 marks.** A classifier could prioritize reports likely to need manual correction, using reviewed historical labels and measuring recall on later reports (2). Duplicate removal has an exact ID and content rule. Apply that deterministic rule and flag conflicting records separately (2).

[Revise big data and emerging technology](../../../../../resources/big-data/streams.md)

## Section B — Focus Writing in English (10 marks)

### Keeping proof of payment within reach

A receipt becomes especially important when a payment is questioned. A district moving to digital receipts should make it easier for residents to prove what they paid, even if they lose a phone or cannot get online.

A searchable record could save people a second journey to the office where they originally paid. If a student misplaces a receipt for an examination fee, an authorized officer could locate the record using a reference number and issue another copy. The same record could help staff reconcile the day's collections and investigate discrepancies.

An immediate switch would create difficulties for people who share a phone or have no reliable connection. A message sent to a shared device could reveal private details. Someone who changes numbers might lose access to the only copy of a receipt. These problems are most serious when a deadline is close.

The district should begin with a pilot at a few service counters. Every payer should receive a reference number and have the option of a printed copy. Staff should explain how to request a replacement and should verify the applicant's identity before disclosing payment details.

Before expanding the programme, the district should measure how often people can retrieve a receipt on their first attempt. Complaints and failed retrievals should guide changes to the service.

**Suggested credit.** Explain the purpose and advantages (2), obstacles with concrete consequences (3), transition and evaluation (3), structure and language (2). Accept another practical transition supported by reasons.

[Revise focus writing in English](../../../../../resources/english/model-essays.md)

## Section C — Bangla to English Translation (10 marks)

Although the river level has begun to fall, road access to three villages has yet to return to normal. Yesterday, the local administration arranged for students to be taken to their examination centres in two boats. Parents have asked that the arrangement continue until repairs to the bridge are complete. The authorities said that if the weather remained favourable, it would be possible to finish the work by the end of next week.

**Suggested credit.** Give 2 each for the falling water level and continued disruption, the number of villages and timing of transport, the administration's arrangements and two boats, the parents' request and its duration, and the conditional completion estimate. Keep the forecast tentative. Accept “guardians” for অভিভাবকেরা.

[Revise Bangla-to-English translation](../../../../../resources/english/passages.md)

## Section D — Fundamentals of Statistics (10 marks)

**4 marks.** The means are 2.5 and 5 (1). For x the deviations are −1.5, −0.5, 0.5, 1.5. For y they are −2, 0, −1, 3. Squared sums are Sxx = 5 and Syy = 14. Sxy = 3 + 0 − 0.5 + 4.5 = 7 (1 per sum).

**3 marks.** Slope = 7/5 = 1.4. Intercept = 5 − 1.4 × 2.5 = 1.5, giving predicted y = 1.5 + 1.4x. At 3 the prediction is 5.7. Residual = 4 − 5.7 = −1.7.

**3 marks.** r = 7/√(5 × 14) ≈ 0.837 (2). Desks with higher demand may receive more staff. The observed association alone cannot establish the effect of assigning another person (1).

[Revise fundamentals of statistics](../../../../../resources/statistics/relationships.md)

## Section E — General Math Problems (20 marks)

**A (5).** With r expressed as a decimal the excess is P[(1+r)² − 1 − 2r] = Pr² (2). Hence r² = 180/18,000 = 0.01 and r = 10% (2). Amount = 18,000 × 1.1² = BDT 21,780 (1). [Interest](../../../../../resources/mathematics/percentages.md)

**B (5).** Speeds downstream and upstream are 16 and 8 km/h (2). Half the sum gives boat speed 12 km/h and half the difference gives current 4 km/h (2). Average = 96/9 = 10⅔ km/h (1). [Motion](../../../../../resources/mathematics/rates.md)

**C (5).** Start with 18 litres of syrup (1). Each round retains 45/60 = 3/4 of the syrup then present (1). The two rounds leave 13.5 and then 10.125 litres (2). Percentage = 10.125/60 × 100 = 16.875% (1). [Mixtures](../../../../../resources/mathematics/ratios.md)

**D (5).** There are 17 increases, so the final row has 24 + 17 × 3 = 75 seats (2). Sum = 18 × (24 + 75)/2 = 891 (2). Unoccupied seats = 891 − 800 = 91 (1). [Sequences](../../../../../resources/mathematics/algebra.md)

[Revise general math problems](../../../../../resources/mathematics/README.md)
