# Data Schema and Provenance

## 1. Principles
Immutable, append-only, content-addressed. Nothing is overwritten: corrections create new versions linked to parents. Provenance modelled on W3C PROV concepts (Entity–Activity–Agent). Directory layout BIDS-compatible (R53) with a `derivatives/` tree per pipeline.

## 2. Storage layout
```
store/
  sourcedata/<study_uid>/dicom/...            (original, read-only, hashed; optional – may stay in PACS)
  rawdata/sub-<pid>/ses-<sid>/anat/*.nii.gz + .json   (dcm2niix output, BIDS)
  derivatives/<tool>-<version>/sub-<pid>/ses-<sid>/...  (algorithm outputs, immutable)
  derivatives/review/sub-<pid>/ses-<sid>/<mask_version_id>.nii.gz  (corrected masks)
  objects/sha256/<hash>                        (content-addressed blobs; above paths may be links)
  db/amygdala.sqlite
```
Identifiers: `pid` = de-identified pseudonym (keyed hash, key held separately); re-identification table stored outside the study store, encrypted, access-controlled.

## 3. Relational schema (SQLite v1 → PostgreSQL)
```
subject(subject_id PK, pseudonym UNIQUE, sex, birth_year_or_age_band, created_at)
study(study_id PK, subject_id FK, study_date_shifted, site_id, scanner_id, created_at)
scanner(scanner_id PK, manufacturer, model, field_strength_T, software_versions, station_hash)
series(series_id PK, study_id FK, series_uid_hash, description, sequence_class, tier,
       mr_acq_type, voxel_x, voxel_y, voxel_z, tr, te, ti, flip, contrast_agent BOOL,
       classification_rule_version, classification_reasons JSON)
file(file_id PK, series_id FK NULL, role{dicom,nifti,sidecar,mask,prob,mesh,report,log},
     path, sha256, bytes, created_at)
software(software_id PK, name, version, container_digest, licence)
model_weights(weights_id PK, software_id FK, name, sha256, training_manifest_id, release_tag)
job(job_id PK, activity_type, inputs JSON[file_id], params JSON, software_id FK, weights_id FK NULL,
    cache_key, status, started_at, finished_at, host, exit_code, log_file_id)
segmentation(seg_id PK, job_id FK, series_id FK, method, label_scheme, mask_file_id, prob_file_id NULL,
             origin{algorithm,manual_from_scratch,manual_correction}, parent_seg_id NULL, created_by)
measurement(meas_id PK, seg_id FK, hemisphere{L,R,both}, structure, quantity{volume_mm3,ai,icv,...},
            value REAL NULL, unit, null_reason NULL, computation_version, is_primary BOOL, created_at)
qc_result(qc_id PK, target_type, target_id, check_code, value, threshold, outcome{pass,flag,fail},
          rule_version, created_at)
qc_state(state_id PK, target_type, target_id, state{ACCEPTED,ACCEPTED_CORRECTED,REVIEW,REJECTED,NOT_COMPARABLE},
         set_by{system,reviewer}, reviewer_id NULL, justification, created_at, supersedes NULL)
reviewer(reviewer_id PK, pseudonym, role, certification JSON)
review_session(review_id PK, reviewer_id FK, seg_id FK, actions JSON, started_at, ended_at, time_spent_s)
export(export_id PK, subject/study scope, format, file_id FK, requested_by, created_at, deid_profile)
split_manifest(manifest_id PK, version, subject_id, split{train,val,test_internal,test_external,retest}, locked_at)
audit_log(event_id PK, ts, actor, action, target, details JSON, prev_hash, hash)   -- hash-chained
```
Pre- and post-correction measurements are separate rows linked through `segmentation.parent_seg_id`.

## 4. Formats
| Artefact | Format |
|---|---|
| Original MRI | DICOM (unchanged) + NIfTI-1/2 `.nii.gz` via dcm2niix with JSON sidecar |
| Masks | NIfTI `.nii.gz` uint8/uint16 label maps in native T1 space; label table JSON; DICOM-SEG for PACS export later |
| Probability maps | NIfTI float32 (or uint8 scaled 0–255 with stated scale) |
| Surfaces | GIfTI `.surf.gii` (VTK `.vtp` for visualisation cache) |
| Metadata | JSON validated against JSON Schema; BIDS sidecars |
| Measurements | DB rows + export CSV/TSV with data dictionary; JSON for machine exchange |
| Reports | PDF (archival, PDF/A) + JSON; DICOM SR later for clinical |
| Logs | Plain text + structured JSON lines |

## 5. Provenance record (per output)
`{entity_hash, generated_by_job, inputs[hashes], software{name,version,container_digest}, weights_hash, params, host, timestamps, operator/reviewer, qc_state}` — exportable as PROV-JSON alongside every export.
