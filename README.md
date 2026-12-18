# OM 620: Tools & Technologies for Business Analytics — Coursework & Assignments

**Repository:** [View full code, SQL, and notebooks in om-620-assignments](https://github.com/smmittman/om-620-assignments)

## Executive Summary

Across *OM 620: Tools & Technologies for Business Analytics* in the Master of Science in Supply Chain Analytics program at California State University San Marcos (CSUSM), coursework spans three assignments covering data cleaning, SQLite querying, Python analysis, and multi-tier safety stock modeling:

1. **Assignment 1** — Data & exploratory notebook
2. **Assignment 2** — Data & exploratory notebook
3. **Assignment 3** — Safety Stock Calculation Project

## 1. Assignment 1
- **Deliverables:** `meta_data.csv`, `transaction_data.csv`, and `assignment_1 2.ipynb`
- **Repository Folder:** [notebooks/](https://github.com/smmittman/om-620-assignments/tree/main/notebooks)

## 2. Assignment 2
- **Deliverables:** `meta_data.csv`, `transaction_data.csv`, and `assignment_2 1.ipynb`
- **Repository Folder:** [notebooks/](https://github.com/smmittman/om-620-assignments/tree/main/notebooks)

## 3. Assignment 3: Safety Stock Calculation Project
- **Deliverables:** `inventory_management.db`, `assignment_3 (7).ipynb`, and SQL queries (`lead_time.sql`, `transaction_data.sql`)
- **Workflow:**
  - Consolidate fragmented purchasing, inventory, and sales tables using SQLite (`UNION ALL`, `LEFT JOIN`) and `pandas`.
  - Compute replenishment lead time and variability (`JULIANDAY()` and `datetime` deltas).
  - Profile demand volatility and shipping/transit delays.
  - Calculate safety stock across 80% (Z = 0.84), 90% (Z = 1.28), and 95% (Z = 1.65) service levels:
    > Safety Stock = Z × √[(L̄ × σ_D²) + (D̄² × σ_L²)]
  - Visualize service-level vs. holding-cost trade-offs with `plotnine`.

## Explore the Code & Deliverables
- **Full Project Repository:** [github.com/smmittman/om-620-assignments](https://github.com/smmittman/om-620-assignments)
- **Raw & Cleaned Datasets:** [data/](https://github.com/smmittman/om-620-assignments/tree/main/data)
- **Python & SQL Notebooks:** [notebooks/](https://github.com/smmittman/om-620-assignments/tree/main/notebooks)
- **Project Milestones:** [projects/](https://github.com/smmittman/om-620-assignments/tree/main/projects)
