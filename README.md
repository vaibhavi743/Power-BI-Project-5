# Power-BI-Project-5
## 📊 Project Overview
This Power BI project presents an interactive sales and dealer performance dashboard. It brings together revenue, profit, target achievement, product performance, regional results, dealer activity, and business trends in a single report.

The report is designed to help users monitor key business KPIs, compare performance across regions and products, and understand changes over time.

## 🎯 Project Objectives
- Monitor total revenue, total profit, profit margin, and order volume.
- Track revenue and profit performance against business targets.
- Compare performance across regions, zones, states, and cities.
- Identify high-performing product categories and products.
- Evaluate dealer contribution, dealer types, and dealer visits.
- Review monthly, year-to-date (YTD), and year-over-year (YoY) trends.

## 📄 Dashboard Pages

### 1. Overview
A high-level summary of overall business performance.

**Key elements:**
- Total Revenue
- Total Profit
- Profit Margin %
- Total Orders
- Target Achievement %
- Monthly Revenue vs Revenue Target
- Revenue by Product Category
- Revenue by Region
- Category-wise performance summary

### 2. Regional Performance
Compares business performance across geographical areas.

**Key elements:**
- Revenue, Profit, Profit Margin %, and Orders
- Target Achievement %
- Revenue by Region
- Revenue by State
- Regional revenue compared with target
- Regional map visual

### 3. Product Analytics
Explores product and category-level sales and profitability.

**Key elements:**
- Total Revenue
- Total Profit
- Profit Margin %
- Total Products
- Average Inventory Turnover
- Revenue by Product
- Profit by Product
- Average Inventory Turnover by Category
- Category-wise profitability
- Product performance table
- Revenue and profit comparison by product

### 4. Dealer Performance
Evaluates dealer contribution and activity.

**Key elements:**
- Total Dealer Revenue
- Total Profit
- Total Dealers
- Average Revenue per Dealer
- Average Order Value
- Total Orders
- Revenue by Dealer Type
- Dealer Type Distribution
- Dealer revenue and profit comparison
- Revenue per Dealer
- Dealer Visits Trend
- Dealer location and city-wise revenue

### 5. Trends & Forecasting
Highlights time-based performance and business trends.

**Key elements:**
- YTD Revenue
- YTD Profit
- Profit Margin %
- Total Orders
- YoY Profit Growth %
- YoY Revenue Growth %
- Monthly Revenue and YoY Revenue Growth
- Monthly Profit and YTD Profit Growth
- YTD Revenue trend
- Revenue trend
- Revenue Growth trend
- Revenue Target and Average Inventory summary


## 📈 Key Measures / KPIs
The report includes measures such as:
- Total Revenue
- Total Profit
- Profit Margin %
- Total Orders
- Revenue Target
- Target Achievement %
- Profit Target Achievement %
- Revenue Growth %
- YoY Revenue Growth %
- YoY Profit Growth %
- YTD Revenue
- YTD Profit
- YTD Profit Growth %
- Total Products
- Average Inventory
- Average Inventory Turnover
- Total Dealer Revenue
- Total Dealer
- Dealer Type Count
- Average Revenue per Dealer
- Revenue per Dealer
- Average Order Value
- Total Dealer Visits

## 🧰 Tools & Technologies
- Microsoft Power BI Desktop
- Power Query for data preparation and transformation
- DAX for calculated measures and KPIs
- Data modeling and relationships
- Interactive visuals, slicers, and report filters

## 🗂️ Data Model
The report uses a model containing dimension and fact tables. The fields referenced in the report include:

**Dimension tables**
- `DimDate`
- `DimProduct`
- `DimDealer`
- `DimRegion`

**Fact / supporting tables**
- `FactSales`
- `FactDealerVisits`
- `FactTargets`
- `Metric Table`
- `Measure Table`

The report uses fields such as Date, MonthName, Category, SubCategory, ProductName, Dealer Type, DealerID, Region, Zone, State, City, SalesAmount, RevenueTarget, and VisitType.

## 💡 Business Value
This dashboard helps stakeholders:
- Identify revenue and profit performance at a glance.
- Find regions and products contributing to business results.
- Monitor progress against revenue and profit targets.
- Compare dealer types and individual dealer contribution.
- Review dealer visit activity.
- Track monthly and year-over-year business trends.

## 🚀 How to Use
1. Download or clone this repository.
2. Open `Project 5.pbix` in Microsoft Power BI Desktop.
3. Refresh the data if the source files are available and connected.
4. Use the slicers on each page to filter the report.
5. Select chart elements to cross-filter related visuals.

## 📌 Project File
- `Project 5.pbix` – Power BI report containing the five dashboard pages.

## 👩‍💻 Author
**Vaibhavi Khokhani**

---
⭐ If you find this project useful, feel free to explore the dashboard and share your feedback.
