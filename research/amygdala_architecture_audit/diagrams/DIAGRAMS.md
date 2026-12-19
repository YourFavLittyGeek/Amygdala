# Diagrams (Mermaid)

## 1. System architecture
```mermaid
flowchart TB
  subgraph Clients
    GUI[PySide6 desktop GUI]
    CLI[CLI / batch]
  end
  subgraph Services
    ORCH[Orchestrator: job DAG, cache, resume]
    REV[Review & correction service]
    REP[Report service]
  end
  subgraph Domain
    ACQ[Acquisition: import, classify, suitability]
    LOC[Localisation: orientation, registration, ICV]
    SEG[Segmentation adapters: FreeSurfer, SynthSeg+, segmentHA, nnU-Net]
    QNT[Quantification: volume, AI, ICV adj, longitudinal]
    QC[Runtime QC + state machine]
  end
  subgraph Infra
    STORE[(Content-addressed store, BIDS)]
    DB[(SQLite/Postgres metadata)]
    PROV[Provenance + audit log]
    RUN[Container runner: Docker/Apptainer]
  end
  VAL[Offline validation toolkit] -.reads.-> DB
  GUI --> ORCH & REV & REP
  CLI --> ORCH
  ORCH --> ACQ --> LOC --> SEG --> QNT --> QC
  SEG --> RUN
  ACQ & LOC & SEG & QNT & QC & REV --> STORE & DB & PROV
```

## 2. MRI acquisition routing
```mermaid
flowchart TD
  IN[DICOM/NIfTI series] --> CL{Rule-based classifier}
  CL -->|3D T1, ≤1.2 mm iso, non-contrast, full MTL coverage| P[Primary quantitative]
  CL -->|3D T1 1.2–1.5 mm or post-contrast; 3D T2 ≤1 mm| S[Secondary quantitative + flag]
  CL -->|hi-res T2, FLAIR, SWI, DWI| SUP[Supporting: refinement / pathology flags]
  CL -->|T2-only, thick 3D, 2D clinical via SynthSeg/SynthSR| EXP[Experimental: research mode only]
  CL -->|2D >3 mm, GRE/SWI/DWI for volumetry, localiser, partial coverage, failed QC| REJ[Not suitable: REJECT with reason]
  P --> PIPE[Segmentation workflow]
  S --> PIPE
```

## 3. Segmentation workflow
```mermaid
flowchart TD
  T1[Primary/secondary T1] --> N4[Orientation check + N4]
  N4 --> FS[FreeSurfer recon-all aseg]
  N4 --> SS[SynthSeg+ robust + QC]
  FS --> HA[segmentHA nuclei v2]
  FS & SS --> CMP[Disagreement metrics vs calibrated offsets]
  CMP --> AQC{Automated QC}
  AQC -->|hard fail| R[REJECTED]
  AQC -->|flags or v1 default| HUM[Human review]
  HUM -->|edit| COR[Corrected mask v+1, parent link]
  HUM -->|accept| A[ACCEPTED]
  COR --> A2[ACCEPTED-CORRECTED]
  A & A2 --> M[Measurements: primary = FreeSurfer or corrected mask]
```

## 4. Validation workflow
```mermaid
flowchart LR
  SOP[Locked SOP] --> R1[Rater 1 from scratch] & R2[Rater 2 from scratch]
  R1 & R2 --> ADJ[Senior adjudication] --> REF[(Reference set)]
  REF --> SPLIT{Patient-level split, hashed, locked}
  SPLIT --> TR[Train/Val] --> MODEL[nnU-Net]
  SPLIT --> IT[Internal test - locked]
  EXT[External sites] --> ET[External test - locked]
  MODEL & FSv[FreeSurfer] & SSv[SynthSeg+] --> EVAL[Metrics: Dice, HD95, bias, LoA, ICC, MDC]
  IT & ET --> EVAL --> REPORT[Release validation report / CLAIM]
```

## 5. Study data schema (ER)
```mermaid
erDiagram
  SUBJECT ||--o{ STUDY : has
  STUDY ||--o{ SERIES : contains
  SCANNER ||--o{ STUDY : acquired_on
  SERIES ||--o{ FILE : stored_as
  SERIES ||--o{ SEGMENTATION : segmented_in
  JOB ||--o{ SEGMENTATION : produces
  SOFTWARE ||--o{ JOB : runs
  MODEL_WEIGHTS ||--o{ JOB : uses
  SEGMENTATION ||--o{ SEGMENTATION : parent_of
  SEGMENTATION ||--o{ MEASUREMENT : yields
  SEGMENTATION ||--o{ QC_STATE : has
  QC_RESULT }o--|| SEGMENTATION : checks
  REVIEWER ||--o{ REVIEW_SESSION : performs
  REVIEW_SESSION }o--|| SEGMENTATION : on
  SUBJECT ||--o{ SPLIT_MANIFEST : assigned
  EXPORT }o--|| STUDY : of
```

## 6. Component dependencies
```mermaid
flowchart LR
  gui --> services
  cli --> services
  services --> domain
  domain --> infra
  domain --> nibabel & simpleitk & pydicom
  infra --> sqlite[(SQLite)]
  infra --> containers[Docker/Apptainer]
  containers --> freesurfer[FreeSurfer]
  containers --> synthseg[SynthSeg]
  containers --> dcm2niix
  containers --> ants[ANTs]
  containers -. phase 4 .-> nnunet[nnU-Net/PyTorch]
  gui --> pyside6[PySide6] & vtk[VTK]
  validation --> domain
  %% rule: gui never imports validation
```
