# John Apollos Olal Onyango

### Data Scientist & Data Analyst · Nairobi, Kenya

I turn **messy, real-world operational and scientific datasets** into validated statistical models, interactive decision dashboards, and reproducible data systems.

My work spans **statistical modeling, experimental robustness, geospatial & e-mobility analytics, financial risk, and automated BI/reporting pipelines**.

🌐 [Portfolio](https://johnapollos.netlify.app) · 📊 [Battery Health Dashboard](https://johnapollos.netlify.app/battery-health-dashboard.html) · ✍️ [Medium (~10 Articles)](https://medium.com/@johnapollosolal) · 💼 [LinkedIn](https://linkedin.com/in/johnapollos)

---

## Featured Research & Data Science

### 🔋 [Telemetry-Driven Battery Health Intelligence (BSc Capstone)](https://github.com/JohnApollos/battery-health-intelligence)

**Empirical robustness of battery SOH indicators under real-world telemetry degradation** · [Interactive Dashboard](https://johnapollos.netlify.app/battery-health-dashboard.html)

* **Scope:** **229,398 controlled perturbation evaluations** across 34 treatments and 5 degradation families (temporal decimation, ADC quantisation, sensor noise, cellular dropouts, and opportunistic charging) on Oxford Dataset 1 ($N = 8$ Kokam cells, 519 cycles), contextualized with Deng EV CAN telemetry and East African e-mobility literature.
* **Key Finding (*The Integration Shield*):** Integral indicators ($\Delta Q_{\text{W1}}$, $A_{\text{IC}}$) maintain **2.65%–2.95% NRMSD** under 5 mV noise, while point-derivative peaks inflate to **14.2%–21.2%** and DVA valley depth collapses to **0.0% physical plausibility** under $\ge 10\text{ mV}$ noise.
* **Status:** Ahead of schedule (Phase 6.2.1 Close-Out; Mid-Jan 2027 Progress Report ahead of April 2027 Defense).
* **Stack:** `Python` · `Polars` · `DuckDB` · `SciPy` · `Statsmodels` · `Scikit-Learn` · `Plotly` · `pytest`

---

### ⚡ [VoltReturn — E-Mobility Investment Decision Platform](https://github.com/JohnApollos/VoltReturn)

**Quantitative investment & spatial optimization for African electric mobility**

Combines Monte Carlo DCF simulation, Bass Diffusion adoption forecasting, Weibull battery degradation modeling, weighted K-Means GIS site optimization, and RAG strategy assistance.

**Stack:** `Python` · `FastAPI` · `SciPy` · `Scikit-Learn` · `Leaflet` · `Next.js` · `MLflow`

---

### 🛵 [Kenya Boda Boda E-Mobility Viability Engine](https://github.com/JohnApollos/boda-emobility-viability-engine)

**Geospatial & techno-economic analysis for Nairobi battery-swap networks**

Models battery-swap coverage gaps, PAYG default risk, and optimal station placement across 279 Nairobi analysis grid points.

**Stack:** `Python` · `GeoPandas` · `Scikit-Learn` · `Folium` · `Streamlit`

---

### 📑 [FinLens AI — Financial Document & Risk Intelligence](https://github.com/JohnApollos/FinLens-AI)

**Automated financial statement extraction, reconciliation & anomaly detection**

Extracts structured metrics from heterogeneous financial PDFs/spreadsheets, enforces double-entry validation, and runs Isolation Forest anomaly detection with SHAP explainability.

**Stack:** `Python` · `FastAPI` · `Scikit-Learn` · `SHAP` · `LangChain` · `ChromaDB` · `MLflow` · `Streamlit`

---

### 💳 [Credit Scoring & Loan Default Prediction](https://github.com/JohnApollos/credit-scoring-model)

**Interpretable credit-risk modeling pipeline**

Supervised loan-default classification with DTI/LTI feature engineering and SHAP-based local/global explainability.

**Result:** 79% accuracy · 95% default-detection precision · **Stack:** `Python` · `Scikit-Learn` · `SHAP` · `Pandas`

---

### 🏥 [Kenyan Healthcare Landscape Analysis](https://github.com/JohnApollos/Kenyan-Healthcare-Landscape-Analysis-2017-)

**47-county geospatial healthcare equity analysis**

Analyzes public health facility distribution and population accessibility disparities across Kenya using KMHFL records.

**Stack:** `Python` · `GeoPandas` · `Pandas` · `Folium` · `Matplotlib` · `Seaborn`

---

## More Data Science & Analytics Work

| Project | Focus | Core Stack |
| :--- | :--- | :--- |
| **[Hybrid Movie Recommender](https://github.com/JohnApollos/hybrid-movie-recommender)** | Collaborative filtering (SVD) + content-based hybrid recommendation | `Python` · `Scikit-Learn` · `Streamlit` |
| **[Toxicity Classification Pipeline](https://github.com/JohnApollos/Toxic_Non-toxic_Prediction)** | 1,204-feature selection with L1 Lasso, Kernel PCA, SMOTE & nested CV | `Python` · `Scikit-Learn` · `NumPy` |
| **[UCI Seeds Multi-Model Analysis](https://github.com/JohnApollos/ml2-seeds-analysis)** | K-Means, Hierarchical, DBSCAN & 8 classifiers with McNemar's validation | `Python` · `Scikit-Learn` · `SciPy` |
| **[Startup Growth & Investment Analysis](https://github.com/JohnApollos/Startup_Growth_And_Investment_Data_Analysis)** | Exploratory & statistical analysis of startup funding & growth trajectories | `Python` · `Pandas` · `Matplotlib` |
| **[YTAuto](https://github.com/JohnApollos/YTAuto)** | Automated media pipeline with LLM evaluation harnesses & pgvector state | `Python` · `PostgreSQL (pgvector)` · `Ollama` |
| **[BaseOps](https://github.com/JohnApollos/baseops)** | Open-source offline-first multi-tenant logistics PWA | `Next.js` · `TypeScript` · `Supabase` · `Dexie.js` |

---

## Applied & Client Delivery ([Apollos Digital Solutions](https://apollos-digital.vercel.app))

* **[AW Automation — Client Report Portal](https://github.com/JohnApollos/AW-Client-Report-Portal):** Automated quarterly cashflow and net-worth PDF report generation (`FastAPI` · `ReportLab` · `Pandas` · `Docker`), replacing a full-day manual workflow with ~5-second on-demand generation.
* **Marsabit & NyaPulse Geospatial Intelligence:** Python ETL pipelines and interactive Leaflet spatial platforms auditing IEBC polling-station records (446 stations in Marsabit; 114 in Nyakach) with cohort/turnout modeling.
* **Hustler OS:** Deterministic regex ETL parsing unstructured M-Pesa SMS logs into double-entry PostgreSQL ledgers and Power BI dashboards (**Red, White & Blue Hackathon, Jan 2026**).
* **Commercial Web & Systems:** Dual-app travel platform for [Lakwet Ap Rose World Travellers](https://larworldtravellers.com), corporate architecture for Munyiva & Pele Law LLP, GaragePulse, and SupaKonekt.

---

## Core Toolkit

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![R](https://img.shields.io/badge/R-276DC3?style=flat&logo=r&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=flat&logo=postgresql&logoColor=white)
![DuckDB](https://img.shields.io/badge/DuckDB-FFF000?style=flat&logo=duckdb&logoColor=black)
![Polars](https://img.shields.io/badge/Polars-CD792C?style=flat&logo=polars&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat&logo=pandas&logoColor=white)
![Scikit-Learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat&logo=scikit-learn&logoColor=white)
![Plotly](https://img.shields.io/badge/Plotly-3F4F75?style=flat&logo=plotly&logoColor=white)
![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=flat&logo=powerbi&logoColor=black)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat&logo=streamlit&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![MLflow](https://img.shields.io/badge/MLflow-0194E2?style=flat&logo=mlflow&logoColor=white)

---

## Education & Credentials

* **BSc Data Science & Analytics** — Jomo Kenyatta University of Agriculture and Technology (JKUAT), 2023 – Expected 2027 *(Class Representative)*
* **Data Science & Artificial Intelligence (GCI World)** — The University of Tokyo (Matsuo-Iwasawa Lab / JICA), 2026
* **Software Development (Dart)** — Power Learn Project (PLP) Africa, 2025
* **Virtual Assistant & Remote Operations** — ALX Africa, 2024

---

## Let's Connect

* 🌐 **Portfolio:** [johnapollos.netlify.app](https://johnapollos.netlify.app)
* ✍️ **Medium:** [medium.com/@johnapollosolal](https://medium.com/@johnapollosolal)
* 💼 **LinkedIn:** [linkedin.com/in/johnapollos](https://linkedin.com/in/johnapollos)
* 📧 **Email:** [johnapollosolal@gmail.com](mailto:johnapollosolal@gmail.com)
* 📍 **Location:** Nairobi, Kenya · Open to Data Science & Analytics roles globally
