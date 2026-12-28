# SF Police Incidents Data Warehouse

A DuckDB data warehouse that combines San Francisco police incidents, 311 service requests, weather and Census population data to answer one question:

> **Which police districts have the highest incident rates per resident, and how do those rates change on rainy, hot and high-311-demand days?**

Four-person team project. I built the Census population table behind the per-capita rates and co-wrote the SQL analysis.

## Results

Reported incidents per 1,000 residents per day, 2018–2023. Each comparison shows the rate on flagged days vs. the district's other days.

| District | All days | Rainy vs. other | Hot vs. other | High 311 vs. other |
|---|---:|---|---|---|
| Tenderloin | 1.401 | 1.385 vs 1.405 (−1.4%) | 1.492 vs 1.392 (+7.2%) | 1.568 vs 1.345 (**+16.6%**) |
| Central | 0.771 | 0.750 vs 0.776 (−3.3%) | 0.788 vs 0.770 (+2.4%) | 0.772 vs 0.771 (+0.2%) |
| Southern | 0.668 | 0.648 vs 0.672 (−3.5%) | 0.678 vs 0.667 (+1.6%) | 0.748 vs 0.641 (**+16.7%**) |
| Mission | 0.593 | 0.577 vs 0.596 (−3.1%) | 0.590 vs 0.593 (−0.5%) | 0.612 vs 0.586 (+4.5%) |
| Northern | 0.494 | 0.476 vs 0.498 (−4.4%) | 0.511 vs 0.493 (+3.7%) | 0.494 vs 0.495 (−0.2%) |
| Bayview | 0.458 | 0.457 vs 0.458 (−0.1%) | 0.436 vs 0.460 (−5.1%) | 0.476 vs 0.452 (+5.4%) |
| Richmond | 0.278 | 0.269 vs 0.279 (−3.7%) | 0.294 vs 0.276 (+6.3%) | 0.289 vs 0.274 (+5.3%) |
| Park | 0.267 | 0.250 vs 0.271 (−7.8%) | 0.286 vs 0.265 (+7.7%) | 0.257 vs 0.271 (−5.3%) |
| Ingleside | 0.209 | 0.208 vs 0.209 (−0.5%) | 0.206 vs 0.209 (−1.5%) | 0.219 vs 0.205 (+6.8%) |
| Taraval | 0.166 | 0.164 vs 0.167 (−1.4%) | 0.171 vs 0.166 (+2.9%) | 0.174 vs 0.164 (+6.1%) |

**Key findings**
- **Tenderloin** has by far the highest rate (1.401), almost twice Central (0.771) and Southern (0.668).
- On **high-311-demand days**, rates were about **17% higher** in Southern and Tenderloin.
- **Hot days** had the largest increases in Park (+7.7%), Tenderloin (+7.2%) and Richmond (+6.3%).
- **Rainy days** had slightly lower rates in all ten districts.

**Recommendation:** keep Tenderloin as the top baseline priority, and plan flexible support for Southern and Tenderloin on days that usually bring high 311 demand, such as large events.

## Data

| Source | What it adds |
|---|---|
| SF police incident reports | 768,775 reported incidents |
| SF 311 service requests | 3,923,385 requests |
| NOAA daily weather (SFO station) | Rain and maximum temperature |
| Census ACS 2019–2023 | District population for per-capita rates |

## Warehouse design

The core table, `fact_district_day`, has one row per police district per day: **21,910 district-days**. It joins to dimension tables including `dim_weather_day` (rain and heat flags) and `dim_district` (population and display names).

Day types are defined as:
- **Rainy:** precipitation > 0 (378 days)
- **Hot:** maximum temperature ≥ 80°F (208 days)
- **High 311:** requests at or above that district's own 75th percentile (548–565 days per district)

The day types can overlap, so they're compared separately, never added together. The warehouse was rebuilt from source and reconciled against the source totals (20 of 20 checks passed).

## The analysis query

```sql
WITH cutoff AS (
    SELECT district_id,
           quantile_cont(request_311_count, 0.75) AS p75_311
    FROM fact_district_day
    GROUP BY district_id
),
labeled AS (
    SELECT f.district_id, f.incident_count, k.population_total,
           w.is_rainy, w.is_hot,
           f.request_311_count >= c.p75_311 AS is_high_311
    FROM fact_district_day f
    JOIN dim_weather_day w USING (date_id)
    JOIN dim_district    k USING (district_id)
    JOIN cutoff          c USING (district_id)
),
long AS (
    SELECT district_id, incident_count, population_total, 'rainy' AS day_type, is_rainy AS flag FROM labeled
    UNION ALL
    SELECT district_id, incident_count, population_total, 'hot', is_hot FROM labeled
    UNION ALL
    SELECT district_id, incident_count, population_total, 'high 311', is_high_311 FROM labeled
)
SELECT district_id, day_type,
       ROUND(SUM(incident_count) * 1000.0
             / (ANY_VALUE(population_total) * COUNT(*)), 3) AS all_day_rate,
       COUNT(*) FILTER (WHERE flag) AS flagged_days,
       ROUND(SUM(incident_count) FILTER (WHERE flag)     * 1000.0
             / (ANY_VALUE(population_total) * COUNT(*) FILTER (WHERE flag)), 3)     AS rate_on_flagged_days,
       ROUND(SUM(incident_count) FILTER (WHERE NOT flag) * 1000.0
             / (ANY_VALUE(population_total) * COUNT(*) FILTER (WHERE NOT flag)), 3) AS rate_on_other_days,
       ROUND(100.0 * (
             (SUM(incident_count) FILTER (WHERE flag)     * 1.0 / COUNT(*) FILTER (WHERE flag))
           / (SUM(incident_count) FILTER (WHERE NOT flag) * 1.0 / COUNT(*) FILTER (WHERE NOT flag)) - 1), 1) AS pct_change
FROM long
GROUP BY district_id, day_type
ORDER BY all_day_rate DESC, district_id, day_type;
```

How it works:
1. `cutoff` finds each district's own 75th percentile of daily 311 requests, so "high demand" is relative to that district.
2. `labeled` joins weather, population and the cutoff onto each district-day and flags the three day types.
3. `long` stacks the three flags into one column so a single `GROUP BY` handles all of them.
4. The final `SELECT` computes rates per 1,000 residents per day for flagged and other days, plus the percent difference.

## Limitations

- These are **historical associations**, not causal effects or forecasts. Same-day 311 totals are only known after the day ends.
- One ACS population snapshot is used for all years, and one weather station (SFO) for all districts.
- Only **reported** incidents are counted.

## Tools

SQL · DuckDB · Python · Data Warehousing · Dimensional Modeling

*Course project, University of Illinois Urbana-Champaign, Fall 2026.*
