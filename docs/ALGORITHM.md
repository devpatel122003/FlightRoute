# Routing Algorithm

This page explains how `main.py` turns an origin and a destination into a list of layover airports. All of the logic is inside the `process_form()` handler for `POST /output`.

## Problem

Given:
- a set of airports, each with a latitude and longitude (`Data.csv`, 7,184 rows)
- an aircraft range `R` (`plane_max_capacity = 6000` km)
- an origin `O` and a destination `D` (ICAO codes)

Find a sequence of airports `O → L1 → L2 → … → D` where each leg is shorter than `R`, using few stops.

## 1. Distance between two airports

`calculate_distance_using_coordinates(p1, p2)` uses the **spherical law of cosines**:

```
d = 3963.0 × arccos( sin φ1 · sin φ2 + cos φ1 · cos φ2 · cos(λ2 − λ1) )   # miles
d_km = d × 1.609344
```

`φ` is latitude and `λ` is longitude, both converted to radians. 3,963 miles is the Earth's mean radius. `calculate_distance_using_four_digit_code(a, b)` looks up both codes in a dictionary (`needed_data`, built from `Data.csv`) and calls the function above.

## 2. Main loop

```
current ← O
layovers ← []
loop:
    if dist(current, D) < R:            # can fly the rest nonstop
        stop
    box ← lat/lon rectangle with corners current and D
    candidates ← airports strictly inside box
    reachable  ← candidates with dist(current, c) < R
    next ← the reachable airport whose dist(current, c) is closest to R (the farthest one under R)
    if next is none:
        stop                            # no airport to hop to
    layovers.append(next)
    current ← next
return layovers   (or ["No Layovers Needed"] if empty)
```

### Search box

The box covers latitudes between `min(lat_current, lat_D)` and `max(...)`, and longitudes between `min(lon_current, lon_D)` and `max(...)`. Only airports **strictly** inside are kept, so the current airport and the destination (both on corners) are never candidates.

Each new layover is strictly inside the old box, so the next box is strictly smaller. This is why the loop always ends.

### Detour score (computed, used only as a tiebreak)

For each candidate the code also computes `dist(current, c) + dist(c, D)`. That is how far you would fly if you went through `c` instead of straight. The candidates are sorted by this score before the reachability filter. Since `find_closest_lesser_key` then picks by distance from `current`, the detour score only matters when two candidates are exactly the same distance away.

### Hop selection

`find_closest_lesser_key(new_dic, R)` returns the key whose value is the largest one still below `R`. In practice this means "go as far as the aircraft can in one leg, staying inside the box". Greedy farthest-hop keeps the stop count low, but it does not guarantee the minimum number of stops or the shortest total distance.

## Worked example: Mumbai (`VABB`) to New York JFK (`KJFK`)

| Step | Current | dist to KJFK | Chosen hop | Leg |
|---|---|---:|---|---:|
| 1 | `VABB` Mumbai (19.09, 72.87) | 12,546 km | `HLLS` (Sabha, Libya) | 5,996 km |
| 2 | `HLLS` Sabha, Libya | 7,966 km | `LPCR` (Corvo, Azores) | 4,416 km |
| 3 | `LPCR` Corvo | 3,595 km | under range, stop | 3,595 km |

Result: `VABB → HLLS → LPCR → KJFK`, total 14,007 km against a 12,546 km direct distance.

You can reproduce this by submitting `VABB` / `KJFK` to `/output`, or by calling the same functions from a Python shell.

## Complexity

Let `N` = number of airports (7,184) and `k` = number of layovers.

- Each loop iteration scans all `N` rows for the box test, then computes distances for the candidates: **O(N)** per hop.
- Total: **O(k · N)**. `Data.csv` is also re-read with pandas on every request.

## Known limitations

| Issue | Cause | Effect |
|---|---|---|
| Antimeridian routes | Box uses raw `min`/`max` longitude | `KSFO → RJTT` searches across the US instead of the Pacific. Its last leg comes out at 11,273 km |
| Silent partial result | Loop breaks when no candidate is reachable | Returns layovers so far without checking the last leg |
| Box vs great circle | A lat/lon rectangle is not the great-circle path | Can miss good airports on long or polar routes |
| Precision | Law of cosines loses accuracy for very short distances | Small rounding error on nearby airports (not significant at this range) |
| Fixed range | Hard-coded `plane_max_capacity` | Can't plan for different aircraft without editing code |

## Ideas for improvement

- Use the haversine formula (stable for small distances) and wrap longitudes to handle 180°.
- Replace the box with a corridor around the great-circle path, or model the problem as a graph and run Dijkstra/A* with edges limited to `R`, which gives the fewest stops or the shortest distance.
- Load `Data.csv` once at startup and use a spatial index (e.g. a k-d tree or `BallTree` with haversine metric).
- Take range as a form input, possibly from the "Preferred Aircraft Type" field that already exists.
