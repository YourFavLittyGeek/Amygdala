# Final Recommended Architecture

**Name:** Reference-anchored, QC-gated volumetry platform ("Option D").

| Component | Decision | Why | Rejected alternatives |
|---|---|---|---|
| Reference definition | Locked manual SOP (Watson/Convit lineage + Brabec guidance) | Accuracy needs a definition | "Whatever FreeSurfer outputs" |
| Primary segmentation (v1–v3) | FreeSurfer recon-all aseg (pinned, containerised) on 3D T1 | Literature comparability, mature, longitudinal + nuclei extensions | FIRST (weaker, licence); own model (not yet validated) |
| Independent comparator | SynthSeg+ robust mode (+ its QC) | Different algorithm, contrast/resolution robust, fast, Apache | FIRST; FastSurfer (not independent) |
| Accuracy anchor | Local double-rated manual reference set | Only independent truth | Algorithm consensus |
| AI strategy | nnU-Net v2 trained on manual labels (Phase 4); promoted to primary only if it beats FreeSurfer vs manual on locked internal + external tests | Strong reproducible baseline (R07, R08) | Transformers, ensembles-of-tools |
| Modalities | v1: 3D T1 tiers only; v2: + T2 for segmentHA, SynthSeg on 3D T2 (secondary); 2D clinical = experimental | Physics, evidence | "All sequences" |
| Whole-amygdala workflow | Import → classify → QC → FreeSurfer + SynthSeg+ → metrics → disagreement/QC → human review/correct → measurements | | |
| Nuclei workflow | v2: segmentHA_T1 (±T2); grouped + large nuclei reported; all labelled atlas-estimated | R01, R24, R26 | Own nuclei model |
| Volumetry | Hard-mask voxel count × |det A|; null-on-failure; AI = 200(L−R)/(L+R) with CI; ICV by residual/allometric with method-matched reference; normative z (v3) | R41–R43, R47 | Ratio; soft volume primary |
| Shape | Deferred to Phase 5 (SPHARM-PDM / FIRST-mesh-style group analysis) | Reliability | Early shape metrics |
| Longitudinal | FreeSurfer longitudinal stream + comparability gate + MDC | R11–R13 | Own method |
| QC | 15 checks, 3 states (+ corrected/not-comparable), human accept in v1 | | Auto-accept unvalidated |
| Correction | In-app brush editing on native grid + ITK-SNAP/Slicer hand-off; new version, parent link | | Overwriting masks |
| Data | BIDS layout, content-addressed store, SQLite→Postgres, PROV records, hash-chained audit log | | Ad hoc folders |
| GUI | PySide6 client over a headless service API; jobs in isolated processes/containers | | Monolithic GUI |
| Testing | Analytic phantoms, property tests, golden datasets, container reproducibility | | |
| Validation | Per-release protocol vs locked sets; CLAIM reporting | R49–R52 | |

## Version scoping
- **v1 (Phases 1–2):** 3D T1, FreeSurfer + SynthSeg+, bilateral volumes, AI, ICV raw, QC, review/correction, provenance, research report.
- **v2 (Phase 3):** segmentHA nuclei (labelled), optional T2, residual ICV adjustment with local reference, cohort batch CLI.
- **v3 (Phases 4–6):** nnU-Net model, longitudinal, normative z, shape, multicentre validation.
- **Future research:** multimodal fusion, 2D clinical quantitative use, own nuclei models (ex vivo/7T), auto-accept, clinical/regulatory build.
