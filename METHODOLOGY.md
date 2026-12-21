# RadAIBench Methodology & Limitations (`v2026.12.21`)

## 1. Objective & Design Principles

RadAIBench evaluates frontier multimodal foundation models and released open-weight medical AI models on clinically realistic radiology tasks across X-ray, CT, MRI, and radiology dictation. Every track follows four rules:

1. **Public, de-identified imaging datasets only:** Every imaging manifest locks explicit public dataset provenance URLs and licences before any model call. Private clinical recordings are never distributed.
2. **Input-protocol transparency:** Evaluations explicitly distinguish fixed 2D/slice-stack contact-sheet protocols from complete native 3D NIfTI volume protocols. Earlier sampled-slice runs are preserved with their original input labels and are never presented as equivalent to a scrollable 3D PACS read.
3. **TRIPOD+AI aligned metrics:** Checklist tracks report discrimination (ROC AUC with case/patient cluster-bootstrapped 95% confidence intervals), calibration (Expected Calibration Error and Brier score), and selective abstention coverage alongside accuracy.
4. **Separation of narrow checklists from full clinical reporting:** Narrow finding-checklist AUC is reported separately from full-report error rates so headline classification scores are never mistaken for end-to-end reporting readiness.

## 2. Evaluation Tracks

- **6 Core Imaging Checklist Tracks (356 public scans total):** MSK X-ray Fracture (OrthoFrac-XR v1), Chest X-ray Multi-Pathology (ChestX-Det), Lumbar Spine MRI Degeneration (SPIDER), 3T Knee MRI Multi-Pathology (Stanford SKM-TEA), Chest CT Multi-Abnormality (CT-RATE `valid_fixed`), and Emergency Department Abdominal CT Multi-Pathology (Stanford Merlin test split).
- **Full Clinical CT Report Audit (70 scans: 30 CT-RATE Chest CT + 40 Merlin Abdominal CT):** Models draft a full structured Findings + Impression report without access to the ground-truth report. Evaluated under both 48-slice contact sheets and complete native 3D volume ablation (`native_3d_ct_ablation`).
- **Brain MRI Full Report Audit (70 scans: 50 abnormal + 20 normal, Forithmus/MR-RATE test split):** Evaluates non-contrast multi-sequence brain MRI full reporting on 48-slice contact sheets.
- **Complete-Volume Longitudinal Chest CT Priors Trial (20 patients: 15 interval-change + 5 stable controls, median 84-day interval, median 236 native current slices):** Tests 3-arm longitudinal reporting with complete native 3D NIfTI volumes.
- **Radiology Dictation Safety Tracks:** Evaluates speech-to-text models on 120 synthetic multi-accent reports (AU/NZ/UK/US) and 42 de-identified real-radiologist MSK dictations (3.8 hours; private audio kept strictly offline — aggregate clinical safety scores only), measuring clinically consequential errors (laterality swaps, negation flips, spinal levels, measurements/units) alongside WER.

## 3. Automated Judging & Adjudication Boundaries

Full-report clinical error rates in this release were scored using an automated clinical judge (`claude-opus-5-5`) comparing blinded candidate drafts against the reference radiologist reports for missed actionable findings, fabricated abnormalities, and wrong anatomical locations. Automated judging is explicitly distinguished from independent multi-radiologist human adjudication; prospective blinded human-reader arms are designed and registered separately.

## 4. Honest Limitations

- **Moderate cohort sizes:** Track sizes range from n=20 (longitudinal 3D priors) and n=70 (full CT and brain MRI reports) to n=100 (fracture X-ray). Confidence intervals and exact denominators must accompany any cited figure.
- **Public dataset contamination risk:** Publicly released datasets (CT-RATE, ChestX-Det, SPIDER, OrthoFrac-XR, MR-RATE, Merlin, SKM-TEA) carry inherent risk of partial exposure during frontier model pre-training. RadAIBench uses official test splits, blinded evaluation IDs, and deterministic manifest hashing, but cannot guarantee zero upstream pre-training exposure.
- **Sampling vs. full 3D access:** Contact-sheet tracks evaluate fixed slice subsets; complete-volume native 3D trials provide full NIfTI volume access, though access to a complete file does not guarantee that a model inspected every voxel uniformly.
- **Report-mined labels:** CT-RATE checklist labels derive from clinical reports and carry the known limitations of report-mined ground truth.
- **No deployment safety claim:** High scores on any track do not validate unsupervised clinical deployment.

## 5. Versioning & Citation

Quote the exact release version (`v2026.12.21`) and specific track denominator whenever citing RadAIBench figures. See `CITATION.cff` for standard BibTeX / APA attribution.
