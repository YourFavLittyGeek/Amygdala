# Executive Summary — Amygdala Quantification Platform, Phase 0 Audit

**Audit date:** 2026-12-19 · **Repository state examined:** `README.md` only (no code) · **Scope:** design audit; no code written, no dependencies installed.
**Software versions examined:** PyPI-verified — nnunetv2 2.9.0, monai 1.6.2, antspyx 0.6.3, nibabel 5.5.0, pydicom 3.0.2, SimpleITK 2.6.0, PySide6 6.12.1, torch 2.16.0, vtk 9.7.2. **Not verifiable from the audit environment:** FreeSurfer, FSL, SynthSeg, FastSurfer, ITK-SNAP, Slicer release numbers and licence texts (must be pinned in Phase 0 close-out).
**Evidence limits:** 60 literature references verified by DOI (Crossref). Full texts were not re-read here; no numeric performance values are quoted. See `LITERATURE_REVIEW.md` §0, §8.

## Bottom line
The project is feasible **as a research volumetry platform for whole-amygdala volume on 3D T1 MRI**. The proposal is over-scoped in modality support, nuclei claims and multi-algorithm "adjudication", and it is missing the single most important element: **a locked anatomical reference definition and an independent manual reference dataset.** Without that, no claim of accuracy is possible, and an in-house AI model would only replicate existing tools' biases.

## Verdict: **MAJOR REVISION REQUIRED**
The engineering concept (isolated workers, provenance, review) is sound; the *scientific* architecture needs fundamental changes before development: reference-anchored validation replaces algorithm consensus; T1-only v1; nuclei relabelled as atlas estimates and deferred; AI model deferred until manual ground truth exists; licensing resolved. Once these are accepted, the revised design (`FINAL_RECOMMENDED_ARCHITECTURE.md`) would merit **Approved with conditions**.

### A. Five most important scientific decisions
1. Adopt and lock one manual amygdala SOP as the reference definition (R20–R22).
2. Validate every method against a from-scratch, double-rated manual reference — never against algorithm agreement (R14, R27).
3. 3D T1 (≤1.2 mm isotropic) is the only primary quantitative input; others are tiered (MRI_MODALITY_FEASIBILITY).
4. Nuclei = atlas-estimated research variables (R01, R24, R26); grouped/large nuclei only by default.
5. Head-size adjustment by residual/allometric or normative modelling, never V/ICV ratio as primary (R41–R43).

### B. Five most important technical decisions
1. Headless core + service API; GUI is a client; validation toolkit separate.
2. Every external tool behind an adapter, run in pinned containers, content-addressed and idempotent.
3. Immutable, append-only store with provenance and hash-chained audit log; corrections are new versions.
4. Null-with-reason, never zero; per-hemisphere QC state machine gates every number.
5. Linux-first workers; Windows via WSL2/containers.

### C. Five biggest risks
1. Circular validation (AI or QC calibrated on tool outputs).
2. Licensing (FreeSurfer, FSL, dataset DUAs) blocking commercial/clinical paths.
3. Over-interpretation of nuclei, small asymmetries and small longitudinal changes.
4. Manual-annotation capacity (expert time) — the critical path.
5. Scanner/protocol heterogeneity invalidating individual comparisons and norms.

### D. Exact version-1 scope
Single-subject local processing of one 3D T1 series: DICOM/NIfTI import (dcm2niix), rule-based classification and suitability tier, orientation/L-R checks, FreeSurfer aseg (primary) + SynthSeg+ (comparator), left/right/total volume (hard mask), asymmetry index, ICV (raw, both methods), automated QC + mandatory human visual QC, mask correction with versioning, provenance, CSV/JSON/PDF research report labelled *Research Use Only*.

### E. Deliberately NOT built yet
Multimodal fusion; 2D clinical quantitative mode; own AI model; nuclei (until v2) and any nuclei AI; shape metrics; longitudinal; normative z-scores; majority-vote adjudication; FSL in default pipeline; auto-accept; cloud/multi-user server; clinical/regulatory build.

### F. Decisions requiring your approval (priority order)
1. Accept verdict and re-ordering (manual reference before AI).
2. Choose the reference manual SOP and the adjudicating expert.
3. Approve v1 = 3D T1 only.
4. Approve FreeSurfer primary + SynthSeg+ comparator; FSL removed from default.
5. Commission licence/DUA legal review (FreeSurfer, FSL, SynthSeg weights, training datasets).
6. Declare intended use: Research Use Only for v1–v3.
7. Approve annotation budget (planning: ≥40 double-rated reliability subjects; 150–250 labelled for AI, revised by learning curve).
8. Approve Linux-first worker strategy.
9. Approve nuclei reporting policy (grouped + large nuclei; atlas-estimated labelling).
10. Approve ICV policy (residual/allometric; normative later).

### G. Final recommendation
*If we were independently responsible for building a reliable amygdala volumetry application from scratch:* we would build a **reference-anchored, QC-gated platform**: a headless, containerised pipeline that runs **FreeSurfer as the primary segmenter and SynthSeg+ as an independent-algorithm comparator** on **3D T1 only**, uses their disagreement solely to route cases to **mandatory expert review**, stores every original and corrected mask immutably with full provenance, and reports **hard-mask volumes with uncertainty derived from our own test–retest data**. In parallel — and before any model training — we would build a **from-scratch, double-rated manual reference dataset** on a locked SOP, because it is the only thing that can tell us how accurate any method actually is. Only then would we train an **nnU-Net v2** model on those manual labels and promote it to primary *if and only if* it beats FreeSurfer against manual on locked internal and external test sets. Nuclei, longitudinal, normative and shape features follow, each gated by measured reliability. This choice favours what can be validated over what is impressive: the platform's value will come from transparent measurement error and auditable QC, not from the number of algorithms or sequences it supports.

## Package contents
EXECUTIVE_SUMMARY · LITERATURE_REVIEW · EXISTING_TECHNOLOGY_COMPARISON · MRI_MODALITY_FEASIBILITY · ANATOMICAL_AND_SEGMENTATION_REVIEW · VOLUMETRY_MATHEMATICAL_REVIEW · GROUND_TRUTH_AND_VALIDATION_PROTOCOL · QUALITY_CONTROL_DESIGN · SOFTWARE_ARCHITECTURE · DATA_SCHEMA_AND_PROVENANCE · REGULATORY_AND_CLINICAL_CONSIDERATIONS · CRITICAL_DESIGN_CHALLENGES · FINAL_RECOMMENDED_ARCHITECTURE · PHASED_DEVELOPMENT_PLAN · REFERENCE_LIBRARY · diagrams/DIAGRAMS.md (6 Mermaid diagrams).
