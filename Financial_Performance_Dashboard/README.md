# 💰 Financial Performance and Profitability Analysis Dashboard

This project is an advanced Power BI dashboard designed to provide an in-depth review of a company's financial health, profitability trends, and cost structure. The report delivers key KPIs for immediate decision-making, along with year-over-year comparisons and detailed product/segment analysis.

## 🎯 Core Project Capabilities

This report successfully demonstrates three critical advanced features of Power BI:

1.  **Time Intelligence:** Year-to-date cumulative calculations and year-over-year same-period comparisons.
2.  **Multi-Page Structure:** A two-page report structure for Executive Summary and Detailed Analysis.
3.  **Drill-through Analysis:** Enabling users to click on an aggregated item in the summary page and jump to a detailed analysis filtered by that item.

---

## 🛠️ Technologies Used

| Technology           | Applied Functions                                                                            |
| :------------------- | :------------------------------------------------------------------------------------------- |
| **Power BI Desktop** | Data modeling, Multi-Page Design.                                                            |
| **DAX**              | `TOTALYTD`, `SAMEPERIODLASTYEAR`, `DIVIDE`, `CALENDARAUTO`.                                  |
| **Power Query**      | Date format conversion (Excel Serial Number to Date), data cleaning (`TRIM`, Null handling). |

---

## 📊 Key Metrics and Insights

### 1. Executive Summary (Page 1)

Key KPIs and Trends displayed on this page:

- **Total Sales / Profit:** Real-time general performance indicators.
- **Profit Margin:** The ratio of profit to total sales.
- **Time Comparisons:**
  - `Total Sales YTD` (Cumulative Sales Year-to-Date)
  - `Sales SPL Y` (Sales Same Period Last Year)
- **Visualization:** Line chart showing the current year's sales trend compared directly against the previous year's sales.

### 2. Detailed Analysis (Page 2 - Drill-through Target)

- **Dynamic Profitability Breakdown:** Matrix and Column Charts showing the selected product's performance across **Segment** and **Country** breakdowns.
- **Filter Context Card:** A dynamic card (cleaned to show only the value, e.g., "Carretera") confirming which product the page is currently filtered by.

---

## ⚙️ Data Modeling Specifics

Critical modeling steps taken to ensure report reliability:

1.  **Date Dimension Table:** A **`Date Table`** created using DAX `CALENDARAUTO()` was related to the fact table (1:\*) and marked as the **Date Table** for the model. (Essential for Time Intelligence functions to work.)
2.  **Data Cleaning:** Whitespace was removed from text columns (`TRIM`) and Excel's numeric date format was corrected to a proper Date type.
