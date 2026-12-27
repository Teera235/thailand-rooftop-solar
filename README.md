<p align="center">
  <img src="docs/images/bangkok_footprints.jpg" alt="About 10,000 real building footprints in one patch of Bangkok, with roofs over 2,000 square metres in orange" width="100%">
</p>
<p align="center"><sub>Real footprints, one patch of Bangkok: 10,272 buildings, 114 of them with roofs over 2,000 m². Drawn from Overture Maps, which merges Google Open Buildings with OpenStreetMap and other sources.</sub></p>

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

**Click a roof, read the numbers.**

![The map app with one roof selected and its solar estimate](docs/images/app.jpg)

<sub>The app from this repository running locally, with the real backend calculation. BigQuery was replaced by a small local file of Open Buildings footprints, and the satellite basemap was left off.</sub>

Footprints are coloured by how sure Google's model is that they are buildings: green from 90%, blue from 80%, orange from 70%. The confidence also shrinks the usable roof area, so a doubtful building gets a smaller system.

**A physical model first.** `POST /solar/calculate` walks through a full year, hour by hour:

1. Sun position for the roof's latitude and longitude, with pvlib.
2. Clear sky irradiance, then its projection onto a panel tilted at the latitude and facing south.
3. Cell temperature from the SAPM model, at 30 °C air and 2 m/s wind.
4. DC power from PVWatts, losing 0.4% for each degree above 25 °C, then 96% inverter efficiency.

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

**Two models, two answers.** The same 200 m² roof at 0.9 confidence, sent to the backend for three cities:

![Yearly yield per kWp for three cities against the flat fallback. Diagram by the author.](docs/images/two_models.png)

| Place | System | Yearly energy | Payback |
|---|---|---|---|
| Chiang Mai, pvlib | 18 kWp | 36,578 kWh | 2.9 years |
| Bangkok, pvlib | 18 kWp | 37,198 kWh | 2.9 years |
| Hat Yai, pvlib | 18 kWp | 38,193 kWh | 2.8 years |
| Any place, fallback | 18 kWp | 26,595 kWh | 4.0 years |

The pvlib path uses a **clear sky** model, a year in which no cloud ever passes. That makes it the more detailed model and the more optimistic one, by about 40%. For a real decision, the fallback of 1,478 kWh per kWp is the safer number.

**A forecast for the next days.** With a WxTech API key set, the backend turns hourly solar radiation, temperature and rain into expected generation for the next 24 hours and a short weekly outlook.

## API

| Endpoint | What it returns |
|---|---|
| `GET /buildings/bbox` | buildings inside a map view, largest first, up to 5,000 |
| `GET /buildings/nearby` | buildings around a point, nearest first, up to 1,000 |
| `GET /stats` | count, average confidence and area for the whole table |
| `GET /stats/distribution` | histogram of confidence and area |
| `POST /solar/calculate` | system size, energy, cost, payback and CO₂ for one roof |
| `GET /weather/forecast` | next 24 hours of weather at a point |
| `GET /solar/forecast` | expected generation for a given system size |

```bash
curl -X POST http://localhost:8080/solar/calculate \
  -H "content-type: application/json" \
  -d '{"latitude": 13.75, "longitude": 100.5, "area_m2": 200, "confidence": 0.9}'
```

Shortened response:

```json
{
  "system_size_kwp": 18.0,
  "annual_production_kwh": 37198,
  "installation_cost_thb": 450000,
  "payback_period_years": 2.9,
  "irradiance_source": "pvlib (Clear Sky Model)"
}
```

The response always names its irradiance source, so a reader can tell which model answered.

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
uvicorn api_bigquery:app --reload --port 8080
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
- The pvlib path has no cloud in it. Replacing clear sky irradiance with a measured typical year is the most valuable fix.
- `/buildings/nearby` converts metres to longitude using the latitude itself instead of its cosine. Around Bangkok a 500 m search only reaches about 35 m east and west. The fix is `cos(radians(lat))`.
- pandas is pinned to 2.1.4 for a reason: version 3 removed the `"H"` frequency code, and the backend then drops to the fallback with only a line in the log.
- No panel degradation, no self consumption limit, no tariff changes, no financing cost. Real payback will be longer.
- Open Buildings has false positives and merged roofs, which is why confidence is part of the usable area.
- The frontend folder includes `node_modules` and a build. Removing them would cut the repository from about 600 MB to a few MB.

## Credits

Built by Teerathap Yaisungnoen. Data: Google Open Buildings v3, World Bank Global Solar Atlas, IEA PVPS Thailand.

## License

No license file yet. All rights reserved until one is added.
