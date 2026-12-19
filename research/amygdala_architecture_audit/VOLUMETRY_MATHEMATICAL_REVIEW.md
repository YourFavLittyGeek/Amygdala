# Volumetry and Mathematical Review

Refs → `REFERENCE_LIBRARY.md`.

## A. Absolute volume
**Binary mask:** `V = N_voxels × |det(A₃ₓ₃)|`, where A is the voxel-to-world affine (NIfTI sform/qform). Use the determinant, not `dx·dy·dz` from the header, to handle shear/oblique affines correctly; assert sform/qform consistency and reject if they disagree beyond tolerance. Compute in the **native space of the mask** (never after resampling unless the resampled mask is the declared output). Store in mm³ (float64), report rounded to 1 mm³ at most (precision ≠ accuracy; display policy below).

**Probabilistic (soft) volume:** `V_p = Σ pᵢ × voxel_volume`.
| Aspect | Hard mask | Probability-weighted |
|---|---|---|
| Interpretability | Directly matches a reviewable, editable outline | No visible counterpart; cannot be manually corrected in a standard editor |
| Partial-volume | Threshold-dependent (0.5) | Can model partial volume better *if* probabilities are calibrated |
| Calibration | Not required | **Required** — DL softmax outputs are typically mis-calibrated; uncalibrated sums are biased |
| Comparability with literature/norms | High (aseg, FIRST, manual are hard) | Low |
| Correction workflow | Natural | Breaks after manual edit |

**Decision:** hard-mask volume is the **primary** measurement. Soft volume may be stored as a secondary diagnostic (difference between hard and soft volume is a useful uncertainty signal). Note: FreeSurfer's `aseg.stats` volume by default applies partial-volume correction in some versions (verify in pinned version; D01/D02 docs) — the platform must compute its own voxel-count volume from the label image *and* record the tool-reported value, and never mix them.

**Failure semantics:** volume is `null` with a reason code when segmentation is missing/failed; **never 0**. A label present with < plausible minimum voxels is a QC failure, not a small amygdala.

## B. Bilateral measurements
`V_L`, `V_R`, `V_total = V_L + V_R`. Left/right are defined in **patient (RAS) space** after verified orientation; never from array index. Each hemisphere has its own QC state; total is null if either side is not ACCEPTED.

## C. Asymmetry
`AI = 200 × (L − R)/(L + R)` (percent of mean). This is the conventional index in large-cohort work (e.g. R44); it is scale-free and symmetric around 0. Interpretation caveats:
1. Its error combines the error of both sides; reliability of AI is lower than of either volume (Established by error propagation; assess locally with test–retest).
2. Population asymmetry for amygdala is small and **method-dependent**; method-specific left/right label biases exist, so AI must be compared only to norms from the same method.
3. Report AI only when both hemispheres are ACCEPTED, with a confidence interval derived from local test–retest SD: `SD_AI ≈ 200·√(R²σ_L² + L²σ_R²)·2/(L+R)²` (delta method; σ from reliability study).
4. Never interpret |AI| below the minimal detectable difference (see F).

## D. Intracranial-volume (head-size) adjustment
| Method | Formula | Assessment |
|---|---|---|
| Proportion | V/ICV | Assumes isometric scaling (V ∝ ICV); amygdala does not scale isometrically in general; induces residual correlation with ICV and spurious sex effects (R41, R42, R43) — **not recommended as primary** |
| Residual (covariance) | V_adj = V − b(ICV − mean ICV), b from a reference (normal) sample | **Recommended for research** (R41, R42); b must come from a defined reference population and be method-specific |
| Allometric (power) | V_adj = V × (mean ICV / ICV)^β, β from log–log regression | Defensible; equivalent spirit to residual; use when β ≠ 1 clearly |
| ICV as covariate in models | — | Preferred in group statistics over pre-adjustment |
| Normative modelling (age, sex, ICV, site) | z = (V − μ(age,sex,ICV,method))/σ(…) | **Preferred for individual-level reporting** (R47 framework); requires a suitable normative sample processed with *the same* pipeline |

ICV estimation is itself method-dependent (FreeSurfer eTIV via Talairach scaling vs segmentation-based TIV from SynthSeg/SAMSEG); record which one. **v1:** report raw volumes + ICV (both methods) + residual-adjusted values only when a reference sample processed by the same pipeline exists; otherwise display "not available". **v3:** normative z-scores.

## E. Morphometry
| Measure | Reliability for a ~1–2 cm³ structure at 1 mm | Grade | Version |
|---|---|---|---|
| Principal axes (PCA of voxel coordinates) | Reasonable | Supported | v2 (exploratory display) |
| Surface area | Strongly mesh/resolution dependent (staircase artefact); requires smoothed marching-cubes with fixed parameters | Emerging | Research |
| Sphericity (π^{1/3}(6V)^{2/3}/A) | Inherits surface-area instability | Emerging | Research |
| Elongation/flatness ratios | Moderate | Emerging | Research |
| Vertex-wise surface deformation (FIRST meshes, SPHARM-PDM R58) | Requires correspondence model and large samples; group-level only | Emerging | Phase 5 |
| Localised shape (LDDMM, etc.) | Research | Speculative for individual use | Phase 5 |

**Decision:** defer shape analysis to Phase 5; never in individual reports before reliability is measured locally.

## F. Longitudinal analysis
- Use within-subject template / longitudinal pipelines (FreeSurfer long stream R11, R12; longitudinal HA R13) rather than independent cross-sectional runs — reduces variance and processing bias (Established; R45 for hippocampus).
- **Measurement error:** from same-day or short-interval test–retest on the *same protocol*: SEM = SD_diff/√2; **MDC95 = 1.96 × √2 × SEM** (= 1.96 × SD_diff). Report change with CI; state "below MDC" when applicable.
- **Scanner/protocol change between time points** invalidates individual change estimates unless a bridging (traveling-subject) calibration exists (R16). Platform must block the change computation (status REVIEW REQUIRED / NOT COMPARABLE) when field strength, vendor, sequence or voxel geometry differ beyond tolerances.
- Express change as annualised % with interval; do not label as "atrophy".

## G. Agreement statistics to be used in validation
Bland–Altman bias and limits of agreement (R50); ICC(2,1) absolute agreement for method comparison and ICC(3,1)/(2,1) for test–retest, reported per Koo & Li (R51); Dice, 95% Hausdorff and average surface distance per Metrics Reloaded (R49); volume metrics must not be judged by Dice alone (small structures → Dice sensitive to boundary voxels).

## H. Display / rounding policy
Store float64; display integer mm³; display AI to 1 decimal; always display method + version + QC state next to each number.
