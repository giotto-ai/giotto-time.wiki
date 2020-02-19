This wiki page is dedicated to the discussion of traditional time series models and how they fit into the `giotto-time` framework.

A good overview of some fundamental forecasting methods is available [here](https://towardsdatascience.com/an-overview-of-time-series-forecasting-models-a2fa7a358fcb).

A fitting procedure for ARIMA is described [here](https://otexts.com/fpp2/arima-r.html). Ideally we should support all the things they mention there.

## Simple methods

- [Naive methods](https://otexts.com/fpp2/simple-methods.html) (Average, Naive, Seasonal naive, Drift). They are simple to implement and they should be there in a time series library. The implementation should be quite easy and compatible with our framework.

## Decomposition

A lot of decomposition methods are available. We should put some of them in the library.

- (optional) [Classical](https://otexts.com/fpp2/classical-decomposition.html). Looks like deprecated though.
- (optional) [X11](https://otexts.com/fpp2/x11.html). Better than the one before. The implementation does not look easy.
- (optional) [SEATS](https://otexts.com/fpp2/seats.html). Only for monthly and quarter data.
- [STL decomposition](https://otexts.com/fpp2/stl.html). The only disadvantage of STL compared to previous methods is that it does not handle automatically trading day and calendar variations.

In my idea, we should provide a sort of `decomposition` suite in the library, with default parameters that work well for most cases and some advanced ones to perform most advanced decompositions.

## Transformation

- Logaritmic transformation. Useful for example if you want positive forecasts.
- [Box-Cox transformation](https://otexts.com/fpp2/transformations.html)

## Prediction Intervals
- A general way to compute prediction intervals would be through bootstrap (to investigate further).
- A way worth investigating would be through [Gradient Boosting](https://scikit-learn.org/stable/auto_examples/ensemble/plot_gradient_boosting_quantile.html)

## Residual

[Analysis of the residual](https://otexts.com/fpp2/residuals.html) is very important for time series forecasting.
We should provide some tools to automatically analyze and plot the residuals. In particular check that the residuals have the following properties:

- Uncorrelated. e.g. with ACF or [Portmanteau tests](https://otexts.com/fpp2/residuals.html)
- Zero mean. 
- Constant variance.
- Normally distributed

## Regression models

We already implemented a nice interface for regression models.
What is missing is a way to automatically add a lot of [potentially useful predictors](https://otexts.com/fpp2/useful-predictors.html) automatically to the `X` matrix. What I have in mind is something similar to the `fast.ai` `get_transforms()` function, that automatically generates time series features.

## Exponential smoothing

The standard [method](https://otexts.com/fpp2/expsmooth.html) is simple. However it is not linear in the weights.
Not clear how to fit it in our framework.

Exponential smoothing is not limited to a single method. Effort has been put in improving the base model with seasonality and trend components. 9 variations [are available](https://otexts.com/fpp2/taxonomy.html) depending on how you add trend and seasonality components.

Be careful: Exponential Smoothing requires a non-linear optimization to find the best parameter. The implementation has to be careful to be optimized for speed.

## ARIMA Models

The basic hypothesis is a _stationary_ time series.

- [AR part](https://otexts.com/fpp2/AR.html): already there. We have to investigate if different methods to solve the linear system are currently used.
- [MA part](https://otexts.com/fpp2/MA.html): crucial part. How to add it to our framework?. [Here](https://stats.stackexchange.com/questions/81695/solving-for-arima-and-exponential-smoothing-coefficients) is a reference on how to compute the coefficients.
- [I part](https://otexts.com/fpp2/stationarity.html): necessary since the input time series need to be stationary. We may want to integrate this part with the seasonality/trend removal part of the library.
- [SARIMA](https://otexts.com/fpp2/seasonal-arima.html): as for the I part, we need to syncronize with the seasonality part of the library to do something consistent.

Furthermore, we need to implement:

- [ACF and PACF](https://towardsdatascience.com/significance-of-acf-and-pacf-plots-in-time-series-analysis-2fa11a5d10a8). They are used to determine the p and q coefficients in ARIMA.
- [AIC](https://en.wikipedia.org/wiki/Akaike_information_criterion) and [BIC](https://en.wikipedia.org/wiki/Bayesian_information_criterion).

## Hierarchical/grouped time series

Different approaches to tackle the problem:

- [Bottom-up](https://otexts.com/fpp2/bottom-up.html). You forecast the low-level time series and then sum up.
- [Top-down](https://otexts.com/fpp2/top-down.html). Apparently only for hierarchical structures. You forecast the top-level time series and you split it into its low-level components with **fixed** proportions. There are also methods to forecast proportions.
- [Middle-level](https://otexts.com/fpp2/middle-out.html). Mix of the previous two. The time series to be forecasted is a mid-level one in the hierarchy diagram
- [Optimal Reconciliation](https://otexts.com/fpp2/reconciliation.html). First independently produce forecasts for all series at all the levels of the hierarchy and then use a regression model solved by Generalised Least Squares (GLS) estimator to combine these to give coherent forecast.