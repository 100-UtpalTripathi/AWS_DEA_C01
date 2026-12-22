# Amazon QuickSight - Calculations and ML Insights

> Part of [Amazon QuickSight](Amazon-QuickSight.md).

## Dashboards

- **Read-only snapshots** of an analysis.
- Share with others who have Quick Suite access.
- **Embedded dashboards** extend sharing further - embed inside an application:
  - Authenticate via Active Directory, Cognito, or SSO.
  - Use the **QuickSight JavaScript SDK** or the **QuickSight API**.
  - **Whitelist the domains** allowed to embed.

## Machine Learning Insights

| Feature | What it does |
|---|---|
| **ML-powered anomaly detection** | Uses **Random Cut Forest** to identify top contributors to significant metric changes |
| **ML-powered forecasting** | Also uses Random Cut Forest; detects seasonality/trends, excludes outliers, imputes missing values |
| **Autonarratives** | Adds a natural-language "story of your data" to dashboards |
| **Suggested Insights** | An "Insights" tab surfaces ready-to-use suggested insights automatically |

> **Exam tip:** Random Cut Forest shows up in **two** places in this vault - Kinesis Data Analytics SQL's `RANDOM_CUT_FOREST` function, and QuickSight's anomaly detection/forecasting. Same underlying algorithm, two different product surfaces.

## Calculated Fields

Create new fields derived from existing ones (e.g. profit margin), using:

- Mathematical/logical operators (`/`, `*`, `AND`, `OR`, `NOT`, ...)
- Conditional functions (if/else/not)
- Date functions (offsets, formatting)
- Numeric/math functions (log, sqrt, round)
- String functions
- Table calculation functions (running average, running min/max)
- Aggregation functions (avg, min, max, stddev)

## Level-Aware Calculations (LAC)

Control the **granularity** at which a calculation runs - independent of, and potentially before, the aggregation done at the visual's display level.

### LAC-A (Aggregate Functions)

```
sum({Sales})                     -- aggregates at whatever level is displayed (e.g. Region, Country, Product)
sum({Sales}, [{Country}])        -- aggregates only by Country, regardless of what's displayed
```

- The second form aggregates at a **different, explicitly chosen level** - Country doesn't even need to appear in the visual itself.
- Works with `sum`, `count`, `percentile`.

### LAC-W (Window Functions)

```
sumOver({Sales}, [{Order ID}], PRE_AGG)
```

- Aggregates over a **window or partition**; the computed value is added to **every row** in that window.
- Functions include `sumOver`, `maxOver`, `denseRank`.
- **`PRE_AGG`**: apply the window calculation **before** display-level aggregations.
- **`PRE_FILTER`**: apply the window calculation **before** display-level filters.

> **Exam tip:** LAC lets you compute something like "total order amount" per `Order ID` and show it on every line-item row, even though the visual itself is grouped at the line-item level - that's exactly what `PRE_AGG` window functions are for.

## FLOAT vs. FIXED Data Types

- **FIXED**: only **4 decimal points** of precision - calculated fields using FIXED can hit **rounding/overflow** accuracy issues.
- **FLOAT**: accurate to **16 significant digits** - avoids rounding errors on import and avoids accuracy errors in computations.

> **Exam tip:** "calculated field results look subtly wrong / rounding errors appear after import or computation" -> switch the field's data type from **FIXED to FLOAT**.

## Related

- [Amazon QuickSight](Amazon-QuickSight.md)
- [Amazon QuickSight - Security and Networking](Amazon-QuickSight-Security-and-Networking.md)
- [Amazon Kinesis Data Analytics / Managed Service for Apache Flink](../../Domain-1-Data-Ingestion-and-Transformation/Amazon-Kinesis-Data-Analytics.md)
