# 🎓 KCET & COMEDK 2025 Engineering Cutoff Datasets

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![pdfplumber](https://img.shields.io/badge/pdfplumber-PDF%20parsing-6C63FF?style=flat-square)

Official engineering admission cutoffs in Karnataka are published only as long PDF tables, which are hard to search or analyse. This repo turns them into **clean, analysis-ready CSVs**, along with the parsers that produce them.

## 📊 Datasets

| File | Rows | Source | Columns |
|---|---|---|---|
| `kcet_2025_round1_cutoffs_cleaned.csv` | **18,850** | KEA KCET 2025, Round 1 | `exam_type, year, round, college_code, college_name, course_name, category, closing_rank` |
| `comedk_2025_cutoffs_cleaned.csv` | **637** | COMEDK UGET 2025 | `exam_type, year, college_code, college_name, category, branch_code, branch_full_name, closing_rank` |
| `comedk_2025_github_matched.csv` | 637 | COMEDK 2025, reshaped | Same layout as the JoSAA data (`Institute, Academic Program Name, Quota, Seat Type, Gender, Opening_R1, Closing_R1`) so it can plug into the [Disha](https://github.com/Rakshita-0206/jee-college-finder-utmt-) recommender |

## ⚙️ Parsers

- **`kcet.py`** reads the KEA PDF page by page with `pdfplumber`, detects college headers (`E001 …`), and maps closing ranks to the **24 KCET reservation categories** (1G, 2AG, GM, SCG, STG, …).
- **`parse_comedk.py`** extracts the COMEDK rank matrix table by table, finds the header row on every page, and normalises college and branch names.

Both clean the text with regex and write tidy long-format CSVs with Pandas.

## 🚀 Run

```bash
pip install pdfplumber pandas
python kcet.py
python parse_comedk.py
```

Raw inputs: `PROF_CODE_E_R_R1english.pdf` (KCET) and `comedk.pdf` (COMEDK).

## 💡 Use cases

College predictors, cutoff trend analysis, branch/category comparisons, and counselling tools for Karnataka engineering aspirants.

---

**Rakshita K Biradar** · B.Tech CS, Sitare University · [GitHub](https://github.com/Rakshita-0206) · [LinkedIn](https://www.linkedin.com/in/rakshita-k-biradar-a218ab324)
