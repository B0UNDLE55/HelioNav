# HelioNav

An open-source, zero-cost AI trajectory planning and space-debris avoidance navigation agent designed to chart optimal interplanetary flight courses to major solar system destinations (planets and moons).

## Overview
Spacecraft traveling through Earth orbit and interplanetary space face risks from orbital debris, asteroids, and small bodies. **HelioNav** combines open orbital mechanics libraries, public astronomical ephemeris data, and AI optimization/reinforcement learning to compute fuel-efficient flight paths while avoiding known hazards.

## Project Goals
- **Interplanetary Pathfinding:** Calculate transfer orbits and multi-body trajectories between planets and moons (e.g., Earth-to-Mars transfers and gravity-assist routes).
- **Hazard & Debris Awareness:** Integrate tracking feeds for orbital debris and small solar system bodies to identify collision risks along planned trajectories.
- **AI Optimization:** Train an agent (via Reinforcement Learning or optimization algorithms) to minimize propellant usage ($\Delta v$) and travel time while maintaining safe clearance from hazards.

## Tech Stack & Open Data Sources (100% Free)
- **Core Python & Numerics:** Python 3, `NumPy`, `Matplotlib`
- **Astrodynamics & Orbital Mechanics:**
  - `hapsira` / `poliastro` — interactive orbital propagation and Lambert problem solvers
  - `PyKEP` — interplanetary trajectory optimization and gravity-assist modeling
  - `SpiceyPy` — Python wrapper for NASA's SPICE toolkit
- **AI & Optimization:** `Scikit-Learn`, `PyTorch`
- **Public Data Feeds:**
  - **NASA JPL Horizons / NAIF SPICE Kernels** — planetary and lunar ephemeris data
  - **Minor Planet Center (MPC) & CelesTrak** — asteroid, small-body, and orbital debris tracking data

## Repository Structure
```text
HelioNav/
├── src/                # Core simulation, orbital mechanics, and agent scripts
│   └── hello_orbit.py  # Initial state-vector & NumPy sanity-check script
├── data/               # Local data directory (ignored by Git for large/raw files)
├── .gitignore          # Excludes virtual environments, cache, and raw datasets
└── README.md           # Project overview and roadmap
