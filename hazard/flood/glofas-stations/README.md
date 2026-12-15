# GloFAS Station Thresholds

The `*_station_thresholds.json` files contain one record per GloFAS station. The `pcodes` field contains the admin-area place codes used for that country's flood alert configuration and runtime exposure calculation.

## Station Spatial Extents

The `*_station_spatial_extents.geojson` files contain one area per GloFAS station, derived from river basins: the HydroBASINS level-7 polygon the station lies in plus the polygons up to 200 km downstream, clipped to the country. Each file is a GeoJSON FeatureCollection in EPSG:4326 with one feature per line; `station_code` links a feature to its record in the thresholds file, and `hydrobasins_ids` lists the polygons it is made of.

The areas come next to the `pcodes`; nothing reads them yet. The level and the distance are a candidate, not a decision. A station whose area lies entirely outside its country has no feature (ETH G5173).

They are built by the `build_station_spatial_extents` script in the NRW repository. Rerun it when station locations change:

```bash
cd /path/to/NRW/data
uv run python -m data_management.seed_data_management.flood.build_station_spatial_extents
```

## Migrating Station Mappings

Mappings are migrated by the flood-specific
`migrate_glofas_station_area_mapping` script in the NRW repository. The script
transfers the existing station footprints from the old admin-area dataset to
the new admin-area dataset using spatial overlap:

```bash
cd /path/to/NRW/data
uv run python -m data_management.seed_data_management.flood.migrate_glofas_station_area_mapping \
	--old-seed-repo /path/to/old-NRW-seed-data \
	--new-seed-repo /path/to/NRW-seed-data \
	--old-seed-revision <old-seed-revision> \
	--new-seed-revision <new-seed-revision> \
	--output-directory /tmp/nrw-glofas-migration
```

The default per-area threshold is 25%: a new area must have at least 25% of its
area covered by the old station footprint. A migration is flagged for review
when the accepted new areas cover less than 90% of the old footprint. These
thresholds are recorded in each `{country}_migration_manifest.json` file.

The migration processes ETH, KEN, MWI, PHL, SSD, UGA, and ZMB. ZMB migrates
old adm3 station mappings to new adm4 areas; the other countries retain their
existing deepest admin level. Review the generated reports before copying the
threshold files into this directory.

```bash
cp /tmp/nrw-glofas-migration/*_station_thresholds.json /path/to/NRW-seed-data/hazard/flood/glofas-stations/
cp /tmp/nrw-glofas-migration/*_migration_manifest.json /path/to/NRW-seed-data/hazard/flood/glofas-stations/
```

The migration manifests preserve the old and new seed revisions, source paths,
thresholds, and output paths. Commit each manifest with its corresponding
threshold file so the one-time mapping decision remains reproducible. The
spatial migration is not a recurring forecast update; rerun it only when the
admin-area dataset or the station mappings are intentionally migrated again.
The consolidated station and country summary is available in
[`station-area-migration-report.md`](station-area-migration-report.md).

## Station Location Fixes

The pipeline reads each station's forecast in the GloFAS cell of its coordinates. In November 2026 (AB#45972), 17 stations were moved to the centre of their river cell:

- 13 stations lay on a cell boundary next to a much smaller stream, so the forecast could come from the wrong cell. Their thresholds already belonged to the river cell and are unchanged.
- 4 stations (G5142, G1966, G1967, G5368) lay in a small cell next to the river. They moved to GloFAS's own river cell (LISFLOOD X/Y in the GloFAS viewer), with the v4 thresholds of that cell.

The method and the proposal are in `data/analysis/glofas_v5_thresholds/` in the NRW repository (`results/station_location_proposal.csv`); production is updated by a Prisma data migration in the NRW repository. The mock forecasts for ETH, KEN and PHL were regenerated for the new locations.

## GloFAS v5 Thresholds

From the GloFAS v5 release (December 2026, AB#45891), the thresholds are those of GloFAS v5. They are written by `update_glofas_station_thresholds.py` in the NRW repository (`data/data_management/seed_data_management/flood/`), which also writes the production data migration; the mock forecasts are regenerated with them.

Until ECMWF published its v5 threshold maps (11 December 2026), the thresholds were computed by NRW from the v5 reanalysis with ECMWF's method. Since then they are sampled from ECMWF's maps (`flood_threshold_glofas_v5_rl_*.nc`); the two differed by at most 9%, at stations with a strong trend. G6110 and G1344 lay on a cell boundary, where ECMWF's maps and the forecast gave different cells; they moved to the centre of the cell the forecast is read from.

## Weekly Average Discharge

Each station has a `weekly_average_discharge`: the mean daily discharge per ISO week (1 to 52; week 53 counts as week 52), in m³/s. NRW's river discharge chart shows it as a reference line (AVG), for the week of the chart's first day (AB#45959).

The averages are the mean of the GloFAS v5 reanalysis over 1996–2025 (the latest 30 full years), in the cell the station's forecast and thresholds are read from. They are computed in `data/analysis/average_discharge/` in the NRW-analysis repository (`check_weekly_average.py`), and written here by `update_glofas_station_weekly_average_discharge.py` in the NRW repository (`data/data_management/seed_data_management/flood/`), which also writes the production data migration.

An average of 0 is valid: some rivers run dry in the model in some weeks.
