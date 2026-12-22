# FlightRoute: Layover Planner for Range-Limited Aircraft

FlightRoute is a Flask web app that plans a multi-stop flight path between any two airports in the world. Many aircraft can't fly a long route nonstop because their range is limited. You enter two airport codes and FlightRoute picks the layover airports so that every leg stays within the aircraft's range (6,000 km by default). It searches a dataset of **7,184 airports in 237 countries**.

This project is the basis of the paper **"A Pioneering and Robust Technique for Optimizing Aerial Route Planning"**, published in *IJIMS* (Inderscience). <!-- VERIFY: journal full name, publication year (2025 vs 2026) and DOI link -->

![Python](https://img.shields.io/badge/Python-3.9%2B-3776AB?logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-web%20app-000000?logo=flask)
![MongoDB](https://img.shields.io/badge/MongoDB-query%20log-47A248?logo=mongodb&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-data-150458?logo=pandas)

---

## Contents

- [What it does](#what-it-does)
- [How the routing works](#how-the-routing-works)
- [Example routes](#example-routes)
- [Repository layout](#repository-layout)
- [Quick start](#quick-start)
- [Known issues and limitations](#known-issues-and-limitations)
- [Documentation](#documentation)
- [Publication](#publication)

## What it does

| Input | Output |
|---|---|
| Origin airport (4-letter ICAO code, e.g. `VABB` for Mumbai) | The list of layover airports, in order |
| Destination airport (ICAO code, e.g. `KJFK` for New York JFK) | Or `No Layovers Needed` if the direct distance is under the range |

Every query (or the error, if a code is not found) is also saved to a local MongoDB collection, so all the searches can be looked at later.

The site also has a home page, a "Discover" page that lists destinations (Kashmir, Istanbul, Paris, Bali, Dubai, Geneva, Port Blair, Rome) and an About page.

## How the routing works

The planner is greedy: from the current airport it jumps to the **farthest airport it can still reach that also lies between it and the destination**, then repeats.

```mermaid
flowchart TD
    A[Origin, Destination] --> B{Distance current to destination<br/>under 6,000 km?}
    B -- yes --> Z[Done: return layovers]
    B -- no --> C[Draw a latitude/longitude box<br/>with current and destination as corners]
    C --> D[Collect every airport inside the box]
    D --> E[Keep those within 6,000 km of current]
    E --> F{Any left?}
    F -- no --> Z
    F -- yes --> G[Pick the one farthest from current<br/>that is still under 6,000 km]
    G --> H[Add it as a layover; it becomes current]
    H --> B
```

1. **Distance.** Great-circle distance using the spherical law of cosines, with Earth's radius taken as 3,963 miles and converted to km (× 1.609344).
2. **Search area.** The box shrinks with every hop because the new airport is always strictly inside the previous box. So the loop always ends.
3. **Choice of hop.** Among reachable airports in the box, the one with the largest distance under the range wins. This keeps the number of stops low.

The full walkthrough, with the math and a worked example, is in [`docs/ALGORITHM.md`](docs/ALGORITHM.md).

## Example routes

These were produced by running the routing logic in `main.py` unchanged against `Data.csv` (range 6,000 km):

| From | To | Direct (km) | Layovers | Leg lengths (km) |
|---|---|---:|---|---|
| `VABB` Mumbai | `KJFK` New York JFK | 12,546 | `HLLS` (Libya), `LPCR` (Azores) | 5,996 / 4,416 / 3,595 |
| `VIDP` Delhi | `EGLL` London Heathrow | 6,739 | `LIPX` (Verona, Italy) | 6,000 / 1,075 |
| `VABB` Mumbai | `YSSY` Sydney | 10,170 | `WAMM` (Manado, Indonesia) | 5,996 / 4,812 |
| `VEHK` Hirakud | `SBIT` Itumbiara, Brazil | 15,149 | `HTSN` (Tanzania), `FHAW` (Ascension Island) | 5,982 / 5,487 / 3,941 |
| `KBOS` Boston | `KLAX` Los Angeles | 4,198 | No layovers needed | 4,198 |

Routes that cross the 180° longitude line (for example San Francisco to Tokyo) don't plan correctly yet. See [limitations](#known-issues-and-limitations).

## Repository layout

```
FlightRoute/
├── main.py                       # Flask app + routing algorithm
├── Data.csv                      # 7,184 airports: name, city, country, IATA, ICAO, lat, lon
├── app.log                       # Sample log from a local run (Nov 2023)
├── requirements.txt              # Python dependencies
├── Flight Route Simulation/      # Front end (HTML/CSS + images/video)
│   ├── index.html                # Home: services, locations, packages, newsletter
│   ├── locations.html            # "Discover" destination pages
│   ├── register.html             # Route search form
│   ├── about.html
│   ├── css/style.css
│   └── files/                    # Images, logo, background video (bgvid.mp4, ~24 MB)
└── docs/
    ├── ALGORITHM.md              # How the layover search works, step by step
    ├── ARCHITECTURE.md           # Routes, data flow, dataset, MongoDB schema
    └── SETUP.md                  # Running it locally, including folder setup
```

## Quick start

**Requirements:** Python 3.9+ and MongoDB running on `localhost:27017`.

```bash
git clone https://github.com/devpatel122003/FlightRoute.git
```

```bash
cd FlightRoute && pip install -r requirements.txt
```

Flask looks for pages in `templates/` and assets in `static/`, but in this repo the front end is in `Flight Route Simulation/`. The result and error pages (`output.html`, `error.html`) are also not committed. So the app needs a small setup step before it serves pages end to end. [`docs/SETUP.md`](docs/SETUP.md) has the exact steps.

```bash
python main.py
```

Then open http://127.0.0.1:5000.

Use a disposable MongoDB instance. The handler writes every request to it, including failed ones, and the write happens *before* the page renders. So a request can be stored even when rendering then fails.

### Check the data without starting MongoDB

```bash
python - <<'CHECK'
import csv
with open("Data.csv", encoding="utf-8-sig") as source:
    rows = csv.DictReader(source)
    assert {"four_digit", "l1", "l2"} <= set(rows.fieldnames)
    print(sum(1 for row in rows if len(row["four_digit"]) == 4))
CHECK
```

This counts rows with a 4-character code (7,179 of 7,184). It does not validate coordinates or guarantee a route.

## Known issues and limitations

**Repo state**
- The front end isn't in the `templates/` and `static/` layout Flask expects, and `output.html` and `error.html` are missing (see [SETUP](docs/SETUP.md)).
- The search form in `register.html` has no `action="/output" method="post"`, and it asks for "Departure City". The backend actually expects ICAO airport codes. The other form fields (times, days, aircraft, services) are not used by the backend yet.

**Algorithm**
- **Antimeridian:** the search box is built from raw longitudes, so a route that crosses 180° (e.g. `KSFO` to `RJTT`) searches the wrong side of the globe.
- **Silent partial routes:** if no airport in the box is within range, the loop stops and returns the layovers found so far. It does not check that the final leg fits the range.
- **Box, not corridor:** the latitude/longitude box only approximates the great-circle path, so on long or high-latitude routes it can miss good airports or include poor ones.
- **Box edges:** the comparisons are strict, so airports exactly on the box edge are skipped. If the current airport and the destination share a latitude or longitude, the box has no inside and no stop can be found.
- **Geography only:** reachability is based on distance alone. Airline schedules, airspace and runways are not checked.
- **Runtime:** `Data.csv` is re-read and every airport is scanned on each request (fine for 7,184 rows, but not indexed).
- **Fixed range:** 6,000 km is hard-coded as `plane_max_capacity` in `main.py`.

## Documentation

| Doc | What's inside |
|---|---|
| [`docs/ALGORITHM.md`](docs/ALGORITHM.md) | Distance formula, search box, hop selection, worked example, complexity |
| [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) | Flask routes, request flow, dataset columns, MongoDB document shape, front-end pages |
| [`docs/SETUP.md`](docs/SETUP.md) | Installing, arranging templates/static, running, troubleshooting |

## Publication

> "A Pioneering and Robust Technique for Optimizing Aerial Route Planning," *IJIMS*, Inderscience.
<!-- VERIFY: author list, year, volume/issue, DOI link -->

## Author

**Dev Patel**: [GitHub](https://github.com/devpatel122003) · [LinkedIn](https://linkedin.com/in/devpatel122003)
