# Cross Validation

There are different strategies available:

- `scikit-learn` [TimeSeriesSplit](https://scikit-learn.org/stable/modules/generated/sklearn.model_selection.TimeSeriesSplit.html). Not ideal since each CV fold uses the time series from the beginning
-