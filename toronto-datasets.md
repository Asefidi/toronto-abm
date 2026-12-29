# Toronto agent-based city model: dataset inventory

Sources and local files found on December 29, 2026. Source links point to publisher pages; downloaded files are included in this repository. Local paths below refer to the original files in `~/Downloads`.

## Mobility and travel

### Traffic volumes at intersections (turning movement counts)
Source: <https://open.toronto.ca/dataset/traffic-volumes-at-intersections-for-all-modes/>
Local: `~/Downloads/tmc_summary_data.csv`; `~/Downloads/tmc_raw_data_2020_2029.csv`
Use: calibrate or validate intersection flows, including turning movements and counts by mode. Raw counts are in 15-minute intervals.
Limits: counts are ad hoc and do not provide uniform geographic or temporal coverage.

### Midblock speed, volume and classification counts
Source: <https://open.toronto.ca/dataset/traffic-volumes-midblock-vehicle-speed-volume-and-classification-counts/>
Local: `~/Downloads/svc_summary_data.csv`
Use: calibrate link-level volumes, speeds and vehicle classes. Counts are short-term and ad hoc, so coverage is incomplete.

### 2022 Transportation Tomorrow Survey (TTS), Toronto wards
Source: <https://dmg.utoronto.ca/download-tts-data/>
Local: `~/Downloads/tts2022_ward_Toronto.csv`
Use: ward-level household characteristics, commute days, work trips, travel modes and peak-period totals.
Limits: aggregate survey summaries, not individual trajectories; categories with fewer than four observations are suppressed.

### TTC Merged GTFS - Routes and Schedules
Source: <https://open.toronto.ca/dataset/merged-gtfs-ttc-routes-and-schedules/>
Status: identified, not downloaded. Use: transit stops, routes and schedules for subway, streetcar and bus agents. GTFS represents scheduled service, not observed trips.

## Network and land use

### Toronto Centreline (TCL)
Source: <https://open.toronto.ca/dataset/toronto-centreline-tcl/>
Status: identified, not downloaded. Use: the road and walkway network for routing. The dataset also contains other linear features; filter by feature type and check topology.

### Zoning By-law - Zoning Area
Source: <https://open.toronto.ca/dataset/zoning-by-law/>
Local: `~/Downloads/Zoning Area - 4326.csv` and `~/Downloads/Zoning Area - 4326.geojson` (a duplicate CSV was also downloaded).
Use: spatial zoning context. Read the spatial layer with the by-law text. This is not a historical industrial-zoning time series; no verified historical series was found.

## Population and employment

### 2021 Census Profile and dissemination-area boundaries
Source: <https://www12.statcan.gc.ca/census-recensement/2021/dp-pd/prof/index.cfm?Lang=E>
Boundaries: <https://www12.statcan.gc.ca/census-recensement/2021/geo/sip-pis/boundary-limites/index2021-eng.cfm?year=21>
Status: identified, not downloaded. Use: small-area demographic and household distributions to synthesize or calibrate agents; pair profile tables with matching 2021 dissemination-area boundaries. Tables are aggregate, not household microdata.

### Toronto Employment Survey Summary Tables
Source: <https://open.toronto.ca/dataset/toronto-employment-survey-summary-tables/>
Status: identified, not downloaded. Use: calibrate employment totals and types from the City's survey. These are summary tables, not establishment-level records.

## Utilities

### Sewer Gravity Mains and Trunk Sewer
Source: <https://open.toronto.ca/dataset/sewer-gravity-mains/>
Local: `~/Downloads/Sewer Gravity Main - 4326.gpkg`; `~/Downloads/Trunk Sewer - 4326.gpkg`
Use: sewer network context. These are current spatial layers, not verified historical time series.

### Ontario Utility Line
Source: <https://geohub.lio.gov.on.ca/datasets/utility-line/explore>
Local: `~/Downloads/Utility_Line.zip`
Use: utility-line context, including hydro, water, communications and gas. The catalogue date range is 1977-2008; verify coverage and currency before modelling Toronto.
