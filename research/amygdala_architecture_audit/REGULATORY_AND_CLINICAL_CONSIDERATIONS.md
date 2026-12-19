# Regulatory and Clinical Considerations

**Disclaimer:** The committee includes a regulatory specialist perspective but this is not legal advice. Regulatory documents (D09–D14) could not be fetched from the audit environment; references are to document titles that must be checked for current versions.

## 1. Categories
| Category | Definition | Implication |
|---|---|---|
| Research software (RUO) | Used for research; outputs not used for individual patient management | No device regulation; still requires good scientific practice, IRB/ethics, data protection (GDPR/HIPAA) |
| Research decision-support | Shown to clinicians in research context | Risky grey zone — labelled "not for clinical use", no individual diagnostic statements |
| Clinical measurement software | Quantitative output used in patient care | Almost certainly a **medical device** (SaMD) in the US and EU |
| Medical-device software | Intended for diagnosis/monitoring | Requires QMS, clearance/certification |

Software that analyses medical images to produce quantitative measurements for clinical use is generally regulated as a device; FDA's CDS guidance (D09) excludes from the non-device CDS category functions that process or analyse medical images. Brain-MRI volumetry products have reached US market through 510(k) clearance with predicate devices (example product names in the technology comparison; verify each product's 510(k) summary). In the EU, MDR Rule 11 (D12) typically places diagnostic/monitoring software in **Class IIa or higher**.

## 2. Requirements before clinical deployment
- **QMS:** ISO 13485; design controls (FDA 21 CFR 820 now aligned with ISO 13485 via the QMSR — verify effective status).
- **Software life cycle:** IEC 62304 (safety class determination; likely Class B).
- **Risk management:** ISO 14971 — hazards include wrong-side reporting, silent failure (zero volume), misleading normative z-scores, use on unsuitable sequences, overinterpretation of nuclei.
- **Usability:** IEC 62366-1 (summative evaluation of the report and review UI).
- **Health software / product safety:** IEC 82304-1.
- **Cybersecurity:** FDA premarket cybersecurity guidance (D11): SBOM, threat model, secure update, vulnerability management; EU MDCG guidance.
- **AI-specific:** locked vs adaptive models; FDA PCCP guidance (D10) for planned model updates; EU AI Act high-risk obligations for AI medical devices (verify timelines).
- **Clinical evidence:** analytical validation (accuracy vs reference, precision, reproducibility across scanners), clinical validation for the intended use, labelling of limitations, post-market surveillance.
- **Third-party components:** SOUP management under IEC 62304. FreeSurfer/FSL/SynthSeg are **not** cleared medical devices; using them does not transfer any validation — and their licences may prohibit commercial use.

## 3. Design implications now (cheap to do early, expensive later)
Requirements traceability from day one; immutable provenance; deterministic pinned builds; separation of RUO and any future clinical build; risk register started in Phase 1; "Research use only — not for diagnostic use" on all outputs until certified.
