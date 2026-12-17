# Overview
Relevant source files
- [CHANGELOG.md](https://github.com/thegrizzlyjs/OFPMOPS/blob/dec7b80b/CHANGELOG.md?plain=1)
- [CONTRIBUTING.md](https://github.com/thegrizzlyjs/OFPMOPS/blob/dec7b80b/CONTRIBUTING.md?plain=1)
- [README.md](https://github.com/thegrizzlyjs/OFPMOPS/blob/dec7b80b/README.md?plain=1)
- [docs/images/cfd_tunnel.png](https://github.com/thegrizzlyjs/OFPMOPS/blob/dec7b80b/docs/images/cfd_tunnel.png)
- [docs/images/export_stl.png](https://github.com/thegrizzlyjs/OFPMOPS/blob/dec7b80b/docs/images/export_stl.png)
- [docs/images/optimization_pareto.png](https://github.com/thegrizzlyjs/OFPMOPS/blob/dec7b80b/docs/images/optimization_pareto.png)
- [docs/images/overview_studio.png](https://github.com/thegrizzlyjs/OFPMOPS/blob/dec7b80b/docs/images/overview_studio.png)
- [docs/images/xray_cg.png](https://github.com/thegrizzlyjs/OFPMOPS/blob/dec7b80b/docs/images/xray_cg.png)
- [droneopt/__main__.py](https://github.com/thegrizzlyjs/OFPMOPS/blob/dec7b80b/droneopt/__main__.py)
- [droneopt/resources.py](https://github.com/thegrizzlyjs/OFPMOPS/blob/dec7b80b/droneopt/resources.py)
- [droneopt/solvers_manager.py](https://github.com/thegrizzlyjs/OFPMOPS/blob/dec7b80b/droneopt/solvers_manager.py)
- [pyproject.toml](https://github.com/thegrizzlyjs/OFPMOPS/blob/dec7b80b/pyproject.toml)
- [run_desktop.py](https://github.com/thegrizzlyjs/OFPMOPS/blob/dec7b80b/run_desktop.py)

DroneOPT (OFPMOPS) is a comprehensive software tool engineered for the design, multi-objective aero-structural optimization, and CFD validation of flying-wing aircraft, featuring a native cross-platform desktop interface supporting macOS, Linux, and Windows [README.md1-3](https://github.com/thegrizzlyjs/OFPMOPS/blob/dec7b80b/README.md?plain=1#L1-L3) This page serves as a high-level introduction to the project architecture, its core mission, repository layout, and child documentation pages.

---

## 1.1 System Mission & Architecture

DroneOPT couples parametric geometry generation, Vortex Lattice Method (VLM) aerodynamics, structural mass breakdowns, and propulsion models with a parallelized genetic optimization engine (NSGA-II) [README.md12-15](https://github.com/thegrizzlyjs/OFPMOPS/blob/dec7b80b/README.md?plain=1#L12-L15) The system bridges high-level aerodynamic goals (such as lift-to-drag ratio, static margin stability, and range endurance) with concrete code entities in the repository.

[Flowchart Diagram]

Sources: [README.md10-21](https://github.com/thegrizzlyjs/OFPMOPS/blob/dec7b80b/README.md?plain=1#L10-L21)[droneopt/geometry.py1-50](https://github.com/thegrizzlyjs/OFPMOPS/blob/dec7b80b/droneopt/geometry.py#L1-L50)[droneopt/aero.py1-50](https://github.com/thegrizzlyjs/OFPMOPS/blob/dec7b80b/droneopt/aero.py#L1-L50)[droneopt/structure.py1-50](https://github.com/thegrizzlyjs/OFPMOPS/blob/dec7b80b/droneopt/structure.py#L1-L50)[droneopt/optimizer.py1-50](https://github.com/thegrizzlyjs/OFPMOPS/blob/dec7b80b/droneopt/optimizer.py#L1-L50)[droneopt/service.py1-50](https://github.com/thegrizzlyjs/OFPMOPS/blob/dec7b80b/droneopt/service.py#L1-L50)

---

## 1.2 Repository Layout & File Organization

The codebase is organized into a modular python package (`droneopt/`), accompanied by a test suite (`tests/`), standalone entry points, and packaging specifications [README.md103-128](https://github.com/thegrizzlyjs/OFPMOPS/blob/dec7b80b/README.md?plain=1#L103-L128)

[Flowchart Diagram]

Sources: [README.md103-128](https://github.com/thegrizzlyjs/OFPMOPS/blob/dec7b80b/README.md?plain=1#L103-L128)[run_desktop.py1-18](https://github.com/thegrizzlyjs/OFPMOPS/blob/dec7b80b/run_desktop.py#L1-L18)[droneopt/__main__.py1-9](https://github.com/thegrizzlyjs/OFPMOPS/blob/dec7b80b/droneopt/__main__.py#L1-L9)[pyproject.toml5-29](https://github.com/thegrizzlyjs/OFPMOPS/blob/dec7b80b/pyproject.toml#L5-L29)

---

## 1.3 Child Pages & Navigation

This parent page introduces high-level concepts. For deeper technical specifications, implementation details, and API references, refer to the following child pages:

- **[Getting Started & CLI Entrypoints](/thegrizzlyjs/OFPMOPS/1.1-getting-started-and-cli-entrypoints)** — Covers launching the native desktop application (`run_desktop.py`), invoking command-line interfaces (`droneopt/cli.py`, `droneopt/__main__.py`), utilizing built-in aircraft presets (`droneopt/presets.py`), and executing the offline `--self-test` diagnostic.
- **[Configuration & Domain Models](/thegrizzlyjs/OFPMOPS/1.2-configuration-and-domain-models)** — Provides a detailed reference for `JobConfig`, `Mission`, `WingDesign`, `Planform`, `MassBreakdown`, `FinConfig`, `TailConfig`, `PropulsionConfig`, smooth versus legacy parameterization modes, and strict dataclass validation.

Sources: [README.md69-98](https://github.com/thegrizzlyjs/OFPMOPS/blob/dec7b80b/README.md?plain=1#L69-L98)[run_desktop.py1-18](https://github.com/thegrizzlyjs/OFPMOPS/blob/dec7b80b/run_desktop.py#L1-L18)[droneopt/__main__.py1-9](https://github.com/thegrizzlyjs/OFPMOPS/blob/dec7b80b/droneopt/__main__.py#L1-L9)