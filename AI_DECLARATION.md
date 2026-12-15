## Brick 2
- Asked an assistant: how to structure the capacity curve, how to convert standardized thresholds back to original units, how to measure bootstrap instability.
- Kept: the curve approach (max_depth 1-15), the top-3 splits translation, the 21.3 % disagreement metric.
- Not kept: any choice of depth or model.

## Brick 3
- Asked an assistant: how to structure the OOB curve, how to compare OOB vs CV, how to interpret impurity vs permutation importance differences.
- Kept: the warm_start approach, the held-out permutation importance, the cardinality explanation for rank differences.
- Not kept: any choice of n_estimators or max_features.