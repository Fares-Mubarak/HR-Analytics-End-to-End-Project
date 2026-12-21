# HR Analytics | Where to investigate workforce exits

**Business question:** Which employee groups have a higher recorded nonactive share, and where should HR look first before changing onboarding or retention policy?

[SQL model](Final%20HR%20Project.sql) · [Portfolio case study](https://fares-mubarak-portfolio.netlify.app/case-studies/workforce-reporting.html)

## What stood out

| Saved Power BI result | What it tells HR |
| --- | --- |
| **108,182 of 1,048,575 employee records (10.32%)** were recorded as nonactive across **5 departments and 7 countries**. | This is the overall share in the snapshot, not turnover over a time period. |
| **16.57%** of junior employees were recorded as nonactive, **1.61×** the overall share (**6.25 percentage points** higher). The share for junior HR employees was **20.80%**. | Start with junior onboarding cohorts, then compare employees in similar roles, markets and pay bands before drawing conclusions. |
| **77.65%** of recorded exits were resignations. | The denominator is recorded exits, not all employee records. |

**Recommended next step:** Obtain dated status histories and agree on a voluntary-exit definition. Compare like-for-like onboarding cohorts before testing an intervention or estimating any cost.

## How the analysis was built

**Tools:** SQL Server, Power BI and DAX. The SQL explores the source `employee` table and builds an employee fact view with job, employee, performance/status and location dimensions. A final check compares row counts and distinct employee counts before and after the joins. The Power BI report uses the star schema to review workforce status by cohort.

- **Metric definition:** Recorded nonactive share is rows explicitly coded other than `ACTIVE` divided by all employee rows in the selected group. `NULL` is not counted as nonactive, and the SQL reports missing status separately. Verify row grain, status codes and join completeness before reusing the result.
- **What the data cannot answer:** Hire year identifies a cohort, not an exit date. This snapshot cannot establish daily departures, annual turnover, tenure at exit or why someone left. Turnover requires exit dates, an eligible population and a defined headcount denominator. Rule-based flags and scenario figures in the saved report are not validated individual predictions or measured costs or savings. Do not use them for employee decisions.
- **Reproduction:** The original CSV and `.pbix` are not included. With the source imported as `employee`, run the SQL in a SQL Server client that supports `GO` batch separators. The figures above come from the saved report. The original screenshots retain their legacy wording.

## Report walkthrough

![Power BI workforce overview](screenshots/1.png)

[Workforce status analysis](screenshots/2.png) · [Salary and performance](screenshots/3.png) · [Cohort detail](screenshots/4.png) · [Star schema](screenshots/5.png)
