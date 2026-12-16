# Returns & Order Status — Tableau workbook project

## Purpose
Explore returned records, delivery status, shipping time and status/return-flag consistency.

## Data source
`02_returns_order_status_visualization.csv`

## Recommended Tableau dashboard
- KPI tiles: represented purchase records, returned-flag record count, return-flag rate, average shipping days.
- Chart 1: purchase records by delivery status.
- Chart 2: returned-flag rate by category.
- Chart 3: average shipping time by delivery status.
- Filters: category, delivery_status.
- Data quality note: `returned_flag_rate_pct` is derived from the return flag. The `status_vs_return_flag_mismatch_count` field is the explicit consistency check.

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
