# Format QGIS maps for publishing

Source guide: `references/QGIS_Map_Formatting_Layout_Guide.pdf` (QGIS Map Formatting & Layout Guide for Publishing Maps, included in `references/`). Read it before building or fixing a batch of maps, and run the full checklist in section 10 plus the legend-unit rules below on every map, not only the first shown.

## Set up the project

- Target journal/print or high-resolution digital output at 300 to 600 dpi; web maps at 150 to 200 dpi.
- Set project CRS to the intended output CRS: EPSG:4326 storage, EPSG:3347 (Statistics Canada Lambert) display for Canada-wide maps, an equal-area or Robinson projection for global maps. State the display projection on the map.
- Turn on-the-fly reprojection on; never leave layers in mixed CRS. Set project units consistently (metres or degrees).
- Use QGIS 3.28 or newer Layout Manager; vector-first, raster only where the data require it.
- Count features in each source layer before building and again in the built map; a layer rendering with zero features is a failure. Check small layers (rivers, stations, arrows) by name.

## Style layers before layout

- Use categorized, graduated, or rule-based symbology only.
- Continuous rasters: singleband pseudocolor with exact classification; avoid equal interval unless justified in the caption.
- Overlay transparency 0 to 30% maximum. Outline width 0.1 to 0.3 mm for print.
- Labels: buffer or mask, 6 to 9 pt, sans-serif (Arial, Helvetica, or DejaVu Sans), one family throughout.
- Avoid pure black fills; use 90 to 95% black for print.
- Colour-blind safe palettes (ColorBrewer or QGIS built-in). Never rely on colour alone; add labels, ranges, or patterns.
- When the data arrive as a pre-rendered image (for example NASA GIBS), take legend colours and value breaks from the provider colormap for that exact layer. Invented legend colours that differ from the rendered ramp fail validation.

## Legend rules

- Every colour in the legend carries its number or range and its unit, clear at phone width: each swatch labelled, for example "10 to 20 °C", "0.4 to 0.6 NDVI (unitless)", "50,000 to 200,000 hours".
- Continuous ramps: tick values with unit at each labelled break, class breaks explicit, open ends marked with < or >.
- Legend title states quantity, unit, and time period or denominator where the quantity needs them.
- Legend contains only visible, relevant classes, grouped cleanly. No generic "Legend" heading, no word-only endpoints such as Cold/Hot, Low/High, Few/Many standing in for numbers.
- Categorical symbols (fire detections, stations) state what one symbol means, including pixel size or count basis.
- Scale bar carries its unit (km) and matches map units; numeric plus graphical where space allows.
- No edge lat/long graticule labels on publication maps: they overlap the legend and each other at corners. Faint graticule lines inside the frame may stay; axis and inset labels carry units the same way.

## Build the layout

1. Project, New Print Layout. Page size A4, Letter, or journal-specific; orientation matches figure needs.
2. Add the map item and set scale numerically; never freehand zoom.
3. Lock layers and styles once final.
4. Add essential elements in order: map frame; scale bar with units; simple north arrow top-right or top-left, never ornate; legend with per-colour ranges and units; graticule or grid lines in light grey 0.1 to 0.2 mm inside the frame, no edge lat/long labels on publication maps; title where the venue uses one; source, credit, and CRS note at the bottom in 6 to 7 pt; inset maps in the same style where needed.
5. Typography hierarchy: title 10 to 12 pt, legend header 8 to 9 pt, labels 6 to 8 pt, consistent family.
6. Minimum 3 to 5 mm white space between elements; align items to common margins with guides or snap.
7. Caption concise and clear: what the map shows, data credits with dataset and provider, any dataset substitution stated plainly, cartographer credit.

## Export

- Export as image, PDF, or SVG from the composition. Resolution 300 dpi print, 150 to 200 dpi web.
- PDF: geospatial PDF off for pure figures; keep vectors and extractable text.
- Crop to content or exact page size. Simplify geometries only where file size is extreme.
- Multi-panel figures: one layout per figure or Atlas; shared legend where possible; consistent scale bars and north arrows; panels labelled A, B, C outside frames.
- Print colour: convert to CMYK where the journal requires it.

## Final checklist, run on every map

From the guide, section 10, plus the legend-unit rules above. Record pass or fix per map in a batch audit table.

- [ ] Scale bar present, correct, and unit labelled
- [ ] North arrow present, simple
- [ ] Legend only contains used classes
- [ ] Every legend colour labelled with number or range and unit
- [ ] Legend title states quantity, unit, period or denominator
- [ ] Legend colours match the rendered data ramp (provider colormap checked)
- [ ] No overlapping labels; no edge lat/long graticule labels on publication maps
- [ ] White space balanced; elements aligned to common margins
- [ ] Title, caption, credits, CRS or projection note present
- [ ] Typography hierarchy and one sans-serif family
- [ ] Colour-blind safe palette; meaning never carried by colour alone
- [ ] File size reasonable (under 10 to 15 MB typical)
- [ ] Matches venue guidelines (width, font, dpi)
- [ ] Layer feature counts reconciled source versus built map
- [ ] Rebuilt file is the file shared; live link opened and checked, phone width included

## Reasoning from the guide

Clean, reproducible, journal-ready maps reduce revision cycles. Vector export, locked styles, and fixed scales are the highest-leverage habits. Colour and typography decisions are secondary to spatial accuracy and readability at print size.
