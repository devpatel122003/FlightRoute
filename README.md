# FlightRoute

Flask prototype for finding intermediate airports when a flight exceeds a distance limit.

[main.py](main.py) reads airport coordinates from `Data.csv`. The form handler uppercases two four-character codes, considers airports inside the rectangle between the current airport and destination, and advances to an intermediate stop within range. This greedy filter can miss routes that require leaving the rectangle.

## Inspect a route locally

Use Python 3 and install dependencies with `python -m pip install flask pandas numpy pymongo`. Review the MongoClient target first and point it at a disposable MongoDB instance. The handler writes both successful and failed requests.

Run `python main.py` from the root. The intended flow starts at `/FlightRoutes` and posts form fields `origin` and `destination` to `/output`. Pick two codes from the CSV column `four_digit`.

**Rendering is incomplete.** Flask looks in `templates/`, while the [HTML files](Flight%20Route%20Simulation/) live elsewhere. The expected output and error templates are missing. The server can fail during rendering even after a database write. For a standalone preview, open [the landing page](Flight%20Route%20Simulation/index.html).

## How the next stop is chosen

1. The form supplies two codes. The handler builds a lookup from the CSV columns `four_digit`, `l1` and `l2`.
2. The distance check uses a fixed limit of 6,000. If the destination is closer than the limit, the loop finishes. On the first leg that yields **No Layovers Needed**.
3. Otherwise the code restricts candidates to the interior of the coordinate rectangle, ranks them and selects a reachable stop. That stop becomes the source for the next iteration.
4. The handler stores a record and renders the route or error page.

The strict coordinate comparisons exclude airports on the rectangle boundary. Two airports sharing a latitude or longitude therefore make a useful edge case. The model estimates geographic reachability without checking airline schedules.

## Check the data without starting MongoDB

```sh
python - <<'CHECK'
import csv
with open("Data.csv", encoding="utf-8-sig") as source:
    rows = csv.DictReader(source)
    assert {"four_digit", "l1", "l2"} <= set(rows.fieldnames)
    print(sum(1 for row in rows if len(row["four_digit"]) == 4))
CHECK
```

This counts candidate rows. It does not validate coordinates or guarantee a route.
