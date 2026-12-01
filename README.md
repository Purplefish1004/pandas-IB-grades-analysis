# IB Grades Analysis with pandas

Exploratory data analysis of anonymized IB student grades, to answer a practical question:
**which subject combinations and study habits go with higher scores?**

## What's inside

| File | What it is |
|---|---|
| `ib-grades-analysis-optimal-course-selection.ipynb` | The full analysis notebook |
| `all grades.zip` | The anonymized grade data |
| `mean and number of HL subjects.txt` | Mean score vs. number of Higher Level subjects |
| `study time and scores.txt` | Study time vs. scores |

## Methods

- **Descriptive statistics:** means and distributions of scores
- **Linear regression:** relationship between study time and scores
- **Outlier detection:** finding unusual results
- **Visualization:** histograms of score distributions
- **pandas operations:** `concat`, `merge`, and `groupby` to combine and summarize the data

## Run it

```bash
pip install pandas numpy matplotlib jupyter
jupyter notebook ib-grades-analysis-optimal-course-selection.ipynb
```

Unzip `all grades.zip` into the same folder first.

---

Ziyu (Liz) Li
