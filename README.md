# QGIS Agent Skill

**Live site:** https://neilbeckwith.github.io/qgis-agent-skill/

**Watershed field:** https://neilbeckwith.github.io/qgis-agent-skill/field.html

Agent skills for planning, building, validating and publishing QGIS work:
PyQGIS scripting, projections, symbology, publication layouts, legends
with ranges and units, and pre-delivery map validation.

General coding agents miss GIS details: coordinate systems, geometry
validity, units, legend ranges, scale bar units, and the difference
between display imagery and analysis-ready data. These skills state the
checks before code runs and validate the map before delivery.

## Result

The standards in these skills produced a 50-map GIS portfolio:
[neilbeckwith.net/GIS](https://neilbeckwith.net/GIS). Every map carries
a north arrow, a km scale bar, legend colours labelled with number or
range and unit, and a credited caption. Canada-wide maps display in
EPSG:3347 (Statistics Canada Lambert) and clip to the Canada boundary.

## Skills

- `skills/qgis-gis-agent/`: plan before code, PyQGIS scripting,
  analysis readiness, post-run validation, open-data discovery
  (Natural Earth, Statistics Canada, Ontario LIO, ECCC GeoMet,
  NASA GIBS display imagery versus Earthdata granules for analysis),
  storage and spatial indexing, project audit.
- `skills/qgis-map-formatting/`: publication map layout standards and
  checklist, with the QGIS map formatting layout guide PDF.
- `skills/gis-map-validation/`: pre-delivery checks: legend ranges and
  units per colour, scale bar units, north arrow, credits, captions.

## Quick start

```bash
git clone https://github.com/neilbeckwith/qgis-agent-skill.git
cp -r qgis-agent-skill/skills/* <your-agent-skills-directory>/
```

Then ask the agent for a map, for example: "Build a Canada-wide soil
moisture map in QGIS from NASA SMAP, EPSG:3347, legend ranges with
units, and validate it before delivery." The agent reads the skills,
states inputs, coordinate system, units and validation checks, then
writes PyQGIS.

Headless QGIS runs use `xvfb-run -a qgis --nologo --code <script>`.

## Attribution

Structure and topic coverage follow
[danmaps/gis-agent-skills](https://github.com/danmaps/gis-agent-skills)
by Danny McVey (danmaps), MIT licensed per that repository's README.
All text here is written fresh for QGIS, PyQGIS and open data; no source
text was copied. See `skills/qgis-gis-agent/references/ATTRIBUTION.md`.

## Rights

See NOTICE.md. AI training and text and data mining require prior
written permission from Neil Beckwith.
