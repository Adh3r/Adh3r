# Adam Ruiz Herrero

**B.Sc. in Aerospace Systems Engineering, EETAC – Universitat Politècnica de Catalunya (UPC), Spain**
Air Navigation specialisation · final-year courses · expected graduation 2027–28
I write simulation, estimation and optimisation software for aerospace problems, and I
validate it against theory and published benchmarks.

🎯 **Seeking an internship in GNC, radar, UAV or defense systems engineering.**
Full-time from **23 June 2027**, or part-time (20 h/week) in Barcelona from **mid-April 2027** · open to an industry Bachelor's thesis

📧 [adruizherrero@gmail.com](mailto:adruizherrero@gmail.com) · 💼 [LinkedIn](https://www.linkedin.com/in/adam-ruiz-herrero/) · 🗣️ Spanish (native) · Catalan (native, C1 certificate) · English (B2, C1 in progress)

## Projects

| Project | What it does | Evidence |
|---|---|---|
| 📡 [**pulsed-radar**](https://github.com/Adh3r/pulsed-radar) · MATLAB | Radar processing chain from echoes to detections: Barker-13 pulse compression, MTI, CA-CFAR, ROC | Detects a 0.1 m² target at 12.3 km that is invisible before compression; 49 tests against closed-form theory and Monte Carlo |
| 🛰️ [**gnss-matlab**](https://github.com/Adh3r/gnss-matlab) · MATLAB | GNSS from scratch: orbits from YUMA almanacs and TLEs, ECEF/WGS-84/NED, DOP, least-squares positioning | Fix converges in 5 iterations from ~13,000 km away; sky plot and DOP match gnssmissionplanning.com |
| 🚁 [**quadrotor-gnc**](https://github.com/Adh3r/quadrotor-gnc) · Python | Nonlinear quadrotor flight control: 6-DOF model with motor dynamics, cascaded PID tuned by loop shaping, LQR with integral action | Measured delay margin (29 ms) within 5 % of the frequency-domain prediction (28 ms); nonlinear step response on the linear design; tests in CI |
| 🧭 [**ins-eskf**](https://github.com/Adh3r/ins-eskf) · C++17 | GNSS-aided inertial navigation: 15-state error-state Kalman filter (Eigen) with strapdown mechanisation, χ² innovation gating and an optional ROS 2 node | Covariance consistent over 100 Monte Carlo runs (NEES 15.06 vs 15), including a 20 s GNSS outage; reproduces the quadrotor-gnc trajectory to 7 mm; 33 tests, sanitizers and ROS 2 build in CI |
| 🌀 [**lid-driven-cavity**](https://github.com/Adh3r/lid-driven-cavity) · Python | Navier–Stokes CFD solver: direct Newton solver for steady flow, Runge–Kutta for transients | Matches the spectral benchmark to 2 × 10⁻⁶; second-order accuracy measured on grids up to 513² |
| ✈️ [**atfm-gdp-lebl**](https://github.com/Adh3r/atfm-gdp-lebl) · Python | Air traffic flow management at Barcelona–El Prat: ground delay programs, optimal ground holding, rail substitution | Exact slot optimisation cuts the cost of delay by 23 % on a real traffic day; parameters traced to EUROCONTROL and ICAO sources; 90 tests |

Every repository runs its tests in CI on each commit and documents how its results were checked.
Most projects started as team coursework; partners are credited in each one.

**Bachelor's thesis (in preparation):** GNSS-free navigation by terrain-referenced correlation for a
fixed-wing VTOL UAV — radar altimeter + digital elevation model + IMU, comparing an error-state Kalman
filter with a particle filter, to be evaluated in ArduPilot SITL (QuadPlane).

## Toolbox

| Area | Topics |
|---|---|
| Radar and detection | pulse compression, matched filtering, CFAR, MTI, Swerling models, Neyman–Pearson, ROC |
| Navigation | GNSS orbits and time systems, coordinate frames, DOP, least squares, terrain-referenced navigation |
| Estimation and control | Kalman filter / error-state KF (ESKF), particle filter, loop shaping, cascaded PID, LQR/LQI, stability margins |
| Numerical methods | finite differences, Newton's method with sparse Jacobians, Runge–Kutta, verification and validation, grid convergence |
| Optimisation and ATM | assignment problems, integer programming, queueing (Newell curves), ATFM regulations, cost of delay |
| Software | C++17 (Eigen, CMake, GoogleTest, sanitizers), ROS 2, Python (NumPy, SciPy, pandas, pytest, ruff), MATLAB (`matlab.unittest`), Git, GitHub Actions |

## How I work

- **Verified, not just plotted.** Each model is checked against a closed form, a Monte Carlo
  run, a published benchmark or an independent tool, and those checks run automatically.
- **Honest about errors.** When I revise a project I document what was wrong and how much it
  changed the results (see the revision notes in `lid-driven-cavity` and `atfm-gdp-lebl`).
- **Reproducible.** Modular code, fixed seeds, and scripts that regenerate every figure.
