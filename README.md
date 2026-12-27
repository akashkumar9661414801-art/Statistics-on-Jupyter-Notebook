# Statistics Using Python | Jupyter Notebooks 📊

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python) ![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange?logo=jupyter) ![SciPy](https://img.shields.io/badge/SciPy-Statistical%20Tests-8CAAE6) ![Learning](https://img.shields.io/badge/Status-Learning%20Project-brightgreen)

A hands-on collection of **statistics notebooks in Python**, organized unit by unit. The repository moves from detecting outliers to hypothesis testing with **Z-tests, t-tests, chi-square tests, and one-way ANOVA**, followed by practice problems.

> **Project goal:** Learn the theory, calculate the test statistic and p-value in Python, and interpret the outcome of statistical hypothesis tests.

## 📑 Table of contents

- [Unit 1 — Outlier Detection](#unit-1--outlier-detection)
- [Unit 2 — Z-Test](#unit-2--z-test)
- [Unit 3 — One-Sample t-Test](#unit-3--one-sample-t-test)
- [Unit 4 — Independent Two-Sample t-Test](#unit-4--independent-two-sample-t-test)
- [Unit 5 — Chi-Square Test of Independence](#unit-5--chi-square-test-of-independence)
- [Unit 6 — One-Way ANOVA](#unit-6--one-way-anova)
- [Unit 7 — Z-Test Practice Questions](#unit-7--z-test-practice-questions)
- [Unit 8 — t-Test Practice Questions](#unit-8--t-test-practice-questions)
- [Installation and usage](#-installation-and-usage)
- [Choosing a statistical test](#-choosing-a-statistical-test)
- [Important interpretation notes](#-important-interpretation-notes)

## 📚 Unit-wise notebooks

### Unit 1 — Outlier Detection
**Notebook:** [`01_Outliers.ipynb`](01_Outliers.ipynb)

**Concepts:** Quartiles (Q1, Q2, Q3), interquartile range (IQR), lower and upper fences, identifying/removing outliers, five-number summary, and box plots.

- **IQR:** `Q3 - Q1`
- **Lower fence:** `Q1 - 1.5 × IQR`
- **Upper fence:** `Q3 + 1.5 × IQR`
- Uses **NumPy** for percentiles and **Plotly Express** for before/after box plots.
- Includes an array with an extreme value (`201`) to illustrate outlier detection.

### Unit 2 — Z-Test
**Notebook:** [`02_Z_Test.ipynb`](02_Z_Test.ipynb)

**Concepts:** Population mean vs. sample mean, known population standard deviation, Z-statistic, two-sided p-value, and decisions at the 5% significance level.

- **Test statistic:** `z = (sample_mean - population_mean) / (population_std / sqrt(n))`
- **Two-sided p-value:** `2 * scipy.stats.norm.sf(abs(z))`
- Uses sample height values to illustrate the calculation.
- **Learning note:** The notebook intentionally uses a sample of 10 observations. A Z-test is not strictly limited to `n >= 30`; its suitability depends on assumptions, particularly whether the population standard deviation is known and whether the sampling distribution is sufficiently normal.

### Unit 3 — One-Sample t-Test
**Notebook:** [`03_T-test.ipynb`](03_T-test.ipynb)

**Concepts:** Testing one sample mean when the population standard deviation is unknown, sample standard deviation, degrees of freedom, and two-tailed p-values.

- **Test statistic:** `t = (sample_mean - hypothesized_mean) / (sample_std / sqrt(n))`
- **Degrees of freedom:** `n - 1`
- Uses **NumPy** and **SciPy** to perform the hypothesis decision.

### Unit 4 — Independent Two-Sample t-Test
**Notebook:** [`04_Two_Sample_T_test.ipynb`](04_Two_Sample_T_test.ipynb)

**Concepts:** Comparing two independent groups, sample variances, Welch's t-test, Welch–Satterthwaite degrees of freedom, and p-values.

- Uses `scipy.stats.ttest_ind(group_A, group_B, equal_var=False)`.
- Also computes the Welch t-statistic and approximate degrees of freedom manually.
- **Important:** This is an **independent two-sample** test, not a paired test.

### Unit 5 — Chi-Square Test of Independence
**Notebook:** [`05_ChiSquareTest.ipynb`](05_ChiSquareTest.ipynb)

**Concepts:** Categorical variables, contingency tables, observed vs. expected frequencies, chi-square statistic, degrees of freedom, and independence testing.

- Uses **Seaborn's Titanic dataset**.
- Builds a gender × survival contingency table with `pandas.crosstab()`.
- Runs `scipy.stats.chi2_contingency()` and interprets the relationship.

### Unit 6 — One-Way ANOVA
**Notebook:** [`06_Annova_test.ipynb`](06_Annova_test.ipynb)

**Concepts:** Comparing means across three groups, null hypothesis of equal group means, F-statistic, and one-way analysis of variance.

- Uses **Seaborn's Titanic dataset**.
- Compares passenger **age** across passenger classes **1, 2, and 3**.
- Drops missing values and uses `scipy.stats.f_oneway()`.
- ANOVA tests whether at least one population mean differs; it does **not** identify which groups differ without additional post-hoc comparisons.

### Unit 7 — Z-Test Practice Questions
**Notebook:** [`07_Question_On_Ztest.ipynb`](07_Question_On_Ztest.ipynb)

Practice problems are arranged from **beginner to intermediate** and feature:
- Two-tailed test: product weights
- Right-tailed test: marks after a teaching intervention
- Left-tailed test: battery life
- Two-tailed test: manufactured rod lengths
- Test selection: delivery times
- Two-tailed test: bottle filling volume

Work through the hypotheses, Z-score, correct tail probability, significance level, and conclusion.

### Unit 8 — t-Test Practice Questions
**Notebook:** [`08_Question_on_Ttest.ipynb`](08_Question_on_Ttest.ipynb)

Covers:
- One-sample, **two-tailed** t-test: battery life
- One-sample, **right-tailed** t-test: teaching method
- One-sample, **left-tailed** t-test: product weight
- Two-tailed test selection: weekly working hours
- Independent two-sample t-test: two teaching methods
- **Paired t-test:** student marks before and after training, using a Pandas DataFrame of paired observations

The exercises practice test statistics, degrees of freedom, critical values, p-values, and statistical conclusions.

## 🛠 Installation and usage

**Requirements:** Python 3, Jupyter Notebook or JupyterLab, NumPy, Pandas, SciPy, Seaborn, and Plotly.

```bash
git clone https://github.com/akashkumar9661414801-art/Statistics-on-Jupyter-Notebook.git
cd Statistics-on-Jupyter-Notebook
python -m pip install notebook numpy pandas scipy seaborn plotly
jupyter notebook
```

Open any numbered `.ipynb` notebook and run cells from top to bottom. The Titanic-based notebooks use `sns.load_dataset("titanic")`, which may need internet access the first time the dataset is downloaded.

## 🧭 Choosing a statistical test

| Goal | Suggested method | Main assumption / consideration |
| --- | --- | --- |
| Detect unusually extreme numeric values | IQR method | Rule of thumb, not a hypothesis test |
| Test one mean with known population SD | One-sample Z-test | Normality or suitable sampling approximation |
| Test one mean with unknown population SD | One-sample t-test | Independent observations; normality matters for small samples |
| Compare two independent means | Welch's two-sample t-test | Independent observations and suitable distribution assumptions |
| Compare measurements before and after on the same subjects | Paired t-test | Paired differences are approximately normal for small samples |
| Test association between two categorical variables | Chi-square test of independence | Independent observations; adequate expected cell counts |
| Compare means across three or more independent groups | One-way ANOVA | Independence, reasonably normal residuals, and variance assumptions |

## 📝 Hypothesis-testing quick reference

1. Define the **null hypothesis** (`H0`) and **alternative hypothesis** (`H1`).
2. Choose a suitable statistical test and its **tail** (left, right, or two-sided).
3. Set significance level `alpha` (for example, `0.05`).
4. Compute the test statistic and the corresponding p-value.
5. **Reject H0** when `p <= alpha`; otherwise, **fail to reject H0**.
6. State the conclusion in the context of the problem.

| Tail | Z-test p-value | t-test p-value |
| --- | --- | --- |
| Left | `norm.cdf(z)` | `stats.t.cdf(t_value, df)` |
| Right | `norm.sf(z)` | `stats.t.sf(t_value, df)` |
| Two-sided | `2 * norm.sf(abs(z))` | `2 * stats.t.sf(abs(t_value), df)` |

```python
from scipy.stats import norm, t

z_score = -1.5
df = 24

print("Left-tailed Z p-value:", norm.cdf(z_score))
print("Right-tailed Z p-value:", norm.sf(z_score))
print("Two-tailed Z p-value:", 2 * norm.sf(abs(z_score)))

t_score = 2.5
print("Two-tailed t p-value:", 2 * t.sf(abs(t_score), df))
```

## ⚠️ Important interpretation notes

These are **learning notebooks**, and some practice solutions are works in progress. When reviewing the code, pay special attention to:

- For a **left-tailed** test, use `cdf(statistic)` with the **signed** statistic, not `cdf(abs(statistic))`.
- For a **right-tailed** test, use `sf(statistic)` with the **signed** statistic, not `sf(abs(statistic))`.
- For a **two-tailed** test, use both tails: `2 * sf(abs(statistic))` with the appropriate reference distribution.
- “**Fail to reject H0**” is more accurate than “accept H0”; it does not prove the null hypothesis is true.
- For a two-sided critical-value test, use `alpha/2` in **each tail**; for a one-sided test, use `alpha` in its single tail.
- Check degrees of freedom and the alternative hypothesis carefully in the practice notebooks before relying on their conclusions.

## 💻 Tech stack

**Python** · **Jupyter Notebook** · **NumPy** · **Pandas** · **SciPy** · **Seaborn** · **Plotly Express**

## 👨‍💻 Author

Created and maintained by **[Akash Kumar](https://github.com/akashkumar9661414801-art)** as a practical statistics-learning project.

⭐ If these notebooks help you learn statistics, consider starring the repository.
