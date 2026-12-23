# PhonePe Pulse — Data Visualisation and Exploration

An interactive geo-visualisation dashboard of PhonePe Pulse open data for India,
built in **Tableau Public** as an internship project.

## 🔗 Live dashboard

**[Open the live Tableau Public dashboard](https://public.tableau.com/views/PhonePePulseDataVisualisationandExploration2018-Q12022-Q4/1Overview)**

## Headline findings (2018-Q1 – 2022-Q4)

- **71,723,727,320 transactions** worth **₹121,405,928,105,736** (₹121.41 lakh crore)
- Average ticket value: **₹1,692.69**
- **433,946,553 registered users** at 2022-Q4 (quarter-end snapshot, up from
  46,877,653 in 2018-Q1 — a 9.26× increase)
- Merchant payments rose from **4.0%** of transaction count in 2018-Q1 to
  **54.6%** in 2022-Q4, while recharge & bill payments fell from 54.0% to 8.2%
- Maharashtra, Karnataka and Telangana lead overall; the top 5 states account
  for **55.2%** of all transactions
- 2022 alone recorded more transactions than 2018–2021 combined; the only
  quarterly dip was 2020-Q2, during the COVID-19 lockdown period
- Device brands (to 2022-Q1): Xiaomi leads with 23.71% share, followed by
  Vivo (20.71%) and Samsung (17.67%)

## Dashboards

The Tableau workbook contains five dashboards and 14 worksheets:

1. **Overview** — KPI cards, India state map, quarterly trend, top states
2. **Geo Explorer** — state maps (transactions and registered users) and top districts
3. **Transactions** — quarterly trend, transaction-type mix, top states
4. **Users & Devices** — registered-users trend and map, device-brand share
5. **Growth & Rankings** — national YoY growth, state YoY growth, top districts

### Dropdown controls (10)

Year · Quarter · Year Quarter · State · District · Transaction Type · Brand ·
Metric Selector · Top N · State Type

## Repository structure

```text
dashboard/
  PhonePe_Pulse_Tableau_Dashboard.twbx      Tableau packaged workbook (backup)
  PhonePe_Pulse_Interactive_Dashboard.html  Standalone interactive dashboard replica
data/
  PhonePe_Pulse_Tableau_Data.xlsx           Tableau-ready extracts (6 sheets)
  Transactions_State.csv                    State × quarter × transaction type
  Map_District.csv                          District × quarter transactions + users
  Users_Brand.csv                           State × quarter × device brand
  Growth_State.csv                          State growth (QoQ/YoY precomputed)
  Growth_National.csv                       National growth (QoQ/YoY precomputed)
  Top_Districts.csv                         Top districts per state-quarter
docs/
  PhonePe_Pulse_Project_Report.pdf          Full project report
  PhonePe_Pulse_Presentation.pptx           Presentation with speaker notes
  PhonePe_Pulse_Tableau_Build_Guide.pdf     Step-by-step Tableau build guide
  PhonePe_Pulse_Tableau_Build_Guide.md      Build guide (Markdown source)
```

## Data and methodology

- Source: [PhonePe Pulse](https://www.phonepe.com/pulse/) open data, supplied
  as six preprocessed CSVs (aggregated/map/top × transaction/user)
- Coverage: 36 states/UTs, 732 districts, 2018-Q1 to 2022-Q4
  (device-brand data ends at 2022-Q1)
- The six files were cleaned and merged into flat, Tableau-ready extracts;
  growth rates (QoQ/YoY) were precomputed so they stay correct under filters
- Transaction count and amount are additive across quarters; registered
  users and brand users are quarter-end **snapshots** and are never summed
  across quarters
- Cross-check: aggregated and map transaction totals match exactly
  (71,723,727,320 transactions)

## How to explore locally

- Open `dashboard/PhonePe_Pulse_Interactive_Dashboard.html` in any browser —
  it works offline with the India choropleth and working dropdown filters
- Open `dashboard/PhonePe_Pulse_Tableau_Dashboard.twbx` in Tableau Desktop /
  Tableau Public Edition, or follow `docs/PhonePe_Pulse_Tableau_Build_Guide.pdf`
  to rebuild it in Tableau Public web authoring (no install needed)

## Limitations

- Data ends at 2022-Q4 (brand data at 2022-Q1)
- Registered users are not active users; app opens, demographics and revenue
  are not present in the supplied dataset
- Tableau Public workbooks and their data are public — appropriate here
  because PhonePe Pulse is published open data

## Author

Wangyal Dorjee Bhutia — internship project, built with Tableau Public
web authoring on Debian.
