# Recommendation_System
Creating a basic recommendation system

# Predicting Movie Ratings with Low-Rank Matrices

![Test error of every model we built](figures/hero.png)

**Our best model, iterative SVD with 2 factors, had a test RMSE of about 0.93 stars. This was about 10% lower than the movie-average baseline (1.028) and about 3% lower than the user + movie baseline (0.955).**

## The question

Can we predict how someone will rate a movie using the ratings other people have already given? We wanted to see whether a few patterns in people's ratings could give better predictions than just using averages.

## The idea

We put the ratings in a matrix with one row per user and one column per movie. About 94% of the entries are missing.

The idea is that people's preferences may depend on a small number of hidden factors, so a low-rank matrix could capture some of those patterns. We first account for the overall average and user and movie effects. Then we use a low-rank approximation of the remaining differences to make predictions.

We held out about 10% of the observed ratings as a test set and kept those ratings out of model fitting.

## Results

1. **Iterative SVD improved on the averages.** With 2 factors, it reached a test RMSE of about 0.930, compared with 1.028 for movie averages and 0.955 for user + movie effects. Adding more factors did not automatically improve the predictions.

   ![Test error against the number of factors](figures/rmse_vs_k.png)

2. **A few ratings were not enough for strong personalization.** In our new-user test with only 10 ratings, the recommendations still included many of the same crowd favorites. This showed a limitation of the model even when its overall prediction error improved.

## Limitations

- A new user with only a few ratings may get recommendations that mostly reflect what is popular.
- Lower overall RMSE does not mean every individual prediction will be accurate.
- Our results come from MovieLens 100K, so they may not carry over to other datasets.

## How to run it

1. Open this repository's `notebooks/` folder.
2. Open a notebook and click its **Open in Colab** button.
3. Choose **Runtime → Run all**. If Colab shows a warning, choose **Run anyway**.

The notebooks are numbered in project order. Each notebook downloads the data it needs. Shared functions are in `src/evaluate.py` and `src/models.py`.

## Data and references

- MovieLens 100K, GroupLens Research: https://grouplens.org/datasets/movielens/100k/. The dataset is downloaded by the notebooks and is not included in this repository.
- F. M. Harper and J. A. Konstan (2015), *The MovieLens Datasets: History and Context*, ACM Transactions on Interactive Intelligent Systems, 5(4).
- C. Eckart and G. Young (1936), *The approximation of one matrix by another of lower rank*, Psychometrika, 1, 211–218.

## Use of AI tools

We used Claude to help explain code and troubleshoot errors. We also used ChatGPT to help revise the README.

## About

Conor Roach, Adam Lee, Kristen Mack, Danielle Cook, and Erin Kelly.

MATH 344L, University of South Carolina, Fall 2026.
