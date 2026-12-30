# AI, machine learning and generative models

[Emerging technologies](README.md) · [Core resources](../README.md)

## Essential — choose a task

Artificial intelligence (AI) covers systems that perform tasks such as perception, reasoning and prediction. Machine learning (ML) learns relationships from data. Deep learning uses neural networks containing multiple processing layers. An expert system can apply explicit rules supplied by specialists without learning them from examples.

| Method | What guides learning? | Example output |
|---|---|---|
| Supervised classification | Known category labels | Assign a support ticket to payments, cards or account services |
| Supervised regression | Known numerical targets | Estimate minutes until a queue clears |
| Unsupervised clustering | Similarity without supplied group labels | Group branches by their daily workload patterns |
| Reinforcement learning | Feedback in the form of reward after actions | Learn a scheduling policy in a simulated queue |

A feature is an input variable. A label is the target for a supervised example. A model trained to reproduce historical decisions can inherit historical errors. An anomaly score can prioritize review, but an unusual transaction may be legitimate.

## Worked example — a document review queue

A classifier flags 50 forms for manual review out of 1,000. A later independent check establishes 40 incomplete forms. Of these, 30 were flagged.

| Actual | Flagged | Passed |
|---|---:|---:|
| Incomplete | 30 | 10 |
| Complete | 20 | 940 |

- Precision = 30/50 = 60%. This measures the proportion of reviews that find an incomplete form.
- Recall = 30/40 = 75%. Ten incomplete forms escaped the queue.
- Accuracy = (30 + 940)/1,000 = 97%.
- F1 = 2 × 30 / (2 × 30 + 20 + 10) ≈ 66.67%. It balances precision and recall through their harmonic mean.

Always predicting complete gives 960/1,000 = 96% accuracy and zero recall for incomplete forms. That comparison explains why a single accuracy figure can hide a serious service failure.

## Important — evaluate beyond the training data

Use training data to estimate parameters, validation data to select settings and a held-out test set for final evaluation. Fit preprocessing on the training set. If predicting future demand, a chronological split better reflects deployment than mixing later months into training.

Overfitting means fitting details that fail to generalize. Underfitting means the model fails to capture the useful relationship even in training. Data leakage occurs when evaluation uses information that would be unavailable at prediction time. Drift occurs when the data or the relationship being modelled changes after deployment. Monitor delayed outcomes, subgroup errors and workload changes.

## Important — generative AI and retrieval

A large language model generates text by predicting tokens from context. A fluent answer can contain invented facts. In retrieval-augmented generation (RAG), a system retrieves relevant passages and includes them in the context for generation. Fine-tuning instead adjusts model parameters through additional training.

For a policy assistant, retrieve only documents the reader may see, track document dates and show the supporting passage. Test with outdated, conflicting and missing material. When evidence is insufficient, refer the question for review. Retrieval cannot guarantee the generated interpretation. See the [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework).

## Original written practice

**Question 1.** A revised classifier flags 80 forms and identifies 36 of the same 40 incomplete forms. Compare it with the first model.

**Model answer.** Precision falls to 36/80 = 45% and recall rises to 36/40 = 90%. Six more incomplete forms are identified for 30 extra reviews. Compare review capacity and the consequences of omissions before selecting a threshold.

**Question 2.** An intake model uses the staff member's eventual correction note to predict whether a form will need correction. What is wrong?

**Model answer.** The note exists only after review. It leaks information about the outcome. Remove it, reconstruct each example with inputs available at intake and evaluate again on later records.
