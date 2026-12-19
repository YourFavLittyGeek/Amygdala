# Critical Design Challenges (Independent Critique)

Severity: Critical / High / Moderate / Low. "Arch?" = changes the architecture.

| # | Issue | Why it matters | Evidence | Severity | Correction | Arch? |
|---|---|---|---|---|---|---|
| 1 | **No declared anatomical definition of "amygdala"** | Volumes differ by protocol more than by scanner; impossible to validate accuracy without a reference definition | R20, R21, R22, R14 | **Critical** | Lock a written manual SOP first; express every tool as bias vs SOP | Yes |
| 2 | **Training the own AI model before a manual reference dataset exists** | Model learns tool bias; validation becomes circular | R28 (FastSurfer reproduces FreeSurfer), R14 | **Critical** | Manual reference + locked test set precede any training | Yes (re-orders phases) |
| 3 | **Treating algorithm agreement as correctness / majority vote** | FreeSurfer, FastSurfer, SynthSeg share label conventions; correlated errors; FSL–FS amygdala disagree anyway | R27, R35 (independence assumption), R14 | **Critical** | Disagreement = QC trigger only; accuracy only vs manual reference | Yes |
| 4 | **Supporting "all MRI sequences" in v1** | 2D/GRE/DWI cannot carry the needed boundary information; creates false precision | Physics; R05, R06, R31 limitations | **High** | v1: 3D T1 only; tiered hierarchy; others context/reject | Yes |
| 5 | **Nuclei-level volumes from routine MRI presented as anatomy** | Internal borders are prior-driven; small nuclei unreliable | R01, R24, R26 | **High** | Label "atlas-estimated", research only, grouped/large nuclei by default, v2 | Yes (scope) |
| 6 | **FSL FIRST as independent validation** | Different definition, weaker amygdala agreement, non-commercial licence | R14, R18, R27, D04 | Moderate | Remove from default; optional research comparator | Yes |
| 7 | **FastSurfer/SynthSeg counted as independent of FreeSurfer** | Shared label lineage | R28, R05 | High | Independence table; only manual reference is independent | No (policy) |
| 8 | **Probability-weighted volume as primary** | Calibration-dependent, not editable, not comparable | VOLUMETRY §A | Moderate | Hard mask primary; soft volume as diagnostic | No |
| 9 | **V/ICV ratio adjustment** | Non-isometric scaling ⇒ bias, spurious sex effects | R41, R42, R43 | High | Residual/allometric; normative modelling for individuals | No |
| 10 | **Five engines mixing runtime QC with method validation; provenance not first-class** | Blurs responsibilities; validation must be offline and release-gated | — (design reasoning) | Moderate | Layered architecture; separate validation toolkit; provenance infra | Yes |
| 11 | **Building own longitudinal method** | Mature within-subject template pipelines exist | R11, R12, R13, R45 | Moderate | Use FreeSurfer longitudinal; add comparability gate | Yes (scope) |
| 12 | **Shape analysis early** | Surface measures unstable at 1 mm for small structures; needs large samples | R58; VOLUMETRY §E | Moderate | Defer to Phase 5 | Yes (scope) |
| 13 | **Licensing assumed free** | FreeSurfer/FSL terms, dataset DUAs can block commercial use | D02, D04 | **High** | Legal review in Phase 0; containerised tools obtained by user; check DUAs before training | Yes |
| 14 | **Windows as equal target** | FreeSurfer/FSL not native on Windows | D01/D02 platform docs | Moderate | Linux-first worker; Windows GUI + WSL2/containers | Yes |
| 15 | **Single-subject normative claims without matching norms** | z-scores invalid if norm built with different method/scanner | R16, R47 | High | No z-scores until method-matched norms; display "not available" | No |
| 16 | **Longitudinal change without measurement error** | Small % changes within noise; scanner change biases | R16, R45 | High | MDC from test–retest; NOT COMPARABLE gate | No |
| 17 | **"50 or 100 scans" style dataset assumptions** | Generalisation depends on diversity, not count | R07, R08 | Moderate | Learning-curve experiment; diversity-stratified sampling | No |
| 18 | **Local desktop as the only deployment** | Fine for v1 single-patient; poor for cohorts/multi-centre, GPU sharing, audit | — | Low–Moderate | Headless CLI/worker core from day one; desktop GUI is one client | Yes (minor) |
| 19 | **Missing L/R / orientation safeguards** | Wrong-side reporting is a top clinical hazard | Q2 | High | Mandatory orientation checks + flip test | No |
| 20 | **Zero-volume on failure risk** | Silent corruption of statistics | — | High | Null + reason code invariant tested | No |
| 21 | **Regulatory intent unstated** | Retrofitting QMS is costly | D09–D14 | Moderate | Declare RUO; maintain traceability and risk file from Phase 1 | No |
