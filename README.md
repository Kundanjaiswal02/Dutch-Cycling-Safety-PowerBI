# Dutch Cycling Safety Dashboard (Power BI)

Power BI · Power Query · DAX · star-schema data model

---

## Business question
**Which Dutch municipalities have the highest cyclist accident risk relative to their cycling infrastructure, and where should safety investment go next?**

Written for a **hypothetical** Director of Mobility at the Dutch Ministry of Infrastructure.
**Decision supported:** which municipalities to prioritise in the next safety-funding round.

## Key result
- **Raw counts and risk tell different stories.** Amsterdam has the most accidents, but per km of cycling infrastructure it ranks **#16 (3.17)**. **Leiden ranks #1 (8.47)**, about **2.7×** Amsterdam's rate.
- **Leiden also leads per 100k residents (906).** Five municipalities are in the top 10 on **both** measures: **Leiden, 's-Gravenhage, Delft, Oegstgeest and Westland**.
- **Side-on collisions are about half of all accidents** (26,845 of 55,625), pointing to junction design.

![National overview](page1_national_overview.png)

---

## Data
- **Source:** [Dutch Cycling: Accidents, Infrastructure & Weather](https://www.kaggle.com/datasets/danushkumarv/dutch-cycling-accidents-infrastructure-weather) (Kaggle, uploaded by danushkumarv)
- **Licence:** [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **Period:** 2022–2024 · **Coverage:** Dutch municipalities (gemeenten)
- **Used:** `accidents` (56,743 rows), `gemeenten` (342), `cycling_infrastructure_osm` (342)
- **Not used:** `gemeente_yearly_summary` (pre-aggregated, would double-count), `weather_daily` and `weather_stations` (daily station data cannot join to accidents that only have a year; weather is already in the accidents table)

## Method

**1. Data preparation (Power Query)**
- Removed 1,118 accidents (≈2%) with no municipality code → **55,625 rows**
- Removed duplicate Dutch columns, and street-level columns (too granular; privacy)
- Removed `Infrastructure Type` (96.5% empty)
- Translated Dutch category values to English and renamed columns to business-friendly names
- Second-vehicle nulls labelled **"Not recorded"**, not "Single vehicle": 476 of them involved 2+ parties
- Small random gaps (speed limit, road type, lighting) left as null; no mean imputation (a 46 km/h speed limit does not exist)
- Checks: 0 duplicate accidents; 334 of 342 municipalities have accidents; 0 orphaned rows

**2. Data model:** star schema. `accidents` (fact) → `gemeenten` and `cycling_infrastructure_osm` (dimensions) on `gemeente_code`, many-to-one, single direction.

**3. DAX measures**
| Measure | Meaning |
|---|---|
| Total Accidents | `COUNTROWS(accidents)` |
| Fatal Accidents | accidents with severity "fatal" (`CALCULATE`) |
| Fatal Accident Rate % | fatal ÷ total |
| Accidents per 100k Population | accidents ÷ population × 100,000 |
| **Accidents per km Infrastructure** | accidents ÷ km of cycling infrastructure (**main KPI**) |
| Alcohol Involved % | share of accidents with alcohol indicated |

**A problem I fixed:** my first per-km measure divided by `SUM` of infrastructure km. Because filters don't pass between the two dimension tables, it divided by the national total, and Amsterdam came out on top. I rewrote it with `LOOKUPVALUE`, then improved it with `SUMX` over the municipalities in context, so it is correct at any level:
```DAX
Accidents per km Infrastructure =
DIVIDE(
    [Total Accidents],
    SUMX(
        VALUES(accidents[gemeente_code]),
        LOOKUPVALUE(
            cycling_infrastructure_osm[Total Cycling Infrastructure (km)],
            cycling_infrastructure_osm[gemeente_code],
            accidents[gemeente_code]
        )
    ),
    0
)
```

**4. Dashboard (3 pages, Situation → Complication → Resolution)**
- **National Overview:** KPIs (55,625 accidents · 560 fatal · 1.0%), accident map, top 10 by count, year filter, reset and page navigation
- **Risk Analysis:** infrastructure vs accidents scatter, top 10 per km, top 10 per 100k
- **Municipality Deep Dive** (drill-through): KPIs, severity split, collision types, trend by year

![Risk analysis](page2_risk_analysis.png)
![Municipality deep dive](page3_deep_dive.png)

## Recommendations
1. **Fund by risk per km, not raw counts.** Otherwise the largest cities absorb all investment regardless of how their infrastructure performs.
2. **Prioritise a review of Leiden** and the other municipalities high on both measures ('s-Gravenhage, Delft, Oegstgeest, Westland).
3. **Focus on junction design:** side-on collisions are about half of all accidents (e.g. protected intersections, raised crossings).
4. **Improve recording quality:** "Unknown" is the second-largest collision type (12,787, ≈23%).

---

## Files
```
├── README.md
├── Dutch_Cycling_Safety_Dashboard.pbix   # Power BI file (includes the cleaned data)
├── page1_national_overview.png
├── page2_risk_analysis.png
└── page3_deep_dive.png
```
Open the `.pbix` in **Power BI Desktop** (free, Windows).

## Limitations
- **Correlation, not causation:** a high rate does not prove the infrastructure causes accidents.
- **No exposure data:** the denominator is km of infrastructure or residents, not km actually cycled. Busy cycling cities look riskier.
- **Infrastructure km likely come from OpenStreetMap,** whose completeness may vary by municipality.
- **All severities weighted equally** in the main KPI, including material-damage-only accidents.
- **Year-level data only** (2022–2024): no seasonal or daily patterns, and yearly totals were similar (about 18K–19K per year).
- About **2%** of accidents removed (no municipality); some nulls remain in secondary columns.
- Not filtered to cyclist-involved accidents only.
- Rankings could stigmatise municipalities if published; the dashboard was designed for internal use.

## Next steps
- Severity-weighted risk score
- An exposure measure (cycling volume or trips)
- Province and severity slicers; dynamic municipality title on the drill-through page

---

## Data licence and attribution
Data: *Dutch Cycling: Accidents, Infrastructure & Weather* by danushkumarv on Kaggle, licensed under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). Infrastructure data likely derived from © OpenStreetMap contributors.
**Changes made:** rows without a municipality code removed, columns removed and renamed, Dutch values translated to English, nulls relabelled (see Method).
The cleaned data inside the `.pbix` is shared under the same licence (CC BY-SA 4.0).
