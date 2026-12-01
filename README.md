# econ5200-lab17-classification
# Classification: Ranking Is Not Calibration

## Objective

I investigated how probability calibration affects classification performance and economic decision costs.

## Methodology

- Simulated 8,000 loans and fitted logistic regression and random forest models.
- Compared model performance using AUC and Brier scores.
- Trained a balanced random forest and applied Platt scaling using held-out calibration data.
- Evaluated classification thresholds based on the costs of false positives and false negatives.
- Implemented expected calibration error (ECE) and developed `src/classify_tools.py` to report discrimination and calibration separately.

## Key Findings

- Logistic regression and random forest achieved AUCs of 0.8389 and 0.8232, respectively. The random forest's maximum predicted probability was 0.735.
- The balanced forest achieved an AUC of 0.8178 but overestimated default probabilities, predicting an average of 39.38% compared with the observed rate of 13.25% on the evaluation set.
- Platt scaling reduced the Brier score from 0.1710 to 0.0930 without changing AUC.
- With a missed default costing eight times as much as a false alarm, calibration reduced the cost from 791.7 to 508.3 per 1,000 decisions.
- Expected calibration error decreased from 0.2613 to 0.0242 after Platt scaling.

I learned that good ranking performance does not guarantee accurate predicted probabilities, and that calibration matters when probabilities are used for economic decisions.
