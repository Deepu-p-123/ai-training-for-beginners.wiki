<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Page 2: Data Cleaning with Pandas</h1>
<h2>Why clean data?</h2>
<p>Real data is messy. There are empty cells, words where numbers are needed, and sometimes mistakes.
A model cannot learn well from messy data ("garbage in, garbage out"). Data scientists often spend <strong>more time cleaning data than building models</strong>.</p>
<p><strong>Pandas</strong> is the Python library for working with tables of data. A table in pandas is called a <strong>DataFrame</strong>, usually stored in a variable named <code>df</code>.</p>
<pre><code class="language-python">import pandas as pd
import seaborn as sns

df = sns.load_dataset("titanic")
df = df[["survived", "pclass", "sex", "age", "sibsp", "parch", "fare", "embarked"]]
</code></pre>
<hr>
<h2>Step 1: Look at your data first</h2>
<pre><code class="language-python">df.head()        # first 5 rows
df.shape         # (rows, columns)  →  (891, 8)
df.info()        # column names, types, and non-empty counts
df.describe()    # average, min, max of number columns
</code></pre>
<hr>
<h2>Step 2: Find missing values</h2>
<pre><code class="language-python">df.isnull().sum()
</code></pre>
<p>Output:</p>
<pre><code>survived      0
pclass        0
sex           0
age         177     ← 177 passengers have no age
sibsp         0
parch         0
fare          0
embarked      2     ← 2 passengers have no boarding port
</code></pre>
<p><code>isnull()</code> marks every empty cell as <code>True</code>. <code>sum()</code> counts them for each column.</p>
<blockquote>
<p>💡 <strong>Tip:</strong> In the full Titanic table there is also a <code>deck</code> column with 688 missing values. It is so empty that we simply leave it out of our notebook.</p>
</blockquote>
<hr>
<h2>Step 3: Decide how to handle missing values</h2>
<p>You have three main choices.</p>

Option | When to use it | Code
-- | -- | --
Drop the rows | Very few rows are missing | df.dropna()
Drop the column | Most of the column is empty | df.drop("deck", axis=1)
Fill in a value | A moderate amount is missing, and you don't want to lose the rows | df["age"].fillna(...)


<blockquote>
<p>⚠️ <strong>Careful with duplicates:</strong> The Titanic table has 111 rows that look identical across our 8 columns. That does <strong>not</strong> mean they are mistakes. Many passengers really did have the same class, sex, age, and fare. We don't remove them. Always think before deleting.</p>
</blockquote>
<hr>
<h2>The whole cleaning process in one place</h2>
<pre><code class="language-python"># 1. Fill missing values
df["age"] = df["age"].fillna(df["age"].median())
df["embarked"] = df["embarked"].fillna(df["embarked"].mode()[0])

# 2. Turn words into numbers
df["sex"] = df["sex"].map({"male": 0, "female": 1})
df = pd.get_dummies(df, columns=["embarked"])

# 3. Confirm nothing is missing
print(df.isnull().sum().sum())   # 0
df.head()
</code></pre>
<h2>✏️ Practice</h2>
<ol>
<li>Print how many passengers are missing an age, then fill them with the <strong>mean</strong> instead of the median. Does the model accuracy change?</li>
<li>Create a new column <code>family_size = sibsp + parch + 1</code>.</li>
<li>Count how many passengers are older than 60: <code>len(df[df["age"] &gt; 60])</code>.</li>
</ol>
<hr>
<p>⬅️ <a href="https://claude.ai/chat/L1-Titanic-Scikit-Learn-and-Datasets">Scikit-Learn and Datasets</a> | 🏠 <a href="https://claude.ai/chat/Home">Home</a> | ➡️ Next: <a href="https://claude.ai/chat/L1-Titanic-Algorithms-Used">Algorithms Used</a></p></body></html><!--EndFragment-->
</body>
</html># Page 2: Data Cleaning with Pandas

## Why clean data?

Real data is messy. There are empty cells, words where numbers are needed, and sometimes mistakes.
A model cannot learn well from messy data ("garbage in, garbage out"). Data scientists often spend **more time cleaning data than building models**.

**Pandas** is the Python library for working with tables of data. A table in pandas is called a **DataFrame**, usually stored in a variable named `df`.

```python
import pandas as pd
import seaborn as sns

df = sns.load_dataset("titanic")
df = df[["survived", "pclass", "sex", "age", "sibsp", "parch", "fare", "embarked"]]
```

---

## Step 1: Look at your data first

```python
df.head()        # first 5 rows
df.shape         # (rows, columns)  →  (891, 8)
df.info()        # column names, types, and non-empty counts
df.describe()    # average, min, max of number columns
```

---

## Step 2: Find missing values

```python
df.isnull().sum()
```

Output:

```
survived      0
pclass        0
sex           0
age         177     ← 177 passengers have no age
sibsp         0
parch         0
fare          0
embarked      2     ← 2 passengers have no boarding port
```

`isnull()` marks every empty cell as `True`. `sum()` counts them for each column.

> 💡 **Tip:** In the full Titanic table there is also a `deck` column with 688 missing values. It is so empty that we simply leave it out of our notebook.

---

## Step 3: Decide how to handle missing values

You have three main choices.

| Option | When to use it | Code |
|--------|---------------|------|
| **Drop the rows** | Very few rows are missing | `df.dropna()` |
| **Drop the column** | Most of the column is empty | `df.drop("deck", axis=1)` |
| **Fill in a value** | A moderate amount is missing, and you don't want to lose the rows | `df["age"].fillna(...)` |

### Why not just delete rows with missing ages?

That would remove 177 of 891 passengers, about 20% of our data. Small datasets cannot afford that, so we **fill** the gaps.

### Filling a number column: median

```python
df["age"] = df["age"].fillna(df["age"].median())
```

**Median** is the middle value when all ages are sorted. We use it instead of the **mean** (average) because a few very high or very low values can pull the average, while the median stays steady.

| | Value for Titanic ages |
|---|---|
| Mean | about 29.7 |
| Median | 28.0 |

### Filling a word column: most common value

```python
df["embarked"] = df["embarked"].fillna(df["embarked"].mode()[0])
```

**Mode** is the value that appears most often. For a category like the boarding port, it doesn't make sense to use an average, so we use the most common one.

### Check that it worked

```python
df.isnull().sum().sum()     # should print 0
```

### ⚠️ Filling has a cost

Every passenger with a missing age now has age 28. That is a guess, not the truth. It's a simple approach that works well enough for learning, but more advanced projects use smarter methods, such as predicting the missing age from other columns.

---

## Step 4: Turn words into numbers

Models can only do maths, so **words must become numbers**. This is called **encoding**.

### Two categories: use a map

`sex` has just two values, so we map each to 0 or 1.

```python
df["sex"] = df["sex"].map({"male": 0, "female": 1})
```

| Before | After |
|--------|-------|
| male | 0 |
| female | 1 |

### Three or more categories: one-hot encoding

`embarked` has three values (S, C, Q). We can't write S=0, C=1, Q=2, because the model might think Q is "bigger" than S. Instead, we create one **yes/no column** for each value.

```python
df = pd.get_dummies(df, columns=["embarked"])
```

| embarked | | embarked_C | embarked_Q | embarked_S |
|----------|---|-----------|-----------|-----------|
| S | → | False | False | True |
| C | → | True | False | False |
| Q | → | False | True | False |

This is called **one-hot encoding** because exactly one column is "hot" (True) in each row.

---

## Other useful cleaning tools

| Task | Code |
|------|------|
| Remove duplicate rows | `df.drop_duplicates()` |
| Remove a column | `df.drop("column_name", axis=1)` |
| Rename a column | `df.rename(columns={"old": "new"})` |
| Change a column's type | `df["age"] = df["age"].astype(int)` |
| Make column names lowercase | `df.columns = df.columns.str.lower()` |
| Find rows meeting a condition | `df[df["age"] > 60]` |

> ⚠️ **Careful with duplicates:** The Titanic table has 111 rows that look identical across our 8 columns. That does **not** mean they are mistakes. Many passengers really did have the same class, sex, age, and fare. We don't remove them. Always think before deleting.

---

## The whole cleaning process in one place

```python
# 1. Fill missing values
df["age"] = df["age"].fillna(df["age"].median())
df["embarked"] = df["embarked"].fillna(df["embarked"].mode()[0])

# 2. Turn words into numbers
df["sex"] = df["sex"].map({"male": 0, "female": 1})
df = pd.get_dummies(df, columns=["embarked"])

# 3. Confirm nothing is missing
print(df.isnull().sum().sum())   # 0
df.head()
```

## ✏️ Practice

1. Print how many passengers are missing an age, then fill them with the **mean** instead of the median. Does the model accuracy change?
2. Create a new column `family_size = sibsp + parch + 1`.
3. Count how many passengers are older than 60: `len(df[df["age"] > 60])`.

---

⬅️ [[Scikit-Learn and Datasets](https://claude.ai/chat/L1-Titanic-Scikit-Learn-and-Datasets)](L1-Titanic-Scikit-Learn-and-Datasets) | 🏠 [[Home](https://claude.ai/chat/Home)](Home) | ➡️ Next: [[Algorithms Used](https://claude.ai/chat/L1-Titanic-Algorithms-Used)](L1-Titanic-Algorithms-Used)