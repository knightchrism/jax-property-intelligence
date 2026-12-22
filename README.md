# jax-property-intelligence

[![OpenSSF Scorecard](https://api.scorecard.dev/projects/github.com/knightchrism/jax-property-intelligence/badge)](https://scorecard.dev/viewer/?uri=github.com/knightchrism/jax-property-intelligence)

**Duval County parcels, assessor records and addresses, loaded into PostGIS and explorable on an interactive map.**

<p>
  <a href="LICENSE"><img alt="License: All rights reserved" src="https://img.shields.io/badge/license-All%20rights%20reserved-00e5ff?style=flat-square"></a>
  <img alt="Python" src="https://img.shields.io/badge/python-3-00e5ff?style=flat-square&logo=python&logoColor=white">
  <img alt="PostGIS" src="https://img.shields.io/badge/PostgreSQL-PostGIS-0b1220?style=flat-square&logo=postgresql">
  <img alt="GeoPandas" src="https://img.shields.io/badge/GeoPandas-Shapely-0b1220?style=flat-square">
  <img alt="Leaflet" src="https://img.shields.io/badge/Leaflet-map-0b1220?style=flat-square&logo=leaflet">
</p>

**[Live demo: Riverside property explorer &rarr;](https://knightchrism.github.io/jax-property-intelligence/)**

Operational geospatial data engineering for Duval County: parcel geometry, Property Appraiser tax-roll records, and site addresses are profiled, repaired, joined on STRAP, and checked with automated QA/QC before they land in PostGIS.

## What it does

- **Profiles** the Duval parcel shapefile and the Property Appraiser pipe-delimited tax roll (`inspect_*.py`, `parse_*.py`): record counts, CRS, missing/duplicate STRAP and RE keys, invalid or empty geometry, and tax-roll record types.
- **Repairs and loads** parcels (geometry repaired with `make_valid`, counts of invalid/missing geometry printed before load; the source file is never modified), properties and addresses into PostGIS (`load_*.py`, schema in `sql/create_tables.sql`, EPSG:2236).
- **Joins** parcel polygons to assessor attributes on STRAP (`property_summary` view) and indexes parcel geometry with GiST so parcel/property lookups stay queryable.
- **QA/QC** before and after load: malformed tax-roll rows rejected, missing and duplicate STRAP counts printed, address loads cancelled if the table already has rows, and source vs. database counts compared after the address ETL.
- **Publishes** a static Leaflet explorer of Riverside parcels with address, market and assessed value (`docs/`). No owner names are included.

## Architecture

```mermaid
flowchart LR
  A[Duval parcels<br/>Parcels.shp] --> P[load_parcels.py<br/>make_valid · feature IDs · QA]
  B[DCPAO tax roll<br/>pipe-delimited .txt] --> Q[load_properties.py<br/>load_addresses.py · QA]
  P --> DB[(PostgreSQL + PostGIS<br/>parcels · properties · property_addresses)]
  Q --> DB
  DB --> J[property_summary<br/>parcel/property join on STRAP]
  DB --> G[docs/data/riverside_parcels.geojson]
  G --> W[docs/index.html<br/>Leaflet · GitHub Pages]
```

## Quickstart (Windows)

Prerequisites: PostgreSQL with PostGIS and a `jax_property` database. Clone to a local folder such as `C:\dev\jax-property-intelligence` (keep projects out of OneDrive). Put source files in `data\raw\` (gitignored).

```powershell
cd C:\dev
git clone https://github.com/knightchrism/jax-property-intelligence.git
cd jax-property-intelligence
python -m venv .venv; .venv\Scripts\activate
pip install -r requirements.txt
# one-time, as a superuser: schema, then least-privilege roles (jax_loader builds tables, jax_reader is SELECT-only)
psql -U postgres -d jax_property -f sql\create_tables.sql
psql -U postgres -d jax_property -v ON_ERROR_STOP=1 -v loader_password=<strong-pw-1> -v reader_password=<strong-pw-2> -f sql\roles.sql
copy .env.example .env               # DB_USER=jax_loader + its password (never the postgres superuser)
python test_db_connection.py
python inspect_parcels.py            # optional: geometry and key QA before load
python inspect_tax_roll.py           # optional: tax-roll record-type counts
python load_parcels.py               # PARCELS_PATH overrides .\data\raw\Parcels.shp
python load_properties.py
python load_addresses.py
cd docs; python -m http.server 8000  # map at http://localhost:8000/
```
Anything that only reads (notebooks, dashboards, map exports) should connect as `jax_reader`. Dependencies are pinned in `requirements.txt` (generated from `requirements.in`).

## QA/QC

Load scripts print checks instead of silently accepting bad source rows:

- Parcel geometry: invalid, missing, and empty geometries; `make_valid` repair; MultiPolygon output for PostGIS.
- Parcel and tax-roll keys: missing and duplicate STRAP / RE values.
- Tax-roll parsing: unexpected field counts skipped; address ETL reports malformed rows.
- Address load: refuses to append when `property_addresses` already has rows; compares source and database counts after insert.

## Tech stack

Python · GeoPandas · Shapely · SQLAlchemy + GeoAlchemy2 · psycopg 3 · PostgreSQL / PostGIS · Leaflet · OpenStreetMap · GitHub Pages

## Disclaimer

**Demo / testing only &mdash; not authoritative.** Values and parcel shapes are shown for demonstration. They are not a survey, title opinion, appraisal or legal determination, and may be out of date. Use the official Duval County Property Appraiser and City of Jacksonville records for any real decision. Not affiliated with either.

## Credits

- **Data:** Duval County Property Appraiser real estate tax roll (pipe-delimited, uncertified 09-01-2026) and City of Jacksonville / Duval County parcel GIS (public records). Basemap &copy; [OpenStreetMap](https://www.openstreetmap.org/copyright) contributors (ODbL).
- **Software:** GeoPandas, Shapely (BSD-3-Clause), SQLAlchemy (MIT), GeoAlchemy2 (MIT), psycopg (LGPL-3.0), python-dotenv (BSD-3-Clause), PostgreSQL (PostgreSQL License), PostGIS (GPL-2.0), [Leaflet](https://leafletjs.com) (BSD-2-Clause). Each keeps its own license.

## License

Copyright (c) 2026 GeoKnight GIS. All rights reserved. No copying or reuse without written permission; see [LICENSE](LICENSE). Third-party libraries and data keep their own licenses and terms (listed in [LICENSE](LICENSE)).
