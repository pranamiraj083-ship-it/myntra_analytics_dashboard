# Myntra Sales & Product Analytics Dashboard

<p align="center">
  <strong>Turning e-commerce order data into clear, actionable business insights.</strong>
</p>

<p align="center">
  <img src="assets/sales-overview.png" alt="Myntra Sales Overview dashboard" width="850">
</p>

## Project Overview

The **Myntra Sales & Product Analytics Dashboard** is an interactive Power BI project designed to explore e-commerce sales performance, order trends, product categories, brand contribution, and inventory distribution.

The report is organized into two analysis pages:

- **Sales Overview** — a high-level view of sales performance, order volume, category trends, brand performance, and city-tier contribution.
- **Product Analysis** — a product-focused view of revenue, orders, category mix, order status, size-wise inventory, and brand-level performance.

The dashboard uses a dark navy and gold visual theme to create a consistent, polished report experience.

## Dashboard Pages

### 1. Sales Overview



<p align="center">
  <img src="assets/sales-overview.png" alt="Sales Overview page" width="850">
</p>

This page provides a snapshot of overall business performance.

**Key visuals and insights areas**
- KPI cards for **Total Orders** and **Total Revenue**
- Order distribution across product categories
- Brand performance comparison
- Order contribution by city tier
- Interactive slicers for city tier, category, brand, and date hierarchy

### 2. Product Analysis

<p align="center">
  <img src="screenshot/Screenshot 2026-12-10 110158.png" alt="Product Analysis page" width="850">
</p>

This page focuses on product and operational performance.

**Key visuals and insights areas**
- Product-level table with brand, category, revenue, and order information
- Product count by category
- Order status distribution
- Size-wise inventory analysis
- Revenue by city tier
- Brand-wise revenue and category comparison

## Dataset Information

The project includes six CSV datasets. Their structures were inspected for this README.

| Dataset | Rows | Purpose |
|---|---:|---|
| `myntra_orders_master.csv` | 180,000 | Main order-level dataset |
| `myntra_festive_orders.csv` | 45,000 | Festive-season order data |
| `myntra_summer_orders.csv` | 45,000 | Summer-season order data |
| `myntra_winter_orders.csv` | 45,000 | Winter-season order data |
| `myntra_product_catalog.csv` | 2,500 | Product, brand, category, base price, size inventory, and season details |
| `myntra_web_catalog.csv` | 2,500 | Product ratings and review-count information |

### Main order fields

The order datasets contain fields such as:

`Order_ID`, `SKU`, `Brand_Name`, `Product_Name`, `Category`, `Gender`, `Order_Date`, `Delivered_Date`, `City`, `City_Tier`, `Order_Status`, `Return_Flag`, `Quantity`, `Selling_Price`, `Gross_Merchandise_Value`, `Discount`, `Net_Revenue`, and `Payment_Mode`.

### Product and web catalog fields

- **Product catalog:** SKU, brand, gender, category, product name, base price, XS/S/M/L/XL inventory, and season.
- **Web catalog:** SKU, product name, brand, category, web rating, and review count.

## Tools & Technologies

- **Microsoft Power BI** — report building, interactive visuals, filters, and dashboard navigation
- **Power Query** — data import, inspection, and preparation
- **DAX** — calculations and KPI measures
- **CSV** — source datasets

## Analytical Focus

The report is designed to help explore questions such as:

1. How many orders and how much revenue does the business generate?
2. Which product categories contribute most to order volume?
3. How do brands compare in performance?
4. How are orders distributed across city tiers?
5. What is the distribution of orders across statuses?
6. Which sizes have higher or lower inventory?
7. How does product performance vary by category and brand?

## How to Use the Project

1. Download or clone this repository.
2. Open the `.pbix` report in **Microsoft Power BI Desktop**.
3. If Power BI asks for the source files, update the file paths to the CSV files included in the repository.
4. Select **Refresh** to load the data.
5. Use the slicers and page navigation buttons to explore the report.

> **Note:** The screenshots in this README show the report design. To refresh the report successfully, keep the CSV files available and reconnect the source paths if they differ from the original development computer.

## Repository Structure

```text
Myntra-Sales-Product-Analytics/
│
├── README.md
├── Myntra_Sales_Analysis.pbix
│
├── assets/
│   ├── sales-overview.png
│   └── product-analysis.png
│
└── data/
    ├── myntra_orders_master.csv
    ├── myntra_festive_orders.csv
    ├── myntra_summer_orders.csv
    ├── myntra_winter_orders.csv
    ├── myntra_product_catalog.csv
    └── myntra_web_catalog.csv
```

*The structure above is a suggested repository layout. Keep the filenames and folders consistent with the paths configured in your Power BI report.*

## Project Highlights

- Two-page interactive Power BI report
- Sales and product-level analysis in one solution
- Multiple datasets covering orders, products, seasons, and web ratings
- KPI-focused layout with category, brand, status, inventory, and city-tier visuals
- Consistent dark navy and gold dashboard styling

## Author

**Pranami Rajkumar**

- GitHub: [@pranamiraj083-ship-it](https://github.com/pranamiraj083-ship-it)

---

<p align="center">
  <strong>Thank you for visiting this project!</strong><br>
  Exploring data. Discovering patterns. Supporting better decisions.
</p>
