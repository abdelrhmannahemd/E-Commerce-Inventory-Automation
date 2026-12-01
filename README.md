# E-Commerce Inventory Alerts Automation

An automated inventory monitoring workflow built with **n8n, Microsoft SQL Server, JavaScript, Google Sheets, and Gmail**.

The workflow checks inventory levels against reorder thresholds, updates a centralized spreadsheet, and emails an inventory alert summary to the responsible team.

## Project Overview

The goal of this project is to automate inventory monitoring by identifying products whose current stock has reached or fallen below their reorder levels.

The workflow retrieves inventory data from SQL Server, processes and classifies the records, updates a Google Sheets report, and sends an automated email notification.

## Technologies Used

- **n8n** – Workflow automation and orchestration.
- **Microsoft SQL Server** – Inventory data source.
- **JavaScript** – Data processing, duplicate checking, and stock classification.
- **Google Sheets** – Automated inventory reporting.
- **Gmail** – Email notifications and reporting.

## Workflow Architecture

The diagram below summarizes the six-node n8n workflow.

The automation consists of six nodes:

1. Schedule Trigger
2. Microsoft SQL
3. Code in JavaScript
4. Append or Update Row in Sheet
5. Code in JavaScript1
6. Send a Message (Gmail)

![n8n Inventory Automation Workflow](images/workflow.svg)

## Workflow Explanation

### 1. Schedule Trigger

Starts the workflow automatically according to a configured schedule, so inventory levels can be monitored without manual execution.

### 2. Microsoft SQL Server

Connects to SQL Server and retrieves inventory records from the `FactInventory` table.

The SQL query:
- Retrieves inventory details, including inventory number, product number, warehouse number, current stock, and reorder level.
- Calculates stock shortage as `ReorderLevel - CurrentStock`.
- Filters records where `CurrentStock <= ReorderLevel`.
- Sorts the results by stock shortage in descending order.

### 3. Code in JavaScript

Processes the SQL query results before sending them to Google Sheets.

Main operations:
- Checks for duplicate inventory records using `InventoryNum`.
- Converts numeric values to JavaScript `Number` values.
- Classifies records into:
  - **Out of Stock:** Current stock is zero or less.
  - **Low Stock:** Current stock is greater than zero and has reached or fallen below the reorder level.
- Adds the inventory check timestamp using Cairo time.

### 4. Append or Update Row in Google Sheets

Sends the processed inventory records to Google Sheets.

The node uses `InventoryNum` as the matching column:
- Updates an existing row when the inventory record is already present.
- Appends a new row when no matching record exists.

This keeps the report current without creating duplicate rows for the same inventory record.

### 5. Code in JavaScript1

Prepares the inventory summary used in the email notification.

It:
- Counts all inventory records requiring attention.
- Calculates the Out of Stock and Low Stock counts.
- Calculates total stock shortage.
- Collects details for Out of Stock products.
- Prepares the Google Sheets report link.

### 6. Gmail Notification

Sends an automated email containing:
- Total items requiring attention.
- Out of Stock count.
- Low Stock count.
- Out of Stock product details.
- A link to the complete Google Sheets report.

The following visual summarizes the captured email report layout and its reported figures.

![Automated Gmail Inventory Report](images/gmail-report.svg)

## Test Execution Results

The following figures are from the captured test execution email report.

| Metric | Result |
|---|---:|
| Total Items Requiring Attention | 1,880 |
| Out of Stock Items | 1 |
| Low Stock Items | 1,879 |

### Out of Stock Product Example

| Field | Value |
|---|---:|
| Product Number | 1274 |
| Warehouse Number | 15 |
| Current Stock | 0 |
| Reorder Level | 128 |
| Stock Shortage | 128 |

## Project Outcome

This project demonstrates how workflow automation can connect a SQL Server database with reporting and email services.

It automates inventory checks, updates the reporting sheet, and sends stock alerts to help the responsible team monitor inventory and identify products that may need replenishment.

## Repository Structure

```text
E-Commerce-Inventory-Automation/
├── README.md
└── images/
    ├── workflow.svg
    └── gmail-report.svg
```

---

**Note:** This repository documents the workflow and its captured test results. Database credentials, API keys, and other sensitive connection details should never be committed to source control.
