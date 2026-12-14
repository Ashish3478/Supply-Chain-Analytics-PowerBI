# Supply Chain Analytics Dashboard | Power BI

## Project Overview

This project analyzes supply chain operations using Power BI to identify business insights related to sales performance, inventory management, delivery efficiency, and supplier performance.

The dashboard helps understand revenue trends, product performance, warehouse stock availability, reorder requirements, delivery performance, and supplier ratings.

## Business Objectives

- Analyze total revenue, orders, quantity sold, and gross profit.
- Identify top-performing products and customer regions.
- Monitor inventory levels across warehouses.
- Identify products requiring stock replenishment.
- Evaluate on-time delivery performance.
- Compare supplier ratings and performance.

## Tools & Technologies

- **Power BI:** Dashboard development and visualization.
- **Power Query:** Data cleaning and transformation.
- **DAX:** KPI and business measure calculations.
- **Microsoft Excel:** Data inspection and validation.
- **CSV:** Dataset format.

## Dataset

The project uses five CSV datasets:

1. Orders
2. Products
3. Suppliers
4. Warehouses
5. Inventory

**Note:** The datasets are synthetic practice data created for this portfolio project. They do not represent an actual company's operations.

## Project Workflow

1. Imported five CSV datasets into Power BI.
2. Inspected data structure, quality, and distributions.
3. Cleaned missing values, duplicates, and inconsistent text.
4. Created relationships using a star-schema-style data model.
5. Created a DateTable and DAX measures.
6. Designed four interactive dashboard pages.
7. Added synchronized slicers and tested visual interactions.

## Dashboard Pages

### 1. Executive Overview

- Total Revenue
- Total Orders
- Gross Profit
- On-Time Delivery %
- Total Stock Available
- Monthly Revenue Trend
- Revenue by Product Category
- Orders by Customer Region

### 2. Sales Analysis

- Top 10 Products by Revenue
- Revenue by Customer Region
- Revenue by Shipping Mode
- Quantity Sold by Product Category

### 3. Inventory Analysis

- Stock Available by Warehouse
- Inventory Stock Value by Category
- Low Stock Records by Product
- Reorder Required by Warehouse

### 4. Delivery & Supplier Analysis

- On-Time Delivery % by Shipping Mode
- Orders by Order Status
- Average Delivery Days by Shipping Mode
- Average Rating by Supplier

## Key DAX Measures

- Total Revenue
- Total Orders
- Gross Profit
- Net Profit After Shipping
- Profit Margin %
- On-Time Delivery %
- Average Delivery Days
- Total Stock Available
- Low Stock Records
- Reorder Required
- Inventory Stock Value
- Average Supplier Rating

## Project Structure

```text
Supply_Chain_Analytics_Project/
│
├── Dataset/
├── PowerBI/
├── Screenshots/
└── README.md
```

## Skills Demonstrated

- Data Cleaning
- Data Transformation
- Data Modeling
- DAX Calculations
- KPI Development
- Data Visualization
- Business Analysis
- Dashboard Design
- Supply Chain Analytics

## Conclusion

This project demonstrates an end-to-end Power BI analytics workflow, transforming raw supply chain datasets into interactive dashboards that support data-driven business decisions.
