# 🏎️ F1 StrategyIQ — Formula 1 Race Strategy Optimization & Pit-Wall Decision System

[![Python](https://img.shields.io/badge/Python-3.11+-3776AB?style=flat-square&logo=python&logoColor=white)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.100+-009688?style=flat-square&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![React](https://img.shields.io/badge/React-19-61DAFB?style=flat-square&logo=react&logoColor=black)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.8-3178C6?style=flat-square&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-15+-4169E1?style=flat-square&logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![XGBoost](https://img.shields.io/badge/ML-XGBoost%20%7C%20Scikit--Learn-FF6600?style=flat-square)](https://xgboost.readthedocs.io/)

**F1 StrategyIQ** is an end-to-end Formula 1 data science, simulation, and strategic decision-support platform. It combines historical telemetry ingestion, leakage-safe machine learning models, deterministic and stochastic Monte Carlo race simulations, Pareto multi-objective optimization, and an interactive React pit-wall dashboard to evaluate race strategies and live pit-stop calls.

---

## 📋 Table of Contents

- [Core Capabilities](#-core-capabilities)
- [System Architecture](#-system-architecture)
- [Data Science & Algorithmic Pipeline](#-data-science--algorithmic-pipeline)
- [Repository Structure](#-repository-structure)
- [REST API Reference](#-rest-api-reference)
- [Local Development Setup](#-local-development-setup)
- [Testing & Verification](#-testing--verification)
- [Cloud Deployment](#-cloud-deployment)
- [Exploratory Analysis & Documentation](#-exploratory-analysis--documentation)

---

## 🌟 Core Capabilities

The interactive web dashboard (`Frontend/`) connects directly to the FastAPI engine (`backend/`) across six analytical views:

1. **🏁 Overview Dashboard** — Live race configuration (season, Grand Prix, driver, starting tyre, risk profile), key telemetry KPIs, and ML-backed pit recommendation summary.
2. **📊 Race Analysis** — Driver performance analytics across seasons and circuits, comparing actual vs. predicted pace, grid-to-finish deltas, and head-to-head telemetry metrics.
3. **🛞 Tyre Intelligence** — Compound-specific degradation profiles (`SOFT`, `MEDIUM`, `HARD`), tyre-age performance curves, and stint wear sensitivity.
4. **🧠 Strategy Optimizer** — Candidate 1-stop and 2-stop strategy generation evaluated over stochastic Monte Carlo rollouts, Pareto dominance filtering, and configurable objective presets (`BALANCED`, `RACE_TIME`, `FINISH_POSITION`, `PODIUM`, `RISK_AWARE`).
5. **⏱️ Dynamic Pit-Wall** — Lap-by-lap pit-wall decision engine and historical replay combining the Phase 5 ML pit-decision classifier with tactical compound pit windows (`STAY OUT`, `PIT WINDOW`, `PIT NOW`, `PIT NOW (URGENT)`).
6. **🔮 What-If Simulator** — Scenario perturbation tool comparing tactical alternatives (e.g., pitting immediately vs. extending a stint) under simulated race conditions.

---

## 🏗️ System Architecture

```mermaid
graph LR
    subgraph Client ["Frontend (React 19 + TypeScript + Vite)"]
        UI[Strategy Dashboard UI]
        Router[TanStack Router & React Query]
        Charts[Recharts + Radix UI + Tailwind CSS]
    end

    subgraph Server ["Backend (FastAPI + Python)"]
        API[REST API Layer]
        ML[ModelLoader Singleton<br/>Lap Time · Tyre · Pit Classifier]
        Sim[Race & Monte Carlo<br/>Simulation Engine]
        Opt[Pareto Multi-Objective<br/>Strategy Optimizer]
        Pit[Dynamic Pit-Wall<br/>& Replay Engine]
    end

    subgraph Data ["Data & Artifacts"]
        DB[(PostgreSQL<br/>10 Relational Tables)]
        Parquet[(Processed Parquet<br/>& Historical CSVs)]
        Models[(models/v1/*.joblib)]
    end

    UI --> Router --> Charts
    UI -->|REST JSON| API
    API --> ML
    API --> Sim
    API --> Opt
    API --> Pit
    ML --> Models
    API --> DB
    API --> Parquet
```

### Technology Stack

| Layer | Technologies |
|---|---|
| **Frontend** | React 19, TypeScript 5.8, Vite, TanStack Start / Router / Query, Tailwind CSS v4, Radix UI, Recharts, Lucide React |
| **Backend API** | FastAPI, Uvicorn, Pydantic v2, Pydantic Settings, SQLAlchemy |
| **Data & ML** | Python 3.11+, Pandas, NumPy, SciPy, Scikit-Learn, XGBoost, Joblib, PyArrow |
| **Database** | PostgreSQL (with automatic schema initialization and CSV fallback support in data routes) |
| **Deployment** | Render (`render.yaml` for FastAPI + Managed PostgreSQL), Vercel (Frontend static/SSR) |

---

## 🧠 Data Science & Algorithmic Pipeline

### 1. Relational Schema & Feature Engineering
- **Database Schema (`database/schema/schema.sql`)**: 10 normalized tables (`circuits`, `drivers`, `constructors`, `races`, `results`, `laps`, `tyre_stints`, `pit_stops`, `weather`, `race_control`) with foreign-key constraints and composite performance indexes.
- **Leakage-Safe Features (`scripts/build_features.py`, `docs/feature_dictionary.md`)**: Rolling pace metrics (`recent_pace`, `pace_trend`) are strictly shifted by one lap (`.shift(1)`) so predictions on Lap $N$ only access telemetry up to Lap $N-1$.
- **Chronological Validation Split**: Models in `models/v1/model_metadata.json` were trained on **50 chronologically older races** and validated on **13 holdout races** (`67,204` total laps) to prevent temporal data leakage.

### 2. Serialized ML Models (`models/v1/`)
Loaded once at API startup via the `ModelLoader` singleton (`backend/core/model_loader.py`):
- **Lap-Time Predictor (`lap_time_model.joblib`)**: Predicts `lap_time_seconds` from `compound`, `tyre_age`, `recent_pace`, `race_progress`, `laps_remaining`, `TrackTemp`, and `AirTemp`.
- **Tyre Degradation Model (`tyre_model.joblib`)**: Isolates compound and `tyre_age` effects with `race_progress` and `TrackTemp` for strategy simulation.
- **Pit-Stop Classifier (`pit_decision_model.joblib`)**: Predicts `pit_now` probability from `compound`, `tyre_age`, `recent_pace`, `laps_remaining`, and `race_progress`.

### 3. Simulation, Monte Carlo & Pareto Optimization
- **Candidate Strategy Generator (`backend/simulation/strategy_generator.py`)**: Enumerates feasible 1-stop and 2-stop compound sequences across `SOFT`, `MEDIUM`, and `HARD` tyres within remaining race laps.
- **Stochastic Monte Carlo Engine (`backend/simulation/monte_carlo.py`)**: Runs up to `N = 1,000` iterations per strategy with configurable `UncertaintyConfig` perturbations (`lap_time_std`, `pit_loss_std`, `competitor_pace_std`, Safety Car / VSC lap multipliers) using deterministic seeding for reproducibility.
- **Multi-Objective Optimizer (`backend/optimization/optimizer.py`)**: Normalizes expected race time, expected finish position, podium probability, win probability, and finish variance risk; evaluates Pareto dominance (`backend/optimization/pareto.py`); and ranks strategies against five weight presets (`BALANCED`, `RACE_TIME`, `FINISH_POSITION`, `PODIUM`, `RISK_AWARE`).

---

## 📁 Repository Structure

```text
DataScience-Formula1/
├── main.py                        # Root ASGI entrypoint exporting FastAPI app
├── pyproject.toml                 # Project metadata and runtime constraints
├── requirements.txt               # Python backend, ML, and database dependencies
├── render.yaml                    # Render Blueprint (FastAPI service + PostgreSQL)
├── .env.example                   # Sample environment variable configuration
│
├── backend/                       # Core Python backend & decision engines
│   ├── main.py                    # FastAPI app, CORS, router registration, startup hooks
│   ├── core/                      # Settings (config.py) & ModelLoader singleton
│   ├── api/
│   │   ├── dependencies.py        # SQLAlchemy session & predictor dependencies
│   │   ├── schemas/               # Pydantic request/response contracts
│   │   └── routes/                # health, races, drivers, predictions, strategy, pitwall
│   ├── simulation/                # Race simulator, ML integration, Monte Carlo engine
│   ├── optimization/              # Normalization, weights, risk, Pareto front, sensitivity
│   └── pitwall/                   # Live pit decision engine, explainer, replay engine
│
├── Frontend/                      # React 19 + TypeScript + Vite web application
│   ├── package.json               # Frontend dependencies & Vite/ESLint/Prettier scripts
│   ├── vite.config.ts             # Vite + TanStack Start configuration
│   ├── .env.example               # Frontend API URL template (VITE_API_URL)
│   └── src/
│       ├── api/client.ts          # Typed REST API client for FastAPI endpoints
│       ├── components/            # strategy-dashboard.tsx & Radix/shadcn UI primitives
│       └── routes/                # TanStack Router root shell & index route
│
├── data/
│   ├── Historical data/           # Ergast/Jolpica CSVs (circuits, drivers, races, results, etc.)
│   ├── Tyres weather data/        # Session tyre & weather telemetry (f1_all.csv)
│   └── processed/                 # Cleaned parquet datasets, ML features & model outputs
│
├── database/
│   ├── README.md                  # Data source precedence & ingestion notes
│   └── schema/schema.sql          # PostgreSQL DDL & indexes
│
├── models/v1/                     # Serialized .joblib models, feature lists & metadata
├── notebooks/                     # EDA (phase4_eda.ipynb) & ML training notebook
├── scripts/                       # ETL, FastF1/Jolpica fetchers, EDA, validation & replay CLIs
├── tests/                         # Unit, core pipeline, formal matrix & E2E API test suites
├── docs/                          # Data/feature dictionaries & phase technical docs
└── analysis/figures/              # Generated EDA visualizations (PNG)
```

---

## 🔌 REST API Reference

Interactive Swagger UI is served at `http://127.0.0.1:8000/docs` when running locally.

| Category | Method | Endpoint | Description |
|---|---|---|---|
| **System** | `GET` | `/api/health` | Verifies PostgreSQL connectivity and ML model load status |
| **Data** | `GET` | `/api/races` | Lists Grand Prix events (DB with historical CSV fallback) |
| **Data** | `GET` | `/api/races/{race_id}` | Returns race metadata, circuit details, and lap count |
| **Data** | `GET` | `/api/drivers` | Lists drivers with constructor mapping and baseline pace |
| **Data** | `GET` | `/api/drivers/{driver_id}/performance` | Historical driver telemetry & performance breakdown |
| **ML** | `POST` | `/api/predict/lap-time` | Predicts next-lap time (seconds) for a `RaceState` |
| **ML** | `POST` | `/api/predict/tyre` | Estimates tyre degradation factor for compound and age |
| **ML** | `POST` | `/api/predict/pit-decision` | Returns `PIT NOW` / `STAY OUT` classification & probability |
| **Strategy** | `POST` | `/api/strategy/simulate` | Runs deterministic stint simulation for a strategy |
| **Strategy** | `POST` | `/api/strategy/monte-carlo` | Executes stochastic Monte Carlo simulation (`1–1,000` runs) |
| **Strategy** | `POST` | `/api/strategy/optimize` | Evaluates candidate strategies & returns Pareto recommendation |
| **Pit-Wall** | `POST` | `/api/pitwall/decision` | Generates real-time pit call, confidence, and tactical reasoning |
| **Pit-Wall** | `POST` | `/api/pitwall/replay` | Replays historical race decisions across a lap range |

---

## 🚀 Local Development Setup

### Prerequisites
- **Python 3.11+**
- **Node.js 18+** and **npm**
- **PostgreSQL 15+** *(optional for basic CSV-backed exploration, required for full DB queries and health checks)*

### 1. Clone the Repository

```bash
git clone https://github.com/omreddy45/DataScience-Formula1.git
cd DataScience-Formula1
```

### 2. Backend Setup

```bash
# Create and activate a virtual environment
python -m venv venv
# Windows:
venv\Scripts\activate
# Linux / macOS:
source venv/bin/activate

# Install Python dependencies
pip install -r requirements.txt

# Configure environment variables
cp .env.example .env
```

Edit `.env` with your PostgreSQL connection settings:

```env
DATABASE_HOST=localhost
DATABASE_PORT=5432
DATABASE_NAME=f1_strategyiq
DATABASE_USER=postgres
DATABASE_PASSWORD=your_password
MODEL_DIR=models/v1
```

*(Optional)* Pre-populate PostgreSQL manually (the FastAPI startup hook also auto-initializes tables on first boot if empty):

```bash
python scripts/load_database.py
```

Start the FastAPI server:

```bash
uvicorn backend.main:app --host 127.0.0.1 --port 8000 --reload
```

Verify the API at `http://127.0.0.1:8000/docs` and `http://127.0.0.1:8000/api/health`.

### 3. Frontend Setup

```bash
cd Frontend
cp .env.example .env
npm install
npm run dev
```

Open the local URL displayed by Vite in your browser (default `VITE_API_URL` points to `http://127.0.0.1:8000`).

---

## 🧪 Testing & Verification

Run the automated test suite from the repository root:

```bash
python -m pytest
```

Additional pipeline and verification scripts:

```bash
# Verify datasets, processed parquet files, models, and database state
python scripts/verify_all_phases.py

# Audit backend production modules for mock/fallback logic
python scripts/audit_mock_usage.py

# Run end-to-end pipeline audit
python tests/test_core_pipeline.py
```

---

## 🌐 Cloud Deployment

### Backend & PostgreSQL on Render
1. In the [Render Dashboard](https://dashboard.render.com), choose **New + → Blueprint** and connect `omreddy45/DataScience-Formula1`.
2. Render uses `render.yaml` to provision:
   - `f1-strategyiq-db` (Managed PostgreSQL database)
   - `f1-strategyiq-backend` (Python FastAPI web service with `MODEL_DIR=models/v1` and `DATABASE_URL` auto-linked)
3. After deployment, open the Render service shell if needed and seed the database:
   ```bash
   python scripts/load_database.py
   ```

### Frontend on Vercel
1. Import `omreddy45/DataScience-Formula1` in [Vercel](https://vercel.com).
2. Set the **Root Directory** to `Frontend`.
3. Add the environment variable:
   ```env
   VITE_API_URL=https://your-backend-service.onrender.com
   ```
4. Deploy.

---

## 📊 Exploratory Analysis & Documentation

- **Technical Docs**: See [docs/data_dictionary.md](docs/data_dictionary.md), [docs/feature_dictionary.md](docs/feature_dictionary.md), [docs/phase4_eda_report.md](docs/phase4_eda_report.md), [docs/phase6_simulation.md](docs/phase6_simulation.md), and [docs/phase7_monte_carlo_report.md](docs/phase7_monte_carlo_report.md).
- **Generated EDA Figures (`analysis/figures/`)**:
  - `tyre_degradation_curve.png` — Compound wear curves across stint ages
  - `track_temp_vs_pace.png` — Thermal impact on lap times
  - `compound_usage.png` & `compound_boxplot.png` — Strategic compound distribution
  - `race_progression.png` & `correlation_heatmap.png` — Pace evolution & feature correlations
