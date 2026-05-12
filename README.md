# linear regression from scratch 📈

ok so i've been trying to understand how linear regression actually works, not just calling sklearn.fit() and moving on. this project is me figuring it out step by step using only numpy, documenting where i mess up and what surprises me along the way.

## goal

predict housing prices (based on size) using gradient descent.

## what i learned

- building a linear regression model from scratch really makes you understand gradient descent
- learning rate is super important — too big and it blows up, too small and it crawls
- early stopping is a nice trick to save time once the model stops improving

## what’s included

- `notebooks/linear_regression_from_scratch.ipynb` → full notebook with code, experiments, and plots
- `requirements.txt` → numpy, matplotlib, pandas, jupyter
- optional folder for `results/` if you save plots

## an experiment i ran

- tested early stopping so we don’t run unnecessary iterations

## next steps / ideas

- extend to multiple features (matrix version)
- try normal equation instead of gradient descent
- run it on a real dataset (kaggle or similar)

---
