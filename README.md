<div align="center">

# Feature Engineering and Selection

### Companion notebooks: the concepts explained step by step, with every result computed in front of you

Notebooks that follow the book by Max Kuhn and Kjell Johnson,<br>
from the first straight line to finding the predictors that matter. Written for people who are learning this for the first time.

[![Chapters](https://img.shields.io/badge/chapters-12%20of%2012-f2a600)](#the-notebooks)
[![Runs on Colab](https://img.shields.io/badge/Google%20Colab-no%20GPU%20needed-F9AB00?logo=googlecolab&logoColor=white)](#getting-started)
[![Python](https://img.shields.io/badge/Python-3-3776AB?logo=python&logoColor=white)](#getting-started)
[![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white)](https://scikit-learn.org)

[Notebooks](#the-notebooks) &nbsp;|&nbsp; [Getting started](#getting-started) &nbsp;|&nbsp; [Where to begin](#where-to-begin) &nbsp;|&nbsp; [Experiments](#what-the-experiments-show) &nbsp;|&nbsp; [FAQ](#faq) &nbsp;|&nbsp; [Credits](#credits-and-rights)

</div>

---

## Why this repository

The same information can help a model or be useless to it. The form decides: a date can be a number, a weekday or the distance to the next holiday. The book is about finding the right form, and it contains very little code. These notebooks add the calculations and the pictures, so that you can watch each idea at work.

- **The concept comes first.** You don't need to know a library. Read the text and the plots, and treat the code as proof that the numbers are real. Long drawing cells are folded away.
- **Every formula is taken apart.** It starts with the problem it solves, then an everyday picture and a small example that you can check with a pencil. Formulas that aren't in the book are marked as *extra formula* from chapter 4 on.
- **Every result is explained.** Each plot comes with help on how to read it, why it looks that way and where it can mislead you.
- **The outputs are already there.** All notebooks were run from top to bottom. You can study them on GitHub without starting anything.
- **The data are those of the book.** Train rides in Chicago, stroke patients, dating profiles, houses in Ames. Where our numbers differ from the book, the text says so.

## The notebooks

| # | Chapter | What you see | Run time | Run |
|:-:|---|---|:-:|---|
| 1 | [Introduction](01.Introduction.ipynb) | Why the form of a predictor matters, overfitting, bias and variance, and a first real project | 9 min | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/farrelrassya/Feature-Engineering-and-Selection-A-Practical-Approach-for-Predictive-Models/blob/main/01.Introduction.ipynb) |
| 2 | [Illustrative Example: Predicting Risk of Ischemic Stroke](02.Illustrative_Example_Predicting_Risk_of_Ischemic_Stroke.ipynb) | A complete analysis with 126 patients, from the first plot to the final test | 7 min | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/farrelrassya/Feature-Engineering-and-Selection-A-Practical-Approach-for-Predictive-Models/blob/main/02.Illustrative_Example_Predicting_Risk_of_Ischemic_Stroke.ipynb) |
| 3 | [A Review of the Predictive Modeling Process](03.Review_of_the_Predictive_Modeling_Process.ipynb) | Metrics, data splitting, resampling, tuning, and a fair comparison of two models | 8 min | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/farrelrassya/Feature-Engineering-and-Selection-A-Practical-Approach-for-Predictive-Models/blob/main/03.Review_of_the_Predictive_Modeling_Process.ipynb) |
| 4 | [Exploratory Visualizations](04.Exploratory_Visualizations.ipynb) | Which plot answers which question, and how the mistakes of a model point to the next predictor | 2 min | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/farrelrassya/Feature-Engineering-and-Selection-A-Practical-Approach-for-Predictive-Models/blob/main/04.Exploratory_Visualizations.ipynb) |
| 5 | [Encoding Categorical Predictors](05.Encoding_Categorical_Predictors.ipynb) | Turning words into numbers: dummy variables, hashing, effect encoding, embeddings, text | 3 min | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/farrelrassya/Feature-Engineering-and-Selection-A-Practical-Approach-for-Predictive-Models/blob/main/05.Encoding_Categorical_Predictors.ipynb) |
| 6 | [Engineering Numeric Predictors](06.Engineering_Numeric_Predictors.ipynb) | Bending, splitting and condensing numbers: Box-Cox, splines, PCA and its relatives, autoencoders | 7 min | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/farrelrassya/Feature-Engineering-and-Selection-A-Practical-Approach-for-Predictive-Models/blob/main/06.Engineering_Numeric_Predictors.ipynb) |
| 7 | [Detecting Interaction Effects](07.Detecting_Interaction_Effects.ipynb) | When two predictors only make sense together, and how to find the few pairs that matter | 3 min | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/farrelrassya/Feature-Engineering-and-Selection-A-Practical-Approach-for-Predictive-Models/blob/main/07.Detecting_Interaction_Effects.ipynb) |
| 8 | [Handling Missing Data](08.Handling_Missing_Data.ipynb) | Why values are missing, how to see patterns in the gaps, and when to delete, mark or fill them | 5 min | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/farrelrassya/Feature-Engineering-and-Selection-A-Practical-Approach-for-Predictive-Models/blob/main/08.Handling_Missing_Data.ipynb) |
| 9 | [Working with Profile Data](09.Working_with_Profile_Data.ipynb) | Turning thousands of neighboring measurements into predictors, and testing the model on units it has never seen | 8 min | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/farrelrassya/Feature-Engineering-and-Selection-A-Practical-Approach-for-Predictive-Models/blob/main/09.Working_with_Profile_Data.ipynb) |
| 10 | [Feature Selection Overview](10.Feature_Selection_Overview.ipynb) | Why and how to remove predictors, which models suffer from useless ones, and how a careless selection fools you | 13 min | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/farrelrassya/Feature-Engineering-and-Selection-A-Practical-Approach-for-Predictive-Models/blob/main/10.Feature_Selection_Overview.ipynb) |
| 11 | [Greedy Search Methods](11.Greedy_Search_Methods.ipynb) | Scoring predictors one by one, recursive feature elimination, and why stepwise selection fools you | 16 min | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/farrelrassya/Feature-Engineering-and-Selection-A-Practical-Approach-for-Predictive-Models/blob/main/11.Greedy_Search_Methods.ipynb) |
| 12 | [Global Search Methods](12.Global_Search_Methods.ipynb) | Simulated annealing and genetic algorithms search 110 features for a good subset, and a way to ask for a small one | 11 min | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/farrelrassya/Feature-Engineering-and-Selection-A-Practical-Approach-for-Predictive-Models/blob/main/12.Global_Search_Methods.ipynb) |

## Getting started

**Just reading?** Click a chapter title above. GitHub shows the notebook with all its outputs. Some files are large and take a moment to appear.

**Running it yourself:**

1. Click **Open in Colab** next to a chapter.
2. Choose **Runtime > Run all**. You don't need a GPU, an account key or a file of your own.
3. Read along while it calculates.

Each notebook installs what it needs and downloads its own data.

<details>
<summary><b>Running on your own machine</b></summary>

<br>

The notebooks are built and tested on Google Colab. They run on an ordinary computer too, if you install the packages that Colab already brings along:

```bash
git clone https://github.com/farrelrassya/Feature-Engineering-and-Selection-A-Practical-Approach-for-Predictive-Models.git
cd Feature-Engineering-and-Selection-A-Practical-Approach-for-Predictive-Models
pip install jupyterlab pyreadr numpy pandas scipy matplotlib scikit-learn statsmodels lightgbm nltk torch cubist
jupyter lab
```

</details>

## Where to begin

Read the chapters in order if the topic is new to you. Chapter 3 is the foundation for everything after it. If you have a question in mind, take a shorter way:

| I want to... | Read |
|---|---|
| understand why good predictors beat a fancy model | 1 → 4 |
| see a whole analysis once, from start to end | 1 → 2 |
| know whether an improvement is real or luck | 3 → 2 |
| work with categories or text | 3 → 5 |
| work with skewed, curved or strongly correlated numbers | 3 → 6 |
| find predictors that only work together | 3 → 7 |
| deal with gaps in a table | 3 → 8 |
| work with sensor data, spectra or repeated measurements | 3 → 6 → 9 |
| have many columns and few rows | 3 → 10 → 11 |
| let the computer search for a good set of predictors | 3 → 10 → 12 |

You need school mathematics and a rough idea of what a regression is. The rest is explained when it first appears.

## What the experiments show

The numbers below were measured in the notebooks. Run them and check.

| Question | What came out | Chapter |
|---|---|:-:|
| Better model or better predictors? | Linear regression went from an error of **3.90** to **1.49** thousand rides, only with better predictors. With the first set, the best of eight models reached **3.33** | [1](01.Introduction.ipynb) |
| How much does a test with 37 patients tell you? | Little. The AUC was 0.69, and it could just as well lie anywhere between **0.49** and **0.85** | [2](02.Illustrative_Example_Predicting_Risk_of_Ischemic_Stroke.ipynb) |
| Can a tiny difference between two models be real? | Yes, if you compare them pair by pair. The same difference has a p-value of **0.58** unpaired and **0.005** paired | [3](03.Review_of_the_Predictive_Modeling_Process.ipynb) |
| What do you gain by looking at the mistakes of a model? | A forgotten predictor. With the holidays, the error fell from **2.66** to **1.57** | [4](04.Exploratory_Visualizations.ipynb) |
| Can pure noise look like a good predictor? | Yes. Encoded with the rows it was tested on, it reached an AUC of **0.75**. Done correctly: **0.50** | [5](05.Encoding_Categorical_Predictors.ipynb) |
| What happens when you cut a number into bins? | Without any real connection, **1 in 5** data sets showed an R squared of 20% or more | [6](06.Engineering_Numeric_Predictors.ipynb) |
| Do hundreds of interactions help more than two? | Not here. Two chosen pairs lowered the test error from **0.0713** to **0.0681**. A lasso with all 890 products stayed at **0.0715** | [7](07.Detecting_Interaction_Effects.ipynb) |
| Can you trust a table without gaps? | Not always. Closed train stations were recorded as **0 rides** for months, and no search for missing values finds them | [8](08.Handling_Missing_Data.ipynb) |
| Better model or better preparation, once more? | On raw spectra the errors of four models ranged from **3.0** to **6.5**. After the preparation all four were between **2.6** and **3.2** | [9](09.Working_with_Profile_Data.ipynb) |
| Can you classify people with random numbers? | It looks like it. With 300 of 10,000 random columns, chosen on all rows, the accuracy was **100%**. Chosen inside the resampling: **49%** | [10](10.Feature_Selection_Overview.ipynb) |
| Can you trust the R squared after stepwise selection? | No. With 50 useless predictors, the final model claimed an R squared of **0.31**. On new rows it was **-0.43**, worse than a plain average | [11](11.Greedy_Search_Methods.ipynb) |
| Do you need all 110 predictors? | No. A genetic algorithm found **29** that reached an AUC of **0.817** on the test set. The model with all of them reached **0.795** | [12](12.Global_Search_Methods.ipynb) |

These are small experiments, made for learning. They are not benchmarks.

## How a chapter is built

| Part | What it is for |
|---|---|
| **What you will learn** | The goals of the chapter in a few lines |
| **Main text** | The ideas in the order of the book, with calculations, plots and explanations |
| **Summary** | The chapter in a few points, and what comes next |
| **Under the hood** | Optional: small experiments that go beyond the book |

In the code, `# knob:` marks a value that you are invited to change. Where the book uses a larger value, the comment names it.

## FAQ

<details>
<summary><b>Do I need the book?</b></summary>
<br>
You can follow the notebooks without it. The authors have put the complete text online at <a href="https://feat.engineering/">feat.engineering</a>, and it's worth reading next to them.
</details>

<details>
<summary><b>I don't program. Can I still use this?</b></summary>
<br>
Yes. Read the text and the plots and skip the code. The explanations don't depend on it.
</details>

<details>
<summary><b>The book uses R. Why is this in Python?</b></summary>
<br>
The ideas don't depend on the language. The methods are the same, and the results agree with the book where the data and settings do.
</details>

<details>
<summary><b>Why do some numbers differ from the book?</b></summary>
<br>
Random splits differ between R and Python, and a few heavy calculations are smaller here so that they finish in minutes. The notebooks say so where it matters.
</details>

<details>
<summary><b>I found a mistake. Where do I report it?</b></summary>
<br>
Please open an <a href="https://github.com/farrelrassya/Feature-Engineering-and-Selection-A-Practical-Approach-for-Predictive-Models/issues">issue</a> with the chapter, the cell and what you expected.
</details>

## Credits and rights

This is an independent learning project. It is not affiliated with or endorsed by the authors or the publisher.

- **The book:** [*Feature Engineering and Selection: A Practical Approach for Predictive Models*](https://feat.engineering/) by Max Kuhn and Kjell Johnson (Chapman & Hall/CRC, 2019). The ideas, the structure and the examples are theirs. The explanations, the code and the figures here were made for these notebooks.
- **The authors' code and data** are in [topepo/FES](https://github.com/topepo/FES), under GPL-2. The notebooks download the data from there and from the sources named at the end of each chapter.
- **Datasets** keep their own terms.

If these notebooks help you, please support the authors and cite the book:

```bibtex
@book{kuhn2019feature,
  author    = {Max Kuhn and Kjell Johnson},
  title     = {Feature Engineering and Selection: A Practical Approach for Predictive Models},
  publisher = {Chapman and Hall/CRC},
  year      = {2019}
}
```

---

<div align="center">

Notebooks by [Farrel Rassya](https://github.com/farrelrassya). If they helped you, a star helps others find them.

</div>
