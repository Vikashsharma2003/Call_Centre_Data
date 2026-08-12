# Call Centre Data Dashboard

An interactive Excel/Power BI-style dashboard analyzing 1,000 call centre interactions — call volume, revenue, customer satisfaction, and representative performance.

**Data as of:** 11 Aug 2026

![Dashboard](Call_Centre_data\Screenshot\Dashboard.png)

---

## What This Project Does

This dashboard turns raw call centre logs into a single-page report that answers:

- How many calls came in, and what did they generate in sales?
- Which days/months see the most call activity?
- How are the 5 representatives (R01–R05) performing on volume and revenue?
- How satisfied are customers, and how many are "happy callers" (5-star ratings)?
- How does call activity break down by customer gender and city?

---

## File Structure

```
├── excel-data/
│   └── Call_centre_data.xlsx      # Full workbook (raw data + dashboard + pivots)
├── screenshots/
  └── dashboard.png              # Dashboard preview image

```

The workbook (`excel-data/Call_centre_data.xlsx`) has 4 sheets:

| Sheet | Purpose |
|---|---|
| **Data** | Raw dataset — 1,000 call records + a customer lookup table (gender, age, city) |
| **Customer centre report** | The dashboard itself (KPI cards, charts, table) |
| **Pivots** | Pivot tables powering the visuals (by month, day, rep, etc.) |
| **Assets** | Supporting design elements used in the dashboard |

### Data columns

**Call log:**
`Call number`, `Customer ID`, `Duration`, `Representative`, `Date of Call`, `Purchase Amount`, `Satisfaction Rating`, `FY`, `Day of week`, `Duration Bucket`, `Rating rounded`

**Customer lookup:**
`Customer ID`, `Gender`, `Age`, `City`

---

## Dashboard Breakdown

**KPI Cards (top left)**
- Total Calls: 1,000
- Total Amount: $96,623
- Total Duration: 89,850 (minutes)
- Avg. Rating: 3.9 / 5
- Happy Callers (5-star ratings): 307

**Call Trend** — Monthly line chart of call volume, Jan–Dec (peak in March).

**Calls by Day of Week** — Bar chart showing Saturday as the busiest day (161 calls), Thursday the quietest (128 calls).

**Calls & Amount by Representative** — Two bar charts comparing each rep (R01–R05) on total calls handled and revenue generated, filterable via the Representative slicer.

**Male vs Female by City** — Stacked bar chart splitting customers by gender across Cincinnati, Cleveland, and Columbus.

**Total (Rating distribution)** — Bar chart of how many calls fall into each rating bucket (1–5 stars).

**Detail Table** — City → Customer → Representative breakdown of revenue per customer, with row/column totals.

---

## Tools Used

- **Excel** — data cleaning, pivot tables, dashboard layout, slicers, conditional formatting
- Core skills demonstrated: PivotTables, data modeling, KPI card design, interactive filtering, chart selection for different question types (trend, comparison, distribution, composition)

---

## Key Insights

- Call volume peaked sharply in March, then settled into a moderate, fairly steady pattern for the rest of the year.
- Weekends (Saturday) see the highest call volume.
- Representative performance varies noticeably in both call count and revenue generated — useful for identifying top performers and coaching opportunities.
- Average satisfaction rating sits at 3.9/5, with roughly 31% of calls (307/1,000) earning a 5-star rating.

---

## How to Use

1. Open `excel-data/Call_centre_data.xlsx` in Excel.
2. Go to the **Customer centre report** sheet to view the live dashboard.
3. Use the **Representative** slicer to filter all visuals by a specific rep.
4. Check the **Pivots** sheet to see how each visual is calculated, or the **Data** sheet for the raw records.
