# Digital Trust & Safety: Moderation Quality & SLA Analytics

## Project Overview
An Associate Analyst project analysing **1,150 simulated content moderation review logs** across four operational queues (**Ad Compliance**, **Video Policy**, **Image Safety**, and **User Comments**) to evaluate **Accuracy %**, **Average Handle Time (AHT)**, and **SLA Breaches**.

**Tools Used:** Microsoft Excel (`SUM`, `SUMIF`, `AVERAGEIF`, Clustered Column Chart), SQL (`GROUP BY`, `ORDER BY`, aggregations), Python (Pandas).

---

## Key Findings
| Queue Category | Total Cases | Total Errors | Accuracy % | Avg Handle Time (Min) | SLA Breaches |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Ad Compliance** | 195 | 14 | **92.82%** | 3.35 | **11** |
| **Video Policy** | 250 | 11 | 95.60% | 2.65 | 6 |
| **Image Safety** | 295 | 9 | 96.95% | 1.95 | 2 |
| **User Comments** | 410 | 5 | **98.78%** | 1.05 | **0** |

- **Overall Team Accuracy:** 96.61% (1,150 total cases, 39 errors)
- **Primary Bottleneck:** **Ad Compliance** recorded the lowest accuracy (**92.82%**), highest handle time (**3.35 min**), and drove **57.9% of all SLA breaches** (11 out of 19).
- **Top Performer:** **User Comments** achieved **98.78% accuracy** with **0 SLA breaches**.

---

## Business Recommendations
1. **Refresher Training on Ad Compliance:** Conduct focused guideline training to clear policy ambiguities and push accuracy above 96%.
2. **Peak-Hour Workload Rebalancing:** Temporarily shift 1–2 reviewers from high-efficiency queues (**User Comments**) to **Ad Compliance** to reduce SLA breaches.
3. **SOP Visual Examples:** Add clear edge-case examples to reduce Average Handle Time in Ad Compliance.
