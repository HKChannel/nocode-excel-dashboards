# No-Code Interactive Excel Dashboards & Visual Reporting

Companion practice workbooks and reference guide for **Volume 3** of *The Practical Excel Workplace Series* (**zero VBA — strictly macro-free `.xlsx` files**).

## Direct Download

Download the complete companion bundle:
**[Vol3_Northstar_Dashboard_Pack.zip](https://github.com/HKChannel/nocode-excel-dashboards/releases/latest/download/Vol3_Northstar_Dashboard_Pack.zip)**

No `Enable Content` warnings or macro security blocks apply. Extract into a local folder such as `Documents\Excel_Practice\Vol3\` and duplicate `starter/` into `starter_backup/` before your first exercise.

## Workbook Manifest (`seed=2026`)

| File | Folder | Purpose |
| :--- | :--- | :--- |
| `V3_01_Dashboard_Starter.xlsx` | `starter/` | Chapters 1–5 & 8 sandbox (`Dashboard`, `Data_Entry`, `Config_Lists`, `Nav_Icons`, `Chart_Engine`) |
| `V3_02_KPI_Specialty_Charts.xlsx` | `starter/` | Chapters 6–7 standalone lab templates (`KPI_Cards_Data`, `Gantt_Schedule`, `Gauge_Target`, `Radial_And_Waffle`, `Merged_Legacy_Chart`) |
| `V3_03_Executive_Dashboard_Final.xlsx` | `solution/` | Finished protected 3-tab interactive Northstar Executive Dashboard |
| `V3_04_Specialty_Charts_Final.xlsx` | `solution/` | Completed KPI peak-highlight chart, Gantt timeline, Quota Gauge, Radial Bar, `10x10` Waffle grid, and `INDEX` legacy chart |

## Verified Ground-Truth Checkpoints

- **Bounded Ledger (`Data_Entry`):** `2,400` FY 2025–2026 rows; rows `10,001:1,048,576` hidden; multi-level `INDIRECT` dropdowns + `3Arrows` Icon Set (`Show Icon Only`).
- **Navigation (`V3_03`):** `Nav_Icons!$B$2:$E$2` Linked Picture + 4 transparent hyperlink overlays; `Jump_Last_Row` resolves to `$A$2408`.
- **Year Switching (`Chart_Engine`):** FY 2026 revenue **`$2,401,595.15`**, expenses **`$1,026,536.44`**, margin **`57.26%`**, YoY **`+13.77%`**, peak month **June** (`$263,770.82`); FY 2025 revenue **`$2,110,972.41`**, expenses **`$874,764.34`**.
- **Linked Slicers (`V3_03`):** `Slicer_Region` and `Slicer_Division` synced across `ptMonthlyTrend` and `ptAccountBreakdown` (`Northeast` = **`$1,697,410.71`**, all regions = **`$6,448,194.50`**).
- **Specialty Charts (`V3_04`):** `10`-task Warehouse Rollout Gantt, `Gauge_Target!B4` `0.78 → 0.92` updates Gauge needle **`78 → 92`** and Waffle `COUNTIF` **`78 → 92`**, `Merged_Legacy_Chart` total **`$1,886,400.00`**.

## Platform & Locale Notes

- Compatible with **Windows & macOS desktop Excel 2019–2024 and Microsoft 365** (`VERSION NOTE` callouts in the book cover minor Mac dialog differences).
- European Windows locales using semicolon (`;`) list separators should replace commas inside formulas.

## Errata & Issues

Found a typo or have a workbook question? Open an issue at **[github.com/HKChannel/nocode-excel-dashboards/issues](https://github.com/HKChannel/nocode-excel-dashboards/issues)**.
