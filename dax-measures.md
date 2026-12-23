# DAX measures

> Replace `'smart_logistics_dataset'` below with the exact table name in your Power BI model if it differs.

```dax
Total Records =
COUNTROWS('smart_logistics_dataset')

Delayed Shipments =
CALCULATE(
    COUNTROWS('smart_logistics_dataset'),
    'smart_logistics_dataset'[Logistics_Delay] = 1
)

Delay Rate =
DIVIDE(
    [Delayed Shipments],
    [Total Records],
    0
)

Average Waiting Time =
AVERAGE('smart_logistics_dataset'[Waiting_Time])

Average Asset Utilization =
AVERAGE('smart_logistics_dataset'[Asset_Utilization])
```

Format `Delay Rate` as Percentage with one decimal place.

Format `Average Asset Utilization` as Percentage only if the source values are stored as decimals (for example, 0.796). If source values are stored as 79.6, keep the measure numeric or divide by 100 before percentage formatting.

## Calculated columns

```dax
Month Name =
FORMAT('smart_logistics_dataset'[Timestamp], "MMMM")

Month Number =
MONTH('smart_logistics_dataset'[Timestamp])
```

Sort `Month Name` by `Month Number` using Column tools → Sort by column.

## Traffic delay rate
The same `[Delay Rate]` measure can be used in a visual with `Traffic_Status` as the category axis. The visual filter context calculates the rate for each traffic category.
