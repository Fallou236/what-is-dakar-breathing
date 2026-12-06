# Project 4: What Is Dakar Breathing? — Senegal

**Sector:** Environment & health · **Data type:** Time series (hourly) · **File:** `data/dakar_air_quality_hourly.csv` (≈87,000 rows: 5 stations × 2 years × 24 h)

## Context

Dakar's air carries two kinds of pollution:
- **Local pollution** from traffic, industry and cooking, which follows the city's daily rhythm.
- **Desert dust** carried by the **Harmattan** wind from the Sahara, which can cover the whole city for days.

Fine particles (**PM2.5**) get deep into the lungs. The WHO recommends a **daily average below 15 µg/m³**. Coarser particles (**PM10**) include most of the dust.

The city's air-quality monitoring centre runs five stations, and has asked for a public report on 2024–2025: when the air is worst, where, and why.

**Your role:** you are the monitoring centre's analysts. On presentation day you brief the Ministry of Environment and the press.

## The data

| Column | Meaning |
|---|---|
| `timestamp` | Hour of the measurement (local time, Dakar = UTC+0) |
| `station` | Bel-Air (port/industrial), HLM (market/traffic), Médina (dense residential), Guédiawaye (suburb), Yoff (coastal) |
| `pm25`, `pm10` | Fine and coarse particles (µg/m³). PM2.5 is part of PM10, so it can never be larger than PM10 |
| `temperature_c`, `humidity_pct` | Weather at the station |
| `wind_speed_ms` | Wind speed (m/s) |
| `rain_mm` | Rain in that hour (mm) |

> ⚠️ Real sensors fail. Expect gaps, missing values, error codes, a sensor stuck on one value, and duplicated hours.

## Guiding questions

**A. Understand and clean** 
1. Convert `timestamp` to datetime and remove duplicated hours.
2. Each station should have 17,544 hourly rows (8,784 h in 2024, a leap year, + 8,760 h in 2025). Which station is missing data, and when?
3. Find impossible values: negative concentrations, error codes, PM2.5 > PM10. Clean them.
4. One sensor reports exactly the same value for many hours in a row. Find it. (Hint: `diff()` equals 0 for a long stretch.)

**B. Explore** 

5. Resample to **daily** means. On what share of days does each station exceed the WHO PM2.5 guideline (15 µg/m³)? What about a "very unhealthy" level of 75 µg/m³?
6. Plot monthly mean PM10 for each station. When is the dust season, and when is the air cleanest? Why?
7. Find the 10 worst days of the two years. Are all stations high on the same days? What does that tell you about the source?
8. Build the **average daily profile** (mean by hour of day) at HLM and at Yoff. Explain the differences.
9. Compare weekdays with Sundays at the traffic stations.

**C. Go further** 

10. How do wind speed and rain relate to pollution? (Scatter plots or grouped means.)
11. Write a short **public health advice note**: which months, which hours and which neighbourhoods are riskiest?

