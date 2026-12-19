# Existing Technology Comparison

Audit date 2026-12-19. Versions: see `REFERENCE_LIBRARY.md` (PyPI-verified packages) — FreeSurfer/FSL/SynthSeg/FastSurfer/Slicer/ITK-SNAP release numbers **could not be verified** from the audit environment and must be pinned in Phase 1.

Legend: WA = whole amygdala · NU = nuclei · HS = hippocampal subfields · WB = whole brain.

## 1. Capability matrix
| Tool | What it actually is | WA | NU | Sequences | T1 required? | T2 support | Resolution needs | Compute | Output | Licence | Source | Main failure modes | Validation |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| **FreeSurfer recon-all (aseg)** | WB probabilistic-atlas segmentation + surfaces | Yes (label 18/54) | No | T1 (MPRAGE-like) | Yes | T2/FLAIR only for pial refinement | ~1 mm isotropic; hi-res option | CPU, hours/subject | MGZ, stats text | FreeSurfer licence: free, registration key; **redistribution & commercial terms must be reviewed (D02)** | Yes | Skull-strip/talairach failures, atrophy, paediatrics, lesions; amygdala over-estimation vs manual | R03, R14, R15, R16, R18 |
| **FreeSurfer segmentHA (HS + amygdala nuclei)** | Bayesian atlas fit of R01+R02 atlas on top of recon-all | Yes (sum of nuclei; different definition than aseg) | **Yes, 9 labels (atlas-estimated)** | T1; T1+T2 (multispectral) or T2-only modes (D01) | Needs recon-all run | Yes (segmentHA_T2.sh) | Recommended high-res T2 for subfields | CPU, +tens of min | MGZ, volumes txt | as FreeSurfer | Yes | Inherits recon-all failures; small-nuclei unreliability; prior-dominated borders | R01, R24, R26 |
| **FreeSurfer longitudinal** (base/long; HA longitudinal) | Within-subject template pipeline | Yes | Yes (longitudinal HA) | T1 | Yes | — | as above | CPU, heavy | as above | as above | Yes | Needs ≥2 tps, consistent protocol | R11, R13 |
| **SAMSEG** | Contrast-adaptive Bayesian WB segmentation (in FreeSurfer) | Yes | No | Any/multi-contrast | No | Yes | ~1 mm ideal | CPU, ~min | MGZ | FreeSurfer | Yes | Lesions, low-res | R30, R25 |
| **FSL FIRST** | Bayesian shape+appearance subcortical model | Yes | No | T1 | Yes | No | ~1 mm | CPU, min | NIfTI, VTK meshes | **FSL licence: non-commercial; commercial requires paid licence (D04)** | Yes | Boundary errors at amygdala; poor consistency vs FreeSurfer | R04, R14, R18, R27 |
| **SynthSeg 2.0 / SynthSeg+** | Domain-randomised CNN; WB labels incl. amygdala; QC scores (robust mode); optional parcellation | Yes | No | **Any contrast, any resolution** | No | Yes (single input at a time) | Any; output at 1 mm | GPU or CPU (min) | NIfTI, CSV volumes, QC CSV | Apache-2.0 repo (D05) — verify model-weight terms; also shipped in FreeSurfer as mri_synthseg | Yes | Low-res input → plausible but *estimated* boundaries; label definition FreeSurfer-like | R05, R06 |
| **SynthSR** | CNN synthesising 1 mm MPRAGE-like image from clinical scans | (indirect) | No | Any | No | Yes | Any | GPU/CPU | NIfTI | per repo | Yes | Hallucinated detail; **not a measurement** | R31 |
| **FastSurfer / VINN** | CNN replicating FreeSurfer aseg+DKT; resolution-independent | Yes | No (HA via FreeSurfer module optional — verify) | T1 | Yes | No | 0.7–1 mm (VINN supports sub-mm) | GPU sec–min / CPU | MGZ | Apache-2.0 (verify) | Yes | Inherits FreeSurfer label convention; T1 only | R28, R29 |
| **nnU-Net v2** | Self-configuring U-Net *framework* (no amygdala model shipped) | If trained | If trained (needs labels) | Whatever you train on | Your choice | Multi-channel | Training-data-defined | GPU training (days); inference GPU/CPU | NIfTI | Apache-2.0 (PyPI verified) | Yes | Domain shift; label-protocol inheritance | R07, R08 |
| **MONAI** | PyTorch DL toolkit (UNet, UNETR, SwinUNETR, Auto3DSeg, bundles) | If trained | If trained | Any | — | — | — | GPU | NIfTI | Apache-2.0 | Yes | Configuration burden | R55 |
| **ANTs (SyN, JLF)** | Registration + multi-atlas label fusion; N4 | Yes (with atlas library) | With nuclei atlas (warped priors) | Any with matching templates | No | Yes | ~1 mm | CPU, heavy for multi-atlas | NIfTI | Apache-2.0 | Yes | Atlas-library bias; registration failure in atrophy | R09, R10, R32, R33, R39 |
| **MAGeT Brain** | Multi-atlas with template library | Yes (needs amygdala atlases) | Possible | T1 | Yes | — | — | CPU cluster | NIfTI | see repo | Yes | Atlas dependence | R34, R61 |
| **CAT12** | SPM toolbox; atlas-ROI volumes + QC ratings | ROI via atlas | Via atlas (e.g. Jülich) | T1 | Yes | — | ~1 mm | CPU; MATLAB or standalone | NIfTI/XML | GPL; SPM/MATLAB dependency | Yes | ROI-by-atlas, not subject-specific segmentation | R57 |
| **ITK-SNAP** | Manual/semiautomatic annotation | Annotation | Annotation | Any | — | — | — | Desktop | NIfTI | GPL (verify) | Yes | Human-dependent | R37 |
| **3D Slicer** | Platform; Segment Editor; extensible Python | Annotation/host | Annotation | Any | — | — | — | Desktop | NRRD/NIfTI/DICOM-SEG | BSD-style Slicer licence | Yes | Human-dependent | R38 |
| **Commercial cleared products** (e.g. NeuroQuant, icobrain, others) | Proprietary volumetry | Varies (verify per product) | No (generally) | 3D T1 | Yes | — | — | Vendor | PDF/DICOM | Proprietary | No | Opaque; not comparable | Product 510(k) summaries (not reviewed here) |

## 2. Distinctions the design must not blur
1. **Whole-brain segmenters** (aseg, SAMSEG, SynthSeg, FastSurfer, FIRST) give *one* amygdala label each — with *different anatomical definitions*.
2. **Nuclei segmentation** in practice = FreeSurfer segmentHA (R01) only, among mature tools. Atlas-warping of Jülich maps (R23) is group-level.
3. **Hippocampal subfield** tools (ASHS, HippUnfold, segmentHA hippocampal part) are not amygdala tools; segmentHA is the one that also models amygdala nuclei.
4. **Registration** (ANTs) is a *means*; it becomes segmentation only with an atlas library + fusion.
5. **nnU-Net/MONAI** are frameworks. They have no amygdala knowledge until trained on *your* labels; they will reproduce whatever protocol those labels encode.

## 3. Independence analysis (critical for "comparator" claims)
| Pair | Independent? | Why |
|---|---|---|
| FreeSurfer aseg ↔ FastSurfer | **No** | FastSurfer trained on FreeSurfer outputs (R28) |
| FreeSurfer aseg ↔ SynthSeg | **Partly** | SynthSeg training label maps follow FreeSurfer-style definitions (R05); different algorithm and robustness |
| FreeSurfer aseg ↔ segmentHA whole-amygdala | **No** | Same pipeline, initialised from aseg; different definition though |
| FreeSurfer ↔ FIRST | Algorithmically yes; definitionally different (different manual training protocol) | R04, R27 |
| Any automated ↔ local manual reference | **Yes** (the only true accuracy test) | — |
| Local nnU-Net trained on local manual ↔ manual test set | Yes if patient-separated | — |

## 4. Committee conclusions
- **Best primary candidate for v1 whole-amygdala:** FreeSurfer (aseg) on 3D T1 for research-standard comparability **and** SynthSeg+ as a robust, fast, contrast-agnostic second method with built-in QC. Neither is ground truth.
- **FSL FIRST:** adds little independent validity for amygdala and carries commercial-licence restrictions; keep only as an optional research comparator, not in the default pipeline.
- **Nuclei:** FreeSurfer segmentHA is the only mature option; report as atlas-estimated, grouped where possible.
- **FastSurfer:** a speed substitute for FreeSurfer, not a comparator.
- **nnU-Net v2:** correct first choice for an in-house model *after* a manual reference exists (rationale in `ANATOMICAL_AND_SEGMENTATION_REVIEW.md`).
