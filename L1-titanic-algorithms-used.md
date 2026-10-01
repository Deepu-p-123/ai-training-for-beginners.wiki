<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Page 3: Algorithms Used in the Notebook</h1>
<p>This page explains the ideas and algorithms behind each step, in simple terms.</p>
<p><strong>Quick map</strong></p>

Idea | Used for
-- | --
Supervised learning | The type of learning we do
Train/test split | Checking the model honestly
Decision tree | Our first model
Gini impurity | How the tree chooses questions
Overfitting | The biggest trap for beginners
Random forest | Our improved model
Evaluation | Accuracy and confusion matrix


<p>Try swapping one into the notebook. Thanks to scikit-learn's <code>fit</code> / <code>predict</code> pattern, it usually takes just one line to change.</p>
<hr>
<p>⬅️ <a href="https://claude.ai/chat/L1-Titanic-Data-Cleaning-with-Pandas">Data Cleaning with Pandas</a> | 🏠 <a href="https://claude.ai/chat/Home">Home</a></p></body></html><!--EndFragment-->
</body>
</html># Page 3: Algorithms Used in the Notebook

This page explains the ideas and algorithms behind each step, in simple terms.

**Quick map**

| Idea | Used for |
|------|----------|
| [[Supervised learning](https://claude.ai/chat/80b2b2da-d905-48b5-811e-d59ba124dde7#1-supervised-learning)](#1-supervised-learning) | The type of learning we do |
| [[Train/test split](https://claude.ai/chat/80b2b2da-d905-48b5-811e-d59ba124dde7#2-traintest-split)](#2-traintest-split) | Checking the model honestly |
| [[Decision tree](https://claude.ai/chat/80b2b2da-d905-48b5-811e-d59ba124dde7#3-decision-tree)](#3-decision-tree) | Our first model |
| [[Gini impurity](https://claude.ai/chat/80b2b2da-d905-48b5-811e-d59ba124dde7#4-gini-impurity)](#4-gini-impurity) | How the tree chooses questions |
| [[Overfitting](https://claude.ai/chat/80b2b2da-d905-48b5-811e-d59ba124dde7#5-overfitting)](#5-overfitting) | The biggest trap for beginners |
| [[Random forest](https://claude.ai/chat/80b2b2da-d905-48b5-811e-d59ba124dde7#6-random-forest)](#6-random-forest) | Our improved model |
| [[Evaluation](https://claude.ai/chat/80b2b2da-d905-48b5-811e-d59ba124dde7#7-measuring-results)](#7-measuring-results) | Accuracy and confusion matrix |

---

## 1. Supervised learning

In **supervised learning**, we give the computer examples **with the right answers**, like a teacher marking homework. The computer learns the link between the inputs and the answers.

- Inputs (features): class, sex, age, fare...
- Answer (label): survived or not

Then we ask it to predict the answer for passengers it has never seen.

Because our answer has two categories (died / survived), this is called **classification**.

---

## 2. Train/test split

We divide the data into two parts:

| Part | Share | Purpose |
|------|-------|---------|
| **Training set** | 80% | The model learns from these passengers |
| **Test set** | 20% | Hidden until the end, used to check the model |

```python
X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.2, random_state=42
)
```

**Why?** Imagine a student who memorises last year's exam answers. They score 100% on that paper but may fail a new one. The test set is the "new exam". It shows whether the model truly learned or just memorised.

`random_state=42` makes the random split the same every time, so everyone in class gets the same result. Any number works.

---

## 3. Decision tree

### What is it?

A decision tree is a set of **yes/no questions**, like the game "20 Questions". It follows the questions from the top to a final answer.

### A tiny example

```
                 Is the passenger male?
                 /                    \
              Yes                      No
               |                        |
      Is age 6 or under?         Is class 3?
        /         \                /       \
      Yes         No             Yes        No
       |           |              |          |
   Survived      Died          Died      Survived
```

Follow the path for one passenger and you reach a prediction.

### How does it learn?

The computer does not know which questions to ask. It tries **many possible questions** (sex? class? age under 10? fare over 50?) and picks the one that **best separates survivors from non-survivors**. Then it repeats the process inside each new group. See [[Gini impurity](https://claude.ai/chat/80b2b2da-d905-48b5-811e-d59ba124dde7#4-gini-impurity)](#4-gini-impurity) below.

### The code

```python
from sklearn.tree import DecisionTreeClassifier

tree = DecisionTreeClassifier(max_depth=3, random_state=42)
tree.fit(X_train, y_train)
```

`max_depth=3` means the tree can ask at most **3 questions in a row**.

### Reading the tree plot

Each box shows:

| Line | Meaning |
|------|---------|
| The question (e.g. `sex <= 0.5`) | Go **left** if True, **right** if False. Here `sex <= 0.5` means "male" because male = 0 |
| `gini` | How mixed the box is (0 = pure) |
| `samples` | Number of passengers in the box |
| `value = [a, b]` | `a` died, `b` survived |
| `class` | The prediction for this box (the majority) |
| Colour | Orange = mostly died, blue = mostly survived |

### Where are decision trees used?

- **Banks:** Deciding whether to approve a loan
- **Hospitals:** Helping decide a diagnosis from symptoms and test results
- **Customer support:** Deciding which team to send a complaint to
- **Farming:** Suggesting a crop or fertiliser from soil and rainfall data
- **Telecom:** Predicting which customers are about to leave

### Strengths and weaknesses

| ✅ Strengths | ❌ Weaknesses |
|-------------|--------------|
| Easy to understand and explain | Can easily **overfit** |
| No maths needed to read it | Small changes in data can change the whole tree |
| Works with numbers and categories | Usually less accurate than combining many trees |

---

## 4. Gini impurity

Gini tells us **how mixed** a box is. The tree uses it to pick the best question.

| Gini | Meaning |
|------|---------|
| **0** | Pure. Everyone in the box has the same outcome |
| **0.5** | Maximum mix. Half died, half survived |

**Formula (two classes):**

```
Gini = 1 − (p₁² + p₂²)
```

`p₁` and `p₂` are the fractions of each outcome in the box.

### Worked example

A box has 100 passengers: 60 died, 40 survived.

```
Gini = 1 − (0.6² + 0.4²) = 1 − (0.36 + 0.16) = 0.48   → very mixed
```

The tree asks "Is the passenger female?" and gets two new boxes:

| Box | Died | Survived | Gini |
|-----|------|----------|------|
| Female | 10 | 30 | 0.375 |
| Male | 50 | 10 | about 0.28 |

Both are purer than 0.48, so this is a good question. The tree picks the question that lowers gini the most.

> 🗣️ **In simple words:** Gini measures how confused a box is. The tree keeps asking questions to make the boxes less confusing.

---

## 5. Overfitting

**Overfitting** means the model **memorises** the training data instead of learning the general pattern.

Example: a very deep tree might create a rule like *"a 34-year-old woman in class 2 who paid 26 pounds survived"*. That fits one training passenger perfectly but is useless for anyone else.

### How to spot it

| Training accuracy | Test accuracy | What it means |
|-------------------|---------------|---------------|
| Low | Low | **Underfitting.** The model is too simple |
| High | High | ✅ Good fit |
| Very high | Much lower | ❌ **Overfitting** |

In the notebook's chart, as tree depth grows, training accuracy keeps rising but test accuracy stops improving or drops. That growing gap is overfitting.

### How to reduce it

- Limit the depth: `max_depth=3`
- Use more data
- Use a random forest (below)

---

## 6. Random forest

### What is it?

A random forest builds **many decision trees** (100 in our notebook) and lets them **vote**. The most popular answer wins.

Think of it as asking 100 friends instead of one. A single friend may be wrong, but the majority is usually right.

```
 Tree 1: Survived ──┐
 Tree 2: Died      ──┤
 Tree 3: Survived ──┼──►  Vote  ──►  Survived (majority)
   ...             ──┤
 Tree 100: Survived ─┘
```

### Why "random"?

Each tree sees a **different random sample** of passengers and only considers a **random selection of columns** at each question. This makes the trees different from each other. If all trees were identical, voting would not help.

### The code

```python
from sklearn.ensemble import RandomForestClassifier

forest = RandomForestClassifier(n_estimators=100, max_depth=5, random_state=42)
forest.fit(X_train, y_train)
```

`n_estimators=100` means 100 trees.

### Feature importance

A forest can tell us which columns it relied on the most:

```python
forest.feature_importances_
```

In the Titanic data, `sex`, `fare`, `age`, and `pclass` usually rank highest. This matches the story: women and children first, and better survival in higher classes.

### Where is it used?

- Predicting whether a credit card payment is fraud
- Predicting crop yield
- Medical risk prediction
- Recommending products to customers

### Strengths and weaknesses

| ✅ Strengths | ❌ Weaknesses |
|-------------|--------------|
| More accurate and stable than one tree | Harder to explain than a single tree |
| Less overfitting | Slower with very large data |
| Shows feature importance | |

---

## 7. Measuring results

### Accuracy

The percentage of predictions that were correct.

```
Accuracy = correct predictions ÷ total predictions
```

If the model is right for 160 out of 200 test passengers, accuracy is 80%.

### Confusion matrix

Accuracy alone hides **what kind** of mistakes were made. A confusion matrix breaks them down:

|  | Predicted: Died | Predicted: Survived |
|--|-----------------|---------------------|
| **Actually died** | ✅ Correct (true negative) | ❌ Wrong (false positive) |
| **Actually survived** | ❌ Wrong (false negative) | ✅ Correct (true positive) |

**Why it matters:** Suppose a model checks patients for a serious disease. Telling a sick person they are healthy (a false negative) is far worse than a false alarm. So we always ask **which** mistakes the model makes, not just how many.

---

## Summary

| Algorithm / Idea | One-line summary |
|------------------|------------------|
| Supervised learning | Learn from examples that have answers |
| Train/test split | Hide some data to check real learning |
| Decision tree | A set of yes/no questions |
| Gini impurity | A score for how mixed a group is |
| Overfitting | Memorising instead of learning |
| Random forest | Many trees voting together |
| Accuracy / confusion matrix | How good the predictions are, and what mistakes were made |

## 🌍 Other algorithms to explore next

| Algorithm | Good for |
|-----------|----------|
| **Logistic regression** | A simple, fast baseline for yes/no questions |
| **K-Nearest Neighbours** | Predicting from the most similar examples |
| **Support Vector Machine** | Separating groups with a clear boundary |
| **Neural networks** | Images, speech, and text |

Try swapping one into the notebook. Thanks to scikit-learn's `fit` / `predict` pattern, it usually takes just one line to change.

---

⬅️ [[Data Cleaning with Pandas](https://claude.ai/chat/L1-Titanic-Data-Cleaning-with-Pandas)](L1-Titanic-Data-Cleaning-with-Pandas) | 🏠 [[Home](https://claude.ai/chat/Home)](Home)