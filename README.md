# Quasocky

I build tools that generate reports, models and maps, and I like checking my own work. Lately that means Power BI, geospatial modelling and AI agents that do the repetitive parts.

## Things I've made

- **reach2h**: a 120-minute drive-time reach that travels from Houston to Denver over real OpenStreetMap roads, in WebGL2. A straight-line circle sits underneath as the naive baseline, and tilting the view turns the reach into a surface where height is the time you have left. Also ported to Power BI with animated isochrones in Deneb.
- **pbi-builder**: a CLI that turns a YAML spec into a Power BI project (PBIR report, TMDL semantic model, paginated RDL). Every file is validated against Microsoft's schemas, and a screenshot pass checks what Desktop actually draws. Tested up to a 100-million-row model.
- **Waymo Safety Explorer**: an interactive look at 170.7 million rider-only miles, built from Waymo's published safety data joined to NHTSA incident reports. Every number is computed from the raw data, and incidents replay as street-snapped crash reconstructions.
- **Beyond the Radius**: a drive-time model from population-weighted ZIP points to minutes over the road network, using DuckDB, OSMnx and NetworkX, with QGIS renders.
- **sas2snow**: an agentic harness that reads SAS programs, maps their dependencies and converts them to validated Snowflake SQL.

<sub>Most of this is in private repositories for now. I'll publish what's ready as I clean it up.</sub>

## Lately

- A shared shell, lineage and consistency checks across a whole set of Power BI reports
- Semantic models built so natural-language Q&A can answer questions on its own
- A multi-agent setup in Copilot Studio and Fabric, with a QA agent and an eval harness

## Stack

Python, SQL, DuckDB, Snowflake, Power BI and Fabric (DAX, TMDL), JavaScript, MapLibre, QGIS
