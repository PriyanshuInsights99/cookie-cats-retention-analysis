# 🐱 Cookie Cats A/B Testing

## 📌 Project Overview
This portfolio project uses a public dataset to answer one question:
**Should the first game gate stay at level 30 or move to level 40?**
🔗 **[View Interactive Report](https://priyanshuinsights99.github.io/cookie-cats-retention-analysis/)**

- **Control:** gate_30
- **Treatment:** gate_40
- **Primary metric:** 7-day retention (chosen for this project; I had seen some public results beforehand)
- **Secondary metrics:** 1-day retention and game rounds

## 📂 Dataset
90,189 players. Source: [www.kaggle.com/datasets/yufengsui/mobile-games-ab-testing?utm_source=chatgpt.com]

| Column | Meaning |
|---|---|
| userid | Player ID |
| version | gate_30 or gate_40 |
| sum_gamerounds | Rounds played in the first 14 days |
| retention_1 | Returned on day 1 |
| retention_7 | Returned on day 7 |

## 🛠️ Tools
Python, Pandas, Matplotlib, Seaborn, SciPy, Statsmodels

## 🔍 Process
1. Checked data quality
2. Explored and visualized the data
3. Used two-proportion z-tests for retention
4. Used Welch's t-test for average game rounds
5. Applied Holm correction to the two secondary tests
6. Repeated the tests with the removed record included

## 📊 Results
Difference = gate_40 − gate_30 (one record excluded)

| Metric | gate_30 | gate_40 | Difference | Statistically significant? |
|---|---|---|---|---|
| 7-day retention | 19.02% | 18.20% | −0.82 pp | Yes (p = 0.0016) |
| 1-day retention | 44.82% | 44.23% | −0.59 pp | No (Holm p = 0.148) |
| Average game rounds | 51.34 | 51.30 | −0.04 | No (Holm p = 0.95) |

**7-day 95% confidence interval:** −1.33 to −0.31 percentage points



## ✅ Recommendation
**Keep the gate at level 30**, and check how players were split.

## 📝 Data Notes
- Removed one implausible record (49,854 rounds, cause unknown) after inspecting the data. Significance results stayed the same with it included.
- The group-size check gave p = 0.0086, assuming a planned 50/50 split. The actual plan is undocumented, so interpret results with caution.
- Random assignment at installation is a project assumption that I could not verify from the data.

## ▶️ How to Run
1. Place `cookie_cats.csv` in the same folder as the notebook.
2. Run `pip install -r requirements.txt`.
3. Open `cookie_cats_analysis.ipynb`.
4. Click **Restart**, then **Run All**.
