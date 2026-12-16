# Complete Data Overview — Tableau workbook project

## Purpose
Explore the full cleaned row-level dataset with business-wide KPIs and category, time, geography and payment views.

## Data source
`amazon_ecommerce_1M_cleaned.csv`

## Recommended Tableau dashboard
- KPI tiles: total records, distinct users, distinct products, average final price, return rate.
- Chart 1: records by category.
- Chart 2: records by payment method.
- Chart 3: monthly purchase trend.
- Filters: category, subcategory, brand, location, device, payment_method, delivery_status.
- Calculated fields: `Return Rate = AVG([is_returned_flag])`; `Distinct Products = COUNTD([product_id])`; `Distinct Users = COUNTD([user_id])`; `Average Final Price = AVG([final_price])`.

## Important field semantics
- `purchase_record_count` counts source purchase records represented by each grouped row; it is not an order count unless the source has a true order identifier.
- `average_recorded_final_price` is a grouped average, not total revenue.
- `average_discount_pct` is already expressed in percentage points (e.g. 27.58 = 27.58%). Do not apply Tableau Percentage number formatting directly, because it would multiply by 100. Format as Number (Custom) with a `%` suffix only if desired, or create a display calculation `[average_discount_pct] / 100` and then format as Percentage.
- Do not sum fields whose names start with `average_`.

## Tableau build
1. Open Tableau Desktop.
2. Connect to the CSV in this folder using **Text File**.
3. Create the recommended worksheets above.
4. Add a new Dashboard and arrange the KPI tiles and charts.
5. Add the listed filters and choose **Apply to Worksheets → All Using This Data Source** where appropriate.
6. Save as `{folder}.twb` (or `.twbx` to package the data).

## Project preview
PNG chart previews are included in this folder. `dashboard_preview.html` provides a simple visual overview.
