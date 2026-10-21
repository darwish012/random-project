# Bayesian Attack Classification on the UNR-IDD Dataset (Python)

A Python script that applies Bayes' rule to the UNR-IDD network intrusion dataset. For each feature it fits a probability distribution to the training data, combines the per-feature probabilities as if the features were independent, and uses the result to decide whether a test record belongs to one attack type. The script prints no results by itself; the accuracy and the confusion counts are left in variables.

## What is implemented

- The data is split 80% train / 20% test with `train_test_split`.
- Columns 7-10, 16-19, 26, 27 and 31 (by position) are printed for inspection and left out of the model; the label is column 32.
- Columns 0 and 1 are treated as discrete: their probabilities come from relative frequencies in the training set (`pmfpro`).
- Every other remaining feature column is modelled by a continuous distribution. `best_fit_distribution` fits every distribution available in `scipy.stats`, scores each against a 200-bin histogram by sum of squared error, and returns the list sorted from best to worst; the best one is used (`make_pdf`).
- Two sets of probabilities are computed on the test records: unconditional (all training data) and conditional on the first attack label found in the data (`types[0]`).
- Posterior: `P(attack | x) = P(x | attack) * P(attack) / P(x)`, where the likelihood and the evidence are products of the per-feature probabilities over the test record. Cases with a zero or undefined product are handled explicitly in the loop (set to 0 or NaN).
- Evaluation: a record is predicted as that attack type when the posterior is at least 0.5. The loop counts true positives, true negatives, false positives, false negatives and computes `accuracy`.

## Files

| File | Description |
| --- | --- |
| `milestone 2` | The Python script (no file extension). |
| `milestone 1` | An empty placeholder file (2 bytes). |

## How to run

- Python 3 with `numpy`, `pandas`, `scipy`, `statsmodels`, `matplotlib` and `scikit-learn`.
- The script imports `_distn_names` from `scipy.stats._continuous_distns`, which is a private SciPy name and may not exist in every SciPy version.
- The UNR-IDD dataset is not included. Download it, and change the hard-coded Windows path in `pd.read_csv(...)` near the top of the script to point to your `UNR-IDD.csv`.
- Copy `milestone 2` to a file such as `bayes_unr_idd.py` and run it. It fits all `scipy.stats` distributions for every feature, twice, so it takes a long time, and it opens one histogram figure per feature. To see the results, inspect `accuracy`, `true_postive`, `false_positive`, `false_negative` and `true_negative` afterwards (for example in an IDE variable explorer or by adding `print` statements).

## Author

Abdelrahman Darwish (GitHub: [@darwish012](https://github.com/darwish012))
