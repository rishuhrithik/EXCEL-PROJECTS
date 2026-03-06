# Workforce & Sales Intelligence Dashboard – Excel Project

This project is an Excel-based Workforce & Sales Intelligence Dashboard built on top of a small Amazon-style sales dataset (100 transactions). It focuses on turning raw sales records into an interactive dashboard using Pivot Tables, XLOOKUP, calculated fields, and KPIs to support business decisions. 

## Project Objective

The goal of this mini project is to step into the role of a Business/Reporting Analyst at a retail tech company and transform raw Amazon sales data into a dynamic Excel dashboard. The dashboard helps management understand product performance, regional trends, customer behavior, and delivery efficiency. 

## Dataset Overview

- Source: Simulated Amazon Retail Partners sales dump.  
- Size: 100 sales transactions.  
- Key fields: Order Date, Delivery Date, Cancel Date, Region, Product Category, Payment Method, Delivery Status, Customer ID, Sales Amount, and related attributes.

The dataset includes multiple regions, products, and customer profiles, allowing analysis of revenue, cancellations, and delivery performance. 
## Steps Performed

### 1. Data Cleaning & Pre-processing

- Ensured all date columns (Order Date, Delivery Date, Cancel Date) are correctly stored in date format.  
- Removed extra spaces and blanks to avoid mismatches and errors.  
- Standardized categorical fields such as Region, Payment Method, and Delivery Status.  
- Identified and tagged cancelled orders using a combination of Cancel Date and Delivery Status. 

### 2. Pivot Table Analysis

Built multiple Pivot Tables to summarize key metrics: 

- Total Sales Amount by Region and Product Category.  
- Count of Orders by Delivery Status (Delivered, Cancelled, etc.).  
- Average Delivery Time calculated as Delivery Date − Order Date.  
- Filters added for Payment Method and Product Category to enable flexible analysis.  

### 3. XLOOKUP and Calculated Columns

Used Excel formulas to enrich and classify the data: 

- Applied **XLOOKUP** to match Customer ID with Customer Name from a separate Customer Master sheet (simulated).  
- Created a new **Delivery Performance** column using a formula like:  
  - Fast if delivery time ≤ 2 days, otherwise Slow.  
- Wrapped lookups and calculations with **IFERROR** to handle missing delivery dates and avoid error values, especially for cancelled orders.  

### 4. KPI Metrics & Advanced Reporting

Designed additional metrics and calculations to support management decisions: 

- Cancellation Rate by Region = Cancelled Orders / Total Orders.  
- Calculated Field in Pivot: **Effective Sales** (Sales Amount for delivered orders only).  
- KPI Cards created for:
  - Total Revenue.  
  - Percentage of Fast Deliveries.  
  - Top 3 Performing Regions.  
  - Highest-Selling Product.  

### 5. Final Dashboard Design

Assembled an interactive Workforce & Sales Intelligence Dashboard in Excel using: 

- Pivot Charts and Slicers to filter by Region, Payment Method, and Delivery Status.  
- Conditional Formatting to highlight high-performing regions or products.  
- Date grouping on Order Date to filter and view sales by Month.  
- Recommended layout:
  - Left panel: Filters (Slicers).  
  - Center: Pivot Charts and visualizations.  
  - Right panel: KPI and summary cards.  

## Key Questions Answered

The dashboard is designed to help answer questions such as: 

- Which product category generates the most revenue?  
- Which region has the highest order cancellation rate?  
- How many orders were delivered within 2 days (Fast deliveries)?  
- How does XLOOKUP simplify cross-sheet analysis for customer information?  
- What recommendations can improve delivery performance and reduce cancellations?  

---

This project demonstrates my ability to clean and structure data in Excel, use XLOOKUP and formulas for enrichment, build Pivot-based summaries, and design an interactive dashboard that delivers clear, actionable insights for business stakeholders. 
