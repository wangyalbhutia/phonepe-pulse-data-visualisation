# PhonePe Pulse Data Visualisation and Exploration

## Step-by-step Tableau Public build guide (browser only, Debian 13)

**Internship project:** PhonePe Pulse Data Visualization and Exploration (fintech)
**Source workbook:** `PhonePe_Pulse_Tableau_Data.xlsx`
**Coverage:** 2018-Q1 to 2022-Q4 (20 quarters) · 36 states/UTs · 732 districts · 5 transaction types · 20 device brands
**Theme:** PhonePe purple, primary `#5F259F`
**Route:** Tableau Public **web authoring** in your browser — nothing to install. The problem statement allows Tableau or Power BI; this is the Tableau route, chosen because you use Debian 13 and Tableau Desktop / Power BI Desktop are not native Linux applications.

This guide assumes you have never used Tableau. Work through it in order: create the account (Section 1), start web authoring and upload the data (Section 2), set geographic roles and test the India map honestly (Section 3), create parameters and calculated fields (Sections 4–5), wire up the 12 dropdowns (Section 6), build each worksheet (Section 7), assemble five dashboards (Section 8), then publish, download a backup and run the pre-submission checklist (Sections 9–10). Troubleshooting is Section 11; sources are listed in Section 12.

> **Read this first — Tableau Public is public.** Everything you publish to Tableau Public, including the underlying data extract, is accessible to anyone on the internet, and by default anyone can download the workbook (`.twbx`) and its data. Hiding a viz only removes it from your profile page; anyone with the URL can still open it. There is no private option. That is acceptable here **only because PhonePe Pulse is published open data** — never upload personal, institute-internal or client data to this account. See Section 9.1 and the Tableau Public FAQ [1].

> **Honest note on saving.** In web authoring there is no local "Save" file while you work: **Publish / Publish As is the save**, and it saves to your public profile. Publish early (even a half-built workbook, hidden from your profile if you prefer) and re-publish after each dashboard, so a browser crash never costs you more than one sheet. At the end you will download the `.twbx` from the published viz as your submission backup (Section 9.4).

### Headline numbers your finished workbook must reproduce

| KPI | Value | Where it comes from |
|---|---|---|
| Total transactions (2018-Q1–2022-Q4) | **71,723,727,320** | `SUM(TransactionCount)` in `Transactions_State` (all filters cleared) |
| Total transaction amount | **₹121,405,928,105,735** (₹121.41 lakh crore) | `SUM(TransactionAmount_INR)` in `Transactions_State` |
| Average ticket value | **₹1,692.69** | Total amount ÷ total transactions — never an average of averages |
| Registered users (2022-Q4 snapshot) | **433,946,553** | `RegisteredUsers` for **2022-Q4 only** in `Growth_National` |
| Registered users (2018-Q1 snapshot) | 46,877,653 | Same, for 2018-Q1 only |
| Brand users (2022-Q1, latest brand quarter) | 372,950,627 | `SUM(BrandUserCount)` in `Users_Brand` for 2022-Q1 only |
| Transaction types | 5 | Merchant payments, Peer-to-peer payments, Recharge & bill payments, Financial Services, Others |
| Device brands | 20 | Xiaomi, Samsung, Vivo, Oppo, Realme, Apple, OnePlus, … |

> **WARNING — registered users and brand users are snapshots, never sums.** `RegisteredUsers` is the size of the registered base at the end of that quarter; the 2022-Q4 value already includes everyone counted in earlier quarters. If you drag `RegisteredUsers` into a view and let Tableau sum it across 20 quarters you will get a number roughly ten times too large — the single most common error in this project. The same applies to `BrandUserCount`. Every user calculation in Section 5 therefore pins the view to **one quarter** (latest-quarter logic, Section 5.6). By contrast, `TransactionCount` and `TransactionAmount_INR` are **additive**: summing them across quarters, states, districts and types is correct.

> **WARNING — device-brand data ends at 2022-Q1.** `Users_Brand` covers 2018-Q1 to **2022-Q1 (17 quarters)**, not the full 20. Brand visuals will be blank for 2022-Q2 to 2022-Q4. That is a property of the source data, not a bug in your workbook. Label every brand visual "Brand data available to 2022-Q1" (Sections 7.9 and 11).

> **WARNING — Top_Districts is a subset.** `Top_Districts` holds only the top districts per state-quarter (about 79.84% of total transaction count). Never use it for national or state totals. Use `Transactions_State` for national/state/type totals, `Map_District` for all-district totals, and `Top_Districts` only for ranking visuals where a subset is intended.

### How this workbook is designed (and why)

- **One data source per sheet, no joins.** Each sheet of the Excel file is already at the exact grain its visuals need, with state, district, type/brand and period columns denormalised onto every row. Joining sheets together in Tableau (for example `Transactions_State` to `Map_District` on State + YearQuarter) would multiply rows — one state-quarter-type row would repeat once per district — and silently inflate every total. So each sheet becomes its own Tableau data source, and visuals never mix fields from two sources in one worksheet. Section 2.3 explains how to add them.
- **Growth is precomputed, deliberately.** `Growth_State` and `Growth_National` already contain `Count_QoQ`, `Amount_QoQ`, `Users_QoQ`, `Count_YoY`, `Amount_YoY`, `Users_YoY` and national-share columns as decimals (0.1409 means 14.09%). The alternative — Tableau table calculations (`LOOKUP`, percent-difference) — breaks the moment a user filters to a single quarter, because the previous quarter is filtered out of the view and the calculation has nothing to compare against. Precomputed columns are filter-proof, auditable in Excel, and identical for every viewer. The trade-off, which you should state in your report: growth is fixed at state/national grain, so there is no district-level or type-level growth in this workbook.
- **Parameters do the switching, filters do the slicing.** Five parameters (Metric Selector, Top N, Growth Comparison, Map Level, Ranking Basis) change *what* a visual shows; seven filter dropdowns change *which rows* it shows. Together they are the 12 dropdowns the brief requires (Section 6).

---

## 1. Create your Tableau Public account

You need a free Tableau Public account. A personal email address is fine — unlike the Power BI Service, Tableau Public does not require a work/school account.

1. In your browser (Firefox or Chromium on Debian 13 both work; use a desktop/laptop window, as web authoring is not supported on phones/tablets [1]), go to `public.tableau.com`.
2. Click **Sign In** (top right), then the sign-up / create-account link on that page. Tableau's beginner guide describes the same route: sign up from the **Sign In** button, complete the form, and the account is free [2].
3. Enter your name, email address and a password, and submit. Use an email address you will still have at submission time — your assessor may be given the profile link, and password resets go to this inbox.
4. Open the activation/verification email and click the link promptly. (If it does not arrive, check spam; Tableau notes activation links can be re-triggered via **Forgot your password**, and support is `public@tableau.com` [1].)
5. Sign in and open your profile (profile icon → **My Profile**). Optionally add a photo, organisation (your institute) and a one-line bio such as "Data visualisation internship — PhonePe Pulse geo-dashboard". A tidy profile helps if the link is shared with assessors.
6. **Cookie tip:** if Tableau keeps signing you out, scroll to the footer of the Tableau Public home page → **Cookie Preferences** → enable **Functional Cookies** → **Save Settings**. Tableau states these cookies are required to preserve your sign-in session [1].

> **Before you upload anything, re-read the public-data warning** at the top of this guide. The dataset for this project is public open data, so publishing is fine. Do not reuse this workflow for any non-public file.

---

## 2. Start web authoring and upload the data

### 2.1 Create the workbook

1. Signed in at `public.tableau.com`, hover/click **Create** in the top navigation and choose **Web Authoring**. (Equivalently, on your profile page click **Create a Viz**.) This is the documented route into the browser editor [3][4].
2. A new blank workbook opens in the browser with a **Connect to Data** dialogue. Nothing is installed and nothing is saved yet.
3. Click **Upload from computer** and select `PhonePe_Pulse_Tableau_Data.xlsx` from your machine.
4. Tableau uploads the file and shows the **Data Source** tab: the workbook's sheets listed on the left, an empty canvas on the right. Wait for the upload/extract to finish before clicking around.

The Excel file contains these sheets — confirm all seven are listed:

| Sheet | Grain (one row per …) | Used for |
|---|---|---|
| `Transactions_State` | Quarter × State/UT × Transaction type | KPIs, state map, trend, type mix, top states |
| `Map_District` | Quarter × State/UT × District (732 districts) | District bars, district detail |
| `Users_Brand` | Quarter × State/UT × Device brand (to 2022-Q1) | Brand share and brand trend |
| `Growth_State` | Quarter × State/UT, with precomputed QoQ/YoY and national shares | State growth, share of India, users by state |
| `Growth_National` | Quarter (one row per quarter, 20 rows) | National KPIs, national growth, registered-users trend |
| `Top_Districts` | Quarter × State/UT × Top district, with `RankInState_Transactions` and `RankInState_Users` | Top-district rankings |
| `README_Data_Dictionary` | Documentation | Read it; do **not** build visuals from it |

Columns are exactly as specified for the project; for example `Transactions_State` is `Country, State, StateType, Year, Quarter, YearQuarter, QuarterStartDate, TransactionType, TransactionCount, TransactionAmount_INR, AvgTicketValue_INR`, and `Growth_State` adds `RegisteredUsers`, the six QoQ/YoY decimals and `ShareNationalCount/Amount/Users` decimals. `Country` is `India` on every row — it looks redundant, but it is what disambiguates Indian states from same-named places elsewhere when Tableau geocodes (Section 3).

### 2.2 First data source: Transactions_State

1. On the Data Source tab, drag **`Transactions_State`** from the left-hand list onto the canvas. Do not drag a second sheet next to it — no joins, no relationships, no unions in this workbook.
2. Click **Update Now** if Tableau shows it, and check the preview grid: column names across the top, sensible values below, no blank first row. If the preview looks shifted or merged, stop and check the Excel sheet itself rather than trying to fix it in Tableau.
3. Rename the data source so you can tell sources apart later: click the data-source name at the top of the Data Source tab (it will look like `Transactions_State (PhonePe_Pulse_Tableau_Data)`) and rename it to exactly **`Transactions_State`**. If the rename control is not obvious in your UI version, right-click the source name in the Data pane once you reach a worksheet and choose **Rename**.
4. Click the **Sheet 1** tab at the bottom. Tableau creates a data extract (a short "creating extract" pause is normal) and shows the worksheet editor: **Data** pane on the left (dimensions above the line, measures below), **Columns / Rows** shelves at the top, **Marks** card, and **Filters / Pages** shelves.

### 2.3 Add the remaining five data sources (one per sheet)

Repeat for each remaining data sheet. The pattern is: add a **new** data source, upload the **same** Excel file again, drag **one** sheet, rename the source to the sheet name.

1. In the worksheet editor, open the **Data** menu → **New Data Source** (in some UI versions this is the cylinder-with-plus icon at the top of the Data pane).
2. In **Connect to Data**, choose **Upload from computer** and select `PhonePe_Pulse_Tableau_Data.xlsx` again. Uploading the same file several times is expected in this design; each upload becomes an independent source containing one sheet.
3. Drag exactly one sheet onto the canvas — first `Map_District` — check the preview, rename the source to `Map_District`, then return to a worksheet tab.
4. Repeat for `Users_Brand`, `Growth_State`, `Growth_National` and `Top_Districts`. Do **not** create a source for `README_Data_Dictionary`.
5. You should now have six data sources, each named after its sheet. In the Data pane, the active source is shown at the top with a dropdown to switch; fields below belong to the active source only. **This is the most important habit in the whole build: before dragging any field, check which data source is active.** Half of all "my numbers are wrong / my filter does nothing" problems are simply the wrong source being active.

> **Why not one source with all six sheets related together?** Because the sheets overlap in grain. `Transactions_State` already sums to the national total; `Map_District` also sums to (the same) national total; `Top_Districts` sums to a subset. Relating or joining them would either double-count or force Tableau to blend at a grain that does not exist (there is no district × transaction-type row anywhere in the data). Separate sources keep every total honest and every worksheet single-sourced. The cost is that filters apply within a source, so Section 6 shows how to scope each dropdown and where a matching filter card per source is needed.

### 2.4 Check field types in every source

Tableau guesses types from the Excel values. For each source, switch to it in the Data pane and verify (click the small icon left of a field name to change type/role):

| Field(s) | Should be | Notes |
|---|---|---|
| `Country`, `State`, `StateType`, `District`, `TransactionType`, `Brand`, `YearQuarter` | String, **Dimension** (blue) | `YearQuarter` values look like `2022-Q4` |
| `Year`, `Quarter` | Number, **Dimension** (blue) | If Tableau makes them green measures, right-click → **Convert to Dimension**. You will filter on them, never sum them |
| `QuarterStartDate` | **Date**, Dimension | First day of the quarter, e.g. `2022-10-01`. This is your chronological sort key (Section 2.5) |
| `TransactionCount`, `RegisteredUsers`, `BrandUserCount`, `RankInState_Transactions`, `RankInState_Users` | Number, Measure (green) | Counts; ranks are only ever filtered/compared, never summed |
| `TransactionAmount_INR`, `AvgTicketValue_INR` | Number, Measure | Rupees. `AvgTicketValue_INR` is a per-row average — see the warning in Section 5.1 before using it |
| `BrandShare`, `Count_QoQ`, `Amount_QoQ`, `Users_QoQ`, `Count_YoY`, `Amount_YoY`, `Users_YoY`, `ShareNationalCount`, `ShareNationalAmount`, `ShareNationalUsers` | Number, Measure | **Decimals**: `0.1409` = 14.09%. Format as percentage when displayed (Section 5.7); never multiply by 100 in a calculation and then also format as % |

Also hide fields you will never drag, to keep the Data pane readable for assessors: right-click a field → **Hide**. Good candidates in every source: `Country` (after Section 3 — it must stay available for geocoding, and hidden fields still work), and in `Transactions_State` the raw `AvgTicketValue_INR` once your calculated average exists. Do not hide anything you still need for filters.

### 2.5 Sort YearQuarter chronologically

`YearQuarter` is text. Values like `2018-Q1` … `2022-Q4` happen to sort correctly alphabetically, but do not rely on luck — and never sort quarters by a measure by accident.

- **Preferred:** use `QuarterStartDate` wherever order matters. On trend axes, drag `QuarterStartDate`, set it to **Quarter** (continuous, green) or exact date, and format the axis labels as `2022-Q4` style if offered, otherwise `Q4 2022`. Dates cannot sort out of order.
- **For the Year-Quarter dropdown and any text axis:** right-click `YearQuarter` in the Data pane → **Default Properties → Sort** → **Manual**, and drag the 20 values into order `2018-Q1` to `2022-Q4` (they will probably already be in order; confirm and click OK). Repeat in each data source you use `YearQuarter` from — sort settings are per-source, per-field.
- In a finished view, the sort buttons in the toolbar (ascending/descending) sort by the measure; if a trend ever zig-zags between years, a measure-sort has crept in — clear it via the axis dropdown → **Sort → Data source order / by field `QuarterStartDate`**.

### 2.6 Publish a first checkpoint now

Before building anything else, save your progress the only way web authoring allows:

1. Click **Publish As** (top right; also under **File → Publish As**) [3].
2. Name it exactly: `PhonePe Pulse — Data Visualisation and Exploration`
3. Click **Publish**. The workbook now exists on your profile. You will re-publish over it repeatedly; publishing again from the same editing session updates the same viz.
4. If you do not want the half-built version visible on your profile page, open your profile, find the viz, and use its **More Actions (…)** menu to hide it. Remember: hidden means unlisted, not private [1].

![Workbook design: six single-sheet data sources feeding worksheets and five dashboards](tableau_design.png)

*Figure 1 — Design at a glance: one data source per sheet, no joins; parameters switch metrics, filters slice rows; five dashboards present the same worksheets.*

---

## 3. Geographic roles and the India map — test before you build

This is the highest-risk part of the project, so do it second, while changing approach is still cheap. Tableau has a built-in geocoding database: assign a field a **geographic role** and Tableau looks up latitude/longitude (and, for states, boundary polygons) from its own place list [5][6]. Tableau supports worldwide countries, states/provinces and *some* second-level administrative districts (county-equivalents) [6]. Indian districts were added as county-equivalents back in Tableau 9.3 [7], but that list is old relative to this dataset: districts have been created, split and renamed since, and this dataset has 732 district names including duplicates across states (for example `Central` in Delhi) and newer names such as `Medchal Malkajgiri`. **Plan on the state map being the geo-visualisation, district bars being the district view, and a district map being an optional experiment** — not the other way round.

### 3.1 Assign geographic roles

Do this in `Transactions_State` first, then repeat in `Map_District`, `Users_Brand`, `Growth_State` and `Top_Districts` (roles are per-source):

1. In the Data pane, click the data-type icon to the left of **`Country`** → **Geographic Role → Country/Region**. A small globe icon appears next to the field.
2. Do the same for **`State`** → **Geographic Role → State/Province**.
3. Leave **`District`** as a plain dimension (no geographic role) in `Map_District` and `Top_Districts`. This is deliberate: district is your ranking/filter dimension, and assigning County blindly invites hundreds of unknown/ambiguous matches. Section 7.6 describes the optional County experiment on a duplicate sheet.
4. `StateType` (`State` / `Union Territory`) stays a plain dimension — useful as a filter or colour split, not a place.

Always keep `Country` (= `India`) available to put on **Detail** in map views. It tells Tableau which country's states you mean and resolves ambiguity (there is more than one "Delhi" in the world) [5][8].

### 3.2 The state-name risk table (read before panicking)

Your 36 values use `&` ("Andaman & Nicobar Islands", "Jammu & Kashmir", "Dadra & Nagar Haveli & Daman & Diu") and post-2019/2020 administrative names. Tableau's place list generally uses "and" spellings and its vintage for the newest union territories is not something you can verify from documentation alone — Tableau does not publish a per-name recognition list for India. So treat the table below as a **risk forecast to test in Section 3.3**, not a guarantee either way. The 28 states with long-stable names (Andhra Pradesh, Arunachal Pradesh, Assam, Bihar, Chhattisgarh, Goa, Gujarat, Haryana, Himachal Pradesh, Jharkhand, Karnataka, Kerala, Madhya Pradesh, Maharashtra, Manipur, Meghalaya, Mizoram, Nagaland, Punjab, Rajasthan, Sikkim, Tamil Nadu, Tripura, Uttar Pradesh, West Bengal, and usually Telangana) are expected to geocode directly once `Country = India` is in the view.

| Value in your data | Risk | Why | First fix to try (Section 3.4) |
|---|---|---|---|
| `Telangana` | Low–medium | State since 2014; older place lists folded it into Andhra Pradesh | Alias field; check it is not merged into Andhra Pradesh |
| `Odisha` | Low | Renamed from Orissa in 2011; current lists use Odisha | Alias to `Orissa` only if unknown |
| `Uttarakhand` | Low | Renamed from Uttaranchal in 2007 | Alias to `Uttaranchal` only if unknown |
| `Delhi` | Medium | Tableau may expect the National Capital Territory name, or treat Delhi as a city | Keep `Country` on Detail; alias to `National Capital Territory of Delhi` / `Delhi NCT` variants |
| `Andaman & Nicobar Islands` | Medium | `&` vs "and"; island territory may be a point, not a polygon | Alias `&` → `and` |
| `Jammu & Kashmir` | Medium | `&` vs "and"; split from Ladakh only in 2019, so older polygons include Ladakh | Alias `&` → `and`; accept/annotate boundary vintage |
| `Ladakh` | Medium–high | Union territory only since 31 Oct 2019; may be missing or merged into Jammu & Kashmir | Alias field cannot invent a polygon — symbol-map fallback (Section 3.5) |
| `Dadra & Nagar Haveli & Daman & Diu` | High | Two former UTs merged 26 Jan 2020; Tableau may only know the two predecessors separately, and the name has two ampersands | Alias variants; likely symbol/bar fallback for this one UT |
| `Chandigarh`, `Puducherry`, `Lakshadweep` | Medium | Small territories; may geocode as points or be hard to see at India scale even when recognised | Symbol map layer / callout in tooltip; do not assume "invisible = unknown" |
| All other states | Low | Long-stable first-level names | `Country` on Detail |

Two honest consequences to state in your report if they occur: (1) a filled map may show a pre-2019 Jammu & Kashmir boundary including Ladakh, or pre-2020 Dadra/Daman boundaries — that is Tableau's basemap vintage, not your data; (2) tiny UTs can be correctly geocoded yet practically invisible in a choropleth, which is why the dashboard pairs the map with a ranked bar chart.

### 3.3 Test: build a throwaway map and count the unknowns

1. New worksheet, name it `TEST_Map` (you will delete or repurpose it later). Make sure the active data source is `Transactions_State`.
2. Double-click **`State`**. Tableau puts generated Longitude on Columns, generated Latitude on Rows and `State` on Detail, and draws a map [5].
3. Drag **`Country`** onto **Detail** on the Marks card.
4. Filter to one quarter so each state appears once: drag `YearQuarter` to **Filters**, tick only `2022-Q4`, OK.
5. Drag `SUM(TransactionCount)` onto **Colour**. Change the mark type (Marks card dropdown) to **Map** for a filled (choropleth) map; if it already shows filled states, leave it.
6. Look at the **bottom-right corner of the view**. If Tableau could not place some values, an indicator shows how many locations are **unknown** [5][8]. Click it to see which values are unknown/ambiguous. Write the list down — this is your actual geocoding result, and it belongs in your report's limitations section.
7. Zoom/pan to check the small territories (Goa, Chandigarh, Puducherry, Lakshadweep, Andaman & Nicobar) and the north (Jammu & Kashmir / Ladakh boundary).

Interpretation: 0 unknowns = proceed to Section 7.5 as written. A handful of unknowns (the usual outcome) = apply Section 3.4. Most states unknown = `Country` is missing from Detail or the geographic role is wrong; fix that before aliasing anything.

### 3.4 Fixing unknowns in web authoring: the alias calculated field

Important platform fact: Tableau's **Edit Locations** dialogue (Map → Edit Locations, matching unrecognised names to known places or typing latitude/longitude) is a **Desktop** feature; Salesforce's help states it is currently **not available in Web Authoring** and must be done in Tableau Desktop [8]. You are browser-only on Debian, so do not waste time hunting for that menu. Your in-browser equivalent is a **calculated field that renames values to the spellings Tableau expects**, then giving *that* field the State/Province role. Tableau's own guidance for unsupported names includes editing location names to match Tableau's names [6] — the calculated field does exactly that without touching the Excel file.

In `Transactions_State`, create a calculated field named **`State_MapName`** (Data pane dropdown arrow → **Create Calculated Field**; full mechanics in Section 5):

```text
CASE [State]
WHEN "Andaman & Nicobar Islands" THEN "Andaman and Nicobar Islands"
WHEN "Jammu & Kashmir" THEN "Jammu and Kashmir"
WHEN "Dadra & Nagar Haveli & Daman & Diu" THEN "Dadra and Nagar Haveli and Daman and Diu"
WHEN "Delhi" THEN "National Capital Territory of Delhi"
ELSE [State]
END
```

Then:

1. Assign `State_MapName` the geographic role **State/Province** (click its type icon → Geographic Role).
2. On `TEST_Map`, replace `State` on Detail with `State_MapName` (keep `Country` on Detail, keep original `State` on **Tooltip** so labels show your data's spelling).
3. Recheck the unknown count. Iterate: if a value is still unknown, try the next plausible spelling in the CASE (for Delhi, try plain `Delhi` with Country on Detail if the NCT name fails; for Dadra & Nagar Haveli & Daman & Diu, try `Dadra and Nagar Haveli` and accept that Daman & Diu may remain unfilled; for Odisha/Uttarakhand only if needed, `Orissa` / `Uttaranchal`).
4. Recreate the identical `State_MapName` field in `Growth_State` (for the users/growth map) — calculated fields do not travel between data sources. You do not need it in sources that never draw a map.

> **Do not edit the Excel file to fix spellings.** The Excel names are the project's canonical names and match the report, the Power BI version and the source data. Aliasing inside Tableau keeps one source of truth and makes the workaround visible and explainable to an assessor.

### 3.5 Fallbacks if a state/UT still will not geocode

In order of preference:

1. **Symbol map instead of filled map.** Keep mark type as circle/symbol with `State_MapName` on Detail and the metric on Size + Colour. Points geocode more forgivingly than polygons, small UTs become visible, and the view still reads as a geo-visualisation. Many published India dashboards use symbols for exactly this reason.
2. **Filled map + ranked bars side by side (the dashboard design in Section 8 already does this).** Even if one or two small UTs are unfilled, every state appears with its exact value in the adjacent bar chart, and the map tooltip/title notes the exception. No data is hidden.
3. **Bar ranking only, map demoted.** Only if geocoding fails broadly (it should not): present the state ranking bars as the geographic view, keep the map as a secondary sheet, and explain the platform limitation in the report. The brief asks for geo-visualisation; a symbol map satisfies it, so exhaust options 1–2 first.
4. **Custom geocoding / spatial files are out of scope here.** Importing custom geocoding or connecting spatial (GeoJSON/shapefile) data is Desktop-oriented functionality [6][9] and cannot be relied on in Tableau Public web authoring. Do not plan the submission around it.

Whatever happens, record the outcome (unknown count, which values, which alias/fallback you used) — Section 10's checklist asks for it, and assessors reward an honest limitations note over a silently incomplete map.

---

## 4. Parameters (create these five first)

Parameters are workbook-global: create each once, use it in calculated fields in any data source. Create them from the Data pane dropdown arrow (top of the Data pane) → **Create Parameter**. After creating each one, right-click it in the Data pane → **Show Parameter** so its control appears; you will later place these controls on dashboards as dropdowns.

| # | Parameter name (exact) | Data type | Allowable values | Current / default |
|---|---|---|---|---|
| 1 | `Metric Selector` | String | List: `Transaction Count`, `Transaction Amount`, `Avg Ticket Value`, `Registered Users` | `Transaction Count` |
| 2 | `Top N` | Integer | List: `5`, `10`, `15`, `20`, `36` (display as `Top 5` etc. if you set display names) | `10` |
| 3 | `Growth Comparison` | String | List: `QoQ`, `YoY` (display names `Quarter on quarter (QoQ)`, `Year on year (YoY)`) | `YoY` |
| 4 | `Map Level` | String | List: `State`, `District` | `State` |
| 5 | `Ranking Basis` | String | List: `Transactions`, `Registered Users` | `Transactions` |

Notes for a first-time user:

- A parameter by itself does nothing. It only takes effect where a calculated field, filter or reference line references it (Sections 5–7). If changing a parameter seems to do nothing, the view in front of you does not reference it — check the worksheet's fields before assuming Tableau is broken.
- Type the list values **exactly** as above, including capitalisation and spaces. Every CASE formula in Section 5 matches these strings character-for-character; a typo (`Transaction count`) silently falls through to the ELSE branch.
- For `Top N`, a list (rather than a free slider) keeps the control a tidy dropdown and prevents nonsense values like Top 731 districts on a state chart. `36` means "all states/UTs" on state rankings.
- Parameter controls are single-select dropdowns by design. That is correct for these five: a visual shows one metric, one growth basis, one map level at a time.

---

## 5. Calculated fields (copy-paste ready)

**Mechanics, once:** switch to the data source named in each sub-section, then Data pane dropdown arrow → **Create Calculated Field**, type the field name exactly, paste the formula, and click OK. If Tableau shows a red error, read it before closing — it almost always means a field name differs (check underscores: `TransactionAmount_INR`, `AvgTicketValue_INR`) or the wrong data source is active. Calculated fields belong to one data source; where the same logic is needed in two sources, this guide says so explicitly and you create it twice. That duplication is normal Tableau practice, not a mistake.

### 5.1 Average ticket value — the check that must always pass

In `Transactions_State`, create **`Avg Ticket Value (calc)`**:

```text
SUM([TransactionAmount_INR]) / SUM([TransactionCount])
```

> **Never use `AVG([AvgTicketValue_INR])`.** The Excel column is an average per row (per state-quarter-type). Averaging those averages weights Lakshadweep the same as Maharashtra and gives the wrong national figure. Total amount ÷ total count is correct at every filter combination, and with all filters cleared it must return **₹1,692.69**. That is your first correctness check. The Excel `AvgTicketValue_INR` column remains useful only as a row-level reference in tooltips/tables at full grain.

Create the same-named field in `Map_District`, `Growth_State`, `Growth_National` and `Top_Districts` (identical formula; all five sources have both columns).

### 5.2 Selected Metric — one CASE per source

This is the engine behind the Metric Selector dropdown. Because sources hold different columns, the formula differs slightly per source. Create **`Selected Metric`** in each source as follows.

In `Transactions_State` (no registered-users column here — users live in the Growth sources):

```text
CASE [Metric Selector]
WHEN "Transaction Count" THEN SUM([TransactionCount])
WHEN "Transaction Amount" THEN SUM([TransactionAmount_INR])
WHEN "Avg Ticket Value" THEN SUM([TransactionAmount_INR]) / SUM([TransactionCount])
WHEN "Registered Users" THEN NULL
ELSE SUM([TransactionCount])
END
```

In `Map_District`, `Growth_State` and `Top_Districts` (all have `RegisteredUsers`):

```text
CASE [Metric Selector]
WHEN "Transaction Count" THEN SUM([TransactionCount])
WHEN "Transaction Amount" THEN SUM([TransactionAmount_INR])
WHEN "Avg Ticket Value" THEN SUM([TransactionAmount_INR]) / SUM([TransactionCount])
WHEN "Registered Users" THEN SUM([RegisteredUsers])
ELSE SUM([TransactionCount])
END
```

> **Snapshot warning inside Selected Metric:** the `Registered Users` branch sums `RegisteredUsers` over whatever quarters pass the filters. It is only correct when the view is pinned to a single quarter (the map and ranking sheets in Section 7 are). If a user clears the Year-Quarter filter on a users view, the number inflates — that is why those sheets carry a fixed default quarter and a caption. For the headline KPI, use the dedicated latest-quarter logic in Section 5.6, not this field.

Also create a label field so titles/tooltips can name the current metric. In any one source (titles can reference it where used; recreate where needed), **`Selected Metric Label`**:

```text
[Metric Selector]
```

Use it in worksheet titles via the title editor's **Insert** menu, e.g. title text `States by <Selected Metric Label>`.

### 5.3 Share of total (%)

For share within the current view (for example a state's share of the filtered total, or a transaction type's share), create in `Transactions_State` **`Share of Selected Metric`**:

```text
SUM([TransactionCount]) / TOTAL(SUM([TransactionCount]))
```

`TOTAL` is a table calculation: it sums over the marks in the view, so the denominator follows your filters. When you use it, check its **Compute Using** setting (right-click the field in the view → Compute Using) points across the dimension you are sharing out (for example across `State`, or across `TransactionType`); the default Table (Across) is usually right for a simple bar chart, but verify the shares sum to 100%.

Prefer the **precomputed** shares where they exist, because they are filter-proof: `ShareNationalCount`, `ShareNationalAmount`, `ShareNationalUsers` in `Growth_State`, and `BrandShare` in `Users_Brand`. Display them directly (formatted as %) on single-quarter views. Do not sum them across quarters: a share is a ratio for one quarter, and summing 20 quarters of shares is meaningless. On a single-quarter sheet, if Tableau insists on aggregating, `AVG` of one row per state returns the value itself — but the clean approach is to keep the quarter filter at one quarter and say so in the caption.

### 5.4 Growth selector — QoQ/YoY without table calculations

In `Growth_State`, create **`Selected Growth`** (growth of whichever metric is selected, on whichever comparison is selected):

```text
CASE [Growth Comparison]
WHEN "QoQ" THEN
    CASE [Metric Selector]
    WHEN "Transaction Amount" THEN AVG([Amount_QoQ])
    WHEN "Registered Users" THEN AVG([Users_QoQ])
    ELSE AVG([Count_QoQ])
    END
WHEN "YoY" THEN
    CASE [Metric Selector]
    WHEN "Transaction Amount" THEN AVG([Amount_YoY])
    WHEN "Registered Users" THEN AVG([Users_YoY])
    ELSE AVG([Count_YoY])
    END
END
```

Create the identical field in `Growth_National`. Design notes you should be able to defend:

- The QoQ/YoY columns are **precomputed decimals** in Excel (Section "How this workbook is designed"). Selecting `YoY` simply displays `Count_YoY` etc.; no `LOOKUP` table calculation is involved, so filtering to 2022-Q4 alone still shows correct growth versus 2021-Q4.
- `AVG` is used because, on the intended single-quarter, one-row-per-state view, averaging one value returns that value. It is **not** a licence to average growth across quarters or states: an average of state growth rates is not national growth. National growth comes from `Growth_National` only. Keep growth sheets pinned to one quarter (default 2022-Q4) and caption them.
- `Avg Ticket Value` has no precomputed growth column, so it falls through to count growth. Caption growth sheets "Growth shown for transaction count / amount / users; average-ticket growth is not precomputed" or, simpler, instruct users to pick Count/Amount/Users on that dashboard. Do not invent ticket growth by dividing growth rates.
- Early quarters have blank growth (no previous quarter in 2018-Q1; no YoY until 2019-Q1). Blanks are correct — do not replace them with zero.

### 5.5 Top-N and ranking fields

**Top-N filter (preferred method, no formula):** on a ranking worksheet, drag the dimension (for example `State`) to **Filters**, open the **Top** tab, choose **By field**, set **Top** → parameter **`Top N`**, by `SUM(TransactionCount)` (or `Selected Metric` where the sheet is metric-switchable), descending. Parameter-driven Top filters re-evaluate when the dropdown changes. Remember the order of operations: Top filters are computed before ordinary dimension filters unless those are added to context — if a Top 10 looks wrong after filtering years, right-click the Year/YearQuarter filter pill → **Add to Context** (the pill turns grey) so the Top N is computed within the filtered period.

**Table-calculation alternative** (only if you need rank displayed as a number), in `Transactions_State` create **`Rank by Selected Metric`**:

```text
RANK(SUM([TransactionCount]))
```

and a boolean filter field **`In Top N`**:

```text
RANK(SUM([TransactionCount])) <= [Top N]
```

Drag `In Top N` to Filters and keep `True`. Table-calculation ranks depend on what is in the view (Compute Using, sorting, filters), which is exactly the fragility the precomputed design avoids elsewhere — prefer the By-field Top filter, and use `RankInState_Transactions` / `RankInState_Users` from `Top_Districts` for district ranks.

**Ranking Basis for districts.** In `Top_Districts`, create **`Selected Rank in State`**:

```text
CASE [Ranking Basis]
WHEN "Registered Users" THEN [RankInState_Users]
ELSE [RankInState_Transactions]
END
```

and **`Selected Ranking Value`**:

```text
CASE [Ranking Basis]
WHEN "Registered Users" THEN SUM([RegisteredUsers])
ELSE SUM([TransactionCount])
END
```

Then the Top-N district sheet filters `Selected Rank in State <= Top N` via a filter on a boolean field **`District in Top N`**:

```text
[Selected Rank in State] <= [Top N]
```

(Keep `True`.) Note what this means: with no state selected, you get the top N districts **within each state** (up to 36 × N rows); with one state selected, you get that state's top N. Both are useful; caption the sheet accordingly. For a single national top-10 districts list, use `Map_District` with the By-field Top filter instead (Section 7.8) — do not use `Top_Districts` totals for national claims.

**Map Level sheet-swap booleans.** Create in `Transactions_State` **`Show State Map`**:

```text
[Map Level] = "State"
```

and in `Map_District` **`Show District View`**:

```text
[Map Level] = "District"
```

Section 8.3 uses these as filters (keep `True`) so one dashboard container swaps between the state map and the district view when the Map Level dropdown changes.

### 5.6 Latest-quarter registered users (KPI logic)

The headline users KPI must show one quarter's snapshot — by default the latest quarter in the data, 2022-Q4 = **433,946,553** — regardless of how the sheet is arranged. In `Growth_National`, create **`Registered Users (latest quarter)`**:

```text
SUM(
    IF [QuarterStartDate] = { FIXED : MAX([QuarterStartDate]) }
    THEN [RegisteredUsers]
    END
)
```

And a companion label, **`Latest Quarter Label`**:

```text
{ FIXED : MAX([YearQuarter]) }
```

(Text maximum works here because `YYYY-Qn` sorts chronologically; the date version above is the one doing the real work.)

How it behaves — understand this before your viva:

- `{ FIXED : MAX([QuarterStartDate]) }` finds the latest quarter in the **data source**, ignoring ordinary dimension filters. So the KPI stays at 2022-Q4 even if a Year filter elsewhere says 2021. That is intentional for a headline KPI, and the caption must say "Registered users, 2022-Q4 snapshot".
- If you *want* the KPI to follow a Year/Year-Quarter filter (for example "users at end of selected year"), add that filter to **context** (right-click filter pill → Add to Context). Context filters are applied before FIXED calculations, so the MAX is then taken within the filtered period. Without context, the filter is ignored by this field — the number one cause of "my KPI does not respond to the filter" confusion.
- Never build this KPI as plain `SUM([RegisteredUsers])` over all quarters, and never as `MAX([RegisteredUsers])` at national grain as a shortcut — MAX happens to equal the latest value only because the base grows monotonically; it breaks under state filtering and teaches the wrong habit. The FIXED-date version is correct by construction.
- The same pattern in `Growth_State` (identical formula) gives users by state for the latest quarter, summing correctly across whichever states are selected, because each state contributes only its latest-quarter row. In `Users_Brand`, the analogous latest-brand-quarter field is:

```text
SUM(
    IF [QuarterStartDate] = { FIXED : MAX([QuarterStartDate]) }
    THEN [BrandUserCount]
    END
)
```

which must return **372,950,627** (2022-Q1) with filters cleared. Name it `Brand Users (latest quarter)`.

### 5.7 Number formats (set once, as defaults)

Right-click each measure in the Data pane → **Default Properties → Number Format**, so every view inherits sane formatting:

| Fields | Format |
|---|---|
| `TransactionCount`, `RegisteredUsers`, `BrandUserCount` | Number, 0 decimal places, thousands separators. For KPI BANs you may use display units (millions/billions) in the view format — but keep the full value in the tooltip |
| `TransactionAmount_INR` | Currency/number, 0 decimals, prefix `₹` (custom format if the rupee symbol is not offered: `₹#,##0`). In charts, display units of billions with an axis title "₹ billion" is more readable than 15-digit labels |
| `Avg Ticket Value (calc)`, `AvgTicketValue_INR` | `₹#,##0.00` |
| `BrandShare`, all QoQ/YoY fields, all ShareNational fields, `Share of Selected Metric`, `Selected Growth` | Percentage, 1–2 decimal places. These are decimals: `0.1409` displays as `14.09%`. If you see `1,409%`, the value was multiplied by 100 somewhere — fix the calculation, not the format |
| `Selected Metric` | Leave as number with separators; its meaning changes with the parameter, so the axis/title must name the metric (Section 5.2 label field). Do not hard-format it as currency |

Indian digit grouping (lakh/crore style, e.g. 43,39,46,553) is not Tableau's default grouping. State headline values in captions/report text in both forms where it matters (433,946,553 = 43.39 crore; ₹121.41 lakh crore) and do not promise Indian grouping inside Tableau labels.

---

## 6. The 12 dropdowns

The brief requires at least 10 dropdown options; this design provides **12**: seven filter dropdowns plus five parameter dropdowns. Build each filter on a worksheet first (drag the field to **Filters**, choose values, OK), then right-click the filter pill → **Show Filter** to display its card, then set the card's style via its dropdown arrow (for example **Single Value (dropdown)** or **Multiple Values (dropdown)**). Parameter controls are shown via right-click parameter → **Show Parameter** (Section 4).

**Scope rule that governs the whole table:** *Apply to Worksheets* (right-click filter pill/card → Apply to Worksheets → All Using This Data Source / Selected Worksheets) only reaches worksheets built on the **same data source**. Because this workbook deliberately uses six sources (Section 2.3), a Year-Quarter filter created in `Transactions_State` cannot drive a `Users_Brand` sheet. The design handles this honestly in two ways: (1) each dashboard groups worksheets so the visible filter cards match the sources on that dashboard, with matching cards placed together and identically labelled; (2) parameters, which *are* workbook-global, carry the cross-dashboard switching. Do not promise a single filter card controls every sheet in the workbook — in this architecture it does not, and Section 11 explains the symptom if you forget.

| # | Dropdown (label shown to user) | Type | Field / parameter | Source(s) | Style | Apply to Worksheets scope | Default |
|---|---|---|---|---|---|---|---|
| 1 | Year | Filter | `Year` | Each source in use | Multiple Values (dropdown) | All Using This Data Source | All years |
| 2 | Quarter | Filter | `Quarter` | Each source in use | Multiple Values (dropdown) | All Using This Data Source | All quarters |
| 3 | Year-Quarter | Filter | `YearQuarter` | Each source in use | Single Value (dropdown) on snapshot/map/growth sheets; Multiple Values (dropdown) on trend sheets | Selected Worksheets (name them; do not blanket-apply a single-quarter pin to trend sheets) | `2022-Q4` on pinned sheets; All on trends |
| 4 | State / UT | Filter | `State` | Each source in use | Multiple Values (dropdown), with search | All Using This Data Source | All 36 |
| 5 | District | Filter | `District` | `Map_District`, `Top_Districts` | Multiple Values (dropdown), with search; show only relevant values where offered | All Using This Data Source | All districts |
| 6 | Transaction Type | Filter | `TransactionType` | `Transactions_State` only | Multiple Values (dropdown) | All Using This Data Source | All 5 types |
| 7 | Device Brand | Filter | `Brand` | `Users_Brand` only | Multiple Values (dropdown) | All Using This Data Source | All brands |
| 8 | Metric Selector | Parameter | `Metric Selector` | Workbook-global | Single-select dropdown (parameter control) | n/a — referenced by `Selected Metric` calculations | Transaction Count |
| 9 | Top N | Parameter | `Top N` | Workbook-global | Single-select dropdown | n/a — referenced by Top filters / rank fields | 10 |
| 10 | Growth Comparison | Parameter | `Growth Comparison` | Workbook-global | Single-select dropdown | n/a — referenced by `Selected Growth` | YoY |
| 11 | Map Level | Parameter | `Map Level` | Workbook-global | Single-select dropdown | n/a — referenced by Show State/District booleans | State |
| 12 | Ranking Basis | Parameter | `Ranking Basis` | Workbook-global | Single-select dropdown | n/a — referenced by district ranking fields | Transactions |

Practical wiring notes:

- **Create filters on the sheet that owns them, then apply.** For example, create Year, Quarter, Year-Quarter, State/UT and Transaction Type on the state-map sheet (source `Transactions_State`), Show each filter, set styles, then Apply to Worksheets → All Using This Data Source — with one exception: the single-value Year-Quarter pin must **not** be applied to trend sheets, or the trend collapses to one point. Use **Selected Worksheets** for Year-Quarter and tick only the pinned sheets. Repeat the equivalent set in `Growth_State`/`Growth_National` for growth sheets, in `Users_Brand` for brand sheets (plus Device Brand), and in `Map_District`/`Top_Districts` for district sheets (plus District).
- **Relevant-values cascading:** where the filter-card menu offers **Only Relevant Values**, enable it for District (so choosing Karnataka lists Karnataka districts) and for Year-Quarter relative to Year. If the option is absent in web authoring for a given card, leave All Values — it is a nicety, not a correctness issue.
- **Filter-card titles:** rename cards to the labels in the table (card dropdown → Edit Title, where available) so duplicate cards from different sources at least read identically. On mixed-source dashboards, place matching cards adjacent and add a small text object: "Filters apply to the panels from their data source; Metric/Top N/Growth controls apply everywhere." That one honest line prevents most assessor confusion.
- **Defaults are part of the design.** Every dashboard must open on a correct, interesting view with no clicking: pinned sheets at 2022-Q4 (brand sheets at 2022-Q1), Metric = Transaction Count, Top N = 10, Growth = YoY, Map Level = State, Ranking Basis = Transactions. Section 10 checks this.
- **Do not expose raw fields as extra dropdowns** (for example `StateType` or `Country`) unless you also document them; 12 labelled controls is the story. `StateType` can still be used inside a view (colour/shape) without a card.

---

## 7. Worksheets, one by one

Build in this order; later sheets reuse habits from earlier ones. For every sheet: confirm the active data source first, rename the sheet immediately (double-click its tab), set a clear title (double-click the title area; use Insert for parameter/field values where noted), and add a caption (Worksheet menu → Show Caption, or a dashboard text box in Section 8) stating grain, quarter pin and any snapshot warning. Colours throughout: PhonePe purple `#5F259F` as the primary mark colour, deep purple `#3B1470` for titles/emphasis, pale lavender `#EDE7F6` for backgrounds/highlights, grey for context series. To set a custom colour: click the Colour legend/marks colour → Edit Colours → custom hex. Sequential map/bar scales: pale lavender → `#5F259F` → deep purple.

### 7.1 KPI BANs ×4 (big-ass numbers)

Four small sheets, each showing one number as text. BAN = "big-ass number" — one value, large font, label above/below.

1. **`KPI_Transactions`** (source `Transactions_State`): drag `SUM(TransactionCount)` to **Text** on the Marks card. No dimensions. Format: number with separators; in the view you may set display units to billions (71.72B) but keep the exact 71,723,727,320 in the tooltip (drag the same field to Tooltip) and caption. Title: "Total transactions, 2018-Q1–2022-Q4". Filters: none pinned; Year/State/Type filters may apply if the dashboard shows them — decide deliberately: on the Overview dashboard these KPIs are *headline totals*, so do **not** apply the dashboard's exploratory filters to the KPI sheets, or the headline will move when a user slices a chart. Caption: "All India, all types, 20 quarters."
2. **`KPI_Amount`** (source `Transactions_State`): `SUM(TransactionAmount_INR)` on Text. Must read ₹121,405,928,105,735 with filters cleared. Caption: "₹121.41 lakh crore, 2018-Q1–2022-Q4."
3. **`KPI_AvgTicket`** (source `Transactions_State`): `Avg Ticket Value (calc)` on Text, format `₹#,##0.00`. Must read **₹1,692.69**. Caption: "Total amount ÷ total transactions."
4. **`KPI_Users`** (source `Growth_National`): `Registered Users (latest quarter)` on Text. Must read **433,946,553**. Title/caption: "Registered users, 2022-Q4 snapshot (not a sum across quarters)."

Styling for all four: centre the text, font size 20–28 pt bold in deep purple, label 10–11 pt grey, hide gridlines/axes (there should be none), sheet background white or pale lavender. If a BAN shows several numbers stacked, a dimension has crept onto Rows/Detail — remove it; a BAN has exactly one mark.

### 7.2 Quarterly trend (transactions and amount)

Sheet **`Trend_Quarterly`** (source `Transactions_State`):

1. Drag `QuarterStartDate` to **Columns**; set it to continuous **Quarter** (green pill). If labels show years only, right-click the pill and choose the Quarter level that shows each quarter; format axis labels to a `2022-Q4`-style or `Q4 2022` format.
2. Drag `Selected Metric` to **Rows**. Mark type **Line**, with points shown (Marks → Line, then enable markers if offered) so each quarter is visible — 20 points.
3. Colour: solid `#5F259F`, line width medium. Drag `SUM(TransactionCount)` and `SUM(TransactionAmount_INR)` to **Tooltip** so hovering any point shows both, whatever the Metric Selector says.
4. Filters: Year (Multiple Values dropdown), State/UT, Transaction Type — all *All Using This Data Source* is fine here. **No single-quarter Year-Quarter pin on this sheet.**
5. Title: `Quarterly <Metric Selector>`. Caption: "20 quarters, 2018-Q1–2022-Q4. Note the 2020-Q2 dip (count −10.75% QoQ) and recovery."
6. Optional second axis for amount: only if you fix Metric Selector expectations — a dual-axis count+amount chart fights the parameter design. Prefer one metric at a time, switched by the dropdown; that is what the dropdown is for.

Expected shape: 134,425,599 transactions in 2018-Q1 rising to 12,031,197,446 in 2022-Q4, with a visible 2020-Q2 dip. If your line starts near zero and explodes, that is real (roughly 90× growth) — consider labelling first/last points rather than distorting the axis; do not use a logarithmic axis without saying so in the title.

### 7.3 Registered-users trend

Sheet **`Trend_Users`** (source `Growth_National`): `QuarterStartDate` (continuous Quarter) on Columns, `SUM(RegisteredUsers)` on Rows — safe here **only because** `Growth_National` has one row per quarter and the view shows one mark per quarter; you are plotting snapshots over time, not summing them. Area or line mark in purple. Title: "Registered users (quarter-end snapshot)". Caption: "46,877,653 in 2018-Q1 → 433,946,553 in 2022-Q4 (9.26×). Each point is the registered base at that quarter-end." If you rebuild this from `Growth_State` instead, keep `State` off the view and the same logic holds (states sum within a quarter, quarters are separate marks).

### 7.4 Transaction-type mix

Sheet **`Type_Mix`** (source `Transactions_State`):

1. `TransactionType` on **Rows**, `Selected Metric` on **Columns**; horizontal bars sorted descending (toolbar sort). Mark type Bar; colour by `TransactionType` using a purple-led categorical palette (assign `#5F259F` to Merchant payments, deep purple to Peer-to-peer, mid-lavenders/greys to the rest — edit via Colour legend → Edit Colours).
2. Add `Share of Selected Metric` (Section 5.3) to **Label** formatted as %, Compute Using across `TransactionType`. Shares must sum to 100%.
3. Filters: Year-Quarter (allow multiple/all for the all-period mix; default All), State/UT. Title: `Transaction mix by <Metric Selector>`.
4. Caption with the story: "All period: Merchant payments lead by count (46.19%) but Peer-to-peer dominates amount (80.11%, avg ticket ₹3,343.29 vs Merchant ₹580.57). By 2022-Q4 Merchant is 54.57% of count."

Avoid a pie chart for five slices with two tiny ones (Financial Services 0.10% of count, Others 0.27%); bars show the small categories honestly. If your assessor explicitly wants a pie/donut, add it as a second sheet, not a replacement.

### 7.5 State filled map (the geo-visualisation)

Sheet **`Map_State`** (source `Transactions_State`), building on your Section 3 test:

1. Generated Longitude on Columns, generated Latitude on Rows (double-clicking `State_MapName` creates these), `State_MapName` on **Detail**, `Country` on **Detail**, original `State` on **Tooltip**.
2. Mark type **Map** (filled) if Section 3 succeeded; otherwise symbol/circle marks with size+colour (Section 3.5). Do not leave a half-filled map unexplained.
3. `Selected Metric` on **Colour**, sequential pale→purple scale, legend titled with the metric name. Add `SUM(TransactionCount)`, `SUM(TransactionAmount_INR)`, `Avg Ticket Value (calc)` to Tooltip. Note: if Metric Selector = Registered Users, this source returns NULL by design (Section 5.2) — the users map is `Map_State_Users` below. Caption the sheet: "For registered users by state, use the Users & Devices dashboard."
4. Filters: Year-Quarter **Single Value dropdown, default 2022-Q4** (a map summing 20 quarters is a different, also valid view — but the default must be one quarter so it matches the KPI and rankings; users may clear it deliberately), Transaction Type, State/UT. Apply Year-Quarter to Selected Worksheets only (Section 6).
5. Map options: Map menu → Map Layers / Background Maps — choose a light basemap, turn off unnecessary layers, keep state boundaries. Zoom to India extent and set the view to fit; check island territories are in frame.
6. Title: `India by state/UT — <Metric Selector>, <YearQuarter>`. Caption: quarter pin, unknown-location note from Section 3 if any, and "Small UTs are also listed in the ranking beside the map."

Sheet **`Map_State_Users`** (source `Growth_State`): identical construction using that source's `State_MapName`, colour by `SUM(RegisteredUsers)` with Year-Quarter pinned to 2022-Q4 (or `Registered Users (latest quarter)` from Section 5.6 if you prefer it filter-proof — if you use the FIXED version, do not also pin Year-Quarter, and caption accordingly). Tooltip: users, `ShareNationalUsers`, count and amount. Expected darkest states in 2022-Q4: Maharashtra (55,954,028 users), Uttar Pradesh (45,648,650), Karnataka (36,081,698).

### 7.6 District view — bars first, map experiment second

Sheet **`District_Bars`** (source `Map_District`) — this is the dependable district visual:

1. `District` on Rows, `State` on Rows above it (so duplicate district names are disambiguated, e.g. Central, Delhi), `Selected Metric` on Columns, horizontal bars sorted descending, purple.
2. Top filter: `District` (with `State`) By-field Top `Top N` by the selected metric; add Year-Quarter/State filters to context if the Top N must respect them (Section 5.5).
3. Filters: Year-Quarter Single Value default 2022-Q4, State/UT, District (searchable dropdown). Title: `Top districts — <Metric Selector>`. Caption: "732 districts in the data; bars show the Top N for the selected quarter/state. District names repeat across states — state is shown with each district."
4. Expected 2022-Q4 leader by count: Hyderabad, Telangana (1,133,829,812), then Bengaluru Urban, Karnataka (876,647,100), then Pune, Maharashtra (544,687,754).

Optional sheet **`TEST_District_Map`** (duplicate, experiment only): assign `District` the **County** geographic role in a *copy* of the source/sheet, keep `Country` and `State` on Detail, pin one state and one quarter, and count unknowns. Indian districts exist in Tableau's geocoding as county-equivalents [7], but expect many unknowns/ambiguities across 732 current district names, and filled district polygons may reflect an older district set. Only promote this sheet to a dashboard if a single-state test looks clean; otherwise delete it and state in the report that district geography is shown as ranked bars because built-in district geocoding was incomplete for this dataset. That is a defensible, evidence-based choice — a broken 732-polygon map is not.

### 7.7 Top states ranking

Sheet **`Top_States`** (source `Transactions_State`): `State` on Rows, `Selected Metric` on Columns, horizontal bars descending, `Share of Selected Metric` on Label. Top filter By-field Top `Top N`. Filters: Year-Quarter (default 2022-Q4 for the dashboard; allow All for all-period ranking), Transaction Type. Title: `Top <Top N> states/UTs — <Metric Selector>`.

Checks: all-period by count — Maharashtra 10,389,479,956 (14.49%), Karnataka 9,570,042,576 (13.34%), Telangana 9,143,814,959 (12.75%); top 5 states = 55.15% of count, top 10 = 80.06%. In 2022-Q4 alone the order changes: Telangana first (1,819,506,832), Maharashtra second (1,688,775,272), Karnataka third (1,378,910,371). If your 2022-Q4 ranking still shows Maharashtra first, your quarter pin is not applied.

### 7.8 Top districts ranking (national and within-state)

Two complementary sheets; do not confuse their sources:

- **`Top_Districts_National`** (source `Map_District`): as `District_Bars` (Section 7.6) but framed as the national ranking, Top N by `Selected Ranking Value` logic — in this source simply Top N by `SUM(TransactionCount)` or, when Ranking Basis = Registered Users, by `SUM(RegisteredUsers)`; implement via two sheets or accept Metric Selector control here and reserve Ranking Basis for the within-state sheet. Caption must say which control drives it. All-period check by count: Bengaluru Urban 6,113,671,490; Hyderabad 4,525,556,746; Pune 3,761,550,602. Latest-quarter check: Section 7.6 values. Top 10 districts were 36.18% of 2022-Q4 count.
- **`Top_Districts_InState`** (source `Top_Districts`): `State`, then `District` on Rows; `Selected Ranking Value` on Columns; filter `District in Top N` = True (Section 5.5); Year-Quarter pinned 2022-Q4; State/UT filter defaulting to one state (for example Karnataka) so the sheet opens readable, with the dropdown available to change it. Title: `Top districts within state — by <Ranking Basis>`. Caption: "Source contains top districts per state-quarter only (subset, ≈79.84% of national count); ranks are within state." Users check for 2022-Q4: Bengaluru Urban 14,654,455 registered users is the largest district base, then Pune 9,622,338, Thane 6,042,267.

### 7.9 Brand share and brand trend

Sheet **`Brand_Share`** (source `Users_Brand`):

1. `Brand` on Rows, `SUM(BrandUserCount)` on Columns, horizontal bars descending; `BrandShare` on Label formatted % (single-quarter pin, Section 5.3 note). Colour: purple for the top brand, greys/lavenders for others, or colour by Brand with a restrained palette — 20 brands need the bar length, not 20 hues, to do the work.
2. Filters: Year-Quarter Single Value **default 2022-Q1** (the latest brand quarter — pinning 2022-Q4 here shows an empty sheet and is the classic brand-data trap), State/UT, Device Brand. Top filter optional (Top N works: Top 10 brands is a tidy default view; keep All available via Top 20).
3. Title: `Device brand share — <YearQuarter>`. Caption, verbatim idea: "Brand data available 2018-Q1–2022-Q1 only. 2022-Q1: Xiaomi 23.71%, Vivo 20.71%, Samsung 17.67%, Oppo 13.16%, Realme 8.76%."
4. Check: with State = All and quarter 2022-Q1, bars sum to 372,950,627 and shares sum to 100% (within rounding).

Sheet **`Brand_Trend`** (source `Users_Brand`): `QuarterStartDate` continuous Quarter on Columns, `SUM(BrandUserCount)` on Rows, `Brand` on Colour — but 20 lines is spaghetti. Filter Device Brand default to the top five (Xiaomi, Vivo, Samsung, Oppo, Realme) plus optionally Apple, and let the dropdown add others. Caption: "Lines end at 2022-Q1 (end of brand data), not at zero." The story: Vivo +8.14 percentage points of share 2018-Q1→2022-Q1, Realme +3.69, Oppo +3.60; Samsung −2.83, Lenovo −2.17, Motorola −2.06.

### 7.10 Growth sheets (YoY / QoQ)

Sheet **`Growth_States`** (source `Growth_State`):

1. `State` on Rows, `Selected Growth` on Columns, horizontal bars sorted descending. Colour diverging: purple for positive, a muted contrasting colour (for example warm grey/orange) for negative — set via Colour legend Edit Colours with centre at 0. Most values are positive; negatives cluster in 2020-Q2 QoQ.
2. Filters: Year-Quarter Single Value default **2022-Q4**, State/UT. Title: `State growth — <Metric Selector>, <Growth Comparison>`. Caption: "Precomputed growth versus previous quarter (QoQ) or same quarter last year (YoY). One quarter shown; national growth is on the KPI/trend sheets, not an average of states."
3. Checks at 2022-Q4, Metric = Count, YoY: fastest Andaman & Nicobar Islands +212.45%, Meghalaya +173.05%, Telangana +134.48%; slowest Lakshadweep +10.84%, Puducherry +18.64%, Mizoram +25.38%. Small-base states dominate percentage growth — caption that caveat.

Sheet **`Growth_National_Trend`** (source `Growth_National`): `QuarterStartDate` on Columns, `Selected Growth` on Rows, line/bar by quarter. YoY count growth check: 2019-Q1 +427.42% (small-base effect), 2022-Q4 +81.58%; QoQ count 2020-Q2 −10.75% is the only negative national QoQ count quarter in the series — a good annotation. Blank 2018 growth values are correct (Section 5.4).

Sheet **`Share_of_India`** (source `Growth_State`, optional but strong): `State` on Rows, `ShareNationalCount` on Columns (or a CASE switching Count/Amount/Users share by Metric Selector, built like Section 5.4), Year-Quarter pinned 2022-Q4, Top N filter. Caption: "Share of national total for the selected quarter (precomputed)."

### 7.11 Worksheet inventory (what you should have before dashboards)

| Sheet | Source | Dashboard(s) |
|---|---|---|
| `KPI_Transactions`, `KPI_Amount`, `KPI_AvgTicket`, `KPI_Users` | Transactions_State / Growth_National | Overview |
| `Trend_Quarterly`, `Trend_Users` | Transactions_State / Growth_National | Overview, Transactions / Users & Devices |
| `Map_State`, `Map_State_Users` | Transactions_State / Growth_State | Overview, Geo Explorer / Users & Devices |
| `District_Bars` | Map_District | Geo Explorer |
| `Type_Mix` | Transactions_State | Transactions |
| `Top_States` | Transactions_State | Transactions, Growth & Rankings |
| `Top_Districts_National`, `Top_Districts_InState` | Map_District / Top_Districts | Growth & Rankings, Geo Explorer |
| `Brand_Share`, `Brand_Trend` | Users_Brand | Users & Devices |
| `Growth_States`, `Growth_National_Trend`, `Share_of_India` | Growth_State / Growth_National | Growth & Rankings |

Delete `TEST_Map` / `TEST_District_Map` before publishing the final version, or rename them clearly as appendix sheets — stray test sheets look unfinished. Re-publish now (Publish, same name) before dashboard assembly.

---

## 8. Five dashboards (1600 × 900, PhonePe purple)

### 8.1 Common setup for every dashboard

1. Click the **New Dashboard** tab icon at the bottom. In the Dashboard pane (left), set **Size** to **Fixed size**, width **1600**, height **900**. Fixed size keeps your layout identical for the assessor; automatic sizing can squash charts on smaller screens. (If you later embed the viz, Tableau Public can serve device-specific layouts, but the assessed artefact is this fixed desktop layout [1].)
2. Drag worksheets from the left-hand list onto the canvas. Use tiled layout containers (horizontal/vertical) rather than free-floating everything, so panels resize predictably. Floating is fine for titles, filter cards and captions.
3. Title block on every dashboard: a text object with the dashboard title in deep purple bold (18–22 pt), a subtitle line (11 pt grey) naming coverage and defaults, and a footer line: "Source: PhonePe Pulse open data, 2018-Q1–2022-Q4 (brand data to 2022-Q1). Registered users are quarter-end snapshots." Background white; thin pale-lavender rule under the title if you add a blank object with background colour.
4. Place the relevant filter cards and parameter controls in a consistent control strip (top or right rail) on every dashboard. Same position, same order, same labels (Section 6) — consistency is what makes 12 dropdowns feel designed rather than accumulated.
5. **Actions** (Dashboard menu → Actions → Add Action): add a **Filter** action on map/bar sheets (run on Select, target the other sheets on that dashboard, clearing selection shows all values) and a **Highlight** action where hovering/selecting a state should emphasise it elsewhere. Test every action: click a state, confirm targets respond; click empty space / Esc to clear. Note that filter actions pass field values between sheets; keep field names identical across sources (`State`, `YearQuarter`) so actions can match them, and verify behaviour on the published viz, not only in the editor.
6. Hide worksheet titles that duplicate dashboard panel headings, or keep them as panel headings — but not both. Ensure every panel still identifies its metric and quarter via title, axis or caption after your choice.
7. Rename dashboards exactly: `1 Overview`, `2 Geo Explorer`, `3 Transactions`, `4 Users & Devices`, `5 Growth & Rankings`. Numbered tabs read in story order when published. In the published workbook, dashboards are the sheets assessors should land on; consider hiding the individual worksheet tabs at the end (right-click tab → Hide) only if your institute does not want to inspect worksheets — many assessors *do* want to see them, so default to leaving them visible.

### 8.2 Dashboard 1 — Overview

Layout (1600 × 900): title block top; four KPI BANs in a row beneath it; below, left half `Map_State`, right half split between `Trend_Quarterly` (top) and `Top_States` (bottom). Control strip: Metric Selector, Year-Quarter (pinned sheets), Transaction Type.

- KPI BANs are headline totals and are **not** driven by the exploratory filters (Section 7.1). Caption under the BAN row: "Headline totals, all India. Map/trend/ranking respond to the controls."
- Filter action: selecting a state on the map filters `Top_States` highlight / trend if you wire it; test and caption the behaviour ("Click a state to focus; click again to clear").
- Opening view must show: 71,723,727,320 · ₹121,405,928,105,735 · ₹1,692.69 · 433,946,553, map at 2022-Q4, trend across 20 quarters.

### 8.3 Dashboard 2 — Geo Explorer

Layout: title block; large left panel holding the sheet-swap container; right rail with controls (Map Level, Metric Selector, Year-Quarter, State/UT, District, Top N) and `Top_Districts_National` or `District_Bars` beneath.

Sheet swap via Map Level: place `Map_State` and `District_Bars` in the **same** vertical layout container, one above the other. On `Map_State` add filter `Show State Map` = True; on `District_Bars` add filter `Show District View` = True (Section 5.5). When Map Level = State, the district sheet filters itself empty and collapses; when District, the reverse. If your web-authoring UI offers dynamic zone visibility driven by a parameter, that is an equivalent implementation — use whichever you can test successfully, and caption it: "Map Level switches the main panel between state map and district ranking. District geography is shown as ranked bars (see report limitations on district geocoding)."

Actions: state selection on the map filters the district bars to that state (filter action on `State`); highlight action for district bars. Default: Map Level = State, 2022-Q4, all states.

### 8.4 Dashboard 3 — Transactions

Layout: title block; `Trend_Quarterly` wide across the top; below left `Type_Mix`, below right `Top_States`. Controls: Metric Selector, Year, Quarter, Year-Quarter, State/UT, Transaction Type, Top N.

- This is the "facts and figures" dashboard for transaction analysis: trend, mix, ranking, all metric-switchable.
- Caption the mix story (Merchant count share vs Peer-to-peer amount share, Section 7.4) and the concentration story (top 5 states 55.15% of all-period count).
- Action: selecting a transaction type in `Type_Mix` filters trend and top states (same source, so this is reliable).

### 8.5 Dashboard 4 — Users & Devices

Layout: title block; top row `KPI_Users` (or a users BAN) + `Trend_Users`; below left `Map_State_Users`, below right `Brand_Share`; `Brand_Trend` as a wide bottom panel if space allows, otherwise place Brand_Trend here and move Brand_Share beside the map — keep both, shrink heights before dropping a panel. Controls: Year-Quarter (brand sheets pinned 2022-Q1, users map 2022-Q4 — label the two cards distinctly, e.g. "Year-Quarter (users)" and "Year-Quarter (brand, to 2022-Q1)"), State/UT, Device Brand, Top N.

- Snapshot warnings are mandatory captions on this dashboard: users are quarter-end snapshots; brand data ends 2022-Q1.
- Story captions: registered base 46.88 million → 433.95 million; Maharashtra largest user base; Xiaomi/Vivo/Samsung brand order in 2022-Q1; Vivo share gain.

### 8.6 Dashboard 5 — Growth & Rankings

Layout: title block; left `Growth_States`, right top `Growth_National_Trend`, right bottom `Share_of_India` or `Top_Districts_InState`. Controls: Growth Comparison, Metric Selector, Year-Quarter (2022-Q4), State/UT, Top N, Ranking Basis.

- Default view: YoY, transaction count, 2022-Q4 — national YoY +81.58% count / +62.76% amount; state ranking as checked in Section 7.10.
- Caption small-base caveat for percentage growth and the precomputed-growth design choice in one line each; the full explanation belongs in the report.
- Action: selecting a state in `Growth_States` highlights it in `Share_of_India`.

Re-publish after each dashboard. Five dashboards plus worksheets is a substantial workbook; incremental publishing is your version control.

---

## 9. Publish, share and download the backup

### 9.1 Final publish

1. Set every control to its Section 6 default, clear any stray selections (Esc / click empty space on each dashboard), and set the workbook to open on `1 Overview` (the first dashboard tab; Tableau Public typically opens on the first sheet — order tabs accordingly).
2. Click **Publish** (or **File → Publish As** for the first publish) and confirm the name: `PhonePe Pulse — Data Visualisation and Exploration` [3][4].
3. Wait for publishing to complete, then open the published viz from your profile in a **fresh browser tab** (ideally a private/incognito window, signed out) and click through all five dashboards as an assessor would. Editor behaviour is not proof; published behaviour is.

### 9.2 Title and description text (paste-ready)

On the viz page / profile, edit the viz details (More Actions → Edit Details, wording varies) and paste:

**Title:** `PhonePe Pulse — Data Visualisation and Exploration (2018-Q1–2022-Q4)`

**Description:**

```text
Interactive geo-visualisation of PhonePe Pulse open data for India, 2018-Q1 to 2022-Q4:
71.72 billion transactions worth ₹121.41 lakh crore (average ticket ₹1,692.69) and
433.95 million registered users at 2022-Q4. Five dashboards — Overview, Geo Explorer,
Transactions, Users & Devices, Growth & Rankings — with 12 dropdown controls (year,
quarter, year-quarter, state/UT, district, transaction type, device brand, metric,
Top N, growth comparison, map level, ranking basis). State filled map plus ranked
district bars (732 districts); precomputed QoQ/YoY growth; device-brand data to
2022-Q1. Registered users are quarter-end snapshots, not sums across quarters.
Internship project built in Tableau Public web authoring. Source: PhonePe Pulse.
```

Add tags if offered: `PhonePe, UPI, India, fintech, geo-visualisation, dashboard`.

### 9.3 Share link

On the published viz, use **Share** to copy the link (and embed code if your report is HTML) [1][3]. The link pattern is a `public.tableau.com` profile/viz URL — copy it from the Share dialogue rather than typing it. Put the link in your report, presentation and submission form exactly as copied, then test it signed-out. Remember the visibility facts: published = anyone with the link (or finding it via your profile/search) can view it; hidden from profile ≠ private; downloads of workbook+data are on by default unless you toggle them off in viz settings [1]. For an assessed open-data project, leaving downloads on is usually helpful (assessors can inspect calculations) — but make that a conscious choice and note it in the report.

### 9.4 Download the .twbx submission backup

1. On the published viz page, click **Download** (lower-right of the viz) and choose the Tableau workbook option. By default the downloadable file is the packaged workbook (`.twbx`) containing views plus data extract, openable in Tableau Desktop/Public Edition [1].
2. Save it as `PhonePe_Pulse_Tableau_Dashboard.twbx` alongside your report, and include it in the submission package if the brief/institute accepts file submission in addition to the link.
3. Keep the source `PhonePe_Pulse_Tableau_Data.xlsx` and this guide with it. If Tableau Public were ever unavailable, the .twbx + Excel + guide together fully document and reproduce the artefact.
4. Re-download after any post-checklist fix — a stale .twbx that disagrees with the live link is worse than none. Note the download date in your submission README.

---

## 10. Pre-submission checklist with expected values

Tick every line on the **published** viz (signed-out tab), not only in the editor. Any mismatch: Section 11.

**Headline values (defaults, filters as captioned):**

- [ ] Total transactions **71,723,727,320**; total amount **₹121,405,928,105,735** (₹121.41 lakh crore); average ticket **₹1,692.69**.
- [ ] Registered users **433,946,553** labelled as 2022-Q4 snapshot; 2018-Q1 snapshot 46,877,653 on the users trend.
- [ ] Brand users latest quarter **372,950,627** at 2022-Q1; brand sheet blank (with explanatory caption) if 2022-Q2+ is selected — and defaulting to 2022-Q1 so it does not open blank.

**2022-Q4 spot checks (pin Year-Quarter = 2022-Q4):**

- [ ] National transactions **12,031,197,446**; amount **₹18,914,885,517,977** approx. (₹18.91 lakh crore); average ticket **₹1,572.15**.
- [ ] National growth: count QoQ **+14.09%**, YoY **+81.58%**; amount QoQ **+13.89%**, YoY **+62.76%**; registered users YoY **+23.58%**.
- [ ] Top state by count: **Telangana 1,819,506,832**, then Maharashtra 1,688,775,272, Karnataka 1,378,910,371.
- [ ] Top district by count: **Hyderabad (Telangana) 1,133,829,812**, then Bengaluru Urban 876,647,100, Pune 544,687,754.
- [ ] Largest registered-user state: **Maharashtra 55,954,028**; largest district base Bengaluru Urban 14,654,455.
- [ ] Type mix 2022-Q4 by count: Merchant payments **54.57%**, Peer-to-peer **37.07%**, Recharge & bill **8.24%**.
- [ ] Brand share 2022-Q1: Xiaomi **23.71%**, Vivo **20.71%**, Samsung **17.67%**; shares sum to 100%.

**Controls and interaction:**

- [ ] All 12 dropdowns present, labelled as in Section 6, on the dashboards where captioned; each one visibly changes its target panels.
- [ ] Metric Selector switches map/bars/trend between Count, Amount, Avg Ticket (and Users where the source supports it); titles/axes rename accordingly.
- [ ] Top N changes ranking lengths (5/10/15/20/36); Growth Comparison flips QoQ/YoY values; Map Level swaps state map ↔ district bars; Ranking Basis flips district ranking between Transactions and Registered Users.
- [ ] Clicking a state/type filters or highlights target panels; clearing the selection restores the full view.
- [ ] Defaults on open: Overview dashboard, 2022-Q4 pins, brand 2022-Q1, Count, Top 10, YoY, State, Transactions.

**Map honesty:**

- [ ] Unknown-location count recorded: ____ ; values affected: ____ ; alias/fallback used: ____ . Map caption matches reality; every state/UT appears in the adjacent ranking even if a polygon is missing.
- [ ] `Country = India` on Detail in map sheets; small UTs checked at zoom; Jammu & Kashmir/Ladakh boundary vintage noted if relevant.

**Artefacts:**

- [ ] Published link copied from Share, tested signed-out, pasted into report/presentation/submission form.
- [ ] Title/description/tags set (Section 9.2); download setting chosen deliberately.
- [ ] `PhonePe_Pulse_Tableau_Dashboard.twbx` downloaded **after** final publish and stored with the Excel source and report.
- [ ] Test sheets deleted or clearly renamed; no sheet shows an error, a red field, or "null" as a headline.
- [ ] Report states: Tableau route chosen because Debian/browser-only; one-source-per-sheet design; precomputed growth rationale; snapshot handling; brand-data end date; district-bars rationale; public-data nature of Tableau Public.

---

## 11. Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| Unknown locations on the state map | `&` spellings, merged/new UTs, missing Country context; Edit Locations unavailable in web authoring [8] | Section 3.4 alias field `State_MapName`; `Country` on Detail; symbol-map fallback; record the outcome |
| Delhi missing / plotted as a city | NCT naming or city-role ambiguity | Keep State/Province role + Country on Detail; try NCT alias variants (Section 3.2) |
| District map mostly unknown | 732 current district names vs older county-equivalent list; duplicate names | Expected. Use district bars (Section 7.6); single-state County test only |
| Filter card does nothing to a panel | Panel uses a different data source; Apply to Worksheets only reaches same-source sheets | Section 6 scope rule: matching card per source, identical labels, explanatory text object |
| Trend collapsed to one point | Single-value Year-Quarter pin applied to trend sheet | Apply Year-Quarter to Selected Worksheets only; clear it on trends |
| Totals roughly double / far too large | Sheets joined/related together, or snapshot summed across quarters | One source per sheet, no joins (Section 2.3); pin users/brand views to one quarter (Section 5.6) |
| Registered users in the billions | `SUM(RegisteredUsers)` across 20 quarters | Latest-quarter FIXED logic or single-quarter pin; expected 433,946,553 |
| Average ticket wrong | `AVG(AvgTicketValue_INR)` averaging row averages | `SUM(amount)/SUM(count)`; expected ₹1,692.69 overall |
| Growth shows 1,409% or 0.14% | Decimal formatted twice or not at all | Values are decimals: format as % once, never ×100 in the formula (Section 5.7) |
| Growth blank for 2018 / early quarters | No previous quarter/year in data | Correct behaviour; caption it, do not zero-fill |
| Brand sheet empty | Year-Quarter pinned after 2022-Q1 | Brand data ends 2022-Q1; default brand sheets to 2022-Q1 and caption |
| Top N ignores year/state filter | Top filter computed before dimension filters | Add Year/Year-Quarter/State filters to context (grey pill) |
| KPI ignores Year filter | FIXED calculation ignores non-context filters, by design | Add the filter to context if following the filter is intended; otherwise caption as headline snapshot |
| Quarters out of order | Text sort or measure sort crept in | Use `QuarterStartDate` on axes; manual sort for `YearQuarter`; clear measure sort (Section 2.5) |
| Parameter change does nothing | View does not reference that parameter/calculation | Check the sheet uses `Selected Metric` / `Selected Growth` / rank fields, not raw measures |
| Selected Metric blank for Registered Users on state map | `Transactions_State` has no users column (NULL by design) | Use `Map_State_Users` (`Growth_State`) for users geography |
| Session keeps expiring / signed out | Functional cookies declined | Footer → Cookie Preferences → enable Functional Cookies [1] |
| Published viz differs from editor | Stale publish, or defaults/selections saved in editor state | Reset defaults, clear selections, re-publish, verify signed-out, re-download .twbx |
| Cannot find Edit Locations / custom geocoding | Desktop-only features | Expected in web authoring [8][9]; alias field + fallbacks (Section 3) |

---

## 12. References

Platform facts in this guide were checked against the sources below in December 2026. Tableau's web UI labels change over time; if a menu name differs slightly, follow the equivalent control and trust the data checks in Section 10 over pixel-perfect menu names.

1. Tableau, *Tableau Public FAQ* — free platform, web authoring, published vizzes accessible to anyone, hidden ≠ private, download of workbook/data on by default, 10 GB storage, functional-cookie session note, desktop/laptop authoring. https://help.tableau.com/current/public/desktop/en-us/public_faq.htm
2. Tableau, *A beginner's guide to Tableau Public* — sign-up via Sign In, free account, public-data warning. https://www.Tableau.Com/en-gb/blog/beginners-guide-tableau-public
3. Salesforce Trailhead, *Edit and Embed Visualizations with Tableau Public* — Create → Web Authoring (or Create a Viz), File → Publish As, Share link/embed. https://trailhead.salesforce.com/content/learn/modules/data-storytelling-tableau-public/edit-embed-and-explore-with-tableau-public
4. Tableau, *Getting ready to publish your first data visualisation* — Create → Web Authoring in the browser, publish to profile, public-data reminder. https://www.tableau.com/en-gb/blog/getting-ready-publish-your-first-data-visualization
5. Tableau Help, *Edit Unknown or Ambiguous Locations* — unknown indicator, adding Country/State context, Edit Locations matching and latitude/longitude entry. https://help.tableau.com/current/pro/desktop/en-gb/maps_editlocation.htm
6. Tableau Help, *Location Data that Tableau Supports for Building Map Views* — worldwide states/provinces, some second-level districts, rename-to-match and custom-geocoding options. https://help.tableau.com/current/pro/desktop/en-us/maps_data.htm
7. Tableau, *Maps in Tableau 9.3* — Indian districts added as county-equivalents. https://www.tableau.com/blog/maps-tableau-93-more-data-easier-interaction-and-few-surprises-50604
8. Salesforce Help, *Location Data May Not Be Recognized in Tableau Web Authoring* — add parent geographic fields; Edit Locations requires Tableau Desktop, not available in Web Authoring. https://help.salesforce.com/s/articleView?id=005227665&language=en_US&type=1
9. Tableau Help, *Assign Geographic Roles* — geographic role types including State/Province and County as second-level divisions. https://help.tableau.com/current/pro/desktop/en-us/maps_geographicroles.htm
10. Tableau Help, *Save Workbooks to Tableau Public* — workbooks/data on Tableau Public are not private and are freely accessible; extract created on publish. https://help.tableau.com/current/pro/desktop/en-gb/publish_workbooks_tableaupublic.htm

Project data: PhonePe Pulse open data as supplied for the internship (six preprocessed CSVs: aggregated_transaction, aggregated_user, map_transaction, map_user, top_transaction, top_user), reshaped into `PhonePe_Pulse_Tableau_Data.xlsx`. All expected values in Sections 7 and 10 were computed from that supplied data.

*End of guide. Build in order, publish often, and let the Section 10 numbers — not hope — tell you when you are done.*
