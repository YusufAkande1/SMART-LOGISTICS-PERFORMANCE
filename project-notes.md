# Project notes and validation

## Raw dataset checks
- Rows: 1000
- Columns: 16
- Duplicate rows: 0
- Missing `Logistics_Delay_Reason`: 263
- Unique `Asset_ID` values: 10

## Delayed records by recorded reason
Logistics_Delay_Reason
Weather               151
Not Recorded          147
Traffic               135
Mechanical Failure    133

## Delay rate by asset
Asset_ID
Truck_10    64.8
Truck_3     62.4
Truck_4     58.9
Truck_7     58.8
Truck_8     56.9
Truck_9     56.4
Truck_2     53.3
Truck_6     52.4
Truck_1     51.7
Truck_5     49.5

## Validation cautions
- Treat `Logistics_Delay` as the delay flag used for delay-rate measures.
- Do not equate `Shipment_Status = "Delayed"` with `Logistics_Delay = 1`; the two fields differ in this dataset.
- Replace null delay reasons with `Not Recorded` for analysis, not by deleting those records.
- Investigate the all-delayed Heavy traffic category and validate field definitions with the data owner.
