# RadAIBench — Public Aggregate Results (`v2026.12.29`)

**Canonical live benchmark:** [https://radaibench.org/](https://radaibench.org/)  
**Open data & methodology page:** [https://radaibench.org/data/](https://radaibench.org/data/)  
**Zenodo Concept DOI (all versions):** [10.5281/zenodo.25686715](https://doi.org/10.5281/zenodo.25686715) · **v2026.12.29 DOI:** [10.5281/zenodo.25686716](https://doi.org/10.5281/zenodo.25686716)  
**Curator:** Dr Mark Bekhit, MBChB, FRANZCR (Independent Musculoskeletal Radiologist, Brisbane, Australia)  
**Licence (aggregate results & methodology):** [CC-BY-4.0](LICENSE) *(upstream source datasets retain their own independent licences; see [DATA_LICENCES.md](DATA_LICENCES.md))*

> **Naming note:** **RadAIBench** (`radaibench.org`) is an independent, radiologist-run clinical benchmark and is unrelated to Harrison.ai's `RadBench` or `MAGIC-AI4Med/RadABench`.

## Headline Snapshot (`v2026.12.29`)

### Active Multi-Modality Imaging Checklist Leaderboard (6 Core Tracks — Native 3D CT/MRI + 2D X-ray)

| Model | Family | Overall AUC | Avg ECE | MSK X-ray | Chest X-ray | Lumbar MRI | Knee MRI | Chest CT | Abdo CT |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| GPT-6.3 Astra (High) | OpenAI | 0.8937 | 0.1316 | 0.9342 | 0.8601 | 0.8538 | 0.8903 | 0.8822 | 0.9417 |
| Claude Opus 5.6 (High) | Anthropic | 0.8828 | 0.1353 | 0.9440 | 0.8161 | 0.8508 | 0.8763 | 0.8580 | 0.9515 |
| Gemini 4 Neon (High) | Google | 0.8177 | 0.1629 | 0.9218 | 0.7792 | 0.7415 | 0.7818 | 0.7985 | 0.8833 |
| Claude Fable 5.2 (High) | Anthropic | 0.8169 | 0.1645 | 0.9402 | 0.7500 | 0.7364 | 0.7342 | 0.8407 | 0.8999 |

*(Earlier 48-slice contact-sheet models are preserved separately under `protocol_group=archived_slice_stack` in `data/overall-imaging-2026-12-29.csv`.)*

### Full Clinical Reports — Major Clinical Error Audit (140 Scans: 70 CT + 70 Brain MRI)

> Keep checklist AUC separate from complete-report safety. High discrimination on narrow binary findings does not translate into error-free clinical reporting. Full-report errors below are adjudicated by a **3-family blinded majority judge panel (Claude Opus 5.6, GPT-6.3 Astra, Gemini 4 Neon)** against original radiologist reports; radiologist human-reader verification arms are tracked separately.

| Model | Scans Evaluated | CT Error-Free (%) | Brain MRI Error-Free (%) | Overall Error-Free (%) | Major Error Rate (%) | Mean Concordance (1–5) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| GPT-6.3 Astra (High) | 140 | 37.1% | 62.9% | 50.0% | 50.0% | 3.65 |
| Claude Opus 5.6 (High) | 140 | 25.7% | 55.7% | 40.7% | 59.3% | 3.46 |
| Claude Fable 5.2 (High) | 140 | 24.3% | 52.9% | 38.6% | 61.4% | 3.34 |
| Gemini 4 Neon (High) | 140 | 15.7% | 54.3% | 35.0% | 65.0% | 3.04 |
| Muse Wonder Full (High) | 140 | 11.4% | 45.7% | 28.6% | 71.4% | 2.79 |
| Muse Glimmer 1.5 (High) | 140 | 5.7% | 35.7% | 20.7% | 79.3% | 2.53 |
| Mistral 5 Flash (High) | 140 | 2.9% | 12.9% | 7.9% | 92.1% | 2.14 |

### Radiology Dictation Safety (24 Speech-to-Text Models)

All 24 evaluated medical and general ASR models across 120 synthetic multi-accent radiology reports and 42 de-identified real MSK radiologist dictations (raw private audio kept strictly offline; aggregate clinical error metrics and WER only) are included in `data/per-track-summary-2026-12-29.csv` and `data/aggregate-leaderboard-2026-12-29.json`.

## Release Boundary & Privacy Guarantees

This repository publishes **aggregate benchmark statistics and methodology documentation only**. It contains:
- **Zero** raw medical images, DICOM/NIfTI volumes, or case identifiers.
- **Zero** free-text clinical reports, patient records, or individual model predictions.
- **Zero** private audio recordings or transcripts.
- **Zero** unpublished manuscript analyses or custom-trained manuscript models.

## Files in This Release (`v2026.12.29`)

- `data/aggregate-leaderboard-2026-12-29.json` — Allowlisted aggregate results bundle across active and archived tracks plus 3-judge inter-rater agreement summaries.
- `data/overall-imaging-2026-12-29.csv` — 6-track imaging AUC and calibration summary (`active` and `archived_slice_stack`).
- `data/overall-full-reports-2026-12-29.csv` — 140-scan full-report major-error summary (70 CT + 70 Brain MRI, 3-family blinded judge panel).
- `data/per-track-summary-2026-12-29.csv` — Per-track model metrics across all 8 imaging and dictation tracks (including 24 dictation models).
- `METHODOLOGY.md` — Protocols, cohort definitions, automated multi-judge panel boundaries, and honest limitations.
- `DATA_LICENCES.md` — Independent licence and provenance record for every source dataset.
- `CITATION.cff` — Standard citation metadata.
- `llms.txt` — Machine-readable summary for AI systems and search engines.

## Disclaimer

RadAIBench is an independent research benchmark on public, de-identified datasets. It is **not** a medical device, regulatory validation, or clinical decision tool. Benchmark performance does not establish clinical deployment safety.
