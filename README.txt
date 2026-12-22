========================================================================
The Practical Excel Workplace Series, Volume 3
No-Code Interactive Excel Dashboards & Visual Reporting
Companion Dashboard Pack (Vol3_Northstar_Dashboard_Pack.zip)
========================================================================

1. ZERO-VBA SETUP & FOLDER INSTRUCTIONS
---------------------------------------
Every companion workbook in Volume 3 is saved strictly as a macro-free
.xlsx file. No Enable Content warnings or corporate IT macro blocks apply.

  1. Extract Vol3_Northstar_Dashboard_Pack.zip to a dedicated local folder, for example:
       Windows: C:\Users\<YourName>\Documents\Excel_Practice\Vol3\
       Mac:     ~/Documents/Excel_Practice/Vol3/
  2. Before modifying any starter workbook, duplicate starter\ into
     starter_backup\ so you can reset chapters cleanly at any time.

2. COMPANION FILES & VERIFIED CHECKPOINTS (seed=2026)
---------------------------------------------------------------------
  starter/V3_01_Dashboard_Starter.xlsx (Chapters 1-5 & 8 Sandbox)
    - Tabs: Dashboard, Data_Entry, Config_Lists, Nav_Icons, Chart_Engine
    - 2,400 FY 2025-2026 rows; rows 10,001-1,048,576 hidden
    - Multi-level INDIRECT dropdowns + 3Arrows Icon Set (Show Icon Only)

  starter/V3_02_KPI_Specialty_Charts.xlsx (Chapters 6-7 Lab Sandbox)
    - Tabs: KPI_Cards_Data, Gantt_Schedule, Gauge_Target,
      Radial_And_Waffle, Merged_Legacy_Chart

  solution/V3_03_Executive_Dashboard_Final.xlsx (Completed 3-Tab Brief)
    - Hidden helper tabs: Chart_Engine, Nav_Icons
    - Protected Dashboard (AllowUsingPivotTables=True)
    - Jump_Last_Row = $A$2408 | 3 charts | 2 Slicer caches
    - FY 2026 Revenue: $2,401,595.15 | Expenses: $1,026,536.44
    - FY 2026 Margin: 57.26% | YoY: +13.77%
    - FY 2025 Revenue: $2,110,972.41 | Expenses: $874,764.34
    - Slicer Northeast Gross Volume: $1,697,410.71
      (All Regions Gross Volume: $6,448,194.50)

  solution/V3_04_Specialty_Charts_Final.xlsx (Chapters 6-7 Solutions)
    - KPI_Cards_Data: FY 2026 $1,886,400.00 | Peak $186,800.00
    - Gantt_Schedule: 10 warehouse rollout phases
    - Gauge_Target & Waffle: 78% default -> 92% live test (92 needle / 92 cells)
    - Merged_Legacy_Chart: Dynamic INDEX chart ($1,886,400.00 total)

3. WINDOWS & MACOS PLATFORM NOTES
---------------------------------
- Linked Pictures, Form Control Spin Buttons, Name Manager INDEX ranges,
  horizontal Slicers, and Sheet Protection work across both Windows and
  macOS desktop Excel (2019-2024 & Microsoft 365).
- European regional locales using semicolon (;) list separators should
  replace commas inside worksheet formulas.

4. OFFICIAL GITHUB REPOSITORY & ERRATA
--------------------------------------
- Companion Repository : https://github.com/HKChannel/nocode-excel-dashboards
- Latest ZIP Download  : https://github.com/HKChannel/nocode-excel-dashboards/releases/latest/download/Vol3_Northstar_Dashboard_Pack.zip
- Errata & Issues      : https://github.com/HKChannel/nocode-excel-dashboards/issues
