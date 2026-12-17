# Aerodynamics, Propulsion & Structural Physics
Relevant source files
- [droneopt/aero.py](https://github.com/thegrizzlyjs/OFPMOPS/blob/dec7b80b/droneopt/aero.py)
- [droneopt/evaluate.py](https://github.com/thegrizzlyjs/OFPMOPS/blob/dec7b80b/droneopt/evaluate.py)
- [droneopt/geometry.py](https://github.com/thegrizzlyjs/OFPMOPS/blob/dec7b80b/droneopt/geometry.py)
- [droneopt/selection.py](https://github.com/thegrizzlyjs/OFPMOPS/blob/dec7b80b/droneopt/selection.py)
- [droneopt/structure.py](https://github.com/thegrizzlyjs/OFPMOPS/blob/dec7b80b/droneopt/structure.py)
- [tests/test_fins_config_structure.py](https://github.com/thegrizzlyjs/OFPMOPS/blob/dec7b80b/tests/test_fins_config_structure.py)
- [tests/test_propeller_config_structure.py](https://github.com/thegrizzlyjs/OFPMOPS/blob/dec7b80b/tests/test_propeller_config_structure.py)
- [tests/test_selection_cfd.py](https://github.com/thegrizzlyjs/OFPMOPS/blob/dec7b80b/tests/test_selection_cfd.py)

The core physical modeling engines of DroneOPT combine lifting-line and vortex lattice method (VLM) aerodynamics, Euler-Bernoulli structural beam sizing, discrete hardware mass inventories, and propulsion models (Froude momentum, Blade Element Momentum Theory, EDFs, and micro-turbines) to evaluate candidate flying-wing designs [droneopt/aero.py1-24](https://github.com/thegrizzlyjs/OFPMOPS/blob/dec7b80b/droneopt/aero.py#L1-L24)[droneopt/structure.py1-34](https://github.com/thegrizzlyjs/OFPMOPS/blob/dec7b80b/droneopt/structure.py#L1-L34)[droneopt/evaluate.py1-35](https://github.com/thegrizzlyjs/OFPMOPS/blob/dec7b80b/droneopt/evaluate.py#L1-L35) These engines form the underlying physics layer invoked during design optimization and validation [droneopt/evaluate.py1-18](https://github.com/thegrizzlyjs/OFPMOPS/blob/dec7b80b/droneopt/evaluate.py#L1-L18)

For deep technical details, refer to the child pages:

- [Parametric Wing Geometry, VLM Aerodynamics & I/O](/thegrizzlyjs/OFPMOPS/2.1-parametric-wing-geometry-vlm-aerodynamics-and-io)
- [Mass Breakdown, Balance & Structural Sizing](/thegrizzlyjs/OFPMOPS/2.2-mass-breakdown-balance-and-structural-sizing)
- [Propulsion Models (BEMT, Froude, EDF & Micro-Turbines)](/thegrizzlyjs/OFPMOPS/2.3-propulsion-models-(bemt-froude-edf-and-micro-turbines))

[Flowchart Diagram]

Sources: [droneopt/geometry.py1-24](https://github.com/thegrizzlyjs/OFPMOPS/blob/dec7b80b/droneopt/geometry.py#L1-L24)[droneopt/structure.py1-34](https://github.com/thegrizzlyjs/OFPMOPS/blob/dec7b80b/droneopt/structure.py#L1-L34)[droneopt/aero.py1-28](https://github.com/thegrizzlyjs/OFPMOPS/blob/dec7b80b/droneopt/aero.py#L1-L28)[droneopt/bemt.py1-20](https://github.com/thegrizzlyjs/OFPMOPS/blob/dec7b80b/droneopt/bemt.py#L1-L20)

---

## 2.1. Parametric Wing Geometry, VLM Aerodynamics & I/O

The aerodynamic and geometric pipeline constructs 3D wing planforms, computes strip-integrated zero-lift drag ($CD_0$), skin friction, and executes AeroSandbox VLM trimming [droneopt/aero.py1-28](https://github.com/thegrizzlyjs/OFPMOPS/blob/dec7b80b/droneopt/aero.py#L1-L28)[droneopt/geometry.py1-24](https://github.com/thegrizzlyjs/OFPMOPS/blob/dec7b80b/droneopt/geometry.py#L1-L24) It also supports airfoil profile generation and multi-format configuration file parsing.

For comprehensive documentation on parametric wing construction, AeroSandbox VLM integration, stability derivatives, and datasheet importers, see [Parametric Wing Geometry, VLM Aerodynamics & I/O](/thegrizzlyjs/OFPMOPS/2.1-parametric-wing-geometry-vlm-aerodynamics-and-io).

Sources: [droneopt/geometry.py1-24](https://github.com/thegrizzlyjs/OFPMOPS/blob/dec7b80b/droneopt/geometry.py#L1-L24)[droneopt/aero.py1-28](https://github.com/thegrizzlyjs/OFPMOPS/blob/dec7b80b/droneopt/aero.py#L1-L28)

---

## 2.2. Mass Breakdown, Balance & Structural Sizing

Structural modeling balances aircraft total mass against wing structural convergence through fixed-point iteration [droneopt/structure.py61-176](https://github.com/thegrizzlyjs/OFPMOPS/blob/dec7b80b/droneopt/structure.py#L61-L176) Skin, spar caps, webs, and miscellaneous masses are computed alongside bending stress, Euler-Bernoulli tip deflections, and 3D inertia tensors ($I_{xx}$, $I_{yy}$, $I_{zz}$, $I_{xz}$) [droneopt/structure.py61-146](https://github.com/thegrizzlyjs/OFPMOPS/blob/dec7b80b/droneopt/structure.py#L61-L146)

For detailed equations on bending moment integration, spar sizing rules, and battery bay center-of-gravity alignment, see [Mass Breakdown, Balance & Structural Sizing](/thegrizzlyjs/OFPMOPS/2.2-mass-breakdown-balance-and-structural-sizing).

[Flowchart Diagram]

Sources: [droneopt/structure.py61-146](https://github.com/thegrizzlyjs/OFPMOPS/blob/dec7b80b/droneopt/structure.py#L61-L146)[droneopt/structure.py148-176](https://github.com/thegrizzlyjs/OFPMOPS/blob/dec7b80b/droneopt/structure.py#L148-L176)

---

## 2.3. Propulsion Models (BEMT, Froude, EDF & Micro-Turbines)

Propulsion modeling supports multiple operating architectures including electric pushers via Froude momentum theory and Blade Element Momentum Theory (`bemt.py`), Electronic Ducted Fans (EDFs), and micro-turbines [droneopt/evaluate.py118-154](https://github.com/thegrizzlyjs/OFPMOPS/blob/dec7b80b/droneopt/evaluate.py#L118-L154)[droneopt/bemt.py1-20](https://github.com/thegrizzlyjs/OFPMOPS/blob/dec7b80b/droneopt/bemt.py#L1-L20) Geometric clearances, such as rear propeller trailing-edge spacing and ground clearance, are strictly validated prior to evaluation [droneopt/evaluate.py118-154](https://github.com/thegrizzlyjs/OFPMOPS/blob/dec7b80b/droneopt/evaluate.py#L118-L154)

For in-depth coverage of BEMT iteration loops, thrust/torque distributions, and TSFC calculations, see [Propulsion Models (BEMT, Froude, EDF & Micro-Turbines)](/thegrizzlyjs/OFPMOPS/2.3-propulsion-models-(bemt-froude-edf-and-micro-turbines)).

Sources: [droneopt/evaluate.py118-154](https://github.com/thegrizzlyjs/OFPMOPS/blob/dec7b80b/droneopt/evaluate.py#L118-L154)[droneopt/bemt.py1-20](https://github.com/thegrizzlyjs/OFPMOPS/blob/dec7b80b/droneopt/bemt.py#L1-L20)