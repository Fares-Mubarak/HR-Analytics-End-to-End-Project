# HR Analytics: Workforce Status and Cohort Reporting

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![SQL Server](https://img.shields.io/badge/SQL%20Server-CC2927?style=for-the-badge&logo=microsoftsqlserver&logoColor=white)
![DAX](https://img.shields.io/badge/DAX-185FA5?style=for-the-badge)
![Star Schema](https://img.shields.io/badge/Star%20Schema-1E3C73?style=for-the-badge)

[SQL investigation and model](Final%20HR%20Project.sql) · [Portfolio case study](https://fares-mubarak-portfolio.pages.dev/case-studies/workforce-reporting.html)

## What the snapshot shows

The saved Power BI report covers **1,048,575 employee records** across 5 departments and 7 countries, with **108,182 recorded nonactive records (10.32%)**. The recorded nonactive share was **16.57%** for junior employees, about **1.61×** the overall share (6.25 percentage points higher), and **20.80%** for junior HR employees. The saved report shows that **77.65% of recorded exits were resignations**, a share of recorded exits rather than all employee rows. These are saved report figures; the input CSV and `.pbix` are not bundled.

## Read the metrics correctly

- **Recorded nonactive share:** rows explicitly coded other than `ACTIVE` divided by all employee rows in the selected group. `NULL` is not counted as nonactive; the overview reports missing status separately. Verify one row per employee, status codes and join completeness before reusing the results.
- **Hire year is a cohort label**, not an exit date. This snapshot cannot establish daily departures, annual turnover, tenure at exit or the cause of a recorded departure. A turnover measure needs exit dates, the eligible population and a defined headcount denominator.
- The saved report includes rule-based performance flags and scenario language. Those are not validated individual exit predictions or measured costs/savings. Do not use them for employee decisions. Compare like-for-like groups (role, market, pay and cohort) to decide what to investigate next.

## SQL Server and Power BI

The SQL explores the raw `employee` table and builds an employee fact view plus job, employee, performance/status and location dimensions. It expects an imported CSV and a SQL Server client that processes `GO` batch separators. Each view has a separate batch; the final check compares row and distinct employee counts before and after the joins. The report screenshots below are the original saved views; their legacy wording has not been changed.

## Report screenshots

### Workforce overview
![Workforce overview](screenshots/1.png)

### Workforce status analysis
![Workforce status analysis](screenshots/2.png)

### Salary and performance
![Salary and performance](screenshots/3.png)

### Cohort detail
![Cohort detail](screenshots/4.png)

### Star schema
![Star schema](screenshots/5.png)

## Next step

Check comparable onboarding cohorts. Obtain dated status histories and agree on a voluntary-exit definition before testing an intervention or estimating any cost.
