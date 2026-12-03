# E-Commerce Inventory Alerts Automation | n8n, SQL Server & Google Sheets

## 1. Project Overview

An automated inventory monitoring workflow built with **n8n, Microsoft SQL Server, JavaScript, Google Sheets, and Gmail**. The workflow checks stock levels against reorder thresholds, updates a centralized report, and emails an inventory alert summary to the responsible team.

## 2. Business Problem

Manually monitoring inventory across products and warehouses can make it difficult to identify stock shortages on time, maintain an up-to-date report, and notify the responsible team consistently.

## 3. Project Objectives

- Monitor inventory levels automatically on a configured schedule.
- Identify products at or below their reorder levels.
- Classify inventory records into Out of Stock and Low Stock.
- Keep a centralized Google Sheets report updated without duplicate inventory rows.
- Send an email summary with the items requiring attention.

## 4. Tools & Technologies

- **n8n** – Workflow automation and orchestration.
- **Microsoft SQL Server** – Inventory data source.
- **JavaScript** – Data processing, duplicate checking, and stock classification.
- **Google Sheets** – Automated inventory reporting.
- **Gmail** – Email notifications.

## 5. Data Preparation & Processing

The workflow retrieves inventory records from the SQL Server `FactInventory` table. The SQL query selects inventory number, product number, warehouse number, current stock, and reorder level; calculates stock shortage as `ReorderLevel - CurrentStock`; filters records where `CurrentStock <= ReorderLevel`; and sorts by stock shortage in descending order.

JavaScript processing then:
- Checks for duplicate records using `InventoryNum`.
- Converts numeric values to JavaScript Number values.
- Classifies records as **Out of Stock** when current stock is zero or less, and **Low Stock** when stock is above zero but at or below the reorder level.
- Adds the inventory check timestamp using Cairo time.

## 6. Workflow Architecture & Features

The workflow contains six nodes:

1. **Schedule Trigger** – Starts inventory monitoring automatically.
2. **Microsoft SQL** – Retrieves inventory records requiring attention.
3. **Code in JavaScript** – Validates, deduplicates, and classifies records.
4. **Append or Update Row in Google Sheets** – Matches by `InventoryNum`, updates existing rows, and appends new ones.
5. **Code in JavaScript1** – Prepares summary counts, total stock shortage, out-of-stock product details, and the report link.
6. **Send a Message (Gmail)** – Emails the inventory summary and Google Sheets report link.

## 7. Key Outputs & Test Results

The following figures are from the captured test execution email report.

| Metric | Result |
|---|---:|
| Total Items Requiring Attention | 1,880 |
| Out of Stock Items | 1 |
| Low Stock Items | 1,879 |

### Out-of-Stock Product Example

| Field | Value |
|---|---:|
| Product Number | 1274 |
| Warehouse Number | 15 |
| Current Stock | 0 |
| Reorder Level | 128 |
| Stock Shortage | 128 |

## 8. Key Workflow Outcomes

- Inventory records at or below reorder level are identified automatically.
- Existing spreadsheet rows are updated using the inventory number as the matching key.
- The email report summarizes the total items requiring attention and separates Out of Stock from Low Stock.
- The notification includes details of Out of Stock products and a link to the complete report.

## 9. Skills Demonstrated

- Workflow Automation with n8n
- SQL Server Data Retrieval
- JavaScript Data Processing
- Duplicate Record Handling
- Conditional Logic & Stock Classification
- Google Sheets Integration
- Gmail Notifications
- Scheduled Automation
