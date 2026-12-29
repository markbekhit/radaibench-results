# RadAIBench Methodology & Limitations (`v2026.12.29`)

## 1. Objective & Design Principles

RadAIBench evaluates frontier multimodal foundation models and released open-weight medical AI models on clinically realistic radiology tasks across X-ray, CT, MRI, and radiology dictation. Every track follows four rules:

1. **Public, de-identified imaging datasets only:** Every imaging manifest locks explicit public dataset provenance URLs and licences before any model call. Private clinical recordings are never distributed.
2. **Input-protocol transparency:** Evaluations explicitly distinguish fixed 2D/slice-stack contact-sheet protocols from complete native 3D NIfTI volume protocols. Archived slice-stack runs are preserved with their original input labels (`archived_slice_stack`) and are never conflated with complete native 3D runs.
3. **TRIPOD+AI aligned metrics:** Checklist tracks report discrimination (ROC AUC with case/patient cluster-bootstrapped 95% confidence intervals), calibration (Expected Calibration Error and Brier score), and selective abstention coverage alongside operating-point accuracy.
4. **Separation of narrow checklists from full clinical reporting:** Narrow finding-checklist AUC is reported separately from full-report error rates so headline classification scores are never mistaken for end-to-end reporting readiness.

## 2. Evaluation Tracks (`v2026.12.29`)

- **6 Core Imaging Checklist Tracks (356 public scans total):** MSK X-ray Fracture (OrthoFrac-XR v1), Chest X-ray Multi-Pathology (ChestX-Det), Lumbar Spine MRI Degeneration (SPIDER), 3T Knee MRI Multi-Pathology (Stanford SKM-TEA), Chest CT Multi-Abnormality (CT-RATE `valid_fixed`), and Emergency Department Abdominal CT Multi-Pathology (Stanford Merlin test split). Active rows reflect native 3D volumetric evaluation on CT/MRI; earlier 48-slice contact-sheet cohorts are retained in `archived_slice_stack`.
- **Full Clinical Report Audit (140 scans: 70 CT + 70 Brain MRI):** Models draft complete structured Findings + Impression reports without access to reference reports across 30 CT-RATE chest CTs, 40 Stanford Merlin abdominal CTs, and 70 Forithmus/MR-RATE non-contrast brain MRIs (50 abnormal + 20 normal).
- **Native 3D CT Ablation & Complete-Volume Longitudinal Chest CT Priors Trial:** Paired comparisons of 48-slice contact sheets vs. complete native 3D NIfTI volumes, plus a 20-patient 3-arm longitudinal chest CT trial (15 interval-change + 5 stable controls).
- **Radiology Dictation Safety Tracks (24 speech-to-text models):** Evaluates medical and general ASR models on 120 synthetic multi-accent reports (AU/NZ/UK/US) and 42 de-identified real-radiologist MSK dictations (3.8 hours; raw private audio stays strictly offline — aggregate clinical safety scores only), measuring clinically consequential errors (laterality swaps, negation flips, spinal levels, measurements/units) alongside WER.

## 3. Automated Multi-Judge Panel & Adjudication Boundaries

Full-report clinical error rates in `v2026.12.29` are adjudicated by a **3-family blinded majority judge panel (Claude Opus 5.6, GPT-6.3 Astra, Gemini 4 Neon)** comparing blinded candidate drafts against reference radiologist reports for missed actionable findings, fabricated abnormalities, and wrong anatomical locations. Inter-judge agreement (Fleiss' kappa and pairwise Cohen's kappa) and out-of-family 2-judge sensitivity checks are published alongside headline scores (`v2_judge_ct70` and `v2_judge_brain70`). Automated judging is explicitly distinguished from independent multi-radiologist human adjudication; prospective blinded human-reader arms are designed and registered separately.

## 4. Honest Limitations

- **Moderate cohort sizes:** Track sizes range from n=20 (longitudinal 3D priors) and n=70 (full CT and brain MRI reports) to n=100 (fracture X-ray) and n=120 (synthetic dictation). Confidence intervals and exact denominators must accompany any cited figure.
- **Public dataset contamination risk:** Publicly released datasets carry inherent risk of partial exposure during frontier model pre-training. RadAIBench uses official test splits, blinded evaluation IDs, and deterministic manifest hashing, but cannot guarantee zero upstream pre-training exposure.
- **Sampling vs. full 3D access:** Contact-sheet tracks evaluate fixed slice subsets; native 3D trials provide complete NIfTI volume access, though file access does not guarantee uniform voxel-level inspection.
- **Report-mined labels:** CT-RATE checklist labels derive from clinical reports and carry the known limitations of report-mined ground truth.
- **No deployment safety claim:** High scores on any track do not validate unsupervised clinical deployment.

## 5. Versioning & Citation

Quote the exact release version (`v2026.12.29`) and specific track denominator whenever citing RadAIBench figures. See `CITATION.cff` for standard BibTeX / APA attribution.
