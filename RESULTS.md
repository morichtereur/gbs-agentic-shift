# Results

**Generated:** 2026-11-01  **Scope:** live Adzuna postings, point-in-time cross-section

Cross-section of **6780** labelled live GBS / finance-operations postings (adzuna/ch, adzuna/de, adzuna/es, adzuna/gb, adzuna/in, adzuna/mx, adzuna/nl, adzuna/pl, adzuna/sg, adzuna/za), pulled from the sources shown. Point-in-time, not a trend.

## Family mix

| family | postings |
|---|---|
| transactional | 2745 (40%) |
| judgment | 3852 (57%) |
| agent_ops | 183 (3%) |

![mix](data/chart_mix.png)

Excludes **149** postings from advisory firms (consultancies selling GBS advice rather than performing GBS work). Third-party BPO delivery is kept in — it is the same work, outsourced — and broken out below.

## By market type

Delivery hubs and high-cost retained markets are different populations. Pooling them makes the headline partly a statement about the country basket, so the split is reported rather than averaged away.

| market type | postings | transactional | judgment | agent_ops |
|---|---|---|---|---|
| delivery (low-cost delivery hubs) | 3386 | 53% | 46% | 1.7% |
| retained (high-cost, HQ / process ownership) | 2208 | 31% | 65% | 4.0% |
| mixed (regional HQ alongside nearshore delivery) | 1186 | 24% | 73% | 3.0% |

## By organisation type

| organisation | postings | transactional | judgment | agent_ops |
|---|---|---|---|---|
| captive (in-house GBS) | 6060 | 37% | 61% | 2.7% |
| bpo (third-party delivery) | 720 | 74% | 23% | 3.1% |

## By seniority (title-inferred, crude)

| seniority | transactional | judgment | agent_ops |
|---|---|---|---|
| junior | 196 | 84 | 6 |
| mid/unknown | 1884 | 1631 | 104 |
| senior | 665 | 2137 | 73 |

## Method transparency

- 4577 labelled by the deterministic taxonomy, 2203 by the LLM fallback.
- LLM fallback share among included postings: 32%.
- 1612 postings were labelled `none` and excluded from the family mix.
- 0 fetched postings remain unlabelled and are excluded from this report.
- Agent-ops audit: 4 clear, 4 borderline, 3 likely false positives, 3 duplicate rows.
- Taxonomy gold-set accuracy: 66.7% (n=60).
- Gold-set agent_ops recall: 42.9%; the agent_ops share should be treated as a lower-bound signal until recall improves.
- Confidence split: agent_ops precision is strong, but the transactional-vs-judgment mix is exploratory at 66.7% overall accuracy.
- Sensitivity illustration: correcting the observed 183 agent_ops labels for the measured recall gives approximately 6.3%; this is an upper-bound diagnostic, not a new point estimate.

## Country cut

| source / country | family | postings |
|---|---|---|
| adzuna / ch | judgment | 132 |
| adzuna / ch | transactional | 31 |
| adzuna / ch | agent_ops | 21 |
| adzuna / de | judgment | 539 |
| adzuna / de | transactional | 189 |
| adzuna / de | agent_ops | 22 |
| adzuna / es | judgment | 383 |
| adzuna / es | transactional | 134 |
| adzuna / es | agent_ops | 27 |
| adzuna / gb | judgment | 588 |
| adzuna / gb | transactional | 359 |
| adzuna / gb | agent_ops | 37 |
| adzuna / in | transactional | 763 |
| adzuna / in | judgment | 501 |
| adzuna / in | agent_ops | 18 |
| adzuna / mx | judgment | 247 |
| adzuna / mx | transactional | 181 |
| adzuna / mx | agent_ops | 11 |
| adzuna / nl | judgment | 176 |
| adzuna / nl | transactional | 105 |
| adzuna / nl | agent_ops | 9 |
| adzuna / pl | judgment | 349 |
| adzuna / pl | transactional | 330 |
| adzuna / pl | agent_ops | 21 |
| adzuna / sg | judgment | 486 |
| adzuna / sg | transactional | 147 |
| adzuna / sg | agent_ops | 9 |
| adzuna / za | transactional | 506 |
| adzuna / za | judgment | 451 |
| adzuna / za | agent_ops | 8 |

- Gold-set detail: `python -m eval.eval_classify` prints the confusion matrix and per-family metrics.
- Seniority is inferred from title keywords only — treat as directional.
