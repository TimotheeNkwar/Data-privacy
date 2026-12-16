# DASC482 – Project A4: Fairness Audit of an Income Prediction Model

A fairness audit, by sex, of a logistic regression that predicts `income_class` (`>=30K`) on the synthetic dataset `census_synthetic.csv`.

## Contents

| File / folder | Purpose |
|---|---|
| `DASC482_A4_Fairness_Audit.ipynb` | Full notebook: loading, EDA, model, fairness metrics, four-fifths rule, post-processing, model without `sex` |
| `DASC482_A4_Fairness_Audit_Report.tex` | LaTeX source of the report |
| `DASC482_A4_Fairness_Audit_Report.pdf` | Compiled report |
| `census_synthetic.csv` | Dataset provided by the instructor (10,000 rows, synthetic) |
| `figures/` | Charts produced by the notebook + CIU logo (used by the report) |
| `results/` | CSV tables and `key_results.json` produced by the notebook (the numbers quoted in the report) |

## 1. Run the notebook

### Option A — fresh copy (any machine)

```bash
git clone https://github.com/TimotheeNkwar/Data-privacy.git
cd Data-privacy
python3 -m venv .venv
.venv/bin/pip install pandas numpy matplotlib seaborn scikit-learn jupyterlab nbconvert ipykernel
.venv/bin/jupyter lab DASC482_A4_Fairness_Audit.ipynb
# then: Run > Run All Cells
```

Versions used: Python 3.14, pandas 3.0.3, NumPy 2.4.6, scikit-learn 1.9.1, matplotlib 3.10, seaborn 0.13.2.

### Option B — existing local environment

If `.venv/` is already installed in the project folder:

```bash
cd ~/My-Projects/Data-privacy

# Open and run in the browser
.venv/bin/jupyter lab DASC482_A4_Fairness_Audit.ipynb

# OR run from the command line (no browser)
.venv/bin/jupyter nbconvert --to notebook --execute --inplace DASC482_A4_Fairness_Audit.ipynb
```

`census_synthetic.csv` must be in the same folder as the notebook.

### Option C — Google Colab

1. Go to <https://colab.research.google.com> → *File > Upload notebook* → choose the `.ipynb`.
2. *Runtime > Run all*. If the CSV is missing, an upload dialog opens: choose `census_synthetic.csv`.
3. The `figures/` and `results/` folders are created in Colab; download them if needed (folder icon on the left).

A full run takes about 1 minute. It **regenerates** `figures/` and `results/` (fixed seed `random_state=1`, so results are identical on every run).

## 2. Compile the LaTeX report

```bash
cd ~/My-Projects/Data-privacy
pdflatex DASC482_A4_Fairness_Audit_Report.tex
pdflatex DASC482_A4_Fairness_Audit_Report.tex   # second pass for the table of contents
rm -f *.aux *.log *.out *.toc                    # clean-up (optional)
```

**Overleaf:** create a project, upload the `.tex` **and the whole `figures/` folder** (logo included), then compile with pdfLaTeX.

## 3. Recommended order

1. Run the notebook (regenerates figures and results).
2. Compile the report.
3. If a number changes in `results/key_results.json`, update the matching text in the `.tex` (the report's numbers are typed by hand from these files).

## 4. To complete before submission

- Appendix D (contribution table): the *Main tasks* and *Sections written* columns.
- Appendix E (AI-use statement): check that it describes how AI was actually used.
- Rename the PDF: `Group##_A4_Report.pdf`.
- Prepare the slides (`Group##_A4_Slides.pdf`, 8–12 slides); the charts in `figures/` can be reused.
