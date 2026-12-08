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
```

## Architecture

`core` integrates the quarter car and exposes road generation plus an ISO 2631 helper. `fusion` runs its own plant (same equations, plus stiffness, tyre, and rebound perturbations), corrupts the signals, fuses them, and writes `out/`. `ml` reads `comfort_dataset.csv` and writes prediction, envelope, and ranking JSON plus PNG plots. `backend` calls `core` for the analysis routes and `suspension_fusion::run_scenario` for a live fusion run. Fusion GET routes read files under `FUSION_OUT_DIR` (default `out/`).

```mermaid
flowchart LR
  html["frontend HTML"] -->|HTTP JSON| api["backend Rocket"]
  api --> core["core quarter-car"]
  api --> pg["PostgreSQL simulations"]
  api --> fusion["suspension_fusion"]
  fusion --> out["out/*.json and comfort_dataset.csv"]
  csv["comfort_dataset.csv"] --> ml["ml/ml/train.py"]
  ml --> out
  out --> api
```

Nominal fusion vehicle (`fusion/src/config.rs`): sprung mass 440 kg, unsprung 78 kg, spring 21000 N/m, tyre 200000 N/m, travel limit 120 mm. Damping presets: 1000, 1800, 3000 N·s/m. Fusion ISO 8608 roughness at 0.1 cycle/m: A 16e-6, B 64e-6, C 256e-6, D 1024e-6.

## Prerequisites

- A Rust toolchain that accepts `edition = "2024"`.
- Python 3 with pip.
- PostgreSQL reachable through `DATABASE_URL`. `compose.yml` is the in-repo service definition.
- A browser for the HTML UI. There is no Node.js app in this repo.

## Installation / setup

```bash
cargo build --workspace
```

```bash
pip install -r ml/ml/requirements.txt
```

`compose.yml` publishes port 5432 and sets environment keys `POSTGRES USER` and `POSTGRES PASSWORD`. Start it with:

```bash
docker compose -f compose.yml up
```

The API process exits if `DATABASE_URL` is unset or the pool cannot connect. It expects a `simulations` table. No `CREATE TABLE` script is in the repository. Columns read and written by the API: `id`, `ms`, `mu`, `k`, `c`, `kt`, `road_profile`, `zeta`, `mass_ratio`, `recommended_mu`, `rms_body_acc`, `rms_tire_force`, `max_suspension_travel`, `iso2631_weighted_rms`.

## Usage

From the repository root, with `DATABASE_URL` set (dotenvy also loads a `.env` in the current working directory):

```bash
cargo run -p backend
```

There is no `Rocket.toml`. Rocket 0.5 listens on `127.0.0.1:8000` by default, which is the base URL hardcoded in `frontend/Index.html`.

Open `frontend/Index.html` for the analysis UI. Open `frontend/fusion_mode.html` for the fusion view. `frontend/landing.html` links to `login.html`. `frontend/Login.html` redirects to `index.html` on submit and does not call an auth API.

`POST /simulate` requires `travel_limit_mm` and positive quarter-car parameters inside the car bounds in `ValidationSchema` (sprung mass 150–2000 kg, unsprung 15–150 kg, and the spring, damper, and tyre limits in that struct), unless `is_sae_derived` is true.

```bash
curl -X POST http://localhost:8000/simulate -H "Content-Type: application/json" -d "{\"ms\":290.0,\"mu\":40.0,\"k\":22000.0,\"c\":1500.0,\"kt\":190000.0,\"travel_limit_mm\":120.0,\"road_profile\":{\"type\":\"Step\",\"height\":0.05}}"
```

Other analysis routes: `GET /`, `GET /validation-schema`, `GET /history`, `POST /frf`, `POST /sweep`, `POST /vehicle/params`, `POST /moto/params`, `POST /speed_sweep`, `POST /frf_compare`.

Fusion routes (`backend/src/fusion.rs`):

| Method and path | Behaviour |
| --- | --- |
| `POST /fusion/run` | Body is a `ScenarioSpec`. Invalid input returns 422 `{"error":"..."}`. |
| `GET /fusion/data/<name>` | `fusion_summary`, `comfort_predictions`, `envelope`, `semiactive_ranking`, `run_meta` |
| `GET /fusion/data/timeseries/<scenario_id>` | File `timeseries/<id>.json`. The id is checked against the scenario-id pattern. |
| `GET /fusion/scenarios` | Lists timeseries ids on disk. |

```bash
curl -X POST http://localhost:8000/fusion/run -H "Content-Type: application/json" -d "{\"road_class\":\"B\",\"speed_mps\":20.0,\"ms_kg\":440.0,\"c_nsm\":1800.0,\"dropout_pct\":5.0,\"seed\":0,\"duration_s\":20.0}"
```

Generate the fusion matrix. The scenario list is hardcoded in `fusion/src/bin/fusion_cli.rs` (3660 runs: road classes A–C, speeds 10/20/30 m/s, loads 300/440/580 kg, three damping presets, dropouts 0/5/20, train seeds 0–9, test seeds 100–104, plus an out-of-distribution class D set). Each scenario is 20 s. Timeseries JSON is written only when seed is 0, speed is 20 m/s, and sprung mass is 440 kg.

```bash
cargo run -p suspension_fusion --bin fusion_cli -- matrix --out out/
```

That writes `out/comfort_dataset.csv`, `out/fusion_summary.json`, `out/run_meta.json`, and `out/timeseries/`.

Mock dataset and training, from the repository root:

```bash
python ml/ml/make_mock_dataset.py --out out/comfort_dataset.csv
python ml/ml/train.py --in out/comfort_dataset.csv --out out/
```

`train.py` accepts `--mock`, which sets `meta.mock` and `meta.fixture` on the JSON. It writes `comfort_predictions.json`, `envelope.json`, `semiactive_ranking.json`, `predicted_vs_actual.png`, `residual_distribution.png`, `prediction_intervals.png`, `envelope_ood.png`, and `semiactive_ranking.png`.

With the API already running:

```bash
python check_runs.py
```

## Configuration

| Name | Where | Role |
| --- | --- | --- |
| `DATABASE_URL` | Process environment or `.env` in the working directory | Required Postgres URL for `backend` |
| `FUSION_OUT_DIR` | Process environment | Directory for fusion JSON. Default `out/` |
| `compose.yml` | Repo root | Postgres image, port 5432, user and password keys as written in that file |

Fusion sensor defaults (rate, sigma, bias, delay) are in `SensorConfig::defaults` in `fusion/src/config.rs`. Plant perturbation defaults are 10% spring, 5% tyre stiffness, rebound ratio 2.0. The Kalman gate constant written into `run_meta.json` is `gate_chi2_1dof: 6.63`.

ML ranking defaults in `ml/ml/semiactive.py`: dynamic load coefficient limit 0.33, travel limit 120 mm, unsprung mass 78 kg. The comfort model uses quantile gradient boosting at 0.05, 0.50, and 0.95 (`ml/ml/model.py`, `ALPHA = 0.1`).

`MatrixConfig` in `fusion/src/config.rs` can deserialize a TOML matrix. `fusion_cli` does not load a config file.

## Testing

```bash
cargo test --workspace
```

Rust tests cover `core`, `fusion` (plant, sensors, sync, filter, comfort, `run_scenario`), and the backend `/speed_sweep` and `/frf_compare` handlers. Those two backend tests build a Rocket instance that does not connect to Postgres.

Python tests live in `ml/ml/tests/test_pipeline.py` and import the `ml` package. Run them from the `ml/` directory (or with `ml/` on `PYTHONPATH`). The test module loads `ml/out/comfort_dataset.csv`.

```bash
cd ml
python -m pytest ml/tests/test_pipeline.py
```

## Roadmap / known limitations

- `frontend/Login.html` still has a comment to replace the submit handler with an auth endpoint. Submit only redirects to `index.html`.
- `frontend/src/main.rs` is a hello-world binary. The UI is the HTML files.
- `core` ISO 8608 class coefficients are four times the fusion/PRD values. Fusion passes its own coefficients into `generate_road_profile`. See `docs/ARCH_NOTES.md`.
- `core` simulations are fixed at 5 s. Fusion duration is the scenario field (5–60 s).
- The fusion CLI matrix is hardcoded. The TOML `MatrixConfig` type is unused by the binary.
- No SQL migration is in the repo. `/simulate` and `/history` fail until `simulations` exists.
- Docs describe a simulated-data proof of concept. Nothing in the code ingests a real vehicle log.
