# Price Analysis

## Purpose
Compare average list price, recorded final price, and discount by product category, subcategory, and brand.

## Source
`../Data/cleaned/01_price_visualization.csv`

## Fields
category, subcategory, brand, purchase_record_count, average_list_price, minimum_list_price, maximum_list_price, average_discount_pct, average_recorded_final_price, minimum_recorded_final_price, maximum_recorded_final_price

## Recommended Tableau worksheets
Average recorded final price by category (bar); average discount by category (bar); purchase records by category (bar).

## Dashboard layout
1. Place 2–3 KPI tiles across the top (record count and relevant average/rate metrics).
2. Put the primary comparison chart on the left, occupying about two-thirds of the width.
3. Place supporting breakdown charts on the right or below.
4. Add relevant filters in a compact top or left filter rail.
5. Use consistent number formats, descriptive titles, and tooltips that explain the metric.

## Tableau build sequence
1. Connect to the CSV listed above using **Connect → Text File**.
2. Open a worksheet and verify field data types in the Data pane.
3. Build each recommended chart; use `AVG` for fields named `average_*` and `SUM` for additive counts only when the grouping supports it.
4. Rename worksheets clearly.
5. Create a dashboard, set a fixed or automatic size appropriate to the display, and drag worksheets into the layout.
6. Add filters and use **Apply to Worksheets → All Using This Data Source** when the same filter should control multiple views.
7. Check tooltips, axis labels, sorting, and number formats.
8. Save as a packaged workbook (`.twbx`) to include the data source, or `.twb` if the data connection is managed separately.

## Interpretation and data-quality cautions
Do not sum average fields. average_discount_pct is already percentage points (e.g. 27.5 means 27.5%); format as a number with a % suffix, or divide by 100 before Percentage formatting. average_recorded_final_price is not revenue.

## Completion checklist
- [ ] All worksheets use the intended fields and aggregations.
- [ ] Dashboard filters affect the intended views.
- [ ] Titles, labels, and tooltips are understandable.
- [ ] No average metric has been summed.
- [ ] Workbook saved and reopened successfully.
