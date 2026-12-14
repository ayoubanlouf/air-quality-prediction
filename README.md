# Urban Air Quality Monitoring & Prediction

Intelligent Big Data & AI platform for monitoring urban air quality (`PM2.5`, `PM10`, `NO2`, `O3`, `CO`, `SO2`) at **London — Marylebone Road (`MY1`)**, forecasting pollution levels (1h–24h horizon), and triggering threshold-based alerts.

**Module:** Intelligence Artificielle et Big Data — ENSA Marrakech  
**Supervisor:** Pr. Hamada El Kabtane

---

## Project Deliverables (Report, Presentation & Datasets)

| Deliverable | Description | Location |
| :--- | :--- | :--- |
| **Technical Report (PDF)** | Full project report covering all 4 layers, results, and validation | [docs/report/Rapport.pdf](docs/report/Rapport.pdf) |
| **Presentation (PPTX)** | 30-slide final presentation deck | [docs/presentation/Présentation.pptx](docs/presentation/Présentation.pptx) |
| **Processed Dataset (CSV)** | Cleaned, merged hourly dataset (`17,544` rows × `45` cols, 2024–2025) | [data/processed/air_quality_dataset.csv](data/processed/air_quality_dataset.csv) |
| **Processed Dataset (Parquet)** | PySpark-exported Parquet dataset | [data/processed/air_quality_dataset.parquet](data/processed/air_quality_dataset.parquet) |
| **Raw Datasets** | UK-AIR (`MY1_2024.csv`, `MY1_2025.csv`) & Open-Meteo (`weather_MY1_2024/2025.json`) | [data/raw/](data/raw/) |
| **Dataset Documentation** | Schema, missing-value strategy, and modeling conventions | [data/processed/README.md](data/processed/README.md) |
| **Interface Contracts** | Shared PostgreSQL & ML prediction contracts | [docs/architecture/interface_contracts.md](docs/architecture/interface_contracts.md) |

---

## Team & Responsibilities

| Member | Role | Directory | Main Stack |
| :--- | :--- | :--- | :--- |
| **Elmahdi Ammari** (P1) | Data Engineering — Collection & Acquisition | `data_collection/` | Python, Requests, UK-AIR, Open-Meteo |
| **Mouatassem Andahmou** (P2) | Big Data Engineering — Processing & Storage | `big_data/`, `scripts/` | PySpark, PostgreSQL, SQL, Pandas |
| **Amine Nouali** (P3) | Machine Learning — Analysis & Prediction | `machine_learning/` | Scikit-learn, XGBoost, FastAPI, Matplotlib/Seaborn |
| **Ayoub Anlouf** (P4) | Dashboard, Visualization & Integration | `dashboard/`, `tests/` | Streamlit, Plotly, Folium, Python |

## Repository Structure

```text
air-quality-prediction/
├── data/
│   ├── raw/                  # MY1_2024/2025.csv & weather_MY1_2024/2025.json
│   ├── processed/            # air_quality_dataset.csv & .parquet (17,544 hourly rows)
│   └── README.md
├── data_collection/          # Elmahdi (P1): API clients, collector, unit tests
├── big_data/                 # Mouatassem (P2): PySpark pipeline & PostgreSQL schema
├── scripts/                  # Pipeline runner, CSV exporter, DB loader & verification
├── machine_learning/         # Amine (P3): EDA, feature engineering, training, FastAPI
├── dashboard/                # Ayoub (P4): Streamlit app, Plotly, Folium map, alert engine
├── tests/                    # End-to-end integration tests
├── docs/
│   ├── architecture/         # Interface contracts
│   ├── presentation/         # Présentation.pptx
│   └── report/               # Rapport.pdf
├── requirements.txt
└── README.md
```

## Quick Start

1. **Create and activate a virtual environment:**
   ```bash
   python -m venv .venv
   # Windows PowerShell:
   .venv\Scripts\Activate.ps1
   # Linux/macOS:
   source .venv/bin/activate
   ```
2. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```
3. **Train ML models (optional if already trained):**
   ```bash
   python machine_learning/train.py --target pm25 --horizon 1 --tune
   ```
4. **Run the Streamlit dashboard:**
   ```bash
   streamlit run dashboard/app.py
   ```
5. **Run automated tests:**
   ```bash
   python -m unittest discover -s data_collection -p test_collection.py -v
   python -m unittest discover -s tests -p test_integration.py -v
   ```
