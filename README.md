[README.md](https://github.com/user-attachments/files/35948802/README.md)
# Traffic Volume Study at an Urban Intersection

**Tech:** Excel · Traffic Survey · PCU Calculation · Data Visualization

A classified traffic-volume study of an urban intersection. Vehicles are counted by type in 15-minute intervals, converted to **Passenger Car Units (PCU)**, and analysed to find the **peak hour**, **Peak Hour Factor (PHF)**, **hourly variation** and **traffic composition**.

> **Note on data:** the counts in this repository are *illustrative sample data* (randomly generated) so the workbook runs end to end. Replace `Survey_Data!C6:I53` with your own field counts and every calculation, summary and chart updates automatically. Update the numbers below to match your real results.

## What this project does

- Classified volume survey: 7 vehicle classes, 15-minute intervals, 07:00-19:00 (12 h)
- PCU conversion using IRC:106-1990 urban factors (editable)
- Peak-hour identification using a rolling 60-minute window
- Peak Hour Factor (PHF)
- Hourly variation and vehicle composition analysis, with charts

## Repository structure

```
.
├── Traffic_Volume_Study.xlsx      # Main workbook (formulas + native Excel charts)
├── data/
│   └── survey_data_sample.csv     # Sample 15-min classified counts
├── images/                        # Chart exports used in this README
└── README.md
```

### Workbook sheets

| Sheet | Purpose |
|---|---|
| `Instructions` | How to use the workbook, colour legend |
| `PCU_Factors` | PCU factor per vehicle class (editable) |
| `Survey_Data` | 15-minute classified counts (input) |
| `PCU_Calculation` | PCU = count × PCU factor |
| `Hourly_Analysis` | Clock-hour totals, rolling 60-min totals, charts |
| `Composition` | Share by count and by PCU, pie charts |
| `Summary` | Peak hour, PHF and key results |

## Methodology

1. **Survey:** vehicles passing the intersection are tallied by class every 15 minutes.
2. **PCU conversion:** each count is multiplied by its PCU factor to express mixed traffic in equivalent passenger cars.

   | Vehicle class | PCU factor |
   |---|---|
   | Two-Wheeler | 0.5 |
   | Auto-Rickshaw | 1.2 |
   | Car | 1.0 |
   | LCV | 1.4 |
   | Bus | 2.2 |
   | Truck | 2.2 |
   | Bicycle | 0.4 |

   Source: IRC:106-1990 (typical urban values). Check them against your course or guideline.
3. **Peak hour:** the rolling 60-minute window (stepping every 15 min) with the highest total PCU.
4. **PHF** = Peak-hour PCU ÷ (4 × highest 15-min PCU inside the peak hour).
5. **Composition:** each class's share by vehicle count and by PCU.

## Results (sample data)

| Metric | Value |
|---|---|
| Total vehicles surveyed | 16,102 |
| Total PCU | 13,209 |
| Average PCU per vehicle | 0.82 |
| Dominant class | Two-Wheeler (49.3% of vehicles) |
| Peak hour | 08:30-09:30 |
| Peak-hour flow | 1,804 PCU/h (2,271 vehicles/h) |
| Peak Hour Factor | 0.93 |

**Observations**

- Two distinct peaks: a morning peak around 09:00 and an evening peak around 17:30.
- Two-wheelers are about half of all vehicles but only about 30% of PCU, while cars contribute the largest PCU share (34%).
- Buses and trucks are under 4% of vehicles but about 11% of PCU, so their effect on capacity is larger than their count suggests.
- A PHF of 0.93 indicates fairly uniform flow within the peak hour.

### Charts

![Hourly PCU](images/hourly_pcu.png)
![Rolling peak hour](images/rolling_peak_hour.png)
![Composition](images/composition.png)
![Hourly by class](images/hourly_by_class.png)

## How to use with your own data

1. Open `Traffic_Volume_Study.xlsx`.
2. Fill in location, date and weather at the top of `Survey_Data`.
3. Paste your counts into the blue cells `C6:I53`.
4. Adjust `PCU_Factors` if your guideline differs.
5. Read results from `Summary` and charts from `Hourly_Analysis` and `Composition`.

## Possible extensions

- Add approach-wise (N/S/E/W) and turning-movement counts
- Compute level of service (LOS) from volume/capacity
- Compare weekday vs weekend counts

## Author

<Your name> · IIT Jodhpur
