::: {align="center"}
# 📊 Sales Analytics Dashboard --- India Sales Dataset

**An interactive Microsoft Excel project for analysing sales,
profitability, products, customers, channels and regional performance.**

![Excel](https://img.shields.io/badge/Microsoft%20Excel-Dashboard-217346?style=for-the-badge&logo=microsoft-excel&logoColor=white)
![Records](https://img.shields.io/badge/Records-5%2C000-2563EB?style=for-the-badge)
![Period](https://img.shields.io/badge/Period-2024--2025-7C3AED?style=for-the-badge)
![Project](https://img.shields.io/badge/Type-Portfolio%20Project-0F766E?style=for-the-badge)
:::

------------------------------------------------------------------------

## 🖥️ Dashboard Preview

The screenshot below shows the interactive Excel dashboard, including KPI cards,
regional and category performance, state-wise sales distribution, monthly trends,
customer-segment analysis and slicers.

![Sales Analytics Dashboard](assets/sales-analytics-dashboard.png)

> **Tip:** If the image does not appear on GitHub, confirm that the
> `assets/sales-analytics-dashboard.png` file is uploaded to the repository
> with the same folder and filename.



## 📌 Project Overview

This project transforms a 5,000-row transactional sales dataset into an
interactive analytics dashboard using **Microsoft Excel**. It combines
raw data, a cleaned analytical table, calculated KPIs, PivotTables,
PivotCharts, slicers and geographic summaries.

The dashboard explores business performance across time, geography,
product categories, customer segments, sales channels, payment methods
and salespeople.

> **Data note:** This is synthetic/practice data, not verified company
> performance. Results demonstrate an analytics workflow and should not
> be presented as actual business results.

## 🎯 Business Objectives

-   Monitor sales, profit, orders, average order value (AOV) and profit
    margin.
-   Compare revenue and profitability across regions, states/cities,
    categories and products.
-   Understand customer-segment, sales-channel and payment-method
    contribution.
-   Examine monthly and yearly sales trends.
-   Review salesperson performance.
-   Identify data-quality issues and translate findings into business
    recommendations.
-   Build an interactive Excel dashboard using slicers and charts.

## 🧰 Tools & Skills

  -----------------------------------------------------------------------
  Area                                Tools / Concepts
  ----------------------------------- -----------------------------------
  Spreadsheet analysis                Microsoft Excel

  Data preparation                    Cleaning, standardisation, derived
                                      columns

  Data summarisation                  PivotTables, KPI calculations

  Visualisation                       PivotCharts, KPI cards, line,
                                      column and doughnut charts

  Interactivity                       Slicers, PivotTable connections

  Geographic analysis                 State-level map and city-level map
                                      source

  Documentation                       Data dictionary, README, analytical
                                      insights, project report
  -----------------------------------------------------------------------

## 📁 Dataset at a Glance

  -----------------------------------------------------------------------
  Attribute                                                       Details
  ------------------------------ ----------------------------------------
  Transaction records                                               5,000

  Analysis period                              01 Jan 2024 -- 30 Dec 2025

  Distinct customers                                                  798

  Products                                                             12

  Cities                                                               20

  Cleaned sales regions                                                 5

  Currency                                            Indian Rupees (INR)

  Record grain                    One row per order; OrderID is unique in
                                                    this supplied dataset
  -----------------------------------------------------------------------

## 📈 Headline KPIs

Full-dataset baseline:

  KPI                                    Result
  ----------------------- ---------------------
  **Total Sales**           **₹181,014,663.83**
  **Total Profit**           **₹49,222,334.10**
  Total Cost                    ₹131,792,329.73
  Total Orders                            5,000
  Average Order Value                ₹36,202.93
  Overall Profit Margin                  27.19%
  Units Sold                             15,534
  Distinct Customers                        798

Dashboard values may change when slicers are applied. These figures
represent the full-dataset baseline, not necessarily the currently
filtered dashboard view.

## 🔍 Key Analytical Findings

-   **Yearly trend:** 2025 sales increased 1.40% year over year, while
    order count declined 0.64%. Profit increased 1.60%.
-   **Regional performance:** South contributed 25.0% of total sales.
    East recorded the highest regional profit margin at 27.8%.
-   **Category mix:** Electronics generated 72.0% of total sales, with a
    24.8% profit margin.
-   **Product concentration:** Laptop Pro 14 contributed 46.6% of total
    sales and had a 22.5% margin, below the overall 27.19%.
-   **Higher-margin categories:** Accessories recorded a 44.4% margin
    and Office Supplies 58.0%, while both contributed comparatively
    small revenue shares.
-   **Customer segments:** Small Business was the largest segment,
    contributing 36.2% of sales.
-   **Sales channels:** Retail Store contributed 35.1% of sales, Phone
    33.5%, and Online 31.4%.

These are descriptive findings from the prepared dataset; they do not
establish cause and effect.

## 💸 Discount Analysis & Business Decisions

The discount analysis compares discounted and non-discounted orders
using `Discount_Status`.

  Measure                                       Discounted   No Discount
  ------------------------------------------- ------------ -------------
  Order count                                        2,237         2,763
  Share of orders                                   44.74%        55.26%
  Average profit margin (row-level average)         33.38%        39.38%

The overall average discount rate is approximately **1.81%**. The
discounted group has a lower average profit margin than the
non-discounted group in this dataset. This is an observed association,
not proof that discounts alone caused the difference.

### Category-wise recommendations

  -----------------------------------------------------------------------
  Category / Area         Recommended Action      Reason
  ----------------------- ----------------------- -----------------------
  **Accessories**         **First category to     High observed margin
                          test targeted           (44.4%) with
                          promotions**            comparatively small
                                                  revenue contribution.
                                                  Test bundles or add-on
                                                  offers and track
                                                  margin.

  **Office Supplies**     Run limited, controlled Highest observed
                          promotions              category margin (58.0%)
                                                  and comparatively low
                                                  revenue contribution.
                                                  Test small campaigns
                                                  and monitor incremental
                                                  sales and profit.

  **Electronics**         Avoid blanket           Electronics contributes
                          discounts; use          72.0% of sales but has
                          selective offers        a 24.8% margin, below
                                                  the overall margin.
                                                  Protect profitability
                                                  in this major revenue
                                                  category.

  **Laptop Pro 14**       Avoid routine price     It contributes 46.6% of
                          cuts; test bundles      total sales and has a
                                                  22.5% margin. Consider
                                                  accessories bundles
                                                  before reducing the
                                                  core product price.

  **Furniture / Storage** Use selective bundle or Treat these as
                          cross-sell tests        controlled experiments;
                                                  assess category-level
                                                  margin and sales
                                                  response before
                                                  expanding offers.
  -----------------------------------------------------------------------

### Discount test rules

1.  Start with small, time-limited promotions for **Accessories** and
    **Office Supplies**.
2.  Compare promoted orders with a similar non-promoted period or
    customer group.
3.  Track sales, order count, AOV, profit and profit margin---not
    revenue alone.
4.  Set a minimum acceptable margin before launching an offer.
5.  Scale a promotion only if it improves the business outcome without
    damaging profitability.
6.  Review results by product and customer segment; do not assume one
    discount rate works for every category.

**Caution:** These recommendations are proposed experiments based on
observed margins and revenue mix. The dataset does not establish the
optimal discount percentage or prove the incremental effect of a
promotion.

## 🧹 Data Preparation & Quality

-   `Raw_Sales_Data` preserves the original source records.
-   `Working_data` contains cleaned and derived analytical fields.
-   `Region_clean` standardises inconsistent region formatting.
-   `Salesperson_clean` groups missing salesperson values as `Unknown`.
-   `Profit_Margin` and `Order_Month` are derived fields used in
    analysis.
-   `Data_Quality_Status` identifies **4,988 Valid** rows and **12
    Review** rows.
-   The source includes 10 region entries with inconsistent
    spacing/capitalisation and 12 missing salesperson values.

The raw data sheet should be retained unchanged for traceability.

## 🗂️ Workbook Structure

  -----------------------------------------------------------------------
  Worksheet                           Purpose
  ----------------------------------- -----------------------------------
  `Dashboard`                         Interactive KPI overview, charts,
                                      slicers and geographic
                                      visualisation

  `Raw_Sales_Data`                    Original source records

  `Working_data`                      Cleaned and derived analytical
                                      table

  `Sales_by_region`                   Regional sales summary

  `Sales_by_category`                 Category-level sales summary

  `Profit_salesperson`                Salesperson-level profit summary

  `Monthly_sales_trend`               Monthly sales trend

  `Pivot_segment`                     Customer-segment summary

  `State based`                       State-level sales summary

  `Map Source`                        City coordinates and city sales for
                                      map inputs

  `KPI Source`                        Values used by dashboard KPI cards

  `Data_Dictionary`                   Field definitions and notes

  `README`                            Workbook guide and methodology

  `Analytical Insights`               Full-dataset findings and
                                      recommendations
  -----------------------------------------------------------------------

*Worksheet names may appear with slightly different spacing or
punctuation depending on the saved workbook version.*

## 🧭 How to Use the Dashboard

1.  Open the Excel workbook and go to the **Dashboard** sheet.
2.  Review the KPI cards for the current filter selection.
3.  Use slicers to filter connected PivotTables and charts.
4.  Compare regional, category, segment, channel, monthly and
    salesperson performance.
5.  Use discount visuals to compare discounted and non-discounted order
    counts and average margins.
6.  Clear slicer selections to return to the full-dataset view.

### Refreshing the workbook

1.  Add new records inside the source Excel Table, if the data is stored
    as a Table.
2.  If new rows are outside the original PivotTable source range, update
    the data source.
3.  Select **Data → Refresh All**.
4.  Check PivotTable and slicer connections.
5.  Recalculate the static `Analytical Insights` findings separately if
    the underlying dataset changes.

The `Analytical Insights` sheet is a static full-dataset snapshot and
does not automatically respond to dashboard slicer selections.

## 🧮 KPI & Calculation Definitions

  Metric                  Definition
  ----------------------- ----------------------------------------
  Sales                   `Units × UnitPrice`
  Cost                    `Units × UnitCost`
  Profit                  `Sales − Cost`
  Profit Margin           `Profit ÷ Sales`
  Total Orders            Distinct count of `OrderID`
  Average Order Value     `Total Sales ÷ distinct OrderID count`
  Overall Profit Margin   `Total Profit ÷ Total Sales`
  Sales Share             `Group Sales ÷ Total Sales`
  Group Profit Margin     `Group Profit ÷ Group Sales`

`DiscountRate` is stored as a decimal and should be displayed as a
percentage in Excel.

## ⚠️ Limitations

-   The dataset is synthetic and intended for learning and portfolio
    demonstration.
-   Findings are descriptive and should not be presented as causal or
    statistically validated outcomes.
-   The data does not include inventory, returns, customer acquisition
    cost, marketing spend, delivery cost, customer lifetime value or
    competitor benchmarks.
-   Twelve records require salesperson attribution review.
-   Dashboard figures may differ from the full-dataset baseline when
    slicers are active.
-   PivotTable cached values may need **Refresh All** after data
    changes.

## 🚀 Possible Future Enhancements

-   Add product-level discount and margin drill-down.
-   Add a promotion test tracker with pre/post comparisons.
-   Add monthly category growth and contribution analysis.
-   Add customer retention and repeat-purchase analysis if suitable data
    becomes available.
-   Extend the analysis with Power BI or a database connection.

## 📌 Project Takeaway

This project demonstrates an end-to-end Excel analytics workflow:
preserving raw data, preparing a clean analytical table, defining KPIs,
summarising data with PivotTables, building interactive visualisations,
and translating findings into practical recommendations.

The central business takeaway is to **grow higher-margin categories
through controlled experiments while protecting profitability in
high-revenue Electronics products**.

------------------------------------------------------------------------

::: {align="center"}
**Built with Microsoft Excel \| Sales Analytics Portfolio Project \|
2024--2025**
:::
