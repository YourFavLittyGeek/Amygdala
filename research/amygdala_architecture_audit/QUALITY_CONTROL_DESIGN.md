# Quality Control and Failure Detection Design

Principle: **QC is a gate on every number.** No measurement is displayed or exported without a QC state; missing/failed ⇒ `null` + reason code, **never 0**.

## 1. Checks
| # | Check | Stage | Method | Automatable? | Action on fail |
|---|---|---|---|---|---|
| Q1 | Input suitability (tier, voxel size, coverage, contrast) | Acquisition | DICOM rules + image checks (MRI_MODALITY_FEASIBILITY §5) | Yes | REJECT (not suitable) / tier downgrade |
| Q2 | Orientation & L/R integrity | Import | Affine sanity (det sign, sform/qform consistency), DICOM ImageOrientationPatient vs NIfTI affine, comparison to atlas registration (flip test: similarity of registration with and without LR flip) | Yes (detection); human for confirmation | REVIEW |
| Q3 | Severe motion / artefact | Image | Image-quality metrics (MRIQC-type IQMs: e.g. noise/ghosting/entropy measures), plus reviewer grade | Partly | REVIEW / REJECT |
| Q4 | Partial coverage of temporal lobes | Image | Field of view vs registered atlas MTL mask | Yes | REJECT |
| Q5 | Brain extraction failure | Localisation | ICV plausibility; mask-vs-atlas overlap | Yes | REVIEW |
| Q6 | Registration failure | Localisation | Post-registration similarity; landmark distance; Jacobian extremes | Yes | REVIEW |
| Q7 | Segmentation present & connected | Segmentation | Label exists in each hemisphere; number of connected components (26-connectivity); largest-component fraction | Yes | REJECT if missing; REVIEW if fragmented |
| Q8 | Hemisphere placement | Segmentation | Left label centroid has x<0 in RAS? (check sign convention) etc.; mirror-consistency | Yes | REJECT/REVIEW |
| Q9 | Plausible volume | Quantification | Within method-specific, age/sex-conditioned plausibility range (wide, e.g. 1st–99th percentile of reference + margin) | Yes | REVIEW (never auto-correct) |
| Q10 | Overlap/adjacency | Segmentation | Overlap with hippocampus, ventricle, putamen labels from same or comparator segmentation; fraction of amygdala voxels in CSF-like intensity | Yes | REVIEW |
| Q11 | Boundary quality | Segmentation | Comparator disagreement (Dice, HD95, volume difference vs calibrated expected offset); SynthSeg+ QC score; DL ensemble/test-time-augmentation variance (when own model) | Yes (trigger) | REVIEW |
| Q12 | Algorithm disagreement | Segmentation | As Q11; thresholds calibrated on local reference set | Yes (trigger) | REVIEW — **never resolved by voting** |
| Q13 | Longitudinal comparability | Longitudinal | Protocol/scanner match check | Yes | NOT COMPARABLE |
| Q14 | Provenance completeness | All | Every output has hashes, versions, params | Yes | Block export |
| Q15 | Visual review | Review | Standard QC montage (coronal/sagittal/axial through amygdala, overlays from primary and comparator) | **Human** | Sets final state |

Agreement between tools is a **consistency** signal; it reduces the chance of gross failure but does not certify accuracy (R14, R27).

## 2. Result states
| State | Definition | Who can set |
|---|---|---|
| **ACCEPTED** | All blocking automated checks pass AND (v1) human visual QC passed. Auto-accept without human review is permitted only after the auto-accept rule has been validated on the locked test set with a pre-specified maximum miss rate (Phase 4+) | Reviewer (v1); validated rule later |
| **REVIEW REQUIRED** | Any non-blocking check triggered, or awaiting human QC | System |
| **REJECTED** | Input unsuitable, segmentation missing, coverage incomplete, orientation unresolved, or reviewer rejects | System (hard criteria) or reviewer |
| (sub-state) ACCEPTED-CORRECTED | Accepted after manual edits; both pre- and post-correction measurements stored | Reviewer |
| (longitudinal) NOT COMPARABLE | Time points not comparable | System |

States are per **hemisphere × method × measurement family**; study-level state = worst of required components.

## 3. Algorithmic vs human
Algorithmic: Q1, Q2-detection, Q4–Q10, Q12–Q14. Human: final accept in v1, motion grading confirmation, L/R confirmation when flagged, boundary judgement, pathology interpretation. Rejections by hard criteria may be overridden only with a recorded justification (audit trail).

## 4. QC thresholds governance
Thresholds are configuration, versioned, calibrated on the local reference set, and changes require re-validation and a release note.
