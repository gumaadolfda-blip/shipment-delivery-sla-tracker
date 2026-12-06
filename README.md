# Shipment & Delivery SLA Tracker Template (`NG Advisory Co.`)

An operational Excel workbook template built for logistics and supply chain teams to track shipment execution, On-Time Delivery (OTD) performance, delay exposure, freight spend in **AED**, and delay root causes across a 5-tab architecture.

## Workbook File
- **Saved Template:** `Shipment_Delivery_SLA_Tracker_Template.xlsx`

## Dashboard Preview
![Executive KPIs and Performance Tables](assets/dashboard-kpis-and-tables.png)

![Delay Root Cause Breakdown and SLA Charts](assets/dashboard-charts-and-root-cause.png)

## Key Capabilities & Tabs
- **Dashboard:** Executive KPI cards (`16` sample shipments logged, `62.5%` overall OTD, `6` delayed/at-risk shipments, `0.8` average delay days, and `241,350 AED` total freight spend), breakdown tables by **Transport Mode** (`Road`, `Sea`, `Air`, `Rail`) and **SLA Status** (`ON TIME`, `AT RISK`, `DELAYED`, `CANCELLED`), delay root-cause summary, and visual charts.
- **Start_Here:** Color-coding conventions (blue cells/text for manual inputs, auto-calculated formula columns, data validation dropdowns) and tab directory.
- **Shipments_Log:** Formula-ready execution log (`Rows 6–505`) tracking dispatch dates, promised ETAs, actual/reference dates, carrier IDs, modes, regions, priorities, freight costs, transit/variance/delay days, SLA status, lifecycle status, and delay root causes.
- **Carriers_&_Routes:** Carrier directory with contracted SLA targets and live `COUNTIF` / `COUNTIFS` / `AVERAGEIF` rollups from `Shipments_Log`.
- **Settings_&_KPIs:** Editable SLA grace buffer (`0` days), at-risk warning window (`1` day), target OTD SLA (`92.0%`), capacity setting (`500` rows), currency code (`AED`), and master dropdown lists.

## Additional Tab Previews
| User Guide (`Start_Here`) | Settings & Dropdown Lists (`Settings_&_KPIs`) |
| --- | --- |
| ![Start Here Guide](assets/start-here-guide.png) | ![Settings and KPIs](assets/settings-and-kpis.png) |

## Built By
**Guma Adolf** — Founder, **NG Advisory Co.** (UAE)  
Portfolio: [ng-advisory-co.streamlit.app](https://ng-advisory-co.streamlit.app) | GitHub: [github.com/gumaadolfda-blip](https://github.com/gumaadolfda-blip)
