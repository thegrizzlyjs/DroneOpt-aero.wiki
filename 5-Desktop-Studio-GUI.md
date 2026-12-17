# Desktop Studio GUI
Relevant source files
- [droneopt/desktop/__init__.py](https://github.com/thegrizzlyjs/OFPMOPS/blob/dec7b80b/droneopt/desktop/__init__.py)
- [droneopt/desktop/main_window.py](https://github.com/thegrizzlyjs/OFPMOPS/blob/dec7b80b/droneopt/desktop/main_window.py)
- [droneopt/desktop/offscreen.py](https://github.com/thegrizzlyjs/OFPMOPS/blob/dec7b80b/droneopt/desktop/offscreen.py)
- [droneopt/desktop/smoke.py](https://github.com/thegrizzlyjs/OFPMOPS/blob/dec7b80b/droneopt/desktop/smoke.py)
- [droneopt/desktop/tabs/export_tab.py](https://github.com/thegrizzlyjs/OFPMOPS/blob/dec7b80b/droneopt/desktop/tabs/export_tab.py)
- [droneopt/desktop/tabs/optimizer_tab.py](https://github.com/thegrizzlyjs/OFPMOPS/blob/dec7b80b/droneopt/desktop/tabs/optimizer_tab.py)
- [droneopt/desktop/tabs/pareto_cfd_tab.py](https://github.com/thegrizzlyjs/OFPMOPS/blob/dec7b80b/droneopt/desktop/tabs/pareto_cfd_tab.py)
- [droneopt/desktop/tabs/postproc_3d_tab.py](https://github.com/thegrizzlyjs/OFPMOPS/blob/dec7b80b/droneopt/desktop/tabs/postproc_3d_tab.py)
- [droneopt/desktop/tabs/project_tab.py](https://github.com/thegrizzlyjs/OFPMOPS/blob/dec7b80b/droneopt/desktop/tabs/project_tab.py)
- [droneopt/desktop/viewport_3d.py](https://github.com/thegrizzlyjs/OFPMOPS/blob/dec7b80b/droneopt/desktop/viewport_3d.py)
- [droneopt/desktop/workspaces.py](https://github.com/thegrizzlyjs/OFPMOPS/blob/dec7b80b/droneopt/desktop/workspaces.py)

The Desktop Studio GUI provides a native, cross-platform graphical environment built on PySide6, PyVistaQt, and PyQtGraph [droneopt/desktop/**init**.py:1-2]. It unifies aerodynamic design, multi-objective optimization, CFD batch auditing, and CAD/fabrication export into an integrated engineering station.

---

## Architectural Overview & Four Workspaces

The studio interface is organized around four primary Studio workspaces: **Modeling**, **Optimization**, **CFD Tunnel**, and **Export & Fab** [droneopt/desktop/workspaces.py:102-103]. Each workspace adapts the layout ratios and visible toolbars to suit specific engineering tasks, ranging from real-time parametric wing manipulation to large-scale parallel CFD auditing.

[Flowchart Diagram]

*Sources: [droneopt/desktop/workspaces.py102-109](https://github.com/thegrizzlyjs/OFPMOPS/blob/dec7b80b/droneopt/desktop/workspaces.py#L102-L109)[droneopt/desktop/main_window.py40-44](https://github.com/thegrizzlyjs/OFPMOPS/blob/dec7b80b/droneopt/desktop/main_window.py#L40-L44)[droneopt/desktop/viewport_3d.py1-35](https://github.com/thegrizzlyjs/OFPMOPS/blob/dec7b80b/droneopt/desktop/viewport_3d.py#L1-L35)*

---

## Workspace Orchestration, Workers & System Telemetry

The application coordinates layout states, dynamic panel docking, and asynchronous background worker execution through `StudioWorkspaceManager` and `WorkspaceTopBar` [droneopt/desktop/workspaces.py:1-109]. To prevent UI blocking during heavy computations like NSGA-II runs or CFD batch sweeps, tasks execute inside non-blocking thread pool runables (`WorkerRunnable`) [droneopt/desktop/workspaces.py:65]. Additionally, live system telemetry is captured via `SystemTelemetrySampler`, monitoring host CPU utilization and resident memory across platforms.

For detailed information on panel hosting, detached windows, asynchronous pipelines, and state persistence, see [Workspace Orchestration, Workers & System Telemetry](/thegrizzlyjs/OFPMOPS/5.1-workspace-orchestration-workers-and-system-telemetry).

*Sources: [droneopt/desktop/workspaces.py1-109](https://github.com/thegrizzlyjs/OFPMOPS/blob/dec7b80b/droneopt/desktop/workspaces.py#L1-L109)*

---

## 3D Studio Viewport, Editors & Custom Widgets

The 3D interactive viewport (`AerodynamicViewport3D`) leverages PyVistaQt to render real-time geometry meshes, pressure coefficient contours ($C_p$), streamline traces, and cutting planes [droneopt/desktop/viewport_3d.py:1-35]. Surrounding the viewport are specialized dockable editors such as the `OutlinerEditor`, `PropertiesEditor`, `AnalyticsDrawer`, and `TimelineEditor` [droneopt/desktop/workspaces.py:53-61]. Custom graphical widgets—including HUD overlays, pie menus, and responsive drag sliders—provide fluid interaction under Studio theme styles.

[Flowchart Diagram]

*Sources: [droneopt/desktop/viewport_3d.py1-35](https://github.com/thegrizzlyjs/OFPMOPS/blob/dec7b80b/droneopt/desktop/viewport_3d.py#L1-L35)[droneopt/desktop/workspaces.py53-61](https://github.com/thegrizzlyjs/OFPMOPS/blob/dec7b80b/droneopt/desktop/workspaces.py#L53-L61)*

For detailed information on viewport shaders, custom tooling widgets, and theme styling, see [3D Studio Viewport, Editors & Custom Widgets](/thegrizzlyjs/OFPMOPS/5.2-3d-studio-viewport-editors-and-custom-widgets).

---

## Main Window & Feature Tabs

The main application window (`DroneOptMainWindow`) hosts a tabbed workspace structure comprising five distinct feature tabs: `ProjectTab`, `OptimizerTab`, `ParetoCfdTab`, `PostProc3DTab`, and `ExportTab` [droneopt/desktop/main_window.py:40-42]. Each tab encapsulates a specific phase of the design workflow, ranging from aircraft parameter configuration and genetic optimization control to Pareto front exploration and CAD/CFD package export.

For detailed architecture descriptions of the main window, offscreen rendering helpers, and solver setup dialogs, see [Main Window & Feature Tabs](/thegrizzlyjs/OFPMOPS/5.3-main-window-and-feature-tabs).

*Sources: [droneopt/desktop/main_window.py1-55](https://github.com/thegrizzlyjs/OFPMOPS/blob/dec7b80b/droneopt/desktop/main_window.py#L1-L55)[droneopt/desktop/tabs/project_tab.py89-94](https://github.com/thegrizzlyjs/OFPMOPS/blob/dec7b80b/droneopt/desktop/tabs/project_tab.py#L89-L94)*