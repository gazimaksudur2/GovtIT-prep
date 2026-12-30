# AD (ICT) written mock 1 — 200 marks

[Mock index](README.md) · [Written syllabus](../../syllabus.md)

**Original practice paper.** Attempt all questions. Show calculations, units and assumptions. All scenarios are fictional. The section totals follow Notice 95/2026. Question counts, submarks and formats are practice choices.

## Section A — ICT (150 marks)

15 questions × 10 marks.

### A1. Logic design (10 marks)

For inputs A, B, C in that bit order, F = Σm(1,3,4,5,7). Draw a three-variable Karnaugh map and simplify F (6). Show a gate implementation and verify it for inputs 100 and 110 (4).

### A2. Tree operations (10 marks)

Insert 40, 25, 60, 10, 30, 50, 70, 28 in that order into an empty ordinary binary search tree. Draw it (4), give its preorder traversal (2), then delete 25 using its inorder successor and show the result (4).

### A3. Shortest path (10 marks)

An undirected graph has edges AB=5, AC=2, BC=1, BD=6, CD=8, CE=9, DE=1. Trace Dijkstra's algorithm from A, showing tentative distances after each selection (6). Give a shortest path to E and its cost (2). State the weight assumption and explain why BFS can give a different answer (2).

### A4. Structured programming (10 marks)

Trace the following C17 program. Show the array and the local sum after each iteration (6). Give the output (2) and explain which changes persist in main (2).

```c
#include <stdio.h>
int adjust(int a[], int n) {
    int sum = 0;
    for (int i = 1; i < n; ++i) {
        a[i] -= a[i-1];
        sum += a[i];
    }
    return sum;
}
int main(void) {
    int a[] = {3, 8, 10, 16};
    int value = adjust(a, 4);
    printf("%d %d %d\n", a[1], a[3], value);
    return 0;
}
```

### A5. Object-oriented design (10 marks)

Define a C++17 abstract class Charge with a const virtual method fee(int) and safe destruction through the base. Implement Flat charging 8 and Stepped charging 2 per complete 100 units, assuming nonnegative amounts (6). Show one function that calls either policy through a base reference. Give results for 475 and explain dispatch (4).

### A6. Requirements and tests (10 marks)

A form accepts a whole number of items from 2 through 50 inclusive. A rejected request must leave the stored quantity unchanged. Identify equivalence classes for integer input (3), give six boundary tests with expected outcomes (4) and explain how to test the unchanged-state requirement after a fix (3).

### A7. SQL report (10 marks)

Given Branch(id, name) and Ticket(id, branch_id, status), both with unique non-null IDs, write SQL returning one row per branch with its ID, name and count of tickets whose status is 'open'. Include zeros and order by ID (6). Explain two mistakes that cause a wrong answer for branches with no open tickets (4).

### A8. CPU scheduling (10 marks)

Three jobs arrive at times 0, 1 and 3 ms with bursts of 6, 3 and 2 ms respectively. Label them P1 to P3. Draw the shortest remaining time first schedule with zero switch cost (4). Find turnaround and waiting times for each job and both averages (6).

### A9. Data communication (10 marks)

Send four equal 1,250-byte packets over three identical store-and-forward links. Each link runs at 5 Mb/s with 2 ms propagation. Ignore other delays and headers. Calculate transmission per packet per link (2), first and last packet arrival times with pipelining (5), and completion time for one unsplit message (3).

### A10. Subnetting (10 marks)

Allocate 192.168.40.0/24 to LANs needing 90, 45 and 20 usable addresses including gateways. Use the smallest suitable conventional blocks, largest first, starting at the lowest address. Give prefix, host range and broadcast for each (9). Name the remaining free block (1).

### A11. Web request (10 marks)

Trace a fresh HTTPS request for `https://reports.example.org/summary?id=7#top` using HTTP/1.1 over TCP and empty caches. Identify the roles of DNS, TCP, TLS, HTTP, the application and database (6). Write the request line and Host field (2). Explain the handling of the fragment and one safe way to render a returned plain-text label in JavaScript (2).

### A12. Security controls (10 marks)

A member of staff signs in successfully. A report page correctly limits results to that person's branch, but its download includes all branches and full customer identifiers. Name the affected security goal and distinguish authentication from authorization (3). Give three application controls (3) and two regression tests with expected results (4).

### A13. Recovery and storage (10 marks)

Six equal 3 TB drives form RAID 6 with no spare. Ignore overhead. Calculate usable capacity and state drive failure tolerance (3). A service fails at 11:24, can recover through 11:15 and is accepted at 12:02. Compare the result to an RPO of 10 minutes and RTO of 35 minutes (5). Why keep a separate backup (2)?

### A14. Payments and fintech (10 marks)

Match electronic presentation of a cheque, bulk interbank salary credits, interbank ATM switching and an eligible urgent gross transfer to Bangladesh systems (4). Explain how the first two relate to BACH (2). Distinguish card authorization from interbank settlement and explain why a QR payment alone cannot identify the issuer of the balance (4).

### A15. Analytics and AI (10 marks)

A document classifier flags 80 of 2,000 forms. Reviewers independently find 50 incomplete forms in the full set, 40 of which were flagged. Construct a confusion matrix (4), calculate precision, recall and accuracy (3), then compare with always predicting complete (3).

## Section B — Focus Writing in English (10 marks)

Should a public office give priority to reducing average waiting time or to reducing unusually long waits? Explain the trade-off, recommend a policy and describe how to assess it.

## Section C — Bangla to English Translation (10 marks)

গত বছরের তুলনায় এ বছর বইমেলায় অংশগ্রহণকারী প্রকাশকের সংখ্যা বেড়েছে। তবে মেলার প্রথম তিন দিনে বৃষ্টির কারণে প্রত্যাশার চেয়ে কম দর্শনার্থী এসেছেন। আয়োজকেরা জানিয়েছেন, যেসব পাঠক কর্মদিবসে মেলায় আসতে পারেন না, তাঁদের সুবিধার জন্য শুক্রবার মেলা দুই ঘণ্টা আগে খুলবে। মেলা শেষ না হওয়া পর্যন্ত মোট বিক্রির পরিমাণ সম্পর্কে নির্ভরযোগ্য তথ্য পাওয়া যাবে না।

## Section D — Fundamentals of Statistics (10 marks)

The complete population of six service times in minutes is 3, 5, 5, 7, 9, 13. Find the mean, median and mode (3), population variance and standard deviation (4), and the probability that two distinct requests chosen uniformly without replacement both took more than five minutes (3).

## Section E — General Math Problems (20 marks)

**A (5).** Two successive discounts of 10% and 20% yield a price of BDT 1,440. Find the original price and the equivalent single discount.

**B (5).** A tank fills in eight hours through one pipe. With a drain open, the same pipe fills it in twelve hours. Find the time for the drain alone to empty a full tank at a constant rate.

**C (5).** Two numbers are in the ratio 4 to 7. Adding 9 to both makes their ratio 5 to 8. Find the numbers.

**D (5).** A circular garden of radius 14 m has a path 3.5 m wide around the outside. Use π = 22/7 and find the area of the path.
