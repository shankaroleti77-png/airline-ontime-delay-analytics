# Airline On-Time Performance & Delay Analytics (India Domestic, 2025)

An Excel and Power BI analytics project that answers one question: **which airlines run on time, and what causes delays?**

> **Note:** the dataset is simulated for learning and portfolio purposes. Airline names are used for illustration only, distances are approximate, and the results do not reflect real airline operations or fares.

## Project Overview
- **Scope:** 5,000 simulated domestic flights across 5 airlines, 8 airports and 20 routes (January to December 2025)
- **Airlines:** IndiGo, Air India, Air India Express, SpiceJet, Akasa Air
- **Airports:** Delhi, Mumbai, Bengaluru, Hyderabad, Chennai, Kolkata, Ahmedabad, Goa
- **Focus areas:** on-time performance, delay causes, cancellations, load factor, revenue and time-of-day patterns

## Key Findings
- On-time performance is about **69%**, and about **1.3%** of flights are cancelled
- Delayed flights run late by about **40 minutes** on average
- **Akasa Air** is the most punctual (about 79% on time); **SpiceJet** is the least (about 55%)
- **Late aircraft** cause the most lost time (about 40% of delay minutes), followed by **air traffic control** (about 23%)
- **August** is the worst month (about 41% of flights delayed); **March** is the best (about 24%)
- **Evening** departures are delayed about 38% of the time, against about 21% for early morning
- **Mumbai** is the most delay-prone origin airport (about 38% of flights delayed)
- Cancellations cost an estimated **Rs 5.5 crore** in lost revenue

## Dashboard Visuals
| Visual | What it shows |
|---|---|
| Line chart | Monthly on-time %, and average arrival delay by airline |
| Doughnut chart | Delay minutes by cause |
| Pie chart | Flight status mix (on time, delayed, cancelled) |
| Bubble chart | Load factor vs on-time % by airline (size = flights) |
| Radar chart | Airline profile index across five metrics |
| Stacked area chart | Delayed flights by cause and month |
| Bar charts | Delay % by time slot and by origin airport |
| Scatter chart | Airport traffic vs delay % |
| Heatmap | Delay % by airline and month |

## Repository Structure
```
airline-ontime-delay-analytics/
├── excel/Airline_OnTime_Delay_Analytics.xlsx
├── powerbi/[your_dashboard_name].pbix
├── screenshots/
└── README.md
```

## Excel Workbook Sheets
- **Dashboard:** KPI cards, 10 charts and a heatmap
- **Analysis:** formula-driven summary tables (SUMIFS, COUNTIFS, AVERAGEIFS)
- **Insights:** findings and recommendations
- **PowerBI Guide:** build steps and DAX measures
- **Data:** the 5,000-flight dataset with calculated columns

## Data Dictionary
| Column | Description |
|---|---|
| Flight ID | Unique flight identifier |
| Date | Flight date |
| Airline, Origin, Destination | Carrier and route |
| Distance (km) | Approximate route distance |
| Dep Hour | Scheduled departure hour |
| Aircraft, Seats, Passengers | Aircraft type, capacity and passengers carried |
| Avg Fare (Rs) | Average ticket fare |
| Dep Delay, Arr Delay (min) | Departure and arrival delay in minutes |
| Status | On Time, Delayed (15+ minutes late) or Cancelled |
| Delay / Cancel Cause | Weather, Air Traffic Control, Technical, Crew, Late Aircraft, Security |
| Load Factor | Passengers divided by seats |
| Revenue (Rs) | Passengers multiplied by average fare (0 if cancelled) |

## Main DAX Measures
- **On-Time %** = operated flights minus delayed flights, divided by operated flights
- **Delay %** and **Cancellation %**
- **Avg Arrival Delay** and **Total Delay Minutes**
- **Avg Load Factor**
- **Revenue (Rs Cr)**

## Recommendations
1. Add turnaround buffer time in the evening, when delays build up through the day
2. Prepare contingency plans for monsoon and winter-fog months
3. Improve technical reliability on the weakest-performing airlines
4. Place schedule-critical flights in early-morning slots

## Tools Used
Microsoft Excel, Power BI Desktop, DAX

## Limitations
- The data is simulated, so findings illustrate the analysis method and not real airline performance
- Distances and fares are approximate

## Author
[oleti shankar] | [https://www.linkedin.com/in/oleti-shankar/]
