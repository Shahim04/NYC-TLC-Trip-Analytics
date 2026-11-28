# NYC Yellow Taxi Trips 2019-2020: Power BI Report

A three-page Power BI report that answers one question for a fleet owner:
**how much did 2020 change yellow taxi trips and revenue?**

> Trips fell **71%** in 2020, and by December they were still **80%** below 2019.

The data is a **sample of 1 trip in 500** from the NYC Taxi & Limousine Commission (TLC).

## Report pages

| Page | Question it answers |
|---|---|
| **Overview** | How much did 2020 change trips and revenue? Trend vs last year, payment methods, card tips |
| **Places** | Where do trips start and end, and which places lost the most trips? |
| **Story** | What is the one finding the fleet owner should remember? |

## Key findings (2020 vs 2019)

- Trips: **48,791** sample trips in 2020, **-71.1%** vs 2019
- Worst month: **April, -96.6%**. December was still **-80.0%**
- Airports lost the most: **JFK about -79%**, **LaGuardia about -81%**
- **Manhattan** is about 91% of pickups
- Credit card tip share rose slightly, from 22.57% to 23.37%

## What I did

- **Power Query:** cleaned the trips table (217,338 rows), checked zero-distance and zero-passenger trips, and identified unknown zones
- **Data model:** a trips fact table with dates, zones and payment types; an inactive relationship (via `USERELATIONSHIP`) for dropoff zones
- **DAX measures:**

| Measure | What it gives |
|---|---|
| `Trips` | Number of trips |
| `Revenue` | Sum of `total_amount` |
| `Average per Trip` | Revenue divided by trips |
| `Trips LY` | Same period one year earlier (`SAMEPERIODLASTYEAR`) |
| `Trips YoY %` | `DIVIDE([Trips] - [Trips LY], [Trips LY])` |
| `Revenue YTD` | Revenue from 1 January to the end of the period (`TOTALYTD`) |
| `% of Trips` | Share of trips across all zones |
| `Dropoff Trips` | Trips counted by where they end |
| `Card Tip %` | Tips as a share of fares, card payments only |

- **Design:** single-select year tiles, Top 10 filters, conditional formatting, and a page filter on the Story page

## Repository contents

```
├── Data/                      # source data (1-in-500 sample)
├── Screenshots/               # images of the report pages
├── Lumi_pr.pbix               # the Power BI report
├── Shahim_analysis_fin.pdf    # summary slides for the fleet owner
└── README.md
```

## How to use

1. Open `Lumi_pr.pbix` in Power BI Desktop.
2. On Overview and Places, choose a year with the tiles (the report opens on 2020).
3. The Story page is filtered to 2020.
4. For a quick read without Power BI, open `Shahim_analysis_fin.pdf` or look in `Screenshots/`.

## A note on the sample

The numbers come from a 1-in-500 sample, so **totals are sample counts**: multiply by 500 to estimate
real totals (48,791 trips is about 24.4 million real trips). Percentages such as -71% are not
affected by the sampling, but small zones have very few trips and should not be over-read.

## Tools

Power BI, Power Query, DAX

## Author

**Shahim Al-Rhahleh**, Data Analyst
[LinkedIn](https://www.linkedin.com/in/shahim-rhahleh-7b7350288/) · [GitHub](https://github.com/Shahim04)
