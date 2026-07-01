# Technical Methodology (Original Tableau Build)

> **This document describes the original Tableau workbook** (`Walmart_Sales_Forecasting.twbx`), kept as an optional legacy artifact. **The published, reproducible analysis is `walmart_sales_forecasting_analysis.ipynb`**, which re-implements this same join/cleaning/forecasting logic directly in Python - see the notebook and the top-level `README.md` for the current findings. This file is retained because the Tableau-specific implementation details (calculated field syntax, table calculation scoping, dashboard layout decisions) aren't part of the Python notebook and may be useful context for anyone opening the `.twbx`.

Build notes for the Tableau workbook: data preparation, calculated field logic, forecasting model construction, dashboard design, and known limitations/issues resolved during development.

## 1. Data Preparation and Join Strategy

The workbook uses four CSV files as its data foundation. The primary table is `walmart_sales.csv` (421,570 rows of weekly department-level sales). The three supporting files add store characteristics, economic conditions, and holiday calendar context.

All four files were joined in Tableau's Data source tab using left joins from `walmart_sales.csv` as the primary table:

- **`walmart_sales` joined to `walmart_features`** on **Store + Date** - both keys are required. Joining on Store alone causes every store record to match every feature date for that store, inflating the row count from 421,570 to millions.
- **`walmart_sales` joined to `walmart_holidays`** on **Date** only - most rows correctly return NULL for `Holiday_Name`, since only 13 weeks in the dataset correspond to a recognized holiday.
- **`walmart_sales` joined to `walmart_stores`** on **Store**.

Final validation: the joined dataset retained exactly 421,570 rows, confirming no fan-out from the join keys.

## 2. Calculated Fields

Fourteen calculated fields support time analysis, department categorization, holiday impact modeling, promotional ROI, store performance tiering, economic classification, and forecasting.

**Data type fix:** on import, the `MarkDown1`-`5` and `Unemployment` columns were read as string fields rather than numeric, breaking any formula that depended on them (`Total_Markdown`, `Economic_Condition`). Fixed by (1) changing the field data type from string to number in the Data source tab, and (2) wrapping references in `IFNULL([MarkDownN], 0)` and `FLOAT([Unemployment])` as a safeguard.

**Store performance tier adjustment:** the original tiering formula, `SUM([Weekly_Sales]) / MAX([Size])`, classifies stores by total sales-to-size ratio. Applied across the full 143-week dataset, accumulated totals pushed nearly every store above the top-tier threshold, producing no differentiation. Replaced with an **average weekly sales per square foot** metric - a more accurate read on ongoing store efficiency - which successfully spread stores across multiple tiers.

## 3. Forecasting Models

### Model 1 - Tableau Automatic Forecast

Tableau's built-in exponential smoothing forecast, which weights recent observations more heavily than older ones - well suited to stable, repeating sales series.

**Build:** `WEEK(Date)` (continuous) on Columns, `SUM(Weekly_Sales)` on Rows; forecast added from the Analytics pane with a 52-week horizon, Automatic model, 95% prediction interval.

**Issue encountered:** the first attempt returned "No forecast." Cause: `Date` was set to the `DAY` level, producing too many observations with no discernible weekly pattern for the algorithm to lock onto. Fixed by changing the field to `WEEK(Date)`.

**Interpretation:** the model picks up some of the Thanksgiving/Christmas spikes but tends to smooth them out, treating them as generically high-sales weeks rather than holiday-specific effects. The prediction interval widens further out, as expected.

### Model 2 - Holiday-Adjusted Forecast

A custom forecast built from two table calculations, explicitly encoding known holiday effects rather than relying purely on a statistical smoother.

**`Seasonal_Baseline`** - a 9-week centered moving average (4 weeks before/after each point), smoothing short-term noise from store closures, weather, or local disruptions into a stable underlying trend.

**`Holiday_Adjusted_Forecast`** - the seasonal baseline multiplied by a holiday impact factor:

| Holiday | Multiplier | Rationale |
|---|---|---|
| Thanksgiving | 1.75 | Black Friday drives the largest lift in the model |
| Christmas | 1.55 | Holiday gifting lift |
| Super Bowl week | 1.15 | Snack/beverage category lift |
| Labor Day | 0.95 | Travel away from stores slightly reduces sales |
| All other weeks | 1.00 | No adjustment |

**Table calculation configuration:** both fields required `Compute Using` set explicitly to `Date` (via Edit Table Calculation). Without this, Tableau computed the moving window across stores/departments instead of across time, producing flat horizontal bands instead of a time-series line.

**Dual-axis setup:** synchronized axes so both lines share scale; `IsHoliday` on Color to flag holiday weeks; `Holiday_Name` on Tooltip (not Detail) to avoid splitting the line into separate segments per holiday.

## 4. Visualizations

- **Store Performance** - horizontal bar chart, Store on Rows, `Weekly_Sales` on Columns, `Adjusted_Store_Performance_Tier` on Color, `Type` on Detail, with size/efficiency/tier in the tooltip.
- **Holiday Sales Heatmap** - `Holiday_Name` on Rows, `Dept_Category` on Columns, `SUM(Weekly_Sales)` on Color (blue-teal sequential), filtered to the 13 recognized holiday weeks. Shows Food_Consumables dominating both Thanksgiving and Labor Day, while Electronics_Entertainment performs comparatively better at Christmas.
- **Promotion ROI** - `Markdown Strategy` and `Dept Category` nested on Columns, `Markdown ROI` on Rows, `Dept Category` on Color. Required wrapping the ROI formula's denominator in `SUM()` to fix an initial calculation error.
- **Year-over-Year Comparison** - `Walmart_Week` on Columns, `SUM(Weekly_Sales)` on Rows, `YEAR(Date)` on Color to overlay 2010/2011/2012. The 2012 line ends at week 43 (October) since the dataset doesn't extend into Q4.

## 5. Executive Dashboard

Designed to let a business leader answer three questions in under 30 seconds: which stores are performing best, how do holidays affect sales, and what does the forecast look like.

- **Layout:** KPI and store performance chart top-left (where executive attention lands first); title bar with headline KPI (Total Sales); store performance, holiday heatmap, and forecast model as supporting views; store type (A/B/C) filter applied across all sheets.
- **Design choices:** color used purposefully (e.g., distinct color per performance tier); chart titles state the insight rather than describe the chart (e.g., "Food Consumables Drive the Largest Holiday Sales Impact" rather than "Holiday Heatmap"); sales axis formatted in millions to reduce clutter.

## 6. Known Limitations

1. **Forecast engine can't target a table calculation.** Tableau's automatic forecasting can't run directly on `Holiday_Adjusted_Forecast` since it's a table calculation - Model 2 is a manually constructed forecast, not a statistically fitted one. A cleaner approach would extract the table calculation's output as a static series and feed that into a proper forecasting model (or rebuild the whole thing in Python/R with a real time-series method).
2. **Fixed holiday multipliers don't adapt per department.** The Thanksgiving multiplier (1.75) reflects Food_Consumables' spike specifically; the measured chain-wide lift was ~39.7%, well below what the multiplier implies, because other departments see little to no Thanksgiving effect.
3. **Testing period excludes the holiday season.** The train/test split (`Data_Split_Flag`, before/after July 1, 2012) leaves only 13 test weeks, none of which include Thanksgiving or Christmas - so forecast accuracy on actual holiday weeks is unvalidated.
4. **Year-over-year growth calculation has a scope limitation.** `LOOKUP(SUM([Weekly_Sales]), -52)` requires a single continuous 52-week path; splitting the view by `YEAR(Date)` on Color creates three separate 52-week lines instead of one continuous series, so the lookup can't resolve and the field returns blank in that view.
5. **2012 data is incomplete** (through October only, missing all of Q4) - direct year-over-year comparison against full-year 2010/2011 totals would understate 2012 performance unless restricted to the same Jan-Oct window.
