# Executive Sales Dashboard

An interactive e-commerce sales dashboard built in Tableau using a Meesho-style
Indian e-commerce practice dataset.

## Preview

![Executive Sales Dashboard](assets/dashboard-preview.png)

## Dashboard

The **Executive Sales Dashboard** summarizes:

- Total orders, total sales, average order value, and amount collected
- Monthly sales and order trends
- Sales by product category and buyer state
- Payment-mode distribution
- Delivery, return, and courier performance

The workbook also includes calculated fields for average order value,
discount percentage, delivery delay, country, category selection, and
top-product sets.

## Files

- `workbooks/executive-sales-dashboard.twb` - Tableau workbook
- `data/meesho-style-tableau-practice.xlsx` - source practice data
- `assets/dashboard-preview.png` - dashboard preview

## Opening the Project

1. Open `workbooks/executive-sales-dashboard.twb` in Tableau Desktop or Tableau Public.
2. Tableau should resolve the workbook's Excel source relative to `data/meesho-style-tableau-practice.xlsx`.
3. If prompted, reconnect the workbook to that file.

## Source Data

The practice dataset is organized into:

- **Orders** - order date, buyer, state, product, quantity, price, discount, and seller
- **Payments** - payment date, mode, status, amount collected, gateway, and settlement
- **Delivery** - dispatch, delivery, courier, status, fee, and warehouse
- **Returns** - return request, reason, status, pickup, refund, and refund channel
