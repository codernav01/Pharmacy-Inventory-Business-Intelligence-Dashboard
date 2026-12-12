<div align="center">

# Pharmacy Inventory & Business Intelligence Dashboard

### Inventory Analytics • Sales Intelligence • Customer Analytics • Business Intelligence

An interactive Power BI reporting project focused on pharmacy operations, with report modules for executive monitoring, sales and customer analysis, inventory and expiry monitoring, and stock availability.

[![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)](https://powerbi.microsoft.com/)
[![Microsoft Excel](https://img.shields.io/badge/Microsoft_Excel-217346?style=for-the-badge&logo=microsoft-excel&logoColor=white)](https://www.microsoft.com/microsoft-365/excel)
[![DAX](https://img.shields.io/badge/DAX-02569B?style=for-the-badge)](https://learn.microsoft.com/power-bi/)
[![Power Query](https://img.shields.io/badge/Power_Query-742774?style=for-the-badge)](https://learn.microsoft.com/power-query/)

</div>

---

## Dashboard Preview

> **Repository setup note:** Add your exported dashboard screenshots to the `images/` folder and update the image paths below to match the exact filenames.

<p align="center">
  <img src="images/dashboard_overview.png" alt="Pharmacy BI dashboard overview" width="100%">
</p>

---

## Project Overview

This repository contains a Power BI dashboard project for exploring pharmacy business performance and operational monitoring. The report is organized into four modules:

1. Executive Analysis
2. Sales & Customer Analysis
3. Inventory & Expiry Monitoring
4. Low Stock & Out-of-Stock Monitoring

The objective is to bring key business indicators into an interactive reporting experience so users can explore performance, identify operational exceptions, and investigate areas that may require attention.

## Business Context

Pharmacy operations involve more than tracking medicine prices. Business teams may need visibility into sales performance, customer activity, medicine availability, expiry exposure, and replenishment needs. When these areas are reviewed separately, it can be harder to understand the overall operating picture.

This dashboard groups these analytical topics into a single report. The actual reliability of each KPI depends on the source tables, model relationships, and measure definitions used in the PBIX file.

## Dashboard Modules

### 1. Executive Analysis

<p align="center">
  <img src="images/executive_analysis.png" alt="Executive Analysis page" width="100%">
</p>

The executive page is structured around high-level business indicators and performance views, including configured measures for revenue, customers, transactions, profit margin, and profit, alongside sales trends and category, medicine, and manufacturer breakdowns.

### 2. Sales & Customer Analysis

<p align="center">
  <img src="images/sales_customer_analysis.png" alt="Sales and Customer Analysis page" width="100%">
</p>

This page is designed to explore customer and sales patterns. Its configured views include average bill value, customer-level revenue, medicine-level profit, sales by day and time slot, and top or frequent customer analysis.

### 3. Inventory & Expiry Monitoring

<p align="center">
  <img src="images/inventory_expiry.png" alt="Inventory and Expiry Monitoring page" width="100%">
</p>

This page focuses on stock and expiry-related monitoring. Configured indicators include expired medicines, medicines expiring within selected time windows, inventory loss, potential revenue at risk, and medicine/category-level expiry views.

### 4. Low Stock & Out-of-Stock Monitoring

<p align="center">
  <img src="images/low_stock_analysis.png" alt="Low Stock and Out-of-Stock Analysis page" width="100%">
</p>

This page is intended to highlight medicines that may require replenishment. Its configured views include low-stock count, out-of-stock medicines, reorder-level information, medicine-level stock availability, and stock-status analysis.

---

## Dataset

The repository's supplied source workbook is:

`chemist dataset.xlsx`

The workbook contains medicine master-data fields such as:

| Field | Description |
|---|---|
| `id` | Medicine identifier |
| `name` | Medicine name |
| `price(₹)` | Listed medicine price |
| `Is_discontinued` | Discontinuation indicator |
| `manufacturer_name` | Manufacturer name |
| `type` | Medicine type/category |
| `pack_size_label` | Pack-size label |
| `short_composition1` | Primary composition |
| `short_composition2` | Secondary composition |

**Data-scope limitation:** These medicine master-data fields alone do not establish transaction-level revenue, customer behaviour, payment methods, store locations, inventory quantities, reorder thresholds, or expiry dates. Any such analysis in the PBIX requires additional source tables or separately documented data-generation logic. Do not interpret the dashboard's configured metrics as validated outputs from the medicine workbook alone.

## KPI and Analysis Areas

The report is configured to cover the following analysis areas:

| Area | Examples of configured indicators/views |
|---|---|
| Executive performance | Revenue, profit, profit margin, customers, transactions |
| Sales analysis | Average bill value, sales trends, medicine and category breakdowns |
| Customer analysis | Customer revenue, top customers, frequent customers |
| Expiry monitoring | Expired medicines, upcoming expiry windows, inventory loss |
| Stock monitoring | Low stock, out-of-stock medicines, reorder levels |

KPI values should be treated as report outputs pending validation against the PBIX data model and source records. No numeric business result is presented here as independently verified.

## Tools & Technologies

| Category | Technology |
|---|---|
| Business Intelligence | Microsoft Power BI |
| Source workbook | Microsoft Excel |
| Data transformation | Power Query |
| Calculations and measures | DAX |
| Reporting | Power BI visuals and interactive filters |

## Skills Demonstrated

- Business intelligence reporting
- KPI selection and report organization
- Sales and customer analysis design
- Inventory and expiry monitoring design
- Data visualization
- Power Query and DAX concepts
- Business-focused dashboard structuring

## Repository Structure

The suggested repository layout is:

```text
Pharmacy-Inventory-Business-Intelligence-Dashboard/
│
├── dashboard/
│   └── Pharmacy_Inventory_Business_Intelligence_Dashboard.pbix
│
├── data/
│   └── chemist dataset.xlsx
│
├── images/
│   ├── dashboard_overview.png
│   ├── executive_analysis.png
│   ├── sales_customer_analysis.png
│   ├── inventory_expiry.png
│   └── low_stock_analysis.png
│
└── README.md
```

Update the filenames in this document if your uploaded files use different names. Avoid committing confidential, personal, or restricted data to a public repository.

## How to View the Project

1. Open the PBIX file from the `dashboard/` folder.
2. Open it using Microsoft Power BI Desktop.
3. Refresh the data only after confirming that the source files and file paths are correctly configured.
4. Use the report filters and page navigation to explore the available views.

## Validation & Future Improvements

Before treating the report as a production-ready business intelligence solution, validate:

- Source tables behind each report page.
- Relationships, cardinality, and filter direction in the data model.
- DAX measure definitions and aggregation logic.
- KPI totals against independently calculated source-data results.
- Date, expiry, stock, and transaction fields against their source systems.
- Slicer interactions and cross-filter behaviour.
- Handling of missing values, duplicate records, and invalid prices.

Potential next improvements include documenting the data model, adding a data dictionary, publishing validated KPI definitions, recording business assumptions, and including refresh instructions.

## Author

**Navjot Singh**

GitHub: [@codernav01](https://github.com/codernav01)

Project repository: [Pharmacy Inventory Business Intelligence Dashboard](https://github.com/codernav01/Pharmacy-Inventory-Business-Intelligence-Dashboard)

---

<div align="center">

**Pharmacy Inventory & Business Intelligence Dashboard**

Built with Microsoft Power BI

</div>
