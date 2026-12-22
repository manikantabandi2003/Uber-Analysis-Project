# Uber Trip Analysis — Power BI Dashboard

An interactive 3-page Power BI mobility analytics report designed to track trip volume, revenue performance, booking demand patterns, and route-level details.

## Dashboard Pages

* **Overview:** High-level KPIs, trip volume, revenue summary, and core performance trends.
* **Time Analysis:** Peak hour and day-of-week demand analysis featuring an `Hour & Day` heatmap.
* **Details:** Granular trip-level breakdown, route metrics, and location insights.

## Dataset & Data Model

The report is built on a star-schema relational model inside Power BI using the Excel files in `Datasets/`:

* **`Trip Details` (`Uber Trip Details.xlsx`)** — Core trip-level fact table containing bookings, distances, fares, and timestamps.
* **`Location Table` (`Location Table.xlsx`)** — Pickup and dropoff location dimension table.
* **`Calendar Table`** — Derived date table used for time-based slicing and trend analysis.

## Tools & Techniques Used

* **Power BI Desktop & Service** — Report design, custom sidebar navigation, and interactive visual formatting.
* **Power Query (ETL)** — Data cleaning, transformation, and shaping.
* **DAX** — Custom calculated measures including dynamic switching, `Most Frequent Dropoff Point`, `Farthest Trip`, and conditional formatting (`Dynamic Line Color`, `Bar Color`).

## Repository Structure

```text
Uber-Analysis-Project/
├── Dashboard/
│   └── (dashboard screenshots)
├── Datasets/
│   ├── Location Table.xlsx
│   └── Uber Trip Details.xlsx
├── Images/
│   └── (icons & visual assets)
├── Uber.pbix
└── README.md
```

## How to Use

1. Download the `.pbix` file and the `Datasets/` folder from this repository.
2. Open **Power BI Desktop** and load `Uber.pbix`.
3. Update the data source path in **Transform data > Data source settings** to point to your local `Datasets/` folder.
4. Click **Refresh** to interact with the report.

## Author

**Manikanta Bandi**
* GitHub: [@manikantabandi2003](https://github.com/manikantabandi2003)
* Email: manikantabandi2003@gmail.com
