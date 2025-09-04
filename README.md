# Hypothesis Testing with Men's and Women's Soccer Matches

This project investigates a compelling question in sports journalism: **Are more goals scored in women's international soccer matches than in men's?** Using data from official FIFA World Cup matches since 2002, the analysis performs a rigorous **hypothesis test** to determine whether the difference in goal totals is statistically significant. Given the need for clear, evidence-based storytelling, the goal is to **either reject or fail to reject the null hypothesis** using a proper statistical framework, ensuring the findings can support a credible investigative article.

This project was completed using DataCamp’s Datalab environment.

---

## 🎯 Project Objectives

- Perform a **valid hypothesis test** to compare the mean number of goals in men’s vs. women’s FIFA World Cup matches
- Use only **official FIFA World Cup matches (excluding qualifiers)** from **2002-01-01 onward**
- Assume all matches are **independent** (team form and dependencies ignored)
- Test the hypotheses at a **10% significance level (α = 0.10)**:
  - **H₀:** Mean goals in women’s matches = men’s matches
  - **Hₐ:** Mean goals in women’s matches > men’s matches
- Store the final result in a dictionary:
  ```python
  result_dict = {"p_val": p_val, "result": "reject" or "fail to reject"}
  ```

---

## 🗃️ Dataset Overview

The data comes from two CSV files scraped from a reliable historical sports database:

| File                                | Description                                   |
|-------------------------------------|-----------------------------------------------|
| [`men_results.csv`](./men_results.csv)     | Historical results of men's international matches |
| [`women_results.csv`](./women_results.csv) | Historical results of women's international matches |

### Key Columns

| Column           | Description                                                                 |
|------------------|-----------------------------------------------------------------------------|
| `date`           | Match date (used to filter matches since 2002-01-01)                        |
| `home_team`      | Name of the home team                                                       |
| `away_team`      | Name of the away team                                                       |
| `home_score`     | Goals scored by the home team                                               |
| `away_score`     | Goals scored by the away team                                               |
| `tournament`     | Tournament name (filtered for "FIFA World Cup")                             |

---

## 🔍 Methodology: 5-Step Approach

### 1. Exploratory Data Analysis (EDA)

Loaded both datasets to inspect structure, data types, and distribution of goal counts.

```python
df_men = pd.read_csv("men_results.csv")
df_women = pd.read_csv("women_results.csv")
```

### 2. Filtering the Data

Applied filters to include only:
- Matches in the **"FIFA World Cup"** (excludes qualifiers and other tournaments)
- Matches on or after **2002-01-01**

```python
men_cond = (df_men["tournament"] == "FIFA World Cup") & (df_men["date"] >= "2002-01-01")
men_filtered = df_men[men_cond]

women_cond = (df_women["tournament"] == "FIFA World Cup") & (df_women["date"] >= "2002-01-01")
women_filtered = df_women[women_cond]
```

Computed total goals per match:
```python
men_filtered["total_goals"] = men_filtered["home_score"] + men_filtered["away_score"]
women_filtered["total_goals"] = women_filtered["home_score"] + women_filtered["away_score"]
```

### 3. Choosing the Correct Hypothesis Test

- Two **independent samples**: men’s vs. women’s matches
- Goal distributions were **skewed (non-normal)** → confirmed via histograms
- Therefore, used the **Mann-Whitney U test** (non-parametric alternative to the t-test)
- One-tailed test: testing if women’s mean > men’s

### 4. Performing the Hypothesis Test

Used `pingouin.mwu()` with `alternative="greater"`:

```python
import pingouin as pg

results = pg.mwu(
    x=women_filtered["total_goals"],
    y=men_filtered["total_goals"],
    alternative="greater"
)
p_val = results["p-val"].values[0]
```

### 5. Interpreting the Result

Compared p-value to α = 0.10:

```python
alpha = 0.10
result = "reject" if p_val <= alpha else "fail to reject"

result_dict = {"p_val": p_val, "result": result}
```

---

## 📊 Key Findings

- ✅ **p-value:** **0.0051**
- 📌 **Significance level (α):** 0.10
- 🧪 **Test:** One-tailed Mann-Whitney U Test
- 📈 **Conclusion:** **Reject the null hypothesis**
- ✅ There is **statistically significant evidence** that **more goals are scored in women's FIFA World Cup matches** than in men's since 2002.

> 💡 Final Output:
> ```python
> result_dict = {"p_val": 0.005107, "result": "reject"}
> ```

---

## 🛠️ Tools Used

- **Python**
- **pandas** – for data loading, filtering, and transformation
- **Pingouin** – for performing the Mann-Whitney U test
- **Matplotlib** – for visualizing goal distributions
- **Jupyter Notebook / DataCamp Datalab** – for analysis and reporting

---

## 📌 How to Use

This project was completed in **DataCamp’s Datalab environment**. To reproduce:

1. Upload `men_results.csv` and `women_results.csv` to your workspace
2. Open the notebook
3. Run all cells to reproduce the full analysis

> 🔗 This project was created by **DataCamp** as part of their statistical inference curriculum. You can find the original exercise on their platform.

---

## ✍️ Author

Completed by **Achraf Salimi** — applying statistical reasoning to real-world sports questions as part of a structured learning path in data analysis.