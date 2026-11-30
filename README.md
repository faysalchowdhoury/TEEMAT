<div align="center">

# TEEMAT

### Transportation Energy and Emission Modeling and Analysis Tool

**A web-based decision-support tool for evaluating how electric vehicle adoption, traffic dynamics, and power-grid decarbonization together shape transportation energy use and emissions in U.S. cities.**

[![YouTube Channel](https://img.shields.io/badge/YouTube-TEEMAT--FutraLab-FF0000?logo=youtube&logoColor=white)](https://www.youtube.com/@TEEMAT-FutraLab)
[![Video Demo](https://img.shields.io/badge/Watch-Full%20Demo-FF0000?logo=youtube&logoColor=white)](https://www.youtube.com/watch?v=f4Yvp4AJ1y8)
[![Dissertation](https://img.shields.io/badge/Dissertation-KSU%20DigitalCommons-002147)](https://digitalcommons.kennesaw.edu/dissertations/218)
![Python](https://img.shields.io/badge/Python-3.11-3776AB?logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-2.x-EE4C2C?logo=pytorch&logoColor=white)
![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)

Developed at the **Futra Lab**, Kennesaw State University

</div>

---

## Table of Contents

1. [Overview](#overview)
2. [Video Demonstration](#video-demonstration)
3. [Research Background](#research-background)
4. [Key Findings](#key-findings)
5. [What TEEMAT Does](#what-teemat-does)
6. [Modeling Framework](#modeling-framework)
7. [System Architecture](#system-architecture)
8. [Repository Structure](#repository-structure)
9. [Getting Started](#getting-started)
10. [API at a Glance](#api-at-a-glance)
11. [Deployment](#deployment)
12. [Detailed Documentation](#detailed-documentation)
13. [Known Limitations](#known-limitations)
14. [Citation](#citation)
15. [Acknowledgments](#acknowledgments)

---

## Overview

The environmental benefits of electric vehicle (EV) adoption depend on more than replacing internal combustion engine vehicles with electric powertrains. EV adoption reshapes electricity demand, interacts with regional generation mixes, and influences travel behavior and congestion. The result is a coupled transportation and energy system in which vehicle emissions and power-plant emissions must be evaluated together.

**TEEMAT** turns that research framework into a working application. It is the applied decision-support component of the doctoral dissertation *Machine Learning for Predictive Energy and Emissions Modeling of Vehicles and Power Grids in the United States* (Kennesaw State University, 2026). The tool converts the dissertation's models into a guided, three-phase workflow (**Input Data → Analysis → Results**) so that transportation planners, energy analysts, students, and researchers can test assumptions and view results without manually rerunning every model component.

TEEMAT keeps the full modeling chain visible. Users can inspect the vehicle classification matrix, projected EV penetration rates, traffic speed and volume profiles, Macroscopic Fundamental Diagram (MFD) parameters, grid emission rates, and the final combined outputs. Vehicle-side and grid-side emissions stay separate throughout, because that distinction is central to the research.

**Study areas:** Atlanta (GA), Los Angeles (CA), New York (NY), and Seattle (WA).

---

## Video Demonstration

| | |
|---|---|
| 📺 **YouTube channel** | [youtube.com/@TEEMAT-FutraLab](https://www.youtube.com/@TEEMAT-FutraLab) |
| ▶️ **Full workflow walkthrough** | [youtube.com/watch?v=f4Yvp4AJ1y8](https://www.youtube.com/watch?v=f4Yvp4AJ1y8) |

The walkthrough records the working application end to end: data input, analysis, and results.

---

## Research Background

The dissertation develops machine learning frameworks for predicting energy consumption and emissions from vehicles and power grids under rising EV adoption. It has two components, and TEEMAT integrates both.

### Component 1: Grid emission forecasting from EV charging

Using simulation data from NREL's **Cambium** database, a **Prophet**-based time-series framework predicts carbon dioxide (CO₂), nitrous oxide (N₂O), and methane (CH₄) emission rates across U.S. energy-sector regions through **2050**. It captures long-term trends, seasonality, and scenario-driven variation under multiple generation scenarios.

### Component 2: Integrated vehicle, traffic, fleet, and power-plant emission framework

| Element | Method | Role |
|---|---|---|
| Vehicle energy and emissions | Feedforward neural network trained on **EPA MOVES4** data | Estimates energy use and emissions by vehicle type, fuel, age, and speed |
| Fleet composition | State vehicle **registration data** | Captures fleet heterogeneity by type, fuel, and age |
| Traffic dynamics | **Macroscopic Fundamental Diagram (MFD)** | Represents network-level speed, density, and volume relationships |
| Grid emissions | Prophet model on Cambium marginal emission rates | Converts EV charging demand into power-plant emissions |

The framework combines vehicle-side emissions with charging-related power-plant emissions for each of the four study cities.

---

## Key Findings

- **EV adoption alone does not guarantee lower emissions.** By 2030, gasoline use and vehicle emissions can still increase under traffic growth and mixed-fleet conditions.
- **Grid decarbonization matters.** Projected cleaner generation substantially reduces charging-related emissions.
- **Electrification works best as a package.** Benefits are strongest when EV adoption is paired with cleaner generation, congestion mitigation, and coordinated charging.

---

## What TEEMAT Does

TEEMAT enforces a linear, three-phase workflow. Each phase must be completed before the next becomes available, so that fleet composition, traffic conditions, and grid assumptions are all defined before any combined emissions are computed.

### Phase 1: Input Data

| Step | Input | Notes |
|---|---|---|
| 1 | **Vehicle classification** | City selection with regional map; upload or edit counts by vehicle type, fuel type, and age. Vehicle share (%) is computed automatically. |
| 2 | **Projected vehicle penetration rate** | EV and fuel-type penetration by projection year, with the base year and city locked. |
| 3 | **Traffic volume and speed** | MFD mode (all cities) or Activity-Based Model mode (Atlanta, 20 downtown census tracts). Interactive dual-axis chart linked to a census-tract map. |
| 4 | **Projected demand** | Traffic growth and EV electricity demand projections. |

### Phase 2: Analysis

- **Vehicle energy consumption and emission rates** from the neural network surrogate, reported per speed (0 to 70 mph) for the selected fuel, emission type, and vehicle age.
- **Grid emission rates** (CO₂, CH₄, N₂O) from the Prophet-based power-plant model.

### Phase 3: Results

- Vehicle-level (R1, R2) and grid-level (R3) charts, with daily or annual reporting.
- Breakdown by fuel: gasoline, diesel, ethanol, CNG, and electricity.
- Pollutants: CO₂, NOₓ, PM2.5 brake wear, PM2.5 tire wear, plus energy consumption.
- Downloadable outputs for reproducible analysis.

---

## Modeling Framework

```
 ┌──────────────────────┐   ┌────────────────────────┐   ┌──────────────────────┐
 │  Fleet composition   │   │  EV penetration and    │   │  Traffic volume and  │
 │  (registration data) │   │  demand projections    │   │  speed (MFD / ABM)   │
 └──────────┬───────────┘   └───────────┬────────────┘   └──────────┬───────────┘
            │                           │                           │
            └─────────────┬─────────────┴─────────────┬─────────────┘
                          ▼                           ▼
          ┌──────────────────────────────┐  ┌──────────────────────────────┐
          │ Vehicle energy and emission  │  │ EV charging electricity      │
          │ rates (MOVES4-trained FFNN)  │  │ demand                       │
          └──────────────┬───────────────┘  └──────────────┬───────────────┘
                         │                                 ▼
                         │                  ┌──────────────────────────────┐
                         │                  │ Grid emission rates          │
                         │                  │ (Cambium + Prophet)          │
                         │                  └──────────────┬───────────────┘
                         ▼                                 ▼
          ┌────────────────────────────────────────────────────────────────┐
          │  Integrated emission accounting: vehicle-side + power-plant    │
          │  emissions by city, year, fuel, and pollutant                  │
          └────────────────────────────────────────────────────────────────┘
```

**Pre-trained models** ship with the repository under [backend/models/](backend/models/), one set per state (CA, GA, NY, WA), each covering CO₂, energy, NOₓ, PM2.5 brake wear, and PM2.5 tire wear.

---

## System Architecture

```
Browser (React + Vite)
        │  HTTP
        ▼
nginx (frontend container, port 80)
        │  serves the built SPA, proxies /predict_*, /process/*, /upload/*, /plot/*, /admin/*, /auth/*
        ▼
Flask + gunicorn (backend container, port 5003)
        │
        ├── PyTorch models (backend/models/<STATE>/)
        ├── SQLite database (prediction.db)
        └── Traffic data (Excel inputs, Atlanta ABM tract data)
```

| Layer | Technology |
|---|---|
| Backend | Python 3.11, Flask, gunicorn, PyTorch 2.x (CPU), scikit-learn, pandas, SciPy, openpyxl, Matplotlib |
| Frontend | React 19, Vite 6, Tailwind CSS 4, MUI 7, Zustand, React Router 7, Chart.js 4, Handsontable 15 |
| Database | SQLite |
| Containers | Docker and Docker Compose (backend plus nginx-served frontend) |
| Hosting | AWS EC2 (Amazon Linux), shipped through [deploy.sh](deploy.sh) |

---

## Repository Structure

```
TEEMAT/
├── backend/                         Flask API and machine learning models
│   ├── run.py                       Production entry point (served by gunicorn)
│   ├── models.py                    Neural network architecture (ModifiedNet)
│   ├── traffic_processor.py         MFD traffic processing
│   ├── abm_data_loader.py           Atlanta Activity-Based Model data loader
│   ├── traffic_plotter.py           Traffic chart generation
│   ├── models/<STATE>/              Pre-trained per-state PyTorch models
│   ├── atlanta_abm_data/            ABM tract data for 2020, 2030, 2033, 2040, 2050
│   ├── Combined_sheet_Input_volume/ Traffic volume inputs by state and year
│   └── Combined_sheet_output_speed/ Traffic speed outputs by state and year
├── frontend/                        React single-page application
│   ├── src/components/              Wizard steps, charts, maps, results pages
│   ├── src/lib/                     MFD and speed-table computations
│   └── src/assets/                  Result figures and chart data
├── input-files/                     Sample input files for end-to-end testing
├── documentations/                  Developer onboarding guides (01 to 05)
├── documents/                       Research materials, UI mockups, figure notebooks
├── poster/                          Research poster
├── docker-compose.yml               Two-service container stack
├── deploy.sh                        EC2 deployment script
└── .env.example                     Deployment configuration template
```

---

## Getting Started

### Prerequisites

- Python 3.11
- Node.js 22
- Docker Desktop (optional, for the containerized stack)
- About 2 GB of free disk space

### Option A: Run natively (recommended for development)

**Backend**

```bash
cd backend
python3.11 -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install --index-url https://download.pytorch.org/whl/cpu torch
pip install -r requirements.txt
python run.py                      # http://localhost:5003
```

**Frontend** (in a second terminal)

```bash
cd frontend
npm install
npm run dev                        # http://localhost:5173
```

The frontend reads the API address from `VITE_API_URL` and falls back to `http://localhost:5003`.

### Option B: Run with Docker Compose

```bash
docker compose up --build
```

- Application: http://localhost
- Health check: http://localhost/health

### Try it with sample data

Ready-made inputs live in [input-files/](input-files/), including vehicle classification, projected penetration rates, traffic volume with MFD parameters, projected demand, and a `for-demo/` set covering both the MFD and ABM paths.

---

## API at a Glance

| Endpoint | Method | Purpose |
|---|---|---|
| `/health` | GET | Liveness probe |
| `/upload/vehicle_classification` | POST | Upload fleet composition |
| `/upload/penetration_rate` | POST | Upload projected penetration rates |
| `/upload/traffic_volume` | POST | Upload traffic data and MFD parameters |
| `/upload/projected_traffic` | POST | Upload projected demand |
| `/process/traffic` | POST | Run MFD traffic processing |
| `/process/traffic/abm` | POST | Run Atlanta ABM traffic processing |
| `/predict_emissions` | POST | Per-speed emission curves |
| `/predict_consumption` | POST | Per-speed fuel and energy consumption |
| `/plot/traffic/data/<city>/<year>` | GET | Traffic time series for charts and maps |
| `/results/download` | GET | Download stored results |

Full request and response schemas are in [documentations/04-api-reference.md](documentations/04-api-reference.md). Postman collections are included in [backend/](backend/).

---

## Deployment

```bash
cp .env.example .env               # fill in EC2_HOST, EC2_KEY, EC2_USER
./deploy.sh
```

The script syncs the project to a single AWS EC2 instance and starts the Docker Compose stack there. See [documentations/05-deployment.md](documentations/05-deployment.md) for operations notes and the security checklist.

---

## Detailed Documentation

| Guide | Contents |
|---|---|
| [01 Architecture](documentations/01-architecture.md) | Services, data flow, ML pipeline, database schema |
| [02 Local Development](documentations/02-local-development.md) | Setup, environment variables, workflow |
| [03 Codebase Tour](documentations/03-codebase-tour.md) | What every file does |
| [04 API Reference](documentations/04-api-reference.md) | Every endpoint with request and response shapes |
| [05 Deployment](documentations/05-deployment.md) | EC2 deployment and production notes |

---

## Known Limitations

TEEMAT is a research prototype. Before any public deployment, note the following:

- Authentication is a placeholder (`admin` / `admin`, no real token validation).
- CORS is open to all origins.
- There is no automated test suite or CI pipeline yet.
- A single global transaction ID links uploads, so the app is single-user.
- Models cover four states; adding a new state requires training and adding a model set under `backend/models/<STATE>/`.

---

## Citation

If you use TEEMAT or its modeling framework in your work, please cite:

```bibtex
@phdthesis{chowdhoury2026teemat,
  author  = {Chowdhoury, S M Tanvir Faysal Alam},
  title   = {Machine Learning for Predictive Energy and Emissions Modeling of
             Vehicles and Power Grids in the United States},
  school  = {Kennesaw State University},
  year    = {2026},
  type    = {Doctoral Dissertation},
  number  = {218},
  url     = {https://digitalcommons.kennesaw.edu/dissertations/218}
}
```

---

## Acknowledgments

TEEMAT was developed at the **Futra Lab**, Kennesaw State University, under the supervision of **Dr. Mahyar Amirgholy**, as part of the Interdisciplinary Engineering Ph.D. program.

The work builds on public research infrastructure, including the **EPA MOVES4** model, **NREL Cambium** data, state vehicle registration records, and regional traffic datasets.

<div align="center">

**[Subscribe on YouTube](https://www.youtube.com/@TEEMAT-FutraLab)** for demos and updates.

</div>
