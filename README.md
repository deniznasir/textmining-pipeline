# textmining-pipeline
Dictionary-based text mining pipeline for Workforce/HR themes in humanitarian institutional reports.

This code was developed as part of PhD research into workforce and human resource challenges in humanitarian operations.

---

## What This Does

The notebook reads a collection of PDF, Word, and text reports, splits them into sentences, and scans each sentence against a hand-crafted keyword dictionary organised into six Workforce/HR themes. It then counts matches per report and per theme, visualises the results, and runs robustness checks to validate the findings.

---

## The Six Workforce/HR Themes

| Theme | What It Captures |
|---|---|
| `availability_uncertainty` | Staffing shortages, capacity gaps, deployment delays |
| `skill_mismatch_training` | Training gaps, credential mismatches, wrong skill assignments |
| `coordination_command` | Poor coordination, communication breakdowns, unclear roles |
| `fatigue_safety_wellbeing` | Burnout, long hours, shift management, rest periods |
| `volunteer_convergence_management` | Volunteer management, spontaneous and unaffiliated volunteers |
| `equity_ethics` | Fairness, vulnerability, triage ethics, needs-based prioritisation |

---

## How to Run It

**1. Clone or download this repository**

**2. Install dependencies**
```
pip install pdfplumber python-docx spacy tqdm pandas plotly scipy
python -m spacy download en_core_web_sm
```

**3. Add your reports**

Place your PDF, DOCX, TXT, or MD files in a folder called `Reports/` in the same directory as the notebook.

**4. Run the notebook**

Open `Textmine_academic.ipynb` in Jupyter and run all cells from top to bottom.

---

## Outputs

All outputs are saved automatically to an `outputs/` folder:

| File | Contents |
|---|---|
| `reports_loaded.csv` | Cleaned full text per report |
| `sentences.csv` | Sentence-level corpus |
| `dictionary_hits_sentences.csv` | Every matched sentence with file, theme, and triggering pattern |
| `dictionary_counts_by_report.csv` | Match counts per report per theme |
| `df_counts.csv` / `df_hits.csv` | Copies of the above for downstream use |

---

## Requirements

- Python 3.11+
- Jupyter Notebook or JupyterLab
- See `pip install` command above for full list of packages

---

## Corpus Sources

Reports were sourced from the following institutions:
- **FEMA / GAO** — US federal emergency management and accountability reports
- **IFRC / Red Cross** — International Federation of Red Cross and Red Crescent Societies evaluation reports
- **OCHA** — UN Office for the Coordination of Humanitarian Affairs
- **INSARAG** — International Search and Rescue Advisory Group

---

## Methodology Note

This pipeline uses a **dictionary-based** (keyword-based) approach rather than machine learning. This was a deliberate choice: every match can be traced back to the exact word or phrase that triggered it, making the method transparent and easy to validate — which is important for academic and policy-facing research.

The notebook includes two robustness checks:
- **Sentence-length sensitivity** — tests whether results change if a different minimum sentence length is used during filtering
- **Leave-one-out analysis** — identifies whether any single report is driving the overall findings
