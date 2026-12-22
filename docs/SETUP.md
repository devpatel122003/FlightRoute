# Setup

## Requirements

- Python 3.9 or newer
- MongoDB Community Server, running on `localhost:27017`
- Git

## 1. Clone and install

```bash
git clone https://github.com/devpatel122003/FlightRoute.git
```

```bash
cd FlightRoute
```

```bash
python -m venv .venv && source .venv/bin/activate
```

On Windows, activate with `.venv\Scripts\activate` instead.

```bash
pip install -r requirements.txt
```

## 2. Start MongoDB

Using Docker:

```bash
docker run -d --name flightroute-mongo -p 27017:27017 mongo:7
```

Or start a locally installed `mongod`.

## 3. Arrange templates and static files

`main.py` calls `render_template(...)`, which looks in `templates/`, and Flask serves assets from `static/`. The committed front end is in `Flight Route Simulation/` with relative paths. The original local run (see `app.log`) used `static/css/` and `static/images/`.

```bash
mkdir -p templates static/images
```

```bash
cp "Flight Route Simulation"/*.html templates/
```

```bash
cp -r "Flight Route Simulation/css" static/ && cp "Flight Route Simulation"/files/* static/images/
```

Then, in each file in `templates/`:

| Change | From | To |
|---|---|---|
| Stylesheet | `css/style.css` or `./css/style.css` | `/static/css/style.css` |
| Images / video | `./files/` | `/static/images/` |
| Nav links | `index.html`, `locations.html`, `register.html`, `about.html` | `/`, `/discover`, `/FlightRoutes`, `/about` |
| Search form (`register.html`) | `<form action="" ...>` | `<form action="/output" method="post">` |

## 4. Add the result pages

`output.html` and `error.html` are not in the repo. Minimal versions:

`templates/output.html`
```html
<!DOCTYPE html>
<html lang="en">
<head><meta charset="UTF-8"><title>Route</title>
<link rel="stylesheet" href="/static/css/style.css"></head>
<body>
  <h1>{{ origin }} → {{ destination }}</h1>
  <ol>{% for stop in route %}<li>{{ stop }}</li>{% endfor %}</ol>
  <a href="/FlightRoutes">Search again</a>
</body>
</html>
```

`templates/error.html`
```html
<!DOCTYPE html>
<html lang="en">
<head><meta charset="UTF-8"><title>Error</title></head>
<body>
  <h1>Airport code not found</h1>
  <p>Enter 4-letter ICAO codes, for example VABB (Mumbai) or KJFK (New York JFK).</p>
  <a href="/FlightRoutes">Try again</a>
</body>
</html>
```

## 5. Run

```bash
python main.py
```

Open http://127.0.0.1:5000, go to **Flight Routes**, and search `VABB` to `KJFK`. The expected layovers are `HLLS`, `LPCR`.

To test the endpoint without the form:

```bash
curl -X POST -d "origin=VABB&destination=KJFK" http://127.0.0.1:5000/output
```

Run the app from the repo root, because `Data.csv` is opened with a relative path.

## Configuration

These values are hard-coded in `main.py`:

| Setting | Where | Default |
|---|---|---|
| Aircraft range | `plane_max_capacity` | `6000` (km) |
| MongoDB URI | `pymongo.MongoClient(...)` | `mongodb://localhost:27017/` |
| Database / collection | `client["routes"]["collection"]` | `routes` / `collection` |
| Dataset path | `pd.read_csv(...)` | `Data.csv` |
| Debug mode | `app.run(debug=True)` | on |

To turn on file logging, uncomment the `logging.basicConfig(...)` line and the `app.logger` calls.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `jinja2.exceptions.TemplateNotFound: index.html` | No `templates/` folder | Step 3 |
| Page loads without styling or images | Paths still point to `./files/` or `css/` | Update paths to `/static/...` |
| `TemplateNotFound: output.html` | Result pages missing | Step 4 |
| `ServerSelectionTimeoutError` on search | MongoDB not running | Step 2 |
| Always shows the error page | City names entered instead of ICAO codes | Use codes like `EGLL`, `VIDP` (look them up in `Data.csv`, column `four_digit`) |
| `FileNotFoundError: Data.csv` | Started from another directory | Run from the repo root |
| Submitting the form reloads the same page | Form has no `action`/`method` | Set `action="/output" method="post"` |
