# MRI Modality Feasibility and Sequence Suitability

Audit date 2026-12-19. Refs → `REFERENCE_LIBRARY.md`.

## 1. Core physical constraint
The adult amygdala is a small structure whose critical borders (hippocampal head posteriorly/inferiorly; entorhinal/periamygdaloid cortex medially; substantia innominata superiorly) are separated by thin white-matter/CSF interfaces (alveus, uncal recess) of ~1 mm scale (R20, R21). Any acquisition whose voxel dimension in *any* axis substantially exceeds ~1–1.5 mm loses those interfaces through partial volume. **This information cannot be restored computationally**; super-resolution/synthesis (R31) produces a plausible estimate conditioned on learned priors, not a measurement (Established — sampling theory; Supported — R05, R06, R31 report the robustness but also lower accuracy at lower resolution).

## 2. Combination-by-combination assessment
| # | Combination | Reliable segmentation? | Anatomical information / loss vs 3D-T1 | Preprocessing | Registration | Published validation | Quantitative research? | Report when inadequate |
|---|---|---|---|---|---|---|---|---|
| 1 | **3D T1 (MPRAGE/BRAVO/TFE), ≤1.2 mm isotropic** | **Yes** (whole) | Reference contrast for GM/WM/CSF; amygdala–hippocampus border partly visible | N4, reorientation, (skull-strip within tool) | Reference space | Extensive (R03, R14–R18) | **Yes — primary** | — |
| 2 | 3D T1 → **nuclei** | Model-estimated only | Internal nuclear borders not visible; atlas prior dominates | as 1 + recon-all | — | Reliability only (R24, R26); no in vivo validity | Research, labelled "atlas-estimated"; large nuclei / grouped only | "Nuclei estimates not reported: input below requirements" |
| 3 | **3D T1 + high-res T2** (e.g. 0.4×0.4×2 mm coronal oblique perpendicular to hippocampus, or 3D T2 SPACE/CUBE) | Whole: Yes; nuclei: modestly better-informed | T2 adds CSF/alveus contrast at hippocampal–amygdala border | Rigid T1–T2 coregistration (boundary-based or mutual information) | Reliable if same session, low motion | segmentHA multispectral mode exists (D01); evidence of *added validity* for amygdala nuclei is **limited** | Research — secondary | Fall back to T1-only, flag |
| 4 | **T2-only** (3D or thin 2D) | Whole: possible with SynthSeg (R05) | Different contrast; GM/WM lower; good CSF delineation | Resampling; SynthSeg | Needs T1 template; cross-modal | SynthSeg validation across contrasts (R05) — limited for amygdala specifically | Experimental | "Experimental contrast; not comparable to T1-based norms" |
| 5 | T1 + **FLAIR** | Whole: no gain expected for amygdala | FLAIR useful for lesions/sclerosis/oedema context, not boundaries | Coreg | OK | No evidence of improved amygdala volumetry | Supporting (pathology flags) | — |
| 6 | **Multisequence AI fusion** | Unknown | Could help *if* all inputs are high-res; missing-modality handling complex | Heavy | Every pair adds failure mode | **No validated amygdala-specific fusion model identified** | Speculative → defer | — |
| 7 | **Routine 2D clinical** (5 mm axial T1/T2/FLAIR, gaps) | **No** (direct); SynthSeg+ gives estimates (R06) | Through-plane partial volume destroys borders | SynthSeg/SynthSR | Poor | SynthSeg+ on clinical archives (R06) — large-scale group validity; **individual accuracy for amygdala not established** | Group-level exploratory only | "REJECTED for individual quantification; exploratory estimate available with wide uncertainty" |
| 8 | **Incomplete exams** (no T1) | Depends on what remains | — | — | — | — | Case-by-case via hierarchy below | Explicit reason code |
| — | GRE / SWI | No | Susceptibility distortion near skull base; blooming | — | — | None | **Not suitable**; may flag haemorrhage/mineralisation | Exclusion/context only |
| — | DWI (EPI) | No | Low res, geometric distortion | — | — | None | **Not suitable** for volumetry; acute pathology flag | Context only |
| — | Contrast-enhanced T1 | Caution | Vessel/dura enhancement may bias boundaries; FreeSurfer not designed for it | — | — | Limited | Secondary with flag (SynthSeg tolerates contrast; R05) | Flag "post-contrast" |

## 3. Sequence suitability hierarchy (recommended)
| Tier | Inputs | Use |
|---|---|---|
| **Primary quantitative** | 3D T1-w gradient-echo (MPRAGE/BRAVO/TFE/IR-FSPGR), voxel ≤1.2 mm all axes, non-contrast, full temporal-lobe coverage, QC pass | Whole-amygdala volumes, ICV-adjusted values, asymmetry, longitudinal (same protocol) |
| **Secondary quantitative** | 3D T1 with 1.2–1.5 mm voxels or post-contrast; 3D T2 SPACE/CUBE ≤1 mm (via SynthSeg) | Volumes reported with flag and widened uncertainty; excluded from normative z-scores unless norm built on same tier |
| **Supporting** | Hi-res coronal T2 (for segmentHA multispectral), FLAIR, SWI, DWI | Boundary refinement (T2), pathology flags, exclusion criteria |
| **Experimental** | T2-only, thick-slice 3D, SynthSR/SynthSeg on 2D clinical, multimodal fusion | Research mode only, never default, never in clinical-style report |
| **Not suitable for volumetry** | 2D slices >3 mm, GRE/SWI, DWI/EPI, localisers, motion-rejected scans, partial coverage of temporal lobes | Reject with reason code |

## 4. Decision: multimodal fusion
**Defer** to research (post-v2). Rationale: (i) no validated amygdala-specific fusion evidence; (ii) each additional modality adds a registration failure mode; (iii) heterogeneity of clinical availability creates missing-input combinatorics; (iv) the gain is expected only for T2 at the hippocampal border, which segmentHA multispectral already partially addresses. v1 = T1 only; v2 adds optional T2 for segmentHA multispectral and SynthSeg on 3D T2 as "secondary".

## 5. Classification rules (Engine "Acquisition" — deterministic, explainable)
Inputs: DICOM tags (0018,0023 MRAcquisitionType; 0018,0050 SliceThickness; 0028,0030 PixelSpacing; 0018,0088 SpacingBetweenSlices; 0018,0020 ScanningSequence; 0018,0021 SequenceVariant; 0018,0080/0081/0082 TR/TE/TI; 0018,1314 FlipAngle; 0018,0087 MagneticFieldStrength; 0008,0070 Manufacturer; 0018,1030 ProtocolName; 0008,103E SeriesDescription; contrast-agent tags 0018,0010), plus image-derived checks (dimensions, coverage, intensity profile). A rule-based classifier with explicit reason codes is preferred over ML for v1 (auditability); an image-based contrast classifier may be added later as a *cross-check* for mislabelled series. Series descriptions are vendor- and site-specific and unreliable alone (Supported — common experience; no single citation; treat as Speculative until measured locally).
