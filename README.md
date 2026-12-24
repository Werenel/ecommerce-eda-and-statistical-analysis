# 🛒 E-Commerce Sales & Customer Behavior Analysis

**Where does an online furniture store earn its money, and which differences between customer groups are real rather than random?**

📊 **[Open the interactive Tableau dashboard](https://public.tableau.com/app/profile/bohdan.chopovskyi/viz/E-CommerceSalesDashboard_17857714805910/E-CommerceExecutiveSalesDashboard)** · 📓 **[Open the notebook](E_Commerce_Sales_Analytics_EDA.ipynb)** (comments in Ukrainian)

🛠 **Tools:** SQL (BigQuery) · Python (Pandas, NumPy, SciPy, Statsmodels, Matplotlib, Seaborn) · Tableau

## 📌 Summary

| Metric | Value |
|---|---|
| 📅 Period | 1 Nov 2020 – 31 Jan 2021 |
| 👥 Sessions | 349,545 |
| 📦 Orders | 33,538 (9.6% of sessions) |
| 💰 Revenue | $31.97M |
| 🧾 Average order value | $953 |

## 📈 Key findings

1. 🌍 **The store depends on one market.** The United States brings in $13.9M, or 44% of total revenue. India ($2.8M) and Canada ($2.4M) follow.
2. 🛍 **Market size explains the gap, not basket size.** Average order value is similar in the three largest markets: US $950, Canada $952, India $928.
3. 🔍 **59% of revenue comes from organic search and direct traffic.** Paid search adds another 27%.
4. 💻 **Desktop earns more, but mobile baskets are almost as large.** Desktop makes 59% of revenue; average order value is $957 on desktop and $944 on mobile.

## 🔬 Hypothesis testing (α = 0.05)

| Question | Test | p-value | Result |
|---|---|---|---|
| Do daily sessions move together with daily revenue? | Pearson, r = 0.79 | < 0.001 | ✅ Yes, strong correlation |
| Does the traffic channel mix differ by continent? | Chi-square | 0.440 | ➖ No difference found |
| Does organic share differ between Europe and the Americas? | Z-test for proportions | 0.772 | ➖ No difference found (35.6% vs 35.5%) |
| Do unsubscribed customers spend differently? | Mann-Whitney U | 0.168 | ➖ No difference found |
| Does order value differ between the top 3 channels? | Kruskal-Wallis | 0.356 | ➖ No difference found |
| Do registered users and guests spend differently? | Mann-Whitney U | 0.042 | ⚠️ Weak evidence, needs a check on new data |

Order values are not normally distributed (Shapiro-Wilk), so I used non-parametric tests to compare them.

## 💡 Recommendations

- **Test growth in Canada and India.** Order value there is close to the US level, so the goal is to bring in more visitors.
- **Do not build separate channel strategies per continent yet.** The data shows no difference in channel mix.
- **Check the registration effect before investing in it.** With six tests, one p-value of 0.042 can appear by chance.

## ⚠️ Limitations

- This is a training dataset that covers only three months, so yearly seasonality cannot be measured.
- There is no advertising cost data, so channel profitability is unknown.
- The analysis is observational: it shows relationships, not causes.

## ⚙️ How it works

1. A SQL query joins six BigQuery tables into one session-level dataset.
2. The notebook checks missing values, explores sales and runs the statistical tests.
3. The results are presented in the Tableau dashboard.

The source tables are in a private BigQuery project, so the query needs access to run. All outputs are saved in the notebook.

---
👤 **Bohdan Chopovskyi** · [LinkedIn](https://www.linkedin.com/in/bohdan-chopovskyi-2b678242b) · [Tableau Public](https://public.tableau.com/app/profile/bohdan.chopovskyi/vizzes)
