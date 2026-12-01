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

<iframe
  src="assets/cooking-time-dist.html"
  width="800"
  height="600"
  frameborder="0"
></iframe>

### Bivariate Analysis

<iframe
  src="assets/time-vs-rating-scatter.html"
  width="800"
  height="600"
  frameborder="0"
></iframe>

<iframe
  src="assets/rating-by-time-group.html"
  width="800"
  height="600"
  frameborder="0"
></iframe>




## Assessment of Missingness


### Missingness results

<iframe
  src="assets/missingness-minutes.html"
  width="800"
  height="600"
  frameborder="0"
></iframe>

### Interesting Aggregates

Here are the median values of a few recipe columns for short (30 minutes or less) and long recipes:

| time_group   |   calories |   minutes |   n_ingredients |   n_steps |
|:-------------|-----------:|----------:|----------------:|----------:|
| long         |      355.9 |        60 |              10 |        11 |
| short        |      245.7 |        20 |               7 |         7 |

## Hypothesis Testing

## Framing a Prediction Problem

## Baseline Model

## Final Model

## Fairness Analysis
