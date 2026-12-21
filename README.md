# Little Navmap performance profiles for X-Plane 12 aircraft

A collection of **791 aircraft performance files (`.lnmperf`)** for
[Little Navmap](https://github.com/albar965/littlenavmap), covering a large
X-Plane 12 hangar: airliners, bizjets, turboprops, GA piston aircraft,
warbirds, military jets, helicopters, gyroplanes, ultralights and the
VSKYLABS RC models.

## Why

Little Navmap uses an aircraft performance profile to calculate fuel,
time en route, top of climb / top of descent and the vertical profile of a
flight plan. Without a profile it falls back to generic values, so the
fuel and time numbers are meaningless. Hardly any X-Plane add-on ships an
`.lnmperf` file, and building one by hand (or by flying a full collection
flight for every aircraft) takes a long time. These files give every
aircraft a sensible starting point, so flight plans in Little Navmap
show realistic fuel and time from the first flight.

## How the files were generated

The profiles were produced by the script in [`generator/`](generator/):

1. It walks the X-Plane 12 `Aircraft` folder and reads every `.acf` file
   (ICAO type, description, author, engine types, fuel capacity, Vno/Vne,
   helicopter / glider flags).
2. The ICAO type (or, if the `.acf` has none, a guess from the folder and
   aircraft name) is looked up in a table of typical **cruise, climb and
   descent** speeds, vertical speeds and fuel flows, plus a minimum runway
   length. Aircraft whose `.acf` carries another type's ICAO code, or whose
   name is easily confused with another type, are listed in `OVERRIDE` in
   the script.
3. For most types these numbers were checked against POH/AFM data,
   manufacturer brochures and other public references (`generator/poh/*.py`;
   the source of each value is noted next to it).
4. Usable fuel comes from the aircraft's own `.acf`, so the tank capacity
   matches the X-Plane model.
5. Reserve, taxi and alternate fuel, runway type and jet fuel / avgas are
   derived from the aircraft type.
6. Aircraft with no known type get an estimate from their engine type and
   Vno. Radio-controlled models get speeds from their `.acf` limits and
   fuel sized for a 12–15 minute flight. Gliders without an engine and
   spacecraft are skipped.

Every profile's `Description` field says where its numbers came from:

| Source tag | Meaning | Files |
|---|---|---|
| `web-verified` | Values checked against POH / manufacturer / reference data | 392 |
| `reference-memory` | Typical published values for the type, not individually re-checked | 267 |
| `table` / `table-by-name` | Generic per-type values (type from the `.acf`, or guessed from the name) | 63 |
| `estimated`, `estimated-heli`, `estimated-rc` | No type data; estimated from engine type, Vno and fuel capacity | 69 |

`generator/report.txt` lists every aircraft with its type and source tag.

**These profiles are planning estimates, not measured data.** For a
precise profile of a single aircraft, fly it once while Little Navmap's
automatic performance collection is recording, and merge the result.

## Usage

1. Download the profile for your aircraft from [`profiles/`](profiles/).
   The file names are `<manufacturer folder> <acf name>.lnmperf`, matching
   the X-Plane `Aircraft` folder.
2. In Little Navmap, open it from the **Aircraft** menu (load aircraft
   performance). Menu wording can differ slightly between versions.
3. Check it in the performance editor (also in the **Aircraft** menu) and
   adjust it if your add-on behaves differently.

The files use the Little Navmap 3.x `.lnmperf` XML format, with
`Simulator` set to `XP12`. All values are in lbs (`FuelAsVolume = 0`),
knots TAS and feet per minute.

## Regenerating

```bat
cd generator
rem XP_AIRCRAFT defaults to the Steam X-Plane 12 path on Windows
set "XP_AIRCRAFT=C:\Program Files (x86)\Steam\steamapps\common\X-Plane 12\Aircraft"
python generate_lnmperf.py
rem only add profiles for aircraft that don't have one yet:
set ONLY_NEW=1
python generate_lnmperf.py
```

Environment variables:

- `XP_AIRCRAFT`: the X-Plane `Aircraft` folder.
- `LNM_OUT`: the output folder (default `../profiles`).
- `ONLY_NEW=1`: never touch existing files. If an existing file with the
  same name comes from a different package, the new profile gets the
  package folder name appended.

To improve a type, edit or add a line in `generator/poh/*.py`:

```python
T['C172'] = (cruiseTAS, cruiseFF_lbs_h, climbTAS, climbFPM, climbFF, descentTAS, descentFPM, descentFF, minRunwayFt)  # source
```

Pull requests with better numbers for a type (with a source) are welcome.

## Disclaimer

For flight simulation only. Not for real-world navigation or flight
planning. Aircraft and product names belong to their respective owners;
no files from the aircraft add-ons are included here.

Xchecklist checklists for the same aircraft:
[501NotImplemented/xchecklist](https://github.com/501NotImplemented/xchecklist).
