# 🚗 Road Accident Analysis Dashboard — UK (2021–2022)

> **Excel · Power Query · Pivot Tables · Data Visualization | Public Safety Analytics**

<p align="center">
  <img src="images/accident_icon.png" width="100"/>
</p>

An end-to-end data analysis project analyzing **417,883 road accident casualties** across the United Kingdom over 2021–2022. Built an interactive Excel dashboard tracking fatal, serious, and slight casualties across vehicle types, road conditions, light conditions, and geographic areas to support road safety decision-making.

---

## 📥 Download Dataset

> The Excel file exceeds GitHub's 25MB limit and is hosted on Google Drive.

| File | Description | Link |
|---|---|---|
| 📊 **Road_Accident_Data.xlsx** | Full dataset + Dashboard (307,973 rows) | [Open in Google Sheets](https://docs.google.com/spreadsheets/d/1dq97Sw6rAXF_ogEdZzCH4tjReeLokXAj/edit?usp=sharing) |

---

## 📊 Dashboard

![Road Accident Dashboard](images/dashboard.png)

---

## 📁 Project Structure

```
road-accident-analysis/
│
├── images/
│   ├── dashboard.png           ← Dashboard screenshot
│   └── accident_icon.png       ← Project icon
└── README.md

> 📌 Road_Accident_Data.xlsx is hosted on Google Drive (see Download link above)
```

### Sheets Inside the Workbook

| Sheet | Description |
|---|---|
| `data` | Raw accident records (307,973 rows × 23 columns) |
| `DASHBOARD` | Final interactive Excel dashboard |
| `KPI` | KPI calculations |
| `monthly trend` | CY vs PY monthly trend data |
| `Road Type` | Casualties by road type |
| `TreeMap` | Vehicle type breakdown |
| `Doughnut` | Location & light condition charts |
| `Data Analysis Sheet` | Pivot analysis |
| `Requirement` | Project requirements |

---

## 🗃️ Dataset Overview

| Attribute | Detail |
|---|---|
| **Source** | UK Road Accident Records |
| **Period** | 2021 – 2022 |
| **Total Records** | 307,973 accidents |
| **Total Casualties** | 417,883 |
| **Columns** | 23 fields per record |

### Key Columns

| Column | Description |
|---|---|
| `Accident_Index` | Unique accident ID |
| `Accident Date` | Date of accident |
| `Accident_Severity` | Fatal / Serious / Slight |
| `Number_of_Casualties` | Casualties per accident |
| `Vehicle_Type` | Type of vehicle involved |
| `Road_Type` | Single carriageway, Dual, Roundabout, etc. |
| `Road_Surface_Conditions` | Dry, Wet, Frost, Snow, Flood |
| `Light_Conditions` | Daylight / Darkness |
| `Urban_or_Rural_Area` | Urban or Rural |
| `Speed_limit` | Speed limit at accident location |
| `Weather_Conditions` | Fine, Raining, Snowing, etc. |
| `Latitude / Longitude` | GPS coordinates |

---

## 📈 Key KPIs — Dashboard Metrics

| KPI | Value | % of Total |
|---|---|---|
| **Total Casualties** | **417,883** | 100% |
| **Fatal Casualties** | 7,135 | 1.71% |
| **Serious Casualties** | 59,312 | 14.2% |
| **Slight Casualties** | 351,436 | 84.1% |
| **Car Casualties** | 325,922 | 78.0% |

---

## 🚗 Casualties by Vehicle Type

| Vehicle Type | Casualties |
|---|---|
| **Car** | **325,922** |
| Van / Goods ≤3.5t | 21,298 |
| Motorcycle >500cc | 15,151 |
| Bus / Coach | 11,710 |
| Motorcycle ≤125cc | 9,109 |
| Goods ≥7.5t | 8,770 |
| Taxi / Private hire | 7,563 |
| Motorcycle ≤50cc | 4,945 |

> 🚗 **Cars account for 78% of all casualties** — by far the dominant vehicle type.

---

## 🛣️ Casualties by Road Type

| Road Type | Accidents | % |
|---|---|---|
| **Single Carriageway** | **230,612** | **74.9%** |
| Dual Carriageway | 45,467 | 14.8% |
| Roundabout | 20,929 | 6.8% |
| One Way Street | 6,197 | 2.0% |
| Slip Road | 3,234 | 1.0% |

> Single carriageways are the most dangerous road type — **3 in 4 accidents** happen on them.

---

## 🌧️ Casualties by Road Surface

| Surface Condition | Accidents |
|---|---|
| **Dry** | **208,967** (67.8%) |
| Wet or Damp | 81,479 (26.5%) |
| Frost or Ice | 12,078 (3.9%) |
| Snow | 4,758 (1.5%) |
| Flood >3cm | 374 (0.1%) |

> Counterintuitively, **most accidents happen on dry roads** — higher traffic volume, overconfidence, and speed.

---

## 🌆 Casualties by Location

| Area | Casualties | % |
|---|---|---|
| **Urban** | **255,900** | **61.2%** |
| Rural | 162,000 | 38.8% |

> Urban areas have higher frequency; rural areas tend to have higher severity (faster speeds, fewer emergency services).

---

## 💡 Casualties by Light Condition

| Condition | Accidents |
|---|---|
| **Daylight** | **227,286** (73.8%) |
| Darkness - lights lit | 60,093 (19.5%) |
| Darkness - no lighting | 16,528 (5.4%) |
| Darkness - unknown | 2,924 (0.9%) |
| Darkness - lights unlit | 1,142 (0.4%) |

> Most accidents happen in daylight — again due to traffic volume. Dark + no lighting is the most dangerous per-mile combination.

---

## 📅 Year-on-Year Trend

| Year | Total Casualties | Change |
|---|---|---|
| 2021 | 222,146 | — |
| **2022** | **195,737** | **-11.9% ✅** |

> Casualties **dropped 11.9% from 2021 to 2022** — a positive trend in road safety.

**2022 Monthly Pattern — Peak months:**
| Month | Casualties |
|---|---|
| November | 18,439 🔺 Peak |
| October | 18,287 |
| July | 17,201 |
| June | 17,230 |
| January | 13,163 🔻 Lowest |

> Autumn months (Oct–Nov) see the highest casualties — reduced visibility, wet leaves, early darkness.

---

## ⚡ Speed Limit Analysis

| Speed Limit | Accidents |
|---|---|
| **30 mph** | **200,040** (65%) |
| 60 mph | 46,826 (15%) |
| 40 mph | 25,650 (8%) |
| 70 mph | 22,362 (7%) |
| 50 mph | 10,191 (3%) |

> **65% of all accidents occur in 30mph zones** — urban residential and commercial roads.

---

## 🔑 Key Insights

1. **Total casualties fell 11.9%** from 2021 to 2022 — overall road safety is improving
2. **Cars are involved in 78% of all casualties** — the biggest risk factor by vehicle type
3. **Single carriageways are the most dangerous** road type (75% of all accidents)
4. **Dry roads account for 68% of accidents** — higher traffic volume outweighs wet-road danger
5. **Urban areas have 61% of accidents** but rural accidents tend to be more fatal
6. **73.8% of accidents happen in daylight** — simply because more people drive during the day
7. **30mph zones are the highest risk** — dense urban traffic with pedestrians and cyclists
8. **Oct–Nov are peak accident months** — autumn conditions reduce visibility and road grip
9. **Fatal casualties are only 1.71%** — the majority (84%) are slight, but prevention matters

---

## 🛠️ Tools & Technologies

| Tool | Usage |
|---|---|
| **Microsoft Excel** | Dashboard, KPI cards, interactive charts |
| **Power Query** | Data cleaning, transformation, type casting |
| **Pivot Tables** | Aggregation by severity, vehicle, road type |
| **Conditional Formatting** | Highlight high-risk categories |
| **Donut & Bar Charts** | Visual breakdown of casualties |
| **Timeline Slicer** | Filter by Accident Date (2021/2022) |
| **Slicer Panel** | Filter by Urban/Rural area |

---

## ⚙️ Data Processing Steps

1. Loaded raw 307,973-row dataset into Power Query
2. Standardized date formats and extracted Month/Year columns
3. Cleaned nulls in `Junction_Control`, `Carriageway_Hazards`, `Weather_Conditions`
4. Created severity buckets and vehicle category groupings
5. Built Pivot Tables for each dashboard visual
6. Connected all charts to a unified slicer panel (Date + Urban/Rural)
7. Designed KPI cards with donut chart overlays showing % share

---

## 🚀 How to Use

1. Clone or download the repository:
   ```bash
   git clone https://github.com/Swaroop0724/Road-Accident-Analysis.git
   ```
2. Download **`Road_Accident_Data.xlsx`** from the [Google Drive link](https://docs.google.com/spreadsheets/d/1dq97Sw6rAXF_ogEdZzCH4tjReeLokXAj/edit?usp=sharing) and open in Microsoft Excel (2019 or later)
3. Navigate to the **`DASHBOARD`** sheet
4. Use the **Filter Panel** (bottom right) to filter by:
   - Accident Date (2021 / 2022 / All)
   - Urban or Rural area
5. All charts update dynamically with the slicer selection

---

## 🤝 Acknowledgements

- Dataset sourced from UK Road Safety open data
- Project inspired by [Codebasics](https://codebasics.io/) Excel Analytics course

---

## 📬 Contact

**Jyothi Swaroop Ganapavarapu**  
MS Data Science | University of North Texas  
🔗 [LinkedIn](https://linkedin.com/in/ganapavarapu-jyothi-swaroop) · [GitHub](https://github.com/Swaroop0724)
