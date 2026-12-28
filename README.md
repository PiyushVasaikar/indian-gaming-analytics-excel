# Indian Gaming Platform Analytics Dashboard (Excel)

An interactive Microsoft Excel dashboard analyzing **500 player sessions** across games, platforms, regions, revenue, and suspicious activity.

## Screenshot

![Indian Gaming Platform Analytics Dashboard](screenshots/dashboard.png)

## Project Overview

This workbook turns raw gaming session logs into an executive-ready, interactive dashboard using structured Excel Tables, helper formulas, Pivot Tables, Pivot Charts, and Slicers.

## Key KPIs

| Metric | Value |
| --- | --- |
| Total Sessions | **500** |
| Active Players | **489** |
| Total Revenue | **$2,631.27** |
| ARPU (Avg. Revenue Per User) | **$5.38** |
| Avg. Session Duration | **90.64 min** |
| Suspicious Session Rate | **20.60%** (103 flagged) |

## Performance Breakdown

### By Platform

| Platform | Sessions | Total Revenue ($) |
| --- | --- | --- |
| Console | 172 | $1,017.64 |
| Mobile | 167 | $848.79 |
| PC | 161 | $764.84 |
| **Total** | **500** | **$2,631.27** |

### By Region & Suspicious Activity

| Region | Normal | Suspicious | Total Sessions |
| --- | --- | --- | --- |
| North | 80 | 16 | 96 |
| West | 75 | 18 | 93 |
| East | 59 | 21 | 80 |
| South | 64 | 16 | 80 |
| North-East | 58 | 18 | 76 |
| Central | 61 | 14 | 75 |
| **Total** | **397** | **103** | **500** |

### By Session Status

| Status | Sessions | Share |
| --- | --- | --- |
| Completed | 360 | 72.0% |
| Exited Early | 52 | 10.4% |
| Incomplete | 45 | 9.0% |
| Crashed | 43 | 8.6% |

### Monthly Revenue & Sessions

| Month | Sessions | Revenue ($) |
| --- | --- | --- |
| Jan | 95 | $336.86 |
| Feb | 77 | $586.93 |
| Mar | 67 | $361.04 |
| Apr | 76 | $459.50 |
| May | 101 | $590.20 |
| Jun | 36 | $129.59 |
| Dec | 48 | $167.15 |

## Key Insights

- **Console** leads both engagement (**172 sessions**) and monetization (**$1,017.64**, ~38.7% of total revenue).
- **North** (**96**) and **West** (**93**) generate the most sessions, while **East** has the highest suspicious count (**21** flagged sessions, ~26.3% of its traffic).
- **28% of sessions** do not finish cleanly (**140 of 500** exited early, stayed incomplete, or crashed), signaling clear stability and retention opportunities.
- Revenue peaks sharply in **May ($590.20)** and **February ($586.93)**.

## Recommendations

- **Audit suspicious traffic** starting with the **East** region (`21` flagged sessions) and long-duration sessions.
- **Investigate crashes & early exits** (`95` combined sessions) across Mobile, PC, and Console to improve completion rate.
- **Prioritize Console monetization** and replicate **February/May** promotional drivers in slower months.

## Workbook Structure

- **`Gaming_Case_Study_Excel_Dataset`** — 500 session records across 16 columns (`Session ID`, `Player ID`, `Player Name`, `Game Name`, `Platform`, `Region`, `Session Date`, `Session Duration (min)`, `In-Game Purchase ($)`, `Purchase Type`, `Session Status`, `Player Type`, `Level Reached`, `Is Suspicious`, plus calculated columns).
  - `Year-Month`: `=TEXT([@[Session Date]], "yyyy-mm")`
  - `Is Completed`: `=IF([@[Session Status]]="Completed", 1, 0)`
- **`Pivot`** — Underlying Pivot Tables and charts for Region, Platform, Session Status, Suspicious Flag, and Monthly Trends.
- **`Dashboard`** — Final visual dashboard with 6 KPI cards, 5 charts, and 6 interactive slicers (`Game Name`, `Platform`, `Region`, `Purchase Type`, `Player Type`, `Session Date`).

## Built With

- Microsoft Excel (Excel Tables, Formulas, Pivot Tables, Pivot Charts, Slicers)

## How to Open

1. Download `Gaming_data_excel_project.xlsx`.
2. Open it in **Microsoft Excel** (2010 or later).
3. Use the slicers on the **Dashboard** sheet to filter by game, platform, region, purchase type, player type, or date.
