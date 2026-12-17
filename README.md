# OM 620: Tools & Technologies for Business Analytics — Safety Stock Calculation Project

## Overview
This repository houses the data pipelines, SQLite database queries, and Python analytical notebooks for **OM 620: Tools & Technologies for Business Analytics**. The primary objective of this project is to determine optimal **SKU-level safety stock levels** across varying customer service targets by cleaning raw ERP transaction logs, calculating historical lead-time variability, and evaluating demand uncertainty.

## Repository Structure
* **[data/](https://github.com/smmittman/om-620-assignments/tree/main/data)**: Raw transaction logs, supplier lead-time records, and SKU metadata tables.
* **[notebooks/](https://github.com/smmittman/om-620-assignments/tree/main/notebooks)**: End-to-end Jupyter notebooks (`assignment_3.ipynb` and exploratory data analysis scripts) utilizing `pandas`, `sqlite3`, and `plotnine`.
* **[projects/](https://github.com/smmittman/om-620-assignments/tree/main/projects)**: Project milestones (including Milestone III) and supplemental analytical deliverables.

---

## Analytical Workflow: Turning Questions into Actionable Steps

To calculate accurate safety stock buffers, the core assignment questions were translated into a five-step analytical pipeline:

### Step 1: Data Consolidation & Schema Integration
* **Core Question:** *How can fragmented inventory, purchasing, and sales records be unified into a single source of truth?*
* **Task Execution:** Used SQLite (`UNION ALL` and `LEFT JOIN`) and `pandas` to combine multiple data tables from the `data/` directory into a unified analytical dataset, resolving missing values, standardizing date formats, and validating SKU keys.

### Step 2: Lead-Time Extraction & Variability Modeling
* **Core Question:** *What is the actual replenishment lead time per SKU, and how volatile are supplier deliveries?*
* **Task Execution:** Engineered date-difference calculations (`JULIANDAY()` in SQL and `datetime` deltas in Python) between purchase order placement and warehouse receipt dates to compute average lead time (L̄) and lead-time standard deviation (σ_L).

### Step 3: Demand Profiling & Delay Analysis
* **Core Question:** *How does daily demand fluctuate across manufacturing sites and transportation modes?*
* **Task Execution:** Aggregated historical order volumes to calculate average daily demand (D̄) and demand standard deviation (σ_D), while identifying operational bottlenecks and delivery delays across shipping modes.

### Step 4: Multi-Tier Safety Stock Calculation
* **Core Question:** *How much buffer inventory is required to protect against stockouts at different service levels?*
* **Task Execution:** Applied the combined demand-and-lead-time variability safety stock formula across **80% (Z = 0.84)**, **90% (Z = 1.28)**, and **95% (Z = 1.65)** service-level targets:

  `Safety Stock = Z × √[(L̄ × σ_D²) + (D̄² × σ_L²)]`

### Step 5: Trade-Off Visualization & Inventory Policy Recommendations
* **Core Question:** *What is the holding-cost impact of moving from an 80% to a 95% service level?*
* **Task Execution:** Built comparative visualizations in `plotnine` to illustrate the non-linear jump in required buffer stock at higher service tiers, enabling targeted inventory policies for high-variance SKUs.

---

## Tools & Technologies
* **Languages:** Python, SQL (SQLite)
* **Libraries:** `pandas`, `numpy`, `sqlite3`, `plotnine`
* **Environment:** Jupyter Notebook, Visual Studio Code, GitHub
