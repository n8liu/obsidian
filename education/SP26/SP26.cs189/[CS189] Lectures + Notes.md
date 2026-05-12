# [CS189] Lectures + Notes



# Lecture 1 - Introduction

Supervised Learning → given features (x1, x2, x3....) and target variable (y) we want to predict

- Binary Classification → the target variable (y) can be binary (taste acid or sweet)
    - or target variable (y) could be a regression (taste score: 1 to 100)
    - Partitioning → means dividing up the feature space into decision regions

![Image.png](%5BCS189%5D%20Lectures%20+%20Notes.assets/Image.png)

        - depth 2 partitioning → set a threshold
- Linear Classifier → draw a linear line to display boundary

![Image.png](%5BCS189%5D%20Lectures%20+%20Notes.assets/Image%20(2).png)

Training and Test Set → predict the future not that past

Supervised Learning → learn a relationship between observed {X, Y} pairs

- Classification → image labeling
- Regression → stock prediction

Unsupervised Learning → model the data without specific labels (their is no Y variable)

- Clustering & Density Estimation → discover hidden patterns, structures, and probability distributions in unlabeled data
    - Clustering, K-Means
- Dimensionality Reduction → simplifies high-dimensional datasets by reducing the number of features without using labeled target data
    - PCA

Reinforcement Learning → reward signals often with complex multi-step (discrete or continuous) action sequences.

![Image.png](%5BCS189%5D%20Lectures%20+%20Notes.assets/Image%20(3).png)

Learning Problem → what do I want to predict? how do i want to evaluate success? what data do i have?

Model Design → choose appropriate model

Optimization → define a loss. choose an optimization method

Predict & Evaluate → evaluate predictions based on evaluation metrics

# Lecture 2 - Data Tools

## Big picture

The lecture starts by explaining **why data comes first in machine learning**. The main message is that every ML workflow begins and ends with data: data is the raw material used for training, evaluation, and experimentation. Because of that, being able to **clean, inspect, transform, summarize, and visualize data** is a foundational skill both in research and in industry. The lecture frames data wrangling and visualization not as side skills, but as central ML skills.

The roadmap of the lecture is:

- pandas basics
- pandas data structures
- exploring DataFrames
- selecting and retrieving data
- filtering
- modifying DataFrames
- aggregation
- joining DataFrames
- visualization with Matplotlib and Plotly

## 1. pandas: the main table tool

The lecture introduces **pandas** as the standard Python library for working with tabular data. It emphasizes that pandas lets you:

- store data in table form,
- filter rows and columns,
- compute new values from existing data,
- apply numerical operations (often with NumPy),
- and do these operations efficiently using **vectorized computation**.

The overall point is that pandas is the default tool for structured data work in ML.

## 2. Core pandas data structures

The lecture explains three central ideas:

### DataFrame

A **DataFrame** is a full table: rows × columns. Each column can have a label and typically represents a variable or feature.

### Series

A **Series** is a one-dimensional labeled array. It has:

- **values**: the actual data
- **index**: labels for each item

The lecture uses a simple example:

```python
welcome_series = pd.Series(["welcome", "to", "CS 189"])
```

and points out that you can inspect `.values` and `.index`.

### Index

The **Index** stores the row labels used to identify entries. The visuals in the lecture show how a DataFrame is essentially a set of aligned Series sharing a common index.

## 3. Creating DataFrames

The lecture shows several ways to make a DataFrame:

- from a **CSV file**
- from a **dictionary**
- from a **list plus column names**
- from existing **Series** objects

One example builds a small campus-landmark table with columns like:

- `Landmark`
- `Type`
- `Height`
- `Year Built`

Another example reads a CSV:

```python
event_data = pd.read_csv("data/uc_berkeley_events.csv", index_col='Year')
```

This illustrates that real datasets often come from files, and that you can choose a meaningful column to serve as the index.

## 4. Exploring a DataFrame

A major theme of the lecture is that before doing analysis, you should first **understand the structure of your dataset**. The lecture highlights several utility methods:

- `head()` and `tail()`
- `info()`
- `describe()`
- `sample()`
- `value_counts()`
- `unique()`

### `head()` and `tail()`

These let you inspect the first or last few rows:

```python
df.head()      # default first 5 rows
df.tail(3)     # last 3 rows
```

This is useful for a quick sanity check of the table.

### `shape` and `size`

The lecture distinguishes these carefully:

- `df.shape` returns **(number of rows, number of columns)**
- `df.size` returns the **total number of elements**

Example: a 5×4 DataFrame has shape `(5, 4)` and size `20`.

### `sample()`

This randomly samples rows:

- `.sample(n=#)` for a fixed number of rows
- `.sample(frac=#)` for a fraction of rows
- `replace=True` to allow repeated selection
- `random_state=42` for reproducibility

This is important for quick inspection or reproducible experiments.

### `value_counts()` and `unique()`

For a Series:

- `value_counts()` counts how often each distinct value appears
- `unique()` returns the distinct values themselves

Example:

```python
df['Type'].value_counts()
df['Type'].unique()
```

This is useful for understanding categorical columns.

## 5. Selecting and retrieving data

This is one of the most important sections. The lecture explains three different selection styles.

## 5a. `iloc[]`: integer-position-based selection

`iloc[]` selects by **numerical position**, not by label. Rows and columns are indexed starting from 0, following normal Python conventions. The lecture emphasizes that arguments to `iloc` can be:

- a **list**
- a **slice**
- a **single value**

Examples shown include:

```python
df.iloc[[1, 2]]
df.iloc[[1, 2], [1, 2, 3]]
df.iloc[2:4]
df.iloc[:, 1:2]
df.iloc[:, 0]
df.iloc[2]
df.iloc[0, 1]
```

A key rule: **`iloc` slicing is exclusive on the right endpoint**, like standard Python slicing. So `2:4` means rows 2 and 3, not 4.

## 5b. `loc[]`: label-based selection

`loc[]` selects by **row labels and column labels**. It also accepts:

- a **list**
- a **slice**
- a **single value**

Examples:

```python
df.loc[[1, 2]]
df.loc[[1, 2], ['Type', 'Height', 'Year Built']]
df.loc[2:3]
df.loc[:, 'Landmark':'Height']
df.loc[:, 'Landmark']
df.loc[2]
df.loc[0, 'Type']
```

The crucial contrast with `iloc` is that **`loc` slicing is inclusive on the right endpoint**. So a label slice like `'Landmark':'Height'` includes both ends.

## 5c. Bracket notation `[]`: context-dependent selection

The lecture warns that plain brackets `[]` are **context-sensitive**. They accept only one argument, but that argument can mean different things:

- a **slice of row numbers**
- a **list of column labels**
- a **single column label**

Examples:

```python
df[1:3]                          # row slice
df[['Landmark', 'Year Built']]   # multiple columns
df['Year Built']                 # one column
```

This matters because `[]` does not behave like a single universal indexing system; its meaning depends on what you pass in.

## 6. Filtering data with Boolean masks

The next section shows how to select rows by condition. The lecture explains that both `.loc` and `[]` can accept a **Boolean array/Series**. Rows corresponding to `True` are kept; rows corresponding to `False` are dropped.

Example:

```python
df['Height'] > 50
df[df['Height'] > 50]
df.loc[df['Height'] > 50]
```

The first expression creates a Boolean Series; the second and third use it to filter rows.

### Combining conditions

The lecture then shows how to combine multiple Boolean conditions:

```python
df[(df['Height'] > 50) & (df['Type'] == 'Library')]
```

It introduces bitwise operators for Boolean arrays:

- `~` for NOT
- `|` for OR
- `&` for AND
- `^` for XOR

This is important because filtering in pandas often relies on combining several logical criteria at once.

## 7. Modifying a DataFrame

The lecture next covers common structural edits.

### Adding or changing columns

You can create or overwrite a column by assigning to bracket notation:

```python
df['Experience'] = [2, 5, 1, 8, 4]
df['Height_Increase'] = df['Height'] * 0.1
```

This demonstrates both:

- assigning explicit data
- computing a new column from an old one with vectorized arithmetic

### Dropping columns

The lecture highlights a very important pandas behavior: **many operations are not in-place**.

Example:

```python
df.drop(columns=['Experience'])
print(df)
```

Nothing changes in `df` unless you either:

- use `inplace=True`, or
- reassign the result back to `df`

So the correct forms are:

```python
df.drop(columns=['Experience'], inplace=True)
```

or

```python
df = df.drop(columns=['Experience'])
```

### Sorting

The lecture introduces:

```python
df.sort_values(by='Column', ascending=True)
df.sort_values(by=['Col1', 'Col2'], ascending=[True, False])
```

It shows sorting by one column, such as `Height`, and by multiple columns such as `Height` and `Type`. The key idea is that sorting can make patterns easier to inspect and organize.

## 8. Handling missing values

The lecture briefly introduces missing-data handling as a common real-world issue. It focuses on two goals:

- **detecting** missing values
- **handling** missing values by either removing them or imputing them

Methods mentioned include:

```python
df_missing.isnull()   # detect missing entries
df_missing.dropna()   # remove rows/entries with missing values
df_missing.fillna()   # fill missing values
```

The lecture does not go deeply into imputation strategy here, but it clearly signals that missing values are routine and must be dealt with explicitly.

## 9. Aggregation and summarization

Another central topic is reducing many values into useful summaries.

The lecture shows simple aggregate methods like:

- `sum()`
- `mean()`
- `median()`
- `min()`
- `max()`
- `count()`
- `nunique()`
- `prod()`

It also introduces statistical functions:

- `std()`
- `var()`
- `sem()`
- `skew()`

And logical/index-based ones:

- `any()`
- `all()`
- `first()`
- `last()`
- `idxmin()`
- `idxmax()`

Examples include:

```python
df['Height'].mean()
df['Height'].std()
df['Height'].idxmax()
```

The purpose is to turn raw columns into interpretable summaries.

## 10. Grouping data with `groupby`

The lecture explains **grouping** as a two-step idea:

1. split rows into categories,
2. compute summaries inside each category.

For example, you might group landmarks by `Type` and then compute something like the average or maximum height per type. This is described as powerful because it lets you both:

- do large operations across many subsets at once,
- and summarize structure/trends in the data.

A `groupby` operation is described as involving:

- splitting,
- applying a function,
- combining results.

The lecture shows examples such as:

```python
augmented_df.groupby('Type').agg(mean)
```

and notes that `.agg()` can take many kinds of aggregation functions:

```python
.agg(sum)
.agg(np.sum)
.agg("sum")
.agg(max)
.agg(np.max)
.agg("max")
.agg(np.mean)
.agg("mean")
.agg("first")
.agg("last")
```

It also points out that some operations can be called directly:

```python
df.groupby("Type").mean()
```

### Grouping by multiple columns

The lecture extends this to multi-key grouping:

```python
augmented_df.groupby(['Type', 'Campus'])[['Height']].agg('max')
```

This creates grouped summaries across combinations of categories.

### `pivot_table`

Because multi-column grouping can create multi-index outputs, the lecture introduces `pivot_table` as a clearer way to organize such results into row/column format:

```python
pd.pivot_table(
    augmented_df,
    index='Type',
    columns='Campus',
    values='Height',
    aggfunc='max'
)
```

So pivot tables are presented as a convenient reshaping tool for grouped summaries.

## 11. Joining DataFrames

The lecture then moves to combining separate tables. It explains that joins let you merge data from different sources using a common key or index. The example used is joining **landmarks** with **historical events**.

Examples shown include both `.join()` and `.merge()`:

```python
landmarks.join(event_data.set_index('Year'), on='Year Built', how='inner')
```

and

```python
landmarks.merge(event_data, how='inner', left_on='Year Built', right_on='Year')
```

The lecture covers standard join types:

- **Inner join**: only rows with matching keys in both tables
- **Outer join**: all rows from both tables, filling unmatched spots with `NaN`
- **Left join**: all rows from the left table, plus matches from the right
- **Right join**: all rows from the right table, plus matches from the left

This is a key concept for ML pipelines, where information often lives in multiple related tables.

## 12. Visualization: why it matters

The lecture ends by shifting from data manipulation to visualization. It gives two motivations:

- **Insight**: visualizations help reveal patterns, trends, and structure in the data
- **Communication**: they help explain those trends to others

The course says it will address both, but will emphasize visualization as a tool for gaining insight.

## 13. Visualization tools discussed

The lecture lists several tools used in ML workflows:

- **Weights & Biases** for tracking runs and model artifacts
- **Matplotlib** for static plots
- **Plotly** for interactive plots

### Matplotlib

Matplotlib is presented as a versatile library for static, publication-quality figures. Types of plots mentioned include:

- line plots
- scatter plots
- histograms
- bar plots
- heatmaps
- box plots

### Why the course emphasizes Plotly

The lecture explicitly says that many people would correctly argue students should learn Matplotlib because it has long been the gold standard in Python plotting and is still common in academic papers. But the course chooses to emphasize **Plotly** (and Weights & Biases) because they are more interactive and make it easier to quickly explore data. Since the course values rapid insight, interactivity is a major reason for this choice.

## 14. Three ways to plot with Plotly

The lecture presents three levels of Plotly use:

### 1. pandas built-in plotting functions

First configure pandas:

```python
pd.set_option('plotting.backend', 'plotly')
```

Then call:

```python
mpg.plot(kind='scatter', x='weight', y='mpg', color='origin',
         title='MPG vs. Weight by Origin', width=800, height=600)
```

This is described as the easiest entry point.

### 2. Plotly Express

This is presented as easy but more expressive:

```python
import plotly.express as px
px.scatter(mpg, x='weight', y='mpg', color='origin', size='cylinders',
           hover_data=mpg.columns,
           title='MPG vs. Weight by Origin',
           width=800, height=600)
```

The lecture emphasizes mapping columns to visual encodings like:

- x
- y
- color
- size
- shape
- hover information

### 3. Graphics objects

This is the most advanced, more like Matplotlib in spirit, and requires learning more of Plotly’s underlying concepts.

## 15. How the lecture wants students to think

The lecture’s deeper message is not just “memorize pandas syntax.” It is teaching a workflow:

1. load data,
2. inspect it,
3. select the relevant parts,
4. filter and transform it,
5. summarize it,
6. combine tables when needed,
7. visualize patterns interactively.

That is essentially the first layer of any practical ML pipeline.

## Most important takeaways

The highest-value ideas from the lecture are:

- **pandas DataFrames and Series** are the basic structures for tabular ML data.
- Use `head`, `shape`, `sample`, `value_counts`, and related tools to inspect data before analyzing it.
- Know the difference between **`iloc`** and **`loc`**:
    - `iloc` uses integer positions and right-exclusive slices
    - `loc` uses labels and right-inclusive slices
- Plain `[]` is **context-dependent**, so be careful with it.
- Filtering usually works through **Boolean masks** and operators like `&`, `|`, and `~`.
- Many pandas operations are **not in-place**, so reassignment or `inplace=True` matters.
- Aggregation, grouping, and pivot tables are essential for summarizing trends.
- Joins are how you combine related datasets.
- Visualization is central to analysis, and this course leans toward **interactive tools like Plotly** for faster insight.

If you'd like, I can also turn this into a **one-page study guide** or a **section-by-section cheat sheet of pandas commands from the lecture**.



# Lecture 3 - Machine Learning Mechanics

Learning Problems → what do you want to predict?

- understanding the data
    - how much data do we have?
    - how many dimensions?
    - what are the labels?
    - errors?

![Screenshot 2026-03-16 at 1.33.27 PM.png](%5BCS189%5D%20Lectures%20+%20Notes.assets/Screenshot%202026-03-16%20at%201.33.27%E2%80%AFPM.png)

Supervised Learning → functional relationship, the fastest way to learn because it requires the least amount of data

- Classification Problems → the labels are discrete classes or categories
    - Binary Classification → two classes (spam vs non-spam)
    - Multi-class Classification → more than two classes (foods: hotdog, burger, etc)
    - How to evaluate a good classifier?
        - Accuracy → number of correct predictions / total number of examples → ex 85 correct out of 100 examples in the text set, then you have a test set accuracy of 85%
            - Issues with accuracy
                1. Type 1 Error → False Positive / Incorrect rejection of Null Hypothesis
                2. Type 2 Error → Missed Detection / Null was false but failed to reject it
    - How do we evaluate the model?
        - Generalization → the ability of a model to perform well on new, unseen data sampled from the same distribution
    - Validation Split

![Screenshot 2026-03-16 at 1.47.05 PM.png](%5BCS189%5D%20Lectures%20+%20Notes.assets/Screenshot%202026-03-16%20at%201.47.05%E2%80%AFPM.png)

Model Design

- Feature Engineering → the process of selecting and encoding input features from the raw features
    - Selecting Features → include the right features can help improve model performance
        - adding new features → improve performance
        - too many features → can be harmful, overfitting
        - add features then test then remove features etc to find best performance
    - Encoding Features → some features may need to be transformed into appropriate numeric representation
        - categorical data, text, images, etc require transformation
        - Encoding Numerical Data → numerical features require no modifications
            - Categorical Features → ZIP code, product SKU, numerical coding of strings
                - One-Hot Encoding → takes categorical features and generates multiple binary features
            - Heavily Skewed Features → click counts, user content, prizing
                - Log Transformation
            - Feature Standardization → features with different magnitudes and variability can complicate model optimization , Z-Scores
                - compute mean and variance to obtain a zero mean and unit variance, which would improve the model fitting process
        - Encoding Text Data → several methods for encoding a string of text (all methods produce a vector)
            - One-Hot Encoding → categorical strings like color, state, name
            - Bag-of-Words Encoding → the classic method for encoding multi-word strings is ti use bag-of-words
                - each word in the vocabulary is encoded as a separate column with occurrence or count of each word
            - Learning Vector Embeddings → today we often use large language models to convert a string of text to fixed vectors
        - Encoding Image Data → images can be thought of as 3 dimensional tensors (all methods produce a vector)
            - Flatten the Image Tensor → worst approach
            - Transformations → color space and pixel normalization
            - Hand Craft Features → edge detectors, texture descriptors
            - Deep Learning Representations → use neural networks to learn embeddings 

The Linear Regression Model Family

![Screenshot 2026-03-16 at 2.13.33 PM.png](%5BCS189%5D%20Lectures%20+%20Notes.assets/Screenshot%202026-03-16%20at%202.13.33%E2%80%AFPM.png)

Inductive Biases → the set of assumptions made in the model design to enable generalization beyond the training data



Linear Models vs Non-Linear Models

- Linear Models → Decision Boundaries
- Non-linear Models → 

Complexity and Overfitting

- best not to underfit or overfit
- Regularization → the process of adding constraints or penalties to the learning process to improve generalization

## Big picture

The lecture starts by explaining **why data comes first in machine learning**. The main message is that every ML workflow begins and ends with data: data is the raw material used for training, evaluation, and experimentation. Because of that, being able to **clean, inspect, transform, summarize, and visualize data** is a foundational skill both in research and in industry. The lecture frames data wrangling and visualization not as side skills, but as central ML skills.

The roadmap of the lecture is:

- pandas basics
- pandas data structures
- exploring DataFrames
- selecting and retrieving data
- filtering
- modifying DataFrames
- aggregation
- joining DataFrames
- visualization with Matplotlib and Plotly

## 1. pandas: the main table tool

The lecture introduces **pandas** as the standard Python library for working with tabular data. It emphasizes that pandas lets you:

- store data in table form,
- filter rows and columns,
- compute new values from existing data,
- apply numerical operations (often with NumPy),
- and do these operations efficiently using **vectorized computation**.

The overall point is that pandas is the default tool for structured data work in ML.

## 2. Core pandas data structures

The lecture explains three central ideas:

### DataFrame

A **DataFrame** is a full table: rows × columns. Each column can have a label and typically represents a variable or feature.

### Series

A **Series** is a one-dimensional labeled array. It has:

- **values**: the actual data
- **index**: labels for each item

The lecture uses a simple example:

```python
welcome_series = pd.Series(["welcome", "to", "CS 189"])
```

and points out that you can inspect `.values` and `.index`.

### Index

The **Index** stores the row labels used to identify entries. The visuals in the lecture show how a DataFrame is essentially a set of aligned Series sharing a common index.

## 3. Creating DataFrames

The lecture shows several ways to make a DataFrame:

- from a **CSV file**
- from a **dictionary**
- from a **list plus column names**
- from existing **Series** objects

One example builds a small campus-landmark table with columns like:

- `Landmark`
- `Type`
- `Height`
- `Year Built`

Another example reads a CSV:

```python
event_data = pd.read_csv("data/uc_berkeley_events.csv", index_col='Year')
```

This illustrates that real datasets often come from files, and that you can choose a meaningful column to serve as the index.

## 4. Exploring a DataFrame

A major theme of the lecture is that before doing analysis, you should first **understand the structure of your dataset**. The lecture highlights several utility methods:

- `head()` and `tail()`
- `info()`
- `describe()`
- `sample()`
- `value_counts()`
- `unique()`

### `head()` and `tail()`

These let you inspect the first or last few rows:

```python
df.head()      # default first 5 rows
df.tail(3)     # last 3 rows
```

This is useful for a quick sanity check of the table.

### `shape` and `size`

The lecture distinguishes these carefully:

- `df.shape` returns **(number of rows, number of columns)**
- `df.size` returns the **total number of elements**

Example: a 5×4 DataFrame has shape `(5, 4)` and size `20`.

### `sample()`

This randomly samples rows:

- `.sample(n=#)` for a fixed number of rows
- `.sample(frac=#)` for a fraction of rows
- `replace=True` to allow repeated selection
- `random_state=42` for reproducibility

This is important for quick inspection or reproducible experiments.

### `value_counts()` and `unique()`

For a Series:

- `value_counts()` counts how often each distinct value appears
- `unique()` returns the distinct values themselves

Example:

```python
df['Type'].value_counts()
df['Type'].unique()
```

This is useful for understanding categorical columns.

## 5. Selecting and retrieving data

This is one of the most important sections. The lecture explains three different selection styles.

## 5a. `iloc[]`: integer-position-based selection

`iloc[]` selects by **numerical position**, not by label. Rows and columns are indexed starting from 0, following normal Python conventions. The lecture emphasizes that arguments to `iloc` can be:

- a **list**
- a **slice**
- a **single value**

Examples shown include:

```python
df.iloc[[1, 2]]
df.iloc[[1, 2], [1, 2, 3]]
df.iloc[2:4]
df.iloc[:, 1:2]
df.iloc[:, 0]
df.iloc[2]
df.iloc[0, 1]
```

A key rule: **`iloc` slicing is exclusive on the right endpoint**, like standard Python slicing. So `2:4` means rows 2 and 3, not 4.

## 5b. `loc[]`: label-based selection

`loc[]` selects by **row labels and column labels**. It also accepts:

- a **list**
- a **slice**
- a **single value**

Examples:

```python
df.loc[[1, 2]]
df.loc[[1, 2], ['Type', 'Height', 'Year Built']]
df.loc[2:3]
df.loc[:, 'Landmark':'Height']
df.loc[:, 'Landmark']
df.loc[2]
df.loc[0, 'Type']
```

The crucial contrast with `iloc` is that **`loc` slicing is inclusive on the right endpoint**. So a label slice like `'Landmark':'Height'` includes both ends.

## 5c. Bracket notation `[]`: context-dependent selection

The lecture warns that plain brackets `[]` are **context-sensitive**. They accept only one argument, but that argument can mean different things:

- a **slice of row numbers**
- a **list of column labels**
- a **single column label**

Examples:

```python
df[1:3]                          # row slice
df[['Landmark', 'Year Built']]   # multiple columns
df['Year Built']                 # one column
```

This matters because `[]` does not behave like a single universal indexing system; its meaning depends on what you pass in.

## 6. Filtering data with Boolean masks

The next section shows how to select rows by condition. The lecture explains that both `.loc` and `[]` can accept a **Boolean array/Series**. Rows corresponding to `True` are kept; rows corresponding to `False` are dropped.

Example:

```python
df['Height'] > 50
df[df['Height'] > 50]
df.loc[df['Height'] > 50]
```

The first expression creates a Boolean Series; the second and third use it to filter rows.

### Combining conditions

The lecture then shows how to combine multiple Boolean conditions:

```python
df[(df['Height'] > 50) & (df['Type'] == 'Library')]
```

It introduces bitwise operators for Boolean arrays:

- `~` for NOT
- `|` for OR
- `&` for AND
- `^` for XOR

This is important because filtering in pandas often relies on combining several logical criteria at once.

## 7. Modifying a DataFrame

The lecture next covers common structural edits.

### Adding or changing columns

You can create or overwrite a column by assigning to bracket notation:

```python
df['Experience'] = [2, 5, 1, 8, 4]
df['Height_Increase'] = df['Height'] * 0.1
```

This demonstrates both:

- assigning explicit data
- computing a new column from an old one with vectorized arithmetic

### Dropping columns

The lecture highlights a very important pandas behavior: **many operations are not in-place**.

Example:

```python
df.drop(columns=['Experience'])
print(df)
```

Nothing changes in `df` unless you either:

- use `inplace=True`, or
- reassign the result back to `df`

So the correct forms are:

```python
df.drop(columns=['Experience'], inplace=True)
```

or

```python
df = df.drop(columns=['Experience'])
```

### Sorting

The lecture introduces:

```python
df.sort_values(by='Column', ascending=True)
df.sort_values(by=['Col1', 'Col2'], ascending=[True, False])
```

It shows sorting by one column, such as `Height`, and by multiple columns such as `Height` and `Type`. The key idea is that sorting can make patterns easier to inspect and organize.

## 8. Handling missing values

The lecture briefly introduces missing-data handling as a common real-world issue. It focuses on two goals:

- **detecting** missing values
- **handling** missing values by either removing them or imputing them

Methods mentioned include:

```python
df_missing.isnull()   # detect missing entries
df_missing.dropna()   # remove rows/entries with missing values
df_missing.fillna()   # fill missing values
```

The lecture does not go deeply into imputation strategy here, but it clearly signals that missing values are routine and must be dealt with explicitly.

## 9. Aggregation and summarization

Another central topic is reducing many values into useful summaries.

The lecture shows simple aggregate methods like:

- `sum()`
- `mean()`
- `median()`
- `min()`
- `max()`
- `count()`
- `nunique()`
- `prod()`

It also introduces statistical functions:

- `std()`
- `var()`
- `sem()`
- `skew()`

And logical/index-based ones:

- `any()`
- `all()`
- `first()`
- `last()`
- `idxmin()`
- `idxmax()`

Examples include:

```python
df['Height'].mean()
df['Height'].std()
df['Height'].idxmax()
```

The purpose is to turn raw columns into interpretable summaries.

## 10. Grouping data with `groupby`

The lecture explains **grouping** as a two-step idea:

1. split rows into categories,
2. compute summaries inside each category.

For example, you might group landmarks by `Type` and then compute something like the average or maximum height per type. This is described as powerful because it lets you both:

- do large operations across many subsets at once,
- and summarize structure/trends in the data.

A `groupby` operation is described as involving:

- splitting,
- applying a function,
- combining results.

The lecture shows examples such as:

```python
augmented_df.groupby('Type').agg(mean)
```

and notes that `.agg()` can take many kinds of aggregation functions:

```python
.agg(sum)
.agg(np.sum)
.agg("sum")
.agg(max)
.agg(np.max)
.agg("max")
.agg(np.mean)
.agg("mean")
.agg("first")
.agg("last")
```

It also points out that some operations can be called directly:

```python
df.groupby("Type").mean()
```

### Grouping by multiple columns

The lecture extends this to multi-key grouping:

```python
augmented_df.groupby(['Type', 'Campus'])[['Height']].agg('max')
```

This creates grouped summaries across combinations of categories.

### `pivot_table`

Because multi-column grouping can create multi-index outputs, the lecture introduces `pivot_table` as a clearer way to organize such results into row/column format:

```python
pd.pivot_table(
    augmented_df,
    index='Type',
    columns='Campus',
    values='Height',
    aggfunc='max'
)
```

So pivot tables are presented as a convenient reshaping tool for grouped summaries.

## 11. Joining DataFrames

The lecture then moves to combining separate tables. It explains that joins let you merge data from different sources using a common key or index. The example used is joining **landmarks** with **historical events**.

Examples shown include both `.join()` and `.merge()`:

```python
landmarks.join(event_data.set_index('Year'), on='Year Built', how='inner')
```

and

```python
landmarks.merge(event_data, how='inner', left_on='Year Built', right_on='Year')
```

The lecture covers standard join types:

- **Inner join**: only rows with matching keys in both tables
- **Outer join**: all rows from both tables, filling unmatched spots with `NaN`
- **Left join**: all rows from the left table, plus matches from the right
- **Right join**: all rows from the right table, plus matches from the left

This is a key concept for ML pipelines, where information often lives in multiple related tables.

## 12. Visualization: why it matters

The lecture ends by shifting from data manipulation to visualization. It gives two motivations:

- **Insight**: visualizations help reveal patterns, trends, and structure in the data
- **Communication**: they help explain those trends to others

The course says it will address both, but will emphasize visualization as a tool for gaining insight.

## 13. Visualization tools discussed

The lecture lists several tools used in ML workflows:

- **Weights & Biases** for tracking runs and model artifacts
- **Matplotlib** for static plots
- **Plotly** for interactive plots

### Matplotlib

Matplotlib is presented as a versatile library for static, publication-quality figures. Types of plots mentioned include:

- line plots
- scatter plots
- histograms
- bar plots
- heatmaps
- box plots

### Why the course emphasizes Plotly

The lecture explicitly says that many people would correctly argue students should learn Matplotlib because it has long been the gold standard in Python plotting and is still common in academic papers. But the course chooses to emphasize **Plotly** (and Weights & Biases) because they are more interactive and make it easier to quickly explore data. Since the course values rapid insight, interactivity is a major reason for this choice.

## 14. Three ways to plot with Plotly

The lecture presents three levels of Plotly use:

### 1. pandas built-in plotting functions

First configure pandas:

```python
pd.set_option('plotting.backend', 'plotly')
```

Then call:

```python
mpg.plot(kind='scatter', x='weight', y='mpg', color='origin',
         title='MPG vs. Weight by Origin', width=800, height=600)
```

This is described as the easiest entry point.

### 2. Plotly Express

This is presented as easy but more expressive:

```python
import plotly.express as px
px.scatter(mpg, x='weight', y='mpg', color='origin', size='cylinders',
           hover_data=mpg.columns,
           title='MPG vs. Weight by Origin',
           width=800, height=600)
```

The lecture emphasizes mapping columns to visual encodings like:

- x
- y
- color
- size
- shape
- hover information

### 3. Graphics objects

This is the most advanced, more like Matplotlib in spirit, and requires learning more of Plotly’s underlying concepts.

## 15. How the lecture wants students to think

The lecture’s deeper message is not just “memorize pandas syntax.” It is teaching a workflow:

1. load data,
2. inspect it,
3. select the relevant parts,
4. filter and transform it,
5. summarize it,
6. combine tables when needed,
7. visualize patterns interactively.

That is essentially the first layer of any practical ML pipeline.

## Most important takeaways

The highest-value ideas from the lecture are:

- **pandas DataFrames and Series** are the basic structures for tabular ML data.
- Use `head`, `shape`, `sample`, `value_counts`, and related tools to inspect data before analyzing it.
- Know the difference between **`iloc`** and **`loc`**:
    - `iloc` uses integer positions and right-exclusive slices
    - `loc` uses labels and right-inclusive slices
- Plain `[]` is **context-dependent**, so be careful with it.
- Filtering usually works through **Boolean masks** and operators like `&`, `|`, and `~`.
- Many pandas operations are **not in-place**, so reassignment or `inplace=True` matters.
- Aggregation, grouping, and pivot tables are essential for summarizing trends.
- Joins are how you combine related datasets.
- Visualization is central to analysis, and this course leans toward **interactive tools like Plotly** for faster insight.

If you'd like, I can also turn this into a **one-page study guide** or a **section-by-section cheat sheet of pandas commands from the lecture**.



# Lecture 4 - Clustering, Probability Review

Clustering for data exploration

- Clustering finds hidden subgroups
    - Patterns in nature, types of customers, types of cells in tissue, etc

Supervised Learning → input/output pairs of data to predict the next pair

Unsupervised Learning → input data only

1. Clustering
2. Dimensionality Reduction
3. Representation Learning
4. "Generative" Modeling
5. Density Estimation

Clustering → (a type of unsupervised learning) input features and no class labels

- based on the data representation, we class labels from the structure in the input space
- Hierarchical Clustering
    - build a tree representing distance among data points
- Partitional Approaches
    - define and optimize a notion of cost defined over partitions
- Model-based Approaches
    - maintain cluster models and infer cluster membership
    - k-means, gaussian mixture models

Centroid-based Clustering → each cluster is represented by a point in the input space

- "K-means" is most common centroid-based approach
    - Input training data
    - a cluster partition of the data
    - objective/loss function, and resulting optimization problem

K-Means Algorithm ("Lloyd's Algorithm")

1. initialize the clusters {c_k}
    - pick k random points from training data
2. Repeat until convergence

![Screenshot 2026-03-16 at 2.59.00 PM.png](%5BCS189%5D%20Lectures%20+%20Notes.assets/Screenshot%202026-03-16%20at%202.59.00%E2%80%AFPM.png)

- Does this converge?
    - yes, at each step we are reducing the objective function or have converged

Pixel K-Means → pixels in an image can be treated of as vectors in a RGB vector space

- can use k-means to compute the clusters of colors and render an image using just a few colors

K-Means Clustering: Weaknesses

- a non-probabilistic model
- clustering groups can be not uniformly sized



Probability

- Frequentist View → flip a fair coin infinite times, will land 50%
- Bayesian View → represents one's uncertainty, not a physical frequency
    - doctor is based cancer based on one patient for another patient



The Joint Probability Distribution → X and Y be discrete random variables that take values

```math
p(X = x_i) = (X = x_i, Y = y_j)
```

Conditional Probability Distributions

![Screenshot 2026-03-16 at 3.32.10 PM.png](%5BCS189%5D%20Lectures%20+%20Notes.assets/Screenshot%202026-03-16%20at%203.32.10%E2%80%AFPM.png)

## Big picture

The lecture is split into two halves. The first half contrasts **supervised** and **unsupervised** learning, then uses clustering as the main example of unsupervised learning. The second half is a probability refresher that builds from basic definitions to Bayes’ theorem, ending with a practical “wake word” example that shows why even a very accurate detector can have poor positive predictive value when the event is rare.

## 1. Supervised vs. unsupervised learning

The lecture begins by recalling **supervised learning** as the setting where the data consists of labeled pairs ((x_i, y_i)), with inputs (x_i \in \mathbb{R}^d) and outputs (y_i) that may be continuous or discrete. The example given is predicting house price from features like zip code and square footage. In this setting, the learner uses known labels to fit a predictive model.

It then shifts to **unsupervised learning**, where the dataset is just ({x_i}): inputs without labels. The point is that a great deal of ML is about modeling structure in unlabeled data. The lecture uses the Old Faithful geyser dataset as a motivating visualization: even without labels, the data points visibly appear to form groups.

The lecture also makes clear that clustering is only one kind of unsupervised learning. It lists several categories:

- **Clustering**, where we infer discrete group assignments (z)
- **Dimensionality reduction**, where data is mapped to a lower-dimensional representation
- **Representation learning**
- **Generative modeling**
- **Density estimation**.

So the deeper message is that unsupervised learning is not “learning nothing”; it is learning **structure, organization, or distributions** from unlabeled inputs.

## 2. What clustering is trying to do

The lecture describes clustering as the task of assigning discrete labels or group memberships based on the structure of points in input space. If the data naturally forms clouds or subgroups, clustering tries to discover them automatically.

A major motivation given is **data exploration**. The slides say clustering can uncover hidden subgroups in many domains, such as:

- different geyser eruption patterns,
- customer types in behavioral databases,
- disease subtypes from patient records,
- cell types in single-cell data,
- ancestry groups from genetics,
- topics in online documents.

The lecture also notes another use: **outlier detection**. A page with two curved clusters and scattered black points shows how points that do not belong well to any cluster may be treated as anomalies or noise.

## 3. Three broad approaches to clustering

The lecture presents **three broad families of clustering methods**:

- **Hierarchical clustering**: builds a tree structure over data points, either bottom-up or top-down, based on distances between points or groups.
- **Partitional approaches**: directly optimize a partition of the dataset according to some cost.
- **Model-based approaches**: posit a model for clusters and infer membership from that model.

K-means is introduced within this broader landscape as the most common **centroid-based** method, which fits naturally into model-based or partitional thinking depending on how you frame it.

## 4. What makes a “good” clustering

The lecture states three core desiderata:

1. **High intra-cluster similarity**: points inside a cluster should be similar to one another.
2. **Low inter-cluster similarity**: points in different clusters should be dissimilar.
3. **Similarity depends on the application**: the choice of distance or similarity is not universal.

That third point is important. The lecture emphasizes that clustering depends heavily on how you define “close,” “similar,” or “different.” Two datasets can produce very different clusterings depending on whether you use Euclidean distance, another metric, or a domain-specific similarity.

## 5. Centroid-based clustering and K-means

The lecture defines **centroid-based clustering** as representing each cluster by a point in input space, called a **centroid** (c_k \in \mathbb{R}^d). K-means is the canonical example. The basic idea is simple: each data point should belong to the cluster whose centroid it is closest to, and the centroids should be placed so that points are close to their assigned centers.

The formal K-means setup is:

- input data (X = {x_i}_{i=1}^n), with each (x_i \in \mathbb{R}^d),
- a partition of the data into (K) clusters (C_1, \dots, C_K),
- a centroid (c_k) for each cluster.

Its objective is to minimize the **within-cluster sum of squared distances**:

[

\sum_{k=1}^K \sum_{x \in C_k} |x - c_k|^2

]

So K-means tries to find both the partition and the centroids that make each point as close as possible to its assigned center.

## 6. The two subproblems inside K-means

The lecture explains K-means by splitting the optimization into two alternating parts.

### If the cluster assignments are known

If we already know which points belong to cluster (C_k), then the best centroid for that cluster is the **mean** of its assigned points:

[

\hat c_k = \frac{1}{N_k} \sum_{x \in C_k} x

]

This is where the name “K-means” comes from: the optimal representative of a cluster, under squared Euclidean loss, is its mean.

### If the centroids are known

If we already know the centroids, then the best assignment for a point (x_i) is to send it to the nearest centroid:

[

z_i = \arg\min_k |x_i - c_k|^2

]

So each point gets the label of the cluster center closest to it.

This is the central logic of the method: **means determine assignments, assignments determine means**.

## 7. Lloyd’s algorithm

From those two subproblems, the lecture derives the standard **K-means algorithm**, also called **Lloyd’s algorithm**:

1. Initialize the cluster centers (c_k), often by choosing (K) data points at random.
2. Repeat until convergence:
    - assign each point to its nearest centroid,
    - recompute each centroid as the mean of the points assigned to it.

The lecture states that this algorithm **does converge** in the sense that each step decreases the objective or leaves it unchanged. Once the assignments stop changing, the algorithm has reached a **local minimum**. The visual sequence in the middle of the lecture shows this iterative refinement: random initial groups, then updated centroids, then reassignments, then new means, until the clusters stabilize.

The important caveat is that the convergence is only to a **local** optimum, not necessarily the global best clustering.

## 8. Distances, metrics, and similarity

Because clustering depends so much on “closeness,” the lecture pauses to review what a **distance function (metric)** should satisfy:

1. (d(j,k)=0) if and only if (j=k)
2. (d(j,k)>0) if (j \ne k)
3. symmetry: (d(j,k)=d(k,j))
4. triangle inequality.

The slide also distinguishes **distance**, **dissimilarity**, and **similarity**. A dissimilarity may be useful without satisfying all metric properties, while a similarity is often a complementary notion, such as “larger means more alike.” The lecture explicitly mentions that KL divergence, for example, is not a true distance because it is not symmetric.

This section reinforces that the behavior of a clustering method depends strongly on the geometry you choose.

## 9. Choosing the number of clusters

The lecture briefly raises the question **“How to find a good number of clusters?”** but does not develop a full method in this lecture. The point is mostly conceptual: K-means requires the user to specify (K), and this is often a nontrivial modeling choice.

So one practical limitation of K-means is already visible: even before optimization starts, the algorithm assumes you know how many groups there should be.

## 10. Applications of K-means

One concrete application shown is **pixel K-means** for image color quantization. The lecture treats each pixel as a point in **RGB space**, so each pixel is a 3D vector. K-means can then cluster the colors and replace all pixels in a cluster by the cluster centroid color, effectively approximating the image using only a small palette of representative colors.

This example is useful because it makes K-means feel less abstract: it is not only for discovering scientific groups, but also for compression-style tasks and representation simplification.

## 11. Weaknesses of K-means

The lecture is careful not to oversell K-means. It points out several weaknesses:

- it can get stuck in **bad local minima**,
- it is **not probabilistically framed**,
- it implicitly assumes clusters are somewhat similar in size/volume and form a kind of **blobby tessellation** of space,
- it uses **hard assignments**, which can be brittle,
- and it is harder to generalize or interpret probabilistically.

This is a major transition point in the course logic. The lecture says there is a **probabilistic version** that addresses these issues: **mixtures of Gaussians**, which will come in the next lecture. In other words, K-means is being used here as a stepping stone toward richer probabilistic clustering models.

## 12. Probability as a language for uncertainty

The second half of the lecture switches to probability, defining it as a framework for **quantifying and manipulating uncertainty**. It contrasts two interpretations:

- the **frequentist** view, where probability refers to long-run frequencies of repeatable events,
- the **Bayesian** view, where probability represents uncertainty or belief about an event or parameter.

The lecture does not force a winner in that debate. Instead, it says both views are useful, which matches the course’s practical framing: students need to be able to work with both interpretations.

## 13. Joint distributions and marginalization

The lecture then defines the **joint probability distribution** for discrete random variables (X) and (Y). If (X) takes values (x_1,\dots,x_L) and (Y) takes values (y_1,\dots,y_M), then (p(X=x_i, Y=y_j)) gives the probability of both events happening together.

Two fundamental properties are emphasized:

- **non-negativity**: all joint probabilities are at least zero,
- **normalization**: the full table of joint probabilities sums to one.

From the joint distribution, the lecture defines **marginal distributions** using the **sum rule**:

[

p(X=x_i)=\sum_{j=1}^M p(X=x_i, Y=y_j)

]

That is, to get the distribution of one variable alone, you sum out the other variable. This process is called **marginalization**.

## 14. Conditional probability

Next comes the definition of a **conditional distribution**:

[

p(Y=y_j \mid X=x_i)=\frac{p(X=x_i, Y=y_j)}{p(X=x_i)}

]

This represents how likely (Y=y_j) is after learning that (X=x_i) occurred.

The lecture works through a simple table-based example and computes:

[

p(Y=y_1 \mid X=x_3)=0.3

]

with the complementary probability for (y_2) being (0.7). The point is to show that a conditional distribution is just a **renormalized slice** of the joint table.

## 15. Empirical distributions

The lecture then connects probability to data. If we run (N) trials and count how often each pair ((x_i, y_j)) occurs, then the **empirical probability distribution** is

[

\hat p(X=x_i, Y=y_j)=\frac{n_{ij}}{N}

]

where (n_{ij}) is the observed count.

Under the frequentist view, as (N \to \infty), the empirical distribution converges to the true distribution. This section matters because it ties abstract probability tables back to what ML actually sees: finite datasets and counts.

## 16. Product rule and factorization

Using the definition of conditional probability, the lecture derives the **product rule**:

[

p(X=x_i, Y=y_j)=p(Y=y_j \mid X=x_i),p(X=x_i)

]

This is presented as a kind of chain rule for probability. It lets us factor joint distributions into simpler pieces, and the same idea extends to more variables:

[

p(X,Y,Z)=p(Z \mid X,Y),p(X \mid Y),p(Y)

]

up to variable ordering.

This factorization idea is extremely important later in the course because so much of probabilistic modeling consists of choosing how a joint distribution factors.

## 17. Independence

The lecture defines **independence** of random variables (X) and (Y) by the factorization

[

p(X,Y)=p(X)p(Y)

]

If variables are independent, then observing one gives no information about the other, so

[

p(Y\mid X)=p(Y)

]

as well.

This is a strong simplifying assumption, and the lecture sets it up as a building block for the even more common assumption used in ML: IID data.

## 18. IID data

The lecture defines **independent and identically distributed (IID)** data as samples (x_1,\dots,x_N) whose joint distribution factorizes:

[

p(x_1,\dots,x_N)=\prod_{n=1}^N p(X=x_n)

]

It also gives the analogous factorization for paired supervised data and conditional distributions.

An important comment on the slide is that ML will **often assume IID data**, even though it is “often not true in practice.” That is a key intellectual warning: IID is useful mathematically, but it is an approximation about the world, not a law of nature. The slide even asks whether that assumption was made for K-means, prompting students to think about where probabilistic assumptions enter and where they do not.

## 19. Bayes’ theorem and the wake word example

The lecture ends with a practical example involving a **wake word detector** for a voice assistant. The setup defines:

- (X): whether a true wake word was actually spoken,
- (Y): whether the detector fired positive.

This example is used to introduce **Bayes’ theorem**:

[

p(A\mid B)=\frac{p(B\mid A)p(A)}{p(B)}

]

The lecture interprets the pieces in the Bayesian way:

- (p(A)) is the **prior**,
- (p(B\mid A)) is the **likelihood**,
- (p(A\mid B)) is the **posterior**.

The wake-word numbers are chosen to make a subtle point:

- wake words are extremely rare: (p(X=1)=0.0001),
- the detector has 99% true positive rate,
- the false positive rate is only 0.1%.

Despite those apparently excellent metrics, the lecture shows that

[

p(X=1 \mid Y=1)=0.09

]

so even after a positive detection, the chance that the wake word was actually spoken is only **9%**.

This is the classic **base-rate effect**: when the event is very rare, even a small false positive rate can overwhelm the true positives. The detector sounds strong by sensitivity/specificity-style metrics, yet most positives are still false alarms. That is why the lecture asks, “Is that good enough?” and “How would we improve it?”

## 20. Final conceptual takeaway

The lecture closes by framing **Bayesian updating** as the process of starting from a prior belief and using an observation to produce a posterior belief. That is presented as central to Bayesian machine learning.

So the deepest connection between the two halves of the lecture is this:

- the **clustering** half introduces ways to find hidden structure in unlabeled data,
- the **probability** half gives the language needed to describe uncertainty, dependence, and probabilistic models of that structure.

## Main takeaways

The most important ideas from Lecture 4 are:

- **Unsupervised learning** works with unlabeled data and includes clustering, dimensionality reduction, representation learning, generative modeling, and density estimation.
- **Clustering** tries to find hidden groups with high within-cluster similarity and low between-cluster similarity.
- **K-means** represents each cluster by a centroid and minimizes the sum of squared distances from points to assigned centroids.
- The K-means update loop alternates between **assign to nearest centroid** and **replace each centroid by the mean of its assigned points**.
- K-means converges to a **local minimum**, not necessarily the global optimum, and has important modeling limitations.
- Probability review covers **joint, marginal, and conditional distributions**, the **product rule**, **independence**, and the **IID assumption**.
- **Bayes’ rule** updates prior beliefs after observing evidence, and the wake-word example shows why rare-event detection is hard even with strong classifiers.

I can also turn this into a one-page study guide or a “what you need to know for homework/exams” version.



# Lecture 5 - Intro to Maximum Likelihood Estimation

Mixture of Gaussians

Machine Learning: main abstract ideas

- Training data set
- model class → linear regression
- loss function → squared loss, log likelihood loss
- learning objective → optimization problem

Maximum Likelihood Estimation (MLE) → principle gives a useful, principled and wideley-used loss function to estimate parameters of statistical models

- ChatGPT uses MLE
- Pre-training: billions spent annually computing the MLE
- random variable (RVs) distribution is a function

Discrete RVs have a Probability Mass Function (PMF)

- Bernoulli RV → model one toss of a coin that can be biased
- Binomial RV → model n coin toss, number of heads, k

![Screenshot 2026-03-16 at 4.24.31 PM.png](%5BCS189%5D%20Lectures%20+%20Notes.assets/Screenshot%202026-03-16%20at%204.24.31%E2%80%AFPM.png)

- Poisson RV → modle number of mutations, k, occurring in a cell population with mean mutation rate, /LAMBDA, over a fixed time interval

![Screenshot 2026-03-16 at 4.24.26 PM.png](%5BCS189%5D%20Lectures%20+%20Notes.assets/Screenshot%202026-03-16%20at%204.24.26%E2%80%AFPM.png)

Continuous RVs have a Probability Density Function (PDF)

- Uniform → parameters a,b
- Gaussian (Normal) → paramters, mean and sd

Multivariate Distributions

- Multinomial → bag of balls, pick a ball at random, each ball color has different probability
- Multivariate Gaussian → mean is a vector, and variance becomes covariance



MLE → learn/estimate the value of theta that "pins down" the distribution from which the data came

```math
\theta_{MLE}
```

- given data D, contains sampels from one of these distributions
- every data point is identically and independently distributed (iid)
- Properties
    - Consistency → as we get more and more data, then will converge to estimating the true value
    - Statistically Efficient → making good use of the data
    - Value of p(D | theta _ MLE) is invariant to re-parameterization

MLE for Univariate Gaussian

![Screenshot 2026-03-16 at 4.34.55 PM.png](%5BCS189%5D%20Lectures%20+%20Notes.assets/Screenshot%202026-03-16%20at%204.34.55%E2%80%AFPM.png)

## Big picture

The lecture is split into two halves. The first half contrasts **supervised** and **unsupervised** learning, then uses clustering as the main example of unsupervised learning. The second half is a probability refresher that builds from basic definitions to Bayes’ theorem, ending with a practical “wake word” example that shows why even a very accurate detector can have poor positive predictive value when the event is rare.

## 1. Supervised vs. unsupervised learning

The lecture begins by recalling **supervised learning** as the setting where the data consists of labeled pairs ((x_i, y_i)), with inputs (x_i \in \mathbb{R}^d) and outputs (y_i) that may be continuous or discrete. The example given is predicting house price from features like zip code and square footage. In this setting, the learner uses known labels to fit a predictive model.

It then shifts to **unsupervised learning**, where the dataset is just ({x_i}): inputs without labels. The point is that a great deal of ML is about modeling structure in unlabeled data. The lecture uses the Old Faithful geyser dataset as a motivating visualization: even without labels, the data points visibly appear to form groups.

The lecture also makes clear that clustering is only one kind of unsupervised learning. It lists several categories:

- **Clustering**, where we infer discrete group assignments (z)
- **Dimensionality reduction**, where data is mapped to a lower-dimensional representation
- **Representation learning**
- **Generative modeling**
- **Density estimation**.

So the deeper message is that unsupervised learning is not “learning nothing”; it is learning **structure, organization, or distributions** from unlabeled inputs.

## 2. What clustering is trying to do

The lecture describes clustering as the task of assigning discrete labels or group memberships based on the structure of points in input space. If the data naturally forms clouds or subgroups, clustering tries to discover them automatically.

A major motivation given is **data exploration**. The slides say clustering can uncover hidden subgroups in many domains, such as:

- different geyser eruption patterns,
- customer types in behavioral databases,
- disease subtypes from patient records,
- cell types in single-cell data,
- ancestry groups from genetics,
- topics in online documents.

The lecture also notes another use: **outlier detection**. A page with two curved clusters and scattered black points shows how points that do not belong well to any cluster may be treated as anomalies or noise.

## 3. Three broad approaches to clustering

The lecture presents **three broad families of clustering methods**:

- **Hierarchical clustering**: builds a tree structure over data points, either bottom-up or top-down, based on distances between points or groups.
- **Partitional approaches**: directly optimize a partition of the dataset according to some cost.
- **Model-based approaches**: posit a model for clusters and infer membership from that model.

K-means is introduced within this broader landscape as the most common **centroid-based** method, which fits naturally into model-based or partitional thinking depending on how you frame it.

## 4. What makes a “good” clustering

The lecture states three core desiderata:

1. **High intra-cluster similarity**: points inside a cluster should be similar to one another.
2. **Low inter-cluster similarity**: points in different clusters should be dissimilar.
3. **Similarity depends on the application**: the choice of distance or similarity is not universal.

That third point is important. The lecture emphasizes that clustering depends heavily on how you define “close,” “similar,” or “different.” Two datasets can produce very different clusterings depending on whether you use Euclidean distance, another metric, or a domain-specific similarity.

## 5. Centroid-based clustering and K-means

The lecture defines **centroid-based clustering** as representing each cluster by a point in input space, called a **centroid** (c_k \in \mathbb{R}^d). K-means is the canonical example. The basic idea is simple: each data point should belong to the cluster whose centroid it is closest to, and the centroids should be placed so that points are close to their assigned centers.

The formal K-means setup is:

- input data (X = {x_i}_{i=1}^n), with each (x_i \in \mathbb{R}^d),
- a partition of the data into (K) clusters (C_1, \dots, C_K),
- a centroid (c_k) for each cluster.

Its objective is to minimize the **within-cluster sum of squared distances**:

[

\sum_{k=1}^K \sum_{x \in C_k} |x - c_k|^2

]

So K-means tries to find both the partition and the centroids that make each point as close as possible to its assigned center.

## 6. The two subproblems inside K-means

The lecture explains K-means by splitting the optimization into two alternating parts.

### If the cluster assignments are known

If we already know which points belong to cluster (C_k), then the best centroid for that cluster is the **mean** of its assigned points:

[

\hat c_k = \frac{1}{N_k} \sum_{x \in C_k} x

]

This is where the name “K-means” comes from: the optimal representative of a cluster, under squared Euclidean loss, is its mean.

### If the centroids are known

If we already know the centroids, then the best assignment for a point (x_i) is to send it to the nearest centroid:

[

z_i = \arg\min_k |x_i - c_k|^2

]

So each point gets the label of the cluster center closest to it.

This is the central logic of the method: **means determine assignments, assignments determine means**.

## 7. Lloyd’s algorithm

From those two subproblems, the lecture derives the standard **K-means algorithm**, also called **Lloyd’s algorithm**:

1. Initialize the cluster centers (c_k), often by choosing (K) data points at random.
2. Repeat until convergence:
    - assign each point to its nearest centroid,
    - recompute each centroid as the mean of the points assigned to it.

The lecture states that this algorithm **does converge** in the sense that each step decreases the objective or leaves it unchanged. Once the assignments stop changing, the algorithm has reached a **local minimum**. The visual sequence in the middle of the lecture shows this iterative refinement: random initial groups, then updated centroids, then reassignments, then new means, until the clusters stabilize.

The important caveat is that the convergence is only to a **local** optimum, not necessarily the global best clustering.

## 8. Distances, metrics, and similarity

Because clustering depends so much on “closeness,” the lecture pauses to review what a **distance function (metric)** should satisfy:

1. (d(j,k)=0) if and only if (j=k)
2. (d(j,k)>0) if (j \ne k)
3. symmetry: (d(j,k)=d(k,j))
4. triangle inequality.

The slide also distinguishes **distance**, **dissimilarity**, and **similarity**. A dissimilarity may be useful without satisfying all metric properties, while a similarity is often a complementary notion, such as “larger means more alike.” The lecture explicitly mentions that KL divergence, for example, is not a true distance because it is not symmetric.

This section reinforces that the behavior of a clustering method depends strongly on the geometry you choose.

## 9. Choosing the number of clusters

The lecture briefly raises the question **“How to find a good number of clusters?”** but does not develop a full method in this lecture. The point is mostly conceptual: K-means requires the user to specify (K), and this is often a nontrivial modeling choice.

So one practical limitation of K-means is already visible: even before optimization starts, the algorithm assumes you know how many groups there should be.

## 10. Applications of K-means

One concrete application shown is **pixel K-means** for image color quantization. The lecture treats each pixel as a point in **RGB space**, so each pixel is a 3D vector. K-means can then cluster the colors and replace all pixels in a cluster by the cluster centroid color, effectively approximating the image using only a small palette of representative colors.

This example is useful because it makes K-means feel less abstract: it is not only for discovering scientific groups, but also for compression-style tasks and representation simplification.

## 11. Weaknesses of K-means

The lecture is careful not to oversell K-means. It points out several weaknesses:

- it can get stuck in **bad local minima**,
- it is **not probabilistically framed**,
- it implicitly assumes clusters are somewhat similar in size/volume and form a kind of **blobby tessellation** of space,
- it uses **hard assignments**, which can be brittle,
- and it is harder to generalize or interpret probabilistically.

This is a major transition point in the course logic. The lecture says there is a **probabilistic version** that addresses these issues: **mixtures of Gaussians**, which will come in the next lecture. In other words, K-means is being used here as a stepping stone toward richer probabilistic clustering models.

## 12. Probability as a language for uncertainty

The second half of the lecture switches to probability, defining it as a framework for **quantifying and manipulating uncertainty**. It contrasts two interpretations:

- the **frequentist** view, where probability refers to long-run frequencies of repeatable events,
- the **Bayesian** view, where probability represents uncertainty or belief about an event or parameter.

The lecture does not force a winner in that debate. Instead, it says both views are useful, which matches the course’s practical framing: students need to be able to work with both interpretations.

## 13. Joint distributions and marginalization

The lecture then defines the **joint probability distribution** for discrete random variables (X) and (Y). If (X) takes values (x_1,\dots,x_L) and (Y) takes values (y_1,\dots,y_M), then (p(X=x_i, Y=y_j)) gives the probability of both events happening together.

Two fundamental properties are emphasized:

- **non-negativity**: all joint probabilities are at least zero,
- **normalization**: the full table of joint probabilities sums to one.

From the joint distribution, the lecture defines **marginal distributions** using the **sum rule**:

[

p(X=x_i)=\sum_{j=1}^M p(X=x_i, Y=y_j)

]

That is, to get the distribution of one variable alone, you sum out the other variable. This process is called **marginalization**.

## 14. Conditional probability

Next comes the definition of a **conditional distribution**:

[

p(Y=y_j \mid X=x_i)=\frac{p(X=x_i, Y=y_j)}{p(X=x_i)}

]

This represents how likely (Y=y_j) is after learning that (X=x_i) occurred.

The lecture works through a simple table-based example and computes:

[

p(Y=y_1 \mid X=x_3)=0.3

]

with the complementary probability for (y_2) being (0.7). The point is to show that a conditional distribution is just a **renormalized slice** of the joint table.

## 15. Empirical distributions

The lecture then connects probability to data. If we run (N) trials and count how often each pair ((x_i, y_j)) occurs, then the **empirical probability distribution** is

[

\hat p(X=x_i, Y=y_j)=\frac{n_{ij}}{N}

]

where (n_{ij}) is the observed count.

Under the frequentist view, as (N \to \infty), the empirical distribution converges to the true distribution. This section matters because it ties abstract probability tables back to what ML actually sees: finite datasets and counts.

## 16. Product rule and factorization

Using the definition of conditional probability, the lecture derives the **product rule**:

[

p(X=x_i, Y=y_j)=p(Y=y_j \mid X=x_i),p(X=x_i)

]

This is presented as a kind of chain rule for probability. It lets us factor joint distributions into simpler pieces, and the same idea extends to more variables:

[

p(X,Y,Z)=p(Z \mid X,Y),p(X \mid Y),p(Y)

]

up to variable ordering.

This factorization idea is extremely important later in the course because so much of probabilistic modeling consists of choosing how a joint distribution factors.

## 17. Independence

The lecture defines **independence** of random variables (X) and (Y) by the factorization

[

p(X,Y)=p(X)p(Y)

]

If variables are independent, then observing one gives no information about the other, so

[

p(Y\mid X)=p(Y)

]

as well.

This is a strong simplifying assumption, and the lecture sets it up as a building block for the even more common assumption used in ML: IID data.

## 18. IID data

The lecture defines **independent and identically distributed (IID)** data as samples (x_1,\dots,x_N) whose joint distribution factorizes:

[

p(x_1,\dots,x_N)=\prod_{n=1}^N p(X=x_n)

]

It also gives the analogous factorization for paired supervised data and conditional distributions.

An important comment on the slide is that ML will **often assume IID data**, even though it is “often not true in practice.” That is a key intellectual warning: IID is useful mathematically, but it is an approximation about the world, not a law of nature. The slide even asks whether that assumption was made for K-means, prompting students to think about where probabilistic assumptions enter and where they do not.

## 19. Bayes’ theorem and the wake word example

The lecture ends with a practical example involving a **wake word detector** for a voice assistant. The setup defines:

- (X): whether a true wake word was actually spoken,
- (Y): whether the detector fired positive.

This example is used to introduce **Bayes’ theorem**:

[

p(A\mid B)=\frac{p(B\mid A)p(A)}{p(B)}

]

The lecture interprets the pieces in the Bayesian way:

- (p(A)) is the **prior**,
- (p(B\mid A)) is the **likelihood**,
- (p(A\mid B)) is the **posterior**.

The wake-word numbers are chosen to make a subtle point:

- wake words are extremely rare: (p(X=1)=0.0001),
- the detector has 99% true positive rate,
- the false positive rate is only 0.1%.

Despite those apparently excellent metrics, the lecture shows that

[

p(X=1 \mid Y=1)=0.09

]

so even after a positive detection, the chance that the wake word was actually spoken is only **9%**.

This is the classic **base-rate effect**: when the event is very rare, even a small false positive rate can overwhelm the true positives. The detector sounds strong by sensitivity/specificity-style metrics, yet most positives are still false alarms. That is why the lecture asks, “Is that good enough?” and “How would we improve it?”

## 20. Final conceptual takeaway

The lecture closes by framing **Bayesian updating** as the process of starting from a prior belief and using an observation to produce a posterior belief. That is presented as central to Bayesian machine learning.

So the deepest connection between the two halves of the lecture is this:

- the **clustering** half introduces ways to find hidden structure in unlabeled data,
- the **probability** half gives the language needed to describe uncertainty, dependence, and probabilistic models of that structure.

## Main takeaways

The most important ideas from Lecture 4 are:

- **Unsupervised learning** works with unlabeled data and includes clustering, dimensionality reduction, representation learning, generative modeling, and density estimation.
- **Clustering** tries to find hidden groups with high within-cluster similarity and low between-cluster similarity.
- **K-means** represents each cluster by a centroid and minimizes the sum of squared distances from points to assigned centroids.
- The K-means update loop alternates between **assign to nearest centroid** and **replace each centroid by the mean of its assigned points**.
- K-means converges to a **local minimum**, not necessarily the global optimum, and has important modeling limitations.
- Probability review covers **joint, marginal, and conditional distributions**, the **product rule**, **independence**, and the **IID assumption**.
- **Bayes’ rule** updates prior beliefs after observing evidence, and the wake-word example shows why rare-event detection is hard even with strong classifiers.

I can also turn this into a one-page study guide or a “what you need to know for homework/exams” version.



# Lecture 6 - Multivariate Gaussians & Mixture of Gaussians

MLE for Multinomial Distribution

```math
\theta_k = \frac{n_k}{N}
```

MLE for Univariate Normal

- PDF of Univariate Normal

![Screenshot 2026-03-16 at 5.06.37 PM.png](%5BCS189%5D%20Lectures%20+%20Notes.assets/Screenshot%202026-03-16%20at%205.06.37%E2%80%AFPM.png)

Multivariate Gaussians Distributions (MVG or MND)

![Screenshot 2026-03-16 at 5.28.30 PM.png](%5BCS189%5D%20Lectures%20+%20Notes.assets/Screenshot%202026-03-16%20at%205.28.30%E2%80%AFPM.png)



Covariance Matrix inverse is Precision Matrix

Expectation → mean

```math
E[X]
```

Variance → 

```math
V(X) = E(X^2) - \mu^2
```

```math
VAR(aX+b) = a^2VAR(X)
```

Covariance

```math
COV(X, Y) = E((X - E[X])(Y - E{Y})) = E[XY] - E[X]E[Y]
```

- independent X, Y → COV(X, Y) = 0
- Correlation

```math
CORR(X,Y) = \frac{COV(X, Y)}{\sqrt{VAR(X) VAR(Y)}}
```

- independent X and Y then COV(X, Y) = 0

Mixture of Gaussians

## Big picture

The lecture is split into two halves. The first half contrasts **supervised** and **unsupervised** learning, then uses clustering as the main example of unsupervised learning. The second half is a probability refresher that builds from basic definitions to Bayes’ theorem, ending with a practical “wake word” example that shows why even a very accurate detector can have poor positive predictive value when the event is rare.

## 1. Supervised vs. unsupervised learning

The lecture begins by recalling **supervised learning** as the setting where the data consists of labeled pairs ((x_i, y_i)), with inputs (x_i \in \mathbb{R}^d) and outputs (y_i) that may be continuous or discrete. The example given is predicting house price from features like zip code and square footage. In this setting, the learner uses known labels to fit a predictive model.

It then shifts to **unsupervised learning**, where the dataset is just ({x_i}): inputs without labels. The point is that a great deal of ML is about modeling structure in unlabeled data. The lecture uses the Old Faithful geyser dataset as a motivating visualization: even without labels, the data points visibly appear to form groups.

The lecture also makes clear that clustering is only one kind of unsupervised learning. It lists several categories:

- **Clustering**, where we infer discrete group assignments (z)
- **Dimensionality reduction**, where data is mapped to a lower-dimensional representation
- **Representation learning**
- **Generative modeling**
- **Density estimation**.

So the deeper message is that unsupervised learning is not “learning nothing”; it is learning **structure, organization, or distributions** from unlabeled inputs.

## 2. What clustering is trying to do

The lecture describes clustering as the task of assigning discrete labels or group memberships based on the structure of points in input space. If the data naturally forms clouds or subgroups, clustering tries to discover them automatically.

A major motivation given is **data exploration**. The slides say clustering can uncover hidden subgroups in many domains, such as:

- different geyser eruption patterns,
- customer types in behavioral databases,
- disease subtypes from patient records,
- cell types in single-cell data,
- ancestry groups from genetics,
- topics in online documents.

The lecture also notes another use: **outlier detection**. A page with two curved clusters and scattered black points shows how points that do not belong well to any cluster may be treated as anomalies or noise.

## 3. Three broad approaches to clustering

The lecture presents **three broad families of clustering methods**:

- **Hierarchical clustering**: builds a tree structure over data points, either bottom-up or top-down, based on distances between points or groups.
- **Partitional approaches**: directly optimize a partition of the dataset according to some cost.
- **Model-based approaches**: posit a model for clusters and infer membership from that model.

K-means is introduced within this broader landscape as the most common **centroid-based** method, which fits naturally into model-based or partitional thinking depending on how you frame it.

## 4. What makes a “good” clustering

The lecture states three core desiderata:

1. **High intra-cluster similarity**: points inside a cluster should be similar to one another.
2. **Low inter-cluster similarity**: points in different clusters should be dissimilar.
3. **Similarity depends on the application**: the choice of distance or similarity is not universal.

That third point is important. The lecture emphasizes that clustering depends heavily on how you define “close,” “similar,” or “different.” Two datasets can produce very different clusterings depending on whether you use Euclidean distance, another metric, or a domain-specific similarity.

## 5. Centroid-based clustering and K-means

The lecture defines **centroid-based clustering** as representing each cluster by a point in input space, called a **centroid** (c_k \in \mathbb{R}^d). K-means is the canonical example. The basic idea is simple: each data point should belong to the cluster whose centroid it is closest to, and the centroids should be placed so that points are close to their assigned centers.

The formal K-means setup is:

- input data (X = {x_i}_{i=1}^n), with each (x_i \in \mathbb{R}^d),
- a partition of the data into (K) clusters (C_1, \dots, C_K),
- a centroid (c_k) for each cluster.

Its objective is to minimize the **within-cluster sum of squared distances**:

[

\sum_{k=1}^K \sum_{x \in C_k} |x - c_k|^2

]

So K-means tries to find both the partition and the centroids that make each point as close as possible to its assigned center.

## 6. The two subproblems inside K-means

The lecture explains K-means by splitting the optimization into two alternating parts.

### If the cluster assignments are known

If we already know which points belong to cluster (C_k), then the best centroid for that cluster is the **mean** of its assigned points:

[

\hat c_k = \frac{1}{N_k} \sum_{x \in C_k} x

]

This is where the name “K-means” comes from: the optimal representative of a cluster, under squared Euclidean loss, is its mean.

### If the centroids are known

If we already know the centroids, then the best assignment for a point (x_i) is to send it to the nearest centroid:

[

z_i = \arg\min_k |x_i - c_k|^2

]

$$\sigma$$

So each point gets the label of the cluster center closest to it.

This is the central logic of the method: **means determine assignments, assignments determine means**.

## 7. Lloyd’s algorithm

From those two subproblems, the lecture derives the standard **K-means algorithm**, also called **Lloyd’s algorithm**:

1. Initialize the cluster centers (c_k), often by choosing (K) data points at random.
2. Repeat until convergence:
    - assign each point to its nearest centroid,
    - recompute each centroid as the mean of the points assigned to it.

The lecture states that this algorithm **does converge** in the sense that each step decreases the objective or leaves it unchanged. Once the assignments stop changing, the algorithm has reached a **local minimum**. The visual sequence in the middle of the lecture shows this iterative refinement: random initial groups, then updated centroids, then reassignments, then new means, until the clusters stabilize.

The important caveat is that the convergence is only to a **local** optimum, not necessarily the global best clustering.

## 8. Distances, metrics, and similarity

Because clustering depends so much on “closeness,” the lecture pauses to review what a **distance function (metric)** should satisfy:

1. (d(j,k)=0) if and only if (j=k)
2. (d(j,k)>0) if (j \ne k)
3. symmetry: (d(j,k)=d(k,j))
4. triangle inequality.

The slide also distinguishes **distance**, **dissimilarity**, and **similarity**. A dissimilarity may be useful without satisfying all metric properties, while a similarity is often a complementary notion, such as “larger means more alike.” The lecture explicitly mentions that KL divergence, for example, is not a true distance because it is not symmetric.

This section reinforces that the behavior of a clustering method depends strongly on the geometry you choose.

## 9. Choosing the number of clusters

The lecture briefly raises the question **“How to find a good number of clusters?”** but does not develop a full method in this lecture. The point is mostly conceptual: K-means requires the user to specify (K), and this is often a nontrivial modeling choice.

So one practical limitation of K-means is already visible: even before optimization starts, the algorithm assumes you know how many groups there should be.

## 10. Applications of K-means

One concrete application shown is **pixel K-means** for image color quantization. The lecture treats each pixel as a point in **RGB space**, so each pixel is a 3D vector. K-means can then cluster the colors and replace all pixels in a cluster by the cluster centroid color, effectively approximating the image using only a small palette of representative colors.

This example is useful because it makes K-means feel less abstract: it is not only for discovering scientific groups, but also for compression-style tasks and representation simplification.

## 11. Weaknesses of K-means

The lecture is careful not to oversell K-means. It points out several weaknesses:

- it can get stuck in **bad local minima**,
- it is **not probabilistically framed**,
- it implicitly assumes clusters are somewhat similar in size/volume and form a kind of **blobby tessellation** of space,
- it uses **hard assignments**, which can be brittle,
- and it is harder to generalize or interpret probabilistically.

This is a major transition point in the course logic. The lecture says there is a **probabilistic version** that addresses these issues: **mixtures of Gaussians**, which will come in the next lecture. In other words, K-means is being used here as a stepping stone toward richer probabilistic clustering models.

## 12. Probability as a language for uncertainty

The second half of the lecture switches to probability, defining it as a framework for **quantifying and manipulating uncertainty**. It contrasts two interpretations:

- the **frequentist** view, where probability refers to long-run frequencies of repeatable events,
- the **Bayesian** view, where probability represents uncertainty or belief about an event or parameter.

The lecture does not force a winner in that debate. Instead, it says both views are useful, which matches the course’s practical framing: students need to be able to work with both interpretations.

## 13. Joint distributions and marginalization

The lecture then defines the **joint probability distribution** for discrete random variables (X) and (Y). If (X) takes values (x_1,\dots,x_L) and (Y) takes values (y_1,\dots,y_M), then (p(X=x_i, Y=y_j)) gives the probability of both events happening together.

Two fundamental properties are emphasized:

- **non-negativity**: all joint probabilities are at least zero,
- **normalization**: the full table of joint probabilities sums to one.

From the joint distribution, the lecture defines **marginal distributions** using the **sum rule**:

[

p(X=x_i)=\sum_{j=1}^M p(X=x_i, Y=y_j)

]

That is, to get the distribution of one variable alone, you sum out the other variable. This process is called **marginalization**.

## 14. Conditional probability

Next comes the definition of a **conditional distribution**:

[

p(Y=y_j \mid X=x_i)=\frac{p(X=x_i, Y=y_j)}{p(X=x_i)}

]

This represents how likely (Y=y_j) is after learning that (X=x_i) occurred.

The lecture works through a simple table-based example and computes:

[

p(Y=y_1 \mid X=x_3)=0.3

]

with the complementary probability for (y_2) being (0.7). The point is to show that a conditional distribution is just a **renormalized slice** of the joint table.

## 15. Empirical distributions

The lecture then connects probability to data. If we run (N) trials and count how often each pair ((x_i, y_j)) occurs, then the **empirical probability distribution** is

[

\hat p(X=x_i, Y=y_j)=\frac{n_{ij}}{N}

]

where (n_{ij}) is the observed count.

Under the frequentist view, as (N \to \infty), the empirical distribution converges to the true distribution. This section matters because it ties abstract probability tables back to what ML actually sees: finite datasets and counts.

## 16. Product rule and factorization

Using the definition of conditional probability, the lecture derives the **product rule**:

[

p(X=x_i, Y=y_j)=p(Y=y_j \mid X=x_i),p(X=x_i)

]

This is presented as a kind of chain rule for probability. It lets us factor joint distributions into simpler pieces, and the same idea extends to more variables:

[

p(X,Y,Z)=p(Z \mid X,Y),p(X \mid Y),p(Y)

]

up to variable ordering.

This factorization idea is extremely important later in the course because so much of probabilistic modeling consists of choosing how a joint distribution factors.

## 17. Independence

The lecture defines **independence** of random variables (X) and (Y) by the factorization

[

p(X,Y)=p(X)p(Y)

]

If variables are independent, then observing one gives no information about the other, so

[

p(Y\mid X)=p(Y)

]

as well.

This is a strong simplifying assumption, and the lecture sets it up as a building block for the even more common assumption used in ML: IID data.

## 18. IID data

The lecture defines **independent and identically distributed (IID)** data as samples (x_1,\dots,x_N) whose joint distribution factorizes:

[

p(x_1,\dots,x_N)=\prod_{n=1}^N p(X=x_n)

]

It also gives the analogous factorization for paired supervised data and conditional distributions.

An important comment on the slide is that ML will **often assume IID data**, even though it is “often not true in practice.” That is a key intellectual warning: IID is useful mathematically, but it is an approximation about the world, not a law of nature. The slide even asks whether that assumption was made for K-means, prompting students to think about where probabilistic assumptions enter and where they do not.

## 19. Bayes’ theorem and the wake word example

The lecture ends with a practical example involving a **wake word detector** for a voice assistant. The setup defines:

- (X): whether a true wake word was actually spoken,
- (Y): whether the detector fired positive.

This example is used to introduce **Bayes’ theorem**:

[

p(A\mid B)=\frac{p(B\mid A)p(A)}{p(B)}

]

The lecture interprets the pieces in the Bayesian way:

- (p(A)) is the **prior**,
- (p(B\mid A)) is the **likelihood**,
- (p(A\mid B)) is the **posterior**.

The wake-word numbers are chosen to make a subtle point:

- wake words are extremely rare: (p(X=1)=0.0001),
- the detector has 99% true positive rate,
- the false positive rate is only 0.1%.

Despite those apparently excellent metrics, the lecture shows that

[

p(X=1 \mid Y=1)=0.09

]

so even after a positive detection, the chance that the wake word was actually spoken is only **9%**.

This is the classic **base-rate effect**: when the event is very rare, even a small false positive rate can overwhelm the true positives. The detector sounds strong by sensitivity/specificity-style metrics, yet most positives are still false alarms. That is why the lecture asks, “Is that good enough?” and “How would we improve it?”

## 20. Final conceptual takeaway

The lecture closes by framing **Bayesian updating** as the process of starting from a prior belief and using an observation to produce a posterior belief. That is presented as central to Bayesian machine learning.

So the deepest connection between the two halves of the lecture is this:

- the **clustering** half introduces ways to find hidden structure in unlabeled data,
- the **probability** half gives the language needed to describe uncertainty, dependence, and probabilistic models of that structure.

## Main takeaways

The most important ideas from Lecture 4 are:

- **Unsupervised learning** works with unlabeled data and includes clustering, dimensionality reduction, representation learning, generative modeling, and density estimation.
- **Clustering** tries to find hidden groups with high within-cluster similarity and low between-cluster similarity.
- **K-means** represents each cluster by a centroid and minimizes the sum of squared distances from points to assigned centroids.
- The K-means update loop alternates between **assign to nearest centroid** and **replace each centroid by the mean of its assigned points**.
- K-means converges to a **local minimum**, not necessarily the global optimum, and has important modeling limitations.
- Probability review covers **joint, marginal, and conditional distributions**, the **product rule**, **independence**, and the **IID assumption**.
- **Bayes’ rule** updates prior beliefs after observing evidence, and the wake-word example shows why rare-event detection is hard even with strong classifiers.

I can also turn this into a one-page study guide or a “what you need to know for homework/exams” version.



# Lecture 7 - Mixture of Gaussians Linear Regression

Mixture of Gaussians (MoG) for Clustering → each cluster is represented as a Gaussian

- a probabilistic, unsupervised learning model that represents data as a combination of multiple Gaussian (normal) distributions, each with its own mean and variance

Linear Regression

- Regression
    - linear line that finds a relationship between two variables is linear regression, but regression can be in higher dimensions or infinite
    - Generative → 
    - Discriminative → linear regression
- Linear Regression → one point prediction

![Screenshot 2026-03-16 at 8.00.34 PM.png](%5BCS189%5D%20Lectures%20+%20Notes.assets/Screenshot%202026-03-16%20at%208.00.34%E2%80%AFPM.png)

```math
w_0 = offset/bias/intercept
```

    - cubic (3 features) → quadratic (2 features)→ linear (1 feature) are all linear regression models

Basis Expansion?

Gaussian Linear Regression → for every value X = x, the target variable, Y, takes on a Gaussian distribution with the same variance, σ^2

- "Training" a Gaussian linear regression model

# Lecture 8 - Linear Regression I

Gaussian Linear Regression →

Linear Regression Geometric View

- Span (column space) → set of all possible linear combinations of the columns of X
    - dimensions of span(X) is rank(X)
- Matrix-Vetor Multiplication → linear combination of feature vectors, scaled by parameters
- Linear Combincation of Columns
    - Interpret → our linear prediction Y will be in span(X), evne if observed values y are not
    - Goal → find vector of Y (predictions) in span(X) that is closest to y

Geometry of Least Squares

- what is wrong with linear regression?
    - we don't perfectly fit the training data, we are still in danger of overfitting
    - our goal is not to fit a line through the traning data exactly
    - Two main fixes
        1. remove features until the problem is well-behaved
        2. leave the features as they are, but add a constraint to regularize the data

Regularization

- L2 Regularization Linear Regression

# Lecture 9 - Linear Regression & Regularization II

Moore-Penrose Inverse → uses that breakdown to reverse all the nonzero scalings, giving the best possible inverse even when a true inverse does not exist

![Screenshot 2026-03-16 at 10.49.43 PM.png](%5BCS189%5D%20Lectures%20+%20Notes.assets/Screenshot%202026-03-16%20at%2010.49.43%E2%80%AFPM.png)

- Singular Value Decomposition (SVD) → breaks matrix down into parts
    - into rotational and scaling

![Screenshot 2026-03-16 at 10.49.24 PM.png](%5BCS189%5D%20Lectures%20+%20Notes.assets/Screenshot%202026-03-16%20at%2010.49.24%E2%80%AFPM.png)

- L2 Regularized Linear Regression (ridge regression)
    - minimize loss we add penalty term 

Bayesian Modelling Approach → prior distribution on the parameters to compute the posterior distribution

- Bayes Rule

```math
p(\theta|D) = \frac{p(\theta|D)p(\theta)}{p(D)}
```

Maximum A Posteriori Estimation (MAP)

![Screenshot 2026-03-16 at 10.55.33 PM.png](%5BCS189%5D%20Lectures%20+%20Notes.assets/Screenshot%202026-03-16%20at%2010.55.33%E2%80%AFPM.png)

- finds point esimate of the parameter that maximizes the posterior



Train/Validation/Test Split

- K-Fold Cross-Validation

![Screenshot 2026-03-17 at 12.10.03 AM.png](%5BCS189%5D%20Lectures%20+%20Notes.assets/Screenshot%202026-03-17%20at%2012.10.03%E2%80%AFAM.png)

# Lecture 10 - Linear Regression & Regularization III

Complexity and Overfitting → regularize is the process of adding constraints or penalties to the learning process to improve generalization

Regularization (λ) → penaltize overfitted data

Regression

- Train vs Test vs Validation → 

![Screenshot 2026-03-17 at 12.36.14 AM.png](%5BCS189%5D%20Lectures%20+%20Notes.assets/Screenshot%202026-03-17%20at%2012.36.14%E2%80%AFAM.png)

- Error Metrics to Use

![Screenshot 2026-03-17 at 12.36.31 AM.png](%5BCS189%5D%20Lectures%20+%20Notes.assets/Screenshot%202026-03-17%20at%2012.36.31%E2%80%AFAM.png)

- L1-Penalized Linear Regression (Lasso)
    - bigger mistakes matter less
    - less effected by outliers
    - non-differentiable, coefiicients go to zero

![Screenshot 2026-03-17 at 1.00.08 AM.png](%5BCS189%5D%20Lectures%20+%20Notes.assets/Screenshot%202026-03-17%20at%201.00.08%E2%80%AFAM.png)

- L2 Linear Regression (Ridge)
    - bigger mistakes matter a lot
    - more effected by outliers
    - differentiable, makes coefficients shrink

![Screenshot 2026-03-17 at 12.59.33 AM.png](%5BCS189%5D%20Lectures%20+%20Notes.assets/Screenshot%202026-03-17%20at%2012.59.33%E2%80%AFAM.png)

- Elastic Net Regression → combining both L1 and L2 penalties
    - shrinkage (ridge) plus sparcity (lasso)
    - when their is already a strong correlation

Causation vs Correlation

- correlation → moves together
- causation → one makes other happen

# Lecture 11 - Classification

Classification vs Regression

- Regression → draw a line to trace out data (regression curve)
- Classification → draw a line to separate the classes of data (decision boundaries)

Discriminative Classification → indirectly

- decision boundary

Generative Classification → directly bayes rule

- clusters/groupings
- join probability (bayes rule)
- generative model uses discriminative model, but not other way around

![Screenshot 2026-03-17 at 1.46.39 AM.png](%5BCS189%5D%20Lectures%20+%20Notes.assets/Screenshot%202026-03-17%20at%201.46.39%E2%80%AFAM.png)

Gaussian "Discriminant" Analysis

- generative model (not discriminastive)
- use gaussians to model X conditoned on the class

```math
p(X, y) = p(X | y)p(y)
```

- Case 1: two identical "spherical" (isotropic) Gaussians

```math
\Sigma_1 = \Sigma_2 = \Sigma = diag(\sigma, \sigma, ...\sigma)
```

- Case 2: two identical, arbitrary convariance (anisotropic) Gaussians

```math
\Sigma_1 = \Sigma_2 = \Sigma
```

- Most general case: means and covariance can be different for each class, and covariance is arbitrary

![Screenshot 2026-03-17 at 2.10.05 AM.png](%5BCS189%5D%20Lectures%20+%20Notes.assets/Screenshot%202026-03-17%20at%202.10.05%E2%80%AFAM.png)



GDA Decision Boundaries (more than 2 classes)

- Linear Discriminant Analysis (LDA)
    - class covariances are equal, and the decision boundary is linear
- Quadratic Discrminant Analysis (QDA)
    - class covariances are unequal, and the decision boundary is quadratic

# Lecture 12 - Logistic Regression, Classifier Accuracy

Logistic Regression → discriminative classification model

![Screenshot 2026-03-17 at 9.45.51 AM.png](%5BCS189%5D%20Lectures%20+%20Notes.assets/Screenshot%202026-03-17%20at%209.45.51%E2%80%AFAM.png)

- Sigmoid Function squashes values

```math
\sigma(w^Tx_i) = \frac{1}{1+exp(-w^Tx_i)}
```

- Multi-class Logistic Regression

```math
softmax(j, {z_1, z_2, ..., z_K}) = \frac{e^{Zj}}{\Sigma_{k=1}^K e^{Zk}}
```

- returns a value given the position j
- returns a value between zero and one, uses sigmoid function
- returns a probability

Evaluating Classifiers

- Metrics for Classification
    - could use threshold, but usually not accurate

![Screenshot 2026-03-17 at 10.24.35 AM.png](%5BCS189%5D%20Lectures%20+%20Notes.assets/Screenshot%202026-03-17%20at%2010.24.35%E2%80%AFAM.png)

    - ROC Curve
        - 

# Lecture 13 - Conv. + Momentum + Adam + Stochastic Gradient Descent

Momentum = SGD + Velocity

Adam = 

# Lecture 14 - MLE, MAP, and Bias-Variance Trade-off

MLE

- uses only likelihood

MAP

- uses prior information and bayes theorem
- likelihood function + prior

![Screenshot 2026-03-17 at 12.08.17 PM.png](%5BCS189%5D%20Lectures%20+%20Notes.assets/Screenshot%202026-03-17%20at%2012.08.17%E2%80%AFPM.png)

Bias-Variance Trade Off

- bias → expected deviation between the predicted value and the true value
- variance → two sources
    - noise → the variability of the random noise in the process we are trying to model
    - model variance → the variability in the predicted value across different training datasets
- Analysis of Squared Error

![Screenshot 2026-03-17 at 12.17.02 PM.png](%5BCS189%5D%20Lectures%20+%20Notes.assets/Screenshot%202026-03-17%20at%2012.17.02%E2%80%AFPM.png)

![Screenshot 2026-03-17 at 12.20.43 PM.png](%5BCS189%5D%20Lectures%20+%20Notes.assets/Screenshot%202026-03-17%20at%2012.20.43%E2%80%AFPM.png)

![Screenshot 2026-03-17 at 12.21.09 PM.png](%5BCS189%5D%20Lectures%20+%20Notes.assets/Screenshot%202026-03-17%20at%2012.21.09%E2%80%AFPM.png)

# Lecture 15 - Learning with Gradient Descent

Write a Loss Function

![Screenshot 2026-03-17 at 12.45.54 PM.png](%5BCS189%5D%20Lectures%20+%20Notes.assets/Screenshot%202026-03-17%20at%2012.45.54%E2%80%AFPM.png)

# Lecture 16 - Entropy, Information, and Logistic Regression

Shannon's Compression Theorem → 

- Entropy → one distribution

![Screenshot 2026-03-17 at 1.22.48 PM.png](%5BCS189%5D%20Lectures%20+%20Notes.assets/Screenshot%202026-03-17%20at%201.22.48%E2%80%AFPM.png)

![Screenshot 2026-03-17 at 1.36.52 PM.png](%5BCS189%5D%20Lectures%20+%20Notes.assets/Screenshot%202026-03-17%20at%201.36.52%E2%80%AFPM.png)

- Cross-enteropy → one distribution to another

![Screenshot 2026-03-17 at 1.48.04 PM.png](%5BCS189%5D%20Lectures%20+%20Notes.assets/Screenshot%202026-03-17%20at%201.48.04%E2%80%AFPM.png)

- KL divergence

![Screenshot 2026-03-17 at 1.52.38 PM.png](%5BCS189%5D%20Lectures%20+%20Notes.assets/Screenshot%202026-03-17%20at%201.52.38%E2%80%AFPM.png)

![Screenshot 2026-03-17 at 1.53.01 PM.png](%5BCS189%5D%20Lectures%20+%20Notes.assets/Screenshot%202026-03-17%20at%201.53.01%E2%80%AFPM.png)

# MIDTERM REVIEW

The main arc is: **frame the ML problem well → choose a representation and model family → estimate parameters with principled objectives like likelihood → control complexity for generalization → evaluate the right thing → optimize efficiently → understand why classification loss is cross-entropy.**

## 1. The course-level picture: what ML is doing

A clean way to view the whole sequence is that machine learning is a problem of **learning a function from data**. You start with inputs (X), transform or encode them into features, then apply a model family to produce outputs (Y). Lecture 3 makes this explicit as a composition

```math
h_w = g_{w_2} \circ f_{w_1}
```

where *f* is featurization and *g* is the learned predictor. This immediately introduces three core ideas that never go away: **representation**, **hypothesis space**, and **inductive bias**. The model family determines what functions you can represent; the features determine what information is available to the model; and the inductive bias is the set of assumptions that lets you generalize beyond the training set.

Lecture 3 also frames ML as a lifecycle with four pieces: **learning problem**, **model design**, **optimization**, and **prediction/evaluation**. That is already the roadmap for the whole block of lectures: first define target/objective/data, then choose features and model family, then fit parameters, then assess generalization on held-out data. Later lectures simply fill in the math for each block.

## 2. Framing the learning problem correctly

Before any model, you must decide: **what is the target, what data do I have, and how will success be measured?** Lecture 3 emphasizes asking: what do I want to predict, what is the ML task, what loss should I use, what data representation do I have, and how will I split train/test data? It also stresses the underrated but essential instruction: **look at the data**. Count examples (N), dimensions (D), examine feature types and distributions, look for missing values, inspect label balance, and visualize samples.

Lecture 3's taxonomy separates **supervised learning** from **unsupervised learning**. In supervised learning, you have labeled pairs *(x_i, y_i)*. If *y* is quantitative, the task is **regression**; if *y* is categorical, the task is **classification**. In unsupervised learning, you only observe *x_i*, so tasks include **clustering** and **dimensionality reduction**. This taxonomy matters because the right objective, evaluation, and probabilistic model depend on whether you observe labels.

For classification, the labels are discrete classes, often encoded numerically but conceptually still categories. The first important split is **binary classification** vs. **multiclass classification**. Later logistic-regression lectures build almost everything first in the binary case and then extend it to multiclass through softmax.

## 3. Generalization is the real goal, not fitting training data

A model that simply memorizes the training set is not useful unless the exact same points reappear. Lecture 3 defines **generalization** as performing well on new, unseen data drawn from the same distribution as the training data. That single sentence drives most of the later content: regularization, validation splits, cross-validation, ROC analysis, and bias–variance all exist because fitting the training set is not enough.

The standard way to estimate generalization is the **train/test split**: shuffle the data, use most of it for training, and reserve a held-out test set for final evaluation. If you use the test set to tune choices, it stops being a valid measure of generalization. Therefore you usually introduce a **validation set** as well: train on train, tune on validation, evaluate once on test. This division becomes especially important when choosing regularization strength, feature sets, model complexity, or optimization hyperparameters.

Lecture 3 also highlights that even seemingly similar train/test distributions can still expose brittle generalization, using the ImageNet vs. ImageNetV2 example. The moral is that "same benchmark family" does not guarantee equal performance, which is a warning against overfitting benchmarks and mistaking benchmark familiarity for robust generalization.

## 4. Evaluation is domain-specific: accuracy is often not enough

Accuracy is

```math
\text{Accuracy} = \frac{\#\text{ correct predictions}}{\#\text{ examples}}
```

but Lecture 3 stresses that accuracy can hide the fact that there are **two qualitatively different error types**: false positives and false negatives. In many applications they have very different business, safety, or scientific costs. A model with high accuracy can still be unacceptable if it makes the wrong kind of errors.

This connects to later lectures on thresholding and ROC curves: a probabilistic classifier is not just a hard labeler but a system for making decisions under different operating points. The course keeps returning to the idea that **the right metric should match the actual decision problem**. If error costs differ, you should not blindly optimize plain misclassification count.

## 5. Features and representation: the hidden half of the model

Lecture 3 strongly argues that performance is not just about model family; it is also about the **representation of the input**. Feature engineering means selecting useful raw inputs, adding transformations, and encoding data types into numerical vectors that the model can work with. This is already an inductive bias: by choosing features, you tell the learner what distinctions matter.

For categorical variables, a standard encoding is **one-hot encoding**. If "color" can be red, blue, green, yellow, or missing, you replace one symbolic column with multiple binary indicator columns. This avoids giving fake numerical meaning to arbitrary category labels like red (=1), blue (=2).

For skewed positive features such as counts or prices, Lecture 3 recommends **log transforms**. For features on different scales, it recommends **standardization** using training-set statistics:

```math
z = \frac{x - \mu}{\sigma}
```

A crucial detail is that the same *μ* and *σ* computed on the training set must also be used at test time. Standardization is not just cosmetic; it often makes optimization and regularization behave much better.

For text, Lecture 3 introduces **bag-of-words**: each vocabulary item becomes a feature, and the entry stores presence or count. Stop words are often removed. For images, a simple baseline is to flatten the pixel tensor into a vector; richer approaches include color normalization, hand-crafted features, or learned embeddings. This becomes conceptually important later when multiclass logistic regression is applied to image vectors like MNIST.

## 6. Hypothesis spaces, inductive bias, complexity

Once features are chosen, a **model family** specifies the allowed functions. Lecture 3 uses linear regression as the canonical example:

```math
g_w(x) = w_0 + \sum_{d=1}^{D} w_d x_d
```

The set of all such functions for all real *w* is the **hypothesis space**. A larger, more expressive hypothesis space can model more complicated relationships, but it also makes overfitting easier.

This is where **inductive bias** enters. No Free Lunch means there is no universally best model family; success depends on matching the assumptions of the model to the problem. Choosing a linear model assumes, implicitly, that a roughly linear explanation is useful. Choosing particular features also encodes assumptions. Lecture 3's big conceptual move is that **feature engineering and model choice are both forms of inductive bias**.

Complexity then leads directly to the familiar curve: too simple gives **underfitting**, too complex gives **overfitting**, and there is a sweet spot in between. Regularization is introduced already in Lecture 3 as the mechanism for controlling this tradeoff.

## 7. Probability basics that power the later lectures

Lectures 4–6 lay down the probability language used everywhere else: random variables, PMFs for discrete variables, PDFs for continuous variables, and the roles of **joint**, **marginal**, and **conditional** probabilities. One recurring assumption is that data are **IID**—independent and identically distributed—which lets the likelihood factorize across samples.

Common discrete distributions introduced include **Bernoulli**, **Binomial**, and **Poisson**. Common continuous distributions include the **uniform** and especially the **Gaussian**, which later becomes the default noise model for regression and the class-conditional model for Gaussian discriminant analysis.

The IID factorization is the mathematical bridge from probability to learning objectives. If *D = {x_i}* and *x_i ~ p_θ(x)* IID, then

```math
p(D \mid \theta) = \prod_{i=1}^{N} p(x_i \mid \theta)
```

Taking logs turns products into sums, which is why log-likelihood becomes such a natural objective.

## 8. Maximum likelihood estimation (MLE): the unifying principle

Lectures 5 and 6 present **maximum likelihood estimation** as the main principle for fitting probabilistic models. If you posit a family of distributions *{p_θ(x) : θ ∈ Θ}*, then the MLE is

```math
\hat{\theta}_{\text{MLE}} = \arg\max_{\theta \in \Theta}\, p(D \mid \theta) = \arg\max_{\theta \in \Theta} \log p(D \mid \theta)
```

This gives a principled loss instead of an arbitrary one: pick the parameter that makes the observed data most probable under your model.

A key theme is that many familiar ML losses are actually MLE objectives in disguise. Lecture 5 explicitly notes that MLE underlies models from simple Gaussians to neural networks, and even modern language-model pretraining can be viewed as maximizing the likelihood of next tokens in huge corpora.

For some models, MLE has a closed form. For example, in the multinomial case with counts *n_k*, constrained optimization with Lagrange multipliers yields

```math
\hat{\theta}_k = \frac{n_k}{N}
```

This is the prototype of a frequency estimator and a good example of how probability constraints like *∑_k θ_k = 1* enter the optimization.

For more complicated models, MLE does not have a closed form, and then you need **iterative optimization** such as gradient descent. That foreshadows Lectures 13 and 15 on optimization.

## 9. K-means as clustering, then as a probabilistic stepping stone

Lecture 4 develops **K-means clustering** as a basic unsupervised method. The idea is to partition points into *K* clusters and choose centroids to minimize within-cluster squared distance. The centroid update is the cluster mean, which is why K-means alternates between assignment and recomputing means.

Lectures 5 and 6 then critique K-means: it uses hard assignments, is not explicitly probabilistic, and implicitly favors roughly isotropic same-volume clusters. Those weaknesses motivate the move to **mixtures of Gaussians**. This is an important conceptual transition in the course: replace a heuristic objective with an explicit statistical model whose assumptions are visible.

## 10. Multivariate Gaussians and mixture models

The multivariate Gaussian generalizes the univariate normal by replacing the scalar mean with a vector *μ* and the scalar variance with a covariance matrix *Σ*:

```math
p(x \mid \mu, \Sigma) = \frac{1}{(2\pi)^{D/2} |\Sigma|^{1/2}} \exp\!\left(-\frac{1}{2}(x-\mu)^T \Sigma^{-1}(x-\mu)\right)
```

Lecture 6 emphasizes that *Σ* must be positive semidefinite, and that covariance captures orientation and dependence between dimensions.

This matters because a mixture model can represent elliptical, differently oriented clusters, unlike K-means. A *K*-component mixture of Gaussians has density

```math
p(x \mid \theta) = \sum_{k=1}^{K} \alpha_k \,\mathcal{N}(x \mid \mu_k, \Sigma_k), \qquad \sum_{k=1}^{K} \alpha_k = 1
```

The *α_k* are mixing weights. The hidden variable *z_i* says which component generated *x_i*, but since *z_i* is unobserved, you must **marginalize it out**:

```math
p(x_i \mid \theta) = \sum_{k=1}^{K} p(x_i, z_i=k \mid \theta) = \sum_{k=1}^{K} \alpha_k \,\mathcal{N}(x_i \mid \mu_k, \Sigma_k)
```

That is the central latent-variable idea behind mixtures.

MoG is more than clustering: once fit, it is a **density estimator** and a **generative model**. You can sample a component *c_j ~ multinomial(α)* and then sample *x* from the corresponding Gaussian. Lecture 6 also notes that in the zero-noise limit, MoG reduces to K-means, which explains why K-means can be understood as a limiting probabilistic model rather than an entirely separate idea.

## 11. Linear regression: deterministic, probabilistic, and geometric views

Lecture 7 reframes linear regression as both a function approximator and a probabilistic model. After optional basis expansion *Φ(x)*, the predictor is

```math
\hat{y} = w^T \Phi(x)
```

and for notational simplicity the lecture often writes this as *ŷ = w^T x*. Basis expansions let a "linear" model represent nonlinear relationships in the original input. Examples include polynomial bases, radial basis functions, sinusoidal bases, Fourier features, and wavelets. Linear in the parameters does not mean linear in raw *x*.

The probabilistic regression model is

```math
p(y \mid x, w, \sigma^2) = \mathcal{N}(y \mid w^T x,\, \sigma^2)
```

equivalently

```math
Y = w^T x + \epsilon, \qquad \epsilon \sim \mathcal{N}(0, \sigma^2)
```

This is one of the most important modeling assumptions in the course, because it explains exactly why least squares appears. Under Gaussian residual noise, maximizing likelihood is the same as minimizing squared error.

This gives the standard squared-error objective

```math
\min_w \sum_{i=1}^{N} \bigl(y_i - w^T x_i\bigr)^2
```

When the design matrix has full rank, the MLE/least-squares solution has the closed form

```math
w^* = (X^T X)^{-1} X^T y
```

If *X^T X* is singular, the pseudoinverse can still be used and returns the minimum-*ℓ*₂-norm solution among infinitely many fits. Lecture 7 also notes that the MLE for *σ²* is the mean squared residual:

```math
\hat{\sigma}^2 = \frac{1}{N} \sum_i \bigl(y_i - w^T x_i\bigr)^2
```

The geometric view says that linear regression is trying to make the target vector *y* lie in the span of the feature columns. With noise or model misspecification, exact interpolation is usually impossible, so least squares finds the best projection in that subspace. That geometric picture becomes useful later when discussing rank deficiency, feature dependence, and regularization.

Lecture 7 also briefly notes that Gaussian noise is only one choice. Heavy-tailed residual models can be more robust to outliers. This is an early reminder that the loss you optimize is really a consequence of the probabilistic assumptions you make.

## 12. What goes wrong in linear regression

Lectures 8 and 9 focus on failure modes. Even when you cannot fit training data perfectly, you can still **overfit**. Overfitting is not the same as exact interpolation; it is about poor performance on new data. Two broad fixes are emphasized: reduce or transform features, or keep the features and add **regularization**.

A major algebraic issue is singularity of *X^T X*. This happens when features are linearly dependent or when *d > N*. In those settings the unregularized solution may be non-unique or unstable, which is both a numerical and a statistical problem.

## 13. Regularization, priors, and MAP

Lecture 14 makes one of the most important conceptual upgrades of the course: moving from **MLE** to **MAP** (maximum a posteriori). MLE chooses parameters that maximize *p(D | θ)*. MAP chooses parameters that maximize the posterior

```math
p(\theta \mid D) \propto p(D \mid \theta)\, p(\theta)
```

That means MAP incorporates both fit to the data and prior belief about plausible parameters.

The coin-bias example makes the difference concrete. With prior mass on *Y = 0.1* and *Y = 0.9*, and data *D = (1, 1)*, the MLE is *Ŷ_MLE = 1*, but the MAP estimate becomes *Ŷ_MAP = 0.9*. Data push upward, but the prior prevents the estimate from jumping all the way to the MLE extreme.

For linear regression, taking a zero-mean Gaussian prior

```math
w \sim \mathcal{N}(0,\, \tau^2 I)
```

leads to the MAP objective

```math
\hat{w}_{\text{MAP}} = \arg\min_w \left[\frac{1}{2\sigma^2}\|t - \Phi w\|_2^2 + \frac{1}{2\tau^2}\|w\|_2^2\right]
```

Up to scaling, this is exactly **ridge regression**:

```math
\hat{w}_{\text{ridge}} = \arg\min_w \|t - \Phi w\|_2^2 + \lambda\|w\|_2^2
```

with closed form

```math
\hat{w}_{\ell_2} = (A^T A + \lambda I)^{-1} A^T y
```

So one of the deepest connections in the course is:

**least squares = MLE under Gaussian noise, and ridge = MAP under Gaussian noise plus Gaussian prior on weights.**

The lectures also mention sparse modeling ideas: if you want only a few active features, counting nonzero coefficients with an *L₀* penalty is conceptually natural but computationally nasty, which motivates differentiable or convex relaxations later.

## 14. Bias–variance tradeoff

Lecture 14 defines **bias** as systematic error and **variance** as sensitivity to sampling fluctuations, with total expected squared prediction error decomposing into

```math
\mathbb{E}\bigl[(t - f_w(x))^2\bigr] = \text{noise} + \text{bias}^2 + \text{model variance}
```

Noise is irreducible; bias and variance are controlled by model complexity and regularization.

Increasing regularization *λ* shrinks weights, makes the model less flexible, increases bias, and decreases variance. As *λ → 0*, bias decreases but variance increases and overfitting becomes likely. This is why train error usually increases with *λ*, while test error is often U-shaped with an optimal intermediate value. That optimal *λ* is chosen using validation data, not the test set. More data can support more complexity, which is another way of saying that the bias–variance sweet spot shifts with sample size.

## 15. From regression to classification

Lecture 11 contrasts regression with classification: regression traces a response curve, classification separates classes with a decision boundary. What matters in classification is not Euclidean closeness to targets but how the model partitions feature space.

The course then distinguishes three ways to classify: a **generative probabilistic model** computes *p(x | C_k) p(C_k)* and uses Bayes' rule for *p(C_k | x)*; a **discriminative probabilistic model** directly models *p(C_k | x)*; and a **discriminant function** directly scores or assigns classes without necessarily producing probabilities. Probabilities are valuable because they put predictions on a common, interpretable scale and enable thresholding and decision-making.

The lecture's "two children at the zoo" analogy is useful: a generative learner remembers what each class looks like and compares, while a discriminative learner remembers the few features that separate them. The point is not that one is always better, but that they allocate modeling capacity differently. Generative models spend parameters modeling the input distribution within each class; discriminative models spend parameters directly on the boundary.

## 16. Gaussian discriminant analysis: LDA and QDA

If each class has a Gaussian class-conditional density, then you get **Gaussian discriminant analysis**. If all classes share the same covariance matrix, the decision boundary is linear, giving **LDA**. If covariances differ by class, the boundary is quadratic, giving **QDA**. QDA is more flexible but uses more parameters, so it has a higher variance risk.

A beautiful connection appears here: the predictive conditional of LDA can be written in logistic form. In binary classification,

```math
p(Y = a \mid X) = \frac{1}{1 + \exp(-w^T X)}
```

So LDA, which is generative, implies a discriminative probability with the same functional form as logistic regression. But the converse is not true: **every LDA model can be expressed as a logistic model, but not every logistic model can be expressed as LDA**, because LDA makes stronger Gaussian assumptions. When those assumptions are correct, LDA can outperform logistic regression; with enough data, the gap shrinks.

When features are discrete rather than continuous, replacing Gaussian class-conditionals with independent feature distributions gives **Naive Bayes**. It is "naive" because of the conditional-independence assumption.

## 17. Logistic regression: the core discriminative classifier

Lectures 12 and 16 define binary logistic regression as

```math
p(y=1 \mid x) = \sigma(w^T x), \qquad \sigma(a) = \frac{1}{1 + e^{-a}}
```

The sigmoid maps any score to (0, 1), which lets you interpret the output as a probability. Hard prediction then comes from thresholding or taking the larger class probability.

Important sigmoid identities include

```math
1 - \sigma(a) = \sigma(-a), \qquad \frac{d}{da}\sigma(a) = \sigma(a)(1-\sigma(a)), \qquad \text{logit}(p) = \log\frac{p}{1-p}
```

A nice intuition from Lecture 12 is that scaling *w^T x* in linear regression scales the prediction, but scaling *w^T x* in logistic regression mainly makes the classifier **more confident**.

Lecture 16's worked example makes the model concrete. If *x = [45, 0, 1]* and *w = [0.1, 1, 10]*, then

```math
z = w^T x = 14.5, \qquad p(y=1 \mid x) = \sigma(14.5) \approx 0.9999
```

Large positive scores mean high probability of class 1; large negative scores mean high probability of class 0.

## 18. Logistic regression likelihood and why cross-entropy appears

For binary labels *y_i ∈ {0, 1}*, if *μ_i = σ(w^T x_i)*, then the likelihood contribution of sample *i* is

```math
\mu_i^{y_i}(1-\mu_i)^{1-y_i}
```

Therefore the full likelihood is

```math
L(w) = \prod_{i=1}^{n} \mu_i^{y_i}(1-\mu_i)^{1-y_i}
```

and the log-likelihood is

```math
\log L(w) = \sum_{i=1}^{n} \Bigl(y_i \log \mu_i + (1-y_i)\log(1-\mu_i)\Bigr)
```

That is the binary logistic regression objective.

The key identity from Lecture 16 is that the **negative log-likelihood is exactly cross-entropy loss** between the true Bernoulli label distribution *[y_i, 1−y_i]* and the model distribution *[μ_i, 1−μ_i]*:

```math
-\log L(w) = \sum_i H\!\bigl([y_i,\,1-y_i],\,[\mu_i,\,1-\mu_i]\bigr)
```

This is one of the most important connections in the entire unit: the standard classification loss is not arbitrary; it is the negative log-likelihood of a probabilistic model.

## 19. Multiclass logistic regression and softmax

For *K > 2* classes, the sigmoid is replaced by **softmax**. If the class score vector is *z ∈ ℝ^K*, then

```math
\text{softmax}(z)_i = \frac{e^{z_i}}{\sum_{j=1}^{K} e^{z_j}}
```

Lecture 12 emphasizes two properties: each output is between 0 and 1, and the outputs sum to 1, so they can be interpreted as probabilities.

With feature vector *x ∈ ℝ^d* and weight matrix *W ∈ ℝ^{K×d}*, the multiclass model is

```math
p = \text{softmax}(Wx)
```

Each row *w_k^T* computes the score for class *k*. This is just the natural multiclass extension of logistic regression.

The multiclass cross-entropy for one-hot label vector *y* and predicted probability vector *p* is

```math
\mathcal{L}(y, p) = -\sum_{i=1}^{K} y_i \log p_i
```

If the true class probability assigned by the model is low, the loss is large; if the model is certain and correct, the loss approaches 0. Lecture 16's example gives probabilities *[0.01, 0.04, 0.94]*; if class 2 is correct, the loss is *−log 0.04 = 4.64*, whereas if class 3 is correct, the loss is *−log 0.94 = 0.09*.

A subtle but important observation is that ordinary one-hot cross-entropy only depends on the probability assigned to the true class. If two models both give the true class probability 0.8, they get the same loss even if they distribute the remaining 0.2 very differently. Lecture 16 uses this to motivate **soft labels / label smoothing**, e.g.

```math
y_{\text{soft}}=\left[\frac{0.1}{K-1},\,\ldots,\,0.9,\,\ldots,\,\frac{0.1}{K-1}\right]
```

That idea shows up constantly in modern classification systems.

## 20. Information theory: entropy, KL, and cross-entropy

Lecture 16 introduces **entropy**, **KL divergence**, and **cross-entropy**, and then uses them to reinterpret logistic regression. The core relation emphasized in the slides is

```math
H(p, q) = D(p \| q) + H(p)
```

The lecture interprets *H(p)* as the number of bits needed to optimally compress a random variable with distribution *p*, *H(p, q)* as the number of bits spent if you use a coding scheme designed for *q*, and *D(p ‖ q)* as the extra wasted bits caused by mismatch.



The standard definitions are

```math
H(p) = -\sum_x p(x)\log p(x), \qquad D(p \| q) = \sum_x p(x)\log\frac{p(x)}{q(x)}, \qquad H(p,q) = -\sum_x p(x)\log q(x)
```

The lecture's examples emphasize that if *q* assigns zero probability to events that *p* can generate, KL divergence and cross-entropy can blow up to infinity. This is exactly why confident wrong predictions are punished so heavily by cross-entropy loss.

This completes the course's conceptual loop: earlier, MLE gave us the right objective for probabilistic models; now information theory explains that same objective as coding inefficiency. **Cross-entropy is both negative log-likelihood and excess coding cost.** That is why it becomes the default loss for logistic regression and deep learning.

The English-compression example at the end reinforces the same idea. If you naïvely treat 26 letters plus space as equally likely, you need *log₂ 27 ≈ 4.75* bits per character, but English is highly structured and therefore compressible. Better generative models imply better compression, which is the same principle behind language modeling.

## 21. Evaluating classifiers: thresholds, ROC, AUC, PR

Lectures 11 and 12 develop classifier evaluation beyond raw accuracy. For a thresholded classifier you track the confusion matrix counts: TP, TN, FP, FN. From those come

```math
\text{TPR} = \frac{\text{TP}}{\text{TP}+\text{FN}}, \quad \text{TNR} = \frac{\text{TN}}{\text{TN}+\text{FP}}, \quad \text{FPR} = 1-\text{TNR}, \quad \text{FNR} = 1-\text{TPR}
```

and also

```math
\text{Precision} = \frac{\text{TP}}{\text{TP}+\text{FP}}, \qquad \text{Recall} = \text{TPR}
```

These are the central rate definitions for modern classifier analysis.

An **ROC curve** is traced out by sweeping the decision threshold over classifier scores and plotting TPR against FPR. It summarizes performance across all possible thresholds rather than committing to just one operating point. AUC is a one-number summary of ROC quality; partial AUC is useful when you only care about a specific low-FPR regime.

ROC curves are useful partly because they are relatively insensitive to class balance. When class imbalance matters at test time, **precision–recall curves** are often more informative. The lectures also stress that ROC does **not** evaluate probability calibration; if calibrated uncertainty matters, likelihood-based or calibration-aware evaluation is more appropriate. This is important in medicine, active learning, and design problems where the numeric probability itself matters, not just the ranking.

Another deep connection appears here: although metrics like AUC may be what you ultimately care about, they are usually not used directly as training losses because they are non-differentiable or depend on global ranking over the whole test set, which does not mesh well with gradient-based mini-batch optimization.

## 22. Gradient descent: the optimization backbone

Lectures 13 and 15 turn to the optimization engine that makes modern ML work. The basic batch gradient descent update is

```math
w^{(\tau)} = w^{(\tau-1)} - \eta\,\nabla J\!\left(w^{(\tau-1)}\right)
```

with learning rate *η*, maximum iteration count, and a stopping rule. This is the generic fitting procedure whenever the objective is differentiable but not solvable in closed form.

To analyze convergence, the lectures approximate the error surface near a minimum by a quadratic Taylor expansion:

```math
\tilde{E}_{w^*}(w) = E(w^*) + \frac{1}{2}(w - w^*)^T H\,(w - w^*)
```

If *H u_i = λ_i u_i* and you express the error in eigencoordinates *α_i*, then each coordinate evolves as

```math
\alpha_i^{(\tau)} = (1 - \eta\lambda_i)^\tau\,\alpha_i^{(0)}
```

This makes the convergence condition transparent: each *|1 − η λ_i|* must be less than 1. Large curvature directions constrain the learning rate; poorly conditioned problems with very different eigenvalues converge slowly and can oscillate.

## 23. Why optimization is hard in practice

The lectures emphasize two characteristic failure modes: if *η* is too small, learning is painfully slow; if *η* is too large, updates oscillate or diverge, especially along steep directions. Conditioning matters: a flatter or more elongated bowl slows gradient descent because one scalar learning rate must work for all directions at once.

This connects back to earlier topics. Standardization helps optimization partly because it improves conditioning. Regularization can also improve conditioning, not just generalization. So optimization and generalization are not fully separate stories.

## 24. SGD, mini-batches, and epochs

Computing the full batch gradient costs *O(ND)* per step when there are *N* data points of dimension *D*. Lectures 13 and 15 contrast this with **SGD**, which uses one sample and costs *O(D)*, and **mini-batch SGD**, which uses a batch of size *B* and costs *O(BD)*. This is the practical tradeoff between gradient accuracy and computational cost.

In practice, you usually shuffle data and pass through it in batches. One full pass over the training set is an **epoch**. If *B = 1*, mini-batch SGD reduces to SGD; if *B = N*, it reduces to batch gradient descent. This vocabulary is basic but essential for understanding modern training loops.

## 25. Momentum, schedules, and adaptive methods

**Momentum** accelerates repeated progress directions and damps oscillations:

```math
\Delta w^{(\tau-1)} = -\eta\,\nabla J(w^{(\tau-1)}) + \mu\,\Delta w^{(\tau-2)}, \qquad w^{(\tau)} = w^{(\tau-1)} + \Delta w^{(\tau-1)}
```

Intuitively, if the gradient keeps pointing in roughly the same direction, momentum accumulates speed; if the sign alternates, momentum reduces the effective oscillation.

The lectures also describe **learning-rate schedules** such as linear decay, power-law decay, exponential decay, and cosine schedules. The main idea is simple: a larger early learning rate can speed progress, but later you often want smaller steps for stable convergence.

For **adaptive learning rates**, AdaGrad keeps a running sum of squared gradients for each coordinate, RMSProp replaces that with an exponentially weighted average, and Adam combines RMSProp-style second moments with momentum-style first moments plus bias correction. Adam is presented as the most widely used practical update among these.

## 26. The biggest concept-to-concept connections across the whole block

One major through-line is:

```math
\text{model assumptions} \Longrightarrow \text{probabilistic model} \Longrightarrow \text{likelihood} \Longrightarrow \text{loss function}
```

Gaussian residuals give squared loss for regression. Bernoulli/multinomial class outputs give cross-entropy for classification. Gaussian priors on weights give ridge penalties through MAP. The course is repeatedly showing that "loss functions" are often just consequences of probabilistic assumptions.

A second through-line is:

```math
\text{representation} + \text{model family} + \text{regularization} \Longrightarrow \text{inductive bias} \Longrightarrow \text{generalization behavior}
```

Features, basis expansions, linear vs. nonlinear families, LDA vs. QDA, ridge penalties, and validation-based hyperparameter tuning are all ways of choosing and controlling inductive bias.

A third through-line is:

```math
\text{evaluation metric} \neq \text{training loss in general}
```

You may train with likelihood or cross-entropy because it is differentiable and probabilistically principled, but evaluate with accuracy, ROC-AUC, PR-AUC, or cost-sensitive criteria depending on the application. This distinction is one of the most important practical lessons in the lectures.

A final through-line is that later lectures reinterpret earlier material at higher resolution. K-means becomes a limiting case of MoG; linear regression becomes MLE under Gaussian noise; ridge becomes MAP with a Gaussian prior; LDA yields logistic-form posteriors; cross-entropy becomes both negative log-likelihood and coding cost. That is the main mathematical storyline from Lecture 3 to Lecture 16.

## 27. Final ultra-compact formula list

The formulas worth memorizing from this block are:

```math
z = \frac{x - \mu}{\sigma}
```

(feature standardization),

```math
\hat{\theta}_{\text{MLE}} = \arg\max_\theta\, p(D \mid \theta)
```

(MLE),

```math
p(D \mid \theta) = \prod_i p(x_i \mid \theta)
```

(IID factorization),

```math
p(x \mid \mu, \Sigma) = \frac{1}{(2\pi)^{D/2}|\Sigma|^{1/2}} \exp\!\left(-\frac{1}{2}(x-\mu)^T \Sigma^{-1}(x-\mu)\right)
```

(multivariate Gaussian),

```math
p(x) = \sum_{k=1}^{K} \alpha_k\,\mathcal{N}(x \mid \mu_k, \Sigma_k)
```

(mixture of Gaussians),

```math
\hat{y} = w^T \Phi(x), \qquad p(y \mid x) = \mathcal{N}(y \mid w^T x,\, \sigma^2)
```

(linear regression),

```math
w^* = (X^T X)^{-1} X^T y
```

(full-rank least squares),

```math
\hat{w}_{\text{ridge}} = \arg\min_w \|t - \Phi w\|_2^2 + \lambda\|w\|_2^2
```

(ridge / MAP),

```math
p(y=1 \mid x) = \sigma(w^T x), \qquad \sigma(a) = \frac{1}{1+e^{-a}}
```

(binary logistic regression),

```math
L(w) = \prod_i \mu_i^{y_i}(1-\mu_i)^{1-y_i}
```

(binary likelihood),

```math
\text{softmax}(z)_i = \frac{e^{z_i}}{\sum_j e^{z_j}}
```

(multiclass logistic regression),

```math
\mathcal{L}_{\text{CE}}(y,p) = -\sum_i y_i \log p_i
```

(cross-entropy),

```math
H(p,q) = H(p) + D(p \| q)
```

(information-theoretic link),

```math
w^{(\tau)} = w^{(\tau-1)} - \eta\,\nabla J(w^{(\tau-1)})
```

(batch gradient descent),

```math
\Delta w^{(\tau-1)} = -\eta\,\nabla J(w^{(\tau-1)}) + \mu\,\Delta w^{(\tau-2)}
```

(momentum).



wilson ← brandon

## NOTES

- k-means
    - always converges
    - does not lead to an global optimum
    - will find a unique final solution
    - needs to be normalized first, before computing due to different axis distances
    - increase K, decrease loss function → distance between centroids and points becomes less so loss function becomes less
    - increase K, decreases bias → reduces model bias, since the model will less likely to underfit
    - increase K, increases variances → more flexible, but will output more sensitive to small changes in data
        - high model risk is because of high variance

![Screenshot 2026-03-17 at 5.51.30 PM.png](%5BCS189%5D%20Lectures%20+%20Notes.assets/Screenshot%202026-03-17%20at%205.51.30%E2%80%AFPM%20(2).png)

- GMM/MoG
    - K-Means vs MoG
        - K-Means is absolute {0, 1}
        - MoG is a range [0, 1]
            - sum components of K to 1
            - π ← mixing coefficient, more common in Gaussian
- logistic regression z-score for sigmoid function

![Screenshot 2026-03-17 at 4.19.05 PM.png](%5BCS189%5D%20Lectures%20+%20Notes.assets/Screenshot%202026-03-17%20at%204.19.05%E2%80%AFPM%20(2).png)

- GMM

![Image.png](%5BCS189%5D%20Lectures%20+%20Notes.assets/Image%20(7).png)

- Bayes Rule

![Screenshot 2026-03-17 at 4.20.20 PM.png](%5BCS189%5D%20Lectures%20+%20Notes.assets/Screenshot%202026-03-17%20at%204.20.20%E2%80%AFPM%20(2).png)

# MIDTERM REVIEW RECORDING

1. K-Means
2. MLE
- Likelihood (iid) → 

![Screenshot 2026-03-17 at 2.17.19 PM.png](%5BCS189%5D%20Lectures%20+%20Notes.assets/Screenshot%202026-03-17%20at%202.17.19%E2%80%AFPM%20(2).png)

3. MAP
4. Mixture of Gaussians
5. Linear Regression & Regularization

![Screenshot 2026-03-17 at 2.36.48 PM.png](%5BCS189%5D%20Lectures%20+%20Notes.assets/Screenshot%202026-03-17%20at%202.36.48%E2%80%AFPM%20(2).png)

![Screenshot 2026-03-17 at 2.51.37 PM.png](%5BCS189%5D%20Lectures%20+%20Notes.assets/Screenshot%202026-03-17%20at%202.51.37%E2%80%AFPM%20(2).png)

6. Generative Classification

# Lecture 17 - Neural Networks, Why We Need Depth, Universal Approximation Theorem, Activation Functions

Feed-Forward Neural Networks

Universal Approximation Theorem

Hidden Layers in Neural Networks

Activation Functions

- ReLU
- Leaky ReLU
- Sigmoid
- Softmax or Softplus



**Neural networks are learnable feature representations.**

**high-dimensional data → neurons → networks → nonlinear activations → training → PyTorch implementation**

---

## 1. Why neural networks? Data manifolds and representation learning

Slides 3-4 motivate neural networks using the idea of a **data manifold**.

Real-world data often looks high-dimensional, but the meaningful variation is much smaller. For example, a 64 x 64 grayscale image has 4096 pixel values, so mathematically it lives in a 4096-dimensional space. But if the image is a digit, the important changes may be things like:

- position
- rotation
- stroke thickness
- writing style
- scale

Those are far fewer degrees of freedom than 4096.

The key point is:

**The raw input space is huge, but useful data often lies near a much lower-dimensional structure.**

Traditional fixed bases, like polynomial features, can explode in size as dimension grows. Neural networks try to avoid this by learning useful features from data.

So the lecture frames neural networks as **data-dependent basis functions**. Instead of saying, “Use these fixed polynomial features,” a neural network learns features that are useful for the task.

This is called **representation learning**.

---

## 2. A neuron: weighted sum plus activation function

Slides 7-13 introduce a biological neuron only as an analogy. The artificial neuron is much simpler.

A neuron takes inputs, weights them, adds them up, adds a bias, then applies an activation function.

Mathematically:

[

z = w^T x + b

]

Then:

[

y = f(z)

]

where:

- (x) is the input vector
- (w) is the weight vector
- (b) is the bias
- (z) is the pre-activation value
- (f) is the activation function
- (y) is the neuron output

The bias lets the neuron shift its decision boundary. Without a bias, the boundary is forced to pass through the origin.

The lecture first shows a neuron as a **linear regression unit**:

[

y = w^T x

]

Then it adds an activation function:

[

y = f(w^T x)

]

That activation function is what makes neural networks powerful. Without nonlinear activations, stacking layers does not really add expressive power.

---

## 3. Step functions, AND, and XOR

Slides 13-17 use Boolean logic to explain what one neuron can and cannot do.

With a **step activation**, a neuron outputs:

[

f(z)=

\begin{cases}

1 & z > 0\

0 & z < 0

\end{cases}

]

This turns the neuron into a simple classifier.

A single neuron can represent some Boolean functions, such as **AND**, because AND is linearly separable. You can draw one straight line separating the positive output from the negative outputs.

But a single neuron cannot represent **XOR**.

XOR is:

|       |       |      |
| ----- | ----- | ---- |
| (x_1) | (x_2) | XOR  |
| \--:  | \--:  | \--: |
| 0     | 0     | 0    |
| 0     | 1     | 1    |
| 1     | 0     | 1    |
| 1     | 1     | 0    |

The positive points are diagonally opposite, so no single straight line separates them from the negative points.

That is one of the central lessons:

**A single linear neuron cannot learn XOR because XOR requires a nonlinear decision boundary.**

But a network with hidden units can combine simpler pieces to represent XOR.

---

## 4. Feed-forward neural networks

Slides 18-24 build from one neuron to a full neural network.

A **feed-forward neural network** passes information in one direction:

[

\text{input} \rightarrow \text{hidden layers} \rightarrow \text{output}

]

There are no loops in the basic feed-forward architecture.

For one hidden layer, each hidden neuron computes:

[

a_j^{(1)} = \sum_i w_{ji}^{(1)}x_i + w_{j0}^{(1)}

]

Then applies an activation:

[

z_j^{(1)} = h(a_j^{(1)})

]

The output layer then combines the hidden activations:

[

a_k^{(2)} = \sum_j w_{kj}^{(2)}z_j^{(1)} + w_{k0}^{(2)}

]

and produces:

[

y_k = f(a_k^{(2)})

]

In compact form, the presentation shows a network as a composition:

[

y = f(W^{(2)} h(W^{(1)}x))

]

For deeper networks:

[

z^{(l)} = h(W^{(l)}z^{(l-1)})

]

with:

[

z^{(0)} = x

]

This means each layer transforms the previous layer’s representation into a new representation.

The important conceptual point:

**A deep network is a sequence of learned transformations. Each layer builds features from the previous layer’s features.**

---

## 5. Universal approximation theorem

Slides 25-29 introduce the **Universal Approximation Theorem**.

The theorem says, roughly:

**A neural network with one hidden layer can approximate any continuous function on a suitable bounded domain, given enough hidden units.**

This is why neural networks are called **universal function approximators**.

But the lecture emphasizes several limitations:

The theorem does **not** tell us how to find the correct weights. That is the training problem.

It does **not** tell us how many hidden units we need.

It does **not** mean a shallow network will be efficient. A one-hidden-layer network may need an enormous number of units.

This leads to the question:

**Why use deep networks instead of one very wide hidden layer?**

The lecture answers using a logic-circuit analogy. Some functions can be represented by shallow circuits, but only with exponentially many gates. With multiple layers, the same function may require far fewer gates.

The neural-network version is:

**Depth can make representation exponentially more efficient.**

So the theorem says shallow networks are theoretically expressive, but depth can be practically much better.

---

## 6. Activation functions

Slides 30-33 discuss activation functions.

The lecture starts with the identity activation:

[

h(a) = a

]

But if every layer uses the identity activation, then the network is just linear. A stack of linear functions is still linear.

For example:

[

h = W^T x + c

]

[

y = w^T h + b

]

Substitute (h):

[

y = w^T(W^Tx + c) + b

]

[

y = w'Tx + b'

]

So the whole “deep” model collapses into one linear model.

That is why nonlinear activations are essential.

The presentation discusses several activation functions:

### Sigmoid

[

\sigma(a) = \frac{1}{1 + e^{-a}}

]

Sigmoid squashes values into the range ((0,1)). It is smooth and historically important, but it saturates. For large positive or negative inputs, the gradient becomes very small.

### Tanh

Tanh squashes values into ((-1,1)). It also saturates and can suffer from small gradients.

### Softplus

[

h(a) = \ln(1 + e^a)

]

This is a smooth version of ReLU.

### ReLU

[

h(a) = \max(0,a)

]

ReLU is one of the most important activation functions in modern neural networks.

It has a simple interpretation:

- if the input is negative, output 0
- if the input is positive, output the input

ReLU helps because it does not saturate for large positive values. However, for negative values, its gradient is 0, so some neurons may stop receiving useful updates for certain examples.

### Leaky ReLU

The lecture also shows a version like:

[

h(a) = \max(0,a) + \alpha \min(0,a)

]

This gives a small nonzero slope for negative inputs, reducing the “dead neuron” problem.

The central takeaway:

**Nonlinear activations are what allow neural networks to represent nonlinear functions.**

---

## 7. Why hidden layers matter

Slides 34-37 explain hidden layers as feature expansion.

In machine learning, we often improve performance by mapping an input vector (x) into a larger or more useful feature space.

The lecture gives three ways to do this:

1. **Hand-engineer features**
2. **Use general feature expansions or kernels**
3. **Learn the features from data**

Neural networks are the third approach.

A hidden layer is not just extra computation. It creates learned intermediate features. Those features can make a hard problem easier for the output layer.

So a neural network can be understood as:

[

\text{raw input} \rightarrow \text{learned features} \rightarrow \text{prediction}

]

That is why hidden layers are so important.

---

## 8. Training: loss functions and gradient descent

Slides 38-55 introduce training with a small XOR-like example.

The linear model is:

[

f(x) = w^Tx + b

]

with parameters:

[

\theta = {w_1,w_2,b}

]

The dataset is:

|       |       |      |
| ----- | ----- | ---- |
| (x_1) | (x_2) | (y)  |
| \--:  | \--:  | \--: |
| 0     | 0     | 0    |
| 0     | 1     | 1    |
| 1     | 0     | 1    |
| 1     | 1     | 0    |

This is XOR.

The loss is squared loss:

[

J(\theta)=\frac{1}{4}\sum_{i=1}^{4}(y_i - f(x_i))^2

]

Training means finding parameters that minimize the loss.

Gradient descent updates the parameters by moving opposite the gradient:

[

\theta^{t+1} = \theta^t - \eta \nabla J(\theta^t)

]

where:

- (\eta) is the learning rate
- (\nabla J(\theta)) is the gradient of the loss
- (\theta) represents all parameters

The presentation computes an example using:

[

w_1 = 0,\quad w_2 = 1,\quad b = 1

]

For this parameter setting, the predictions are:

[

[1,2,1,2]

]

and the loss is:

[

\frac{6}{4}

]

The slides then compute the gradient and show that we can move the parameters to reduce the loss.

But the bigger point is this:

**Even after training, the best linear model cannot learn XOR.**

The optimal linear model becomes:

[

w^* = [0,0], \quad b^* = \frac{1}{2}

]

So the model predicts:

[

f(x) = \frac{1}{2}

]

for every input.

That means it has not learned XOR. It has learned only the average output.

This example is very important because it shows the limitation of linear models.

---

## 9. Why deep linear networks still fail

Slides 56-60 ask whether adding a hidden layer helps if the activations are still linear.

Suppose:

[

h = W^Tx + c

]

and:

[

y = w^Th + b

]

Then:

[

y = w^T(W^Tx + c) + b

]

[

y = w^TW^Tx + w^Tc + b

]

This can be rewritten as:

[

y = w'Tx + b'

]

So the entire network is still linear.

The key takeaway:

**Depth without nonlinearity does not solve nonlinear problems.**

A deep linear network, no matter how many layers it has, is still just a linear function end-to-end.

Therefore, it still cannot learn XOR.

---

## 10. How ReLU solves XOR

Slides 61-65 show that a one-hidden-layer ReLU network can learn XOR.

The network uses:

[

h = g(W^Tx + c)

]

[

y = w^T h + b

]

with ReLU:

[

g(z) = \max(z,0)

]

The slides use parameters equivalent to:

[

h_1 = \text{ReLU}(x_1+x_2)

]

[

h_2 = \text{ReLU}(x_1+x_2-1)

]

and:

[

y = h_1 - 2h_2

]

Now evaluate it on the four XOR inputs:

|       |       |       |       |              |
| ----- | ----- | ----- | ----- | ------------ |
| (x_1) | (x_2) | (h_1) | (h_2) | (y=h_1-2h_2) |
| \--:  | \--:  | \--:  | \--:  | \--:         |
| 0     | 0     | 0     | 0     | 0            |
| 0     | 1     | 1     | 0     | 1            |
| 1     | 0     | 1     | 0     | 1            |
| 1     | 1     | 2     | 1     | 0            |

This exactly matches XOR.

Conceptually, the hidden layer creates new nonlinear features based on thresholds of (x_1+x_2). The output layer then combines those features linearly.

This is one of the best examples in the presentation.

It shows:

**A nonlinear hidden layer can transform the input space so that the output layer can solve a problem that was not linearly solvable before.**

---

## 11. Network equivalence, stealing, watermarking, and backdoors

Slides 66-67 briefly introduce some advanced questions:

Can someone find different weights that produce the same outputs?

Can we check whether two networks compute the same function?

Can we watermark a network?

Can a network be modified to behave normally on most inputs but differently on a special input?

These slides point toward important security and interpretability issues.

One reason this matters is that neural-network parameters are often not unique. Two different parameter settings can compute the same function. For example, hidden units can often be permuted without changing the final output.

So the weights themselves are not always the true object of interest. The true object is the **function computed by the network**.

---

## 12. PyTorch concepts

Slides 68-74 introduce PyTorch as the practical framework for building and training neural networks.

The big PyTorch concepts are:

### `torch.tensor`

A tensor is the basic data structure in PyTorch.

It is similar to a NumPy array, but with two major additions:

First, tensors can live on different devices:

```python
x.to("cuda")
x.to("cpu")
```

Second, tensors can track computations for automatic differentiation.

That is what enables gradients.

### `torch.nn`

The `torch.nn` module contains the building blocks of neural networks.

Important components include:

- `nn.Module`
- `nn.Linear`
- `nn.Parameter`
- `nn.ModuleList`
- `nn.Softmax`

The base class for neural-network models is:

```python
nn.Module
```

When building a model, you usually define two things:

```python
__init__()
```

This sets up the layers and parameters.

```python
forward()
```

This defines how input data flows through the model to produce predictions.

### `torch.nn.functional`

This contains stateless functions such as:

```python
relu
tanh
softmax
```

A common distinction is:

- `torch.nn` contains layer objects with parameters
- `torch.nn.functional` contains functions

### Autograd

PyTorch uses automatic differentiation to compute gradients.

The training pattern shown in the slides is:

```python
model.zero_grad()
pred = model(x)
loss = loss_fn(pred, t)
loss.backward()
```

The call:

```python
loss.backward()
```

computes gradients of the loss with respect to the model parameters.

Those gradients are stored in each parameter’s `.grad` field.

A full training loop usually also includes an optimizer step, such as:

```python
optimizer.step()
```

The lecture’s main PyTorch point is:

**You define the forward computation; PyTorch automatically computes the gradients needed for training.**

---

## Most important takeaways

The presentation’s core ideas are:

**1. Neural networks learn representations.**

They are not just classifiers or regressors. Their hidden layers learn useful features from raw data.

**2. A neuron is a weighted sum plus an activation function.**

The activation function is what gives the neuron nonlinear behavior.

**3. Linear models cannot solve nonlinear problems like XOR.**

A single linear decision boundary is not enough.

**4. Deep linear networks are still linear.**

Stacking linear layers without nonlinear activations does not increase expressive power.

**5. Nonlinear activations make neural networks powerful.**

ReLU allows networks to build piecewise-linear nonlinear functions.

**6. Universal approximation says neural networks are expressive, but not automatically easy to train.**

The theorem gives existence, not an algorithm for finding weights.

**7. Depth can be more efficient than width.**

A deep network may represent some functions with far fewer parameters than a shallow network.

**8. Training means minimizing a loss function using gradients.**

Gradient descent updates parameters in the direction that reduces loss.

**9. PyTorch implements neural networks through tensors, modules, forward passes, losses, and autograd.**

You define the computation; PyTorch computes gradients.

---

## Presentation quality and minor notes

The lecture has a strong conceptual arc: it starts with motivation, builds the mathematical pieces, demonstrates why nonlinearity matters using XOR, and ends with PyTorch implementation.

The XOR example is especially useful because it connects many ideas at once: linear separability, hidden layers, ReLU, feature learning, and training.

One small issue: the final slide says **Lecture 14**, while the title slide says **Lecture 16**. That looks like a copy-paste mismatch.

The presentation mainly focuses on expressiveness and basic training. It does not deeply cover backpropagation derivations, optimizers like Adam, regularization, generalization, batching, train/validation/test splits, or practical debugging. Those would likely come in later lectures.



# Lecture 18 - Neural Networks, Backpropagation

Simple non-linear regression

![Image.png](%5BCS189%5D%20Lectures%20+%20Notes.assets/Image%20(5).png)

backpropgation → compute gradient descent (derivative) on loss function

hidden layers → 

multilayer preceptron (MLPs) → 

### 1. Model Setup and Initialization

- **Training Data**: Define the dataset $S={(x_{i},y_{i})}_{i=1}^{N}$, where $x$ represents the input features and $y$ the target labels.
- **Initialization**: Initialize the weights $w^{(0)}$.
- **Objective**: Define a learning objective, typically minimizing a loss function such as Negative Log-Likelihood or Mean Squared Error.

### 2. Forward Pass (Computing Loss)

The forward pass computes the model's output and the resulting loss by processing data through successive layers.

- **Input Layer**: The process begins with the initial input $z^{(0)} = x$.
- **Hidden Layers**: Each layer $l$ computes a weighted combination of the previous layer's output, which is then passed through an activation function $h^{(l)}$.
    - **Calculation**: $z^{(l)} = h^{(l)}(W^{(l)}z^{(l-1)})$.
    - **Activation Functions**: Common choices include ReLU, Leaky ReLU, or Softplus.
- **Output Layer**: The final layer produces the prediction $y$.
- **Loss Computation**: The loss $\mathcal{L}$ is calculated by comparing the predicted output $y$ against the target $t$.

### 3. Backward Pass (Backpropagation)

Backpropagation is the systematic "recipe" for computing gradients by working backward from the loss.

- **Error Signal**: The algorithm computes an "error signal" (denoted as $\bar{v}$) for each variable, representing the derivative of the loss with respect to that variable.
- **Chain Rule**: It utilizes the multivariate chain rule to propagate these signals from the output back to the weights.
- **Message Passing**: Each node receives error signals from its children, aggregates them, and passes them to its parents.
- **Gradient Calculation**: The final result is the gradient of the loss with respect to each weight ($\frac{\partial\mathcal{L}}{\partial w}$) and bias ($\frac{\partial\mathcal{L}}{\partial b}$).

### 4. Optimization and Update

- **Gradient Descent**: The weights are updated by taking a step in the opposite direction of the gradient: $w^{(\tau)} = w^{(\tau-1)} - \eta\nabla(w^{(\tau-1)})$.
- **Iterative Process**: This process repeats until the model converges or reaches a maximum number of iterations.
- **Modern Techniques**: Training is typically performed using Stochastic Gradient Descent (SGD) or advanced variants like Adam.

# Lecture 19 - Convolutional Neural Networks

Convolutional Neural Networks (CNNs) → fully connected layers, highly used for image translation

- 1D
- 2D

# Lecture 20 - Convolutional Neural Networks (ctnd.)

Convolutional Neural Networks (CNNs) → fully connected layers, highly used for image translation

- 1D/2D
- Pooling Layers → downsampling feature layers
    - max pooling → selects only max value in the feature map (makes all other values gradient to zero)
    - average pooling → average all values
- feature map → output of convolution layer → 

Convolutional Neural Networks (CNNs) typically involve the following steps and architectural components:

- **Convolutional Layer (Feature Detection)**: The network applies learned filters (kernels) to the input data. This process uses shared weights, where the same filter is applied across all positions of the input to detect specific patterns like edges or lines.
- **Non-Linear Activation**: Each convolutional layer requires a non-linearity, most commonly **ReLU**, which is applied to the pre-activations to produce the feature map activations.
- **Pooling Layer (Downsampling)**: The network uses pooling (often **max pooling**) to reduce the size of feature maps. This step provides local invariance to small transformations and increases the receptive field of neurons in higher layers.
- **Stacking Layers**: Different types of layers are stacked together. For example, an architecture might follow a sequence of convolution, then activation, then pooling.
- **Flattening and Fully Connected Layers**: After multiple stages of convolution and pooling, the feature maps are "flattened". These are passed into fully connected layers that help make final predictions.
- **Final Prediction (Head)**: The final layer is a classification or regression "head," such as a softmax layer for multi-class classification.
- **Training via Backpropagation**: The entire network is trained by minimizing a loss function (like cross-entropy) using gradient descent. Shared weight gradients are accumulated across all positions, and max-pooling gradients are routed only through the "winning" neuron.

Bias Variance Tradeoff

- high bias is low variance

![Image.png](%5BCS189%5D%20Lectures%20+%20Notes.assets/Image%20(6).png)

Double descent → 

# Lecture 21 - Transformer

MLP Networks → a stack of linear layer + non-linearity

Attention → used for neural networks to find specific information for target

- instead of feeding all information to target, only select relevant information using probability of likelihood of being related to target
- **Soft Attention:** A mechanism that allows a model to automatically search for relevant parts of a source sentence to predict a target word. It is end-to-end differentiable and can be trained using standard methods.
- **Hard Attention:** A non-differentiable form of attention that requires the REINFORCE algorithm for training because it samples a specific location rather than using a weighted average.
- **Self-Attention:** A layer where the query, key, and value matrices are all derived from the same set of input tokens. It allows every token in a sequence to connect with every other token to incorporate global context.
- **Multi-Head Attention:** A mechanism that runs multiple parallel copies of the attention operation with separate learned weights, allowing the model to extract context in different ways simultaneously.
- **Masked Multi-Head Attention:** A variant used in the Transformer decoder.
- **Grouped-Query Attention (GQA):** A more efficient variant currently used in most models that reuses keys and values across multiple query vectors.
- **Multi-Query Attention:** An efficient alternative mentioned as a precursor to GQA.
- **Addressing-Based Classifications:**
    - **Location-based Addressing:** Attention that outputs a distribution over a fixed number of locations.
    - **Content-based Addressing:** Attention where the model focuses on parts of the input that "look like" a specific query vector.

Documents to Vectors

- TF-IDF (term frequency inverse document frequency)

A Recurrent Neural Network (RNN) processes sequences by iteratively feeding its output back into itself as an input for the next step. The primary steps and characteristics of this process include:

- **Iterative Processing**: The network operation is repeated $N$ times for a given sequence.
- **Dual Inputs per Step**: At each step, the network typically receives two inputs: the current symbol from an input sequence and the state (or output) from the previous step.
- **Sequential Mapping**: This mechanism is used to process one sequence (such as time series or text) to produce another sequence.
- **Fixed-Length Bottleneck**: Historically, these models belonged to a family of encoder-decoders that encoded a source sentence into a fixed-length vector. The decoder then generated a translation from this single vector, which often acted as a performance bottleneck.
- **Evolution with Attention**: To overcome the limitations of fixed-length vectors, attention mechanisms were added to allow the model to "soft-search" for the most relevant parts of a source sequence when predicting each target word.

# Lecture 22 - Transformer (ctnd.)

The file defines the differences between **Hardmax** and **Softmax** as follows:

- **Hardmax:** This operation identifies the maximum value in a vector and assigns it a 1, while all other values are assigned 0. For example, given a vector $X = [1, 2, 3]$, the Hardmax result is $[0, 0, 1]$.
- **Softmax:** This operation transforms a vector into a probability distribution where every entry is non-negative and the entire row sums to 1.
    - **Calculation:** For a vector $X = [1, 2, 3]$, the Softmax is calculated as $[e^1, e^2, e^3] / C$, where $C = e^1 + e^2 + e^3$. This results in $[0.09, 0.24, 0.66]$.
    - **Matrix Application:** When applied to a matrix, the Softmax operation is typically performed independently across each row.
    - **Role in Attention:** In the context of content-based attention, Softmax is used to create the probability distribution ($p_i$) that determines how much focus to place on different positions relative to a query.

Inner-Product Search → used for information retrieval (IR), ranks documents based on relevancy using cosine similarity and returns negative or positive value based on relevancy

Based on the provided document, the comparison between **content-based addressing** and **location-based addressing** is structured around how the model determines which parts of the input to focus on:

| **Feature**                    | **Location-Based Addressing**                                        | **Content-Based Addressing**                                                                              |
| ------------------------------ | -------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| **Primary Mechanism**          | The model outputs a distribution over a fixed set of positions.      | The model focuses on parts of the input that "look like" a specific query vector.                         |
| **Input Flexibility**          | Operates on a fixed number of locations determined a-priori.         | Can handle a variable number of keys.                                                                     |
| **Determination of Relevance** | Relevance is tied to the absolute position in the sequence.          | Relevance is determined by the similarity (inner product) between a "query" and "keys".                   |
| **Inspiration**                | Standard neural network output layers.                               | Classic inner-product search used in Information Retrieval (IR).                                          |
| **Component Usage**            | Does not explicitly require separate Key, Query, and Value matrices. | Uses learned linear layers to construct distinct **Queries ($Q$)**, **Keys ($K$)**, and **Values ($V$)**. |

### Comparison of Attention Mechanisms

| **Attention Type**                | **Description**                                                                                       | **Key Characteristics**                                                                            |
| --------------------------------- | ----------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| **Soft Attention**                | Automatically searches for relevant parts of a source sequence to predict a target.                   | End-to-end differentiable and can be trained using standard methods.                               |
| **Hard Attention**                | Samples a specific location based on a probability distribution rather than using a weighted average. | Not differentiable; requires the REINFORCE algorithm for training.                                 |
| **Self-Attention**                | Relates different positions of a single sequence to compute its representation.                       | Every token connects with every other token, incorporating global context.                         |
| **Multi-Head Attention**          | Runs multiple parallel copies of the attention operation with separate weights.                       | Combines heads via concatenation and a linear layer to extract context in multiple ways.           |
| **Masked Multi-Head Attention**   | A variant used specifically within the Transformer decoder.                                           | Prevents positions from attending to subsequent positions in a sequence.                           |
| **Grouped-Query Attention (GQA)** | A variant that reuses keys and values across multiple query vectors.                                  | More computationally efficient than standard multi-head attention and used in most current models. |

### Comparison by Addressing Method

The documents also distinguish attention by how it "addresses" or finds relevant information:

- **Location-based Addressing:** The model outputs a probability distribution over a **fixed set of locations**.
- **Content-based Addressing:** The model focuses on input parts that "look like" a **query vector** by comparing it against **key vectors**. This method is inspired by classic inner-product search and can handle a variable number of keys.

In content-based attention, **queries** and **keys** are vectors used to determine the relevance of different parts of an input to a specific target. This mechanism is inspired by classic inner-product search used in information retrieval.

### Core Definitions

- **Query ($Q$):** A vector that represents what a model is currently looking for in a sequence or image. For example, a word like "bank" might generate a query looking for "river" or "money" to clarify its meaning.
- **Key ($K$):** An identification vector assigned to every part of the input (such as words or image patches). Keys represent the "characteristics" of those input parts that a query can match against.

### How They Work Together

- **Relevance Calculation:** The model calculates the inner product between a query ($Q_n$) and all available keys ($K_i$).
- **Probability Distribution:** A **softmax** operation is applied to these inner products to create a probability distribution. A high probability ($p_i$) indicates that the $i^{th}$ key is a strong match for the current query.
- **Output Production:** The final output is a weighted average of the **Values ($V$)** associated with those keys based on the calculated probabilities.

### Why Separate Layers?

The Transformer uses separate learned linear layers ($W^{(q)}$ and $W^{(k)}$) to construct these vectors from the input. Having distinct query and key matrices allows for **asymmetric relationships**. For instance, the word "bank" may need to query "river" to understand its context, but "river" does not necessarily need to query "bank".



Positional Information → required for image recognition

- Positional encoding → encode and keep word or image positioning for target token

# Lecture 23 - LLM Training And Applications

Encoder-Decoder Transformer

- transformer blocks are made of attention heads

Self-supervision → given an {x, y} pair, predict x given y

- predict the next token given enough context

Data → tokenized → self-attention → tokenized → MLPs → transformer → classified tokens

Casual language model → given the context predict the next token [MASKING]

Auto-regressive (iterative decoding) → predict the next few words based on the previous words

Masked Attention → only knows previous information and cannot know future information

### Comparison of Pre-training vs. Post-training

| **Feature**       | **Pre-training**                                                                                | **Post-training**                                                                                |
| ----------------- | ----------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------ |
| **Primary Goal**  | To learn generalizable patterns and capture broad knowledge from massive datasets.              | To adjust the model's behavior so it can follow instructions, be helpful, and chat like a human. |
| **Objective**     | Causal language modeling: predicting the next token in a sequence given a context.              | Specific tasks such as instruction following, translation, or conversation.                      |
| **Data Sources**  | Massive collections of naturally occurring data (e.g., Common Crawl, Wikipedia, Reddit, books). | Specialized datasets, such as human chat conversations or human preference rankings.             |
| **Training Task** | "Fake" supervised tasks used for self-supervision to create a good internal representation.     | Supervised Fine-Tuning (SFT) and Reinforcement Learning from Human Feedback (RLHF).              |
| **Outcome**       | A model that can finish statements or answer general questions but cannot necessarily chat.     | A useful, natural language system (like ChatGPT) aligned with human preferences.                 |

### Key Post-training Techniques Mentioned

- **Supervised Fine-tuning (SFT):** Running additional training iterations with task-specific data (e.g., chat logs) using a smaller learning rate to prevent "catastrophic forgetting" of pre-trained knowledge.
- **Reinforcement Learning from Human Feedback (RLHF):** Aligning the model with human preferences by using data where humans rank outputs as "better" or "worse".
- **Direct Preference Optimization (DPO):** A method to directly optimize the LLM for preferences without needing a separate reward model.
- **Low-Rank Adaptation (LoRA):** A cost-effective fine-tuning method that learns a low-rank perturbation instead of updating all model weights, reducing training costs.
- **Synthetic Data Augmentation:** Using one LLM to enrich or generate data to fine-tune another LLM, which helps encode specific behaviors or domain knowledge.

# Lecture 24 - Self-supervised Learning

Supervised → learning with data

Unsupervised → learning with unlabeled data

Self-Supervised Learning → train a model to rotate, then classify

    1. Generative: Predict part of the input signal
    - Auto-encoders
        - reproduce their input, especially for images
    - GANs
        - Super-resolution
            - upscaling images
    - Colorization
        - train to choose right color based on grayscale image
    - Inpainting
        - predict missing piece of image
    2. Discriminative: Predict something about the input signal
    - Context Prediction
        - given a missing piece choose from choices to match the missing piece of image
    - Rotation
        - find correct orientation of image
    - Jigsaw
        - randomly sorted chunks of image, find correct order
    - Clustering
        - classify images into clusters/bucket labels
    - Contrastive
        - tell which image is a match or not a match
    3. Multimodal: Use some additional signal in addition to RGB images.
    - Video
    - 3D
    - Sound
    - Language

| **Feature**               | **Generative**                                                                                        | **Discriminative**                                                                                                  | **Multimodal**                                                                                          |
| ------------------------- | ----------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| **Core Objective**        | Predicts or reconstructs a **part of the input signal** itself.                                       | Predicts a specific **property or relationship** about the input signal.                                            | Uses **additional types of signals** (e.g., text, sound) alongside images.                              |
| **Typical Data**          | Unlabeled images.                                                                                     | Unlabeled images that are transformed (rotated, shuffled, or clustered).                                            | Paired datasets, such as **Images + Captions** or Videos + Labels.                                      |
| **Learning Mechanism**    | Uses an **encoder-decoder** architecture to recreate the original input from a latent representation. | Often uses a **ConvNet** to perform classification tasks on "fake" labels like rotation degrees or patch positions. | Learns to align different data types (e.g., matching image and text vectors) in a shared feature space. |
| **Examples**              | Autoencoders, Colorization, Inpainting, and Image Super-Resolution.                                   | Rotation prediction, Jigsaw puzzles, Deep Clustering, and Contrastive Learning.                                     | **CLIP** (Contrastive Language Image Pre-Training).                                                     |
| **Downstream Capability** | Learns generalized data patterns useful for segmentation and detection.                               | Learns spatial context and object locations useful for classification.                                              | Enables **zero-shot classification** of new datasets without additional training.                       |

Transfer Learning → reuse a already trained model to a new model

# Lecture 25 - AI for Protein Engineering

Protein Structure Prediction

- AlphaFold → a machine learning model to define protein structure

# Lecture 26 - Guest Lecture on Agents

text

# Lecture 27 - LLMs, Agents, Environments

agents → LLMs gives responses while agents execute the actions, like search, run code, etc

SFT → 

RL → 

GEPA → 

# FINAL REVIEW I

The main arc is: **frame the ML problem well → choose a representation and model family → estimate parameters with principled objectives like likelihood → control complexity for generalization → evaluate the right thing → optimize efficiently → understand why classification loss is cross-entropy.**

## 1. The course-level picture: what ML is doing

A clean way to view the whole sequence is that machine learning is a problem of **learning a function from data**. You start with inputs (X), transform or encode them into features, then apply a model family to produce outputs (Y). Lecture 3 makes this explicit as a composition

```math
h_w = g_{w_2} \circ f_{w_1}
```

where *f* is featurization and *g* is the learned predictor. This immediately introduces three core ideas that never go away: **representation**, **hypothesis space**, and **inductive bias**. The model family determines what functions you can represent; the features determine what information is available to the model; and the inductive bias is the set of assumptions that lets you generalize beyond the training set.

Lecture 3 also frames ML as a lifecycle with four pieces: **learning problem**, **model design**, **optimization**, and **prediction/evaluation**. That is already the roadmap for the whole block of lectures: first define target/objective/data, then choose features and model family, then fit parameters, then assess generalization on held-out data. Later lectures simply fill in the math for each block.

## 2. Framing the learning problem correctly

Before any model, you must decide: **what is the target, what data do I have, and how will success be measured?** Lecture 3 emphasizes asking: what do I want to predict, what is the ML task, what loss should I use, what data representation do I have, and how will I split train/test data? It also stresses the underrated but essential instruction: **look at the data**. Count examples (N), dimensions (D), examine feature types and distributions, look for missing values, inspect label balance, and visualize samples.

Lecture 3's taxonomy separates **supervised learning** from **unsupervised learning**. In supervised learning, you have labeled pairs *(x_i, y_i)*. If *y* is quantitative, the task is **regression**; if *y* is categorical, the task is **classification**. In unsupervised learning, you only observe *x_i*, so tasks include **clustering** and **dimensionality reduction**. This taxonomy matters because the right objective, evaluation, and probabilistic model depend on whether you observe labels.

For classification, the labels are discrete classes, often encoded numerically but conceptually still categories. The first important split is **binary classification** vs. **multiclass classification**. Later logistic-regression lectures build almost everything first in the binary case and then extend it to multiclass through softmax.

## 3. Generalization is the real goal, not fitting training data

A model that simply memorizes the training set is not useful unless the exact same points reappear. Lecture 3 defines **generalization** as performing well on new, unseen data drawn from the same distribution as the training data. That single sentence drives most of the later content: regularization, validation splits, cross-validation, ROC analysis, and bias–variance all exist because fitting the training set is not enough.

The standard way to estimate generalization is the **train/test split**: shuffle the data, use most of it for training, and reserve a held-out test set for final evaluation. If you use the test set to tune choices, it stops being a valid measure of generalization. Therefore you usually introduce a **validation set** as well: train on train, tune on validation, evaluate once on test. This division becomes especially important when choosing regularization strength, feature sets, model complexity, or optimization hyperparameters.

Lecture 3 also highlights that even seemingly similar train/test distributions can still expose brittle generalization, using the ImageNet vs. ImageNetV2 example. The moral is that "same benchmark family" does not guarantee equal performance, which is a warning against overfitting benchmarks and mistaking benchmark familiarity for robust generalization.

## 4. Evaluation is domain-specific: accuracy is often not enough

Accuracy is

```math
\text{Accuracy} = \frac{\#\text{ correct predictions}}{\#\text{ examples}}
```

but Lecture 3 stresses that accuracy can hide the fact that there are **two qualitatively different error types**: false positives and false negatives. In many applications they have very different business, safety, or scientific costs. A model with high accuracy can still be unacceptable if it makes the wrong kind of errors.

This connects to later lectures on thresholding and ROC curves: a probabilistic classifier is not just a hard labeler but a system for making decisions under different operating points. The course keeps returning to the idea that **the right metric should match the actual decision problem**. If error costs differ, you should not blindly optimize plain misclassification count.

## 5. Features and representation: the hidden half of the model

Lecture 3 strongly argues that performance is not just about model family; it is also about the **representation of the input**. Feature engineering means selecting useful raw inputs, adding transformations, and encoding data types into numerical vectors that the model can work with. This is already an inductive bias: by choosing features, you tell the learner what distinctions matter.

For categorical variables, a standard encoding is **one-hot encoding**. If "color" can be red, blue, green, yellow, or missing, you replace one symbolic column with multiple binary indicator columns. This avoids giving fake numerical meaning to arbitrary category labels like red (=1), blue (=2).

For skewed positive features such as counts or prices, Lecture 3 recommends **log transforms**. For features on different scales, it recommends **standardization** using training-set statistics:

```math
z = \frac{x - \mu}{\sigma}
```

A crucial detail is that the same *μ* and *σ* computed on the training set must also be used at test time. Standardization is not just cosmetic; it often makes optimization and regularization behave much better.

For text, Lecture 3 introduces **bag-of-words**: each vocabulary item becomes a feature, and the entry stores presence or count. Stop words are often removed. For images, a simple baseline is to flatten the pixel tensor into a vector; richer approaches include color normalization, hand-crafted features, or learned embeddings. This becomes conceptually important later when multiclass logistic regression is applied to image vectors like MNIST.

## 6. Hypothesis spaces, inductive bias, complexity

Once features are chosen, a **model family** specifies the allowed functions. Lecture 3 uses linear regression as the canonical example:

```math
g_w(x) = w_0 + \sum_{d=1}^{D} w_d x_d
```

The set of all such functions for all real *w* is the **hypothesis space**. A larger, more expressive hypothesis space can model more complicated relationships, but it also makes overfitting easier.

This is where **inductive bias** enters. No Free Lunch means there is no universally best model family; success depends on matching the assumptions of the model to the problem. Choosing a linear model assumes, implicitly, that a roughly linear explanation is useful. Choosing particular features also encodes assumptions. Lecture 3's big conceptual move is that **feature engineering and model choice are both forms of inductive bias**.

Complexity then leads directly to the familiar curve: too simple gives **underfitting**, too complex gives **overfitting**, and there is a sweet spot in between. Regularization is introduced already in Lecture 3 as the mechanism for controlling this tradeoff.

## 7. Probability basics that power the later lectures

Lectures 4–6 lay down the probability language used everywhere else: random variables, PMFs for discrete variables, PDFs for continuous variables, and the roles of **joint**, **marginal**, and **conditional** probabilities. One recurring assumption is that data are **IID**—independent and identically distributed—which lets the likelihood factorize across samples.

Common discrete distributions introduced include **Bernoulli**, **Binomial**, and **Poisson**. Common continuous distributions include the **uniform** and especially the **Gaussian**, which later becomes the default noise model for regression and the class-conditional model for Gaussian discriminant analysis.

The IID factorization is the mathematical bridge from probability to learning objectives. If *D = {x_i}* and *x_i ~ p_θ(x)* IID, then

```math
p(D \mid \theta) = \prod_{i=1}^{N} p(x_i \mid \theta)
```

Taking logs turns products into sums, which is why log-likelihood becomes such a natural objective.

## 8. Maximum likelihood estimation (MLE): the unifying principle

Lectures 5 and 6 present **maximum likelihood estimation** as the main principle for fitting probabilistic models. If you posit a family of distributions *{p_θ(x) : θ ∈ Θ}*, then the MLE is

```math
\hat{\theta}_{\text{MLE}} = \arg\max_{\theta \in \Theta}\, p(D \mid \theta) = \arg\max_{\theta \in \Theta} \log p(D \mid \theta)
```

This gives a principled loss instead of an arbitrary one: pick the parameter that makes the observed data most probable under your model.

A key theme is that many familiar ML losses are actually MLE objectives in disguise. Lecture 5 explicitly notes that MLE underlies models from simple Gaussians to neural networks, and even modern language-model pretraining can be viewed as maximizing the likelihood of next tokens in huge corpora.

For some models, MLE has a closed form. For example, in the multinomial case with counts *n_k*, constrained optimization with Lagrange multipliers yields

```math
\hat{\theta}_k = \frac{n_k}{N}
```

This is the prototype of a frequency estimator and a good example of how probability constraints like *∑_k θ_k = 1* enter the optimization.

For more complicated models, MLE does not have a closed form, and then you need **iterative optimization** such as gradient descent. That foreshadows Lectures 13 and 15 on optimization.

## 9. K-means as clustering, then as a probabilistic stepping stone

Lecture 4 develops **K-means clustering** as a basic unsupervised method. The idea is to partition points into *K* clusters and choose centroids to minimize within-cluster squared distance. The centroid update is the cluster mean, which is why K-means alternates between assignment and recomputing means.

Lectures 5 and 6 then critique K-means: it uses hard assignments, is not explicitly probabilistic, and implicitly favors roughly isotropic same-volume clusters. Those weaknesses motivate the move to **mixtures of Gaussians**. This is an important conceptual transition in the course: replace a heuristic objective with an explicit statistical model whose assumptions are visible.

## 10. Multivariate Gaussians and mixture models

The multivariate Gaussian generalizes the univariate normal by replacing the scalar mean with a vector *μ* and the scalar variance with a covariance matrix *Σ*:

```math
p(x \mid \mu, \Sigma) = \frac{1}{(2\pi)^{D/2} |\Sigma|^{1/2}} \exp\!\left(-\frac{1}{2}(x-\mu)^T \Sigma^{-1}(x-\mu)\right)
```

Lecture 6 emphasizes that *Σ* must be positive semidefinite, and that covariance captures orientation and dependence between dimensions.

This matters because a mixture model can represent elliptical, differently oriented clusters, unlike K-means. A *K*-component mixture of Gaussians has density

```math
p(x \mid \theta) = \sum_{k=1}^{K} \alpha_k \,\mathcal{N}(x \mid \mu_k, \Sigma_k), \qquad \sum_{k=1}^{K} \alpha_k = 1
```

The *α_k* are mixing weights. The hidden variable *z_i* says which component generated *x_i*, but since *z_i* is unobserved, you must **marginalize it out**:

```math
p(x_i \mid \theta) = \sum_{k=1}^{K} p(x_i, z_i=k \mid \theta) = \sum_{k=1}^{K} \alpha_k \,\mathcal{N}(x_i \mid \mu_k, \Sigma_k)
```

That is the central latent-variable idea behind mixtures.

MoG is more than clustering: once fit, it is a **density estimator** and a **generative model**. You can sample a component *c_j ~ multinomial(α)* and then sample *x* from the corresponding Gaussian. Lecture 6 also notes that in the zero-noise limit, MoG reduces to K-means, which explains why K-means can be understood as a limiting probabilistic model rather than an entirely separate idea.

## 11. Linear regression: deterministic, probabilistic, and geometric views

Lecture 7 reframes linear regression as both a function approximator and a probabilistic model. After optional basis expansion *Φ(x)*, the predictor is

```math
\hat{y} = w^T \Phi(x)
```

and for notational simplicity the lecture often writes this as *ŷ = w^T x*. Basis expansions let a "linear" model represent nonlinear relationships in the original input. Examples include polynomial bases, radial basis functions, sinusoidal bases, Fourier features, and wavelets. Linear in the parameters does not mean linear in raw *x*.

The probabilistic regression model is

```math
p(y \mid x, w, \sigma^2) = \mathcal{N}(y \mid w^T x,\, \sigma^2)
```

equivalently

```math
Y = w^T x + \epsilon, \qquad \epsilon \sim \mathcal{N}(0, \sigma^2)
```

This is one of the most important modeling assumptions in the course, because it explains exactly why least squares appears. Under Gaussian residual noise, maximizing likelihood is the same as minimizing squared error.

This gives the standard squared-error objective

```math
\min_w \sum_{i=1}^{N} \bigl(y_i - w^T x_i\bigr)^2
```

When the design matrix has full rank, the MLE/least-squares solution has the closed form

```math
w^* = (X^T X)^{-1} X^T y
```

If *X^T X* is singular, the pseudoinverse can still be used and returns the minimum-*ℓ*₂-norm solution among infinitely many fits. Lecture 7 also notes that the MLE for *σ²* is the mean squared residual:

```math
\hat{\sigma}^2 = \frac{1}{N} \sum_i \bigl(y_i - w^T x_i\bigr)^2
```

The geometric view says that linear regression is trying to make the target vector *y* lie in the span of the feature columns. With noise or model misspecification, exact interpolation is usually impossible, so least squares finds the best projection in that subspace. That geometric picture becomes useful later when discussing rank deficiency, feature dependence, and regularization.

Lecture 7 also briefly notes that Gaussian noise is only one choice. Heavy-tailed residual models can be more robust to outliers. This is an early reminder that the loss you optimize is really a consequence of the probabilistic assumptions you make.

## 12. What goes wrong in linear regression

Lectures 8 and 9 focus on failure modes. Even when you cannot fit training data perfectly, you can still **overfit**. Overfitting is not the same as exact interpolation; it is about poor performance on new data. Two broad fixes are emphasized: reduce or transform features, or keep the features and add **regularization**.

A major algebraic issue is singularity of *X^T X*. This happens when features are linearly dependent or when *d > N*. In those settings the unregularized solution may be non-unique or unstable, which is both a numerical and a statistical problem.

## 13. Regularization, priors, and MAP

Lecture 14 makes one of the most important conceptual upgrades of the course: moving from **MLE** to **MAP** (maximum a posteriori). MLE chooses parameters that maximize *p(D | θ)*. MAP chooses parameters that maximize the posterior

```math
p(\theta \mid D) \propto p(D \mid \theta)\, p(\theta)
```

That means MAP incorporates both fit to the data and prior belief about plausible parameters.

The coin-bias example makes the difference concrete. With prior mass on *Y = 0.1* and *Y = 0.9*, and data *D = (1, 1)*, the MLE is *Ŷ_MLE = 1*, but the MAP estimate becomes *Ŷ_MAP = 0.9*. Data push upward, but the prior prevents the estimate from jumping all the way to the MLE extreme.

For linear regression, taking a zero-mean Gaussian prior

```math
w \sim \mathcal{N}(0,\, \tau^2 I)
```

leads to the MAP objective

```math
\hat{w}_{\text{MAP}} = \arg\min_w \left[\frac{1}{2\sigma^2}\|t - \Phi w\|_2^2 + \frac{1}{2\tau^2}\|w\|_2^2\right]
```

Up to scaling, this is exactly **ridge regression**:

```math
\hat{w}_{\text{ridge}} = \arg\min_w \|t - \Phi w\|_2^2 + \lambda\|w\|_2^2
```

with closed form

```math
\hat{w}_{\ell_2} = (A^T A + \lambda I)^{-1} A^T y
```

So one of the deepest connections in the course is:

**least squares = MLE under Gaussian noise, and ridge = MAP under Gaussian noise plus Gaussian prior on weights.**

The lectures also mention sparse modeling ideas: if you want only a few active features, counting nonzero coefficients with an *L₀* penalty is conceptually natural but computationally nasty, which motivates differentiable or convex relaxations later.

## 14. Bias–variance tradeoff

Lecture 14 defines **bias** as systematic error and **variance** as sensitivity to sampling fluctuations, with total expected squared prediction error decomposing into

```math
\mathbb{E}\bigl[(t - f_w(x))^2\bigr] = \text{noise} + \text{bias}^2 + \text{model variance}
```

Noise is irreducible; bias and variance are controlled by model complexity and regularization.

Increasing regularization *λ* shrinks weights, makes the model less flexible, increases bias, and decreases variance. As *λ → 0*, bias decreases but variance increases and overfitting becomes likely. This is why train error usually increases with *λ*, while test error is often U-shaped with an optimal intermediate value. That optimal *λ* is chosen using validation data, not the test set. More data can support more complexity, which is another way of saying that the bias–variance sweet spot shifts with sample size.

## 15. From regression to classification

Lecture 11 contrasts regression with classification: regression traces a response curve, classification separates classes with a decision boundary. What matters in classification is not Euclidean closeness to targets but how the model partitions feature space.

The course then distinguishes three ways to classify: a **generative probabilistic model** computes *p(x | C_k) p(C_k)* and uses Bayes' rule for *p(C_k | x)*; a **discriminative probabilistic model** directly models *p(C_k | x)*; and a **discriminant function** directly scores or assigns classes without necessarily producing probabilities. Probabilities are valuable because they put predictions on a common, interpretable scale and enable thresholding and decision-making.

The lecture's "two children at the zoo" analogy is useful: a generative learner remembers what each class looks like and compares, while a discriminative learner remembers the few features that separate them. The point is not that one is always better, but that they allocate modeling capacity differently. Generative models spend parameters modeling the input distribution within each class; discriminative models spend parameters directly on the boundary.

## 16. Gaussian discriminant analysis: LDA and QDA

If each class has a Gaussian class-conditional density, then you get **Gaussian discriminant analysis**. If all classes share the same covariance matrix, the decision boundary is linear, giving **LDA**. If covariances differ by class, the boundary is quadratic, giving **QDA**. QDA is more flexible but uses more parameters, so it has a higher variance risk.

A beautiful connection appears here: the predictive conditional of LDA can be written in logistic form. In binary classification,

```math
p(Y = a \mid X) = \frac{1}{1 + \exp(-w^T X)}
```

So LDA, which is generative, implies a discriminative probability with the same functional form as logistic regression. But the converse is not true: **every LDA model can be expressed as a logistic model, but not every logistic model can be expressed as LDA**, because LDA makes stronger Gaussian assumptions. When those assumptions are correct, LDA can outperform logistic regression; with enough data, the gap shrinks.

When features are discrete rather than continuous, replacing Gaussian class-conditionals with independent feature distributions gives **Naive Bayes**. It is "naive" because of the conditional-independence assumption.

## 17. Logistic regression: the core discriminative classifier

Lectures 12 and 16 define binary logistic regression as

```math
p(y=1 \mid x) = \sigma(w^T x), \qquad \sigma(a) = \frac{1}{1 + e^{-a}}
```

The sigmoid maps any score to (0, 1), which lets you interpret the output as a probability. Hard prediction then comes from thresholding or taking the larger class probability.

Important sigmoid identities include

```math
1 - \sigma(a) = \sigma(-a), \qquad \frac{d}{da}\sigma(a) = \sigma(a)(1-\sigma(a)), \qquad \text{logit}(p) = \log\frac{p}{1-p}
```

A nice intuition from Lecture 12 is that scaling *w^T x* in linear regression scales the prediction, but scaling *w^T x* in logistic regression mainly makes the classifier **more confident**.

Lecture 16's worked example makes the model concrete. If *x = [45, 0, 1]* and *w = [0.1, 1, 10]*, then

```math
z = w^T x = 14.5, \qquad p(y=1 \mid x) = \sigma(14.5) \approx 0.9999
```

Large positive scores mean high probability of class 1; large negative scores mean high probability of class 0.

## 18. Logistic regression likelihood and why cross-entropy appears

For binary labels *y_i ∈ {0, 1}*, if *μ_i = σ(w^T x_i)*, then the likelihood contribution of sample *i* is

```math
\mu_i^{y_i}(1-\mu_i)^{1-y_i}
```

Therefore the full likelihood is

```math
L(w) = \prod_{i=1}^{n} \mu_i^{y_i}(1-\mu_i)^{1-y_i}
```

and the log-likelihood is

```math
\log L(w) = \sum_{i=1}^{n} \Bigl(y_i \log \mu_i + (1-y_i)\log(1-\mu_i)\Bigr)
```

That is the binary logistic regression objective.

The key identity from Lecture 16 is that the **negative log-likelihood is exactly cross-entropy loss** between the true Bernoulli label distribution *[y_i, 1−y_i]* and the model distribution *[μ_i, 1−μ_i]*:

```math
-\log L(w) = \sum_i H\!\bigl([y_i,\,1-y_i],\,[\mu_i,\,1-\mu_i]\bigr)
```

This is one of the most important connections in the entire unit: the standard classification loss is not arbitrary; it is the negative log-likelihood of a probabilistic model.

## 19. Multiclass logistic regression and softmax

For *K > 2* classes, the sigmoid is replaced by **softmax**. If the class score vector is *z ∈ ℝ^K*, then

```math
\text{softmax}(z)_i = \frac{e^{z_i}}{\sum_{j=1}^{K} e^{z_j}}
```

Lecture 12 emphasizes two properties: each output is between 0 and 1, and the outputs sum to 1, so they can be interpreted as probabilities.

With feature vector *x ∈ ℝ^d* and weight matrix *W ∈ ℝ^{K×d}*, the multiclass model is

```math
p = \text{softmax}(Wx)
```

Each row *w_k^T* computes the score for class *k*. This is just the natural multiclass extension of logistic regression.

The multiclass cross-entropy for one-hot label vector *y* and predicted probability vector *p* is

```math
\mathcal{L}(y, p) = -\sum_{i=1}^{K} y_i \log p_i
```

If the true class probability assigned by the model is low, the loss is large; if the model is certain and correct, the loss approaches 0. Lecture 16's example gives probabilities *[0.01, 0.04, 0.94]*; if class 2 is correct, the loss is *−log 0.04 = 4.64*, whereas if class 3 is correct, the loss is *−log 0.94 = 0.09*.

A subtle but important observation is that ordinary one-hot cross-entropy only depends on the probability assigned to the true class. If two models both give the true class probability 0.8, they get the same loss even if they distribute the remaining 0.2 very differently. Lecture 16 uses this to motivate **soft labels / label smoothing**, e.g.

```math
y_{\text{soft}}=\left[\frac{0.1}{K-1},\,\ldots,\,0.9,\,\ldots,\,\frac{0.1}{K-1}\right]
```

That idea shows up constantly in modern classification systems.

## 20. Information theory: entropy, KL, and cross-entropy

Lecture 16 introduces **entropy**, **KL divergence**, and **cross-entropy**, and then uses them to reinterpret logistic regression. The core relation emphasized in the slides is

```math
H(p, q) = D(p \| q) + H(p)
```

The lecture interprets *H(p)* as the number of bits needed to optimally compress a random variable with distribution *p*, *H(p, q)* as the number of bits spent if you use a coding scheme designed for *q*, and *D(p ‖ q)* as the extra wasted bits caused by mismatch.



The standard definitions are

```math
H(p) = -\sum_x p(x)\log p(x), \qquad D(p \| q) = \sum_x p(x)\log\frac{p(x)}{q(x)}, \qquad H(p,q) = -\sum_x p(x)\log q(x)
```

The lecture's examples emphasize that if *q* assigns zero probability to events that *p* can generate, KL divergence and cross-entropy can blow up to infinity. This is exactly why confident wrong predictions are punished so heavily by cross-entropy loss.

This completes the course's conceptual loop: earlier, MLE gave us the right objective for probabilistic models; now information theory explains that same objective as coding inefficiency. **Cross-entropy is both negative log-likelihood and excess coding cost.** That is why it becomes the default loss for logistic regression and deep learning.

The English-compression example at the end reinforces the same idea. If you naïvely treat 26 letters plus space as equally likely, you need *log₂ 27 ≈ 4.75* bits per character, but English is highly structured and therefore compressible. Better generative models imply better compression, which is the same principle behind language modeling.

## 21. Evaluating classifiers: thresholds, ROC, AUC, PR

Lectures 11 and 12 develop classifier evaluation beyond raw accuracy. For a thresholded classifier you track the confusion matrix counts: TP, TN, FP, FN. From those come

```math
\text{TPR} = \frac{\text{TP}}{\text{TP}+\text{FN}}, \quad \text{TNR} = \frac{\text{TN}}{\text{TN}+\text{FP}}, \quad \text{FPR} = 1-\text{TNR}, \quad \text{FNR} = 1-\text{TPR}
```

and also

```math
\text{Precision} = \frac{\text{TP}}{\text{TP}+\text{FP}}, \qquad \text{Recall} = \text{TPR}
```

These are the central rate definitions for modern classifier analysis.

An **ROC curve** is traced out by sweeping the decision threshold over classifier scores and plotting TPR against FPR. It summarizes performance across all possible thresholds rather than committing to just one operating point. AUC is a one-number summary of ROC quality; partial AUC is useful when you only care about a specific low-FPR regime.

ROC curves are useful partly because they are relatively insensitive to class balance. When class imbalance matters at test time, **precision–recall curves** are often more informative. The lectures also stress that ROC does **not** evaluate probability calibration; if calibrated uncertainty matters, likelihood-based or calibration-aware evaluation is more appropriate. This is important in medicine, active learning, and design problems where the numeric probability itself matters, not just the ranking.

Another deep connection appears here: although metrics like AUC may be what you ultimately care about, they are usually not used directly as training losses because they are non-differentiable or depend on global ranking over the whole test set, which does not mesh well with gradient-based mini-batch optimization.

## 22. Gradient descent: the optimization backbone

Lectures 13 and 15 turn to the optimization engine that makes modern ML work. The basic batch gradient descent update is

```math
w^{(\tau)} = w^{(\tau-1)} - \eta\,\nabla J\!\left(w^{(\tau-1)}\right)
```

with learning rate *η*, maximum iteration count, and a stopping rule. This is the generic fitting procedure whenever the objective is differentiable but not solvable in closed form.

To analyze convergence, the lectures approximate the error surface near a minimum by a quadratic Taylor expansion:

```math
\tilde{E}_{w^*}(w) = E(w^*) + \frac{1}{2}(w - w^*)^T H\,(w - w^*)
```

If *H u_i = λ_i u_i* and you express the error in eigencoordinates *α_i*, then each coordinate evolves as

```math
\alpha_i^{(\tau)} = (1 - \eta\lambda_i)^\tau\,\alpha_i^{(0)}
```

This makes the convergence condition transparent: each *|1 − η λ_i|* must be less than 1. Large curvature directions constrain the learning rate; poorly conditioned problems with very different eigenvalues converge slowly and can oscillate.

## 23. Why optimization is hard in practice

The lectures emphasize two characteristic failure modes: if *η* is too small, learning is painfully slow; if *η* is too large, updates oscillate or diverge, especially along steep directions. Conditioning matters: a flatter or more elongated bowl slows gradient descent because one scalar learning rate must work for all directions at once.

This connects back to earlier topics. Standardization helps optimization partly because it improves conditioning. Regularization can also improve conditioning, not just generalization. So optimization and generalization are not fully separate stories.

## 24. SGD, mini-batches, and epochs

Computing the full batch gradient costs *O(ND)* per step when there are *N* data points of dimension *D*. Lectures 13 and 15 contrast this with **SGD**, which uses one sample and costs *O(D)*, and **mini-batch SGD**, which uses a batch of size *B* and costs *O(BD)*. This is the practical tradeoff between gradient accuracy and computational cost.

In practice, you usually shuffle data and pass through it in batches. One full pass over the training set is an **epoch**. If *B = 1*, mini-batch SGD reduces to SGD; if *B = N*, it reduces to batch gradient descent. This vocabulary is basic but essential for understanding modern training loops.

## 25. Momentum, schedules, and adaptive methods

**Momentum** accelerates repeated progress directions and damps oscillations:

```math
\Delta w^{(\tau-1)} = -\eta\,\nabla J(w^{(\tau-1)}) + \mu\,\Delta w^{(\tau-2)}, \qquad w^{(\tau)} = w^{(\tau-1)} + \Delta w^{(\tau-1)}
```

Intuitively, if the gradient keeps pointing in roughly the same direction, momentum accumulates speed; if the sign alternates, momentum reduces the effective oscillation.

The lectures also describe **learning-rate schedules** such as linear decay, power-law decay, exponential decay, and cosine schedules. The main idea is simple: a larger early learning rate can speed progress, but later you often want smaller steps for stable convergence.

For **adaptive learning rates**, AdaGrad keeps a running sum of squared gradients for each coordinate, RMSProp replaces that with an exponentially weighted average, and Adam combines RMSProp-style second moments with momentum-style first moments plus bias correction. Adam is presented as the most widely used practical update among these.

## 26. The biggest concept-to-concept connections across the whole block

One major through-line is:

```math
\text{model assumptions} \Longrightarrow \text{probabilistic model} \Longrightarrow \text{likelihood} \Longrightarrow \text{loss function}
```

Gaussian residuals give squared loss for regression. Bernoulli/multinomial class outputs give cross-entropy for classification. Gaussian priors on weights give ridge penalties through MAP. The course is repeatedly showing that "loss functions" are often just consequences of probabilistic assumptions.

A second through-line is:

```math
\text{representation} + \text{model family} + \text{regularization} \Longrightarrow \text{inductive bias} \Longrightarrow \text{generalization behavior}
```

Features, basis expansions, linear vs. nonlinear families, LDA vs. QDA, ridge penalties, and validation-based hyperparameter tuning are all ways of choosing and controlling inductive bias.

A third through-line is:

```math
\text{evaluation metric} \neq \text{training loss in general}
```

You may train with likelihood or cross-entropy because it is differentiable and probabilistically principled, but evaluate with accuracy, ROC-AUC, PR-AUC, or cost-sensitive criteria depending on the application. This distinction is one of the most important practical lessons in the lectures.

A final through-line is that later lectures reinterpret earlier material at higher resolution. K-means becomes a limiting case of MoG; linear regression becomes MLE under Gaussian noise; ridge becomes MAP with a Gaussian prior; LDA yields logistic-form posteriors; cross-entropy becomes both negative log-likelihood and coding cost. That is the main mathematical storyline from Lecture 3 to Lecture 16.

## 27. Final ultra-compact formula list

The formulas worth memorizing from this block are:

```math
z = \frac{x - \mu}{\sigma}
```

(feature standardization),

```math
\hat{\theta}_{\text{MLE}} = \arg\max_\theta\, p(D \mid \theta)
```

(MLE),

```math
p(D \mid \theta) = \prod_i p(x_i \mid \theta)
```

(IID factorization),

```math
p(x \mid \mu, \Sigma) = \frac{1}{(2\pi)^{D/2}|\Sigma|^{1/2}} \exp\!\left(-\frac{1}{2}(x-\mu)^T \Sigma^{-1}(x-\mu)\right)
```

(multivariate Gaussian),

```math
p(x) = \sum_{k=1}^{K} \alpha_k\,\mathcal{N}(x \mid \mu_k, \Sigma_k)
```

(mixture of Gaussians),

```math
\hat{y} = w^T \Phi(x), \qquad p(y \mid x) = \mathcal{N}(y \mid w^T x,\, \sigma^2)
```

(linear regression),

```math
w^* = (X^T X)^{-1} X^T y
```

(full-rank least squares),

```math
\hat{w}_{\text{ridge}} = \arg\min_w \|t - \Phi w\|_2^2 + \lambda\|w\|_2^2
```

(ridge / MAP),

```math
p(y=1 \mid x) = \sigma(w^T x), \qquad \sigma(a) = \frac{1}{1+e^{-a}}
```

(binary logistic regression),

```math
L(w) = \prod_i \mu_i^{y_i}(1-\mu_i)^{1-y_i}
```

(binary likelihood),

```math
\text{softmax}(z)_i = \frac{e^{z_i}}{\sum_j e^{z_j}}
```

(multiclass logistic regression),

```math
\mathcal{L}_{\text{CE}}(y,p) = -\sum_i y_i \log p_i
```

(cross-entropy),

```math
H(p,q) = H(p) + D(p \| q)
```

(information-theoretic link),

```math
w^{(\tau)} = w^{(\tau-1)} - \eta\,\nabla J(w^{(\tau-1)})
```

(batch gradient descent),

```math
\Delta w^{(\tau-1)} = -\eta\,\nabla J(w^{(\tau-1)}) + \mu\,\Delta w^{(\tau-2)}
```

(momentum).



wilson ← brandon

## NOTES

- k-means
    - always converges
    - does not lead to an global optimum
    - will find a unique final solution
    - needs to be normalized first, before computing due to different axis distances
    - increase K, decrease loss function → distance between centroids and points becomes less so loss function becomes less
    - increase K, decreases bias → reduces model bias, since the model will less likely to underfit
    - increase K, increases variances → more flexible, but will output more sensitive to small changes in data
        - high model risk is because of high variance

![Screenshot 2026-03-17 at 5.51.30 PM.png](%5BCS189%5D%20Lectures%20+%20Notes.assets/Screenshot%202026-03-17%20at%205.51.30%E2%80%AFPM%20(2).png)

- GMM/MoG
    - K-Means vs MoG
        - K-Means is absolute {0, 1}
        - MoG is a range [0, 1]
            - sum components of K to 1
            - π ← mixing coefficient, more common in Gaussian
- logistic regression z-score for sigmoid function

![Screenshot 2026-03-17 at 4.19.05 PM.png](%5BCS189%5D%20Lectures%20+%20Notes.assets/Screenshot%202026-03-17%20at%204.19.05%E2%80%AFPM%20(2).png)

- GMM

![Image.png](%5BCS189%5D%20Lectures%20+%20Notes.assets/Image%20(7).png)

- Bayes Rule

![Screenshot 2026-03-17 at 4.20.20 PM.png](%5BCS189%5D%20Lectures%20+%20Notes.assets/Screenshot%202026-03-17%20at%204.20.20%E2%80%AFPM%20(2).png)

# MIDTERM REVIEW RECORDING

1. K-Means
2. MLE
- Likelihood (iid) → 

![Screenshot 2026-03-17 at 2.17.19 PM.png](%5BCS189%5D%20Lectures%20+%20Notes.assets/Screenshot%202026-03-17%20at%202.17.19%E2%80%AFPM%20(2).png)

3. MAP
4. Mixture of Gaussians
5. Linear Regression & Regularization

![Screenshot 2026-03-17 at 2.36.48 PM.png](%5BCS189%5D%20Lectures%20+%20Notes.assets/Screenshot%202026-03-17%20at%202.36.48%E2%80%AFPM%20(2).png)

![Screenshot 2026-03-17 at 2.51.37 PM.png](%5BCS189%5D%20Lectures%20+%20Notes.assets/Screenshot%202026-03-17%20at%202.51.37%E2%80%AFPM%20(2).png)

6. Generative Classification

# FINAL REVIEW II

This guide covers all 27 lectures from CS189. Use the section headers to navigate. Key formulas are highlighted throughout.

---

# PART 1 — ML Foundations (Lectures 1–3)

## 1.1 The ML Pipeline

Every ML problem follows the same four-step lifecycle:

1. **Learning Problem** — What do I want to predict? What data do I have? How do I measure success?
2. **Model Design** — Choose a model family and features (representation + inductive bias).
3. **Optimization** — Define a loss function and choose an optimization method.
4. **Predict & Evaluate** — Evaluate on held-out data using the right metric.

## 1.2 Types of Learning

- **Supervised Learning** — Labeled pairs (x, y). Two subtypes:
    - **Classification** — y is discrete (spam vs. not spam, image labeling)
    - **Regression** — y is continuous (stock price, temperature)
- **Unsupervised Learning** — No labels, only inputs x. Includes clustering, dimensionality reduction, representation learning, density estimation, generative modeling.
- **Reinforcement Learning** — Agent learns via reward signals over multi-step action sequences.

## 1.3 Generalization & Overfitting

**Generalization** = performing well on new, unseen data drawn from the same distribution.

- **Underfitting** — model too simple; high bias, low variance
- **Overfitting** — model too complex; low bias, high variance
- **Regularization** — adding constraints/penalties to the learning process to improve generalization

Data splitting strategy:

- **Train set** — used to fit the model
- **Validation set** — used to tune hyperparameters (λ, model complexity)
- **Test set** — used once for final evaluation; never used to make modeling decisions
- **K-Fold Cross-Validation** — split data into K folds; rotate which fold is the validation set

## 1.4 Feature Engineering

- **One-Hot Encoding** — converts categorical features into binary indicator columns
- **Log Transform** — used for heavily skewed features (click counts, prices)
- **Standardization (Z-score)** — zero mean, unit variance. Use training-set μ and σ at test time too.

```math
z = \frac{x - \mu}{\sigma}
```

- **Bag-of-Words** — classic text encoding: each word in vocabulary is a feature column
- **Image Encoding** — flatten tensor (worst), hand-craft features, or learn deep embeddings (best)

## 1.5 Classifier Evaluation

- **Accuracy** = # correct / total — misleading with class imbalance
- **Type I Error** — False Positive (FP)
- **Type II Error** — False Negative / Missed Detection (FN)
- **TPR (Recall/Sensitivity)** = TP / (TP + FN)
- **FPR** = FP / (FP + TN)
- **Precision** = TP / (TP + FP)
- **ROC Curve** — plot TPR vs. FPR as threshold sweeps; AUC summarizes performance
- **PR Curve** — Precision vs. Recall; better than ROC when classes are highly imbalanced

> ⚠️ Key distinction: ROC does NOT evaluate probability calibration. If you need well-calibrated probabilities (medicine, active learning), use likelihood-based evaluation.

---

# PART 2 — Probability & MLE (Lectures 4–6)

## 2.1 Probability Basics

- **Frequentist** — probability as long-run frequency of repeatable events
- **Bayesian** — probability as a degree of belief/uncertainty

**Joint, Marginal, Conditional:**

```math
p(X=x_i) = \sum_{j} p(X=x_i, Y=y_j)  \quad \text{(marginalization / sum rule)}
```

```math
p(Y=y_j \mid X=x_i) = \frac{p(X=x_i,\, Y=y_j)}{p(X=x_i)}  \quad \text{(conditional probability)}
```

```math
p(X, Y) = p(Y \mid X)\,p(X)  \quad \text{(product rule / chain rule)}
```

**Independence:** X ⊥ Y iff p(X, Y) = p(X) p(Y), which means p(Y | X) = p(Y).

**IID Data:**

```math
p(x_1,\dots,x_N) = \prod_{n=1}^{N} p(X=x_n)
```

> ⚠️ ML almost always assumes IID data, even though this is often not strictly true in practice.

## 2.2 Common Distributions

| **Distribution**      | **Type**         | **Use Case**                                     |
| --------------------- | ---------------- | ------------------------------------------------ |
| Bernoulli             | Discrete         | Single biased coin flip                          |
| Binomial              | Discrete         | n coin flips, count heads                        |
| Poisson               | Discrete         | Count of rare events in fixed time               |
| Uniform               | Continuous       | Equal probability over [a, b]                    |
| Gaussian (Normal)     | Continuous       | Default noise model; residuals in regression     |
| Multinomial           | Discrete multi   | Multiple categories with different probabilities |
| Multivariate Gaussian | Continuous multi | Correlated continuous features                   |

## 2.3 Bayes' Theorem

```math
p(A \mid B) = \frac{p(B \mid A)\,p(A)}{p(B)}
```

- **Prior** — p(A): belief before observing data
- **Likelihood** — p(B | A): how probable is the data given the hypothesis
- **Posterior** — p(A | B): updated belief after observing data

> 🔑 Base-rate effect: Even a 99% accurate detector will mostly produce false positives if the event is extremely rare. (Wake-word example: p(wake word spoken | detector fires) ≈ 9% when the event has prior probability 0.0001.)

## 2.4 Maximum Likelihood Estimation (MLE)

Find the parameter θ that makes the observed data most probable:

```math
\hat{\theta}_{\text{MLE}} = \arg\max_{\theta}\; p(D \mid \theta) = \arg\max_{\theta} \log p(D \mid \theta)
```

Under IID assumption, log-likelihood decomposes as a sum:

```math
\log p(D \mid \theta) = \sum_{i=1}^{N} \log p(x_i \mid \theta)
```

**MLE for Multinomial:**

```math
\hat{\theta}_k = \frac{n_k}{N}
```

**Properties of MLE:** Consistent (converges to true value with more data), statistically efficient, invariant to reparameterization.

## 2.5 Multivariate Gaussian

```math
p(x \mid \mu, \Sigma) = \frac{1}{(2\pi)^{D/2}|\Sigma|^{1/2}} \exp\!\left(-\frac{1}{2}(x-\mu)^T \Sigma^{-1}(x-\mu)\right)
```

- Mean vector μ ∈ ℝ^D, Covariance matrix Σ (must be positive semidefinite)
- Σ⁻¹ is the **Precision Matrix**
- Covariance captures orientation and dependence between dimensions

**Key identities:**

```math
V(X) = E[X^2] - \mu^2, \quad \text{COV}(X,Y) = E[XY] - E[X]E[Y]
```

```math
\text{CORR}(X,Y) = \frac{\text{COV}(X,Y)}{\sqrt{V(X)\,V(Y)}}
```

## 2.6 Mixture of Gaussians (MoG)

A K-component mixture model:

```math
p(x \mid \theta) = \sum_{k=1}^{K} \alpha_k\, \mathcal{N}(x \mid \mu_k, \Sigma_k), \quad \sum_{k=1}^{K} \alpha_k = 1
```

- α_k = mixing weights (π in some notation)
- Hidden variable z_i indicates which component generated x_i
- To get p(x_i): **marginalize out z_i** (sum over all components)
- MoG is a density estimator AND a generative model
- In the zero-noise limit, MoG → K-means

| **Property**    | **K-Means**         | **MoG / GMM**          |
| --------------- | ------------------- | ---------------------- |
| Assignment type | Hard {0, 1}         | Soft [0, 1]            |
| Probabilistic   | No                  | Yes                    |
| Cluster shape   | Spherical/isotropic | Arbitrary (elliptical) |
| Parameters      | Centroids c_k       | μ_k, Σ_k, α_k          |

---

# PART 3 — Clustering: K-Means (Lecture 4)

## 3.1 K-Means (Lloyd's Algorithm)

**Objective:** Minimize within-cluster sum of squared distances:

```math
\min_{C, c} \sum_{k=1}^{K} \sum_{x \in C_k} \|x - c_k\|^2
```

**Algorithm:**

1. Initialize K centroids (randomly pick K data points)
2. Assign each point to nearest centroid: z_i = argmin_k ‖x_i − c_k‖²
3. Recompute each centroid as the mean of assigned points: ĉ_k = (1/N_k) Σ_{x∈C_k} x
4. Repeat steps 2–3 until convergence

**Key facts about K-means:**

- Always converges (each step reduces or maintains objective)
- Converges to a **local minimum**, NOT necessarily global optimum
- Requires normalization before running (different axis distances matter)
- Increasing K → decreases loss, decreases bias, increases variance
- Weaknesses: non-probabilistic, hard assignments, assumes roughly equal cluster sizes

---

# PART 4 — Linear Regression (Lectures 7–10)

## 4.1 The Model

After optional basis expansion Φ(x):

```math
\hat{y} = w^T \Phi(x)
```

Probabilistic form (Gaussian noise assumption):

```math
p(y \mid x, w, \sigma^2) = \mathcal{N}(y \mid w^T x,\; \sigma^2) \quad \Leftrightarrow \quad Y = w^T x + \varepsilon,\; \varepsilon \sim \mathcal{N}(0, \sigma^2)
```

> 🔑 Gaussian noise → MLE = Least Squares. Minimizing squared error IS maximizing the likelihood.

## 4.2 Closed-Form Solution

Minimize squared error; when X has full rank:

```math
w^* = (X^T X)^{-1} X^T y
```

MLE for noise variance:

```math
\hat{\sigma}^2 = \frac{1}{N} \sum_i (y_i - w^T x_i)^2
```

When X^TX is singular → use **Moore-Penrose Pseudoinverse** (via SVD); returns minimum-ℓ₂-norm solution.

## 4.3 Geometric View

- **Span (column space)** — set of all linear combinations of feature columns
- Goal: find ŷ in span(X) closest to observed y (orthogonal projection)
- Prediction ŷ = Xw is always in span(X), even if y is not

## 4.4 Regularization

**Ridge Regression (L2):**

```math
\hat{w}_{\text{ridge}} = \arg\min_w \|y - Xw\|_2^2 + \lambda \|w\|_2^2 = (X^T X + \lambda I)^{-1} X^T y
```

- Differentiable; shrinks coefficients toward zero
- More sensitive to outliers (squares large errors)
- **Bayesian interpretation**: Ridge = MAP with Gaussian prior w ~ N(0, τ²I)

**Lasso (L1):**

```math
\hat{w}_{\text{lasso}} = \arg\min_w \|y - Xw\|_2^2 + \lambda \|w\|_1
```

- Non-differentiable; drives some coefficients exactly to zero (sparse solution)
- Less sensitive to outliers; performs implicit feature selection

**Elastic Net:** Combines L1 + L2 — shrinkage (ridge) plus sparsity (lasso). Best when features are correlated.

| **Method**    | **Penalty** | **Coefficients**   | **Outliers**   |
| ------------- | ----------- | ------------------ | -------------- |
| Least Squares | None        | Unrestricted       | Very sensitive |
| Ridge (L2)    | λ‖w‖₂²      | Shrink toward 0    | Sensitive      |
| Lasso (L1)    | λ‖w‖₁       | Exactly 0 (sparse) | Less sensitive |
| Elastic Net   | L1 + L2     | Sparse + shrunk    | Moderate       |

## 4.5 MLE vs. MAP

- **MLE** — uses only the likelihood: θ̂ = argmax p(D | θ)
- **MAP** — uses likelihood + prior via Bayes rule:

```math
p(\theta \mid D) \propto p(D \mid \theta)\, p(\theta)
```

> 🔑 The big connection: Least Squares = MLE under Gaussian noise. Ridge = MAP under Gaussian noise + Gaussian prior on weights.

## 4.6 Bias-Variance Trade-off

```math
\mathbb{E}[(t - f_w(x))^2] = \text{noise} + \text{bias}^2 + \text{model variance}
```

- **Bias** — expected deviation between predicted and true value (underfitting)
- **Variance** — sensitivity of predictions to different training sets (overfitting)
- Increasing λ → more bias, less variance. Decreasing λ → less bias, more variance.
- More data allows more complex models (shifts the sweet spot)
- **Double descent**: test error can decrease again after the interpolation threshold with very overparameterized models

---

# PART 5 — Classification (Lectures 11–12, 16)

## 5.1 Generative vs. Discriminative

| **Property**      | **Generative**                                  | **Discriminative**                   |
| ----------------- | ----------------------------------------------- | ------------------------------------ |
| Models            | p(x, y) = p(x\|y) p(y)                           | p(y\|x) directly                      |
| Examples          | GDA, Naive Bayes, MoG                           | Logistic Regression                  |
| Decision boundary | Derived via Bayes rule                          | Learned directly                     |
| Strength          | Works well with less data; can generate samples | Often more accurate with enough data |

A generative model implies a discriminative model (e.g., LDA → logistic form). The converse is NOT true.

## 5.2 Gaussian Discriminant Analysis (GDA)

Model class-conditionals as Gaussians: p(X, y) = p(X | y) p(y)

- **LDA** (Linear Discriminant Analysis) — all classes share the same covariance Σ₁ = Σ₂ = Σ → *linear* decision boundary
- **QDA** (Quadratic Discriminant Analysis) — each class has its own covariance Σ_k → *quadratic* decision boundary (more flexible, more parameters)
- LDA posterior has logistic form: p(Y=a | X) = σ(w^T X). Every LDA model IS a logistic model, but not vice versa.

## 5.3 Logistic Regression

**Binary logistic regression:**

```math
p(y=1 \mid x) = \sigma(w^T x), \quad \sigma(a) = \frac{1}{1+e^{-a}}
```

Key sigmoid identities:

```math
1 - \sigma(a) = \sigma(-a), \quad \frac{d}{da}\sigma(a) = \sigma(a)(1-\sigma(a)), \quad \text{logit}(p) = \log\frac{p}{1-p}
```

**Multiclass logistic regression (Softmax):**

```math
\text{softmax}(z)_k = \frac{e^{z_k}}{\sum_{j=1}^{K} e^{z_j}}, \quad p = \text{softmax}(Wx)
```

- Each output ∈ (0, 1); all outputs sum to 1 → interpretable as probabilities
- Hardmax: outputs [0, 0, 1] (argmax); Softmax: outputs a full probability distribution

## 5.4 Cross-Entropy Loss — the "Why"

Binary log-likelihood for labels y_i ∈ {0, 1}:

```math
L(w) = \prod_{i=1}^{n} \mu_i^{y_i}(1-\mu_i)^{1-y_i}, \quad \mu_i = \sigma(w^T x_i)
```

Negative log-likelihood = **cross-entropy loss**:

```math
-\log L(w) = -\sum_i \bigl(y_i \log \mu_i + (1-y_i)\log(1-\mu_i)\bigr)
```

Multiclass cross-entropy:

```math
\mathcal{L}(y, p) = -\sum_{k=1}^{K} y_k \log p_k
```

> 🔑 Cross-entropy is both the negative log-likelihood AND the excess coding cost (information theory). This is why it's the default loss for classification.

## 5.5 Entropy, KL Divergence & Cross-Entropy

```math
H(p) = -\sum_x p(x)\log p(x) \quad \text{(entropy)}
```

```math
D(p \| q) = \sum_x p(x)\log\frac{p(x)}{q(x)} \quad \text{(KL divergence: extra bits from mismatch)}
```

```math
H(p, q) = H(p) + D(p \| q) = -\sum_x p(x)\log q(x) \quad \text{(cross-entropy)}
```

- KL divergence is NOT symmetric: D(p‖q) ≠ D(q‖p)
- If q assigns zero probability to events that p generates → KL and cross-entropy blow up to ∞
- Minimizing cross-entropy = minimizing KL divergence (H(p) is fixed given data)

---

# PART 6 — Optimization (Lectures 13, 15)

## 6.1 Gradient Descent

```math
w^{(\tau)} = w^{(\tau-1)} - \eta\,\nabla J(w^{(\tau-1)})
```

- η = learning rate; ∇J = gradient of the loss
- If η too small → very slow convergence. If η too large → oscillates or diverges.
- Convergence condition: |1 − η λ_i| < 1 for all eigenvalues λ_i of the Hessian

## 6.2 Variants

| **Method**     | **Batch Size** | **Cost/Step** |
| -------------- | -------------- | ------------- |
| Batch GD       | All N samples  | O(ND)         |
| SGD            | 1 sample       | O(D)          |
| Mini-batch SGD | B samples      | O(BD)         |

One full pass over training data = 1 **epoch**.

## 6.3 Momentum

```math
\Delta w^{(\tau)} = -\eta\,\nabla J(w^{(\tau)}) + \mu\,\Delta w^{(\tau-1)}, \quad w^{(\tau+1)} = w^{(\tau)} + \Delta w^{(\tau)}
```

Accumulates speed in consistent gradient directions; damps oscillations.

## 6.4 Adaptive Methods

- **AdaGrad** — running sum of squared gradients per coordinate; learning rate shrinks over time
- **RMSProp** — exponentially weighted moving average of squared gradients (fixes AdaGrad's shrinking issue)
- **Adam** = RMSProp (2nd moment) + Momentum (1st moment) + bias correction → most widely used in practice

---

# PART 7 — Neural Networks (Lectures 17–18)

## 7.1 Why Neural Networks?

- Real data lies on a low-dimensional **manifold** embedded in high-dimensional space
- Neural networks are **data-dependent basis functions** — they learn useful features from the data (representation learning)
- Traditional fixed bases (polynomial) explode with dimensionality; NNs adapt to the data

## 7.2 A Single Neuron

```math
z = w^T x + b \quad \text{(pre-activation)}, \quad y = f(z) \quad \text{(output)}
```

Without a nonlinear activation f, stacking layers gives no additional expressive power — collapses to one linear model.

## 7.3 Activation Functions

| **Name**   | **Formula**           | **Notes**                                                              |
| ---------- | --------------------- | ---------------------------------------------------------------------- |
| Sigmoid    | σ(a) = 1/(1+e^{−a})   | Squashes to (0,1); saturates → vanishing gradients                     |
| Tanh       | tanh(a)               | Squashes to (−1,1); also saturates                                     |
| ReLU       | max(0, a)             | Most popular; does not saturate for a>0; "dead neuron" problem for a<0 |
| Leaky ReLU | max(0,a) + α·min(0,a) | Fixes dead neuron; small slope for a<0                                 |
| Softplus   | ln(1 + e^a)           | Smooth approximation of ReLU                                           |

## 7.4 Feed-Forward Neural Networks

Forward pass for layer l:

```math
z^{(l)} = h^{(l)}(W^{(l)} z^{(l-1)}), \quad z^{(0)} = x
```

- Hidden layers create learned intermediate features
- A deep network without nonlinearity is still linear end-to-end
- **XOR example**: single linear neuron cannot solve XOR (not linearly separable); one hidden ReLU layer can

## 7.5 Universal Approximation Theorem

A neural network with **one hidden layer** can approximate any continuous function on a bounded domain, given enough hidden units.

- Says: "expressive enough" — NOT that training will find the right weights
- Does NOT specify how many units are needed
- **Depth can be exponentially more efficient than width**

## 7.6 Backpropagation

Algorithm for computing gradients via the chain rule:

1. **Forward Pass** — compute predictions and loss layer by layer
2. **Backward Pass** — propagate error signals from output back to each weight using the chain rule
3. **Update** — apply gradient descent step

In PyTorch: define forward(); call loss.backward() to auto-compute all gradients (autograd).

---

# PART 8 — Convolutional Neural Networks (Lectures 19–20)

## 8.1 CNN Architecture

1. **Convolutional Layer** — applies learned filters (kernels) across all positions via **shared weights** to detect local patterns (edges, textures)
2. **Non-Linear Activation** — typically ReLU applied to feature maps
3. **Pooling Layer** — downsamples feature maps:
    - **Max Pooling** — selects max in each region; gradient is 0 for non-max values
    - **Average Pooling** — averages values in each region
1. **Flatten** — convert feature maps to a vector
2. **Fully Connected Layers** — standard dense layers for classification/regression
3. **Output Head** — softmax for multi-class classification
4. **Backpropagation** — shared weight gradients are accumulated across all positions

## 8.2 Key Properties

- 1D CNNs for sequences; 2D CNNs for images
- Pooling provides local translation invariance and increases the receptive field of deeper neurons
- Feature map = output of a convolutional layer

---

# PART 9 — Transformers & Attention (Lectures 21–22)

## 9.1 Sequence Modeling Evolution

- **RNNs** — process sequences iteratively; fixed-length bottleneck limits long-range dependencies
- **Attention** — allows model to focus on relevant parts of the sequence for each output step
- **Transformers** — replace recurrence entirely with attention; enables full parallelism

## 9.2 Attention Mechanism

Content-based attention uses **Queries (Q)**, **Keys (K)**, and **Values (V)**:

- **Query** — what the model is currently looking for
- **Key** — what each token/position "advertises" about itself
- **Value** — what each token/position actually contributes

Process: compute inner products Q·K^T → softmax → weighted sum of V

| **Attention Type**            | **Description**                                                          |
| ----------------------------- | ------------------------------------------------------------------------ |
| Soft Attention                | Differentiable; weighted average over all positions                      |
| Hard Attention                | Samples one position; requires REINFORCE to train (not differentiable)   |
| Self-Attention                | Q, K, V all from same sequence; every token attends to every other token |
| Multi-Head Attention          | Multiple parallel attention operations; concatenated and projected       |
| Masked Multi-Head Attention   | Used in decoder; prevents attending to future positions                  |
| Grouped-Query Attention (GQA) | Reuses K, V across multiple Q heads; more efficient; used in modern LLMs |

## 9.3 Why Separate Q and K?

Asymmetric relationships: "bank" may query "river" for context, but "river" does not need to query "bank". Separate weight matrices W^(q) and W^(k) allow this asymmetry.

## 9.4 Positional Encoding

Transformers have no inherent notion of order. **Positional encodings** are added to token embeddings to inject position information (required for both text and image recognition).

---

# PART 10 — Large Language Models (Lecture 23)

## 10.1 LLM Training Pipeline

**Pre-training:**

- Objective: **Causal language modeling** — predict the next token given prior context
- Data: massive unlabeled corpora (Common Crawl, Wikipedia, books, Reddit)
- **Auto-regressive decoding** — predict next word from previous words, iteratively
- **Masked Attention** — decoder only sees past tokens, never future ones

**Post-training (fine-tuning):**

- **SFT (Supervised Fine-Tuning)** — train on task-specific data (e.g., chat logs) with small LR to avoid catastrophic forgetting
- **RLHF** — Reinforcement Learning from Human Feedback; align model with human preferences using rankings
- **DPO** — Direct Preference Optimization; directly optimize for preferences without a separate reward model
- **LoRA** — Low-Rank Adaptation; efficient fine-tuning by learning a low-rank perturbation instead of updating all weights
- **Synthetic Data Augmentation** — use one LLM to generate data for fine-tuning another

| **Feature** | **Pre-training**                       | **Post-training**                                  |
| ----------- | -------------------------------------- | -------------------------------------------------- |
| Goal        | Learn broad patterns from massive data | Align behavior with human instructions/preferences |
| Data        | Massive unlabeled corpora              | Chat logs, human preference rankings               |
| Method      | Causal language modeling (MLE)         | SFT + RLHF / DPO                                   |
| Outcome     | Good at completing text; not a chatbot | Useful aligned system (like ChatGPT)               |

---

# PART 11 — Self-Supervised & Transfer Learning (Lecture 24)

## 11.1 Self-Supervised Learning

Train on tasks where labels are derived from the data itself — no human annotation needed.

| **Type**       | **Approach**                      | **Examples**                                                  |
| -------------- | --------------------------------- | ------------------------------------------------------------- |
| Generative     | Predict/reconstruct part of input | Autoencoders, colorization, inpainting, super-resolution      |
| Discriminative | Predict property of the input     | Rotation prediction, jigsaw, contrastive learning, clustering |
| Multimodal     | Align across modalities           | CLIP (image + text), video + sound, 3D                        |

- **CLIP** — Contrastive Language-Image Pre-Training; enables zero-shot classification of new datasets
- **Contrastive Learning** — learn embeddings where similar pairs are close and dissimilar pairs are far apart

## 11.2 Transfer Learning

Reuse a pretrained model as a starting point for a new task. Lower layers learn general features (edges, textures); higher layers learn task-specific features.

---

# PART 12 — Agents & LLMs in the Wild (Lectures 25–27)

## 12.1 AI Agents

- **LLMs generate responses**; **agents execute actions** (search, run code, call APIs, interact with environments)
- Agent loop: observe → reason (LLM) → act → observe new state → repeat

## 12.2 AlphaFold (Lecture 25)

- ML model for **protein structure prediction** — given an amino acid sequence, predict 3D structure
- Landmark application of deep learning to structural biology

---

# MASTER FORMULA SHEET

## Probability & Estimation

```math
p(A \mid B) = \frac{p(B \mid A)\,p(A)}{p(B)} \quad \text{(Bayes' Theorem)}
```

```math
p(D \mid \theta) = \prod_{i=1}^{N} p(x_i \mid \theta) \quad \text{(IID likelihood)}
```

```math
p(x \mid \mu, \Sigma) = \frac{1}{(2\pi)^{D/2}|\Sigma|^{1/2}} \exp\!\left(-\tfrac{1}{2}(x-\mu)^T \Sigma^{-1}(x-\mu)\right) \quad \text{(MVG)}
```

```math
\hat{\theta}_{\text{MLE}} = \arg\max_\theta \log p(D \mid \theta) \quad \text{(MLE)}
```

```math
\hat{\theta}_{\text{MAP}} = \arg\max_\theta [\log p(D \mid \theta) + \log p(\theta)] \quad \text{(MAP)}
```

```math
z = \frac{x - \mu}{\sigma} \quad \text{(feature standardization)}
```

## Linear Regression

```math
w^* = (X^T X)^{-1} X^T y \quad \text{(OLS closed form)}
```

```math
\hat{w}_{\text{ridge}} = (X^T X + \lambda I)^{-1} X^T y \quad \text{(Ridge / L2)}
```

```math
\mathbb{E}[(t - f(x))^2] = \text{noise} + \text{bias}^2 + \text{variance} \quad \text{(bias-variance decomposition)}
```

## Classification

```math
p(y=1 \mid x) = \sigma(w^T x), \quad \sigma(a) = \frac{1}{1+e^{-a}} \quad \text{(logistic regression)}
```

```math
\text{softmax}(z)_k = \frac{e^{z_k}}{\sum_j e^{z_j}} \quad \text{(multiclass)}
```

```math
\mathcal{L}_{\text{CE}}(y, p) = -\sum_k y_k \log p_k \quad \text{(cross-entropy)}
```

## Information Theory

```math
H(p) = -\sum_x p(x)\log p(x), \quad D(p \| q) = \sum_x p(x)\log\frac{p(x)}{q(x)}, \quad H(p,q) = H(p) + D(p\|q)
```

## Optimization

```math
w^{(\tau)} = w^{(\tau-1)} - \eta\,\nabla J(w^{(\tau-1)}) \quad \text{(gradient descent)}
```

```math
\Delta w^{(\tau)} = -\eta\,\nabla J(w^{(\tau)}) + \mu\,\Delta w^{(\tau-1)} \quad \text{(momentum)}
```

## Neural Networks

```math
z^{(l)} = h^{(l)}(W^{(l)} z^{(l-1)}), \quad z^{(0)} = x \quad \text{(forward pass)}
```

---

# KEY CONCEPTUAL CONNECTIONS

> **Model assumptions → probabilistic model → likelihood → loss function**

- Gaussian noise on residuals → squared loss (least squares)
- Bernoulli/multinomial outputs → cross-entropy loss
- Gaussian prior on weights → L2 (ridge) regularization via MAP

> **Representation + model family + regularization → inductive bias → generalization**

- Feature engineering encodes domain knowledge as inductive bias
- Model complexity controls the bias-variance trade-off
- Regularization (λ) is chosen via validation, NEVER via test set

> **Evaluation metric ≠ training loss (in general)**

- Train with cross-entropy; evaluate with accuracy, AUC, F1, or domain-specific cost
- AUC is not differentiable → cannot use directly as training loss

> **The course arc: K-means → MoG → GDA → Logistic Regression → NNs → Transformers → LLMs**

- K-means is a limiting case of MoG (hard assignments, equal isotropic covariance)
- LDA (generative) produces logistic-form posteriors (discriminative)
- Neural networks generalize logistic regression with learned nonlinear features
- Transformers are NNs where self-attention replaces fixed-kernel feature maps
- LLM pretraining = MLE over next-token prediction at massive scale

# FINAL REVIEW SHEET

### **Key Differences**

| **Feature**          | **Regularization**                                                        | **Normalization (e.g., BatchNorm)**                                              |
| -------------------- | ------------------------------------------------------------------------- | -------------------------------------------------------------------------------- |
| **Primary Goal**     | Prevents **overfitting** by biasing the model toward simpler solutions.   | **Stabilizes and accelerates** training by controlling activation distributions. |
| **Mechanism**        | Adds a penalty term (like the L2 norm of weights) to the loss function.   | Adjusts layer inputs using mini-batch mean and variance during training.         |
| **Hypothesis Space** | **Constrains** the hypothesis space to reduce effective model complexity. | **Smooths** the optimization landscape to improve gradient flow.                 |
| **Implementation**   | Weight decay (L2), Dropout, or Early Stopping.                            | Batch Normalization, typically applied after linear layers.                      |

### **Detailed Descriptions**

- **Regularization**
    - **L2 Regularization (Weight Decay)**: Minimizes the L2 norm of the weights alongside the standard loss. This adds a term $\lambda W$ to the gradients, penalizing large weights.
    - **Dropout**: Randomly zeros out activations during training to prevent neurons from co-adapting, forcing the network to rely on redundant representations.
    - **Capacity Control**: Restricts the model's degrees of freedom by using smaller networks or stopping training early before it fits high-frequency noise.
- **Normalization (BatchNorm)**
    - **Training Dynamics**: During training, it uses the mean and variance of the current mini-batch to normalize activations. It also updates running estimates of these statistics for later use.
    - **Testing/Inference**: It switches to using stored running (population) statistics, ensuring the output does not depend on the current batch.
    - **Learnable Parameters**: After normalization, it applies learnable parameters $\gamma$ (scale) and $\beta$ (shift) to allow the network to restore representation power if needed.