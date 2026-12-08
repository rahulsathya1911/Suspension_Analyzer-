# Zoph

Quarter-car suspension simulation, sensor-fusion comfort estimates, and a static dashboard. Simulated data only.

## Overview

Zoph models a 2-DOF quarter car, derives car and motorcycle suspension parameters, and stores simulation runs in PostgreSQL. A separate fusion crate runs a perturbed plant through simulated sensors and a Kalman filter, then writes comfort datasets. A Python pipeline learns the residual between the physics comfort value and a reference, flags out-of-distribution rows, and ranks damping presets. The UI is static HTML that calls the API at `http://localhost:8000`.

Shared file shapes are specified in `docs/CONTRACTS.md`.

## Features

- Quarter-car RK4 simulation (`dt = 0.001 s`, 5 s) with step, sine, and ISO 8608 road profiles.
- ISO 2631-1 weighted RMS, analytical frequency-response function, and a spring/damping sweep with a 3-objective Pareto front.
- `POST /vehicle/params` and `POST /moto/params` derive sprung/unsprung parameters from vehicle or motorcycle class inputs.
- Speed sweep and car-versus-bike FRF comparison.
- Fusion scenario: perturbed plant, noisy delayed sensors, sync, Kalman filter, comfort metrics, CSV and JSON export.
- Gradient-boosting quantile residual model, prediction intervals, an operating envelope, and semi-active preset ranking.
- Dashboard pages for simulation history and fusion results (signals, comfort, validation, live run).

## Tech stack

| Piece | What the repo uses |
| --- | --- |
| Workspace | Rust edition 2024. Members: `backend`, `core`, `frontend`, `fusion` |
| Physics | `core` — standard library only |
| Fusion | `suspension_fusion`: nalgebra, rand / rand_chacha, serde, csv, clap, rayon, anyhow, toml |
| API | Rocket 0.5 (JSON), SQLx (Postgres), Tokio, dotenvy |
| ML | Python: numpy, pandas, scikit-learn, scipy, matplotlib, pytest (`ml/ml/requirements.txt`) |
| UI | Static HTML, CSS, and JavaScript in `frontend/` |
| Database | PostgreSQL via `compose.yml` (`postgres:18`) |

## Project structure

```text
suspension_app/
├── Cargo.toml                  # workspace root
├── compose.yml                 # Postgres service
├── check_runs.py               # print fusion timeseries metrics from a running API
├── backend/src/main.rs         # simulation, FRF, sweep, vehicle, moto, history
├── backend/src/fusion.rs       # /fusion/* routes
├── core/src/lib.rs             # quarter-car engine
├── fusion/src/lib.rs           # run_scenario
├── fusion/src/plant.rs         # nominal and perturbed quarter car
├── fusion/src/sensors.rs       # noise, bias, delay, dropout
├── fusion/src/sync.rs          # alignment and delay estimate
├── fusion/src/kf.rs            # Kalman filter
├── fusion/src/comfort.rs       # ISO 2631-1 weighting used by fusion
├── fusion/src/metrics.rs
├── fusion/src/export.rs
├── fusion/src/config.rs        # nominal vehicle, sensors, ISO 8608 class Gd
├── fusion/src/bin/fusion_cli.rs
├── frontend/Index.html         # main analysis UI (API base http://localhost:8000)
├── frontend/fusion_mode.html   # fusion dashboard
├── frontend/landing.html
├── frontend/Login.html
├── frontend/src/main.rs        # prints "Hello, world!"
├── ml/ml/                      # Python package (train, mock data, tests)
├── contracts/fixtures/         # sample outputs matching docs/CONTRACTS.md
├── docs/                       # CONTRACTS.md, ARCH_NOTES.md, PRD_A, PRD_B
└── out/                        # generated datasets, JSON, and plots
