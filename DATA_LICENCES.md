# Source Dataset Licences & Provenance

This repository publishes **only** RadAIBench's own aggregate evaluation tables and methodology documentation (licensed under **CC-BY-4.0**, see `LICENSE`). **No source medical images, clinical reports, patient records, or audio recordings are redistributed here.**

Each upstream dataset retains its own independent licence and terms of use:

| Track | Source Dataset | Upstream Licence | Provenance URL |
| --- | --- | --- | --- |
| `xray_msk_fracture` | OrthoFrac-XR v1 (integrity-cleaned) | CC-BY-4.0 | https://doi.org/10.6084/m9.figshare.32021085.v1 |
| `xray_chest_multi` | ChestX-Det (fixed test split) | Apache-2.0 | https://github.com/Deepwise-AILab/ChestX-Det-Dataset |
| `mri_lumbar_spider` | SPIDER Multi-Center Lumbar MRI (Zenodo 10159290) | CC-BY-4.0 | https://doi.org/10.5281/zenodo.10159290 |
| `mri_knee_skm_tea` | Stanford SKM-TEA 3T Knee MRI (test split) | Stanford Research Use Agreement | https://stanford.redivis.com/datasets/5r8z-achpw6q4f |
| `ct_chest_rate` | CT-RATE `valid_fixed` (`ibrahimhamamci/CT-RATE`) | CC-BY-NC-SA-4.0 | https://huggingface.co/datasets/ibrahimhamamci/CT-RATE |
| `ct_abdomen_merlin` | Stanford Merlin ED Abdominal CT (test split) | Stanford Research Use Agreement | https://doi.org/10.57761/jgnb-5m88 |
| `mri_brain_rate` | Forithmus/MR-RATE (official test split, non-contrast) | CC-BY-NC-SA-4.0 | https://huggingface.co/datasets/Forithmus/MR-RATE |
| `dictation_real_voice` | 42 de-identified MSK radiologist dictations (3.8 h) | Private audio (not distributed; aggregate scores only) | https://radaibench.org/#methodology |
| `dictation_rad_v2` | 120 synthetic multi-accent radiology reports | CC-BY-4.0 | https://radaibench.org/#methodology |

Researchers wishing to reproduce any track must obtain each underlying dataset directly from its original custodian under that custodian's licence terms.
