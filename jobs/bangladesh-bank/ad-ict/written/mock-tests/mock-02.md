# AD (ICT) written mock 2 — 200 marks

[Mock index](README.md) · [Written syllabus](../../syllabus.md)

**Original practice paper.** Attempt all questions. Show calculations, units and assumptions. All scenarios are fictional. The section totals follow Notice 95/2026. Question counts, submarks and formats are practice choices.

## Section A — ICT (150 marks)

10 questions × 15 marks.

### A1. Digital counter and arithmetic (15 marks)

Design a synchronous two-bit binary down counter using T flip-flops. Start at 00 and wrap around. Draw the transition and excitation table (6). Derive the T inputs and describe the wiring (4). Separately add 0110 and 0101 at four-bit width. Interpret both unsigned and signed two's complement results, including overflow (5).

### A2. Data structures and algorithms (15 marks)

A desk processes requests in arrival order using a circular queue of capacity five. Front and rear start at zero and point to the next removal and insertion respectively. Insert 9, 4, 7, 2, remove three, then insert 6, 1, 8, 5. Show physical slots, logical order, indices and count (6). Sort a copy of the logical order ascending with insertion sort, showing each pass (5). Give best and worst time bounds and explain how to retain ties in arrival order (4).

### A3. Programming and testing (15 marks)

Write a C17 function that returns the length of the longest consecutive run of equal integers in an array. Use a single pass and constant auxiliary space. A zero-length input must return zero without reading the array (8). Trace [4,4,2,2,2,4] (3). Specify four additional tests, including one that exposes an incorrect treatment of a run at the end (4).

### A4. Database design (15 marks)

A relation R(S,C,N,T,O,G) has one row per student S and course C. Assume atomic values and exactly the dependencies S → N, C → T, T → O and SC → G and their consequences. Find all candidate keys and justify minimality (4). Identify the highest normal form and decompose to BCNF (6). Show losslessness and dependency preservation (5).

### A5. Operating systems (15 marks)

Three initially empty frames receive references 1,2,3,1,4,2,5,1,2. Trace FIFO and LRU in fixed frame order, state total faults and count evictions (10). On a separate byte-addressed system with 4 KiB pages, virtual page 3 maps to physical frame 7. Translate virtual address 13000 and explain how a TLB miss differs from a page fault (5).

### A6. Routing and transport (15 marks)

A host has address 172.20.46.78/21 and gateway 172.20.40.1. Find mask, network, broadcast and usable count (5). For destinations 172.20.47.8 and 172.20.48.8, identify whose MAC address the host resolves on Ethernet, assuming only the connected and default routes (4). A TCP receiver expects byte 301. Segments arrive in order of starting sequence 301, 601, 501 with lengths 200, 100, 100 respectively. Give the cumulative ACK after each arrival assuming buffering (6).

### A7. Software engineering and secure web design (15 marks)

A staff portal allows a maker to submit a correction and a different checker from the same branch to approve it once. Draw or describe the sequence of calls between browser, service and database, including rejection (5). Give three controls to preserve integrity during concurrent approvals or repeated requests (6). Give two acceptance tests with expected outcomes (4).

### A8. Cloud and data security (15 marks)

An organization deploys its own report code on a provider-managed runtime. Identify the service model and two remaining customer responsibilities (3). Each VM in a separate worker pool supports 80 requests/s at the planned load. Peak demand is 310 requests/s. Size two zones so either surviving zone can immediately serve the peak. Compare the failure risk with four containers in one VM (6). Distinguish protection of data at rest, in transit and in use with one control each (6).

### A9. Settlement and digital currency (15 marks)

In thousands of taka, A sends 90 to B and 30 to C, B sends 55 to C, and C sends 65 to A. Compute gross value, participant net positions and total net debits (6). Explain how a net clearing result can be settled in an RTGS system (3). Compare a bank deposit, retail CBDC and a payment app, including a consequence of converting 500 units of a deposit to CBDC at par without fees (6).

### A10. Big data and emerging technology (15 marks)

A reporting stream receives the following events in arrival order. The window includes event times from 08:00 up to but excluding 09:00. Count each ID once and allow late correction.

| ID | Branch | Amount | Event time | Arrival |
|---|---|---:|---|---|
| X | North | 30 | 08:10 | 08:11 |
| Y | East | 80 | 08:40 | 08:41 |
| X | North | 30 | 08:10 | 08:43 |
| Z | North | 20 | 08:59 | 09:04 |
| W | East | 10 | 09:00 | 09:01 |

Give per-branch totals at 09:00 and after all arrivals with reasons (6). Show map, grouping and reduction for the corrected window (5). Propose one useful machine learning task for report operations and a metric, and explain why duplicate removal here needs no model (4).

## Section B — Focus Writing in English (10 marks)

A district plans to replace paper receipts for public service fees with digital receipts. Discuss the advantages and obstacles, and propose a transition that protects people with limited access to technology.

## Section C — Bangla to English Translation (10 marks)

নদীর পানি কমতে শুরু করলেও তিনটি গ্রামের সঙ্গে সড়ক যোগাযোগ এখনো স্বাভাবিক হয়নি। গতকাল স্থানীয় প্রশাসনের উদ্যোগে দুটি নৌকায় করে শিক্ষার্থীদের পরীক্ষাকেন্দ্রে পৌঁছে দেওয়া হয়। অভিভাবকেরা অনুরোধ করেছেন, সেতুর মেরামতকাজ শেষ না হওয়া পর্যন্ত যেন এই ব্যবস্থা চালু থাকে। কর্তৃপক্ষ জানিয়েছে, আবহাওয়া অনুকূলে থাকলে আগামী সপ্তাহের মধ্যে কাজ শেষ করা সম্ভব হবে।

## Section D — Fundamentals of Statistics (10 marks)

Four service desks record staffing x = 1, 2, 3, 4 and completed batches y = 3, 5, 4, 8 in corresponding order. Find both means and the three centred sums Sxx, Syy, Sxy (4). Obtain the regression line of y on x and the residual at x = 3 (3). Calculate Pearson correlation and explain one limitation of a causal interpretation (3).

## Section E — General Math Problems (20 marks)

**A (5).** At a fixed annual rate, compound interest exceeds simple interest by BDT 180 on BDT 18,000 after two years. Assume annual compounding and a positive rate. Find the rate and compound amount.

**B (5).** A boat travels 48 km downstream in three hours and returns in six. Find its still-water speed, the current speed and the average speed of the round trip.

**C (5).** A 60-litre tank contains 30% syrup by volume. Remove 15 litres of the well-mixed solution and replace it with water. Mix again and repeat once. Find the volume of syrup left and its final percentage.

**D (5).** An auditorium has 18 rows. The first has 24 seats, and each subsequent row has three more seats than the previous row. Find the final row size, total seats and unoccupied seats if 800 people attend, one per seat.
