# Sales Dashboard of Year 2021–22 (Power BI)

An interactive **Power BI** sales analytics dashboard built to track and analyze computer hardware sales performance across India for FY 2021–22. This project covers the full BI workflow—from data cleaning in **Power Query** and star-schema **Data Modeling** to interactive **KPIs**, **geospatial mapping**, and **filter slicing**.

## Dashboard Preview
![Sales Dashboard 2021–22](images/Screenshot%202026-12-27%20211106.png)

## Data Model (Star Schema)
![Power BI Data Model](images/Screenshot%202026-12-27%20211210.png)

## Data View (Cleaned Dataset)
![Sales Data Table](images/Screenshot%202026-12-27%20210722.jpg)

## Core Workflow & Features
- **Power Query (ETL):** Cleaned, transformed, and shaped raw sales, state, and supervisor datasets into analysis-ready tables with proper data types and calculated columns (`Total_Cost`, `Total_Sales`).
- **Data Modeling (Star Schema):** Connected three tables using one-to-many (`1:*`) relationships:
  - `Sales_Data` (Fact Table — 5,095 rows): Order details, products, categories, brands, quantities, cost, sales, assigned supervisor, and a `Total Profit` measure.
  - `State_list` (Dimension Table): Maps `State_Code` to full `State` names for regional analysis.
  - `Supervisor` (Dimension Table): Stores `Supervisor` names and `Image_URL` for visual filtering.
- **Interactive Filter Slicing:** Left-panel **Supervisors slicer** with profile images that dynamically cross-filters every visual on the report.
- **KPI Summary Cards:** Real-time cards displaying **Total Sales** (`₹15.89M`), **Total Cost** (`12M`), **Total Profit** (`4M`), **Total Quantity** (`2K`), and **Order Count** (`798`).
- **State-Wise Map Visual:** Interactive Bing Maps bubble chart showing **Sum of Sales by State** across India.
- **Brand & Category Breakdown:**
  - **Total Qty Brandwise (Bar Chart):** Unit volume across Samsung, Dell, Intel, Asus, Hynix, Nvidia, Western Digital, Gigabyte, Seagate, MSI, and Acer.
  - **Total Sales by Category (Pie Chart):** Revenue share led by Monitor (23.19%), CPU (19.16%), HDD (14.07%), Graphic Card (12.16%), and SSD (9.91%).

## Tools & Skills Demonstrated
- **Microsoft Power BI Desktop**
- **Power Query** (Data Cleaning & Transformation)
- **Data Modeling** (Star Schema & Relationships)
- **DAX** (Calculated Measures like `Total Profit`)
- **Dashboard Design** (KPI Cards, Map Visuals, Interactive Filter Slicing)

## How to Use
1. Download the `.pbix` file from this repository.
2. Open it in **Power BI Desktop**.
3. Use the **Supervisors** slicer on the left panel to filter KPIs, brand quantities, category shares, and the map visual.
```[cite: 3, 4, 5]
