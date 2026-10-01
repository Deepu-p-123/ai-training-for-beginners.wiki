<html>
<body>
<!--StartFragment--><html><head></head><body><h1>🎓 AI Training for Beginners</h1>
<p>Welcome! This repository is a set of <strong>hands-on lessons that teach AI and machine learning from zero</strong>. Each lesson has a notebook you can run in your browser and a few wiki pages that explain every idea in simple words.</p>
<p><strong>You do not need</strong> a powerful computer, advanced maths, or earlier programming experience. You only need curiosity and a web browser.</p>
<hr>
<h2>🗺️ What's in this repository</h2>

Lesson | Topic | Notebook folder | Wiki pages | Status
-- | -- | -- | -- | --
1 | Machine learning basics with the Titanic dataset | 01-titanic/ | Pages starting with L1- | ✅ Available
2 | Spam filter (working with text) | 02-spam-filter/ | L2- | 🔜 Coming soon
3 | Crop disease detection (working with images) | 03-crop-disease/ | L3- | 🔜 Coming soon


<hr>
<h2>👩‍🏫 For teachers and trainers</h2>
<ul>
<li>Each lesson works for a <strong>60 to 90 minute session</strong>.</li>
<li>Pause at the 🤔 discussion questions before moving on.</li>
<li>Run the first few cells yourself on screen, then let students try the ✏️ activities.</li>
<li>To add a new lesson: create a numbered folder (like <code>02-spam-filter/</code>), upload the notebook, and add wiki pages with the matching <code>L2-</code> prefix.</li>
</ul>
<hr>
<h2>📬 Feedback</h2>
<p>Found a mistake or have an idea for a new lesson? Open an <strong>Issue</strong> from the repository's <strong>Issues</strong> tab and describe it. Suggestions from students are very welcome.</p>
<p>Happy learning! 🚀</p></body></html><!--EndFragment-->
</body>
</html># 🎓 AI Training for Beginners

Welcome! This repository is a set of **hands-on lessons that teach AI and machine learning from zero**. Each lesson has a notebook you can run in your browser and a few wiki pages that explain every idea in simple words.

**You do not need** a powerful computer, advanced maths, or earlier programming experience. You only need curiosity and a web browser.

---

## 🗺️ What's in this repository

| Lesson | Topic | Notebook folder | Wiki pages | Status |
|--------|-------|-----------------|------------|--------|
| **1** | Machine learning basics with the **Titanic** dataset | `01-titanic/` | Pages starting with `L1-` | ✅ Available |
| **2** | Spam filter (working with text) | `02-spam-filter/` | `L2-` | 🔜 Coming soon |
| **3** | Crop disease detection (working with images) | `03-crop-disease/` | `L3-` | 🔜 Coming soon |

New lessons are added over time. Each one gets its own numbered folder and its own set of wiki pages.

---

## 🚀 How to use this repository

### Step 1: Open the lesson notebook

Go to the lesson folder, click the `.ipynb` file, and open it in Google Colab (the easiest way, nothing to install).

**Open in Colab link format:**

```
https://colab.research.google.com/github/YOUR-USERNAME/YOUR-REPO-NAME/blob/main/01-titanic/titanic_ml_for_beginners.ipynb
```

> 👩‍🏫 *Teacher note: replace `YOUR-USERNAME` and `YOUR-REPO-NAME` with your own, and share this link with students.*

You can also paste the notebook's GitHub address at [[colab.research.google.com](https://colab.research.google.com/)](https://colab.research.google.com) → **GitHub** tab.

### Step 2: Save your own copy

In Colab, choose **File → Save a copy in Drive**. That way your changes and experiments are saved in your own account and the original stays untouched.

### Step 3: Run the cells one by one

- Click a code cell and press **Shift + Enter** to run it.
- Run the cells **in order from top to bottom**. Later cells depend on earlier ones.
- If something breaks, choose **Runtime → Restart and run all**.

### Step 4: Read the wiki alongside

When the notebook uses a word or idea you don't know (like *decision tree*, *gini*, or *missing values*), open the matching wiki page. The wiki explains everything in plain language with small examples.

### Step 5: Try the ✏️ activities

Each notebook has **"Your turn"** activities and **challenge exercises**. Change a number, re-run the cell, and see what happens. That is how you really learn.

---

## 📚 Lesson 1 pages (Titanic)

Read in this order:

1. [[Scikit-Learn and Datasets](https://claude.ai/chat/L1-Titanic-Scikit-Learn-and-Datasets)](L1-Titanic-Scikit-Learn-and-Datasets): what scikit-learn is, the datasets it offers, and the Titanic dataset
2. [[Data Cleaning with Pandas](https://claude.ai/chat/L1-Titanic-Data-Cleaning-with-Pandas)](L1-Titanic-Data-Cleaning-with-Pandas): fixing missing values and turning words into numbers
3. [[Algorithms Used](https://claude.ai/chat/L1-Titanic-Algorithms-Used)](L1-Titanic-Algorithms-Used): decision tree, random forest, overfitting, and how results are measured

---

## 🧭 How every lesson is organised

All lessons follow the same simple pattern, so once you finish one, the next feels familiar.

```
 Data  ──►  Clean  ──►  Split  ──►  Train  ──►  Test  ──►  Improve
```

| Stage | Plain meaning |
|-------|---------------|
| **Data** | Collect and look at examples |
| **Clean** | Fix problems like missing values |
| **Split** | Keep some data hidden for a fair test |
| **Train** | Let the computer find patterns |
| **Test** | Check if it works on new data |
| **Improve** | Try better settings or a better method |

---

## 💻 Running the notebooks on your own computer (optional)

If you prefer not to use Colab:

1. Install [[Python](https://www.python.org/downloads/)](https://www.python.org/downloads/) (version 3.9 or newer).
2. Install the libraries:
   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn jupyter
   ```
3. Download the notebook, open a terminal in its folder, and run:
   ```bash
   jupyter notebook
   ```

An **internet connection is needed** the first time, because the notebook downloads the dataset.

---

## 💡 Tips for learning well

- **Don't just press Run.** Before running a cell, guess what it will show.
- **Break things on purpose.** Change a value and see what happens. You can always restart.
- **Use the discussion questions** (🤔). Talk about them with classmates.
- **Take it slowly.** One lesson per sitting is plenty.
- **Questions are normal.** Write them down and ask your trainer.

---

## 🛠️ Common problems

| Problem | What to try |
|---------|-------------|
| `NameError: name 'df' is not defined` | You skipped a cell. Choose **Runtime → Restart and run all** |
| `ModuleNotFoundError` | A library is missing. Run `pip install library-name` |
| Dataset fails to download | Check your internet connection and run the cell again |
| Results differ slightly from a classmate | Check that the `random_state` value is the same |

---

## 👩‍🏫 For teachers and trainers

- Each lesson works for a **60 to 90 minute session**.
- Pause at the 🤔 discussion questions before moving on.
- Run the first few cells yourself on screen, then let students try the ✏️ activities.
- To add a new lesson: create a numbered folder (like `02-spam-filter/`), upload the notebook, and add wiki pages with the matching `L2-` prefix.

---

## 📬 Feedback

Found a mistake or have an idea for a new lesson? Open an **Issue** from the repository's **Issues** tab and describe it. Suggestions from students are very welcome.

Happy learning! 🚀