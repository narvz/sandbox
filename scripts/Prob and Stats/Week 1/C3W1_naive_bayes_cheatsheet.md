# Naive Bayes Spam Filter (by hand): Cheat Sheet

Companion to `C3W1_Assignment.ipynb`.

## What it does
It classifies an email as **spam (1)** or **ham (0)** from the words it contains. It uses **Bayes' theorem** plus one simplifying ("naive") assumption, and no ML library: just counting and multiplying.

**Data:** `emails_spam_ham.csv`, 5,728 emails (`text`, `spam`). About **24% spam**, so the data is **unbalanced**.

---

## The idea in 4 formulas

**1. Bayes**: what we want:

$$P(\text{spam} \mid \text{email}) = \frac{P(\text{email} \mid \text{spam}) \cdot P(\text{spam})}{P(\text{email})}$$

**2. Drop the denominator.** P(email) is the same for spam and ham, and we only need to know **which is bigger**. So compare:

$$\underbrace{P(\text{spam})}_{\text{prior}} \cdot \underbrace{P(\text{email} \mid \text{spam})}_{\text{likelihood}} \quad \text{vs} \quad P(\text{ham}) \cdot P(\text{email} \mid \text{ham})$$

**3. Naive assumption.** Words are **independent given the class**, so the email probability is a product over its words:

$$P(\text{email} \mid \text{spam}) = P(w_1 \mid \text{spam}) \cdot P(w_2 \mid \text{spam}) \cdots P(w_n \mid \text{spam})$$

(This is false in real life: "prize" and "congratulations" appear together. It still works well.)

**4. Each piece is just counting:**

$$P(w \mid \text{spam}) = \frac{\#\text{ spam emails containing } w}{\#\text{ spam emails}} \qquad P(\text{spam}) = \frac{\#\text{ spam emails}}{\#\text{ emails}}$$

---

## Steps

| # | Step | What happens | Code |
|---|---|---|---|
| 1 | **Load** | Read the CSV, check the spam share (24%) | `pd.read_csv` |
| 2 | **Clean** | Remove the `"Subject: "` prefix and **shuffle** (the file has all spam first) | `preprocess_emails` |
| 3 | **Tokenize** | Lowercase, split into words, drop **stopwords** ("the", "and") and punctuation | `preprocess_text` (nltk) |
| 4 | **Split** | First 80% → train, last 20% → test. Check that both have a similar spam share (24% / 22%) | slicing |
| 5 | **Count words** | For each word: in how many spam emails and how many ham emails it appears | `get_word_frequency` |
| 6 | **Count classes** | Number of spam and ham emails in train (1,114 / 3,468) | `class_frequency` |
| 7 | **P(word \| class)** | word count in class ÷ emails in class | `prob_word_given_class` |
| 8 | **P(email \| class)** | Multiply P(word \| class) over the email's words | `prob_email_given_class` |
| 9 | **Classify** | prior × likelihood for each class, then pick the bigger one | `naive_bayes` |
| 10 | **Fix underflow** | Use **sum of logs** instead of a product | `log_naive_bayes` |
| 11 | **Evaluate** | Accuracy, recall, precision on the test set | `get_*` functions |

---

## Key tricks

### Count each word once per email
`email = set(email)`. We count **emails containing the word**, not total occurrences.

### Smoothing: start every count at 1
If a word never appeared in spam, P(word | spam) = 0, and that **single word would zero out the whole product**. So every new word starts at `{"spam": 1, "ham": 1}`. This is a simple version of **Laplace smoothing**.

### Unknown words are skipped
`if word in word_frequency`: words never seen in training are ignored.

### Underflow → use logs
A long email (e.g. 2,657 words) multiplies thousands of numbers below 1. The result is far smaller than Python's minimum float (~1e-308), so it **becomes 0.0**. Then spam = ham = 0 and every long email is called spam.

The fix: log is **increasing**, so it keeps the comparison, and it turns **products into sums**:

$$\log P(\text{class}) + \sum_i \log P(w_i \mid \text{class})$$

```python
score = np.log(p_class)
for w in email:
    if w in word_frequency:
        score += np.log(prob_word_given_class(w, cls, word_frequency, class_frequency))
# predict the class with the larger score
```

---

## Evaluation metrics

| Metric | Formula | Question it answers |
|---|---|---|
| **Accuracy** | (TP + TN) / total | How often is the model right? |
| **Recall** | TP / (TP + FN) | Of all real spam, how much did we catch? |
| **Precision** | TP / (TP + FP) | Of what we flagged as spam, how much really is spam? |

- **TP:** spam → spam. **TN:** ham → ham. **FP:** ham → spam ❌ (lost email). **FN:** spam → inbox.
- **Accuracy can fool you on unbalanced data.** "Send everything to the inbox" already scores 76%.
- **For spam filters, precision matters most.** Losing a real email (FP) is worse than letting one spam through (FN).

### Results on the test set

| Model | Accuracy | Recall | Precision | False positives |
|---|---|---|---|---|
| Plain product | 84.8% | 98.4% | 59.5% | 170 |
| **Log version** | **99.2%** | 98.0% | **98.4%** | **4** |

Same data, same counts. **Only the math changed** (logs), and false positives dropped from 170 to 4.

---

## ⚠️ Fixes to check in your notebook

1. ✅ **Fixed.** **Exercise 4 (`naive_bayes`), missing parentheses in the priors:**
   ```python
   p_spam = class_frequency['spam']/class_frequency['spam']+class_frequency['ham']   # = 1 + 3468 ❌
   p_spam = class_frequency['spam']/(class_frequency['spam']+class_frequency['ham']) # = 0.243 ✅
   ```
   The same fix applies to `p_ham`. Before the fix, both "priors" were ~3,470, so the plain model effectively **ignored the priors**. The log version was already right. The plain-model numbers in the results table come from the old run and may change slightly after re-running.
2. **`get_recall`** uses `Y_test.sum()`; it should be `Y_true.sum()`. It works here only because you pass `Y_test`.
3. **The comment in `get_false_positives`** says `predicted_label_i = 0`. The code (`== 1`) is correct.

---

## One-line summary
**Count how often each word shows up in spam vs ham, turn the counts into probabilities, add up their logs plus the log prior, and pick the class with the higher score.**
