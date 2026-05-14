# Workplace Room Occupancy Analytics
### University of Exeter — Estate Operations Department

> **Real-world IoT sensor analytics project** — transforming raw occupancy sensor data into an operational intelligence dashboard that informs estate planning, cost reduction, and space reallocation decisions at the University of Exeter.

---

## Project Overview

The University of Exeter Estate Department monitors room occupancy across campus buildings using IoT presence sensors. This project ingests, cleans, and analyses one month of sensor telemetry across **19 rooms on two floors**, producing a multi-page Power BI dashboard that gives the estates team a clear, evidence-based view of how their space is actually being used — not how they assume it is being used.

The analysis revealed that despite rooms being available and staffed during working hours, overall utilisation sits at just **17.8%**, and an estimated **£39,821 per month** is spent maintaining spaces that are empty for 60% of the working day.

---

## Dashboard

The dashboard is built across four pages, each targeting a different operational question.

---

### Page 1 — Executive Summary

*"Is our estate performing? Which rooms need attention?"*

**What this page shows:**
- Six headline KPI cards: overall utilisation, working-hours utilisation, wasted room-hours, estimated monthly cost waste, high-demand room count, and underutilised room count
- Horizontal bar chart ranking all 19 rooms by working-hours utilisation with a 60% target reference line and colour-coded status (green = high demand, blue = moderate, red = underutilised)
- Portfolio donut chart showing the mix of room statuses across the estate
- Floor-level comparison (Ground vs First) for working hours and overall utilisation
- Anomaly alert panel flagging the three rooms with suspicious after-hours activity

**Key findings visible on this page:**
- Overall utilisation is only **17.8%** — driven heavily by nights and weekends
- During working hours (Mon–Fri 08:00–18:00), utilisation rises to **39.3%** but still well below the 60% efficiency target
- **2,655 room-hours per month** are wasted during working time alone
- Only **5 of 19 rooms** consistently exceed 50% working-hours utilisation

---

### Page 2 — Time Intelligence

*"When are rooms busy? When are they empty? Is there a pattern?"*

**What this page shows:**
- Daily utilisation trend line across the full month with a 7-day rolling average overlay and weekend shading
- Day-of-week demand column chart (Monday through Sunday, weekdays vs weekends colour-coded)
- Hourly utilisation profile split by floor — Ground floor vs First floor across the full 24-hour cycle, with working-hours band highlighted
- Day × Hour demand heatmap — a colour matrix from white (empty) through green to red (peak demand) showing exactly when pressure builds

**Key findings visible on this page:**
- **Tuesday is peak day** at 28.7% average utilisation across all rooms
- **13:00–16:00 is peak window** — up to 38.5% average utilisation across the estate
- **October 15–16 spike** reaches 38–42% — significantly above the monthly average; worth correlating against the academic timetable or campus events calendar
- Ground floor peaks earlier in the morning (09:00–11:00), First floor peaks later (14:00–16:00) — suggesting different use patterns by floor that could inform floor-specific scheduling policy
- Saturday and Sunday combined average only **5.3%** — strong case for reviewing weekend heating, lighting, and security costs

---

### Page 3 — Room Intelligence

*"Which specific rooms are the problem? Are any hiding capacity we're not using?"*

**What this page shows:**
- Scatter plot of working-hours utilisation (x-axis) vs after-hours utilisation (y-axis) for every room, with a diagonal reference line — rooms above the line are anomalous (after-hours exceeds working-hours)
- Wasted room-hours bar chart ranked highest to lowest, with a 150-hour alert threshold line
- Full room × hour heatmap — every room as a row, every hour of the working day as a column, utilisation rate as the cell value — colour coded from white to deep red

**Key findings visible on this page:**
- **Unit 14 On** sits above the diagonal — the only room where after-hours utilisation (30.8%) exceeds working-hours (29.0%), flagging a potential access control issue
- **G02 Occ St** wastes the most room-hours at 183 hrs/month — only 20.6% utilised during working hours
- The room × hour heatmap reveals that even underutilised rooms like **1.04 Occ St** have hidden peak windows (47.7% WH overall) — meaning consolidation or booking policy changes could unlock latent capacity without needing new space

---

### Page 4 — Anomalies, Cost Analysis & Recommendations

*"What do we do about it? Where is money being wasted?"*

**What this page shows:**
- Four anomaly alert cards with side-by-side working-hours vs after-hours utilisation for each flagged room
- Cost waste bar chart showing estimated monthly operational waste per room (at £15/hr per unoccupied room during working hours)
- Five colour-coded estate recommendations with evidence statements

**Key findings and recommendations visible on this page:**

| Recommendation | Evidence | Action |
|---|---|---|
| Do not expand | 17.8% overall util, 9/19 rooms below 15% | Redistribute demand to underused rooms first |
| Consolidate G02 & 1.03 | 354 wasted hrs/month combined | Repurpose as hot-desking, storage, or close off-peak |
| Stagger Tue–Wed bookings | 15 rooms above 40% util at 13:00–16:00 | Distribute peak load across the week |
| Review after-hours access | 4 rooms with material evening activity | Cross-check bookings vs door-access logs |
| Reassess expansion at 80% | No rooms currently near capacity ceiling | Trigger expansion review only if sustained WH util >80% |

---

## Data & Methodology

### Dataset

| Property | Detail |
|---|---|
| Source | University of Exeter Estate Department — IoT presence sensors |
| Period | October 2024 (31 days) |
| Records | 55,850 sensor events |
| Rooms | 19 (Ground floor: G01–G10; First floor: 1.01–1.05, Unit 11–14) |
| Sensor frequency | Sub-minute resolution (events triggered on state change) |
| Raw schema | Timestamp, Room Name, Occupancy Status (0/1), Floor |

### Data Cleaning

**Missing data handling:** Room G01 Occ St was missing data from 1–4 October due to scheduled maintenance. This was a known, non-random gap and was excluded from utilisation calculations for that room during that window rather than imputed, preventing artificial deflation of its utilisation rate.

**Duplicate removal:** All duplicate timestamped records were identified and removed, retaining only the first valid record per timestamp per room.

**Format conversion:** Raw data arrived in wide format (one column per room). Converted to long format (one row per sensor event per room) for analytical flexibility and Power BI compatibility.

**Schema after cleaning:**

```
Timestamp       | datetime  — event timestamp
Room Name       | string    — room identifier
Occupancy Status| int       — 1 = occupied, 0 = vacant
Floor           | string    — Ground or First
Time_Diff       | float     — seconds since previous event for this room
Weighted_Occ    | float     — Occupancy_Status × Time_Diff
```

### Key Metrics & Calculations

**Time-weighted occupancy** is the core metric — not a simple count of occupied records. A naive count would overweight rooms with frequent sensor noise (many state changes of short duration). The time-weighted approach correctly weights each occupancy status by how long it lasted.

```
Time_Diff(i)         = Timestamp(i) − Timestamp(i−1)
Weighted_Occupancy(i) = Occupancy_Status(i−1) × Time_Diff(i)
Utilisation %         = Σ Weighted_Occupancy / Σ Time_Diff × 100
```

**Working-hours utilisation** restricts the calculation to Mon–Fri 08:00–18:00 only — the operationally meaningful window for estate management decisions.

**Wasted room-hours** = `(1 − Working_Hours_Util) × 230 hrs`  
*(230 = 10 hrs/day × 23 working days in October)*

**Cost waste estimate** = `Wasted_Room_Hours × £15/hr`  
*(£15/hr represents combined energy, HVAC, and facilities overhead per room. Adjust for your building cost model.)*

**Room classification:**

| Status | Criterion |
|---|---|
| High Demand | Working-hours util ≥ 50% |
| Moderate | Working-hours util 30–49% |
| Underutilised | Working-hours util < 30% |
| Anomalous | After-hours util > Working-hours util |

### DAX Measures (Power BI)

All measures are fully documented in the `DAX_Measures` sheet of the data source Excel file. Core measures:

```dax
[Overall Util %] =
DIVIDE(SUM(Fact_Occupancy[Weighted_Occupancy]), SUM(Fact_Occupancy[Time_Diff]))

[Working Hours Util %] =
CALCULATE([Overall Util %],
    Fact_Occupancy[IsWorkingHour] = TRUE,
    Fact_Occupancy[IsWeekend] = FALSE)

[Wasted Room Hours] =
SUMX(VALUES(Fact_Occupancy[Room Name]),
    (1 - CALCULATE([Working Hours Util %])) * 230)

[Est Waste £] = [Wasted Room Hours] * 15

[Anomaly Flag] =
IF([After Hours Util %] > [Working Hours Util %], "Anomalous", "Normal")
```
