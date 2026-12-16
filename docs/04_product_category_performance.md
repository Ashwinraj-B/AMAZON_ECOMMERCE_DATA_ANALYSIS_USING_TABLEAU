# Product Category Performance

## Purpose
Compare category/subcategory/brand performance using record volume, product IDs, customer and seller ratings, stock, and returns.

## Source
`../Data/cleaned/04_product_category_performance_visualization.csv`

## Fields
category, subcategory, brand, purchase_record_count, unique_product_id_count, average_list_price, average_discount_pct, average_recorded_final_price, average_customer_rating, average_review_count, average_stock, average_seller_rating, returned_flag_record_count, returned_flag_rate_pct

## Recommended Tableau worksheets
Average customer rating by category; product-ID count by category; average recorded final price by category.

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
Average review count and average stock are grouped averages. Product IDs may appear in multiple groups, so summed unique_product_id_count may double count. Do not sum average metrics.

## Completion checklist
- [ ] All worksheets use the intended fields and aggregations.
- [ ] Dashboard filters affect the intended views.
- [ ] Titles, labels, and tooltips are understandable.
- [ ] No average metric has been summed.
- [ ] Workbook saved and reopened successfully.
