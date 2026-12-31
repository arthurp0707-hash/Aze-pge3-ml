## Brick 1
- Asked an assistant: none.
- Kept: nothing.

## Brick 2
- Asked an assistant: how to structure the capacity curve, how to convert standardized thresholds back to original units, how to measure bootstrap instability.
- Kept: the curve approach (max_depth 1-15), the top-3 splits translation, the 21.3 % disagreement metric.
- Not kept: any choice of depth or model.

## Brick 3
- Asked an assistant: how to structure the OOB curve, how to compare OOB vs CV, how to interpret impurity vs permutation importance differences.
- Kept: the warm_start approach, the held-out permutation importance, the cardinality explanation for rank differences.
- Not kept: any choice of n_estimators or max_features.

## Brick 4
- Asked an assistant: how to structure the validation curve vs number of trees for two learning rates, how to run early stopping on a validation fraction, how to compare boosting vs forest under the same folds.
- Kept: the staged/validation-score curve approach, early stopping inside the training data, the learning-rate sweep table.
- Not kept: any choice of learning rate or number of trees.

## Brick 5
- Asked an assistant: how to structure the search spaces and justify each range, how to log every trial to CSV, how to make the results table idempotent, how to plot score vs trial rank, how to run the extended search for edge values, and how to structure the nested-CV honesty paragraph.
- Kept: the justified search spaces, the RandomizedSearchCV logs, the trial-rank plots, the idempotent table update, the extended-search logs, the nested-CV comparison.
- Not kept: any choice of hyperparameters or final model.

## Brick 6
- Asked an assistant: how to write the cost matrix in the problem's units, how to compute OOF probabilities, how to plot the cost curve and ROC/PR with both operating points, how to run calibration inside the folds, how to do the C_FN sensitivity check.
- Kept: the cost matrix with assumptions, the OOF threshold selection, the calibration reliability curve, the sensitivity analysis, the results-table row.
- Not kept: any choice of threshold or cost matrix without validation.

## Brick 7
- Asked an assistant: how to structure the permutation importance and PDP/ICE, how to handle the categorical feature in the PDP, how to compute SHAP summary and local waterfalls, how to assemble the three local figures, how to run the Spearman correlation check, and how to draft the two findings and limits.
- Kept: the permutation importance, the PDP/ICE (manual PDP for the categorical), the SHAP summary and local waterfalls, the correlation check, the findings and limits text.
- Not kept: any interpretation of the findings without checking the plots.

## Brick 8
- Asked an assistant: how to structure repeated CV and paired comparison, how to run the single test read, how to do slices and costliest-error analysis, how to write the report and README.
- Kept: the repeated CV protocol, the paired-difference table, the single test cell, the slices figure, the report structure, the README.
- Not kept: any choice of final model or threshold without checking the numbers.
