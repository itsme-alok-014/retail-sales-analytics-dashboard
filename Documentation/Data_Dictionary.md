# Data Dictionary

## Overview

This document describes the datasets used in the **Retail Sales Analytics Dashboard** project. The data is organized into two related tables containing order information and transaction details.

---

# Dataset 1: Orders.csv

This table stores order-level information.

| Column Name | Description |
|-------------|-------------|
| Order ID | Unique identifier for each order |
| Order Date | Date when the order was placed |
| Customer Name | Name of the customer |
| State | State where the order was delivered |
| City | Customer city (if available) |

---

# Dataset 2: Details.csv

This table stores transaction-level details.

| Column Name | Description |
|-------------|-------------|
| Order ID | Links each transaction to an order |
| Amount | Total sales amount |
| Profit | Profit earned from the transaction |
| Quantity | Number of products sold |
| Category | Product category |
| Sub-Category | Product sub-category |
| Payment Mode | Payment method used by the customer |

---

# Data Relationship

The two datasets are connected using:

**Primary Key**

- Order ID (Orders)

**Foreign Key**

- Order ID (Details)

Relationship Type:

- One-to-Many

---

# Data Types

| Data Type | Examples |
|-----------|----------|
| Text | Customer Name, Category, State |
| Numeric | Amount, Profit, Quantity |
| Date | Order Date |

---

# Data Quality Checks

The following checks were performed before building the dashboard:

- Verified data types
- Checked missing values
- Removed unnecessary fields
- Validated table relationships
- Confirmed data consistency

---

# Dashboard Metrics Derived from Data

The dataset is used to calculate:

- Total Sales Amount
- Total Profit
- Total Quantity Sold
- Average Order Value (AOV)
- Monthly Profit
- Category-wise Sales
- Customer-wise Sales
- Payment Mode Distribution
- Profit by Sub-Category

---

# Notes

This dataset is intended for educational and portfolio purposes. It has been transformed into an interactive Business Intelligence solution using Microsoft Power BI.