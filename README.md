# Indian Gaming Platform Analytics Dashboard (Excel)

An interactive Excel dashboard analyzing player sessions, revenue, platform performance, and suspicious activity across 500 gaming sessions.

## Screenshot

![Indian Gaming Platform Analytics Dashboard](screenshots/dashboard.png)

## Key KPIs

- **Total Sessions**: 500
- **Active Players**: 489
- **Total Revenue**: $2,631.27
- **ARPU**: $5.38
- **Avg. Duration**: 90.64 min
- **Suspicious Rate**: 20.60% (103 flagged sessions)

## Key Insights

- **Console** leads in both sessions (**172**) and revenue (**$1,017.64**), ahead of Mobile (**167** / **$848.79**) and PC (**161** / **$764.84**).
- **North** (**96**) and **West** (**93**) drive the highest session volume, while **East** records the most flagged suspicious sessions (**21**).
- **72%** of sessions completed (**360/500**); the remainder exited early (**52**), stayed incomplete (**45**), or crashed (**43**).
- Revenue peaked in **May ($590.20)** and **February ($586.93)**.

## Sheets Included

- **Gaming_Case_Study_Excel_Dataset**: 500 session records with calculated columns (`Year-Month`, `Is Completed`).
- **Pivot**: Pivot tables and charts by Region, Platform, Session Status, Month, and Suspicious Flag.
- **Dashboard**: Interactive summary with KPI cards, charts, and slicers (Game Name, Platform, Region, Purchase Type, Player Type, Session Date).

## Built With

- Microsoft Excel (Pivot Tables, Pivot Charts, Slicers, Formulas)

## How to Open

Download `Gaming_data_excel_project.xlsx` and open it in **Microsoft Excel** (2010 or later) to use the interactive slicers and filters.
