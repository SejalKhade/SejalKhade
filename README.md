# Sejal Khade

**Data & analytics engineer.** I build tested pipelines, experiments and AI systems, and I show the numbers behind every claim.

M.S. Data Science, University of Texas at Arlington (May 2026) · Fremont, CA, open to relocate anywhere in the US

[Portfolio with live outputs](https://sejalkhade.github.io) · [LinkedIn](https://www.linkedin.com/in/sejallk/) · [All repositories](https://github.com/SejalKhade?tab=repositories)

**Looking for:** Data Engineer · Analytics Engineer · Data Analyst · Applied AI roles

---

## Featured projects

Each one has a README with the problem, the method, the result and how to run it. Data type is labeled so you know what is real and what is simulated.

| Project | What it does | Result | Data | Stack |
|---|---|---|---|---|
| [**Power Outage Risk Pipeline**](https://github.com/SejalKhade/Power-Outage-Risk-Pipeline) · [live demo](https://sejjjallll-power-outage-risk-dashboard.hf.space) | Predicts high-risk electric utilities in 50 states | 3.44M records, Bronze→Silver→Gold. Caught a data leak: ROC-AUC fell from 1.0 to about 0.67 once fixed, across 28 MLflow runs | Real (EIA-861, NOAA) | PySpark, dbt, Airflow, MLflow, SHAP, FastAPI, Docker, AWS/Azure |
| [**Email Campaign Incrementality**](https://github.com/SejalKhade/email-campaign-incrementality) | Measures what email campaigns caused vs a no-email holdout | +7.7 pt visit lift for the men's email and +4.5 for the women's (p < 0.001). A targeting rule cuts sends 45% and keeps 89% of the lift | Real (Hillstrom randomized test, 64K customers) | SQL, Python, R, DuckDB |
| [**Recon Sentry**](https://github.com/SejalKhade/recon-sentry) | Finds financial breaks between merchants, platform and servicers | 7 break types, 48 dbt tests, runs on DuckDB and Snowflake | Synthetic | dbt, Snowflake, Prefect, CI |
| [**DFW Rooftop Solar & Grid Readiness**](https://github.com/SejalKhade/DFW-Commercial-Rooftop-Solar-Energy-and-Grid-Readiness-Analysis-) | Ranks commercial buildings for solar investment | 8,612 buildings, 11 counties, 15.71M MWh/yr potential | Real (Census ACS5, NREL, OSM) | GeoPandas, Power BI, Folium |
| [**Shipment Agent Orchestrator**](https://github.com/SejalKhade/shipment-agent-orchestrator) | Keeps parallel AI agents reliable through failures and crashes | Shipments delivered 33% → 99% with retries; crash-safe state; human escalation | Simulated | asyncio, SQLite, pytest |
| [**AgentGuard**](https://github.com/SejalKhade/AgentGuard) | Scores AI agent tool calls before they run and gates risky ones behind human approval | 4 risk tiers, 72 tests at ~99% coverage | Simulated | FastAPI, Claude, Docker |

---

## More work, by area

**Analytics and experimentation**
[Delivery Insights](https://github.com/SejalKhade/Delivery-Insights-Identifying-Drivers-of-Delays) (197K DoorDash orders, Market 1 trails Market 5 by 5.7 pts, p < 0.001) · [Full-Population Control Testing](https://github.com/SejalKhade/Full-Population-Control-Testing-with-Measured-GenAI-Reliability) ([live](https://sejalkhade-full-population-control-testing--dashboardapp-f337di.streamlit.app/)) · [Spotify Vibe Shift A/B Test](https://github.com/SejalKhade/Spotify-Vibe-Shift-A-B-Test-Analysis) · [Publisher Revenue Intelligence](https://github.com/SejalKhade/publisher-revenue-intelligence) (BigQuery, dbt, Looker Studio)

**Data engineering**
[Retail BI: Snowflake + dbt](https://github.com/SejalKhade/retail-bi-snowflake-dbt) · [Construction Job Cost Pipeline](https://github.com/SejalKhade/construction-job-cost-pipeline) (PySpark, dbt, Dagster) · [Battery Cell QC Pipeline](https://github.com/SejalKhade/battery-cell-qc-pipeline) · [Moxie Field Ops Dashboard](https://github.com/SejalKhade/moxie-field-ops-dashboard) · [Texas HSR + Robotaxi Cost Analysis](https://github.com/SejalKhade/Texas-HSR-Robotaxi-Transportation-Supply-Cost-Analysis) ([live](https://texas-hsr-robotaxi-transportation-supply-cost-analysis-ybo8p2r.streamlit.app/))

**Applied AI**
[Supply Chain Control Tower](https://github.com/SejalKhade/supply-chain-control-tower) (SAP MM-style ERP data, anomaly detection) · [Sync Pre-Flight](https://github.com/SejalKhade/sync-preflight) (4 sync rounds → 1, simulated) · [Tier Deep](https://github.com/SejalKhade/tier-deep) (LangGraph supplier mapping) · [EnterpriseAI Handoff Kit](https://github.com/SejalKhade/EnterpriseAI-Handoff-Kit) (RAG monitoring) · [Guardrailed SQL Assistant](https://github.com/SejalKhade/guardrailed-sql-assistant) · [Job Intelligence Agent](https://github.com/SejalKhade/job-intelligence-agent) · [Greptile Noise Filter](https://github.com/SejalKhade/greptile-noise-filter)

**Supply chain and operations**
[AB Fulfillment & Supply Defect Intelligence](https://github.com/SejalKhade/AB-Fulfillment-and-Supply-Defect-Intelligence) (SQL, Excel, VBA; 5.54M simulated shipments)

---

## Tech

| | |
|---|---|
| **Languages** | SQL, Python, R, VBA |
| **Data platforms** | Snowflake, BigQuery, DuckDB, PySpark, Databricks, AWS S3 / Athena, Azure Data Factory, Microsoft Fabric |
| **Pipelines and quality** | dbt, Airflow, Dagster, Prefect, Pandera, GitHub Actions CI |
| **BI** | Power BI, Tableau, Looker Studio, Streamlit, Excel |
| **ML and AI** | scikit-learn, statsmodels, MLflow, SHAP, LangChain, LangGraph, Claude API, RAG |

---

*Projects marked Synthetic or Simulated use generated data by design, and each README says so.*
