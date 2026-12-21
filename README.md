# RadAIBench — Public Aggregate Results & Methodology

Independent, radiologist-run clinical evaluation benchmark comparing frontier multimodal models and open medical AI models across **X-ray, CT, MRI, and radiology dictation** on public, de-identified datasets.

- **Live interactive leaderboard:** https://radaibench.org/
- **Methodology & limitations:** [METHODOLOGY.md](METHODOLOGY.md)
- **Source dataset licences & provenance:** [DATA_LICENCES.md](DATA_LICENCES.md)
- **Citation metadata:** [CITATION.cff](CITATION.cff)
- **Machine-readable index:** [llms.txt](llms.txt)
- **Contact:** mark@radaibench.org

> **Brand note:** This benchmark is **RadAIBench** (`radaibench.org`), curated independently by Dr Mark Bekhit, MBChB, FRANZCR (Brisbane, Australia). It is unrelated to Harrison.ai's *RadBench* or *MAGIC-AI4Med/RadABench*.

## Snapshot Summary (`v2026.12.21`)

### Overall Imaging Discrimination (6 Tracks, High Reasoning Effort)

| Model | Family | Overall AUC | Mean ECE | MSK X-ray | Chest X-ray | Lumbar MRI | Knee MRI | Chest CT | Abdo CT |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| GPT-6.3 Astra (High) | OpenAI | 0.8673 | 0.1515 | 0.9342 | 0.8601 | 0.8774 | 0.8129 | 0.8185 | 0.9005 |
| GPT-6.2 Astra (High) | OpenAI | 0.8516 | 0.1583 | 0.9518 | 0.8629 | 0.8550 | 0.7858 | 0.8241 | 0.8298 |
| GPT-6.2 Sol (High) | OpenAI | 0.8426 | 0.1719 | 0.9318 | 0.8418 | 0.8544 | 0.7826 | 0.8212 | 0.8238 |
| Claude Fable 5.2 (High) | Anthropic | 0.7949 | 0.1794 | 0.9402 | 0.7500 | 0.7355 | 0.6849 | 0.7698 | 0.8891 |
| Gemini 4 Neon (High) | Google | 0.7946 | 0.1651 | 0.9218 | 0.7792 | 0.7826 | 0.6961 | 0.7958 | 0.7923 |
| Claude Opus 5.5 (High) | Anthropic | 0.7811 | 0.1849 | 0.9492 | 0.7422 | 0.7444 | 0.6674 | 0.7586 | 0.8249 |
| Claude Sonnet 5.5 (High) | Anthropic | 0.7515 | 0.1900 | 0.8998 | 0.7589 | 0.6245 | 0.6637 | 0.7662 | 0.7962 |
| MedGemma 2 26B MoE (Thinking) | Google Health AI | 0.6598 | 0.2594 | 0.7892 | 0.7133 | 0.6143 | 0.6528 | 0.6195 | 0.5696 |

### Full Clinical Reports — Major Clinical Error Audit (140 Scans: 70 CT + 70 Brain MRI)

> Keep checklist AUC separate from complete-report safety. High discrimination on narrow binary findings does not translate into error-free clinical reporting. Full-report errors below were adjudicated automatically (`claude-opus-5-5` judge) against original radiologist reports; radiologist human-reader verification arms are tracked separately.

| Model | Scans Evaluated | CT Error-Free (%) | Brain MRI Error-Free (%) | Overall Error-Free (%) | Major Error Rate (%) | Mean Concordance (1–5) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| GPT-6.3 Astra (High) | 140 | 27.1% | 58.6% | 42.9% | 57.1% | 3.54 |
| Claude Fable 5.2 (High) | 140 | 28.6% | 40.0% | 34.3% | 65.7% | 3.10 |
| Gemini 4 Neon (High) | 140 | 11.4% | 48.6% | 30.0% | 70.0% | 2.98 |

## Release Boundary & Privacy Guarantees

This repository publishes **aggregate benchmark statistics and methodology documentation only**. It contains:
- **Zero** raw medical images, DICOM/NIfTI volumes, or case identifiers.
- **Zero** free-text clinical reports, patient records, or individual model predictions.
- **Zero** private audio recordings or transcripts.
- **Zero** unpublished manuscript-trained models.

## Files in This Release

- `data/aggregate-leaderboard-2026-12-21.json` — Allowlisted aggregate results bundle across all published tracks.
- `data/overall-imaging-2026-12-21.csv` — 6-track High-effort imaging AUC and calibration summary.
- `data/overall-full-reports-2026-12-21.csv` — 140-scan full-report major-error summary (70 CT + 70 Brain MRI).
- `data/per-track-summary-2026-12-21.csv` — Per-track model metrics across imaging and dictation tracks.
- `METHODOLOGY.md` — Protocols, cohort definitions, automated judge boundaries, and honest limitations.
- `DATA_LICENCES.md` — Independent licence and provenance record for every source dataset.
- `CITATION.cff` — Standard citation metadata.
- `llms.txt` — Machine-readable summary for AI systems and search engines.

## Disclaimer

RadAIBench is an independent research benchmark on public, de-identified datasets. It is **not** a medical device, regulatory validation, or clinical decision tool. Benchmark performance does not establish clinical deployment safety.
