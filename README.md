<p>
<picture>
  <source media="(max-width: 600px)" srcset="https://raw.githubusercontent.com/dupre1/dupre1/main/assets/field-mobile.svg">
  <img width="100%" alt="Map of farm fields in 10 metre pixels, coloured by soil moisture. See where a field needs water, with no sensors in it." src="https://raw.githubusercontent.com/dupre1/dupre1/main/assets/field.svg">
</picture>
</p>

# Smart Farming

**Shows where a field needs water, for every 10 m, from open satellite and weather data.**

- **Problem:** Soil sensors measure one spot and have to be bought for every field.
- **What I built:** The whole product: data pipelines, soil-moisture models, API, web app and machine export.
- **Value:** A planner sees which fields need water and gets a map with a dose for each zone, with no hardware in the ground.

The product is in development, so the code is private. I'm happy to walk you through it.

## Physics first

The live system runs FAO-56, a standard water-balance model, with rain, evapotranspiration, vegetation index, crop calendar and soil data for each pixel.

Next to it sits a hybrid. The water balance is rewritten so that PyTorch can differentiate through it. A pretrained transformer (Presto) reads each pixel's time series, and a small network predicts the physical parameters. The physics stays in the loop.

**The hybrid replaces the plain model only if it wins on held-out places and later dates.** That comparison on real training data is still to be run, so there is no accuracy figure here yet.

```mermaid
flowchart LR
  S[Sentinel-1 and 2] --> P[Pixel time series]
  W[Weather] --> P
  T[Terrain and soil] --> P
  P --> FAO[FAO-56 water balance, live]
  P --> HYB[Transformer sets the parameters, candidate]
  FAO --> B{Benchmark}
  HYB --> B
  B --> M[Soil moisture map]
  M --> Z[Irrigation zones]
```

## How the comparison is set up

- Whole regions are held out, because neighbouring pixels are too alike for a random split.
- Later dates are held out as well.
- Metrics are correlation, unbiased RMSE, bias and KGE, with bootstrap intervals and paired tests corrected for multiple comparisons.

## The system around it

Nine Python services, from ingestion to prescription, behind a FastAPI gateway. A React and MapLibre app for planners. More than 1,400 Python tests.

Irrigation maps export as Shapefile and ISO-XML. The export has not been tested on a real machine terminal yet.

## Stack

Python, PyTorch, Presto, FastAPI, SQLite, React, TypeScript, MapLibre GL, Docker, pytest, vitest
