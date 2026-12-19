# Ground Truth and Validation Protocol

## 1. Audit of the proposed strategy ("algorithm-generated masks → expert correction")
Risk: **anchoring bias** — correctors accept algorithm boundaries where the image is ambiguous (exactly the amygdala–hippocampal border), so the "ground truth" inherits the algorithm's definition and the AI later "validates" against itself. Evidence: automated tools have systematic amygdala bias vs manual protocols (R14, R18). Severity: **High**.

**Recommendation (hybrid):**
- **Reference/test sets:** manual segmentation **from scratch** by two independent raters following the locked SOP, adjudicated by a senior neuroanatomist/neuroradiologist. No algorithm masks shown.
- **Training set:** AI-/atlas-initialised + expert correction is acceptable *for efficiency*, provided (a) initialisation source is varied/recorded, (b) a subsample (≥10–15%) is also done from scratch to measure anchoring bias (from-scratch vs corrected volume difference, Bland–Altman).

## 2. Protocol standardisation
SOP with: anatomical definitions per border (§1 of segmentation review), illustrated reference slices, viewing planes (coronal primary, cross-checked sagittal/axial), window/level rules, tool (ITK-SNAP R37 or Slicer R38) and brush settings, handling of pathology/atrophy, rules for uncertain voxels. Version-controlled; any SOP change triggers re-measurement of reliability.

Rater training: practice set → certification threshold on agreement with senior rater (thresholds defined by committee before data seen) → periodic drift checks (re-segment 5–10% blinded).

## 3. Reliability targets (to be pre-registered; values are decisions, not literature claims)
Inter-rater ICC(2,1) absolute agreement for volume, Dice, HD95, Bland–Altman bias. Intra-rater on blinded repeats after ≥2 weeks. The committee does not assert numeric thresholds from literature here (not re-extracted); set them in Phase 0 sign-off using the extracted values from §7 of LITERATURE_REVIEW.

## 4. Expertise requirements
| Task | Required expertise |
|---|---|
| SOP authorship, adjudication | Neuroanatomist or neuroradiologist with MTL experience |
| Whole-amygdala manual tracing | Trained research raters under certification |
| Nuclei | **Not annotatable on routine in vivo MRI**; ex vivo / ≥7T data + neuroanatomist; research collaboration only |
| Shape analysis GT | No direct GT — use derived masks; validation via reproducibility and synthetic deformation phantoms |
| QC review (accept/reject) | Trained reviewer; escalation to neuroradiologist |

## 5. Dataset size — rationale (not a universal number)
- **Reliability study:** ICC precision drives n. For example, to estimate an ICC near 0.9 with a 95% CI half-width of ~0.05 with 2 raters typically requires several tens of subjects (compute with a formal ICC sample-size method at Phase 0; the committee recommends **≥40 subjects × 2 raters** as a planning figure, to be confirmed by calculation).
- **Method-comparison (Bland–Altman):** limits-of-agreement precision ∝ 1/√n; ≥100 pairs gives LoA CI roughly ±0.34·SD (from √(3/n) approximation) — planning figure.
- **nnU-Net development:** single-structure segmentation with nnU-Net can converge with tens of labelled volumes in-domain (R07 includes small-data tasks), but **generalisation is driven by diversity (scanner, vendor, field, age, pathology), not count**. Planning target for the first model: **~150–250 manually labelled subjects** spanning ≥3 vendors, 1.5T and 3T, adult age range, and the target pathologies, plus external sets. Revise after a learning-curve experiment (train on 25/50/100/150 and plot test error) — this experiment is mandatory before scaling annotation.

## 6. Splits (patient-level, locked)
| Split | Planning size | Content | Rules |
|---|---|---|---|
| Training | ~60–70% of internal | Diverse | Patient-grouped; all time points of a patient together |
| Validation (tuning) | ~10–15% | Diverse | Patient-grouped; used for model selection only |
| Internal test (locked) | ~20% (≥40 subjects) | From-scratch double-rated | Frozen before any training; hash-listed; accessed once per release |
| External test | ≥2 independent sites/scanners not in development; ≥40 subjects each (planning) | From-scratch | Different institutions; never used for tuning |
| Test–retest set | ≥20 subjects scanned twice same day (public R46 + local) | | For MDC / reliability |
Split assignment by hashed de-identified patient ID, stratified by site/vendor/age group; split manifests are versioned artefacts. Duplicate/near-duplicate detection (image hash + metadata) to catch re-uploaded studies.

## 7. Validation protocol (per method, per release)
1. Accuracy vs locked manual reference: Dice, HD95, ASSD, volume bias + LoA (R49, R50), stratified by vendor/field/age/pathology.
2. Reliability: test–retest ICC, SEM, MDC.
3. Robustness: performance vs voxel size, motion grade, contrast.
4. Failure analysis: every REJECTED/REVIEW case categorised.
5. Comparison to primary and comparator on *the same* cases; paired statistics.
6. Reporting per CLAIM (R52); results frozen with software + model hashes.
7. Acceptance criteria pre-registered before unblinding test sets.
