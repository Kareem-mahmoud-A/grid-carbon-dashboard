# Grid Carbon Dashboard — GB electricity, 2024

A single-page dashboard of the British grid's half-hourly carbon intensity and generation mix for 2024, built from the NESO Carbon Intensity API.

## What it shows
- **Average intensity** (gCO2/kWh) across the selected months
- **Low-carbon share** — wind + solar + hydro + nuclear + biomass as a percentage of generation
- **Cleanest month** and **peak-hour intensity** (highest average hour across the selection)
- **Top fuels** ranked by average share
- **Generation mix** donut with the low-carbon figure in the centre
- **Fuel share over the year** as a stacked area
- **Winter vs summer** grouped bars by hour block
- **Hour-by-month intensity heatmap** and a monthly intensity line

All figures recompute from the month range control at the top (`?m0=&m1=`, 0-11).

## Data
- `raw/intensity.json` (not committed in this repository) — half-hourly national carbon intensity, 2024 (`carbon-intensity/forecast` + `actual`)
- `raw/generation.json` (not committed in this repository) — half-hourly generation mix percentages, 2024

Source: NESO (National Energy System Operator) Carbon Intensity API. Contains NESO data licensed under the Open Government Licence v3.0.

Notes: intensity figures are the API's `actual` values where present (a small number of half-hours are forecast-only and are skipped). Monthly and hourly figures are simple means of the half-hourly records; generation mix percentages are averaged per fuel and do not sum to exactly 100 after averaging.

## Build

`index.html` is the published output: one self-contained page with its data, CSS and chart kit
inlined. The generator and the verification script that produced it are not in this repository, so
the page cannot be rebuilt or re-verified from here.

## Files
- `index.html` — the dashboard (open directly, no server needed)
