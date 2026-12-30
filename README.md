# PhonePe Pulse — Data Visualisation and Exploration

An interactive geo-visualisation dashboard of PhonePe Pulse open data for India,
built in **Tableau Public** as an internship project.

## 🔗 Live dashboard

**[Open the live Tableau Public dashboard](https://public.tableau.com/views/PhonePePulseDataVisualisationandExploration2018-Q12022-Q4/1Overview)**

## Five findings (2018-Q1 – 2022-Q4)

1. **Most of the growth came at the end.** PhonePe recorded
   71,723,727,320 transactions worth ₹121.41 lakh crore over the five years,
   and 2022 alone contributed 39.30 billion of them — more than 2018–2021
   combined (32.42 billion). The average transaction was worth ₹1,692.69.
2. **What people pay for changed completely.** In 2018-Q1, recharge and bill
   payments were 54.0% of transactions and merchant payments only 4.0%. By
   2022-Q4 that had flipped: merchant payments were 54.6% and recharge and
   bills had fallen to 8.2%.
3. **The biggest type depends on whether you count payments or rupees.**
   Peer-to-peer payments are 40.6% of transaction count but 80.1% of the
   amount, while merchant payments are 46.2% of count and only 15.8% of
   amount — lots of small merchant payments, fewer but much larger transfers
   between people.
4. **Activity is concentrated in a few states.** The top 5 states account
   for 55.1% of all transactions. Maharashtra leads with 14.5%, followed by
   Karnataka (13.3%) and Telangana (12.7%), so the national picture is mostly
   the story of these states.
5. **The registered base grew even when transactions dipped.**
   Registered users rose 9.26×, from 46,877,326 in 2018-Q1 to 433,946,553 in
   2022-Q4. Transactions fell 10.7% in 2020-Q2, during the COVID-19 lockdown
   period — the only quarterly dip — but registered users still grew that
   quarter.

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

### Dashboard actions

The charts on each dashboard are linked, so exploring one chart updates the
others:

- **Overview** — clicking a state on the map filters the KPI cards, quarterly
  trend and top-states chart to that state; hovering a state highlights it in
  the top-states chart. The registered-users KPI stays national, because it
  is a national quarter-end snapshot with no state breakdown in that view.
- **Geo Explorer** — clicking a state on the transactions map filters the
  top-districts chart to that state; hovering a state on either map
  highlights the same state on the other map and in the district chart.
- **Users & Devices** — clicking a state on the registered-users map filters
  the device-brand chart to that state.
- **Transactions** — clicking a state in the top-states chart filters the
  quarterly trend and transaction-type mix to that state.
- **Growth & Rankings** — clicking a state in the state-growth chart filters
  the top-districts chart to that state, and hovering highlights its
  districts.

Clearing the selection (clicking the state again, or pressing Esc) removes
the filter and restores the all-India totals.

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
  Tableau Public Edition, or use the live Tableau Public dashboard linked
  above (no install needed)

## Limitations

- Data ends at 2022-Q4 (brand data at 2022-Q1)
- Registered users are not active users; app opens, demographics and revenue
  are not present in the supplied dataset
- Tableau Public workbooks and their data are public — appropriate here
  because PhonePe Pulse is published open data

## Author

Wangyal Dorjee Bhutia — internship project, built with Tableau Public
web authoring on Debian.
