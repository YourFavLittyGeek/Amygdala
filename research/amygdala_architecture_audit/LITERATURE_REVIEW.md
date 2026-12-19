# Literature and Scientific Evidence Review

Audit date 2026-12-19. Reference IDs (R##, D##) resolve in `REFERENCE_LIBRARY.md`.

## 0. Method and honesty statement
- Sources were located by targeted bibliographic queries (Crossref) and the committee's domain knowledge; every DOI cited was resolved on the audit date.
- **Limitation:** full texts were not re-read in this audit environment. Findings below are stated at the level of the papers' principal conclusions. **No numeric performance values (Dice, ICC, % bias) are reported here**, deliberately, because they could not be re-extracted from full text in this session. Phase 0 sign-off requires a named team member to extract those values into `evidence_extraction.csv` (template in §7) with page references.
- This is a targeted review, not a PRISMA systematic review. A systematic review is recommended (see `PHASED_DEVELOPMENT_PLAN.md`, Phase 0 exit criteria) before any publication or regulatory use.

Evidence grades: **Established** · **Supported** · **Emerging** · **Speculative**.

## 1. Amygdala anatomy (A)
| Claim | Grade | Evidence |
|---|---|---|
| The amygdala is a heterogeneous nuclear complex in the dorsomedial anterior temporal lobe, conventionally grouped into laterobasal, centromedial and superficial (cortical) groups. | Established | R23, R01 |
| The **posterior/inferior border with the hippocampal head** (alveus, uncal recess of the temporal horn) is the most difficult boundary on MRI and the dominant source of inter-protocol volume differences. | Established | R21, R22, R20, R19 |
| **Superior/medial** borders (substantia innominata, entorhinal/periamygdaloid cortex, semilunar gyrus) have poor intrinsic T1 contrast; protocols rely on geometric conventions (e.g. lines connecting landmarks), not visible edges. | Established | R20, R22, R19 |
| Anterior border (with temporal-pole white matter/entorhinal cortex) is protocol-dependent; published protocols differ by where they start the first slice. | Supported | R21, R22, R20 |
| Manual volumes vary several-fold **between protocols** in the literature; the protocol, not the scanner, is often the largest systematic factor. | Supported (direction established, magnitude protocol-specific) | R20 (anatomical study motivated by this), R14 |
| Amygdala volume changes across the lifespan and with neurodegeneration; normative models must be age- and sex-conditioned. | Established (for brain structures generally); Supported for amygdala specifically | R47 |

**Consequence:** "the amygdala volume" is not a single physical quantity; it is defined *by a protocol*. The platform must declare which protocol/atlas definition each measurement represents.

## 2. Amygdala nuclei (B)
- **Saygin et al. 2017 (R01)** built a probabilistic atlas of nine labels — lateral, basal, accessory basal, anterior amygdaloid area, central, medial, cortical, cortico-amygdaloid transition area and paralaminar nucleus — from manual delineation on **ex vivo, ultra-high-resolution MRI** of post-mortem hemispheres, and integrated it with the hippocampal subfield atlas (R02) in FreeSurfer (D01). In vivo, labels are inferred by a Bayesian generative model that fits the atlas to the subject's image.
- **Nuclear boundaries are not visible on routine 1 mm T1 MRI.** In vivo labels are atlas priors deformed to fit coarse intensity boundaries of the whole structure; internal nuclear borders are largely prior-driven. Grade: **Established** (follows from method design, R01/R02, and explicitly acknowledged in FreeSurfer documentation D01).
- Reliability: **test–retest and multi-site studies (R24, R26)** found larger nuclei (lateral, basal, accessory basal) more reproducible than small ones (e.g. paralaminar, anterior amygdaloid area, medial, central, cortico-amygdaloid transition). Grade: **Supported**. *Reproducibility ≠ validity*: a prior-driven label can be highly repeatable yet anatomically wrong.
- **Validity against histology in vivo has not been established** for individual subjects; no in vivo ground truth exists. Grade: evidence **unavailable**.
- Alternative parcellations: Jülich cytoarchitectonic maps (R23, MNI-space probabilistic, 3 groups); connectivity-based parcellation (R60, diffusion tractography — a different, non-equivalent definition); ultra-high-resolution manual protocols (R19). Grade: **Supported**.
- Newer atlases: next-generation histology-based atlases from the FreeSurfer group (ex vivo + histology) were reported as in development; **the committee could not verify a released amygdala-nuclei successor with published superiority at the audit date.** Status: Emerging/unverified.

**Conclusion:** Nuclei volumes from routine T1 are *atlas-model estimates*. They may be reported as research variables with explicit labelling ("atlas-estimated"), restricted to the larger nuclei or to grouped subdivisions (laterobasal / centromedial / superficial), and never presented as visualised anatomy.

## 3. Whole-amygdala segmentation (C)
| Approach | Key evidence | Grade |
|---|---|---|
| Manual tracing (protocol-based) | R21, R22, R20, R19 — reliable within a trained team; protocols differ | Established as reference standard *for a declared protocol* |
| FreeSurfer aseg (atlas/probabilistic) | R03; vs manual: systematic over-estimation of amygdala and weaker agreement than for hippocampus (R14, R18) | Established |
| FSL FIRST (shape/appearance model) | R04; vs manual and vs FreeSurfer: weaker agreement for amygdala (R14, R18); FSL–FreeSurfer amygdala consistency poor in UK Biobank (R27, preprint) | Supported |
| Multi-atlas + label fusion (ANTs SyN / JLF / MAGeT) | R09, R32, R33, R34, R61 | Supported |
| SAMSEG (contrast-adaptive Bayesian) | R30, reliability R25 | Supported |
| Deep learning — FastSurfer / FastSurferVINN | R28, R29 (trained to reproduce FreeSurfer-type labels; inherits FreeSurfer label definition) | Supported |
| Deep learning — SynthSeg / SynthSeg+ (contrast/resolution agnostic) | R05, R06 | Supported (whole-amygdala); see §4 for resolution caveats |
| Deep learning — nnU-Net trained on local manual labels | R07, R08; no widely adopted public amygdala-specific nnU-Net with external validation was identified | Emerging for this target |
| Fusion of multiple segmentations (STAPLE, majority vote) | R35, R36 | Established as *method*; validity depends on independence and unbiasedness of inputs |

**Critical point:** Most automated tools agree with each other partly because they share training labels or atlas conventions (FastSurfer learned FreeSurfer; SynthSeg was trained on label maps sharing FreeSurfer-style definitions). Agreement between them is **not** independent evidence of accuracy (R14, R27).

## 4. MRI acquisition effects (D)
| Factor | Finding | Correctable? | Grade |
|---|---|---|---|
| Field strength 1.5T vs 3T, vendor, upgrades | Introduce systematic volume bias; within-protocol reliability good, across-platform agreement lower (R16) | Partly — harmonisation (R40) for group studies; **not** for an individual patient's absolute value | Established |
| Pulse sequence, voxel geometry, parallel imaging | Affect reliability of subcortical measures (R17) | Partly | Supported |
| Slice thickness / anisotropy (2D clinical) | Partial-volume dominates for a ~1–2 cm³ structure; through-plane resolution of 4–6 mm cannot represent the hippocampal–amygdala border | **Not recoverable** information; SynthSR/SynthSeg (R31, R05, R06) give plausible 1 mm *estimates*, not measurements | Established (physics); Supported (SynthSeg robustness) |
| Intensity non-uniformity | Correctable (N4, R39) | Yes | Established |
| Motion | Degrades boundaries; detection possible (QC metrics), correction retrospectively limited | Detect, mostly not correct | Established |
| Susceptibility (temporal-bone/air interface near medial temporal lobe) | Affects GRE/SWI/EPI-DWI far more than MPRAGE | Not correctable for volumetry | Established |
| 7T | Better internal contrast; B1 inhomogeneity and temporal-lobe signal dropout; research-only | Partly | Supported (R19) |
| Site/scanner effects in cohorts | ComBat-family harmonisation for group statistics (R40) | For groups, yes; for single subject, no | Supported |

## 5. Reproducibility (E)
| Dimension | Summary | Grade | Ref |
|---|---|---|---|
| Test–retest (same scanner) | Whole-amygdala automated volumes are reproducible, but less so than hippocampus | Established | R15, R16, R46 |
| Inter-scanner / inter-vendor | Systematic offsets; harmonisation required for pooled data | Established | R16, R24 |
| Inter-rater (manual) | Good with a trained team and a fixed protocol; poor across protocols | Established | R19, R20, R22 |
| Longitudinal | Within-subject template pipelines reduce variability and bias versus independent cross-sectional runs | Established | R11, R12, R13, R45 |
| Systematic bias vs manual | FreeSurfer and FIRST over-estimate amygdala relative to manual reference protocols | Established | R14, R18 |
| Inter-method consistency | FSL vs FreeSurfer amygdala volumes poorly consistent; can change study conclusions | Supported (preprint) | R27 |
| Nuclei | Large nuclei moderately–well reproducible; small nuclei poor | Supported | R24, R26 |

## 6. Literature evidence table
| Study | Year | Technique | MRI input | Population | Validation | Main findings | Limitations |
|---|---|---|---|---|---|---|---|
| Watson et al. (R21) | 1992 | Manual protocol | 1.5T T1 | Healthy adults | Anatomical correlation | Anatomical basis for amygdala/hippocampal tracing | Old, thick slices |
| Convit et al. (R22) | 1999 | Manual protocol | T1 | Adults | Inter-rater | Reliable separation of amygdala from hippocampal formation | Protocol-specific |
| Fischl et al. (R03) | 2002 | Probabilistic atlas (aseg) | 3D T1 | Adults | vs manual | Whole-brain automated labelling incl. amygdala | Amygdala boundary conventions of training labels |
| Amunts et al. (R23) | 2005 | Cytoarchitecture | Post-mortem histology | Post-mortem brains (n: see paper) | Histology | Probabilistic maps of amygdala subdivisions | MNI-space, group-level |
| Morey et al. (R14) | 2009 | FreeSurfer, FIRST vs manual | 3T T1 | Adults | Manual tracing | Both over-estimate amygdala; FreeSurfer closer than FIRST | Single site, one protocol |
| Jovicich et al. (R16) | 2009 | FreeSurfer | T1 across vendors/field | Multi-site adults | Test–retest | Reliability across sessions/upgrades/vendors/fields; systematic offsets across platforms | Older software versions |
| Wonderlick et al. (R17) | 2009 | FreeSurfer | Varied T1 sequences | Adults | Test–retest | Sequence/voxel/parallel-imaging effects on reliability | Older versions |
| Morey et al. (R15) | 2010 | FreeSurfer, FIRST | T1 | Adults | Scan–rescan | Amygdala less reliable than larger structures | |
| Brabec et al. (R20) | 2010 | Anatomical study | Post-mortem + MRI | Cadaver | Anatomy | Defines anatomical landmarks to explain protocol variance | Small sample |
| Patenaude et al. (R04) | 2011 | FIRST | T1 | Manually labelled training set (n: see paper) | Leave-one-out vs manual | Shape/appearance subcortical segmentation | Amygdala among weaker structures |
| Entis et al. (R19) | 2012 | Manual subregions | Ultra-high-res (research) | Adults | Inter/intra-rater | Reliable subregion protocol at high resolution | Not routine resolution |
| Hanson et al. (R32) | 2012 | Multi-atlas diffeomorphic | T1 | Children/adults | vs manual | Multi-atlas improves amygdala segmentation | Atlas library dependence |
| Guadalupe et al. (R44) | 2014 | FreeSurfer/FIRST asymmetry | T1 | Large cohorts | Test–retest, heritability | Measurement properties of subcortical asymmetry | Method-dependent |
| Mulder et al. (R45) | 2014 | Longitudinal methods | T1 | ADNI-type | Reproducibility | Longitudinal pipelines differ in change-measurement reproducibility | Hippocampus focus |
| Schoemaker et al. (R18) | 2016 | FreeSurfer, FIRST vs manual | T1 | Children | Manual | Over-estimation; weaker agreement for amygdala; method choice matters | Paediatric; corrigendum exists |
| Iglesias et al. (R13) | 2016 | Longitudinal subfields | T1 | Longitudinal cohorts | Sensitivity/reliability | Subject-specific atlas improves longitudinal consistency | Hippocampus-centred |
| Saygin et al. (R01) | 2017 | Ex vivo atlas + Bayesian in vivo | Ex vivo high-res; in vivo T1 (±T2) | Post-mortem + in vivo cohorts | Ex vivo manual; in vivo reliability | Nine-label amygdala atlas in FreeSurfer | Small ex vivo sample; boundaries prior-driven in vivo |
| Quattrini et al. (R24) | 2020 | FreeSurfer nuclei/subfields | 3T T1 multi-site | Healthy adults | Test–retest across sites/vendors | Whole & large nuclei acceptable; small nuclei poor | Reliability only |
| Henschel et al. (R28, R29) | 2020/22 | FastSurfer (DL) | T1 | Multiple datasets | vs FreeSurfer, test–retest | Fast FreeSurfer-like labels; resolution-independent variant | Inherits FreeSurfer definitions |
| Sederevičius et al. (R25) | 2021 | ASEG vs SAMSEG | T1 | Lifespan | Reliability, sensitivity | Structure-dependent differences between pipelines | |
| Isensee et al. (R07) | 2021 | nnU-Net | Any | 23+ public datasets | Challenge benchmarks | Self-configuring baseline matching/exceeding specialised methods | Not amygdala-specific |
| Billot et al. (R05) | 2023 | SynthSeg | Any contrast/resolution | Multiple datasets | vs manual/FreeSurfer labels | Contrast/resolution-agnostic whole-brain segmentation | Output at 1 mm; low-res inputs → estimated boundaries |
| Billot et al. (R06) | 2023 | SynthSeg+ | Clinical heterogeneous | Large clinical archive | QC + vs references | Robust on clinical scans with automated QC | Validation of small structures limited |
| Kahhale et al. (R26) | 2023 | FreeSurfer nuclei | T1 | Adults | Numerical + spatial reliability | Volume reliability ≠ spatial overlap reliability | |
| Isensee et al. (R08) | 2024 | Benchmark | — | Multiple | Rigorous re-benchmark | Well-configured CNN U-Nets remain at least competitive with transformer variants | Benchmarks not amygdala |
| Sadil & Lindquist (R27) | 2024 | FSL vs FreeSurfer | T1 | UK Biobank | Inter-method | Amygdala volumes poorly consistent between tools | **Preprint** |

## 7. Evidence-extraction template (to complete before Phase 1)
`evidence_extraction.csv` columns: `ref_id, structure, method, version, metric (Dice/ICC/bias/LoA), value, CI, n, population, field_strength, page_or_table, extractor, date`.

## 8. Unavailable evidence (explicit)
1. In vivo histological ground truth for amygdala nuclei: **does not exist**.
2. External validation of amygdala volumetry from routine 2D clinical sequences against 3D-T1 manual reference: **sparse; no definitive study identified**.
3. Minimal detectable change for amygdala volume across scanner changes in individuals: **not established**.
4. Normative amygdala nuclei charts with clinical-grade validation: **not identified**.
5. Head-to-head, protocol-matched comparison of SynthSeg, FastSurfer, FreeSurfer 7/8, SAMSEG, FIRST and multi-atlas for amygdala against a single manual protocol: **not identified in this audit**; this is a gap the project itself can fill (Phase 2–3).
