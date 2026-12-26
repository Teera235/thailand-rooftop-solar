<p align="center">
  <img src="docs/images/bangkok_footprints.jpg" alt="About 10,000 real building footprints in one patch of Bangkok, with roofs over 2,000 square metres in orange" width="100%">
</p>
<p align="center"><sub>Real footprints, one patch of Bangkok: 10,272 buildings, 114 of them with roofs over 2,000 m². Every one of these is a roof the map can score.</sub></p>

<p align="center">
  <img alt="FastAPI" src="https://img.shields.io/badge/fastapi-0.109-222222?style=flat-square">
  <img alt="BigQuery GIS" src="https://img.shields.io/badge/bigquery-GIS-222222?style=flat-square">
  <img alt="pvlib" src="https://img.shields.io/badge/pvlib-python-222222?style=flat-square">
  <img alt="Buildings" src="https://img.shields.io/badge/buildings-107.7M-222222?style=flat-square">
</p>

<p align="center">
  <b>Click any roof in Thailand and get its solar size, yearly output, cost, payback and CO₂ saved.</b><br>
  Google Open Buildings footprints, BigQuery GIS and a transparent calculation you can check by hand.
</p>

---

## Why this exists

Most people who ask about rooftop solar want one answer first: is it worth it for this building? Getting that answer usually means a site visit or a sales quote. Yet the inputs for a first estimate already exist as open data: a footprint for almost every building in the country, national irradiance figures, and published tariffs and installation costs.

This project puts those together on a map. It is a screening tool. It tells you which roofs deserve a closer look, not what to sign.

## How it works

<img src="docs/images/hero.png" alt="Rooftop solar: solar potential for every building footprint in Thailand" width="100%">

![From Google Open Buildings through BigQuery and FastAPI to a React map, then a five step calculation. Diagram by the author.](docs/images/architecture.png)

1. **Footprints.** Google Open Buildings v3 for Thailand, 107,682,434 polygons with a confidence score, loaded into BigQuery.
2. **Query.** The FastAPI backend on Cloud Run asks BigQuery GIS for the buildings inside the current map view or within a radius.
3. **Map.** React and Leaflet draw the footprints over satellite imagery, styled by detection confidence.
4. **Calculate.** Clicking a roof calls `POST /solar/calculate`, which models the system with pvlib (tilt at latitude, facing south). If that call fails, the frontend falls back to the simple calculation below.

## Features

**A fallback you can audit.** The simple calculation, with every constant written down:

| Step | Formula | Default |
|---|---|---|
| Usable roof | footprint area × usable ratio × confidence | 50% usable |
| System size | usable area × panel efficiency | 20% (mono) |
| Yearly energy | kWp × irradiance × 365 × system efficiency | 5.06 kWh/m²/day, 80% |
| Cost | kWp × 1000 × cost per Wp | 25 THB/Wp |
| Savings | yearly energy × tariff | 4.18 THB/kWh |
| Payback | cost ÷ savings | |
| CO₂ avoided | yearly energy × grid factor | 0.40 kgCO₂/kWh |

**What the simple model actually says.** Because cost and savings both scale with system size, roof area cancels out of the payback. With the default constants every roof pays back in about **4.0 years** in this fallback. The chart shows how that number moves with the two inputs that matter.

![Payback against electricity rate for three installation costs. Diagram by the author.](docs/images/payback.png)

That is worth knowing before trusting the map: the ranking between buildings comes from size and confidence, not from payback.

**API.** `/buildings/bbox`, `/buildings/nearby`, `/stats`, `/stats/distribution`, `/weather/forecast`, `/solar/forecast` and `POST /solar/calculate`.

## Quickstart

```bash
# frontend
cd solar-panel-detection-main/frontend
npm install
echo "REACT_APP_BUILDINGS_API_URL=<your backend url>" > .env
npm start                      # http://localhost:3000

# backend
cd ../backend
pip install -r requirements-bigquery.txt
uvicorn api_bigquery:app --reload
```

The backend needs a Google Cloud project with the Open Buildings table loaded into BigQuery. `dataflow/` has the scripts to convert and load it, and `deploy-*.ps1` covers Cloud Run and Firebase Hosting.

## Repository layout

```
solar-panel-detection-main/
  frontend/          React 18, Leaflet, Esri imagery
  backend/           FastAPI, BigQuery client, pvlib endpoint
  dataflow/          CSV to Parquet, GCS to BigQuery and Cloud SQL loaders
  database/          schema
  deploy-*.ps1       Cloud Run and Firebase deploy scripts
  test_*.py          API checks (weather API key read from WXTECH_API_KEY)
```

## Limitations and next steps

- The fallback uses one national irradiance value. Northern and southern Thailand differ, and so does roof orientation and shading.
- No panel degradation, no self consumption limit, no tariff changes, no financing cost. Real payback will be longer.
- Open Buildings has false positives and merged roofs, which is why confidence is part of the usable area.
- The frontend folder includes `node_modules` and a build. Removing them would cut the repository from about 600 MB to a few MB.

## Credits

Built by Teerathap Yaisungnoen. Data: Google Open Buildings v3, World Bank Global Solar Atlas, IEA PVPS Thailand.

## License

No license file yet. All rights reserved until one is added.
