# Capstone Report — SEO Page CTR Opportunity Ranking

- **Author:** dipeshtiwari559-dotcom
- **Lane:** SEO page ranking and scoring
- **Repo:** https://github.com/dipeshtiwari559-dotcom/Flyrank-ai-updated
- **Date:** 2026-12-15

## 0. Abstract

Can an interpretable model rank pages with below-benchmark future CTR better than a transparent CTR-gap rule? This analysis uses anonymized FlyRank daily GSC data, with 90-day features from December 2025–February 2026 and a 30-day outcome window in March 2026. Logistic regression was compared with the ML-07 rule using NDCG@10 and Precision@10 under random-row and client-grouped splits. On the random-row split, logistic regression’s NDCG@10 was 0.887 versus 0.891 for the rule; on the grouped split, the scores were 1.000 versus 0.935, but only two client groups contributed to those grouped ranking metrics. These preliminary results support a transparent, human-reviewed queue; they do not establish that page edits cause CTR improvement.

## 1. Problem framing

The decision is which eligible pages an SEO analyst should review first for a possible search-snippet or title review. Each modeling row represents one page for one client at a prediction cutoff. The output is a ranked review queue with a reason code. Analysts must verify the page and its search context before taking action. A wrong ranking can waste analyst time or leave a useful opportunity undiscovered. The queue is decision support, not an automatic editor.

## 2. Data safety

The analysis uses the FlyRank internship warehouse, build v20260703, from `fact_content_daily_performance`. The raw table is at report-date × client × content grain. The selected window contained 32,508,797 daily rows from December 1, 2025 through March 30, 2026.

Features are aggregated from the 90 days before the cutoff; the observed CTR outcome is calculated from clicks and impressions in the following 30 days. The model population contains 20,434 complete page windows across 16 clients, after requiring a known client history start by the feature window, complete observed days in both windows, and at least 1,000 impressions in each window.

The model features do not include client or content IDs. Those pseudonymous IDs are used for grouping and joins only. GA4 fields were not used. The fixed 90-day query table was excluded because its window could overlap the outcome period. No client names, URLs, titles, or raw queries are included in this report.

## 3. Baseline

The baseline is the transparent ML-07 CTR-gap rule. Within each feature-window position band, it compares a page’s past CTR with the training-set median CTR for that band. Positive gaps are ranked first; the gap is clipped at zero. For the model comparison, the band medians are calculated from training data only, then applied to the held-out data.

| Split | Baseline NDCG@10 | Baseline Precision@10 | Test base rate |
|---|---:|---:|---:|
| Random rows | 0.891 | 0.822 | 0.503 |
| Client grouped | 0.935 | 0.900 | 0.288 |

## 4. Model / analysis

I used logistic regression because the target is binary and the resulting scores can rank pages for review. Relevance is defined as future CTR below the training-set median for the page’s feature-window position band. The model uses past CTR, log-transformed past impressions, past average position, and position band. It does not use client IDs, content IDs, future-window values, or outcome-derived fields as predictors.

## 5. Evaluation

The client-grouped split used seed 42, with 12 training clients and 4 held-out test clients. The random-row split is included as a comparison; clients can appear in both its training and test sets. Both models and the baseline were evaluated on the same rows within each split.

| Split | Ranking | NDCG@10 | Precision@10 | Base rate | Clients contributing to NDCG@10 |
|---|---|---:|---:|---:|---:|
| Random rows | ML-07 baseline | 0.891 | 0.822 | 0.503 | 12 |
| Random rows | Logistic regression | 0.887 | 0.822 | 0.503 | 12 |
| Client grouped | ML-07 baseline | 0.935 | 0.900 | 0.288 | 2 |
| Client grouped | Logistic regression | 1.000 | 1.000 | 0.288 | 2 |

The random-row split does not show an improvement over the rule. The grouped result favors logistic regression, but only two client groups contributed to its ranking metrics, so it is too limited to support promoting the model.

## 6. Interpretation

Historical CTR had the largest absolute logistic-regression coefficient in the saved run (−2.811); the `>20` position-band indicator was also negative (−1.597). These coefficients describe this fit and are not causal effects. The error review found both high-scored pages that were not relevant and relevant pages with low scores. Query mix, brand demand, device, and exact position within a broad band are possible explanations. At a 0.5 probability threshold, 1,357 test examples were misclassified; this is a diagnostic count, while the ranking comparison uses NDCG@10 and Precision@10.

## 7. Recommendation

1. Keep the ML-07 positive CTR-gap rule as the default manual-review queue.
2. For each selected page, verify query mix, search intent, exact position, current title or snippet, and technical status before deciding whether to edit.
3. Keep logistic regression experimental until it is evaluated on more contributing client groups and additional held-out time windows.

Do not apply title changes, redirects, deletions, or canonical changes automatically from these scores.

## 8. Reproducibility

Run the notebooks in `work/notebooks/`, including `w03_data_contract.ipynb`, `w04_baseline_score.ipynb`, `w05_model.ipynb`, `w06_validation_audit.ipynb`, and `w07_action_playbook.ipynb`. In Colab, store the Hugging Face read token as the secret `HF_TOKEN`; never put it in a notebook cell or commit it. The model split uses seed 42.

The saved aggregate results are in `work/outputs/capstone_validation_metrics.json`, with the comparison chart in `work/outputs/capstone_validation_metrics.png`. The ML-10 summary is in `work/outputs/ml10_playbook_summary.json`. Rerun the ML-10 notebook to recreate its page-level queue; those derived CSVs are not committed. The saved notebooks use DuckDB, pandas, NumPy, scikit-learn, and Matplotlib; exact package versions were not recorded.

## 9. Acknowledgments & data credit

Built on the [FlyRank ML Internship dataset](https://flyrank.ai).
