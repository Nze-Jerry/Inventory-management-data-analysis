# Inventory Management & Stock Risk Analysis

**MySQL | Microsoft Excel | Power BI | Inventory Analytics**

Which items need replenishment first? I combined MySQL stock checks, an Excel inventory workbook and a Power BI report to flag shortages and expiry risks.

[SQL script](inventory_management.sql) · [Excel workbook](inventory_management_project.xlsm) · [Power BI report](Inventory%20Analysis.pbix)

## Dashboard preview

![Power BI inventory overview](PowerBi%20OverView.jpg)

![Excel inventory management system](Excel%20System.jpg)

## Business problem

Inventory managers need to identify stock shortages, prioritise replenishment, monitor slow-moving stock and understand where inventory value is concentrated. This project simulates that workflow with a database, spreadsheet management system and interactive reporting.

## Analytical workflow

| Stage | Tools | Outputs |
| --- | --- | --- |
| Data preparation and validation | MySQL | Table schema, import checks, missing-field checks |
| Inventory management | Excel | Stock-in/out tracking, balances, reorder alerts, KPI dashboard |
| Business intelligence | Power BI | Inventory overview and operational detail |

## Metrics and analytical techniques

- **Stock:** total quantity, inventory value, reorder requirements and stock risk.
- **Product performance:** sales volume, turnover, top products and slow-moving high-value stock.
- **Supplier and category analysis:** product counts, inventory value and turnover by category.
- **Excel:** SUMIF, COUNTIF, INDEX/MATCH and conditional formatting.
- **SQL:** aggregations, GROUP BY, threshold filtering, date functions and a reporting view.

## Business recommendations

- Prioritise replenishment where stock quantity is below the reorder level.
- Review low-turnover, high-value inventory before committing additional purchasing budget.
- Investigate negative balances and missing critical fields before relying on reports.
- Monitor supplier and category concentration alongside inventory availability.

These are decision-support recommendations, not measured business outcomes.

## Project files

| File | Description |
| --- | --- |
| [inventory_management.sql](inventory_management.sql) | MySQL schema, validation queries, KPIs, risk analysis and reporting view |
| [inventory_management_project.xlsm](inventory_management_project.xlsm) | Macro-enabled Excel inventory management system |
| [Inventory Analysis.pbix](Inventory%20Analysis.pbix) | Power BI report |
| [Excel demonstration](Excel%20demo.mp4) | Spreadsheet workflow video |
| [MySQL demonstration](MySql%20Demo.mp4) | SQL workflow video |
| [Power BI operational detail](PowerBi%20operation%20table.jpg) | Detailed report preview |

## How to explore

1. Review the screenshots and demonstration videos directly in the repository.
2. Download the Excel workbook and Power BI report to inspect them in compatible desktop applications. Only enable macros after reviewing and trusting the file.
3. Read the SQL script in MySQL Workbench. The script creates a database and table; use a separate test environment and import an appropriate inventory dataset before executing analytical queries.

## Limitations

- A standalone raw inventory dataset is not included in the repository root.
- The SQL expiry-risk query uses a fixed reference date of 2025-01-01; update the date for a new reporting period.
- The SQL product count counts rows; confirm that each row represents one product before interpreting it as a distinct product count.
- Duplicate removal and full data-cleaning history are not documented in the supplied SQL script.
- This is a portfolio simulation, not a live inventory deployment.

## Author

**Jerry Patrick — Data Analyst**

[GitHub portfolio](https://github.com/Nze-Jerry) · Excel · MySQL · Power BI

See [LICENSE](LICENSE) for the repository's existing license.
