# 🛒 E-Commerce Sales and Business Insight Dashboard (Power BI)

An interactive Power BI dashboard that analyses e-commerce orders to track sales against targets, find top and weak categories and sub-categories, and understand sales by city, state and month.

<img width="768" height="434" alt="Dashboard" src="https://github.com/user-attachments/assets/5f55b883-3d63-4b6a-8475-54bf6fb670a7" />

---

## 📑 Table of Contents
- [📌 Project Overview](#-project-overview)
- [🎯 Business Objectives](#-business-objectives)
- [🧩 Data Model](#-data-model)
- [🧮 DAX Measures](#-dax-measures)
- [📄 Report Pages](#-report-pages)
- [📊 Visuals Used](#-visuals-used)
- [💡 Key Insights](#-key-insights)
- [🔧 Tools and Skills](#-tools-and-skills)
- [🚀 How to Use](#-how-to-use)
- [📁 Project Structure](#-project-structure)
- [👤 Author](#-author)

---

## 📌 Project Overview
This project turns raw e-commerce order data into a decision-ready dashboard. It combines data modelling, calculated DAX measures and visual storytelling to show how the business is performing against its sales targets, and where to focus next.

**Dashboard highlights**
- Total actual sales vs total sales target (about $432K vs $436K)
- Sales target achievement by category
- Monthly sales trend and a sales performance matrix
- Sales by city (map), order count by state (funnel) and sales by sub-category (treemap)
- Profit and quantity comparison by sub-category, and maximum profit margin by sub-category
- Slicers for **Category** and **City**

---

## 🎯 Business Objectives
1. Track total sales against the sales target
2. Compare performance across Clothing, Electronics and Furniture
3. Identify top and bottom sub-categories by sales and profit
4. Understand the monthly sales trend and seasonality
5. Find the cities and states that drive the most orders and sales
6. Set realistic minimum targets per category

---

## 🧩 Data Model

<img width="487" height="447" alt="Data_Modelling" src="https://github.com/user-attachments/assets/bdd71b63-5f80-4f16-bf9e-8b36d22e3b53" />


The model contains four tables:

| Table | Purpose | Key fields used |
|---|---|---|
| **List of Orders** | Order-level information (location) | `City`, `State` |
| **Order Details** | Line-level sales information | `Category`, `Sub-Category`, amount, profit, quantity |
| **Sales target** | Monthly sales targets by category | Month, Category, Target |
| **Calendar** | Date table for time intelligence | `Date`, `Month` |

> Relationships (typically `Order ID` between List of Orders and Order Details, `Calendar[Date]` to the order date, and Category and month for Sales target) can be checked in Power BI's **Model view**. Update this table if your relationships differ.

---

## 🧮 DAX Measures
All measures are stored in the **Measures Table**.

| Measure | Description |
|---|---|
| `Total_actual_sales` | Total sales amount |
| `Total_target_sales` | Total sales target |
| `Total Profit` | Total profit |
| `Total Quantity` | Total units sold |
| `Order_count` | Number of orders |
| `Max_order_amount` | Highest order amount |
| `Min_order_amount` | Lowest order amount |
| `Median_order_amt` | Median order amount |
| `Max Profit Margin` | Highest profit margin by sub-category |
| `Min Target Per Segment` | Minimum sales target for each category |
| `Current_year_sales` | Sales for the current year |
| `2018 Total Sales` | Total sales in 2018 |
| `2019 Total Sales` | Total sales in 2019 |
| `Average Profit in Delhi` | Average profit for Delhi orders |

<details>
<summary>Example DAX patterns</summary>

```DAX
Total_actual_sales = SUM ( 'Order Details'[Amount] )

Total Profit = SUM ( 'Order Details'[Profit] )

Total Quantity = SUM ( 'Order Details'[Quantity] )

Order_count = DISTINCTCOUNT ( 'List of Orders'[Order ID] )

Median_order_amt = MEDIAN ( 'Order Details'[Amount] )

Average Profit in Delhi =
CALCULATE ( AVERAGE ( 'Order Details'[Profit] ), 'List of Orders'[City] = "Delhi" )

Calendar =
ADDCOLUMNS (
    CALENDAR ( DATE ( 2018, 1, 1 ), DATE ( 2019, 12, 31 ) ),
    "Year", YEAR ( [Date] ),
    "Month No", MONTH ( [Date] ),
    "Month", FORMAT ( [Date], "MMM" )
)
```

</details>

---

## 📄 Report Pages

| Page | Description |
|---|---|
| **Calculated Measures** | Nine KPI cards that check each measure: Total_actual_sales, Order_count, Max/Min/Median order amount, 2018 and 2019 total sales, Current_year_sales and Average Profit in Delhi |
| **Data_Visuals** | Working page with all the visuals built and tested |
| **Dashboard** | Final, formatted dashboard with title banner, slicers and navigation button |

---

## 📊 Visuals Used

| Visual | Type | Fields | Purpose |
|---|---|---|---|
| Total sales / Sales target | Card | Total_actual_sales, Total_target_sales | Headline KPIs |
| Min Target Per Segment | Card | Min Target Per Segment by Category | Minimum target for Clothing, Electronics and Furniture |
| Sales Target Achievement by Category | Clustered column | Category, actual vs target sales | Compare sales with target |
| Monthly Sales Trend | Line chart | Calendar[Month], Total_actual_sales | Seasonality and trend |
| Sales Performance Matrix | Matrix | Month, Category, actual and target sales | Month-wise actual vs target |
| Total_actual_sales by City | Map | City, Total_actual_sales | Geographic sales spread |
| Order_count by State | Funnel | State, Order_count | Orders by state |
| Total_actual_sales by Sub-Category | Treemap | Sub-Category, Total_actual_sales | Sales share by sub-category |
| Profit vs Quantity by Sub-Category | Scatter | Total Profit, Total Quantity | Find loss-making or low-margin sub-categories |
| Max Profit Margin by Sub-Category | Donut | Sub-Category, Max Profit Margin | Compare margins |
| Category and City | Slicers | Category, City | Interactive filtering |

---

## 💡 Key Insights
- **Sales are close to target overall:** about $432K of actual sales against a $436K target.
- **Sales are concentrated in a few sub-categories:** Printers, Bookcases and Saree have the biggest shares, followed by Phones, Electronic Games and Chairs.
- **Orders are concentrated by state:** Madhya Pradesh and Maharashtra (290 orders) lead, far above other states.
- **Seasonality:** sales peak in January and March, dip to a low in July, and recover partly in November.
- **Profit does not follow volume:** some sub-categories sell similar quantities but earn very different profit, and one sub-category shows a clear loss.
- **Focus areas:** Clothing recovery (reprice Saree, push T-shirt and Shirt), maintain Electronics momentum and keep Furniture stable.

---

## 🔧 Tools and Skills
- **Power BI Desktop** (report design, data modelling)
- **DAX** (calculated measures, calendar table, time intelligence)
- **Power Query** (data cleaning and transformation)
- **Data visualization** and dashboard design
- **Business analytics** (descriptive, diagnostic, predictive and prescriptive)

---

## 🚀 How to Use
1. Clone or download this repository.
2. Open `DAX_Data_Visualization.pbix` in **Power BI Desktop**.
3. Go to the **Dashboard** page and use the **Category** and **City** slicers to explore.
4. Open **Model view** to see the tables and relationships, and the **Calculated Measures** page to check each measure.

```bash
git clone https://github.com/lachuayyadhurai3/DAX-Data-Visualization-Using-Power-BI.git
```

---

## 📁 Project Structure
```

├── README.md                                        # Project overview (the README we wrote)
│
├── Raw Data/
│   ├── List_of_Orders.csv                           # Order headers: Order ID, Order Date, CustomerName, State, City
│   ├── Order_Details.csv                            # Line items: Order ID, Amount, Profit, Quantity, Category, Sub-Category
│   └── Sales_target.csv                             # Monthly targets by category
│
├── Power BI/
│   └── DAX_Data_Visualization.pbix                  # Power BI report (model, DAX measures, visuals)
│
├── Docs/
│   └── DAX_Data_Visualization_Project_Documentation.pdf   # Full documentation with insights
│
└── Images/
    └── dashboard.png                                # Dashboard screenshot used in the README
```

---

## 👤 Author
**Lakshmana Narayanan A**
GitHub: [lachuayyadhurai3](https://github.com/lachuayyadhurai3)

If you found this project useful, give it a ⭐ on GitHub.
