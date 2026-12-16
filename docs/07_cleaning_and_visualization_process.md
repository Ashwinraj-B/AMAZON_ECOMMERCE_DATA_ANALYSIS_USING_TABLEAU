# Cleaning and Visualization Process

# Amazon E-commerce Dataset — Complete Cleaning & Visualization Preparation Report

## 1. Purpose

This document records the cleaning, validation, feature preparation, and aggregation process used to produce the six CSV files in the Amazon e-commerce visualization dataset pack. It is the consolidated documentation for the entire dataset workflow.

The workflow has three stages:

1. Audit and clean the original 1-million-row CSV.
2. Prepare a row-level visualization-ready dataset with additional calendar and return-analysis fields.
3. Create five focused, aggregated CSVs for distinct visualization topics, plus a sixth CSV containing the complete cleaned dataset.

## 2. Source data and processing lineage

| Stage | File | Records | Columns | Purpose |
|---|---|---:|---:|---|
| Original input | `amazon_ecommerce_1M(1).csv` | 1,000,000 | 20 | Original supplied data |
| Cleaned row-level data | `amazon_ecommerce_1M_cleaned.csv` | 1,000,000 | 20 | Cleaned and validated source data |
| Visualization-ready intermediate | `amazon_ecommerce_1M_visualization_ready.csv` | 1,000,000 | 29 | Cleaned data with nine added analysis fields |
| Final full-data export | `06_complete_cleaned_dataset.csv` | 1,000,000 | 29 | Complete row-level dataset included in the six-file pack |

The original input and `amazon_ecommerce_1M_cleaned.csv` were verified as byte-for-byte identical. This is consistent with the audit results: no missing cells, blank cells, malformed rows, whitespace changes, or exact duplicate records required a data change. The cleaning stage therefore validated and retained all records rather than making unnecessary edits.

`06_complete_cleaned_dataset.csv` is also byte-for-byte identical to `amazon_ecommerce_1M_visualization_ready.csv`.

### Original 20 columns

`user_id`, `product_id`, `category`, `subcategory`, `brand`, `price`, `discount`, `final_price`, `rating`, `review_count`, `stock`, `seller_id`, `seller_rating`, `purchase_date`, `shipping_time_days`, `location`, `device`, `payment_method`, `is_returned`, and `delivery_status`.

## 3. Cleaning and quality-control process

### 3.1 Structure and schema validation

- Checked that the input had the expected 20 columns and that each data row had the same number of fields as the header.
- Confirmed 1,000,000 data rows in the original file and cleaned file.
- No malformed rows or inconsistent field counts were found.
- Preserved the original source columns and their meanings.

### 3.2 Whitespace and empty-value handling

- Checked field values for leading or trailing whitespace.
- Checked empty cells and common null markers, including `null`, `none`, `nan`, `na`, `n/a`, `missing`, and `?`.
- The audit found zero blank/null cells and zero cells requiring whitespace normalization.
- No null values were imputed, because there were no missing values to replace. This avoids introducing artificial values into the visualizations.

### 3.3 Duplicate handling

- Checked for exact duplicate records across the complete normalized row.
- Exact duplicate records found: **0**.
- Duplicate records removed: **0**.
- No deduplication based on `user_id`, `product_id`, or a user/product combination was performed. The source has no transaction or order ID, and repeated user/product combinations may represent legitimate separate purchase records.

### 3.4 Type and numeric-field preparation

The following fields were checked and retained in consistent numeric formats for analysis:

| Field(s) | Intended interpretation / format |
|---|---|
| `price`, `final_price` | Monetary numeric values, formatted to two decimal places |
| `discount` | Discount percentage, formatted to two decimal places |
| `rating`, `seller_rating` | Numeric ratings, formatted to one decimal place |
| `review_count`, `stock`, `shipping_time_days` | Whole-number values |
| `purchase_date` | ISO date format: `YYYY-MM-DD` |
| `is_returned` | Readable Boolean values (`True` / `False`) |

The values were already compliant with the expected formats in the supplied file, so the cleaning export did not need to change the source values.

### 3.5 Date and return-field checks

- Checked that purchase dates could be interpreted as dates.
- Observed purchase-date range: **2024-03-31 through 2026-03-31**.
- Preserved the readable `is_returned` field.
- Added a numeric `is_returned_flag` for straightforward counting and rate calculations: `1` means returned and `0` means not returned.

### 3.6 Row-level cleaning validation results

| Check | Result |
|---|---:|
| Original records | 1,000,000 |
| Cleaned records | 1,000,000 |
| Original columns | 20 |
| Exact duplicate records found | 0 |
| Exact duplicate records removed | 0 |
| Blank/null cells detected | 0 |
| Cells requiring whitespace normalization | 0 |
| Malformed rows | 0 |
| Rows with incorrect field count | 0 |
| Blank cells in visualization-ready export | 0 |
| Invalid numeric/date/Boolean values reported by the cleaning audit | 0 |

No rows were dropped and no values were imputed.

## 4. Visualization-ready fields added

Nine fields were added to the original 20 columns. These fields make time-series charts, calendar comparisons, and return-rate calculations easier in Power BI, Tableau, Excel, and Python.

| Added field | Meaning | Suggested use |
|---|---|---|
| `purchase_year` | Year extracted from `purchase_date` | Annual comparisons and filters |
| `purchase_quarter` | Quarter label (`Q1`–`Q4`) | Quarterly trend charts |
| `purchase_month_num` | Month number (`1`–`12`) | Correct chronological month sorting |
| `purchase_month` | Month name | Readable month labels |
| `purchase_year_month` | Year-month label (`YYYY-MM`) | Chronological monthly time axis |
| `purchase_day` | Day of month (`1`–`31`) | Day-of-month patterns |
| `purchase_weekday` | Weekday name | Weekday comparisons |
| `purchase_weekday_num` | Weekday number (Monday=`1` through Sunday=`7`) | Correct weekday sorting |
| `is_returned_flag` | Numeric return indicator (`1` / `0`) | Return counts and return-rate measures |

The visualization-ready dataset therefore contains **1,000,000 records and 29 columns**.

## 5. The six final CSV files

The first five files are aggregated analytical views of the same million source records. The sixth file is the full row-level dataset. The first five files are not separate, non-overlapping partitions of the data; they are different summaries built from the same source.

### File 01 — `01_price_visualization.csv`

**Topic:** Price and discount analysis  
**Aggregation level:** `category` + `subcategory` + `brand`  
**Data rows:** 192  
**Columns:** 11

Fields:

- `category`, `subcategory`, `brand`
- `purchase_record_count`
- `average_list_price`, `minimum_list_price`, `maximum_list_price`
- `average_discount_pct`
- `average_recorded_final_price`, `minimum_recorded_final_price`, `maximum_recorded_final_price`

**How it was prepared:** Each source purchase record was assigned to its category/subcategory/brand group. The output contains the number of source records in the group, average and minimum/maximum list price, average discount, and average and minimum/maximum recorded `final_price`.

**Suggested visuals:** Average list price by category, average discount by brand, list-price versus final-price comparisons, and price-range comparisons.

### File 02 — `02_returns_order_status_visualization.csv`

**Topic:** Returns and delivery-status analysis  
**Aggregation level:** `category` + `delivery_status`  
**Data rows:** 20  
**Columns:** 9

Fields:

- `category`, `delivery_status`
- `purchase_record_count`
- `returned_flag_record_count`, `returned_flag_rate_pct`
- `records_with_returned_delivery_status`
- `status_vs_return_flag_mismatch_count`
- `average_shipping_time_days`
- `average_recorded_final_price`

**How it was prepared:** Source records were grouped by category and delivery status. The return-flag count is the sum of `is_returned_flag`; the return-flag rate is that count divided by the group record count and multiplied by 100. The returned-delivery-status count measures records whose `delivery_status` is `Returned`. The mismatch count measures records where the returned status (`delivery_status` equals `Returned`, ignoring letter case) disagrees with the Boolean return flag.

**Suggested visuals:** Delivery-status distribution, return rate by category, average shipping time by status, and a comparison of delivery status against the return indicator.

### File 03 — `03_purchase_trends_visualization.csv`

**Topic:** Purchase and time-series trends  
**Aggregation level:** `purchase_year_month` + year + quarter + month number + month name + `category`  
**Data rows:** 125  
**Columns:** 13

Fields:

- `purchase_year_month`, `purchase_year`, `purchase_quarter`, `purchase_month_num`, `purchase_month`, `category`
- `purchase_record_count`
- `average_list_price`, `average_discount_pct`, `average_recorded_final_price`
- `returned_flag_record_count`, `returned_flag_rate_pct`
- `average_shipping_time_days`

**How it was prepared:** Source records were grouped by month and category, retaining the calendar fields for labeling and sorting. The output calculates record counts, price and discount averages, return-flag counts and rates, and average shipping time for each group.

**Suggested visuals:** Monthly purchase-record trend, category trend lines, monthly return-rate trend, and monthly average-price comparisons. Sort by `purchase_year_month` in ascending order.

### File 04 — `04_product_category_performance_visualization.csv`

**Topic:** Product and category performance  
**Aggregation level:** `category` + `subcategory` + `brand`  
**Data rows:** 192  
**Columns:** 14

Fields:

- `category`, `subcategory`, `brand`
- `purchase_record_count`, `unique_product_id_count`
- `average_list_price`, `average_discount_pct`, `average_recorded_final_price`
- `average_customer_rating`, `average_review_count`, `average_stock`, `average_seller_rating`
- `returned_flag_record_count`, `returned_flag_rate_pct`

**How it was prepared:** Records were grouped by category, subcategory, and brand. Within each group, the process counts source purchase records and distinct product IDs, then calculates average price, discount, recorded final price, customer rating, review count, stock, seller rating, and return rate.

**Important grouping note:** This file is grouped by category/subcategory/brand, not by product ID alone. It counts distinct product IDs within each group and does not assume that each product ID always maps to one descriptor combination.

**Suggested visuals:** Customer-rating comparisons by brand, average stock by category, return rates by brand, and distinct product-ID counts by category.

### File 05 — `05_location_payment_visualization.csv`

**Topic:** Location, device, and payment analysis  
**Aggregation level:** `location` + `device` + `payment_method`  
**Data rows:** 60  
**Columns:** 9

Fields:

- `location`, `device`, `payment_method`
- `purchase_record_count`, `unique_user_count`
- `average_recorded_final_price`, `average_shipping_time_days`
- `returned_flag_record_count`, `returned_flag_rate_pct`

**How it was prepared:** Source records were grouped by location, device, and payment method. Each group reports its source-record count, number of distinct user IDs, average recorded final price, average shipping time, returned-flag count, and returned-flag rate.

**Suggested visuals:** Payment-method usage by location, device usage comparisons, return rate by payment method, and shipping-time comparisons across locations.

### File 06 — `06_complete_cleaned_dataset.csv`

**Topic:** Complete cleaned data for flexible analysis  
**Aggregation level:** One source purchase record per row  
**Data rows:** 1,000,000  
**Columns:** 29

This file contains all 20 original columns plus the nine visualization-ready fields described in Section 4. It is a full row-level export, not an aggregated summary. Use it for detailed filtering, drill-through reports, custom measures, and visualizations that need record-level data.

## 6. Aggregation and calculation rules

The five summary CSVs were calculated from `amazon_ecommerce_1M_visualization_ready.csv` using the following rules:

| Output metric | Calculation |
|---|---|
| `purchase_record_count` | Number of source rows in the group |
| `average_list_price` | Sum of `price` divided by group record count |
| `minimum_list_price` / `maximum_list_price` | Lowest / highest source `price` in the group |
| `average_discount_pct` | Arithmetic mean of source `discount` |
| `average_recorded_final_price` | Arithmetic mean of source `final_price` |
| `minimum_recorded_final_price` / `maximum_recorded_final_price` | Lowest / highest source `final_price` in the group |
| `returned_flag_record_count` | Sum of `is_returned_flag` |
| `returned_flag_rate_pct` | `returned_flag_record_count / purchase_record_count * 100` |
| `average_shipping_time_days` | Arithmetic mean of `shipping_time_days` |
| `unique_product_id_count` | Number of distinct `product_id` values in the group |
| `unique_user_count` | Number of distinct `user_id` values in the group |
| `status_vs_return_flag_mismatch_count` | Count where delivery status being `Returned` disagrees with `is_returned_flag` |

Average and percentage fields in the topic summaries are rounded to two decimal places. Count fields are whole numbers. Minimum and maximum price values are retained to two decimal places.

## 7. Dataset-wide validation of the six final CSVs

The final files were reopened and checked after export. Results below refer to data rows, excluding the header row.

| File | Data rows | Columns | Blank cells | Incorrect row widths |
|---|---:|---:|---:|---:|
| `01_price_visualization.csv` | 192 | 11 | 0 | 0 |
| `02_returns_order_status_visualization.csv` | 20 | 9 | 0 | 0 |
| `03_purchase_trends_visualization.csv` | 125 | 13 | 0 | 0 |
| `04_product_category_performance_visualization.csv` | 192 | 14 | 0 | 0 |
| `05_location_payment_visualization.csv` | 60 | 9 | 0 | 0 |
| `06_complete_cleaned_dataset.csv` | 1,000,000 | 29 | 0 | 0 |

Additional checks:

- For each of the five topic summaries, the sum of `purchase_record_count` equals **1,000,000**. This confirms that each summary accounts for all source rows at its own grouping level.
- The complete dataset contains 1,000,000 rows and 29 columns.
- The complete dataset is byte-for-byte identical to the visualization-ready intermediate file.
- The five summary CSVs contain no blank cells or rows with incorrect field counts.
- The dataset includes five categories and four delivery-status labels: `Delayed`, `Delivered`, `In Transit`, and `Returned`.

## 8. Important analytical cautions

### 8.1 Purchase records are not necessarily orders or units

The source has no order ID and no quantity field. Therefore:

- `purchase_record_count` means the number of source purchase records (rows).
- It must not be described as a distinct order count.
- It must not be described as units sold.

### 8.2 Interpret `final_price` cautiously

The source does not document a consistent business rule connecting `final_price` to `price` and `discount`. A comparison against the simple calculation `price * (1 - discount / 100)` differs by more than ₹0.02 in **874,386 of the 1,000,000 records** in the current visualization-ready file.

For this reason:

- The original `final_price` values were preserved and not recalculated.
- Summary fields are named `average_recorded_final_price` to make clear they are averages of the supplied field.
- Do not automatically interpret `final_price` or its average as verified revenue.
- Confirm the source system's pricing rules before building revenue or realized-sales KPIs.

### 8.3 Return flag and delivery status

The current dataset's return flag agrees with whether `delivery_status` is `Returned` for all 1,000,000 records (zero mismatches in the validation scan). The mismatch field in File 02 is retained as a useful audit metric and should remain zero for this version of the data.

### 8.4 Topic summaries are different views, not separate partitions

Each of the first five files aggregates all one million records using different grouping dimensions. The same source record contributes to one group in each summary. Do not append or combine the five summary files as though they were independent records.

### 8.5 Product-level interpretation

File 04 is an aggregated category/subcategory/brand view with a distinct-product count. It is not a one-row-per-product file. Use `unique_product_id_count` for the number of distinct product IDs observed within each category/subcategory/brand group.

## 9. Suggested use in visualization tools

- **Power BI / Tableau:** Import the five topic summaries for lighter, focused visuals. Import File 06 when record-level drill-downs or custom grouping are required.
- **Monthly time series:** Use `purchase_year_month` as the axis and sort ascending. Use `purchase_month_num` when sorting month names.
- **Weekday charts:** Sort `purchase_weekday` by `purchase_weekday_num` so the order is Monday through Sunday.
- **Return-rate measures:** Use the average of `is_returned_flag` in the full dataset, or `returned_flag_rate_pct` in the summary datasets. Format as a percentage only once; the summary field is already expressed on a 0–100 scale.
- **Price visuals:** Use `price` as list price and clearly label `final_price` as the recorded final price until its business definition is confirmed.
- **Status visuals:** Use `delivery_status` as a category and distinguish it from the separate `is_returned` indicator, even though they currently agree in this dataset.

## 10. Final deliverable checklist

- [x] Original 1-million-row dataset audited.
- [x] Null/blank values checked; none found.
- [x] Exact duplicate rows checked; none found and none removed.
- [x] Numeric, date, and Boolean fields checked for visualization use.
- [x] Nine calendar/return-analysis fields added.
- [x] Five topic-specific aggregated CSVs created.
- [x] Complete 1-million-row cleaned dataset included as File 06.
- [x] All six CSVs reopened and validated for row width and blank cells.
- [x] Each topic summary accounts for all 1,000,000 source records.

**Recommended primary dataset for detailed project work:** `06_complete_cleaned_dataset.csv`  
**Recommended files for focused visualizations:** Files `01` through `05`.


---

# Visualization Dataset Guide

# Amazon E-commerce Visualization Dataset Pack

The first five CSVs are aggregated summaries derived from `amazon_ecommerce_1M_visualization_ready.csv`. The sixth CSV is the complete row-level cleaned dataset (1,000,000 records; 29 columns).

| File | Grain | Best suited to |
|---|---|---|
| `01_price_visualization.csv` | Category + subcategory + brand | Compare list prices, recorded final prices, and discounts |
| `02_returns_order_status_visualization.csv` | Category + delivery status | Compare delivery status, return flags, shipping time, and status/flag agreement |
| `03_purchase_trends_visualization.csv` | Month + category | Monthly purchase-record trends, observed prices, discounts, and return rates |
| `04_product_category_performance_visualization.csv` | Category + subcategory + brand | Compare product-category performance, product-ID diversity, ratings, stock, and returns |
| `05_location_payment_visualization.csv` | Location + device + payment method | Compare location, device, payment, and return/shipping patterns |
| `06_complete_cleaned_dataset.csv` | One source purchase record per row | Flexible analysis and dashboard drill-downs |

## Interpretation notes
- `purchase_record_count` counts source rows. There is no order ID or quantity field, so do not interpret it as distinct orders or units sold.
- `average_recorded_final_price` averages source `final_price`; it is not asserted to be revenue. The source does not document a consistent rule linking `final_price` to `price` and `discount`.
- `returned_flag_rate_pct` is calculated from `is_returned_flag`.
- `records_with_returned_delivery_status` counts records whose delivery status is `Returned`; `status_vs_return_flag_mismatch_count` flags disagreements with the return flag.
- Averages are rounded to two decimal places; counts are integers.
- Topic files are alternative analytical views of the same source records, not mutually exclusive partitions. No source records were dropped to create them.
- The product/category summary groups on category, subcategory, and brand. It includes distinct product-ID counts, without assuming each product ID maps to only one descriptor combination.
