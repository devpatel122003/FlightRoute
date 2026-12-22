# Architecture

## Overview

```mermaid
flowchart LR
    U[Browser] -->|GET pages| F[Flask app<br/>main.py]
    U -->|POST /output<br/>origin, destination| F
    F -->|read| C[(Data.csv<br/>7,184 airports)]
    F -->|insert query + result| M[(MongoDB<br/>routes.collection)]
    F -->|render output.html / error.html| U
```

A single Flask process serves the HTML pages and runs the route search. There is no separate API or front-end build step.

## Flask routes

| Method | Path | Template | Purpose |
|---|---|---|---|
| GET | `/` | `index.html` | Home page |
| GET | `/about` | `about.html` | About page |
| GET | `/discover` | `locations.html` | Destination gallery |
| GET | `/FlightRoutes` | `register.html` | Route search form |
| POST | `/output` | `output.html` or `error.html` | Runs the planner (see [ALGORITHM.md](ALGORITHM.md)) |

### `POST /output`

Form fields read by the backend:

| Field | Example | Notes |
|---|---|---|
| `origin` | `vabb` | Upper-cased, must match a `four_digit` (ICAO) code |
| `destination` | `KJFK` | Same |

Template variables passed to `output.html`: `origin`, `destination`, `route` (list of ICAO codes, or `["No Layovers Needed"]`).

If either code is unknown, a `KeyError` is caught and `error.html` is rendered.

## Request flow

1. The user submits the form with two ICAO codes.
2. `Data.csv` is loaded with pandas and a `code → [lat, lon]` dictionary is built.
3. The greedy layover search runs.
4. A document is written to MongoDB.
5. The result page is rendered.

## Dataset: `Data.csv`

7,184 airports from 237 countries. Top countries by count: United States (1,435), Canada (417), Australia (296), Germany (241), Russia (238).

| Column | Meaning | Notes |
|---|---|---|
| `Airport Name` | Full name | |
| `City` | City served | 44 blank |
| `Country` | Country | |
| `three-digit code` | IATA code (e.g. `BOM`) | 1,532 blank. Not used by the code |
| `four_digit` | ICAO code (e.g. `VABB`) | Unique. **This is the lookup key** |
| `l1` | Latitude in degrees | −90 to 82.5 |
| `l2` | Longitude in degrees | −179.9 to 180 |

## MongoDB

- Connection: `mongodb://localhost:27017/` (hard-coded in `main.py`)
- Database: `routes`, collection: `collection`

Successful query:
```json
{ "source": "VABB", "destination": "KJFK", "LayOvers": ["HLLS", "LPCR"] }
```

Direct flight:
```json
{ "source": "KBOS", "destination": "KLAX", "LayOvers": ["No Layovers Needed"] }
```

Bad input:
```json
{ "source": "ABCD", "destination": "KJFK", "Error": "Incorrect Input" }
```

MongoDB must be running for `/output` to succeed, because `insert_one` is called on every request. The page routes work without it.

## Logging

Logging calls in `main.py` are commented out. `app.log` is a sample from a local run on 2 Nov 2023 that had logging turned on. It shows the pages being loaded from `/static/css/...` and `/static/images/...`, plus several form submissions.

## Front end (`Flight Route Simulation/`)

Static HTML and CSS (Poppins / Paytone One fonts from Google Fonts, Boxicons from unpkg). No JavaScript framework.

| File | Content |
|---|---|
| `index.html` | Background video banner, services, 8 location cards, 4 travel packages, newsletter form |
| `locations.html` | Sections for Kashmir, Istanbul, Paris, Bali, Dubai, Geneva, Port Blair, Rome (anchor links from home) |
| `register.html` | Route search form: origin, destination, preferred times, days, aircraft type, services |
| `about.html` | About / mission text |
| `css/style.css` | All styles |
| `files/` | `l1–l8` location images, `p1–p4` package images, `t1–t8` images, `1a–4a` service icons, `logo.png`, `bgvid.mp4` |

Pages link to each other as static files (`index.html`, `./files/...`). When served through Flask they need to point to Flask routes and `static/` paths instead. See [SETUP.md](SETUP.md).
