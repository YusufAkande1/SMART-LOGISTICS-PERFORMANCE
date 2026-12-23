# Smart Logistics Performance Analysis | Power BI

## Project overview
This project analyses logistics operations to understand delivery delays, traffic conditions, delay reasons, monthly performance and asset utilisation. The Power BI report is designed to help operations teams identify areas that warrant investigation and make better-informed decisions.

**Dataset:** 1,000 records  
**Period:** 2024 (January–December)  
**Assets:** 10  
**Tools:** Power BI Desktop, Power Query, DAX

## Business questions
1. What proportion of logistics records are marked as delayed?
2. How does the delay rate vary by traffic condition?
3. What are the recorded reasons for delays?
4. How does the delay rate change month to month?
5. How do delay rates and utilisation differ across assets?

## Key metrics
- Total records: 1,000
- Delayed records (`Logistics_Delay = 1`): 566
- Overall delay rate: 56.6%
- Missing `Logistics_Delay_Reason` values in the raw data: 263
- Duplicate rows in the raw data: 0
- Unique assets: 10

## Key findings
- 56.6% of records are marked as delayed.
- Heavy traffic is associated with a 100% delay rate in this dataset. This is an observed association, not proof that traffic alone caused each delay.
- Weather is the most frequent *recorded* delay reason among delayed records (151 records).
- The raw dataset contains 263 missing delay-reason values. These should be retained and labelled `Not Recorded` for analysis, rather than silently dropped.
- Asset delay rates vary. The highest observed rate is Truck_10 (64.8%) and the lowest is Truck_5 (49.5%).

## Dashboard
The `dashboard/` folder contains a screenshot of the Power BI report. The report includes KPI cards, monthly trends, traffic analysis, delay reasons, asset comparisons and slicers for interactive filtering.

<img width="1600" height="900" alt="image" src="https://github.com/user-attachments/assets/90b8aa88-0081-4622-8720-c8df22c5940f" />

## Data preparation
Recommended preparation steps performed in Power Query:
- Check and assign appropriate data types.
- Inspect missing values and duplicates.
- Replace missing `Logistics_Delay_Reason` values with `Not Recorded` for reporting while retaining all rows.
- Create `Month Name` and `Month Number` columns from `Timestamp`.
- Sort `Month Name` by `Month Number`.

## DAX measures
See [`documentation/dax-measures.md`](documentation/dax-measures.md) for the core measures used in the report.

## Business recommendations
1. Review route planning and traffic monitoring, especially records classified as Heavy traffic.
2. Develop contingency procedures for weather-related disruption.
3. Investigate assets with higher delay rates using maintenance, route, workload and operating-condition records.
4. Make delay-reason capture mandatory and validate it at the point of data entry.
5. Monitor monthly delay rates and asset KPIs through regular operational reviews.

## Important interpretation notes
- `Shipment_Status` and `Logistics_Delay` are different fields and do not produce the same delayed-record count. The report uses `Logistics_Delay` for delay-rate calculations.
- The traffic and asset comparisons are descriptive. They identify patterns and areas for further investigation; they do not establish causation.
- The dataset alone does not explain why every Heavy-traffic record is delayed. Confirm the field definitions and data-generation process with the data owner before making operational conclusions.
- Confirm the unit and scale of `Waiting_Time`, `Asset_Utilization` and monetary fields against the source documentation before external publication.

## Repository structure
```text
smart-logistics-powerbi/
├── data/
│   └── smart_logistics_dataset.csv
├── dashboard/
│   └── smart-logistics-dashboard.jpg
├── documentation/
│   ├── dax-measures.md
│   └── project-notes.md
├── .gitignore
└── README.md
```

## Power BI report file
The `.pbix` file is not included in this package because it was not uploaded in this conversation. Save your completed report as `Smart-Logistics-Performance.pbix` and add it to the repository root (or use Git LFS if the file exceeds GitHub's normal file-size limit).

## How to use
1. Clone or download this repository.
2. Open `Smart-Logistics-Performance.pbix` in Power BI Desktop after adding the report file.
3. If prompted, update the CSV source path to `data/smart_logistics_dataset.csv`.
4. Refresh the data.

## Author
**Yusuf Akande**  
Data Analytics Portfolio Project


