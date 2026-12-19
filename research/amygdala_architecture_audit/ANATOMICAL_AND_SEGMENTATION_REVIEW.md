# Anatomical and Segmentation Engine Review

Refs → `REFERENCE_LIBRARY.md`.

## 1. Boundary definition must be chosen before anything is built
| Border | Difficulty on 1 mm T1 | Typical rule | Evidence |
|---|---|---|---|
| Posterior / inferior (hippocampal head, alveus, uncal recess) | **High** — main disagreement source | Alveus/temporal-horn CSF as separator; slice-wise rules when invisible | R21, R22, R20 |
| Superior (substantia innominata, globus pallidus/optic tract region) | High | Geometric line rules | R20, R22 |
| Medial (entorhinal/periamygdaloid cortex, semilunar gyrus, ambient cistern) | High | Include/exclude periamygdaloid cortex per protocol | R20, R19 |
| Lateral (temporal stem white matter) | Moderate | WM/GM edge | R21 |
| Anterior | Moderate | First slice where structure visible / relative to optic chiasm or temporal pole | R21, R22 |

**Decision required (D-1):** adopt one published manual protocol (recommendation: a protocol derived from Watson/Convit lineage refined by Brabec anatomical guidance, R20–R22; finalised in a written SOP with illustrated slices) as the platform's reference definition. Every automated tool's output is then characterised as a *bias relative to that definition*.

## 2. Architecture options for segmentation
| Criterion | A: FreeSurfer-centred | B: AI-centred (own model primary) | C: Hybrid adjudication (vote/STAPLE) | **D (recommended): Reference-anchored primary + independent comparator + disagreement-triggered review** |
|---|---|---|---|---|
| Scientific validity | Good comparability with literature; known bias vs manual | Unknown until validated; needs manual GT | Weak if inputs share biases (R14, R27); vote of correlated tools ≠ truth | Strong: primary method's bias quantified against local manual reference; disagreement used only as a *QC trigger* |
| Expected accuracy | Literature-level | Potentially best in-domain | Not better than best input when errors correlated | Primary-level, with gross failures caught |
| Generalisability | Good for 3D T1 | Depends on training diversity | Mixed | Good (SynthSeg+ comparator is contrast-robust) |
| Compute | Hours CPU | Minutes GPU | Sum of all | FreeSurfer hours + SynthSeg minutes; FastSurfer can replace FS for speed later |
| Development effort | Low | Very high | High | Moderate |
| Licensing | FS licence review | Own | All tools' licences | FS + Apache (SynthSeg) |
| Maintainability | Good | Model lifecycle burden | Poor (n tools) | Good — plug-in adapters |
| Clinical translation | Low (FS not cleared; can't be shipped as device component without licence clarity) | Highest long-term (own IP, own validation) | Low | Path: D in v1–v2, migrate primary to validated in-house model (B) in v3 if it beats primary on locked external test |

**Rejected:** majority vote/STAPLE as primary output (correlated errors; STAPLE assumes conditional independence of raters given truth, R35, which FreeSurfer/FastSurfer/SynthSeg violate). STAPLE remains useful for *human* rater fusion in ground-truth creation.

## 3. Recommended segmentation workflow (v1–v2)
1. **Primary:** FreeSurfer recon-all (pinned version) aseg amygdala on 3D T1.
2. **Independent comparator:** SynthSeg+ (robust mode, with QC scores) on the same input.
3. **Disagreement metrics:** per-hemisphere volume difference relative to the *expected* inter-method offset (calibrated on the local reference set, not assumed zero), Dice and 95% Hausdorff between methods, centroid shift.
4. **QC trigger:** disagreement beyond calibrated limits, or any automated QC failure → REVIEW REQUIRED.
5. **Expert review/correction** (in-app or ITK-SNAP/Slicer hand-off) produces an *adjudicated mask*; both original and corrected are stored.
6. **Nuclei (v2):** FreeSurfer segmentHA_T1 (± T2) on accepted recon-all; report grouped and large-nucleus volumes by default; all nine labelled "atlas-estimated, research use".

## 4. Dedicated AI model — choice
| Candidate | Assessment |
|---|---|
| **nnU-Net v2 (3d_fullres)** | **Selected.** Self-configuring, strong reproducible baseline (R07); re-benchmark shows well-configured CNN U-Nets remain competitive with newer transformer models (R08); Apache-2.0; large community. |
| MONAI 3D U-Net / Auto3DSeg | Acceptable alternative; more configuration choices = more researcher degrees of freedom. Use MONAI for *transforms/metrics/deployment utilities* if helpful. |
| Attention U-Net | No demonstrated advantage for this target; deferred. |
| UNETR / SwinUNETR (R55) | Higher data needs; R08 does not support superiority; rejected for v1 of the model. |
| Boundary-aware losses (e.g. boundary/Hausdorff terms) | Reasonable *ablation* within nnU-Net once baseline exists; not a starting point. |
| Fine-tuning SynthSeg-style domain randomisation on own labels | Promising for cross-scanner robustness (R05); research track (Emerging). |

**Ordering rule:** no model training until (a) the manual protocol is locked, (b) inter-rater reliability on that protocol is measured, (c) a locked test set exists. A model trained on FreeSurfer outputs would only learn FreeSurfer's bias (this is what FastSurfer already does, R28).

## 5. Nuclei feasibility verdict
- From 1 mm T1: **atlas-estimated only**; suitable for group-level research on large nuclei/grouped subdivisions (R24, R26). Not suitable for individual clinical interpretation. Grade: Supported.
- Own nuclei AI model: requires labels that cannot be created reliably on routine in vivo MRI; would require ex vivo or ultra-high-field datasets (R01, R19). **Future research only.**
