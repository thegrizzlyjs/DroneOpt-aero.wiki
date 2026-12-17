# Optimization, Evaluation & Service Layer
Relevant source files
- [droneopt/evaluate.py](https://github.com/thegrizzlyjs/OFPMOPS/blob/dec7b80b/droneopt/evaluate.py)
- [droneopt/optimizer.py](https://github.com/thegrizzlyjs/OFPMOPS/blob/dec7b80b/droneopt/optimizer.py)
- [droneopt/service.py](https://github.com/thegrizzlyjs/OFPMOPS/blob/dec7b80b/droneopt/service.py)

## Purpose & Scope

This page provides a high-level overview of how candidate flying-wing designs are validated against strict physical guardrails, optimized via the NSGA-II multi-objective algorithm, ranked on Pareto fronts, and coordinated through a central service layer. The service layer decouples numerical calculations, aerodynamic evaluations, mass-balance accounting, and file-system run orchestration from the desktop user interface.

For full technical details, consult the respective child pages:

- [Design Evaluation, Constraints & Independent Validation](/thegrizzlyjs/OFPMOPS/3.1-design-evaluation-constraints-and-independent-validation)
- [NSGA-II Multi-Objective Optimization & Pareto Selection](/thegrizzlyjs/OFPMOPS/3.2-nsga-ii-multi-objective-optimization-and-pareto-selection)
- [Service Layer Orchestrator](/thegrizzlyjs/OFPMOPS/3.3-service-layer-orchestrator)

Sources: [droneopt/service.py1-6](https://github.com/thegrizzlyjs/OFPMOPS/blob/dec7b80b/droneopt/service.py#L1-L6)[droneopt/evaluate.py1-5](https://github.com/thegrizzlyjs/OFPMOPS/blob/dec7b80b/droneopt/evaluate.py#L1-L5)[droneopt/optimizer.py1-5](https://github.com/thegrizzlyjs/OFPMOPS/blob/dec7b80b/droneopt/optimizer.py#L1-L5)

---

## 3.1. Design Evaluation, Constraints & Independent Validation

Candidate designs are processed by an evaluation pipeline that computes structural mass convergence, aerodynamic performance via Vortex Lattice Method (VLM) trim solvers, propulsion matching, and physical constraint violations. The core evaluation routine `evaluate_design`[droneopt/evaluate.py1-110](https://github.com/thegrizzlyjs/OFPMOPS/blob/dec7b80b/droneopt/evaluate.py#L1-L110) handles metric aggregation and penalizes infeasible configurations. Guardrails are monitored via normalized constraint vectors defined by `CONSTRAINT_NAMES`[droneopt/evaluate.py36-51](https://github.com/thegrizzlyjs/OFPMOPS/blob/dec7b80b/droneopt/evaluate.py#L36-L51) covering static margins, center-of-gravity envelopes, stall margins, and structural limits.

Independent validation and sensitivity analysis are handled externally to verify the primary VLM predictions against high-fidelity aero-structural assumptions.

[Flowchart Diagram]

*Figure 1: Design Evaluation and Constraint Pipeline Architecture*

Sources: [droneopt/evaluate.py1-110](https://github.com/thegrizzlyjs/OFPMOPS/blob/dec7b80b/droneopt/evaluate.py#L1-L110)[droneopt/structure.py34-35](https://github.com/thegrizzlyjs/OFPMOPS/blob/dec7b80b/droneopt/structure.py#L34-L35)

For details, see [Design Evaluation, Constraints & Independent Validation](/thegrizzlyjs/OFPMOPS/3.1-design-evaluation-constraints-and-independent-validation).

---

## 3.2. NSGA-II Multi-Objective Optimization & Pareto Selection

Multi-objective optimization is driven by the NSGA-II engine implemented in `droneopt/optimizer.py`[droneopt/optimizer.py1-151](https://github.com/thegrizzlyjs/OFPMOPS/blob/dec7b80b/droneopt/optimizer.py#L1-L151) It operates on parallelized worker pools initialized via `_init_worker`[droneopt/optimizer.py50-61](https://github.com/thegrizzlyjs/OFPMOPS/blob/dec7b80b/droneopt/optimizer.py#L50-L61) to execute batch design evaluations. Headless optimization runs are managed through background workers (`run.py`), while post-processing selection modules (`selection.py`) execute Pareto front ranking, hybrid VLM+CFD filtering, and aerodynamic calibration (`calibration.py`).

[Flowchart Diagram]

*Figure 2: NSGA-II Optimization and Pareto Selection Architecture*

Sources: [droneopt/optimizer.py1-175](https://github.com/thegrizzlyjs/OFPMOPS/blob/dec7b80b/droneopt/optimizer.py#L1-L175)[droneopt/selection.py102-113](https://github.com/thegrizzlyjs/OFPMOPS/blob/dec7b80b/droneopt/selection.py#L102-L113)

For details, see [NSGA-II Multi-Objective Optimization & Pareto Selection](/thegrizzlyjs/OFPMOPS/3.2-nsga-ii-multi-objective-optimization-and-pareto-selection).

---

## 3.3. Service Layer Orchestrator

The central service layer (`droneopt/service.py`) coordinates configuration management, hardware inventory mapping, detached optimization run launching, compromise analysis, CAD/CFD export bundling, cancellation tokens, and homologation report generation [droneopt/service.py1-198](https://github.com/thegrizzlyjs/OFPMOPS/blob/dec7b80b/droneopt/service.py#L1-L198) It exposes high-level functions like `import_job_config_bytes`[droneopt/service.py147-149](https://github.com/thegrizzlyjs/OFPMOPS/blob/dec7b80b/droneopt/service.py#L147-L149) and bounds editors (`bounds_table_rows`[droneopt/service.py152-158](https://github.com/thegrizzlyjs/OFPMOPS/blob/dec7b80b/droneopt/service.py#L152-L158)), keeping backend execution decoupled from GUI components.

[Flowchart Diagram]

*Figure 3: Service Layer Orchestration Architecture*

Sources: [droneopt/service.py1-198](https://github.com/thegrizzlyjs/OFPMOPS/blob/dec7b80b/droneopt/service.py#L1-L198)[droneopt/config.py53-66](https://github.com/thegrizzlyjs/OFPMOPS/blob/dec7b80b/droneopt/config.py#L53-L66)

For details, see [Service Layer Orchestrator](/thegrizzlyjs/OFPMOPS/3.3-service-layer-orchestrator).