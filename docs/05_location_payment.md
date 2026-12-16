# Location and Payment

## Purpose
Compare purchase-record distribution by location, device, and payment method, with average final price, shipping time, and return metrics.

## Source
`../Data/cleaned/05_location_payment_visualization.csv`

## Fields
location, device, payment_method, purchase_record_count, unique_user_count, average_recorded_final_price, average_shipping_time_days, returned_flag_record_count, returned_flag_rate_pct

## Recommended Tableau worksheets
Purchase records by location; by payment method; by device. Add filters for location, device, and payment method.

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
unique_user_count may overlap between groups and should not be summed across categories. purchase_record_count is record volume, not revenue or necessarily distinct orders.

## Completion checklist
- [ ] All worksheets use the intended fields and aggregations.
- [ ] Dashboard filters affect the intended views.
- [ ] Titles, labels, and tooltips are understandable.
- [ ] No average metric has been summed.
- [ ] Workbook saved and reopened successfully.
