<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Page 1: Scikit-Learn and Datasets</h1>
<h2>What is scikit-learn?</h2>
<p><strong>scikit-learn</strong> (written <code>sklearn</code> in code) is a free Python library for machine learning.
Think of it as a <strong>toolbox</strong>. Instead of writing a decision tree from scratch (hundreds of lines of maths), you write two or three lines and scikit-learn does the hard work.</p>
<pre><code class="language-python">from sklearn.tree import DecisionTreeClassifier

model = DecisionTreeClassifier()
model.fit(X_train, y_train)      # learn from examples
model.predict(X_test)            # make predictions
</code></pre>
<p>Almost every model in scikit-learn works the same way:</p>

Step | Method | Meaning
-- | -- | --
1 | model = SomeModel() | Create the model
2 | model.fit(X, y) | Train it on examples
3 | model.predict(X_new) | Predict for new data
4 | model.score(X, y) | Check the accuracy


<h3>Why is Titanic good for beginners?</h3>
<ul>
<li>The story is well known, so predictions feel meaningful.</li>
<li>It is small and runs in seconds on any laptop.</li>
<li>It has <strong>missing values</strong>, which is realistic and teaches data cleaning.</li>
<li>The patterns (women and children first, first class had better survival) are easy to understand.</li>
</ul>
<h3>Things to remember</h3>
<ul>
<li>It is a <strong>small</strong> dataset. Real projects often use millions of rows.</li>
<li>It reflects <strong>inequality</strong> from 1912, such as differences by class and gender. A model that learns from this data learns those patterns too, which is a good reminder that AI can copy bias found in data.</li>
</ul>
<hr>
<p>⬅️ <a href="https://claude.ai/chat/Home">Home</a> | ➡️ Next: <a href="https://claude.ai/chat/L1-Titanic-Data-Cleaning-with-Pandas">Data Cleaning with Pandas</a></p></body></html><!--EndFragment-->
</body>
</html># Page 1: Scikit-Learn and Datasets

## What is scikit-learn?

**scikit-learn** (written `sklearn` in code) is a free Python library for machine learning.
Think of it as a **toolbox**. Instead of writing a decision tree from scratch (hundreds of lines of maths), you write two or three lines and scikit-learn does the hard work.

```python
from sklearn.tree import DecisionTreeClassifier

model = DecisionTreeClassifier()
model.fit(X_train, y_train)      # learn from examples
model.predict(X_test)            # make predictions
```

Almost every model in scikit-learn works the same way:

| Step | Method | Meaning |
|------|--------|---------|
| 1 | `model = SomeModel()` | Create the model |
| 2 | `model.fit(X, y)` | **Train** it on examples |
| 3 | `model.predict(X_new)` | **Predict** for new data |
| 4 | `model.score(X, y)` | Check the **accuracy** |

Once you learn this pattern, you can swap one algorithm for another by changing just one line.

### What is scikit-learn used for?

| Task | Meaning | Example |
|------|---------|---------|
| **Classification** | Pick a category | Spam or not spam, survived or died |
| **Regression** | Predict a number | House price, tomorrow's temperature |
| **Clustering** | Group similar things | Grouping customers by shopping habits |
| **Preprocessing** | Prepare the data | Splitting data, scaling numbers |
| **Evaluation** | Measure how good a model is | Accuracy, confusion matrix |

### Installing it

Google Colab already has it. On your own computer:

```bash
pip install scikit-learn pandas seaborn matplotlib
```

---

## Datasets in scikit-learn

Scikit-learn comes with some practice datasets so beginners can learn without hunting for data.

### Small datasets built in (load instantly, no internet)

| Dataset | Code | What it contains | Task |
|---------|------|------------------|------|
| **Iris** | `load_iris()` | Measurements of 150 flowers | Predict the flower species |
| **Wine** | `load_wine()` | Chemical details of wines | Predict the wine type |
| **Breast cancer** | `load_breast_cancer()` | Cell measurements from tumours | Predict harmless or harmful |
| **Digits** | `load_digits()` | Small images of handwritten numbers 0-9 | Recognise the digit |
| **Diabetes** | `load_diabetes()` | Health measurements of patients | Predict disease progress (a number) |

```python
from sklearn.datasets import load_iris

iris = load_iris(as_frame=True)
print(iris.frame.head())
```

### Larger datasets downloaded when you ask

| Dataset | Code | What it contains |
|---------|------|------------------|
| **California housing** | `fetch_california_housing()` | House prices with location details |
| **20 Newsgroups** | `fetch_20newsgroups()` | Thousands of text posts sorted by topic |
| **OpenML datasets** | `fetch_openml(...)` | Access to thousands of public datasets |

### Fake datasets you can generate

Useful for demos. You choose the size and difficulty.

```python
from sklearn.datasets import make_classification, make_moons, make_blobs
```

---

## Where is the Titanic dataset?

The Titanic dataset is **not** one of scikit-learn's small built-in datasets. It is available in other ways:

| Source | How | Used in our notebook? |
|--------|-----|----------------------|
| **Seaborn** (a charting library) | `sns.load_dataset("titanic")` | ✅ Yes, this is our main source |
| **OpenML through scikit-learn** | `fetch_openml("titanic", version=1, as_frame=True)` | No |
| **Kaggle** | Download `train.csv` from the Titanic competition | No |
| **A CSV file on GitHub** | `pd.read_csv("<link>")` | ✅ Yes, as a backup |

The versions have slightly different column names, which is why the notebook converts all column names to lowercase.

---

## About the Titanic dataset

### The story

The **RMS Titanic** was a huge passenger ship that sank in the North Atlantic in **April 1912** after hitting an iceberg on its first voyage. There were not enough lifeboats for everyone, and more than 1,500 people lost their lives.

The dataset records details about **891 passengers** (a sample of everyone on board) and whether each one survived.

### What we want to predict

> Given a passenger's details, did they **survive** (1) or **die** (0)?

This is a **classification** problem with two possible answers.

### The columns

| Column | Meaning | Type |
|--------|---------|------|
| `survived` | **The answer we predict.** 0 = died, 1 = survived | Number (label) |
| `pclass` | Ticket class: 1 = first, 2 = second, 3 = third | Number |
| `sex` | male or female | Words |
| `age` | Age in years | Number |
| `sibsp` | Number of siblings or spouses on board | Number |
| `parch` | Number of parents or children on board | Number |
| `fare` | Price paid for the ticket | Number |
| `embarked` | Port where they boarded: S = Southampton, C = Cherbourg, Q = Queenstown | Words |

### Key words

| Word | Meaning |
|------|---------|
| **Feature** | A column we use to make the prediction (age, sex, class...) |
| **Label / target** | The column we want to predict (`survived`) |
| **Row / sample** | One passenger |
| **Training** | Letting the model learn from examples |

### Why is Titanic good for beginners?

- The story is well known, so predictions feel meaningful.
- It is small and runs in seconds on any laptop.
- It has **missing values**, which is realistic and teaches data cleaning.
- The patterns (women and children first, first class had better survival) are easy to understand.

### Things to remember

- It is a **small** dataset. Real projects often use millions of rows.
- It reflects **inequality** from 1912, such as differences by class and gender. A model that learns from this data learns those patterns too, which is a good reminder that AI can copy bias found in data.

---

⬅️ [[Home](https://claude.ai/chat/Home)](Home) | ➡️ Next: [[Data Cleaning with Pandas](https://claude.ai/chat/L1-Titanic-Data-Cleaning-with-Pandas)](L1-Titanic-Data-Cleaning-with-Pandas)