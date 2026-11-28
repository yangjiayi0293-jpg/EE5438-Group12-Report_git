# EE5438 Group 12 — Technical Report Template

## 1. Course requirements (from the assignment brief)

- Final report **minimum 25 pages**.
- Use the provided LaTeX technical report template.
- **Appendix A is mandatory**, titled exactly
  **"Individual Contributions of the Group Project"**: for each member, state
  responsibilities, completed tasks, and outcomes achieved. This appendix is
  used for individual performance assessment and professional accreditation.

## 2. How to compile

The project is self-contained (the original `latexGoodPractices/` folder was
not included in the hand-out; an equivalent preamble is inlined in
`technicalReport.tex`).

With a local TeX distribution or Overleaf:

```
pdflatex technicalReport.tex
biber    technicalReport
pdflatex technicalReport.tex
pdflatex technicalReport.tex
```

If you later obtain the official course `latexGoodPractices/` folder
(`preamble.tex`, `exampleReferences.bib`, header logos), you may replace the
inlined preamble block with the original `\input{./latexGoodPractices/preamble}`
line and restore the logo images.

## 3. File structure

```
report_template/
├── technicalReport.tex          # Main file: title, authors, section inputs
├── technicalReportStyle.tex      # Page geometry, headers/footers, caption style
├── references.bib               # Bibliography (BibLaTeX, numeric order)
├── figures/                      # Exported figures go here
└── sections/
    ├── 00_abstract.tex
    ├── 01_introduction.tex
    ├── 02_definitions.tex
    ├── 03_dataset.tex
    ├── 04_methods.tex
    ├── 05_setup.tex
    ├── 06_results.tex
    ├── 07_discussion.tex
    ├── 08_conclusion.tex
    └── appendixA_contributions.tex
```

## 4. Writing rules for all members

- **Language:** English.
- **Numbers:** every result must be copied from the **final notebook run**.
  Reference values left in comments are drafts only; re-verify before submission.
- **Claims:** do not write that deep learning beats the random forest on clean
  data. On clean data RF is competitive or slightly higher; the DL advantage is
  robustness under corruption (Gaussian noise, combined corruption).
- **Notation:** keep one term throughout — use "sudden overturning" (not
  "dumping"); "Dilated Temporal CNN (TCN)".
- **Citations:** use `\cite{key}`; add new entries to `references.bib`.
- **Tables:** follow the `booktabs` style (`\toprule / \midrule / \bottomrule`).
- **Figures:** place files in `figures/`, reference with `\includegraphics`,
  and give every figure a caption that stands alone.
- **Appendix A:** each entry must be specific (module, deliverable, measurable
  outcome). Avoid generic phrases such as "participated in discussions".

## 5. Target page budget (to reach ≥25 pages)

| Section | Target pages |
|---|---|
| Abstract | 0.5–1 |
| 1 Introduction | 2–3 |
| 2 Definitions | ~1 |
| 3 Dataset and Preprocessing | 3–4 |
| 4 Methods | 5–6 |
| 5 Setup and Protocol | 2 |
| 6 Results | 6–8 |
| 7 Discussion and Limitations | 2–3 |
| 8 Conclusion | ~1 |
| References + Appendix A | remaining |
