# Hi, I'm Sejal 👋

**Data engineer and analytics engineer specializing in energy, sustainability, and grid data. I build pipelines and BI solutions whose numbers hold up when finance, legal, or operations checks them.**

🎓 M.S. Data Science, University of Texas at Arlington (May 2026)

📍 Fremont, CA · open to relocating anywhere in the US

🎯 Open to: Data Engineer · Analytics Engineer · Applied Scientist · Energy & Sustainability Data roles

Three projects in energy and utility data: grid reliability (EIA-861 + NOAA storm events), carbon accounting and HSR mode-shift analysis (ERCOT + EPA GHG factors), and rooftop solar potential with EPA eGRID CO₂ factors across 8,612 DFW buildings. Every project: real government data in, tested pipeline in the middle, a recommendation at the end.

---

### ⭐ Start here

| If you hire for | Look at | What it shows |
|---|---|---|
| **Analytics / Marketing** | [Email Campaign Incrementality](https://github.com/SejalKhade/email-campaign-incrementality) | A real 64,000-customer randomized email test: +7.7 pt visit lift (p < 0.001), $770 incremental revenue per 1,000 emails, and a targeting rule that cuts sends 45% while keeping 89% of lift. SQL, Python, R. |
| **Data Engineering** | [Power Outage Risk Pipeline](https://github.com/SejalKhade/Power-Outage-Risk-Pipeline) | 3.44M utility-storm records through Bronze→Silver→Gold medallion pipeline; 28 MLflow experiments (ROC-AUC corrected 1.0→0.667 after leakage fix); dbt, Airflow DAG, PySpark, AWS S3+Athena or Azure ADLS Gen2+ADF+Databricks+Microsoft Fabric, FastAPI. EIA-861 utility reliability + NOAA storm data. |
| **AI Engineering** | [AgentGuard](https://github.com/SejalKhade/AgentGuard) | Pre-execution risk scorer for AI agent tool calls: 4 blast-radius tiers, human approval gates for destructive actions, 72 tests at ~99% coverage. |

---

### 📈 Analytics & Experimentation

- **[Email Campaign Incrementality](https://github.com/SejalKhade/email-campaign-incrementality)** measures what two email campaigns *caused* versus a no-email holdout on the Hillstrom randomized test. Checks randomization (SRM, covariate balance), finds the women's email only works on past women's buyers (+7.3 vs +1.1 pts), and replicates every test in R. `SQL` `Python` `R` `statsmodels` `DuckDB`
- **[Delivery Insights](https://github.com/SejalKhade/Delivery-Insights-Identifying-Drivers-of-Delays)** diagnoses on-time delivery across 197,428 DoorDash orders: Market 1 trails Market 5 by 5.7 pts (p < 0.001); logistic regression shows Market 1 is structurally weak (OR ≈ 0.50 at zero busyness) while Market 5 is fragile only at peaks — leading to different intervention strategies. KPI tree and Power BI dashboard. `Python` `SQL` `statsmodels` `Power BI`
- **[Spotify Vibe Shift A/B Test](https://github.com/SejalKhade/Spotify-Vibe-Shift-A-B-Test-Analysis)** designs a stratified A/B test with simulated treatment effects: +9.7% engagement overall, and a skip-rate guardrail that points to a targeted launch instead of a full rollout. `Python` `SciPy` `scikit-learn`
- **[Full-Population Control Testing](https://github.com/SejalKhade/Full-Population-Control-Testing-with-Measured-GenAI-Reliability)** tests 6 access controls on all 20,000 synthetic requests instead of a sample, shows a 25-item sample has only a 45.5% chance of finding any exception, and measures Claude's reliability as audit evidence. [Live dashboard](https://sejalkhade-full-population-control-testing--dashboardapp-f337di.streamlit.app/) `Python` `SQL` `Claude` `Streamlit`
- **[Retail BI: Snowflake + dbt](https://github.com/SejalKhade/retail-bi-snowflake-dbt)** models a Snowflake star schema with dbt marts for revenue by channel, category margin and customer LTV, about 25 dbt tests, served through a Flask API to a D3.js dashboard. `Snowflake` `dbt` `SQL` `Flask` `D3.js`
- **[Moxie Field Ops Dashboard](https://github.com/SejalKhade/moxie-field-ops-dashboard)** replaces manual Excel joins across field-service tools with a DuckDB star schema and a 5-endpoint API answering ops KPIs in under 200 ms, with 28 tests and an 85% CI coverage gate. `DuckDB` `SQL` `Flask` `D3.js`

### 🛠️ Data Engineering

- **[Construction Job Cost Pipeline](https://github.com/SejalKhade/construction-job-cost-pipeline)** ingests daily field cost and schedule files with PySpark, models them in dbt, and orchestrates with Dagster. Every bad row lands in quarantine with a reason; a dbt test proves nothing is lost. `PySpark` `dbt` `Dagster` `DuckDB`
- **[Recon Sentry](https://github.com/SejalKhade/recon-sentry)** is a dbt reconciliation pipeline that detects 7 types of financial break across merchants, platform and servicers, with 48 dbt tests, runs on DuckDB and Snowflake, orchestrated in Prefect. `dbt` `DuckDB` `Snowflake` `Prefect`
- **[Power Outage Risk Pipeline](https://github.com/SejalKhade/Power-Outage-Risk-Pipeline)** runs 3.44M utility-storm records through a Bronze → Silver → Gold medallion pipeline (DuckDB single-machine; PySpark for cluster / EMR scale), orchestrated with Prefect and an Airflow DAG. dbt models Silver and Gold. The first models scored ROC-AUC = 1.0; tracing the leak to SAIDI-derived features corrected it to 0.667 across 28 MLflow experiments. SHAP explains per-utility risk drivers. Layers publish to AWS S3 (Athena-queryable) or Azure ADLS Gen2 via an ARM-deployable ADF pipeline (8 activities) with Databricks PySpark compute and a Microsoft Fabric Lakehouse shortcut → Warehouse → Power BI semantic model on the Gold layer. [Live dashboard](https://sejjjallll-power-outage-risk-dashboard.hf.space) `PySpark` `Airflow` `dbt` `SHAP` `MLflow` `AWS S3` `Azure ADLS Gen2` `Azure Data Factory` `Databricks` `Microsoft Fabric` `FastAPI` `Docker`
- **[Battery Cell QC Pipeline](https://github.com/SejalKhade/battery-cell-qc-pipeline)** runs 49,500 simulated sensor readings through a Bronze/Silver/Gold DuckDB pipeline with SPC limits and Isolation Forest, catching 14 of 15 defective cells with no healthy cell failed. `DuckDB` `scikit-learn` `Flask` `D3.js`
- **[DFW Rooftop Solar & Grid Readiness](https://github.com/SejalKhade/DFW-Commercial-Rooftop-Solar-Energy-and-Grid-Readiness-Analysis-)** answers the question: which DFW commercial buildings are the highest-ROI targets for solar investment? Scores 8,612 buildings across 11 counties on a weighted model (50% generation potential, 30% household reach, 20% EV gap), combining Census ACS5, NREL API, and OpenStreetMap — 15.71M MWh/yr estimated potential, $19.56B install cost. Results in a Power BI dashboard and interactive Folium map. `GeoPandas` `OSMnx` `Power BI`
- **[Texas HSR + Robotaxi Cost Analysis](https://github.com/SejalKhade/Texas-HSR-Robotaxi-Transportation-Supply-Cost-Analysis)** joins 7 government datasets with Pandera checks and a 1,000-run Monte Carlo: HSR saves $102 per trip vs flying. 29 tests. [Live dashboard](https://texas-hsr-robotaxi-transportation-supply-cost-analysis-ybo8p2r.streamlit.app/) `DuckDB` `Pandera` `Streamlit`

### 🤖 AI / GenAI Systems

- **[AgentGuard](https://github.com/SejalKhade/AgentGuard)** scores every AI agent tool call before it runs. Read-only calls pass with zero added latency; destructive ones wait for 1 or 2 human approvers. CI checks that it blocks the exact action behind a real 13-hour AWS outage. `FastAPI` `Claude` `Docker`
- **[NL-to-SQL Analytics Agent](https://github.com/SejalKhade/NL-to-SQL-Agent)** turns plain-English questions into SQL over 750K+ DuckDB rows using RAG on Chroma, then blocks non-SELECT, unknown-column and failed dry-run queries before execution. Accuracy is measured by a 40-question result-set benchmark (4 tiers: simple → edge) that compares outputs to gold SQL — not just whether queries run, but whether they return the right answer. `LangChain` `Claude` `Chroma` `DuckDB`
- **[Tier Deep](https://github.com/SejalKhade/tier-deep)** is a 4-agent LangGraph pipeline that maps a company's sub-tier supplier network from 10-K filings and SEC EDGAR, scoring every supplier link on 5 uncertainty signals instead of stating guesses as fact. `LangGraph` `Claude` `Streamlit`
- **[Job Intelligence Agent](https://github.com/SejalKhade/job-intelligence-agent)** is a 6-node LangGraph agent that scores a resume against a job description and rewrites it, cutting per-role prep from 30-60 min to under 60 sec. `LangGraph` `Claude` `Streamlit`
- **[EnterpriseAI Handoff Kit](https://github.com/SejalKhade/EnterpriseAI-Handoff-Kit)** monitors a RAG system after handover. Freshness-aware ranking raised retrieval precision from 0.62 to 0.89 with recall unchanged, and SHA-256 checks prove when embedded text has drifted. `ChromaDB` `Python` `Node`
- **[Agentic AI-RAG](https://github.com/SejalKhade/Agentic_AI-RAG)** is a 6-LLM multi-agent RAG tutor chatbot built with crewAI and LangGraph: fine-tuning and RAGAS-driven prompt engineering cut hallucinations 60% and tripled response precision; parallelized GPT-3 web search speeds retrieval 1.5×; on-device Llama 3.2 + FAISS keeps all data fully private. `crewAI` `LangChain` `LangGraph` `FAISS` `Llama 3.2`
- **[Greptile Noise Filter](https://github.com/SejalKhade/greptile-noise-filter)** scores AI code-review comments on grounding, actionability, specificity and severity, measuring precision and recall against labeled data instead of claiming them. `Claude` `Streamlit`

### 📦 Supply Chain & Operations

- **[AB Fulfillment & Supply Defect Intelligence](https://github.com/SejalKhade/AB-Fulfillment-and-Supply-Defect-Intelligence)** detects defect anomalies in 5.54M simulated shipments with 9 SQL queries, catching all 3 seeded events with zero false positives, and outputs 18 prioritized escalations to a 13-sheet Excel report. `DuckDB` `SQL` `Excel`
- **[ERP Anomaly Detector](https://github.com/SejalKhade/ERP-anomaly-detector)** runs 5 SQL detectors on a simulated SAP MM dataset of 820 purchase orders, flagging $1M+ in anomalous spend, with a Claude NL-to-SQL app on Hugging Face. `SQL` `DuckDB` `Claude` `Streamlit`

### 📊 Also worth a look

Earlier BI work in SQL, Power BI and Excel ([sales analysis](https://github.com/SejalKhade/Sales-analysis-dashboard_Sql), [customer & product dashboard](https://github.com/SejalKhade/Customer-Product-Sales-Analysis-Dashboard), [e-commerce](https://github.com/SejalKhade/Sales-Analysis-Dashboard-Excel), [HR analytics](https://github.com/SejalKhade/Excel-HR_Analytics), [Prime Video](https://github.com/SejalKhade/Amazon-Prime-Video-Dashboard-using-Power-BI)) and classical ML ([retail forecasting](https://github.com/SejalKhade/Retail-sales-forecasting-), [heart disease risk](https://github.com/SejalKhade/Heart-Disease-Prediction-using-Machine-Learning)). Full list on the [repositories tab](https://github.com/SejalKhade?tab=repositories).

---

### 🧰 Tech I work with

**Analysis & stats:** `SQL` `Python` `R` `pandas` `statsmodels` `SciPy` `scikit-learn` · A/B and incrementality testing

**Data engineering:** `dbt` `Snowflake` `DuckDB` `PySpark` `Databricks` `Apache Airflow` `Dagster` `Prefect` `Pandera` · `AWS S3` `Athena` · `Azure ADLS Gen2` `Azure Data Factory` `Microsoft Fabric` · `Power BI` · GitHub Actions CI

**ML & explainability:** `scikit-learn` `XGBoost` `LightGBM` `MLflow` `SHAP`

**BI:** `Tableau` `Power BI` `DAX` `Excel` `Streamlit` `D3.js`

**AI:** `Claude API` `LangChain` `LangGraph` `Chroma` `RAG` · `FastAPI` `Docker` `MLflow`

### 📫 Reach me

[LinkedIn](https://www.linkedin.com/in/sejallk/)
