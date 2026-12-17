# Testing, CI/CD & Packaging
Relevant source files
- [.github/workflows/ci.yml](https://github.com/thegrizzlyjs/OFPMOPS/blob/dec7b80b/.github/workflows/ci.yml)
- [.github/workflows/release.yml](https://github.com/thegrizzlyjs/OFPMOPS/blob/dec7b80b/.github/workflows/release.yml)
- [droneopt/selftest.py](https://github.com/thegrizzlyjs/OFPMOPS/blob/dec7b80b/droneopt/selftest.py)
- [packaging/build_onefile.py](https://github.com/thegrizzlyjs/OFPMOPS/blob/dec7b80b/packaging/build_onefile.py)
- [tests/test_desktop_tabs.py](https://github.com/thegrizzlyjs/OFPMOPS/blob/dec7b80b/tests/test_desktop_tabs.py)
- [tests/test_packaging_and_selftest.py](https://github.com/thegrizzlyjs/OFPMOPS/blob/dec7b80b/tests/test_packaging_and_selftest.py)

## Purpose and Scope

This parent page provides an overview of the automated testing frameworks, headless graphics verification procedures, static analysis checks, and cross-platform PyInstaller binary distribution pipelines implemented in DroneOPT (OFPMOPS). The codebase enforces strict test coverage, headless execution for offscreen 3D rendering (`PyVista`/`VTK`/`Qt`), type safety via `mypy`, linting via `ruff`, and automated single-file packaging across Linux, Windows, and macOS.

For deep technical details, see the child pages:

- [Test Suite, Headless Verification & Static Analysis](/thegrizzlyjs/OFPMOPS/6.1-test-suite-headless-verification-and-static-analysis)
- [PyInstaller Packaging & Automated Releases](/thegrizzlyjs/OFPMOPS/6.2-pyinstaller-packaging-and-automated-releases)

---

## 6.1 Test Suite, Headless Verification & Static Analysis

The automated testing framework relies on `pytest` and `pytest-qt` to validate both headless computational physics models and interactive PySide6 Studio workspaces. Continuous Integration (CI) workflows execute across multiple operating systems with headless display environments (`xvfb-run` on Linux and `pyvista/setup-headless-display-action` on Windows/macOS) as configured in [.github/workflows/ci.yml1-62](https://github.com/thegrizzlyjs/OFPMOPS/blob/dec7b80b/.github/workflows/ci.yml#L1-L62)

To ensure the native application can boot reliably outside a managed Python environment, the offline diagnostic module `droneopt/selftest.py` executes a comprehensive 20-second health check sequence. This routine verifies library imports, headless Qt initialization, Gmsh initialization, VTU dataset ingestion, VLM+BEMT aerodynamic/propulsion evaluation, STL mesh generation, and Studio workspace state transitions [droneopt/selftest.py31-150](https://github.com/thegrizzlyjs/OFPMOPS/blob/dec7b80b/droneopt/selftest.py#L31-L150) Furthermore, strict static analysis is enforced via `ruff` linting and `mypy --strict` type checking on core modules and packaging scripts [.github/workflows/release.yml62-63](https://github.com/thegrizzlyjs/OFPMOPS/blob/dec7b80b/.github/workflows/release.yml#L62-L63)

For details, see [Test Suite, Headless Verification & Static Analysis](/thegrizzlyjs/OFPMOPS/6.1-test-suite-headless-verification-and-static-analysis).

[Flowchart Diagram]

Sources: [.github/workflows/ci.yml1-62](https://github.com/thegrizzlyjs/OFPMOPS/blob/dec7b80b/.github/workflows/ci.yml#L1-L62)[droneopt/selftest.py31-150](https://github.com/thegrizzlyjs/OFPMOPS/blob/dec7b80b/droneopt/selftest.py#L31-L150)[tests/test_packaging_and_selftest.py1-139](https://github.com/thegrizzlyjs/OFPMOPS/blob/dec7b80b/tests/test_packaging_and_selftest.py#L1-L139)

---

## 6.2 PyInstaller Packaging & Automated Releases

DroneOPT compiles standalone, single-file native binaries for Linux (`droneopt`), Windows (`droneopt.exe`), and macOS (`DroneOPT`) using PyInstaller and a custom spec file `packaging/droneopt.spec`[.github/workflows/release.yml1-21](https://github.com/thegrizzlyjs/OFPMOPS/blob/dec7b80b/.github/workflows/release.yml#L1-L21) The build orchestration script `packaging/build_onefile.py` manages the isolated compilation directory, computes GNU-compatible SHA-256 manifests, and exercises the built binary via independent CLI and NSGA-II optimization subprocess checks [packaging/build_onefile.py1-132](https://github.com/thegrizzlyjs/OFPMOPS/blob/dec7b80b/packaging/build_onefile.py#L1-L132)

The GitHub Actions release pipeline (`.github/workflows/release.yml`) orchestrates matrix builds across runners, verifies native library manifests, checks tag-to-version alignment via `tomllib`, and automatically publishes verified binaries alongside cryptographic checksums and third-party notices to GitHub Releases [.github/workflows/release.yml1-124](https://github.com/thegrizzlyjs/OFPMOPS/blob/dec7b80b/.github/workflows/release.yml#L1-L124)

For details, see [PyInstaller Packaging & Automated Releases](/thegrizzlyjs/OFPMOPS/6.2-pyinstaller-packaging-and-automated-releases).

[Flowchart Diagram]

Sources: [.github/workflows/release.yml1-124](https://github.com/thegrizzlyjs/OFPMOPS/blob/dec7b80b/.github/workflows/release.yml#L1-L124)[packaging/build_onefile.py1-132](https://github.com/thegrizzlyjs/OFPMOPS/blob/dec7b80b/packaging/build_onefile.py#L1-L132)[tests/test_packaging_and_selftest.py76-90](https://github.com/thegrizzlyjs/OFPMOPS/blob/dec7b80b/tests/test_packaging_and_selftest.py#L76-L90)