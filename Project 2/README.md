# Executive Sales Dashboard -- Tableau Project

An interactive e-commerce sales dashboard built in **Tableau** using a
Meesho-style Indian e-commerce practice dataset. The project brings
together order, payment, delivery, and return information to explore
sales performance and customer order activity.

## Dashboard Preview

![Executive Sales Dashboard](Project 2/Screenshot 2026-12-14 145751.png)

> Add the dashboard screenshot to the GitHub repository and name it
> `dashboard-preview.png` so the preview above appears on the README.

## Project Overview

The main dashboard is titled **Executive Sales Dashboard**. It provides
a high-level view of sales performance, monthly trends, product-category
contribution, state-wise sales, and payment-mode distribution.

### Key Performance Indicators

The dashboard displays these headline metrics:

  KPI                     Value shown in dashboard
  --------------------- --------------------------
  Total Orders                               1,000
  Total Sales                           ₹1,480,882
  Average Order Value                       ₹1,481
  Amount Collected                      ₹1,036,488

*These are the values visible in the supplied dashboard screenshot.*

## Dashboard Components

1.  **Monthly Sales Trend** -- line chart showing monthly order value
    movement.
2.  **Sales by Product Category** -- horizontal bar chart comparing
    sales across product categories.
3.  **State-wise Sales Map** -- geographic view of sales across Indian
    states.
4.  **Payment Mode Distribution** -- pie chart showing the distribution
    of payment modes.
5.  **Buyer State filter** -- filters dashboard data by buyer state.
6.  **Order Value INR filter** -- range filter for order value.
7.  **Category Selection** -- category-related selection control
    connected to a Tableau parameter.

## Workbook Contents

The Tableau workbook includes the following worksheets and analyses:

  -----------------------------------------------------------------------
  Area                                Worksheets / Analysis
  ----------------------------------- -----------------------------------
  Executive dashboard                 Executive Sales Dashboard

  KPIs                                Total Orders, Total Sales, Average
                                      Order Value, Amount Collected

  Bar charts                          Category Sales, State Sales,
                                      Courier Performance

  Line charts                         Monthly Sales, Monthly Orders,
                                      Payment Collection

  Maps                                State Sales, City Orders, Average
                                      Order Value

  Pie charts                          Category Sales, Payment Mode,
                                      Return Status

  Scatter plots                       Price vs Revenue, Discount vs
                                      Sales, Weight vs Delivery Fee

  Other analysis                      Bins, Groups and Bins, Bubble
                                      Chart, Heat Map, Sets, Top 10
                                      Products, Tree Map, Product
                                      Category Groups
  -----------------------------------------------------------------------

## Data Model

The practice dataset contains four logical tables:

-   **Orders** -- order date, buyer, state, product category, product,
    quantity, unit price, discount, order value, and seller.
-   **Payments** -- payment date, payment mode, transaction reference,
    payment status, amount collected, gateway, settlement date, and
    coupon.
-   **Delivery** -- dispatch and delivery dates, courier partner,
    tracking number, delivery status, package weight, delivery fee, and
    warehouse.
-   **Returns** -- return request date, reason, status, pickup date,
    refund date, refund amount, and refund channel.

The common relationship key is **`Order_ID`**.

## Calculated Fields and Parameter

The workbook contains calculated fields including:

-   **Average Order Value** --
    `SUM([Order_Value_INR]) / COUNTD([Order_ID])`
-   **Discount Percentage** -- discount amount divided by the gross
    value (`Unit_Price_INR × Quantity`), with a zero-value safeguard.
-   **Delivery Delay Days** -- difference in days between expected and
    actual delivery dates, where both dates are available.
-   **Category Selection** -- compares `Product_Category` with the
    selected Category parameter value.
-   **Country** -- returns `"India"` for mapping.
-   **Set Comparision** -- labels records as `In - Top 5` or
    `Out - Others` based on the Top 5 Product Categories set.

The **Category** parameter is used to select a product category.

## Tools Used

-   Tableau Public / Tableau Desktop
-   Microsoft Excel (source practice dataset)
-   GitHub (project hosting and documentation)

## How to Open the Project

1.  Download or clone this repository.
2.  Open `Executive Sales Dashboard Tableau.twb` in Tableau Public or
    Tableau Desktop.
3.  If Tableau reports that the original Excel source cannot be found,
    connect the workbook to the supplied source Excel file and confirm
    the data relationships.
4.  Open the **Executive Sales Dashboard** tab to explore the dashboard.
5.  Use the dashboard filters and category control to interact with the
    views.

## Repository Files

Suggested repository structure:

``` text
Executive-Sales-Dashboard/
├── Executive Sales Dashboard Tableau.twb
├── Meesho_Style_Tableau_Practice.xlsx
├── dashboard-preview.png
└── README.md
```

Include the Excel source file only if you are permitted to share it. The
`.twb` workbook can refer to the original Excel file path, so keeping
the source file in the repository (or reconnecting it in Tableau) may be
necessary when opening the project on another computer.

## Project Purpose

This project is intended for Tableau practice and portfolio
demonstration. It showcases dashboard design, KPI reporting, time-series
analysis, category comparison, geographic analysis, payment analysis,
filters, parameters, calculated fields, groups, bins, sets, and multiple
chart types.

------------------------------------------------------------------------

**Project:** Executive Sales Dashboard\
**Platform:** Tableau\
**Dataset Theme:** Indian E-commerce (Meesho-style practice data)
