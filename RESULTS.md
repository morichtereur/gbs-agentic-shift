# Results

**Generated:** 2026-12-02  **Scope:** live Adzuna postings, point-in-time cross-section

Cross-section of **7250** labelled live GBS / finance-operations postings (adzuna/ch, adzuna/de, adzuna/es, adzuna/gb, adzuna/in, adzuna/mx, adzuna/nl, adzuna/pl, adzuna/sg, adzuna/za), pulled from the sources shown. Point-in-time, not a trend.

## Family mix

| family | postings |
|---|---|
| transactional | 2860 (39%) |
| judgment | 4216 (58%) |
| agent_ops | 174 (2%) |

![mix](data/chart_mix.png)

Excludes **128** postings from advisory firms (consultancies selling GBS advice rather than performing GBS work). Third-party BPO delivery is kept in — it is the same work, outsourced — and broken out below.

## By market type

Delivery hubs and high-cost retained markets are different populations. Pooling them makes the headline partly a statement about the country basket, so the split is reported rather than averaged away.

| market type | postings | transactional | judgment | agent_ops |
|---|---|---|---|---|
| delivery (low-cost delivery hubs) | 3556 | 50% | 49% | 1.5% |
| retained (high-cost, HQ / process ownership) | 2294 | 31% | 66% | 3.1% |
| mixed (regional HQ alongside nearshore delivery) | 1400 | 27% | 69% | 3.6% |

## By organisation type

| organisation | postings | transactional | judgment | agent_ops |
|---|---|---|---|---|
| captive (in-house GBS) | 6477 | 35% | 62% | 2.6% |
| bpo (third-party delivery) | 773 | 77% | 22% | 0.9% |

## By seniority (title-inferred, crude)

| seniority | transactional | judgment | agent_ops |
|---|---|---|---|
| junior | 184 | 76 | 4 |
| mid/unknown | 1990 | 1865 | 107 |
| senior | 686 | 2275 | 63 |

## Method transparency

- 4778 labelled by the deterministic taxonomy, 2472 by the LLM fallback.
- LLM fallback share among included postings: 34%.
- 1621 postings were labelled `none` and excluded from the family mix.
- 0 fetched postings remain unlabelled and are excluded from this report.
- Agent-ops audit: 4 clear, 4 borderline, 3 likely false positives, 3 duplicate rows.
- Taxonomy gold-set accuracy: 66.7% (n=60).
- Gold-set agent_ops recall: 42.9%; the agent_ops share should be treated as a lower-bound signal until recall improves.
- Confidence split: agent_ops precision is strong, but the transactional-vs-judgment mix is exploratory at 66.7% overall accuracy.
- Sensitivity illustration: correcting the observed 174 agent_ops labels for the measured recall gives approximately 5.6%; this is an upper-bound diagnostic, not a new point estimate.

## Country cut

| source / country | family | postings |
|---|---|---|
| adzuna / ch | judgment | 149 |
| adzuna / ch | transactional | 44 |
| adzuna / ch | agent_ops | 18 |
| adzuna / de | judgment | 573 |
| adzuna / de | transactional | 178 |
| adzuna / de | agent_ops | 20 |
| adzuna / es | judgment | 489 |
| adzuna / es | transactional | 247 |
| adzuna / es | agent_ops | 43 |
| adzuna / gb | judgment | 605 |
| adzuna / gb | transactional | 357 |
| adzuna / gb | agent_ops | 19 |
| adzuna / in | transactional | 813 |
| adzuna / in | judgment | 501 |
| adzuna / in | agent_ops | 16 |
| adzuna / mx | judgment | 242 |
| adzuna / mx | transactional | 171 |
| adzuna / mx | agent_ops | 9 |
| adzuna / nl | judgment | 196 |
| adzuna / nl | transactional | 122 |
| adzuna / nl | agent_ops | 13 |
| adzuna / pl | transactional | 435 |
| adzuna / pl | judgment | 371 |
| adzuna / pl | agent_ops | 22 |
| adzuna / sg | judgment | 477 |
| adzuna / sg | transactional | 137 |
| adzuna / sg | agent_ops | 7 |
| adzuna / za | judgment | 613 |
| adzuna / za | transactional | 356 |
| adzuna / za | agent_ops | 7 |

- Gold-set detail: `python -m eval.eval_classify` prints the confusion matrix and per-family metrics.
- Seniority is inferred from title keywords only — treat as directional.
