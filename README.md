# Probability and Statistics for Machine Learning: practice

My practice while taking the *Probability and Statistics for Machine Learning and Data Science* course. I apply each week's concepts to a real dataset: **691,098 rideshare trips in Chicago in 2022**.

## Progress

| Week | Topics | Status |
|---|---|---|
| 1 | Probability, Bayes, Naive Bayes, distributions | Done |
| 2 | Joint and conditional distributions, covariance, correlation, describing data | Questions 1-3 done, 4-10 pending |

## What's inside

**`scripts/Prob and Stats/Week 1`**

| File | What it is |
|---|---|
| `prob_stats_week_1_training.ipynb` | My answers to the practice questions |
| `prob_stats_week_1_cheatsheet.ipynb` | Clean version: idea, code and takeaway for each concept |
| `prob_stats_week_1_eda.ipynb` | The same analysis written as answers to business questions |
| `C3W1_Assignment.ipynb` | Course assignment: spam filter with Naive Bayes |
| `C3W1_naive_bayes_cheatsheet.md` | How to build Naive Bayes by hand |

**`scripts/Prob and Stats/Week 2`**

| File | What it is |
|---|---|
| `prob_stats_week_2_training.ipynb` | My answers to questions 1 to 3 |
| `prob_stats_week_2_questions_4_to_10.ipynb` | Remaining questions, with space to answer |
| `week_2_evaluation_guide.md` | Answers and instructions so Claude can evaluate my work (**spoilers**) |
| `practice_quizz_1.ipynb`, `graded_assignment.ipynb` | Quiz calculations |

## Some findings
- About **1 in 4 trips** gets a tip (25.1%).
- Shared rides are tipped much less often than the rest: **9.5% vs. 25.4%**.
- Longer trips get bigger tips: **$0.76** per trip on average for 0-2 miles, **$3.60** for more than 20 miles.
- The logarithm of trip duration is almost **normally distributed**.

## Setup
You need Python 3.13 or newer and [uv](https://docs.astral.sh/uv/).

```bash
git clone https://github.com/narvz/sandbox.git
cd sandbox
uv sync
```

Open the notebooks in VS Code or Jupyter with the `.venv` environment.

### Dataset
The data is **not in the repo** because of its size (82 MB). Copy the file to this exact path:

```
datasets/Prob and Stats/Week 1/rideshare_2022_chicago_cabs.csv
```

It's the same file as `rideshare_2022_cleaned.csv` from the course labs, with a new name.

Three Week 1 notebooks (the cheat sheet, the EDA and the assignment) still use the path from before the folders were moved. To run them again, change `../datasets/` to `../../../datasets/Prob and Stats/Week 1/`.
