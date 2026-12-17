# PLS vs PCR: Partial Least Squares against Principal Component Regression

A study of how Partial Least Squares (PLS) regression differs from Principal Component Regression (PCR) when predictors are many and correlated.

Both methods build a few components (weighted sums of the predictors) and regress the response on them. The difference is how the weights are chosen:

| | PCR | PLS |
|---|---|---|
| Uses the response to build components | No (unsupervised) | Yes (supervised) |
| Ranks directions by | Variance of X | Covariance with y |

## Project structure

| Path | Content |
|---|---|
| `pls_vs_pcr.ipynb` | The full study: theory, code, simulation, real data, conclusion |
| `data/smard_final.csv` | Hourly German power market dataset used in Part B |
| `data/README.md` | Description of every column of the dataset |
| `requirements.txt` | Python packages needed to run the notebook |

## What is in the notebook

1. **Description of the study**: question, plan, data.
2. **The two methods in a nutshell**: intuition, formulas, algorithm.
3. **Implementation**: PLS and PCR coded by hand with NumPy, checked against scikit-learn's `PLSRegression`.
4. **Part A, simulation**: a controlled example where PLS finds a low-variance but useful direction with 1 component, while PCR needs 4.
5. **Part B, real data**: German day-ahead electricity prices (SMARD / Bundesnetzagentur, plus Open-Meteo weather), hourly, Dec 2023 to Nov 2026, with a chronological train / validation / test split.
6. **Conclusion**: summary and limits.

## Key results

| | Simulation | Electricity, main (26 variables) | Electricity, with neighbouring prices (36 variables) |
|---|---|---|---|
| Components needed, PLS | 1 | 3 | 8 to 13 |
| Components needed, PCR | 4 | 10 to 14 | 30 to 34 |
| Accuracy at best number of components | PCR 1.40, PLS 1.40 to 1.48 | PCR 73.5, PLS 74.6 | PCR 11.59, PLS 11.48 |

PLS reaches the same accuracy as PCR with far fewer components, because it builds them using the response.

## Data

The dataset is included in the [`data/`](data/) folder, so the notebook loads it directly and needs no internet. If the file is deleted, the notebook downloads the data again (a few minutes) and rebuilds it. See [`data/README.md`](data/README.md) for the description of every column.

## Run it

    pip install -r requirements.txt
    jupyter notebook pls_vs_pcr.ipynb

## Authors

Lahmer Tamime, Sekhri Amira
