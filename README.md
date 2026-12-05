# fill in everything in [square brackets]:
# Recommendation_System
Creating a basic recommendation system

# Predicting Movie Ratings with Low-Rank Matrices

![Test error of every model we built](figures/hero.png)

Our best model, iterative SVD with just 2 factors, predicts hidden ratings to within 0.93 stars (RMSE). That is 10% better than the best simple average (movie average, 1.028) and 3% better than a model with user and movie effects (0.955). Adding more factors didn't help: k = 10 was slightly worse (0.932).

## The question
Can you predict what someone will like from what everyone else likes? [One or two sentences of your own.]

## The idea
Put the ratings in a matrix: one row per user, one column per movie. 94% of it is empty. If tastes depend on a few hidden factors, the full matrix should be close to low rank. We predict the baseline (average + user effect + movie effect), then let the SVD fill in the personal part with its best rank-k approximation. We hid 10% of the ratings as a test set and never used them to build any model.

## Results
1. **[Low rank beats averages, but only with the baseline subtracted.]** [One sentence with numbers.] ![Test error against k](figures/rmse_vs_k.png)
2. What it learned: A small number of factors (around 10 to 15) works best. Past that, the error goes back up.

## Limitations
With only 10 ratings, a new user mostly gets the same crowd favorites as everyone else.

## How to run it
Open any notebook in `notebooks/`, click "Open in Colab", then Runtime -> Run all. Each notebook downloads the data itself. Our functions are in `src/evaluate.py` and `src/models.py`.

## Data and references
- MovieLens 100K, GroupLens Research
(https://grouplens.org/datasets/movielens/100k/). Not included
here, as required by its license.
- F. M. Harper and J. A. Konstan (2015), The MovieLens Datasets:
History and Context, ACM TiiS 5(4).
- C. Eckart and G. Young (1936), The approximation of one matrix
by another of lower rank, Psychometrika 1, 211-218.

## Use of AI tools
For this project, claude was used to help explain code and was used to fix errors

## About
Conor Roach, Adam Lee, Kristen Mack, Danielle Cook, Erin Kelly, MATH 344L, University of South Carolina, Fall 2026.



