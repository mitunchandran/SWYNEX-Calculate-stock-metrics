# SWYNEX-Calculate-stock-metrics
# SWYNEX Task 2 – SKU-Level Stock Metrics & Inventory Dashboard

## Project Overview
This project focuses on analyzing inventory performance and calculating SKU-level and portfolio-level stock metrics using Google Sheets. It was developed as part of the SWYNEX Supply Chain Operations Internship.

The analysis evaluates demand patterns, on-hand inventory, supplier lead times, unit costs, inventory turnover, and days of inventory coverage across 8 SKUs over a 40-week planning horizon.

## Objectives
- Calculate SKU-level inventory and demand metrics.
- Analyze inventory turnover and days of coverage.
- Identify highest and lowest-performing SKUs.
- Develop an executive inventory dashboard.
- Validate calculations using automated formula-based tests.
- Document assumptions, methodology, and limitations.

## Workbook Structure
1. **Task2_Raw_Data** – Original inventory and demand dataset.
2. **Stock_Metrics** – SKU-level stock calculations.
3. **Stock_Summary** – Executive dashboard with KPIs and charts.
4. **Validation_Tests** – Automated calculation and data-quality checks.
5. **Assumptions** – Business rules, methodology, and limitations.
6. **README** – Project documentation and reproduction instructions.

## Key Results
- SKUs analyzed: 8
- Planning horizon: 40 weeks
- Observed records: 160
- Total demand: 2,618 units
- Average on-hand inventory: 483.75 units
- Overall inventory turnover: 5.41
- Overall days of coverage: 25.87 days
- Validation tests: 7/7 PASS

## Tools & Techniques
- Google Sheets
- COUNTIF, SUMIF, AVERAGEIF
- MINIFS and MAXIFS
- INDEX and MATCH
- IFERROR
- Conditional formatting
- KPI dashboards and data visualization

## Methodology
Each SKU is evaluated using its 20 observed active demand weeks. Missing weeks are not treated as zero-demand observations.

Inventory turnover is calculated as:

Inventory Turnover = Total Demand / Average On-Hand Inventory

Days of Coverage is calculated as:

Days of Coverage = Average On-Hand Inventory / Average Daily Demand

A seven-day week is assumed for daily demand conversion.

## Validation & Quality Assurance
Seven automated validation tests (TC01–TC07) were implemented to verify:
- Record integrity and total demand.
- Missing-input handling.
- Negative demand and inventory constraints.
- SKU coverage.
- Positive lead times and unit costs.
- Inventory turnover consistency.
- Days of coverage consistency.

All seven validation tests passed successfully.

## Limitations
- No seasonal demand adjustments.
- Safety stock targets are not included.
- Backorders and stockout records are unavailable.
- Missing demand weeks are excluded rather than imputed.

## Outcome
Successfully developed a structured inventory analytics workbook with SKU-level metrics, an executive dashboard, and automated validation checks to support data-driven inventory planning and supply chain decision-making.

**Project:** SWYNEX Supply Chain Operations Internship – Task 2  
**Focus:** Inventory Analytics | Stock Metrics | Supply Chain Operations
