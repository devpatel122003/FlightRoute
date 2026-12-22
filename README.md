# FlightRoute

Flask prototype for finding intermediate airports when a flight exceeds a distance limit.

[main.py](main.py) reads airport coordinates from `Data.csv`. The form handler uppercases two four-character codes, considers airports inside the rectangle between the current airport and destination, and advances to an intermediate stop within range. This greedy filter can miss routes that require leaving the rectangle.

## Inspect a route locally

Use Python 3 and install dependencies with `python -m pip install flask pandas numpy pymongo`. Review the MongoClient target first and point it at a disposable MongoDB instance. The handler writes both successful and failed requests.

Run `python main.py` from the root. The intended flow starts at `/FlightRoutes` and posts form fields `origin` and `destination` to `/output`. Pick two codes from the CSV column `four_digit`.

**Rendering is incomplete.** Flask looks in `templates/`, while the [HTML files](Flight%20Route%20Simulation/) live elsewhere. The expected output and error templates are missing. The server can fail during rendering even after a database write. For a standalone preview, open [the landing page](Flight%20Route%20Simulation/index.html).
