# Price Analysis — Tableau workbook project

## Purpose
Compare average list price, recorded final price and discounts by category, subcategory and brand.

## Data source
`01_price_visualization.csv`

## Recommended Tableau dashboard
- KPI tiles: purchase records represented, mean list price, mean recorded final price, mean discount percentage.
- Chart 1: average recorded final price by category (bar, descending).
- Chart 2: average discount percentage by category (bar; values are already percentage points, e.g. 27.58 means 27.58%).
- Chart 3: average list price by category.
- Filters: category, subcategory, brand.
- Use `AVG(average_recorded_final_price)` and `AVG(average_discount_pct)` only as averages of pre-aggregated group averages; weighted averages require the row-level source.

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
