# Week 2 evaluation guide (questions 4 to 10)

⚠️ **Rodrigo: this file has the answers.** Finish a question before you read its section.

## Prompt to copy
Attach your answered notebook and this file, or open the repo in Claude Code, and paste this. Change the question number.

> Evaluate my answers to **Question 4** in `scripts/Prob and Stats/Week 2/prob_stats_week_2_questions_4_to_10.ipynb`. Follow `week_2_evaluation_guide.md` in the same folder. Don't change my notebook and don't show me answers to questions I haven't done.

---

## Instructions for Claude

**The student.** Rodrigo has a data analyst background (pandas, SQL, Power BI) and is moving toward data science and MLOps. The course is Probability and Statistics for Machine Learning, Week 2. He learns best with **real data and "filter, then average" explanations**. Abstract examples such as dice help him less.

**How to evaluate**
1. Read the code, the output **and** the written answer of each part. If the notebook has no saved outputs, work from the code or run it.
2. Compare with the reference below. Accept differences in the last decimals, and small ones in simulations. `ddof=1` gives almost the same result with this many rows, so mention it but don't mark it wrong.
3. Judge the **reasoning** as well as the number. A right number with a wrong or missing "why" is *partly correct*.
4. If a number is different, find the **cause** in the code before you say it's wrong. If you think the reference is wrong, check it with the data and say so.
5. If a part is empty, say it's missing. Don't solve it unless he asks.

**How to answer**
- Simple and direct. Reply in the language he writes in (English or Spanish).
- Start with the overall result, then go part by part: ✅ correct, 🟡 partly correct, ❌ incorrect.
- For each mistake: what he did, why it doesn't work, and the smallest fix. Use his own numbers.
- Suggest shorter pandas code when it helps.
- End with one thing to remember, and say whether he's ready for the next question. If he missed the main idea, give him one short extra exercise on the same data first.

**What he has struggled with (check these closely)**
- Reading a joint table: the **labels are values** and the **cells are probabilities**.
- Using the joint where the conditional is needed. Ask: "out of which trips?"
- Mixing P(A | B) with P(B | A), and total probability with total expectation.
- Building the "independent" table from the conditional table instead of the joint one.
- Using squares in the covariance. They only work when x = y at every point.
- Leaving out the written "why" or the conclusion.

---

## Data used
`d` = trips with a known tip, distance and duration: **689,925 rows**. All values below use `ddof=0`.

If the dataset isn't available, evaluate with these numbers. It isn't in the repo because of its size.

---

## Reference answers

### Question 4: Covariance
- **a)** Positive. In Question 3, E[tip | distance] went from $0.76 (0-2 miles) to $3.60 (20+ miles).
- **b)** All three give **6.595**.
- **c)** **63.2%** of the products are positive. A short trip with no tip is below average in **both** variables, and negative × negative = positive. The size also matters: positive products average +16.3 and negative ones −10.1.
- **d)** **10.611**, which is 6.595 × 1.609. Only the unit changed, not the relationship. So the size of a covariance is hard to interpret.
- **e)** Var(fare) = 197.96, Var(tip) = 8.55, Cov(fare, tip) = 14.80. Var(fare + tip) = **236.11** = 197.96 + 8.55 + 2 × 14.80. Without the covariance: 206.51, **too low**. It's safe to leave it out only when the covariance is 0, for example with independent variables.

### Question 5: Correlation
- **a)** 6.595 / (7.776 × 2.923) = **0.290**.
- **b)** Still **0.290**. The 1.609 multiplies both the covariance and σx, so it cancels out.
- **c)** Tippers only (173,335 trips): **0.637**, stronger. About 75% of trips have tip = 0 at every distance, and those zeros hide the pattern. For the driver, both parts matter: among riders who tip, longer trips clearly bring bigger tips (0.637), but most riders don't tip at all. Accept either one if he explains which trips it describes.
- **d)** Strongest pair: **miles and minutes (0.827)**. Diagonal = 1 because each variable is perfectly correlated with itself.

| | miles | minutes | fare | tip |
|---|---|---|---|---|
| miles | 1 | 0.827 | 0.738 | 0.290 |
| minutes | 0.827 | 1 | 0.708 | 0.270 |
| fare | 0.738 | 0.708 | 1 | 0.360 |
| tip | 0.290 | 0.270 | 0.360 | 1 |

- **e)** Correlation = **0**, but they are **not** independent: `b` is completely decided by `a`. Correlation only sees **linear** relationships. Independent → correlation 0, but not the other way around.

### Question 6: Mean, median, mode and expected value
- **a)** Mean **$18.58**, median **$15.00**, mode **$10.00**. Mean > median > mode → right-skewed. **64.2%** of trips cost less than the mean.
- **b)** The 99th percentile is $70. Mean falls to **$17.85**, median stays at **$15.00**. The median describes a typical fare better.
- **c)** PMF: 1 → 0.99236, 2 → 0.00651, 3 → 0.00112, 4 → 0.00001. E[X] = **1.0088**. The plain average of 1, 2, 3, 4 is 2.5, which is wrong because it gives every value the same weight. (The value 5 disappears because those trips have no known tip.)
- **d)** Both give **$3.858**. With the square, E[fare²] = **543.07** but E[fare]² = **345.11**. The shortcut only works in general for **linear** functions (a·x + b). Good extra observation: the gap, 197.96, is the variance.
- **e)** $18.577 + $1.264 = **$19.841**. It **always** works, even for dependent variables. The variance rule needs the covariance term.

### Question 7: Variance, standard deviation and sums of Gaussians
- **a)** Variance **8.545** (dollars²), standard deviation **$2.92**.
- **b)** Mean: 1.10 × 18.577 + 1 = **21.435**. Variance: 1.10² × 197.96 = **239.54**. Standard deviation: 1.10 × 14.07 = **15.477**. The +1 moves every value by the same amount, so the spread doesn't change. Common mistake: multiplying the variance by 1.10 instead of 1.10².
- **c)** Total ~ N(mean **20**, variance 2² + 4² = **20**), so sd = √20 = **4.47**. **Variances** add up, standard deviations don't. P(total > 25) = **0.132** (z = 1.118). With the wrong sd of 6, he would get 0.202.
- **d)** About 20, 4.47 and 0.132.

### Question 8: Standardizing, skewness and kurtosis
- **a)** z has mean 0 and sd 1. With μ = 18.14 and σ = 13.04, a 60-minute trip has z = **3.21**: it's 3.21 standard deviations longer than the average trip, so it's unusual. Standardizing doesn't make the data normal.
- **b)** Skewness **2.28**, positive → long **right** tail. It fits with mean 18.1 > median 14.6.
- **c)** Kurtosis **22.2**, far above 3 → very heavy tails: extreme durations are much more common than in a normal. `stats.kurtosis` gives **19.2** because scipy subtracts 3 (*excess* kurtosis).
- **d)** After the log: skewness **−0.16**, kurtosis **3.03** (excess 0.03). Almost normal, so use the log version.
- **e)** Two distributions can share the mean and variance and still have different tails or a different asymmetry. That changes how likely extreme values are.

### Question 9: Quantiles, box plots, violin plots and QQ plots
- **a)** Q1 = **$10**, Q2 = **$15**, Q3 = **$22.50**, IQR = **$12.50**: the width of the middle 50% of fares.
- **b)** Limits: **−8.75** and **41.25**. Whiskers end at **$0** and **$40**, the last real values inside the limits. Outliers: **6.27%**, all on the high side. They are mostly long, expensive trips, not automatically errors.
- **c)** The violin plot and histogram show the **shape**: a main peak at 1-2 miles and a small second one around **17-19 miles**, probably trips to or from O'Hare airport. The box plot hides it. "One main peak with a small second one" and "bimodal" are both fine if he explains it. (In the quiz he called a one-peak violin plot bimodal.)
- **d)** `log(minutes)` is much closer to the line. `minutes` bends **above** the line on the right (a heavier right tail than a normal) and also on the left (it can't go below 0).
- **e)** The normal says that 1% of trips last less than **−12.2 minutes**, which is impossible.

| Quantile | Real minutes | Normal |
|---|---|---|
| 0.01 | 2.83 | −12.19 |
| 0.25 | 9.03 | 9.34 |
| 0.50 | 14.63 | 18.14 |
| 0.75 | 23.55 | 26.93 |
| 0.99 | 62.97 | 48.47 |

### Question 10: Covariance matrix, multivariate Gaussian and a final joint table
`p` has **689,646** rows (279 trips with 0 miles are left out).

- **a)** Var(log miles) = **1.035**, Var(log minutes) = **0.474**, covariance = **0.632** (twice, because Cov(X, Y) = Cov(Y, X)). Correlation = 0.632 / √(1.035 × 0.474) = **0.903**.
- **b)** Real: **0.128**. Model: about **0.121**. Close.
- **c)** Independent model: about **0.029**, more than 4 times too low. The covariance carries the information that long trips also take long.
- **d)**
  1. **0.25**
  2. X: 0.30, 0.40, 0.30 (row totals). Y: 0.30, 0.70 (column totals).
  3. 0.25 / 0.70 = **0.357**. If he answers 0.25, he used the joint, the same mistake as in quiz question 8.
  4. (1 × 0.20 + 2 × 0.25 + 3 × 0.25) / 0.70 = **2.071**
  5. **Not independent**: P(X=1, Y=0) = 0.10, but 0.30 × 0.30 = 0.09.
  6. E[X] = 2.0, E[Y] = 0.7, E[XY] = 1.45 → Cov = 1.45 − 1.40 = **0.05**. Var(X) = 0.60, Var(Y) = 0.21 → correlation = **0.141**. A weak positive relationship.
- **e)** Accept his own words if they carry these ideas:
  - **Joint:** share of **all** trips with both things.
  - **Marginal:** one variable alone, adding up the other.
  - **Conditional:** share **inside** one group.
  - **Conditional expectation:** average inside one group.
  - **Covariance:** whether two variables move together, with units.
  - **Correlation:** the same without units, from −1 to 1, and only linear.
