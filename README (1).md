# Remote Work, Employee Productivity and Workplace Preferences

AnalystLab Africa Internship, Week 7, Track B: Data Science
Author: Abdulhaq Ibrahim Abubakar

## Project purpose
To investigate how employees' remote-working preferences and self-reported productivity relate to their remote-working experience, using the 2020 and 2021 remote-working surveys.

## Datasets
| File | Rows | Columns |
|---|---|---|
| `data/2020_rws.csv` | 1,507 | 73 |
| `data/2021_rws.csv` | 1,512 | 109 |

The two years are separate samples. Response ID is not used to link them.

## Folder structure
```
data/         survey CSV files
notebooks/    Jupyter notebook
outputs/      charts and summary tables
report/       PDF report
README.md
```

## Tools
Python, Jupyter Notebook, pandas, NumPy, SciPy, Matplotlib.

## Setup and execution
1. Install the packages: `pip install notebook pandas numpy scipy matplotlib`
2. Put both CSV files in `data/`.
3. Open the notebook in `notebooks/` with `jupyter notebook`.
4. Select **Kernel > Restart & Run All**.

## Analytical methodology
1. Inspect both datasets: shape, types, missing values, duplicates and categories.
2. Convert preference, frequency and productivity answers to numeric scores.
3. Explore distributions and produce descriptive statistics.
4. Test hypotheses at the 5% level: Mann-Whitney U, Spearman correlation and Kruskal-Wallis.
5. Examine further relationships, including a chi-square test.
6. Compare only the questions that are comparable across years.

## Key results
- Preferred future remote time: no significant difference between years (p = 0.643).
- Remote frequency and reported productivity: small positive association (rho = 0.17).
- Preference differs across industries (p < 0.001, small effect).
- Reported productivity was higher in the 2021 sample (p < 0.001, small effect).

## Assumptions
- "Less than 10%" of time is scored 5.
- "Prefer not to work remotely" and "Rarely or never" are scored 0.
- Productivity is scored -50 to +50; the end categories are open-ended.
- Industries with fewer than 30 responses in 2021 are combined.
- Missing values are not filled in.

## Limitations
- Productivity is self-reported.
- The samples are separate, so individual change cannot be measured.
- Results show association, not causation.
- The samples may not represent all employees.
- Implausible time-allocation values (up to 24 hours for one activity) were not removed.

