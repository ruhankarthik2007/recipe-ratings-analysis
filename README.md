# Do Quick Recipes Get Better Ratings than Long Recipes?
Name: Ruhan Karthik


This is my culminating project for DSC 80 at UCSD

## Introduction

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
