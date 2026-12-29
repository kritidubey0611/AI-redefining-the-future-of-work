# AI Redefining the Future of Work

Which jobs are most exposed to generative AI, and where should a company focus its reskilling budget first?

This project explores that question using real-world occupation and task data. One quick clarification up front: **exposure does not mean replacement**. In this analysis, *high exposure* simply means generative AI could speed up or assist with a large share of a job's tasks—not that the role is going to disappear.

---

## About Me
- **Name:** Kriti Dubey
- **Roll No.:** JN25PG088
- **Course:** Artificial Intelligence

---

## What's in This Repository

Everything is kept in the root folder so the Jupyter Notebook runs cleanly out of the box without changing any file paths.

- **`AI Future of Work.ipynb`** — The complete Python workflow: loading and cleaning the data, exploratory analysis, occupation-level and task-level ML models, cross-validation, evaluation, and the reskilling priority ranking.
- **`AI Redefining the Future of Work.pptx`** — A 10-slide presentation walking through the business problem, dataset, methodology, key results, managerial takeaways, and limitations.
- **`README.md`** — This overview.

### Datasets Used
All datasets come from OpenAI's MIT-licensed `GPTs-are-GPTs` repository (`github.com/openai/GPTs-are-GPTs`), which compiles O*NET and U.S. Bureau of Labor Statistics (BLS) data. **No synthetic data was used**—human exposure ratings are used as a proxy for AI impact, not as observed job losses.

- **`occupations_onet_basic_skills.csv`** — O*NET Job Zone and 10 basic skill ratings (873 rows, 24 columns).
- **`occ_level.csv`** — Occupation-level AI exposure scores; I used `human_rating_beta` as the target variable (923 rows, 8 columns).
- **`occupations_onet_bls_matched.csv`** — U.S. total employment by occupation (`TOT_EMP`, May 2021 BLS data).
- **`full_labelset.tsv`** — 19,265 real O*NET task statements labeled by human annotators (`E0` = not exposed, `E1`/`E2` = exposed).

### Charts & Output Files
- **`1_exposure.png`** — Histogram of AI exposure scores across occupations (median cut-off: `0.294`).
- **`2_skill_gap.png`** — Difference in skill importance between high-exposure and low-exposure jobs.
- **`3_confusion.png`** — Confusion matrix for the final occupation-level model (Random Forest).
- **`4_importance.png`** — Top 8 features driving AI exposure predictions (permutation importance).
- **`5_reskilling_priority_top10.png`** — Top 10 occupations ranked by reskilling priority (exposure probability × U.S. employment).
- **`model_results.csv`**, **`task_model_results.csv`**, **`reskilling_priority.csv`** — Saved evaluation tables and the full ranked list of 724 matched occupation groups.

---

## Running the Notebook Locally

If you'd like to run the code yourself:

```bash
pip install pandas numpy scikit-learn matplotlib seaborn jupyter
jupyter notebook "AI Future of Work.ipynb"
