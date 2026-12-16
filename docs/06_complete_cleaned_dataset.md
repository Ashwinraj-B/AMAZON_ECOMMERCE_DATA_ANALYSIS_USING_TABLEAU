# Complete Cleaned Dataset Overview

## Purpose
Use the complete cleaned row-level dataset for flexible exploration across product, customer, transaction, delivery, and return attributes.

## Source
`../Data/cleaned/06_complete_cleaned_dataset.csv`

## Fields
user_id, product_id, category, subcategory, brand, price, discount, final_price, rating, review_count, stock, seller_id, seller_rating, purchase_date, shipping_time_days, location, device, payment_method, is_returned, delivery_status

## Recommended Tableau worksheets
Rows/records by category; records by payment method; monthly purchase trend. Add filters for category, purchase date, location, device, and payment method.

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
discount uses percentage points on a 0–100 scale (20 means 20%). Distinguish row counts from unique users/products. source_record_number in any earlier export is a generated row identifier, not a real order ID.

## Completion checklist
- [ ] All worksheets use the intended fields and aggregations.
- [ ] Dashboard filters affect the intended views.
- [ ] Titles, labels, and tooltips are understandable.
- [ ] No average metric has been summed.
- [ ] Workbook saved and reopened successfully.
