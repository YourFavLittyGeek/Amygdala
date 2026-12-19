# Software Architecture

## 1. Evaluation of the proposed five-engine split
The proposal mixes *scientific stages* (engines) with *cross-cutting concerns* (QC, provenance, validation). Issues:
- "Quality and Validation" as one engine conflates **runtime QC** (per-case) with **method validation** (offline, per-release, statistical). Split them.
- Provenance is cross-cutting infrastructure, not an engine.
- ICV belongs to quantification inputs but is *computed* by segmentation tools — keep computation in segmentation adapters, normalisation in quantification.
- Missing: an **orchestration/job layer** and a **storage/provenance layer**; missing a **review/correction** subsystem.

## 2. Recommended layered architecture
```
apps/        gui (PySide6)   cli   (later) web/server API
services/    orchestrator (job DAG, resume, workers)   review service   report service
domain/      acquisition | localisation | segmentation-adapters | quantification | qc | longitudinal
infra/       study store (files, content-addressed) | metadata DB (SQLite→PostgreSQL) | provenance log | container runner
validation/  offline toolkit: reference sets, metrics, statistics, release reports (not shipped in GUI)
```
Rules: GUI depends only on `services` API; domain modules are pure Python with no GUI imports; every external tool is wrapped as a **SegmentationAdapter** with a fixed contract:
`run(input: ImageRef, params) -> SegResult{label_map, prob_maps?, tool_reported_stats, version, container_digest, params, logs, exit_status}`.

## 3. Process isolation
- Each pipeline step runs as a separate **OS process** (and for external tools, inside a **container**: Docker/Apptainer images pinned by digest), managed by a local job queue (v1: Python `concurrent.futures`/subprocess with a SQLite-backed job table; later: a workflow engine such as Snakemake/Nextflow/Prefect for cohorts — decision deferred).
- Steps are **idempotent and content-addressed**: output key = hash(inputs, tool version, params). Re-running reuses cached results → resumability and reproducibility.
- Work happens in a per-job scratch directory; results are atomically moved into the store only on success. Failed jobs never write to the study's committed outputs.
- GUI receives progress via the job table / IPC signals; never blocks.

## 4. Stack evaluation
| Component | Verdict | Notes |
|---|---|---|
| Python 3.11+ | Keep | |
| PySide6 | Keep | LGPL-3.0: dynamic linking, allow relinking; fine for commercial if compliant (PyPI licence verified) |
| NiBabel | Keep | MIT; primary NIfTI/MGZ IO |
| SimpleITK | Keep | Apache; resampling, connectivity, metrics |
| pydicom (+ dcm2niix R54 as the conversion engine) | Keep both | dcm2niix is the de facto robust converter (BIDS sidecars); pydicom for tag inspection; highdicom for DICOM-SEG/SR export later |
| FreeSurfer | Keep (containerised, primary v1) | **Licence: review for commercial/redistribution** (D02). Linux/macOS native; Windows only via WSL2/containers |
| FSL | **Drop from default** | Non-commercial licence (D04); limited added value for amygdala |
| SynthSeg | Add (comparator) | Apache repo; TensorFlow dependency (ship in container) |
| PyTorch + nnU-Net v2 | Phase 4 | Apache/BSD |
| ANTs | Keep (registration, N4, atlas propagation for MTL localisation, Jülich priors) | Apache |
| VTK | Keep for 3D rendering (or via pyqtgraph/vtk Qt widget) | BSD |
| SQLite | Keep v1 (single user); schema portable to PostgreSQL for multi-user | |
| pytest | Keep; add hypothesis (property tests), golden-file tests, regression datasets | |
| Additions | dcm2niix, Docker/Apptainer, MRIQC-type IQMs (or reimplementation), JSON Schema, pre-commit, type checking | |

## 5. Platform
- **Linux:** first-class (all tools native).
- **macOS:** FreeSurfer native; containers on Apple Silicon may need x86 emulation — performance risk.
- **Windows:** FreeSurfer/FSL not native → WSL2 or Docker Desktop required; GUI can be native while workers run in WSL2/containers. Treat Windows as "GUI + remote/containers worker" in v1.
- **GPU:** not required in v1 (FreeSurfer CPU; SynthSeg CPU feasible). Required for nnU-Net training; optional for inference.
- **Resources (planning, verify with benchmarks):** FreeSurfer recon-all several hours CPU per subject and a few GB RAM; disk ~ hundreds of MB–1 GB per subject per FreeSurfer run; containers several GB each.
- **Packaging:** application as Python package + installer (e.g. briefcase/PyInstaller) for GUI; **external tools as pinned container images** — avoids redistribution of FreeSurfer binaries inside your installer (user obtains licence key).

## 6. Licensing summary (must be reviewed by counsel)
| Dependency | Licence | Commercial distribution risk |
|---|---|---|
| FreeSurfer | FreeSurfer Software License (registration) | **High — verify terms (D02)** |
| FSL | FSL licence, non-commercial | **High — exclude or license** |
| SynthSeg | Apache-2.0 (repo; verify model weights) | Low–moderate |
| nnU-Net, MONAI, ANTs, SimpleITK, torch | Apache/BSD | Low (attribution) |
| PySide6 | LGPL-3.0 | Low if compliant |
| ITK-SNAP | GPL (verify) | Do not link; use as external tool |
| Atlases (Saygin nuclei, Jülich) | Distributed with FreeSurfer / EBRAINS terms | Verify |
| Training data (ADNI, UK Biobank, etc.) | Data use agreements often **forbid commercial use of derived models** | **High — check before training** |

## 7. Testing strategy
Unit (geometry, volume, AI, ICV formulas with analytic phantoms: e.g. digital ellipsoids with known volume, anisotropic/oblique affines); property-based tests (invariance of volume to affine relabelling, L/R flip detection); integration tests on public datasets with pinned expected outputs (golden files, tolerance-based); container reproducibility tests (same input ⇒ bit-identical or tolerance-bounded output); GUI tests (pytest-qt) only for critical flows; validation suite separate and run per release.
