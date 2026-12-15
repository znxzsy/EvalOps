# EvalOps

**Measuring Accuracy and Diagnosing Errors in Multimodal Grading Under One Review Budget**

在有限人工复核预算下，同时衡量批改准确率、发现错误并补齐能力切片证据。

EvalOps studies how to allocate a review budget between two complementary goals: estimating overall grading accuracy and collecting useful evidence of failures across curriculum skills.

## Review design

- A **reference panel** uses probability sampling to estimate overall accuracy.
- A **diagnostic panel** prioritizes likely grading errors and seeks coverage across skills.

Both panels contribute diagnostic evidence. Accuracy estimation uses the reference panel. Reported slot or question budgets are count-based proxies, not measured reviewer time.

## Selected preliminary results

Research snapshot: **2026-12-15**, from working manuscript V51. The frozen archive contains **28,911 questions and 96,555 binary answer slots**, with archived verdicts from twelve grader configurations.

### Frozen-archive replay, 40% slot budget

| Metric | Random review | EvalOps |
|---|---:|---:|
| Held-out grading-error discovery | 39.75% | 62.90% |
| Accuracy-estimation mean absolute error (percentage points; lower is better) | 0.34 | 0.73 |

This comparison shows a discovery–measurement tradeoff, rather than an improvement on both objectives.

### Matched-reference diagnostic analysis

| Metric | Disagreement ranking | EvalOps |
|---|---:|---:|
| Discovery of target errors on questions with zero source disagreement | 10.65% | 28.91% |
| Eligible skills with failures from at least five distinct pages | 77.52% | 86.61% |

Questions with zero source disagreement contain 42.30% of target errors in the reported analysis. These are diagnostic slice results and should not be read as whole-archive discovery rates.

On the separate DrawEduMath study, cost-normalized coverage improves discovery over disagreement by **3.94 percentage points at equal image counts**, but only **0.09 points at equal QA counts**. The budget unit materially changes the apparent advantage.

## Interpretation and limits

These results concern offline replay and evidence allocation. They do not establish downstream training gains or measured human-time savings. Disagreement remains a strong comparator, and coverage gains should be considered alongside estimation error and cost. Results are preliminary and may change after further validation.

## Release status

This release contains the project overview and selected aggregate results. Student work, datasets, row-level labels, raw predictions, model weights, training code, and internal infrastructure details are not distributed. Further materials may be released after validation and rights review. No publication or acceptance status is claimed.
