# 🛒 E-Commerce Sales & Customer Behavior Analytics

[![Python](https://img.shields.io/badge/Python-3.8%2B-blue.svg)](https://www.python.org/)
[![Pandas](https://img.shields.io/badge/Pandas-Data_Manipulation-150458.svg)](https://pandas.pydata.org/)
[![SciPy](https://img.shields.io/badge/SciPy-Statistical_Analysis-8CAAE6.svg)](https://scipy.org/)
[![SQL](https://img.shields.io/badge/SQL-Google_BigQuery-EA4335.svg)](https://cloud.google.com/bigquery)
[![Tableau](https://img.shields.io/badge/Tableau-BI_Dashboard-E97627.svg)](https://www.tableau.com/)

## 📌 Про проєкт (Project Overview)
Цей проєкт є комплексним аналізом даних глобального інтернет-магазину. Головна мета — виявити ключові драйвери продажів, проаналізувати купівельну поведінку користувачів та математично перевірити бізнес-гіпотези. 

Проєкт охоплює весь цикл роботи з даними (Full Data Pipeline): від вивантаження сирих даних з бази до побудови фінального інтерактивного дашборду для прийняття управлінських рішень (Data-Driven Decision Making).

## 📊 Інтерактивний Дашборд (Tableau)
Фінальний результат розвідувального аналізу представлений у вигляді інтерактивного Executive Dashboard:
👉 **[Переглянути E-Commerce Sales Dashboard у Tableau Public]([https://public.tableau.com/shared/9SRGDBHHJ?:display_count=n&:origin=viz_share_link]))**

## 🛠 Стек технологій (Tech Stack)
* **Data Extraction:** SQL (Google BigQuery)
* **Data Processing & EDA:** Python (Pandas, NumPy)
* **Data Visualization:** Matplotlib, Tableau
* **Statistical Analysis:** SciPy, Statsmodels (Hypothesis Testing, A/B Testing)

## 📈 Ключові бізнес-інсайти (Key Insights)
В ході розвідувального аналізу (EDA) було виявлено наступні закономірності:
1. **Географія:** Ринок США генерує переважну більшість доходу (78% у своєму регіоні), проте ринки Канади та Індії показують високий середній чек (AOV), що робить їх найперспективнішими для масштабування.
2. **Платформи:** Десктопні пристрої приносять 59% доходу, але мобільна комерція показує ідентичний середній чек (Desktop $957 vs Mobile $944), що свідчить про високу якість мобільного UI/UX.
3. **Канали трафіку:** Organic Search та Direct сумарно генерують майже 60% доходу компанії.

## 🔬 Статистичне висновування (Hypothesis Testing)
Для підтвердження візуальних спостережень був проведений суворий статистичний аналіз (рівень значущості $\alpha = 0.05$). Оскільки тест Шапіро-Вілка (**Shapiro-Wilk**) довів ненормальність розподілу грошових метрик, замість класичного t-тесту використовувалися надійні непараметричні аналоги.

* **Підтверджені гіпотези (H0 відхилено):**
  * Існує сильна лінійна залежність між щоденним трафіком та доходом (**Pearson Correlation** = 0.791, p-value $\ll$ 0.05).
  * Розподіл каналів трафіку має географічну специфіку (**Chi-Square Test**).
  * Наявність реєстрації (акаунту) статистично значущо впливає на суму покупки (середній чек) (**Mann-Whitney U Test**, p-value = 0.041).
* **Спростовані гіпотези (H0 збережено):**
  * Статус підписки на email-розсилку *не впливає* на платоспроможність клієнта під час замовлення (**Mann-Whitney U Test**, p-value = 0.168).
  * Якість клієнтів (вартість кошика) з платної реклами не відрізняється від безкоштовних каналів залучення (**Kruskal-Wallis Test**, p-value = 0.355).
  * Органічний пошук (SEO) працює однаково ефективно як в Європі (35.6%), так і в Америці (35.5%) (**Z-test for Proportions**, p-value = 0.772).
