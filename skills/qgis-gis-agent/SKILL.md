# Plan, build and validate QGIS work as an agent

QGIS equivalent of the GIS agent skills library at
https://github.com/danmaps/gis-agent-skills by Danny McVey (danmaps),
MIT licensed per the repository README. Structure and topic coverage follow
that library; all text here is written fresh for QGIS, PyQGIS and open data.
Companion skills: `qgis_map_formatting` for publication layout and the PDF
checklist, `gis_map_validation` for pre-delivery map checks. Read those
before building or delivering maps.

## Think spatially first

GIS work fails on details a general coding agent misses: coordinate systems,
geometry validity, spatial relationships, field schemas, units, and
publishing constraints. For every task, state inputs, coordinate system,
units, expected output, and validation checks before writing code. Surface
unknowns about data, schemas, permissions and environment before relying on
an output. A generated script or completed checklist still needs review
against the actual data and intended use.

## Map the task to a workflow

| Task | Workflow section |
|---|---|
| Plan GIS automation | Plan before code |
| Write repeatable scripts | PyQGIS scripting and scaffold |
| Decide whether data fit an analysis | Analysis readiness and schema smells |
| Check a result before handoff | Post-run validation and risk summary |
| Find open data | Content discovery |
| Publish or deliver a map | Map delivery |
| Store and query efficiently | Storage and spatial index |
| Audit an existing project | Project audit |

## Plan before code (arcpy-plan equivalent)

1. Restate the spatial question in one sentence, with the decision the
   result informs.
2. List inputs: layer, source, format, CRS, geometry type, key fields,
   date range, licence and attribution.
3. State the analysis CRS and why. Storage EPSG:4326 or NAD83(CSRS);
   Canada-wide display and measurement EPSG:3347 (Statistics Canada
   Lambert); local measurement in the appropriate UTM or provincial grid;
   global display Robinson or equal-area. Never buffer, measure area, or
   compute distance in degrees.
4. Sequence operations: clean, project, select, overlay or raster algebra,
   summarise, style, export. Name the QGIS Processing algorithm or PyQGIS
   class for each step.
5. Define validation: expected feature counts, extent, null behaviour,
   geometry validity, spot-check locations.
6. Keep planning read-only. Writes start after the plan is reviewed.

## PyQGIS scripting (arcpy-script equivalent)

- Ground code in real context: inspect the project first
  (`QgsProject.instance().mapLayers()`), sample fields and feature counts,
  never guess layer names or schemas.
- Prefer QGIS Processing algorithms (`processing.run`) with explicit
  parameters over hand-rolled geometry loops; record algorithm ids and
  parameter values in the script header.
- Headless runs: `xvfb-run -a qgis --nologo --code <script>`, or standalone
  Python with offscreen Qt and the QGIS Python path. Plain `qgis --code`
  fails headless. Verify `qgis` is on PATH before a batch run; reinstall
  through the operating system package manager where it is missing.
- Vector processing: buffer, clip, intersection, union, dissolve, spatial
  join, nearest neighbour, field calculator expressions with named fields.
  Check geometry validity (`QgsGeometry.isGeosValid`) before overlay;
  repair with fix-geometries and report repaired counts.
- Raster processing: clip, warp with stated resampling, raster calculator
  with explicit band math and nodata handling, zonal statistics, contour,
  hillshade. State cell size, snap grid, and nodata value in the script.
- Projections: assign CRS only when metadata prove it; transform with
  `QgsCoordinateTransform` and the correct datum operation. A layer with
  unknown CRS is a blocker, never a guess.
- Print a run receipt: inputs with counts, parameters, outputs with counts
  and extents, warnings, elapsed time.

## Scaffold and safety (scaffold, safety equivalents)

- One script for one job; a small project folder when logic repeats:
  `scripts/`, `data/` (raw read-only, processed separate), `outputs/`,
  `README.md` with data sources and run order.
- Dry-run default for any write: report what would change, require an
  explicit flag or approval to write. Never overwrite source data; write
  new files with dated names.
- Preflight checks: inputs exist, CRS known, fields present, output path
  writable, free disk for rasters. Fail early with a named blocker.
- Credentials stay in secure storage or environment variables, never in
  script text, project files, or published copies. Scan scripts for keys
  before publishing; API clients read keys from secure storage.
- Publishing and shared-data writes need explicit approval of the specific
  target and change.

## Analysis readiness and schema smells

Assess fitness for the specific analysis, not data quality in the abstract:

- CRS present and appropriate; geometry type matches the question;
  coverage covers the study area and period.
- Geometry validity, duplicates, slivers, multipart surprises, Z/M values
  where unexpected.
- Schema smells: mixed types in one field, dates stored as text, codes
  without a lookup, nulls coded as 0 or -9999 without documentation,
  units absent from field names or metadata, free-text categories with
  spelling variants.
- Temporal fit: observation date versus publication date, time zone,
  aggregation period stated.
- Separate blockers (must fix) from improvements (worth fixing), each tied
  to the intended analysis.

## Post-run validation and risk summary

- Compare output feature counts, extents, null counts, and value ranges
  against expectations set in the plan; investigate spikes and zeros.
- Reconcile totals against source numbers; report the source for each
  number. Counts before and after build, small layers checked by name.
- Geometry: validity, empty geometries, area and length sanity in the
  analysis CRS with units.
- Plain-language risk summary: ranked remaining risks, what each could
  change, remediation order. State substitutions plainly; a substitute
  dataset never reads as the requested one.

## Project audit (project-audit equivalent)

- Open the `.qgz`/`.qgs` project and list layers: source path, provider,
  CRS, feature count, broken or missing sources, relative versus absolute
  paths.
- Check project CRS, units, on-the-fly reprojection, layer order,
  symbology references, label settings, layout items, and metadata.
- Flag layers in mixed CRS without transformation, shapefiles where
  GeoPackage fits, and embedded credentials in connection strings.

## Content discovery (agol-search, living-atlas equivalents)

Open-data equivalents of ArcGIS Online and Living Atlas vetting:

- Natural Earth for ocean, land, lakes, rivers basemaps; Statistics
  Canada and provincial open data (Ontario LIO REST) for Canadian
  boundaries; ECCC MSC GeoMet for weather and hydrology.
- NASA GIBS serves pre-rendered imagery layers through WMS, public, no
  key: display maps with provider colour ramps. NASA Earthdata serves the
  numeric granules through the CMR API with a token in secure storage:
  statistics, time series, custom classification, model inputs. Choose
  GIBS for display, Earthdata for analysis, and say which was used.
- Global Fishing Watch and Sea Around Us through their APIs, with keys
  in secure storage.
- Vet every candidate: licence and attribution, update cadence, spatial
  and temporal resolution, CRS, known limitations, fitness for the stated
  analysis. Record dataset citation and DOI where one exists.

## Map delivery (static-map, symbology-compat, kml-author equivalents)

- Static publication map: follow `qgis_map_formatting`. Legend every colour
  labelled with number or range and unit; scale bar with km unit; simple
  north arrow; no edge lat/long graticule labels on publication maps;
  concise credited caption; ocean, land and
  hydrological basemap layers; display projection stated.
- Symbology: categorized, graduated, or rule-based; colour-blind safe
  palettes; legend colours sampled from the provider colormap when data
  arrive pre-rendered. Check symbology survival across export formats
  (GeoPackage style, QML, SLD, KML) before promising fidelity.
- KML/KMZ: shared styles, stated altitude mode, region/LOD for large
  sets, package referenced images, validate by reopening.
- Web delivery: GeoJSON for small vector sets, vector tiles for large
  read-only sets, single-file HTML viewers for sandboxes. State interaction
  needs, attribute access, and update cadence before choosing.
- Pre-publish checklist: licence and attribution on the map, metadata
  complete, file sizes reasonable, phone-width legibility checked,
  live copy verified after deploy.

## Storage and spatial index (geoparquet-pack, spatial-index equivalents)

- GeoPackage is the default vector store: one file, spatial index built
  in, styles and metadata travel with data. Shapefile only for interchange
  where a recipient requires it; mind field-name truncation and encoding.
- GeoParquet for large analytical extracts: partition by region or time,
  keep CRS and bbox metadata, validate row counts after packing.
- Spatial index: GeoPackage RTree, PostGIS GiST, or QGIS layer spatial
  index before repeated spatial joins; measure query time before and
  after. Raster overviews and tiling (COG) for large imagery.
- Metadata every layer: title, abstract, source, date, CRS, units,
  licence, contact, lineage of processing steps.

## Limits

- Guidance needs context; skills cannot establish facts about data they
  cannot inspect.
- Execution needs the right environment; installing skill files installs
  no GIS software and grants no data access.
- Safety behaviour depends on the agent implementing dry runs and
  confirmations; Markdown alone enforces nothing.
