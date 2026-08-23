# 🛒 Superstore Sales Dashboard

An interactive Power BI dashboard analyzing $2.26M in sales from the classic Superstore retail dataset (2015–2018) that explores geographic performance, top products, top customers, and sales trends over time.

![Dashboard Overview](screenshots/dashboard-overview.png)

## 📊 Overview

- **Total sales, top-performing state, and top-performing city** as headline KPIs
- **Sales by State**, shown as a shaded US map rather than a long bar list, with a **hover tooltip drilling into that state's top 5 cities**
- **Top 5 Sub-Categories** and **Top 5 Customers** by revenue
- **Sales trend by month**, Jan 2015 – Dec 2018
- A **Year filter** to slice the whole report

## 🖥️ Key Visuals

| Visual | Description |
|---|---|
| KPI Cards | Total Sales, Top State, Top City |
| Year Filter | Dropdown slicer |
| Sales by State (Shape Map) | Choropleth shaded by revenue |
| City Tooltip Page | Top 5 cities for the hovered state |
| Top 5 Sub-Categories (Bar) | Revenue ranked by product sub-category |
| Top 5 Customers (Bar) | Revenue ranked by customer |
| Sales by Year and Month (Area) | Monthly revenue trend |

## 🗂️ Repository Structure

```
├── Superstore.pbix              # Power BI Desktop file (data model + report)
├── screenshots/
│   └── dashboard-overview.png   # Current dashboard preview image
├── README.md
└── .gitignore
```

## 🧱 Design Iteration

This dashboard went through a deliberate redesign pass after the first version. The initial build had no filters and used two separate long bar charts, **Sales by State** and **Sales by City**, both listing 25+ truncated labels (e.g. "Washin…", "Pennsyl…"), which was hard to scan and redundant, since state and city are the same kind of geographic information at two granularities.

**Iteration changes:**
- Replaced the state bar chart with a **Shape Map**, shaded by total sales
- Since Shape Map doesn't support drill-down, city-level detail was moved to a **tooltip report page**, hovering a state shows its top 5 cities in a small bar chart, instead of a permanent second chart competing for canvas space
- Added a **Year filter** (dropdown style) so the whole report can be sliced by year
- Added two new DAX measures for dynamic KPI cards:
  ```dax
  Top State = 
  CALCULATE(
      SELECTEDVALUE('superstore sales'[State]),
      TOPN(1, 
          SUMMARIZE('superstore sales', 'superstore sales'[State], "TotalSales", SUM('superstore sales'[Sales])),
          [TotalSales], DESC
      )
  )

  Top City = 
  CALCULATE(
      SELECTEDVALUE('superstore sales'[City]),
      TOPN(1, 
          SUMMARIZE('superstore sales', 'superstore sales'[City], "TotalSales", SUM('superstore sales'[Sales])),
          [TotalSales], DESC
      )
  )
  ```
  Both recalculate automatically as filters (like Year) are applied.
- Applied currency formatting (`$`) to the `Sales` measure so it displays consistently across every card, bar label, and axis that references it
- Simplified the monthly trend chart from a dense year-by-month grid into a single continuous area chart, with markers and gridlines removed for a cleaner read

## 🎨 Design: Corporate Blue Theme

| Color | Hex | Role |
|---|---|---|
| 🟦 | `#F7F9FC` | Page background |
| ⚪ | `#FFFFFF` | Panel / card background |
| 🔵 | `#2A78D6` | Primary accent: Total Sales KPI, map, sub-category bars, trend line |
| 🟢 | `#1BAF7A` | Secondary accent: Top Customers bars |
| ⚫ | `#1B1D22` | Primary text |
| ⚪ | `#6B6E76` | Muted / secondary text |
| ⚪ | `#E4E6EA` | Borders / gridlines |

## 🚀 Getting Started

**Prerequisites:** [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free, Windows only)

1. Clone this repository
   ```bash
   git clone https://github.com/<your-username>/superstore-sales-dashboard.git
   ```
2. Open `Superstore.pbix` in Power BI Desktop
3. Refresh the data source if prompted (**Home → Refresh**)
4. Explore the report using the Year filter and by hovering states on the map

Don't have Power BI installed? View the static export in [`docs/dashboard-export.pdf`](docs/dashboard-export.pdf) or the screenshot above.

## 🛠️ Tech Stack

- **Power BI Desktop**: data modeling, DAX measures, report design
- **DAX**: dynamic Top State / Top City measures
- **Power Query (M)**: data cleaning

## 📈 Possible Next Steps

- [ ] Publish to Power BI Service and embed a live link here
- [ ] Add Region, Category, Segment, and Ship Mode filters as a horizontal filter bar
- [ ] Add a data dictionary documenting each column and measure
- [ ] Add source dataset attribution / link

## 📄 License

This project is shared under the [MIT License](LICENSE). The underlying Superstore dataset may carry its own license/attribution — update this section with the actual source and its terms.
