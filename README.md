# Do Quick Recipes Get Better Ratings than Long Recipes?
Name: Ruhan Karthik


This is my culminating project for DSC 80 at UCSD

## Introduction

This project uses two datasets of recipes and reviews posted on Food.com. The first contains 83,782 recipes, with one row per recipe. It records the recipe's name, how long it takes, its ingredients, its steps, its nutrition information, and the date it was posted. The second contains 731,927 reviews, with one row per review. Each review records which recipe it is for, the date, and the star rating the user gave (from 1 to 5). I merged the two so that every recipe has an average rating, which gives one row per recipe, and that is the dataset I analyzed.

**The question this project is centered around: What is the relationship between the cooking time and the average rating of recipes?** In particular, do quick recipes (30 minutes or less) receive higher ratings than long recipes (longer than 30 minutes)?

**Why this matters.** When you're deciding what to cook tonight, you're usually trading time against how good you expect the result to be, and a recipe's star rating is one of the main signals you have. This project asks whether that trade-off shows up in the ratings: do the recipes that take longer to make earn better scores, or do quick recipes hold their own? The answer matters to home cooks deciding what is worth the effort, and to recipe sites deciding what to recommend. The data is large and real, with ratings that pile up at the top of the scale and many recipes that have few or no ratings, which makes the question harder than it looks. In this data, quick recipes are rated slightly higher on average than long ones, so the trade-off doesn't show up in the ratings, though the difference is small and other differences between quick and long recipes may play a part.

**The relevant columns**:

| Column | Description |
|:--|:--|
| `minutes` | Time to prepare the recipe, in minutes. It can include waiting time, such as chilling or marinating, so a few recipes take days |
| `avg_rating` | The average of the 1 to 5 star ratings a recipe received (missing if it has no ratings). I created this column by averaging each recipe's reviews |
| `n_steps` | Number of steps in the recipe |
| `n_ingredients` | Number of ingredients in the recipe |
| `calories`, `total_fat`, `sugar`, `sodium`, `protein`, `saturated_fat`, `carbs` | Nutrition information, which I split out of the original `nutrition` column. `calories` is a raw amount, and the others are percent of daily value |
| `submitted` | The date the recipe was posted (I use its year in the prediction model) |
| `rating` (reviews file) | The star rating from one review. A 0 means the reviewer gave no rating, so I treated it as missing |

## Data Cleaning and Exploratory Data Analysis

### Cleaning and Merging

Here are my cleaning steps:

1. **Merged the two files.** I left-merged the recipes with the reviews on the recipe id, so every recipe carries its reviews. A left merge keeps recipes that no one reviewed, which matters because the missing ratings are studied later in this project.
2. **Replaced ratings of 0 with `NaN`.** Food.com ratings run from 1 to 5 stars, so a 0 means a reviewer left a review without a star rating. Keeping the zeros would drag recipe averages down.
3. **Averaged the ratings for each recipe.** The unit of analysis is a recipe, so I took the mean of each recipe's ratings to create `avg_rating`. This keeps a recipe with hundreds of reviews from counting more than one with a few. Of the 83,782 recipes, 2,609 (about 3%) have no real rating and so have a missing `avg_rating`.
4. **Split the `nutrition` column into seven numeric columns** (`calories`, `total_fat`, `sugar`, `sodium`, `protein`, `saturated_fat`, `carbs`). The original was a single text string like `[138.4, 10.0, 50.0, ...]`, which can't be summarized or used in a model.
5. **Converted `tags` and `ingredients` from text into lists, and `submitted` into a date**, so I can count items and pull out the year a recipe was posted.
6. **Created `time_group`**, which labels a recipe "short" if it takes 30 minutes or less and "long" otherwise. The cutoff is close to the median cooking time (35 minutes), so the two groups are similar in size (37,312 short and 46,470 long).
7. **Kept the very long recipes.** The `minutes` column includes waiting time such as curing or fermenting, and I checked that the longest recipes really do take days or weeks, so I treated them as real. This means the cooking-time distribution has a long tail, and I only cut the axis at 750 minutes in some plots for readability.

Here are the first few rows of the cleaned DataFrame (selected columns shown):

| name                                 |   minutes |   n_steps |   n_ingredients |   calories |   avg_rating |
|:-------------------------------------|----------:|----------:|----------------:|-----------:|-------------:|
| 1 brownies in the world    best ever |        40 |        10 |               9 |      138.4 |            4 |
| 1 in canada chocolate chip cookies   |        45 |        12 |              11 |      595.1 |            5 |
| 412 broccoli casserole               |        40 |         6 |               9 |      194.8 |            5 |
| millionaire pound cake               |       120 |         7 |               7 |      878.3 |            5 |
| 2000 meatloaf                        |        90 |        17 |              13 |      267   |            5 |



### Univariate Analysis

<iframe
  src="assets/avg-rating-dist.html"
  width="800"
  height="600"
  frameborder="0"
></iframe>

Average ratings are heavily concentrated at the top, with about 59% of rated recipes at exactly 5.0 and a long, thin tail toward lower ratings. The spikes at whole numbers appear because about half of rated recipes have only one rating, which makes their average a whole number.

<iframe
  src="assets/cooking-time-dist.html"
  width="800"
  height="600"
  frameborder="0"
></iframe>

Cooking times are strongly right-skewed, with the median recipe taking 35 minutes, and about 96% taking 300 minutes or less. This plot is cut off at 750 minutes for readability, since only a small number of recipes take much longer.

### Bivariate Analysis

<iframe
  src="assets/time-vs-rating-scatter.html"
  width="800"
  height="600"
  frameborder="0"
></iframe>

Taken from a random sample of 10,000 recipes, this scatterplot shows no strong relationship between cooking time and average rating. Recipes of every length sit at or near 5.0, and the correlation is close to zero (about -0.03).

<iframe
  src="assets/rating-by-time-group.html"
  width="800"
  height="600"
  frameborder="0"
></iframe>

The rating distributions of short and long recipes look very similar, with a large spike at 5.0 in both. Short recipes have a slightly larger share of perfect ratings (about 59.3% vs. 58.5%) and a slightly higher mean (4.645 vs. 4.610).

### Interesting Aggregates

Here are the median values of a few recipe columns for short (30 minutes or less) and long recipes:

| time_group   |   calories |   minutes |   n_ingredients |   n_steps |
|:-------------|-----------:|----------:|----------------:|----------:|
| long         |      355.9 |        60 |              10 |        11 |
| short        |      245.7 |        20 |               7 |         7 |

Compared with long recipes, short recipes have a lower median number of steps (7 vs. 11), fewer ingredients (7 vs. 10), and fewer calories (about 245.7 vs. 355.9). This suggests that short and long recipes are different kinds of dishes, so any difference in their ratings may partly reflect those differences and not cooking time itself.

## Assessment of Missingness

### NMAR Analysis

The column in this dataset picked with non-trivial missingness is `avg_rating`. It is missing for 2,609 out of the 83,782 recipes (~3.1%), meaning recipes that no one gave a rating.

I believe `avg_rating` is likely **NMAR** (not missing at random). Whether someone leaves a rating could depend on how they felt about the recipe, which is the value that would be missing. For example, a person who found a recipe merely mediocre may not bother to rate it, so recipes that would have received middling ratings are more likely to end up with no rating at all.

To explain the missingness and make it MAR (missing at random), I would want data on how many people viewed, saved, or cooked each recipe. If a recipe has no ratings simply because few people ever saw it, that exposure data would account for the missingness without needing to know what the rating would have been.

### Missingness Dependency

To see what the missingness of `avg_rating` does depend on, I ran two permutation tests with the same setup, using the K-S statistic as the test statistic since both columns are numeric (and I wanted to compare whole distributions, not just means). I used 500 shuffles of the column and a significance level of 0.05.

- **Null hypothesis:** the distribution of the column is the same whether or not `avg_rating` is missing.
- **Alternative hypothesis:** the distribution of the column is different when `avg_rating` is missing.

**Cooking time (`minutes`).** The observed K-S statistic was about 0.113, and none of the 500 shuffled statistics was as large (the p-value was 0.0). I reject the null hypothesis. The missingness of `avg_rating` depends on cooking time, so it is MAR with respect to `minutes`.

**Protein (`protein`).** The observed K-S statistic was about 0.018, and the p-value was about 0.31, well above 0.05. I fail to reject the null hypothesis, so I found no evidence that the missingness of `avg_rating` depends on protein. This does not prove that it is unrelated to protein, only that this test did not detect a relationship.

<iframe
  src="assets/missingness-minutes.html"
  width="800"
  height="600"
  frameborder="0"
></iframe>

The plot compares the cooking-time distribution of recipes with a missing `avg_rating` to those without (each scaled to proportions, up to 750 minutes). Recipes with no rating tend to take longer: their median cooking time is 45 minutes vs. 35, and the share of recipes with no rating rises from about 2.3% for recipes of 15 minutes or less to about 4.4% for recipes over two hours.

**What this means for my question.** Because longer recipes are more likely to be unrated, the short vs. long comparison of ratings leaves out proportionally more long recipes. If those unrated recipes would have been rated differently, my result about cooking time and ratings could be affected.

## Hypothesis Testing

To test whether the small difference in ratings between quick and long recipes could be by chance, I ran a permutation test using only recipes that have an average rating.

- **Null hypothesis:** The average ratings of short recipes (30 minutes or less) and long recipes (more than 30 minutes) have the same distribution, and differences observed are due to random chance.
- **Alternative hypothesis:** The average rating of short recipes is higher than that of long recipes, and the observed difference cannot be explained by random chance alone.
- **Test statistic:** The mean average rating of short recipes minus the mean average rating of long recipes.
- **Significance level:** 0.05.

**Result.** The mean average rating is about 4.645 for short recipes and about 4.610 for long recipes, so the observed test statistic is about 0.035. I shuffled the short and long labels 1,000 times and recomputed the test statistic for each iteration. None of the 1,000 simulated differences was as large as the observed one, so the p-value is 0.0. The simulated differences cluster very tightly around zero, and the observed value falls far to the right of all of them.

**Conclusion.** The p-value is below my significance level of 0.05, so I reject the null hypothesis that short and long recipes have the same distribution of average ratings. The difference in mean rating cannot be explained solely by random chance, so short recipes likely have higher average ratings. The difference is small, about 0.035 stars on a 5-star scale, and with tens of thousands of recipes even a small gap can be statistically clear. This is an observational test, not an experiment, so it doesn't show that being quick causes a higher rating. Short recipes are also simpler and less time consuming, which may play a part.

**Why these choices.**
- **A permutation test** fits the question because I am comparing two groups to each other. There is no known population to draw samples from. If cooking time had no connection to ratings, the "short" and "long" labels would be arbitrary, so shuffling them shows what differences chance alone produces.
- **The difference in means** matches my question, which is about whether quick recipes have higher ratings on average. The alternative has a direction ("higher"), so I used a signed difference and a one-sided test.
- **A 30-minute cutoff** is easy to interpret ("quick" recipes) and sits close to the median cooking time (35 minutes), so the two groups are similar in size.
- **A significance level of 0.05** is the standard choice, and my p-value is far below it.
- **Only recipes with a rating are used,** because a recipe with no rating has no average to compare. As the missingness analysis showed, long recipes are a bit more likely to be unrated, so this could affect the comparison.

## Framing a Prediction Problem

**Prediction problem.** I predict whether a recipe has a **perfect average rating** (exactly 5.0 stars) from information about the recipe. This is a **binary classification** problem: the model predicts 1 (perfect average rating) or 0 (not perfect).

**Response variable.** The response variable is `is_perfect_rating`, which equals 1 when a recipe's `avg_rating` is exactly 5.0 and 0 otherwise. I chose it for three reasons. Average ratings pile up at 5.0 (about 59% of rated recipes have a perfect average), so "perfect or not" is a natural and easy-to-interpret outcome. It keeps the project on one theme, since my question is about what separates highly rated recipes, and cooking time is one of the features. A yes/no target works well with the classification tools I learned in this course, such as precision, recall, and F1.

I only use recipes with **at least 2 ratings**, which leaves 40,339 recipes. About half of all rated recipes have just one rating, so their "average" is one person's opinion, and 69% of those are 5.0 simply because that one person gave five stars. Requiring two ratings makes a perfect average mean that more than one person agreed, and it also balances the classes: 48.7% of these recipes are perfect and 51.3% are not.

**Evaluation metric.** I evaluate the model with the **F1-score** of the perfect-rating class, the harmonic mean of precision and recall. I chose it over accuracy because accuracy can look fine for a model that learns nothing: a model that always predicts "not perfect" would be right 51.3% of the time, but it would never find a single perfect recipe, and its F1-score would be 0. F1 only rewards a model that finds the perfect recipes (recall) without calling too many ordinary ones perfect (precision). I did not use precision or recall alone, because I have no reason to treat one kind of mistake as worse than the other.

**Time of prediction.** I imagine making the prediction **right after a recipe is posted**, before anyone has rated it. At that moment I would know only what the author provides: the cooking time, the number of steps, the number of ingredients, the nutrition information, the tags, the description, and the date the recipe was posted. I therefore train the model only on features of that kind. I do not use any rating, review, or number of ratings, because those don't exist until after posting. The 2-ratings filter is used only to decide which recipes to study, and never as a feature. One limit of this choice is that the model is trained on recipes that did get ratings, so its predictions for brand-new, unrated recipes assume they behave like those.

## Baseline Model

**The model.** My baseline is a **logistic regression** classifier, built in a single scikit-learn `Pipeline` that handles both the feature transformation and the model training. I split the 40,339 recipes into a training set (80%, 32,271 recipes) and a test set (20%, 8,068 recipes), trained only on the training set, and evaluated on the test set, which the model never saw. That tells me how well it generalizes to new recipes.

**The features.** The baseline uses three features, all taken from the original dataset:

| Feature | Type | Transformation |
|:--|:--|:--|
| `minutes` (cooking time) | Quantitative | Standardized |
| `n_steps` (number of steps) | Quantitative | Standardized |
| `n_ingredients` (number of ingredients) | Quantitative | Standardized |

That makes **3 quantitative features, 0 ordinal features, and 0 nominal features**. All three are numbers, so no categorical encoding was needed. I standardized each one with a `StandardScaler` (subtracting the mean and dividing by the standard deviation), so the features are on comparable scales and the logistic regression fits reliably.

**Performance.** Here are the scores for the perfect-rating class (train and test):

| Metric | Train | Test |
|:--|--:|--:|
| F1-score | 0.230 | 0.235 |
| Precision | 0.522 | 0.539 |
| Recall | 0.148 | 0.150 |
| Accuracy | 0.522 | 0.515 |

**Is it a good model? No.** It's a weak baseline and here is why:
- **It rarely predicts a perfect rating.** The recall is only 0.148, so it finds about 15% of the truly perfect recipes. 
- **Its accuracy is barely better than guessing.** About half of the test recipes are perfect, so always guessing the same answer is right about half the time, and the model's accuracy of 0.515 is only a little above that.
- **A model that always predicts "perfect" would get an F1-score of about 0.66,** much higher than 0.235. That tells me the baseline's low F1 comes from missing most perfect recipes.
- **Train and test scores are almost identical,** so the model is not overfitting. Cooking time, steps, and ingredient count simply don't contain much information about whether a recipe gets a perfect rating, and a straight-line model on three features can't capture more.

This leaves a lot of room for the final model to improve on it, using more features, engineered features, and a more flexible algorithm.


## Final Model

My final model is a **random forest classifier** (100 trees), built in a single scikit-learn `Pipeline` that holds all of the feature transformations and the model. I trained and evaluated it on the **same training and test sets as the baseline** (same split, 80% train and 20% test), so the two models are compared on the same unseen recipes.

**The features.** The final model uses 13 features:

- **The three baseline features:** `minutes`, `n_steps`, and `n_ingredients`.
- **Seven nutrition columns:** `calories`, `total_fat`, `sugar`, `sodium`, `protein`, `saturated_fat`, and `carbs`. I split these out of the original `nutrition` text column.
- **The year the recipe was posted** (`year`).
- **Two engineered features:**
  - **`steps_per_ingredient`**, the number of steps divided by the number of ingredients. It measures how elaborate a recipe is for its size. A recipe with many steps and few ingredients is fussy to make, while a recipe with many ingredients and few steps is usually an assembly of simple parts, so the ratio says something about how approachable it is that neither count shows on its own.
  - **`sugar_per_calorie`**, sugar divided by calories plus one (the "plus one" avoids dividing by zero for recipes with no calories, such as drinks). It separates sweet dishes (desserts, baked goods, drinks) from savory ones, which people rate differently, and it does so independent of how large the portion is.

The nutrition columns describe what kind of dish a recipe is, which cooking time and step counts can't, and the posting year captures how long a recipe has had to collect ratings and how the site's ratings changed over time.

I applied a `StandardScaler` to the original columns, but I don't count it as one of my new features: a random forest splits on thresholds, so standardizing doesn't change its predictions. It only keeps those columns in the pipeline alongside the engineered ones.

**The algorithm.** I chose a random forest because the relationships between these features and a perfect rating are unlikely to be straight lines. A forest can capture non-linear effects and interactions, such as a recipe being rated differently depending on its calories and its sugar together, which the logistic regression baseline can't. It is also not thrown off by extreme values (some recipes take weeks, and some have enormous nutrition values), because it splits on thresholds.

**Choosing the hyperparameters.** I tuned two hyperparameters:
- `max_depth`, the deepest a tree may grow. Deeper trees fit the training data more closely and can overfit.
- `min_samples_split`, the fewest recipes a node needs before it can be split. Larger values stop trees from fitting tiny groups.

I searched all combinations of `max_depth` in {10, 20, 30, no limit} and `min_samples_split` in {2, 20, 50, 100} with **grid search and 5-fold cross-validation on the training set only**, scored on F1 (the metric I chose for this project). The best combination was **`max_depth` = 30 and `min_samples_split` = 50**. The search then refit that model on the whole training set. The test set was used only once, for the final evaluation.

**Performance.** Here are the results on the unseen test set, next to the baseline:

| Metric | Baseline (test) | Final model (test) | Final model (train) |
|:--|--:|--:|--:|
| F1-score | 0.235 | **0.530** | 0.812 |
| Precision | 0.539 | 0.564 | 0.846 |
| Recall | 0.150 | **0.499** | 0.780 |
| Accuracy | 0.515 | 0.560 | 0.825 |

**The final model is an improvement over the baseline.** Its test F1-score more than doubles, from 0.235 to 0.530. Most of the gain is in recall: the baseline found only 15% of the perfect recipes, and the final model finds about 50%, while precision also rises a little (from 0.54 to 0.56) and accuracy goes from 0.52 to 0.56.

**Limits.** The model still isn't strong. Its test accuracy of 0.56 is only a few points above guessing, and it overfits: its F1-score is 0.81 on the training data and 0.53 on the test data. Whether a recipe gets a perfect average rating depends on many things that recipe information doesn't capture, such as the cook, the reviewers, and how many people tried it.

## Fairness Analysis

I checked whether my final model performs worse for some recipes than for others, using the model's predictions on the unseen test set (8,068 recipes) and the same final fitted model.

- **Group X:** short recipes (30 minutes or less).
- **Group Y:** long recipes (more than 30 minutes).
- **Evaluation metric:** precision, the share of recipes the model calls perfectly rated that really are. I chose it because a recipe site using this model would surface the recipes it predicts are perfect, and precision measures how often those picks are right.
- **Null hypothesis:** The model is fair. Its precision for short recipes and for long recipes is roughly the same, and any difference is due to random chance.
- **Alternative hypothesis:** The model is unfair. Its precision for long recipes is lower than its precision for short recipes.
- **Test statistic:** The difference in precision, short minus long.
- **Significance level:** 0.05.

I chose short versus long recipes because cooking time is the theme of the whole project, so it's the natural group to check for unequal treatment.

**Results.** The model's precision is about **0.571 for short recipes** and about **0.558 for long recipes**, so the observed difference is about **0.012**. I shuffled the short/long labels 500 times and recomputed the difference in precision each time. The p-value, the share of shuffled differences at least as large as the observed one, is **0.226**.

**Conclusion.** The p-value of 0.226 is above the 0.05 significance level, so I fail to reject the null hypothesis. I did not find sufficient evidence that the model's precision is lower for long recipes than for short recipes. The gap I observed is small enough that random chance could easily produce one like it. This does not prove that the model is fair, and it only means this test did not detect a difference in precision.
