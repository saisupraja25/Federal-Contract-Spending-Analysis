# FY2026 Federal Contract Intelligence Dashboard
### Built by Joseph Benson | Benson Analytics

An interactive 3-page Power BI dashboard analyzing 1,099,231 federal 
contract records from USASpending.gov. Built to give government contractors, 
policy analysts, and procurement teams instant visibility into agency spending 
behavior, contractor performance, and contract risk — without a single 
spreadsheet.

---

## The Business Problem

Government contractors and policy teams make multi-million dollar strategic 
decisions about which agencies to pursue, which competitors to track, and 
where contract risk is concentrated — with no single tool that shows them 
the full picture.

This dashboard answers the three questions they ask most:
- **Which agencies are spending the most and where is it trending?**
- **Who is winning contracts at each agency and in what industries?**
- **Which contractors dominate the market and where are they located?**

---

## Dashboard Pages

### Page 1 — Agency Overview
A high-level portfolio view of all federal contract spending.

- 4 KPI cards: Total Obligated Value, Contract Count, 
  Avg Contract Value, High Risk Contracts
- Top 25 agencies by total obligated value
- Spending trend over time (2021–2026)
- Interactive agency slicer controlling all visuals

### Page 2 — Agency Deep Dive
Select any agency and every visual updates instantly.

- Monthly spending trend for selected agency
- Contract size breakdown (Large/Mid/Small)
- Top 10 contractors for selected agency
- Top 10 industries by obligated value
- Risk flag distribution (HIGH/MEDIUM/LOW/EXPIRED)

### Page 3 — Contractor Intelligence
A full competitive intelligence view of the contractor landscape.

- Top contractors by total award value
- Contract count, total obligated, and avg contract value per contractor
- Geographic map of contractor locations sized by spend
- Award type breakdown (Delivery Order, BPA Call, Purchase Order, 
  Definitive Contract)

---

## Sample Output

### Page 1 — Agency Overview
![Agency Overview](screenshots/page1_agency_overview.png)

### Page 2 — Agency Deep Dive
![Agency Deep Dive](screenshots/page2_agency_deep_dive.png)

### Page 3 — Contractor Intelligence
![Contractor Intelligence](screenshots/page3_contractor_intelligence.png)

---

## Key Findings

| Metric | Value |
|---|---|
| Total Obligated Value | $110.23 Billion |
| Total Contract Records | 1,099,231 |
| Average Contract Value | $100,275 |
| High Risk Contracts | 23,000+ |
| Top Agency | Department of Defense |
| Top Contractor | The Boeing Company ($7.4B) |
| Dominant Award Type | Delivery Order (67%) |

---

## Tech Stack

| Layer | Tool |
|---|---|
| Dashboard | Microsoft Power BI Desktop |
| Data source | Python pipeline (automated-report-generator) |
| Raw data | USASpending.gov FY2026 All Contracts |
| Records processed | 1,099,231 |
| File format | .pbix |

---

## Data Source

**USASpending.gov** — FY2026 All Contracts Full Dataset
Downloaded from: usaspending.gov/download_center/award_data_archive

This dashboard connects to a cleaned CSV exported from the
automated-report-generator pipeline (Portfolio Project 1).

> Raw data files are not included in this repository due to size.
> Download directly from USASpending.gov and run the
> automated-report-generator pipeline to reproduce the data.

---

## How to Open

**1.** Install Power BI Desktop (free) from microsoft.com/power-bi

**2.** Clone this repository
```bash
git clone https://github.com/SuperJoeTendo/federal-contract-intelligence.git
```

**3.** Run the data pipeline from Portfolio Project 1 to generate
the CSV, or download the FY2026 contracts data from USASpending.gov

**4.** Open `FY2026 Federal Contract Intelligence.pbix` in Power BI Desktop

**5.** Update the data source path:
- Home → Transform Data → Data Source Settings
- Update path to your local CSV file
- Click Close & Apply

---

## Related Projects

This dashboard is Part 3 of a three-project data analytics portfolio:

| Project | Description | Repo |
|---|---|---|
| Project 1 | Automated Contract Report Pipeline | automated-report-generator |
| Project 2 | Federal Spending Forecast ML Model | federal-spending-forecast |
| Project 3 | Contract Intelligence Dashboard | federal-contract-intelligence |

Each project builds on the same USASpending.gov dataset, demonstrating 
a complete data workflow: **ingest → model → visualize**.

---

## About

Built by **Joseph Benson** as Portfolio Project 3 in a data analytics 
consulting portfolio demonstrating Python automation, machine learning, 
and executive-level data visualization on real government data.

- LinkedIn: linkedin.com/in/josephbenson11
- GitHub: github.com/SuperJoeTendo
- Email: jbenso11@yahoo.com

---

*This project uses publicly available federal contract data from 
USASpending.gov. No proprietary or sensitive data is included 
in this repository.*# Federal-Contract-Spending-Analysis
