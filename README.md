# Car Price Model Evaluation | Regression in Python

I used an IBM course dataset of **201 car records** to estimate recorded prices and compare how model performance changes across train/test splits. I explored linear, polynomial, and ridge regression using features such as horsepower, curb weight, engine size, and highway fuel economy.

## What I found

The horsepower-only linear model scored **0.714 R²** on one 60/40 train/test split. Across four cross-validation folds, it averaged **0.522 R²**, with scores ranging from **0.048 to 0.775**. The spread shows why a single split can give an incomplete picture of performance.

![Four cross-validation scores for the horsepower-only car price model](charts/horsepower-cross-validation.svg)

## How I verified it

I reran the horsepower-only model against the checked-in CSV using the notebook’s 60/40 split with seed 0 and four-fold cross-validation. I reviewed the polynomial and ridge experiments. The notebook uses test scores to compare polynomial degrees and tunes its final ridge model using the full dataset before scoring on a subset. Those exploratory scores need a fresh holdout for an independent performance estimate.

## What this supports

The project demonstrates model evaluation and the importance of keeping tuning separate from final testing. A follow-up comparison could tune models on training folds and measure dollar error on a held-out set.

[Original notebook](Model_Evaluation_and_Refinement_cars%20%281%29.ipynb) · [IBM course dataset](module_5_auto.csv)
