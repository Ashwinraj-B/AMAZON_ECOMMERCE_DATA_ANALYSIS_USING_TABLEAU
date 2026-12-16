# AMAZON ECOMMERCE DATA ANALYSIS USING TABLEAU

## Project structure
- `Data/cleaned/`: five purpose-built visualization summary CSVs and the complete cleaned row-level dataset.
- `docs/`: six dataset-specific documentation files plus the overall cleaning and visualization process.
- `workbook/`: six separate Tableau dashboard project packs, with build guides and preview assets.
- `screenshots/`: dashboard preview chart images.

## Getting started
1. Extract this ZIP.
2. Open Tableau Desktop.
3. Connect to the appropriate CSV in `Data/cleaned/`.
4. Follow the matching file in `docs/` and `workbook/`.
5. Save each completed Tableau dashboard as `.twbx` in its corresponding workbook folder.

## Important data notes
- The first five CSVs are aggregated visualization datasets; the sixth is the complete cleaned row-level dataset.
- Fields prefixed `average_` are already averages. Do not sum them.
- `average_discount_pct` is already expressed in percentage points (e.g. 27.5 means 27.5%). Avoid Tableau Percentage formatting unless dividing by 100 first.
- `average_recorded_final_price` is an average, not revenue.
- `purchase_record_count` represents source records, not necessarily unique orders.

## Native Tableau workbook status
The included dashboard previews and instructions are not native `.twb` or `.twbx` workbooks. Tableau Desktop must be used to create and save genuine Tableau workbooks.
