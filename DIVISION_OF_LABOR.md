# Division of Labor — EE5438 Group 12 Technical Report

> Assign each member one module below. Section file paths are in `sections/`.
> Every section file already lists its owner, notebook source, target length,
> and checklist in its top comment block. Fill `TODO` cells and replace
> placeholder text; do not change the overall structure without agreeing with
> the Leader.

## 1. Module assignments

| Module | Member | Sections owned | Deliverables | Notebook source |
|---|---|---|---|---|
| M1 — Coordination, synthesis, final write-up | **YANG Jiayi** (Leader) | Abstract; 1.3 Objectives & Scope; 7 Discussion & Limitations; 8 Conclusion; Appendix A assembly | Final abstract, discussion, conclusion; consolidated results tables; consistency/terminology pass; Appendix A entries collected | Sec. 14 summary; Sec. 44 limitations; Sec. Conclusion; Sec. 22 statistical tests |
| M2 — Data pipeline and preprocessing | **YAO Liyun** | 2 Definitions; 3 Dataset and Preprocessing | Symbol table; dataset-size table; SNR table; waveform and spectrum figures; preprocessing/augmentation description | Sec. 1 UCI-HAR split; Sec. 2 construction; Sec. 3 corruptions; Sec. 13.1–13.2 figures |
| M3 — Traditional baselines and robustness | **HAN Qiuchi** | 4.2 Traditional Baselines; 6.2 Robustness under Corruption; 6.3 traditional-baseline confusion matrices | Threshold-rule and RF description; per-condition robustness table/figure; RF feature-shift analysis; traditional confusion matrices | Sec. 5 baselines; Sec. 12 traditional results + feature shift; Sec. 13.6 |
| M4 — Convolutional deep models, ablation, quantization | **CHEUNG YuetLam** | 4.3.1 1D-CNN; 4.3.2 Dilated TCN; 4.3.5 temporal-only ablation; 6.1 main table (these two); 6.3 their confusion matrices; 6.7 INT8 quantization | Model descriptions; main-table rows; confusion matrices; FP32 vs INT8 size/latency/accuracy comparison | Sec. 6 architectures; Sec. 16 robustness; Sec. 26 INT8; Sec. 36 recall |
| M5 — Hybrid, Transformer, fusion, deployment cost | **LIN Hanwen** | 4.3.3 CNN-TCN Hybrid; 4.3.4 Lightweight Transformer; 4.4 probability-gated fusion; 6.4 frequency generalization; 6.5 fusion/alarm evaluation; 6.6 deployment size & latency | Model descriptions; IID vs shift table; fusion precision/recall/false-alarm table; deployment size/latency table | Sec. 6 architectures; Sec. 8 fusion; Sec. 18–20 fusion results; Sec. 24 deployment; Sec. 43 IID/shift |

## 2. Workflow milestones (relative to the day tasks are assigned, D)

| Deadline | Milestone | Responsible |
|---|---|---|
| D+1 to D+3 | Draft owned sections; export figures to `figures/`; fill all `TODO` placeholders from the final notebook | All members |
| D+4 | Cross-check numbers, terms, and citations; backfill results tables; flag any number that could not be reproduced | All members; Leader reconciles conflicts |
| D+5 | Leader completes abstract, discussion, conclusion; collects every member's Appendix A responsibilities/tasks/outcomes | YANG Jiayi; all members submit Appendix A inputs |
| D+6 | Full compile; verify report ≥25 pages; unify terminology and references; final submission | Leader + all members |

## 3. Coordination rules

- **Single source of numbers:** all results come from the final notebook run.
  Comment reference values in the section files are drafts only.
- **Figures:** save as `figures/<descriptive_name>.png`; name and caption must
  match the section comment.
- **Shared claims to keep consistent across the report:**
  - Deep learning outperforms the random forest under additive Gaussian noise
    and combined corruption; on clean data and under axis rotation / sample
    dropout the RF remains competitive.
  - Fusion raises vibration recall but does not meet the false-alarm
    requirement; it is reported as a sensitivity analysis only.
  - CPU latency and serialized size do not represent MCU deployment cost.
- **Appendix A:** each member sends the Leader a short paragraph with their
  responsibilities, completed tasks, and outcomes. Entries must be specific;
  generic participation phrases are not acceptable.

## 4. Items to confirm before drafting

- Full Chinese names, student IDs, and email addresses for the five members
  (empty in the proposal table).
- Author order on the title page and the course/affiliation English name.
- Whether the official course `latexGoodPractices/` template package and header
  logos can be obtained; if so, restore the original `\input` and logos.
