<p align="center">
  <img src="assets/banner-v7.svg" alt="Quasocky: analytics engineering and AI orchestration" width="100%">
</p>

I do **analytics engineering** and **AI orchestration**: semantic models that answer questions for themselves, and agent workflows that take over the repetitive parts of data work. I like checking my own work, so most of what I build ships with its own tests and receipts.

## What I do

| Focus | What that looks like |
|---|---|
| **Analytics engineering** | Semantic models built for natural-language Q&A from day one: business-friendly names, explicit measures, proper date tables, shared dimensions. Bronze, silver and gold pipelines in Fabric, an ontology on top, and checks that the numbers agree. |
| **AI orchestration and workflows** | A chief of staff agent coordinating specialist and repo agents, with a reviewer, a QA agent and an eval harness. Agent teams in Copilot Studio, agentic pipelines that translate and document legacy code, and headless automation with Power Automate and Office Scripts. |
| **Power BI as code** | A generator that turns YAML into PBIR reports, TMDL models and paginated RDL, validated against Microsoft's schemas and against what Desktop actually draws. |
| **Geospatial modelling** | Drive-time reach over real road networks with DuckDB, OSMnx and NetworkX, rendered in WebGL and QGIS. |

## Projects

| Project | What it is | Built with |
|---|---|---|
| **pbi-builder** | A report platform: YAML in, validated Power BI project out. Tested up to a 100-million-row model. Growing toward shared shells, lineage and drift checks across a whole estate of reports. | Python, PBIR, TMDL, RDL |
| **Agent lab** | A multi-agent team with a conductor, specialists for files, mail, calendar and data, a reviewer, a QA tester, and read-only evals. Backed by a Fabric medallion pipeline, a generated semantic model and a Fabric IQ ontology. | Copilot Studio, Fabric, Power Automate |
| **sas2snow** | An agentic harness that parses SAS programs, maps their dependencies, converts them to validated Snowflake SQL, and distils the codebase into a searchable knowledge base. | Python, sqlglot, Claude |
| **reach2h** | A 120-minute drive-time reach that travels from Houston to Denver over real OpenStreetMap roads, with a 3D surface where height is the time you have left. Also ported to Power BI with animated isochrones. | JavaScript, WebGL2, Vega |
| **Waymo Safety Explorer** | An interactive look at 170.7 million rider-only miles, built from Waymo's published data joined to NHTSA incident reports. Every number is computed from the raw data. | Python, MapLibre, DuckDB |

<sub>Most of this lives in private repositories for now. I'll publish what's ready as I clean it up.</sub>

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
  <img alt="Copilot Studio" src="https://img.shields.io/badge/Copilot%20Studio-742774?style=flat-square">
  <img alt="Power Automate" src="https://img.shields.io/badge/Power%20Automate-0066FF?style=flat-square&logo=powerautomate&logoColor=white">
  <img alt="Claude" src="https://img.shields.io/badge/Claude-D97757?style=flat-square&logo=anthropic&logoColor=white">
  <img alt="JavaScript" src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black">
  <img alt="MapLibre" src="https://img.shields.io/badge/MapLibre-396CB2?style=flat-square&logo=maplibre&logoColor=white">
  <img alt="QGIS" src="https://img.shields.io/badge/QGIS-589632?style=flat-square&logo=qgis&logoColor=white">
</p>

## How I like to work

- **Show the receipts.** Validation reports, source lineage and a "what wasn't checked" note ship with the output.
- **Verify before asserting.** I read the free-text columns before I trust them, and I label what is sourced, what is measured and what is a guess.
- **Build it, then pitch it.** Proof beats persuasion: time saved, numbers that agree, jobs retired.
- **Let agents do the repetitive part,** and keep a human on the judgement calls.
