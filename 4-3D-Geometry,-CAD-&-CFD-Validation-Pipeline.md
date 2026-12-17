# 3D Geometry, CAD & CFD Validation Pipeline
Relevant source files
- [droneopt/cfd_runner.py](https://github.com/thegrizzlyjs/OFPMOPS/blob/dec7b80b/droneopt/cfd_runner.py)
- [droneopt/cfd_su2_mesh.py](https://github.com/thegrizzlyjs/OFPMOPS/blob/dec7b80b/droneopt/cfd_su2_mesh.py)
- [droneopt/geometry_3d.py](https://github.com/thegrizzlyjs/OFPMOPS/blob/dec7b80b/droneopt/geometry_3d.py)
- [tests/test_cfd_mpi_and_propulsion_bc.py](https://github.com/thegrizzlyjs/OFPMOPS/blob/dec7b80b/tests/test_cfd_mpi_and_propulsion_bc.py)
- [tests/test_e2e_swarm_integration.py](https://github.com/thegrizzlyjs/OFPMOPS/blob/dec7b80b/tests/test_e2e_swarm_integration.py)

The 3D Geometry, CAD & CFD Validation Pipeline bridges parametric conceptual designs with physical manufacturing formats and high-fidelity computational fluid dynamics. It transforms lightweight aerodynamic planforms [droneopt/geometry_3d.py1-53](https://github.com/thegrizzlyjs/OFPMOPS/blob/dec7b80b/droneopt/geometry_3d.py#L1-L53) and propulsion configurations [droneopt/cfd_runner.py30-40](https://github.com/thegrizzlyjs/OFPMOPS/blob/dec7b80b/droneopt/cfd_runner.py#L30-L40) into watertight 3D solid models, boundary-fitted surface and volume meshes, standardized CAD exports (STL/STEP), and automated RANS CFD solver runs [droneopt/cfd_runner.py1-25](https://github.com/thegrizzlyjs/OFPMOPS/blob/dec7b80b/droneopt/cfd_runner.py#L1-L25)

---

## 4.1. 3D Geometry Reconstruction, Meshing & CAD Export

The geometric reconstruction engine (`droneopt/geometry_3d.py`) processes canonical aircraft descriptions—including wings, winglets, twin or single vertical fins, tail cones, and propulsion nacelles—into boundary representation (B-Rep) solid models using OpenCASCADE via Gmsh [droneopt/geometry_3d.py1-53](https://github.com/thegrizzlyjs/OFPMOPS/blob/dec7b80b/droneopt/geometry_3d.py#L1-L53) To ensure thread safety across asynchronous optimization workers and GUI background tasks, Gmsh sessions are strictly serialized using reentrant locks (`_GMSH_LOCK`) and interpreter-level cleanup handlers (`_finalize_gmsh_at_exit`) [droneopt/geometry_3d.py76-110](https://github.com/thegrizzlyjs/OFPMOPS/blob/dec7b80b/droneopt/geometry_3d.py#L76-L110)

Key capabilities include watertight surface STL generation with trailing-edge thickness enforcement (`DEFAULT_MIN_TE_THICKNESS`), native STEP CAD assembly exports, and 3D tetrahedral volume meshing with automated algorithm fallback (`_generate_3d_tetrahedral_mesh_with_fallback`) [droneopt/geometry_3d.py70-187](https://github.com/thegrizzlyjs/OFPMOPS/blob/dec7b80b/droneopt/geometry_3d.py#L70-L187) Ingested meshes and volumetric fields are cleaned and processed using PyVista `PolyData` structures (`_read_polydata_clean`) supporting headless and GPU-accelerated rendering backends [droneopt/geometry_3d.py60-68](https://github.com/thegrizzlyjs/OFPMOPS/blob/dec7b80b/droneopt/geometry_3d.py#L60-L68)

[Flowchart Diagram]

*Figure 4.1: 3D geometry reconstruction and meshing flow through `droneopt/geometry_3d.py`.*

Sources: `droneopt/geometry_3d.py:1-203`

For detailed information on B-Rep modeling, thread-lock safety, and PyVista backends, see the child page: [3D Geometry Reconstruction, Meshing & CAD Export](/thegrizzlyjs/OFPMOPS/4.1-3d-geometry-reconstruction-meshing-and-cad-export).

---

## 4.2. SU2 & OpenFOAM CFD Runner & Meshing

The CFD orchestration pipeline (`droneopt/cfd_runner.py`, `droneopt/cfd_su2_mesh.py`) automates high-fidelity RANS $k-\omega$ SST simulations [droneopt/cfd_runner.py1-25](https://github.com/thegrizzlyjs/OFPMOPS/blob/dec7b80b/droneopt/cfd_runner.py#L1-L25) It prepares complete simulation directories, generates boundary configuration files, and manages execution across native SU2, OpenFOAM Docker containers, WSL2 environments, or fallback surrogate models [droneopt/cfd_runner.py59-62](https://github.com/thegrizzlyjs/OFPMOPS/blob/dec7b80b/droneopt/cfd_runner.py#L59-L62)

Propulsion integration is handled natively through actuator disk boundary conditions (`compute_actuator_disk_pressure_jump`) for electric pushers and inlet/exhaust total condition boundaries (`compute_jet_boundary_conditions`) for EDFs and micro-turbines [droneopt/cfd_su2_mesh.py1-189](https://github.com/thegrizzlyjs/OFPMOPS/blob/dec7b80b/droneopt/cfd_su2_mesh.py#L1-L189) Convergence monitoring relies on Cauchy criteria (`cauchy_elems`, `cauchy_eps`), automated MPI core allocation (`allocate_cfd_cpu_cores`), and bidirectional marker reconciliation (`validate_su2_cfg_markers`) to prevent solver initialization failures [tests/test_cfd_mpi_and_propulsion_bc.py1-189](https://github.com/thegrizzlyjs/OFPMOPS/blob/dec7b80b/tests/test_cfd_mpi_and_propulsion_bc.py#L1-L189)

[Flowchart Diagram]

*Figure 4.2: CFD case preparation, marker reconciliation, and solver execution lifecycle.*

Sources: `droneopt/cfd_runner.py:1-190`, `droneopt/cfd_su2_mesh.py:1-189`, `tests/test_cfd_mpi_and_propulsion_bc.py:1-189`

For detailed coverage of case setup, propulsion boundary conditions, Cauchy convergence, and solver backends, see the child page: [SU2 & OpenFOAM CFD Runner & Meshing](/thegrizzlyjs/OFPMOPS/4.2-su2-and-openfoam-cfd-runner-and-meshing).