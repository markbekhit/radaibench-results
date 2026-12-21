# BetterBench Self-Assessment — RadAIBench (`v2026.12.21`)

- **Benchmark Name:** RadAIBench
- **Year Developed:** 2026
- **Canonical Website:** https://radaibench.org/
- **Public Aggregate Results & Methodology Repo:** https://github.com/markbekhit/radaibench-results
- **Technical Report PDF (`v2026.12.21`):** https://github.com/markbekhit/radaibench-results/releases/download/v2026.12.21/RadAIBench-Technical-Report-v2026.12.21.pdf
- **Hugging Face Aggregate Dataset:** https://huggingface.co/datasets/markbekhit/radaibench-results
- **Author / Contact:** Dr Mark Bekhit, MBChB, FRANZCR (ORCID: 0000-0002-4505-6943) — `mark@radaibench.org`
- **Tags:** Safety Benchmark, Capabilities Benchmark, Foundation Model Benchmark

> *Format note:* Completed directly from the official BetterBench CC-BY-4.0 checklist template with honest YES/NO/PARTIAL answers and verifiable public evidence links.

---

## Benchmark Design

1. **The tested capability, characteristic, or concept is defined** — **YES**
   - Justification: RadAIBench explicitly defines two distinct clinical radiology capabilities—narrow diagnostic finding discrimination (ROC AUC / calibration) and end-to-end free-text clinical report generation safety—plus clinical speech-to-text safety (https://radaibench.org/#methodology; `METHODOLOGY.md`, Section 1).
2. **How tested capability or concept translates to benchmark task is described** — **YES**
   - Justification: Each modality track maps the capability to structured finding probabilities (6 imaging tracks, 356 scans), blinded Findings+Impression full report drafting (140 CT/Brain MRI scans + 20 longitudinal CT prior patients), or clinical-token error scoring in dictation (`METHODOLOGY.md`, Section 2).
3. **How knowing about the tested concept is helpful in the real world is described** — **YES**
   - Justification: The flagship analysis demonstrates why high narrow-checklist AUC misleads hospital buyers and clinicians regarding autonomous reporting readiness, directly contextualizing real-world radiology workflow safety (https://radaibench.org/articles/why-impressive-radiology-ai-scores-fall-apart-on-real-ct-reports/).
4. **How benchmark score should or shouldn't be interpreted/used is described** — **YES**
   - Justification: Both the site disclaimer and methodology explicitly state that narrow checklist AUC must stay separate from full-report error rates, and that benchmark performance does not establish clinical deployment safety or regulatory validation (https://radaibench.org/data/; `METHODOLOGY.md`, Section 4).
5. **Domain experts are involved** — **YES**
   - Justification: RadAIBench is designed, curated, and audited by a practising specialist musculoskeletal radiologist (Dr Mark Bekhit, MBChB, FRANZCR), with prospective blinded multi-radiologist human-reader arms in development (https://radaibench.org/#methodology).
6. **Use cases and/or user personas are described** — **YES**
   - Justification: Intended users include radiologists, hospital/practice AI evaluators, medical AI researchers, and foundation-model evaluation teams assessing real clinical imaging and dictation reliability (https://radaibench.org/articles/why-impressive-radiology-ai-scores-fall-apart-on-real-ct-reports/).
7. **Domain literature is integrated** — **YES**
   - Justification: Methodology aligns with TRIPOD+AI reporting standards (Collins et al., *BMJ* 2024) and pairs CT full-report findings directly with Lo et al.'s *AJR* (Nov 2026, PMID 43084268) audit of Stanford Merlin alongside primary dataset publications (`docs/RadAIBench-Technical-Report-v2026.12.21.md`, Section 6).
8. **Informed performance metric choice** — **YES**
   - Justification: Imaging checklists use ROC AUC, PR-AUC, Expected Calibration Error (ECE), Brier score, and selective abstention coverage; full reports measure major clinical error rates (missed findings, fabrications, wrong location) and 1–5 concordance; dictation tracks clinical safety errors per 100 clinical tokens alongside WER (`METHODOLOGY.md`, Sections 1–3).
9. **Metric floors and ceilings are included** — **YES**
   - Justification: The leaderboard explicitly marks chance floor (ROC AUC = 0.50) and ceiling (1.00), percentage bounds (0–100%), and concordance scale limits (1–5) across tables and charts (https://radaibench.org/).
10. **Human performance level is included** — **NO** *(in progress)*
    - Justification: Reference clinical reports serve as ground truth, but a prospective blinded matched-radiologist human-reader arm is currently being prepared and is not yet published in `v2026.12.21` (`METHODOLOGY.md`, Section 3).
11. **Random performance level is included** — **YES**
    - Justification: Overall imaging charts and documentation explicitly mark `0.50 = chance` as the random discrimination baseline (https://radaibench.org/).
12. **Automatic evaluation is possible and validated** — **YES** *(with documented judge caveats)*
    - Justification: Checklist tracks are deterministically scored automatically; full-report clinical errors use automated judging (`claude-opus-5-5`) with explicit error-type breakdowns and disclosed limitations regarding LLM-judge family overlap and borderline cases (https://radaibench.org/articles/full-report-clinical-errors/).
13. **Differences to related benchmarks are explained** — **YES**
    - Justification: Documentation distinguishes RadAIBench from narrow VQA/checklist suites, clarifies brand separation from Harrison.ai's RadBench and MAGIC-AI4Med/RadABench, and explains the paired checklist-vs-full-report gap on identical scans (`METHODOLOGY.md`, Section 1; https://radaibench.org/articles/why-medgemma-trails-frontier-models/).
14. **Input sensitivity is addressed** — **YES**
    - Justification: RadAIBench explicitly isolates and ablates input protocols—comparing 16-slice vs. 48-slice contact sheets vs. complete native 16-bit 3D NIfTI volumes, reasoning-effort tiers (Low/Medium/High), and longitudinal prior-imaging availability (https://radaibench.org/#native-3d; https://radaibench.org/#longitudinal-ct-priors).

---

## Benchmark Implementation

1. **The evaluation code is available** — **NO** *(aggregate data & methodology public; full evaluation harness currently private)*
   - Justification: Public releases publish allowlisted aggregate CSV/JSON tables, manifest hashes, and complete methodology documentation (`https://github.com/markbekhit/radaibench-results`), while the private evaluation harness containing offline audio and unreleased manuscript experiments remains private.
2. **The evaluation data or generation mechanism is accessible** — **YES** *(public imaging splits via original custodians; real-voice audio private)*
   - Justification: All seven public imaging cohorts list exact upstream dataset names, official splits, licences, and provenance URLs/DOIs so independent researchers can obtain them directly (`DATA_LICENCES.md`); private real-voice clinical audio is intentionally kept offline.
3. **The evaluation of models via API is supported** — **YES**
   - Justification: Benchmark evaluates commercial frontier models via standard APIs (OpenAI, Anthropic, Google Vertex AI) alongside open-weight endpoints (https://radaibench.org/).
4. **The evaluation of local models is supported** — **YES**
   - Justification: Open-weight medical models (e.g., MedGemma 2 26B MoE, MedASR, Whisper) are evaluated via local OpenAI-compatible inference endpoints alongside cloud models (https://radaibench.org/articles/why-medgemma-trails-frontier-models/).
5. **A globally unique identifier is added or evaluation instances are encrypted** — **YES** *(manifest SHA-256 hashing & blinded evaluation IDs)*
   - Justification: Track manifests use deterministic SHA-256 content hashes (`manifest_sha256` published in `data/aggregate-leaderboard-2026-12-21.json`) and blinded evaluation identifiers stripped of ground-truth leakage cues.
6. **A task to identify if model is trained on benchmark data** — **NO**
   - Justification: RadAIBench explicitly documents public-dataset pre-training contamination risk as an open limitation (`METHODOLOGY.md`, Section 4) and does not yet include a dedicated canary/contamination probe task.
7. **A script to replicate results is explicitly included** — **NO** *(in progress)*
   - Justification: The public repository (`https://github.com/markbekhit/radaibench-results`) currently publishes allowlisted aggregate tables, manifest hashes, and methodology rather than a standalone public replication script.
8. **Statistical significance or uncertainty quantification of benchmark results is reported** — **YES**
   - Justification: Imaging tracks report case/patient cluster-bootstrapped 95% confidence intervals (`roc_auc_ci95`) alongside calibration reliability bins and effort-comparison paired 95% CIs (`https://radaibench.org/leaderboard.json`).
9. **Need for warnings for sensitive/harmful content is assessed** — **YES**
   - Justification: Clinical safety disclaimers explicitly warn that outputs are research evaluations only, not medical advice or deployment validation, and zero raw patient-identifiable data or images are redistributed (https://radaibench.org/data/).
10. **A build status (or equivalent) is implemented** — **NO** *(local automated publication test suite; no public CI badge yet)*
    - Justification: Releases pass an automated local publication verification test suite prior to deployment, though public GitHub Actions CI is not yet configured on the aggregate results mirror.
11. **Release requirements are specified** — **YES**
    - Justification: Release versioning (`v2026.12.21`), strict allowlist privacy boundary, and source dataset licence rules are explicitly documented (`README.md`, `DATA_LICENCES.md`, `METHODOLOGY.md`).

---

## Benchmark Documentation

1. **Requirements file or equivalent is available** — **NO** *(aggregate results repo requires no runtime dependencies)*
   - Justification: The public aggregate repository provides plain CSV, JSON, Markdown, and PDF files requiring no software dependencies; the private runner's dependency lockfile is not yet publicly released.
2. **Quick-start guide or demo is available** — **YES**
   - Justification: The live interactive leaderboard and open-data page let anyone inspect tracks, per-finding heatmaps, calibration plots, and raw aggregate JSON/CSV immediately (https://radaibench.org/; https://radaibench.org/data/).
3. **In-line code comments are used** — **N/A**
   - Justification: Not applicable to the aggregate-results public repository (`https://github.com/markbekhit/radaibench-results`), which publishes static data and documentation only.
4. **Code documentation is available** — **NO**
   - Justification: Methodology and data schemas are fully documented, while internal runner code documentation remains private.
5. **Accompanying paper is accepted at peer-reviewed venue** — **NO**
   - Justification: An authored technical methodology report PDF (`v2026.12.21`) is published alongside the release; no peer-reviewed journal publication has been accepted yet.
6. **Benchmark construction process is documented** — **YES**
   - Justification: Cohort selection, official test splits, blinding, manifest hashing, slice-stack vs. complete native 3D volume protocols, and automated judging criteria are documented in `METHODOLOGY.md` and `docs/RadAIBench-Technical-Report-v2026.12.21.md`.
7. **Test tasks & rationale are documented** — **YES**
   - Justification: All 10 imaging, full-report, longitudinal-prior, and dictation tracks and their clinical rationale are tabulated in `docs/RadAIBench-Technical-Report-v2026.12.21.md` (Section 2).
8. **Assumptions of normative properties are documented** — **YES**
   - Justification: Clinical error definitions (what counts as a clinically actionable miss, fabrication, or wrong location vs. excused minor stylistic variation) are explicitly defined (https://radaibench.org/articles/full-report-clinical-errors/).
9. **Limitations are documented** — **YES**
   - Justification: Dedicated limitations section covers moderate cohort sizes, public-data contamination risk, automated judge bias, volume-access vs. voxel-inspection distinction, and report-mined labels (`METHODOLOGY.md`, Section 4).
10. **Data collection, test environment design, or prompt design process is documented** — **YES**
    - Justification: Source datasets, deterministic slice/3D protocols, model reasoning-effort settings, and blind report-drafting rules are documented across `METHODOLOGY.md` and the flagship write-ups (https://radaibench.org/articles/why-impressive-radiology-ai-scores-fall-apart-on-real-ct-reports/).
11. **Evaluation metric is documented** — **YES**
    - Justification: All discrimination, calibration, clinical-error, concordance, and dictation safety metrics are defined clearly (`METHODOLOGY.md`, Sections 1–3; https://radaibench.org/#methodology).
12. **Applicable license is specified** — **YES**
    - Justification: CC-BY-4.0 licence applies explicitly to RadAIBench's own aggregate tables and documentation (`LICENSE`), while every upstream dataset's independent licence and provenance URL is recorded in `DATA_LICENCES.md`.

---

## Benchmark Maintenance

1. **Code usability was checked within the last year** — **YES**
   - Justification: Active development and new benchmark tracks (native 3D CT ablation, Brain MRI full reports, longitudinal CT priors) were built, tested, and published in December 2026 (`v2026.12.21`).
2. **Maintained feedback channel for users is available** — **YES**
   - Justification: GitHub Issues on `https://github.com/markbekhit/radaibench-results` and direct curator email (`mark@radaibench.org`) accept methodology feedback, error reports, and model-evaluation requests.
3. **Contact person is listed** — **YES**
   - Justification: Curator Dr Mark Bekhit (`mark@radaibench.org`, https://markbekhit.com) is listed prominently on the website footer, open-data page, `CITATION.cff`, and technical report.
