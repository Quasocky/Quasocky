<p align="center">
  <img src="assets/banner.svg" alt="Quasocky: data analysis, BI tooling and geospatial models" width="100%">
</p>

I'm a data analyst who likes turning slow, manual reporting into tooling that builds itself, and turning messy geography into something you can see. I'm moving toward **analytics engineering**: semantic models, lineage and checks that make the numbers trustworthy, so the next question is a query and not a new project.

<p align="center">
  <img src="assets/stats.svg" alt="100M rows in the largest Power BI model tested, 200+ automated tests, 170.7M rider-only miles analysed, 120 minute drive-time reach" width="100%">
</p>

## What I'm building

**A Power BI report platform, generated from YAML.** A CLI takes a YAML spec and writes a Power BI project (PBIR report, TMDL semantic model, and paginated RDL) that Desktop opens without hand-editing. Every file is checked against Microsoft's schemas, and a screenshot pass confirms what Desktop actually draws, because schema validation alone missed visuals sitting off the canvas. It has been scaled from a toy model to a 100-million-row Import model, and the direction now is consistency across a whole estate of reports: shared shells, lineage, drift detection and checks that numbers agree between reports.

**Semantic models that answer questions for themselves.** I design models with natural-language Q&A in mind from day one: business-friendly names and descriptions, explicit measures, a proper date table, and hidden scaffolding. The aim is to cut ad-hoc requests by making the model good enough that people can ask it directly.

**An agent sandbox in Copilot Studio and Fabric.** A conductor agent plus specialists for files, mail, calendar, data and review, with a QA tester agent and an evaluation harness that run read-only checks against them. Behind it sits a tested bronze, silver and gold pipeline, a generated semantic model and a Fabric IQ ontology, all documented as a playbook so I can replicate it.

## Projects

| Project | What it is | Built with |
|---|---|---|
| **reach2h** | A rolling 120-minute drive-time reach that travels from Houston to Denver over real OpenStreetMap roads, with a straight-line circle as the naive baseline and a 3D surface where height is the time you have left. Ported to Power BI with animated isochrones in Deneb. | JavaScript, WebGL2, Python, Vega |
| **Beyond the Radius** | A drive-time model from population-weighted ZIP points to minutes over the road network, with QGIS map renders and a filterable workbook. | DuckDB, OSMnx, NetworkX, QGIS |
| **Waymo Safety Explorer** | Six-view interactive app built from Waymo's published safety data joined to NHTSA incident reports: map, verdict against the human benchmark, crash patterns, and street-snapped crash reconstructions. Every number is computed from the raw data. | Python, MapLibre, DuckDB |
| **SAS to Snowflake harness** | An agentic pipeline that parses SAS programs, resolves libraries, indexes the dataset dependency graph and converts each program to validated Snowflake SQL, then distils the codebase into a searchable knowledge base. | Python, sqlglot, Claude |

<sub>These live in private repositories for now. I'll publish the ones that are ready as I clean them up.</sub>

## Toolbox

<p>
  <img alt="Python" src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white">
  <img alt="SQL" src="https://img.shields.io/badge/SQL-336791?style=flat-square&logo=postgresql&logoColor=white">
  <img alt="DuckDB" src="https://img.shields.io/badge/DuckDB-FFF000?style=flat-square&logo=duckdb&logoColor=black">
  <img alt="Snowflake" src="https://img.shields.io/badge/Snowflake-29B5E8?style=flat-square&logo=snowflake&logoColor=white">
  <img alt="dbt" src="https://img.shields.io/badge/dbt-FF694B?style=flat-square&logo=dbt&logoColor=white">
  <img alt="Power BI" src="https://img.shields.io/badge/Power%20BI-F2C811?style=flat-square&logoColor=black">
  <img alt="DAX and TMDL" src="https://img.shields.io/badge/DAX%20%2B%20TMDL-117865?style=flat-square">
  <img alt="Microsoft Fabric" src="https://img.shields.io/badge/Fabric-117865?style=flat-square">
  <img alt="Power Automate" src="https://img.shields.io/badge/Power%20Automate-0066FF?style=flat-square&logo=powerautomate&logoColor=white">
  <img alt="JavaScript" src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black">
  <img alt="MapLibre" src="https://img.shields.io/badge/MapLibre-396CB2?style=flat-square&logo=maplibre&logoColor=white">
  <img alt="QGIS" src="https://img.shields.io/badge/QGIS-589632?style=flat-square&logo=qgis&logoColor=white">
  <img alt="Claude" src="https://img.shields.io/badge/Claude-D97757?style=flat-square&logo=anthropic&logoColor=white">
</p>

## How I like to work

- **Show the receipts.** Validation reports, source lineage and a "what wasn't checked" note ship with the output.
- **Verify before asserting.** I read the free-text columns before I trust them, and I label what is sourced, what is measured and what is a guess.
- **Build it, then pitch it.** Proof beats persuasion: time saved, numbers that agree, jobs retired.
- **Let agents do the repetitive part,** and keep a human on the judgement calls.

<sub>Interested in where analyst work goes as agents take over the repetition, and in building the parts that stay valuable.</sub>
