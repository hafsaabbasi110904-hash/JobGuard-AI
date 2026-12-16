# Fake Job Advertisement Detection (ML + Design and Analysis of Algorithms)

Classifies a job ad as FAKE or GENUINE, explains why, and combines the model with
algorithm-based evidence into one **risk score** (LOW / MEDIUM / HIGH).

## Folder structure
- `data/fake_job_postings.csv`  EMSCAD dataset (Kaggle "Real / Fake Job Posting Prediction")
- `src/preprocess.py`   text cleaning
- `src/algorithms.py`   all DAA algorithms (see table)
- `src/features.py`    KMP-based extra model features
- `src/train_model.py`  trains baseline vs improved model, prints F1 / PR-AUC / threshold sweep
- `src/explain.py`     word effects + rule checks
- `src/risk.py`        combined risk score
- `src/app.py`         Flask web app (`templates/index.html`)
- `src/benchmark.py`   empirical comparison for the report
- `tests/test_algorithms.py`

## How to run
```
pip install -r requirements.txt
python src/train_model.py      # optional: the app trains itself if models are missing
python tests/test_algorithms.py
python src/benchmark.py
python src/app.py              # open http://127.0.0.1:5000/
```

## Where each CSC321 topic is used
| Topic | Algorithm | Role in the system |
|---|---|---|
| Brute force | naive search, bubble sort | baselines in the benchmark and on the results page |
| String matching | KMP | scam-phrase features for the model, risk score, highlighting |
| Transform and conquer | Horspool (shift table), presorting | compared with KMP; evidence is sorted before selection |
| Dynamic programming | edit distance; 0/1 knapsack | finds disguised phrases (`w0rk fr0m h0me`); picks the reasons shown within a display budget |
| Divide and conquer | merge sort | ranks all evidence, sorts highlight spans |
| Greedy | ratio greedy; interval merging | selection baseline; merges overlapping highlights |
| Backtracking | pruned subset search | proves the DP selection is optimal (checked on every request) |

Closest pair, shortest path, TSP, N-Queens, matrix multiplication and sum of subsets have no natural use here and were not forced in.

## Risk score
`0.60 * model + 0.25 * rules + 0.15 * scam phrases - good-sign discount`
(rules and phrases combined by noisy-OR). The model alone can raise the level, never lower it.

## Limitations
- Learns only from EMSCAD wording; the data is old and mostly English.
- The KMP/style features did not measurably change test accuracy (see `train_model.py` output); their value is explanation, highlighting and the risk score.
- Risk weights are hand-set, not learned. Results are predictions, not guarantees.
