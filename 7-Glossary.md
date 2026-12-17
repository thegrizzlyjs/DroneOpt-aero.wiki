# Glossary
Relevant source files
- [CHANGELOG.md](https://github.com/thegrizzlyjs/OFPMOPS/blob/dec7b80b/CHANGELOG.md?plain=1)
- [CONTRIBUTING.md](https://github.com/thegrizzlyjs/OFPMOPS/blob/dec7b80b/CONTRIBUTING.md?plain=1)
- [README.md](https://github.com/thegrizzlyjs/OFPMOPS/blob/dec7b80b/README.md?plain=1)
- [droneopt/cfd_runner.py](https://github.com/thegrizzlyjs/OFPMOPS/blob/dec7b80b/droneopt/cfd_runner.py)
- [droneopt/config.py](https://github.com/thegrizzlyjs/OFPMOPS/blob/dec7b80b/droneopt/config.py)
- [droneopt/desktop/workspaces.py](https://github.com/thegrizzlyjs/OFPMOPS/blob/dec7b80b/droneopt/desktop/workspaces.py)
- [droneopt/geometry_3d.py](https://github.com/thegrizzlyjs/OFPMOPS/blob/dec7b80b/droneopt/geometry_3d.py)

## Purpose and Scope

This wiki page serves as the exhaustive technical glossary for DroneOPT (`OFPMOPS`). It defines codebase-specific aerodynamic, structural, computational fluid dynamics (CFD), optimization, and Desktop Studio GUI domain terms, abbreviations, and concepts. Each entry is anchored directly to its implementing classes, functions, and source files to bridge natural language concepts with concrete code entities.

---

## 1. Aerodynamic & Geometric Terms

- **`WingDesign`**: The canonical dataclass representing decoded wing geometry, span, chord distributions, sweep angles, twist profiles, camber, reflex, and EDF spacing [droneopt/config.py184-195](https://github.com/thegrizzlyjs/OFPMOPS/blob/dec7b80b/droneopt/config.py#L184-L195)
- **`AirfoilProfile`**: A strictly typed dataclass defining sectional aerodynamic properties including camber, reflex, thickness ratio, maximum lift coefficient (`cl_max_section`), and laminar flow fraction [droneopt/config.py149-158](https://github.com/thegrizzlyjs/OFPMOPS/blob/dec7b80b/droneopt/config.py#L149-L158)
- **`Variable`**: Represents a single adjustable design variable exposed to the optimizer, defining stable JSON keys, human-readable labels, units, bounds (`lo`, `hi`), default values, and interface grouping [droneopt/config.py116-137](https://github.com/thegrizzlyjs/OFPMOPS/blob/dec7b80b/droneopt/config.py#L116-L137)
- **Static Margin ($SM$)**: The dimensionless distance between the center of gravity ($CG$) and the aerodynamic center ($AC$), expressed as a percentage of the mean aerodynamic chord ($\text{MAC}$). Target stability is maintained between 3% and 8% [README.md13](https://github.com/thegrizzlyjs/OFPMOPS/blob/dec7b80b/README.md?plain=1#L13-L13)
- **VLM (Vortex Lattice Method)**: Potential-flow aerodynamic solver leveraging AeroSandbox (`asb`) to compute lifting-line and surface pressure distributions, lift-to-drag ratios, and stability derivatives [README.md14](https://github.com/thegrizzlyjs/OFPMOPS/blob/dec7b80b/README.md?plain=1#L14-L14)

[Flowchart Diagram]

*Sources: [droneopt/config.py116-201](https://github.com/thegrizzlyjs/OFPMOPS/blob/dec7b80b/droneopt/config.py#L116-L201)[droneopt/geometry.py1-53](https://github.com/thegrizzlyjs/OFPMOPS/blob/dec7b80b/droneopt/geometry.py#L1-L53)*

---

## 2. Structural, Mass & Propulsion Terms

- **`MassBreakdown`**: The core structural computation engine that aggregates discrete component inventories (airframe, batteries, avionics, propulsion) to determine total mass, center of gravity ($X_{CG}, Z_{CG}$), and 3D mass moments of inertia ($I_{xx}, I_{yy}, I_{zz}, I_{xz}$) [README.md13](https://github.com/thegrizzlyjs/OFPMOPS/blob/dec7b80b/README.md?plain=1#L13-L13)
- **BatteryBay**: Geometric and mass alignment structure ensuring correct longitudinal balance and structural integration of high-density lithium power packs [README.md13](https://github.com/thegrizzlyjs/OFPMOPS/blob/dec7b80b/README.md?plain=1#L13-L13)
- **BEMT (Blade Element Momentum Theory)**: Advanced propeller aerodynamic modeling approach implemented in `bemt.py` to compute thrust, torque, and induced velocity distributions along twisted propeller blades [README.md15](https://github.com/thegrizzlyjs/OFPMOPS/blob/dec7b80b/README.md?plain=1#L15-L15)
- **Froude Propulsion Model**: Simplified momentum-based thrust and power estimation model retained for legacy project compatibility and rapid initial design evaluations [CHANGELOG.md11](https://github.com/thegrizzlyjs/OFPMOPS/blob/dec7b80b/CHANGELOG.md?plain=1#L11-L11)
- **EDF (Electric Ducted Fan) & Micro-Turbines**: High-speed ducted propulsion systems modeled via specialized thrust-power curves and constant-power functions [droneopt/config.py15](https://github.com/thegrizzlyjs/OFPMOPS/blob/dec7b80b/droneopt/config.py#L15-L15)

[Flowchart Diagram]

*Sources: [droneopt/config.py15](https://github.com/thegrizzlyjs/OFPMOPS/blob/dec7b80b/droneopt/config.py#L15-L15)[README.md13-15](https://github.com/thegrizzlyjs/OFPMOPS/blob/dec7b80b/README.md?plain=1#L13-L15)`

---

## 3. CFD, Meshing & Numerical Simulation Terms

- **Gmsh OpenCASCADE B-Rep**: Solid modeling and automated volumetric tetrahedral mesh generation engine wrapped securely via thread-safe session decorators [droneopt/geometry_3d.py76-144](https://github.com/thegrizzlyjs/OFPMOPS/blob/dec7b80b/droneopt/geometry_3d.py#L76-L144)
- **`SU2_CFD`**: High-fidelity RANS (Reynolds-Averaged Navier-Stokes) solver executing $k-\omega$ SST turbulence modeling for compressible and incompressible aerodynamic evaluations [README.md15](https://github.com/thegrizzlyjs/OFPMOPS/blob/dec7b80b/README.md?plain=1#L15-L15)
- **`MARKER_ACTDISK`**: SU2 boundary condition simulating propeller slipstreams and momentum injection across actuator disk zones [README.md15](https://github.com/thegrizzlyjs/OFPMOPS/blob/dec7b80b/README.md?plain=1#L15-L15)
- **Cauchy Convergence**: Numerical residual monitoring strategy used by `cfd_runner.py` to evaluate flow solution steady-state attainment.
- **Synthetic Fallback Mode (`generate_synthetic_cfd_vtu`)**: Graceful degradation mode that produces approximate VTU flow fields when external CFD solvers (`SU2` or MPI) are missing from the host environment [droneopt/geometry_3d.py56](https://github.com/thegrizzlyjs/OFPMOPS/blob/dec7b80b/droneopt/geometry_3d.py#L56-L56)

[Flowchart Diagram]

*Sources: [droneopt/geometry_3d.py76-186](https://github.com/thegrizzlyjs/OFPMOPS/blob/dec7b80b/droneopt/geometry_3d.py#L76-L186)[droneopt/cfd_runner.py1-62](https://github.com/thegrizzlyjs/OFPMOPS/blob/dec7b80b/droneopt/cfd_runner.py#L1-L62)*

---

## 4. Optimization, Evaluation & Service Layer Terms

- **NSGA-II (Non-dominated Sorting Genetic Algorithm II)**: Multi-objective evolutionary optimization engine that coordinates design evaluation vectors, genetic operators, and live Pareto front selection [README.md14](https://github.com/thegrizzlyjs/OFPMOPS/blob/dec7b80b/README.md?plain=1#L14-L14)
- **`evaluate_design`**: Central evaluation lifecycle function processing candidate geometric inputs through physics guardrails, mass checks, and aerodynamic polar computations [README.md14](https://github.com/thegrizzlyjs/OFPMOPS/blob/dec7b80b/README.md?plain=1#L14-L14)
- **`CONSTRAINT_NAMES`**: Vector of normalized inequality and equality constraint labels enforced during candidate screening and optimization [CHANGELOG.md7](https://github.com/thegrizzlyjs/OFPMOPS/blob/dec7b80b/CHANGELOG.md?plain=1#L7-L7)
- **`validation.py`**: Independent CLI validation module executing stand-alone aerodynamic polar sweeps and sensitivity analyses [README.md96](https://github.com/thegrizzlyjs/OFPMOPS/blob/dec7b80b/README.md?plain=1#L96-L96)
- **`droneopt/service.py`**: Central business service layer managing configuration states, detached background workers, CAD/CFD export bundling, and compliance report generation [README.md119](https://github.com/thegrizzlyjs/OFPMOPS/blob/dec7b80b/README.md?plain=1#L119-L119)

---

## 5. Desktop Studio GUI & Architecture Terms

- **`StudioWorkspaceManager`**: Central UI layout coordinator governing transitions between the four Blender-style Studio workspaces [README.md16](https://github.com/thegrizzlyjs/OFPMOPS/blob/dec7b80b/README.md?plain=1#L16-L16)
- **Workspaces**: The four primary interactive environments: *Modeling*, *Optimization*, *CFD Tunnel*, and *Export & Fab*[README.md17](https://github.com/thegrizzlyjs/OFPMOPS/blob/dec7b80b/README.md?plain=1#L17-L17)
- **Shading Modes**: Visual rendering pipeline states comprising *Wireframe*, *Solid Clay*, *X-Ray* (internal components and CG/AC markers), and *CFD Physics* ($C_p$, Mach, velocity fields) [README.md18](https://github.com/thegrizzlyjs/OFPMOPS/blob/dec7b80b/README.md?plain=1#L18-L18)
- **`WorkerRunnable`**: Asynchronous background thread execution wrapper preventing long-running solver, optimization, or CFD tasks from blocking the PySide6 main GUI event loop [droneopt/desktop/workspaces.py65](https://github.com/thegrizzlyjs/OFPMOPS/blob/dec7b80b/droneopt/desktop/workspaces.py#L65-L65)
- **Editors (`OutlinerEditor`, `PropertiesEditor`, `AnalyticsDrawer`, `TimelineEditor`)**: Specialized modular dockable widget panels for component hierarchy inspection, parameter editing, convergence graphing, and NSGA-II generation timeline playback [README.md125](https://github.com/thegrizzlyjs/OFPMOPS/blob/dec7b80b/README.md?plain=1#L125-L125)

[Flowchart Diagram]

*Sources: [droneopt/desktop/workspaces.py18-103](https://github.com/thegrizzlyjs/OFPMOPS/blob/dec7b80b/droneopt/desktop/workspaces.py#L18-L103)*