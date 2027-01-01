# CLAUDE.md

Code of the motivating example of "From Instantaneous to Predictive Control: A More Intuitive and Tunable MPC Formulation for Robot Manipulators" (RA-L 2025): closed-loop MPC of a planar 3-DOF robot (one prismatic, two revolute joints) in Python with CasADi and fatrop (`fatropy.spectool`). The surface-following robot experiments of the paper are not here.

## Run
- `python paper_experiments.py`: Figs. 2a, 2b, 3, 4a, 5 as SVG in `figures/`, 20 GIFs in `animations/`.
- `additional_experiments.py`: exploratory (penalty on the error acceleration), needs LaTeX, saves nothing.

## Architecture
- `decay_mpc/environments/environment_3dof.py`: kinematics, reference, limits, animation.
- `decay_mpc/controllers/vanilla_mpc_controller.py`: objectives A (`lam=0`) and B.
- `decay_mpc/controllers/decay_based_mpc.py` / `decay_based_mpc_2.py`: objective C, directly and as B with structured weights (the paper script uses the second).
- `decay_mpc/utils/simulator.py`: Euler loop at 100 Hz, optional actuator lag of 15 1/s.

## Docker (replication)
`docker/Dockerfile.demo` pins CasADi 3.6.6 and fatrop v0.0.4 (fatrop's current main has no `fatropy`).

    docker build --build-arg JOBS=2 -f docker/Dockerfile.demo -t osrr/johanubbink__tuning_mpc:demo .
    docker run --init --rm --cpus=2 --memory=6g osrr/johanubbink__tuning_mpc:demo

`docker/demo/run_demo.py` runs the authors' script and checks the curves against `readme_figures/` and `paper_curves.json` (read from the paper PDF); `independent.py` is a separate numpy/quadprog implementation. The demo ends with FAIL (6/8): the curves match, but two criteria on the paper's wording are not met.
