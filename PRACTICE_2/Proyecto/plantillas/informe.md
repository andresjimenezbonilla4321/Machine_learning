# Protocol memo — Practice 2

**Team:** Andres, Gonzalo, Fernando, Manuel, Diego  
**Date:** 2026-10-20

## 1. Evaluation protocol

Practice 2 fixes the evaluation protocol that will be reused in the later milestones.

| Item | Challenge A — cyber | Challenge B — storage |
|---|---|---|
| Procedure | 5-fold `StratifiedGroupKFold` | 5-fold `GroupKFold` |
| Grouping key | `feature_group` | `config_group` |
| Stratification | `attack_code`, as far as the group constraint allows | not applicable |
| Randomness in our construction | shuffled splitter with `PROJECT_RANDOM_STATE = 2627` | none; `GroupKFold` is deterministic |
| Canonical authority after P2.2(f) | `cyber_folds.csv` | `storage_folds.csv` |

Our own fold constructions were created first and then frozen. When the course-owned fold files were released, both of our partitions matched the canonical partitions exactly after converting our temporary fold labels `1..5` to the course labels `0..4`. From P2.2(g) onward, every scored development result uses the canonical fold assignment.

## 2. Grouping invariants and split comparison

For Cyber, no `feature_group` may appear in both training and validation in the same fold. Our grouped construction had zero shared groups in all five folds. A row-wise `StratifiedKFold` did split exact feature groups, with 13, 13, 14, 10 and 15 shared groups across the five rounds.

For Storage, all five replicate measurements of one `config_group` must remain together. The grouped protocol again produced zero shared groups in every fold, while ordinary row-wise `KFold` split many configurations across training and validation.

The fixed split-protocol comparison changed only the splitting method. For Cyber, the grouped mean macro F1 was **0.9442** and the row-wise mean was **0.9443**, a difference of about **+0.0001** in favour of row-wise splitting. The small gap does not make row-wise validation preferable: the grouped protocol is required because the score is intended to estimate generalisation to a different exact feature group.

For Storage, grouped MAE(z) was **0.209144** and row-wise MAE(z) was **0.081213**. The row-wise estimate is strongly optimistic because replicate measurements of the same configuration can appear on both sides of the split. KNN can then predict a validation replicate using training rows from the same configuration, which is easier than generalising to an unseen configuration.

## 3. Storage target representation

`latency_ns` is strictly positive and strongly right-skewed. In the development data it ranges from about **116,066 ns** to **2.53 × 10^9 ns**, more than four orders of magnitude.

We therefore model

`z = log10(latency_ns)`.

This choice is based on the scale and structure of the target, not on choosing whichever demonstration score happens to be smaller. On the raw scale, the same proportional error produces a much larger absolute error for a high-latency configuration than for a low-latency one. On the log10 scale, a fixed difference corresponds to a multiplicative error, so comparable proportional errors have comparable importance across the latency range.

The rule for physical-scale reporting is fixed: metrics on `z` are computed directly from `z` and `z_hat`; when a metric in nanoseconds is required, predictions are first inverted with `latency_ns_hat = 10 ** z_hat` and the metric is then computed against the raw latency. `10 ** MAE(z)` is not a nanosecond error.

## 4. Metric contract

For Challenge A, the primary metric is **macro F1**. It gives each of the ten classes equal weight, which matters because ransomware is rare. Supporting results include weighted F1, accuracy, per-class precision/recall/F1 with support, and the confusion matrix. P2.5 adds one-vs-rest ROC/AUC and Brier analysis for ransomware and evaluates the fixed threshold set.

For Challenge B, the primary metric is **MAE(z)**. Supporting metrics are RMSE(z), R2(z), and one MAE in nanoseconds computed only after inverse-transforming predictions.

## 5. Predictive-information basis

The frozen predictive-information basis is the set of distributed source predictors: eleven for Cyber and nine for Storage. Grouping metadata, fold identifiers and `row_id` are never estimator inputs. Predictor representation may change later when a model family requires it, provided it uses the same frozen source information. The Storage target representation `z = log10(latency_ns)` is fixed from P2.3 onward.

Therefore, unless two model families also use the same predictive representation, later results are described as **pipeline comparisons**, not as isolated estimator-family effects.
