# Stacking: does a team of models beat its best member?

**Five classifiers and a small model on top that learns whom to trust, compared on the same 30 cross-validation folds.**

![Left: accuracy on 30 folds, the stack at 0.963 next to the SVM at 0.957. Right: change in accuracy when one model leaves the stack, large only for the SVM.](images/stacking.png)

## What it shows

- **The stack scores highest, but not clearly higher than the SVM:** 0.963 against 0.957. Fold by fold the gain is +0.006, with a 95 % interval from -0.004 to +0.016, so on 1,000 points it could be chance.
- **One member does most of the work.** Without the SVM the stack drops by 2.6 percentage points. Leaving out any other model changes the result by 0.3 points or less.
- **Practical reading:** stacking is a safe default when you do not know which model is best, and a poor deal when one model already is. It costs five models, each fitted six times.

| Model | Accuracy |
|:--|--:|
| Stack of all five | 0.963 |
| SVM | 0.957 |
| Nearest neighbours | 0.931 |
| Logistic regression | 0.866 |
| Naive Bayes | 0.833 |
| Decision tree | 0.821 |

The interval accounts for the overlap of the training folds (Nadeau and Bengio, 2003). The code is in [Stacking-Classification.ipynb](Stacking-Classification.ipynb).

## Run it

```bash
pip install -r requirements.txt
jupyter lab
```

## Source

The models and the data set follow Jason Brownlee's tutorial [Stacking Ensemble Machine Learning With Python](https://machinelearningmastery.com/stacking-ensemble-machine-learning-with-python/).
