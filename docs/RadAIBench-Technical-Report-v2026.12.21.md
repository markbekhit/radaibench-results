# RadAIBench: Independent Multi-Modality Radiology AI Benchmark — Technical Methodology and Aggregate Results (v2026.12.21)

**Author:** Dr Mark Bekhit, MBChB, FRANZCR (ORCID: 0000-0002-4505-6943), Specialist Musculoskeletal Radiologist, Brisbane, Australia  
**Release:** v2026.12.21 (21 December 2026)  
**Canonical Leaderboard:** https://radaibench.org/  
**Open Aggregate Repository:** https://github.com/markbekhit/radaibench-results  
**Contact:** mark@radaibench.org  
**Licence:** CC-BY-4.0 (aggregate tables and technical methodology only; upstream datasets retain independent licences)

---

## Abstract

Public evaluations of multimodal artificial intelligence in radiology frequently report strong discrimination (ROC AUC) on narrow, single-finding classification tasks, yet clinicians observe substantially weaker reliability when models draft complete diagnostic reports. **RadAIBench** (`radaibench.org`) is an independent, radiologist-curated public benchmark evaluating frontier multimodal models and open-weight medical foundation models across X-ray, CT, MRI, and radiology dictation on leak-audited, public, de-identified datasets. In release `v2026.12.21`, eight models were evaluated across six core imaging checklist tracks (356 scans), three current-generation frontier models were audited across 140 full clinical reports (70 chest/abdominal CTs and 70 brain MRIs) plus a 20-patient complete-volume longitudinal chest CT priors trial, and seven speech-to-text models were evaluated across 120 synthetic and 42 de-identified real-radiologist dictations. While leading frontier models achieved 0.79–0.87 mean ROC AUC across six narrow imaging checklists (up to 0.95 AUC on limb X-ray fractures), complete clinical reporting remained error-prone: across 140 full CT and brain MRI reports, the strongest model (GPT-6.3 Astra, High effort) produced major clinically actionable errors in 57.1% of reports (72.9% on 70 native 3D CTs; 41.4% on 70 brain MRIs). This technical report documents the release methodology, allowlisted aggregate results, automated adjudication boundaries, honest limitations, and source dataset licences.

*Brand distinction:* RadAIBench (`radaibench.org`) is an independent benchmark and is unrelated to Harrison.ai's *RadBench* or *MAGIC-AI4Med/RadABench*.

---

## 1. Evaluation Design Principles

1. **Public, de-identified datasets only:** Every imaging manifest enforces explicit public dataset provenance URLs and custodian licences prior to model execution. Private clinical audio recordings used for aggregate dictation safety metrics are kept strictly offline and are never redistributed.
2. **Explicit input-protocol labelling:** Contact-sheet slice stacks (e.g., 48 axial slices) and complete native 3D NIfTI volumes are reported separately and never conflated. Earlier sampled-slice runs are preserved under their original protocol scope.
3. **TRIPOD+AI aligned evaluation:** Checklist tracks report discrimination (ROC AUC with case/patient cluster-bootstrapped 95% confidence intervals), probabilistic calibration (Expected Calibration Error and Brier score), and selective abstention coverage.
4. **Separation of checklists from complete clinical reports:** Narrow finding-checklist AUC is reported side-by-side with — and strictly distinct from — complete-report major clinical error rates so isolated classification scores are not mistaken for autonomous reporting readiness.

---

## 2. Evaluation Cohorts and Tracks

| Track / Study Arm | Modality | Cohort Size | Input Protocol | Primary Metrics |
| --- | --- | ---: | --- | --- |
| MSK X-ray Fracture (OrthoFrac-XR v1) | X-ray | 100 scans | Single 2D image (1024 px max edge) | ROC AUC, ECE, Brier, Sens/Spec |
| Chest X-ray Multi-Pathology (ChestX-Det) | X-ray | 120 scans | Single 2D image (1024 px max edge) | Macro ROC AUC, ECE, Brier |
| Lumbar Spine MRI (SPIDER) | MRI | 30 scans | Deterministic multi-slice stack | Macro ROC AUC, ECE, Brier |
| 3T Knee MRI (Stanford SKM-TEA) | MRI | 36 scans | Deterministic multi-slice stack | Macro ROC AUC, ECE, Brier |
| Chest CT Checklist (CT-RATE valid_fixed) | CT | 30 scans | Deterministic slice stack / native 3D ablation | Macro ROC AUC, ECE, Brier |
| Abdominal CT Checklist (Stanford Merlin) | CT | 40 scans | Deterministic slice stack | Macro ROC AUC, ECE, Brier |
| Full CT Clinical Reports (CT-RATE + Merlin) | CT | 70 scans | 48-slice contact sheets & native 16-bit 3D | % error-free, major error rate, 1–5 concordance |
| Brain MRI Full Reports (Forithmus/MR-RATE) | MRI | 70 scans | 48-slice multi-sequence contact sheets (50 abnormal, 20 normal) | % error-free, abnormal % error-free, concordance |
| Longitudinal Chest CT Priors Trial (CT-RATE) | CT | 20 patients (60 runs/arm) | Complete native 3D NIfTI volumes (current + prior) | 3-arm comparison (current only vs. prior images vs. prior images + report) |
| Synthetic & Real Radiology Dictation | Audio | 120 synthetic + 42 real (3.8 h) | Multi-accent synthetic & offline real MSK voice | Clinical safety errors per 100 clinical tokens, WER |

---

## 3. Aggregate Results Summary (v2026.12.21)

### 3.1 Overall 6-Track Imaging Discrimination and Calibration (356 Scans, High Effort)

| Model | Family | Overall AUC | Mean ECE | MSK XR | Chest XR | Lumbar MRI | Knee MRI | Chest CT | Abdo CT |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| GPT-6.3 Astra (High) | OpenAI | **0.8673** | 0.151 | 0.934 | 0.860 | 0.877 | 0.813 | 0.819 | 0.900 |
| GPT-6.2 Astra (High) | OpenAI | **0.8516** | 0.158 | 0.952 | 0.863 | 0.855 | 0.786 | 0.824 | 0.830 |
| GPT-6.2 Sol (High) | OpenAI | **0.8426** | 0.172 | 0.932 | 0.842 | 0.854 | 0.783 | 0.821 | 0.824 |
| Claude Fable 5.2 (High) | Anthropic | **0.7949** | 0.179 | 0.940 | 0.750 | 0.736 | 0.685 | 0.770 | 0.889 |
| Gemini 4 Neon (High) | Google | **0.7946** | 0.165 | 0.922 | 0.779 | 0.783 | 0.696 | 0.796 | 0.792 |
| Claude Opus 5.5 (High) | Anthropic | **0.7811** | 0.185 | 0.949 | 0.742 | 0.744 | 0.667 | 0.759 | 0.825 |
| Claude Sonnet 5.5 (High) | Anthropic | **0.7515** | 0.190 | 0.900 | 0.759 | 0.625 | 0.664 | 0.766 | 0.796 |
| MedGemma 2 26B MoE (Thinking) | Google Health AI | **0.6598** | 0.259 | 0.789 | 0.713 | 0.614 | 0.653 | 0.620 | 0.570 |

### 3.2 Complete Clinical Report Major-Error Audit (140 Scans: 70 Native 3D CT + 70 Brain MRI)

Full clinical reports (Findings and Impression) were drafted blindly without access to the reference radiologist report and audited automatically (`claude-opus-5-5` judge) for missed clinically actionable findings, fabricated abnormalities, and wrong anatomical location or laterality.

| Model | Total Scans | CT Error-Free (n=70) | Brain MRI Error-Free (n=70) | Brain MRI Abnormal Error-Free (n=50) | Combined Error-Free (n=140) | Major Error Rate | Mean Concordance (1–5) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| GPT-6.3 Astra (High) | 140 | 27.1% | 58.6% | 50.0% | **42.9%** | 57.1% | 3.54 |
| Claude Fable 5.2 (High) | 140 | 28.6% | 40.0% | 34.0% | **34.3%** | 65.7% | 3.10 |
| Gemini 4 Neon (High) | 140 | 11.4% | 48.6% | 36.0% | **30.0%** | 70.0% | 2.98 |

---

## 4. Automated Adjudication Boundaries and Honest Limitations

- **Automated judge vs. human radiologist review:** Full-report error counts in `v2026.12.21` were scored by an automated clinical judge (`claude-opus-5-5`) against the reference clinical reports. While the judge ignores benign stylistic differences and minor incidental variations, it remains an LLM evaluator (and shares the Anthropic model family with Claude Fable 5.2). Prospective blinded human-radiologist reader arms are designed and registered separately.
- **Moderate cohort denominators:** Track sizes range from n=20 (longitudinal 3D CT priors) and n=70 (full CT and brain MRI reports) to n=100–120 (X-ray tracks). Every cited figure must retain its exact denominator and scan protocol.
- **Public dataset contamination risk:** All imaging cohorts derive from publicly accessible benchmarks and test splits. Deterministic manifest hashing and blinded evaluation IDs enforce fair cross-model comparisons, but cannot rule out upstream pre-training exposure.
- **Volume access vs. uniform voxel inspection:** Native 3D tracks provide full NIfTI volumes rather than sampled slices; access to the full volume does not prove that a model inspected every voxel uniformly.
- **Report-mined labels:** CT-RATE checklist labels derive from clinical text extraction and carry standard report-mining caveats.
- **Clinical safety boundary:** RadAIBench is a research evaluation benchmark only. It is **not** a medical device, regulatory validation, or clinical decision support tool, and benchmark performance does not establish safety for unsupervised clinical deployment.

---

## 5. Privacy Boundary and Source Dataset Licences

No raw medical images, DICOM/NIfTI volumes, clinical reports, case identifiers, individual model predictions, private audio recordings, or unpublished manuscript models are distributed in RadAIBench's public releases. Researchers reproducing any track must obtain each dataset directly from its original custodian under its independent licence:

| Track | Source Dataset | Upstream Licence | Provenance URL |
| --- | --- | --- | --- |
| `xray_msk_fracture` | OrthoFrac-XR v1 | CC-BY-4.0 | https://doi.org/10.6084/m9.figshare.32021085.v1 |
| `xray_chest_multi` | ChestX-Det (test split) | Apache-2.0 | https://github.com/Deepwise-AILab/ChestX-Det-Dataset |
| `mri_lumbar_spider` | SPIDER Lumbar MRI | CC-BY-4.0 | https://doi.org/10.5281/zenodo.10159290 |
| `mri_knee_skm_tea` | Stanford SKM-TEA 3T Knee MRI | Stanford Research Use Agreement | https://stanford.redivis.com/datasets/5r8z-achpw6q4f |
| `ct_chest_rate` | CT-RATE `valid_fixed` | CC-BY-NC-SA-4.0 | https://huggingface.co/datasets/ibrahimhamamci/CT-RATE |
| `ct_abdomen_merlin` | Stanford Merlin ED Abdominal CT | Stanford Research Use Agreement | https://doi.org/10.57761/jgnb-5m88 |
| `mri_brain_rate` | Forithmus/MR-RATE (test split) | CC-BY-NC-SA-4.0 | https://huggingface.co/datasets/Forithmus/MR-RATE |
| `dictation_real_voice` | 42 de-identified MSK dictations | Private offline audio (aggregate scores only) | https://radaibench.org/#methodology |
| `dictation_rad_v2` | 120 synthetic multi-accent reports | CC-BY-4.0 | https://radaibench.org/#methodology |

---

## 6. References

1. Bekhit M. *RadAIBench: Independent Multi-Modality Radiology AI Benchmark (v2026.12.21).* 2026. https://radaibench.org/ and https://github.com/markbekhit/radaibench-results
2. Collins GS, Moons KGM, Dhiman P, et al. TRIPOD+AI statement: updated guidance for reporting clinical prediction models that use regression or machine learning methods. *BMJ*. 2024;385:e078378.
3. Lo et al. Audit of automated abdominal CT reporting on Stanford Merlin. *American Journal of Roentgenology (AJR)*. Nov 2026. PMID: 43084268.
4. Hamamci IE, Er S, Almas F, et al. Developing generalist foundation models from a multimodal dataset for 3D computed tomography (CT-RATE). 2024. https://huggingface.co/datasets/ibrahimhamamci/CT-RATE
5. Blankemeier L, Cohen JP, Kumar A, et al. Merlin: A Vision Language Foundation Model for 3D Computed Tomography. Stanford AIMI. https://doi.org/10.57761/jgnb-5m88
6. Desai AD, Schmidt AM, Rubin EB, et al. SKM-TEA: A Dataset for Accelerated MRI Reconstruction with Dense Image Labels for Quantitative Clinical Evaluation. Stanford AIMI. https://stanford.redivis.com/datasets/5r8z-achpw6q4f
7. van der Graaf JW, van Hooff ML, Buckens CFM, et al. Lumbar spine segmentation in MR images: a dataset and a public benchmark (SPIDER). *Scientific Data*. 2024. https://doi.org/10.5281/zenodo.10159290
8. Liu J, Lian J, Yu Y. ChestX-Det10 / ChestX-Det: Chest X-ray disease detection dataset. https://github.com/Deepwise-AILab/ChestX-Det-Dataset
9. Forithmus. MR-RATE: Non-contrast Brain MRI report benchmark dataset. https://huggingface.co/datasets/Forithmus/MR-RATE
10. OrthoFrac-XR v1 musculoskeletal radiograph fracture dataset. https://doi.org/10.6084/m9.figshare.32021085.v1
