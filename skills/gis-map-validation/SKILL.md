# Validate a GIS map before delivery

## Check every layer is present

- Count features in each source layer before you build the map and record the count.

- Count features again in the built map or exported file and compare each count with the source count.

- Treat a layer that renders with zero features as a failure and stop until you find why it dropped.

- Re-open the file after any filter or subset change to prove every layer still loads.

- Prefer a data-defined Show expression over a subset string that can silently break later opens of the same file, and set an explicit EPSG:4326 fallback when a layer needs one.

- Check rivers, arrows, stations and other small layers by name, because a large layer can hide a missing small layer.

## Check labels and legibility

- Render the map at the zoom the user actually uses and check every label reads in full.

- Check graticule longitude and latitude labels at the frame edges, because edge labels clip first.

- Check for label collisions on the main map and on index pages, and move or shorten labels that collide.

- Keep text and symbols vector in the PDF so labels stay sharp at high zoom, and verify the text is extractable.

## Check every map element carries its unit

- Inspect the rendered map itself, element by element, before delivery. Presence of a scale bar, legend and north arrow proves presence only and leaves units, ranges and credits unproven.

- Put a unit on the scale bar and on every legend title or class label that carries a quantity, with the time period and denominator where the quantity needs them. Check axis, graticule and inset labels the same way, because a quantity without its unit cannot be read.

- Audit every map in a batch the same way, not only the map shown first. A shared style or template repeats one missing unit across the whole set, so one caught map means the rest need checking before any redeploy.

- Follow the cartography guide the user names for the work, and switch guides when the user replaces one. State data credits and any dataset substitution in a concise caption on the map, so a substitute dataset never reads as the requested one.

## Check numbers and sources

- Reconcile every count and area in the map against its source, and report the source for each number.

- Show uncertainty where a surface is modelled, and state the validation score and the station count.

- Plot only public locations for restricted sites, and aggregate or buffer the rest.

- Keep modelled surfaces and point-only results separate, and say plainly when a model was tested and rejected.

## Verify the file you share

- Rebuild the file after any fix and confirm the rebuilt file is the file you share.

- Open the shared link or preview yourself and confirm it shows the rebuilt file, not an older version.

- Check the link renders on a phone-sized view when the user will open it on a phone.

- Keep a backup of the older version before you replace a live file.

## Available connectors

- [File Hosting](/opt/muse/skills/file-hosting/SKILL.md) for putting a finished map where the right people can open it and returning a safe link.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Fetch a source file through the browser when that source blocks direct download, instead of skipping the layer.

- Show a station gap and its uncertainty when a region has no data, instead of filling the gap by guesswork.

- Reinstall QGIS from the cached packages and record the version when it is missing after a VM rebuild, before you start building.

- Ask the user for names or coordinates you do not have, instead of guessing a site location.
