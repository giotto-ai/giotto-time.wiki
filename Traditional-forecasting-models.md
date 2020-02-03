This wiki page is dedicated to the discussion of traditional time series models and how they fit into the `giotto-time` framework.

A good overview of some fundamental forecasting methods is available [here](https://towardsdatascience.com/an-overview-of-time-series-forecasting-models-a2fa7a358fcb).

## Simple methods

- [Naive methods](https://otexts.com/fpp2/simple-methods.html) (Average, Naive, Seasonal naive, Drift). They are simple to implement and they should be there in a time series library. The implementation should be quite easy and compatible with our framework.

## Seasonality

- [STL decomposition](https://otexts.com/fpp2/stl.html)

## Regression models

We already implemented a nice interface for regression models.
What is missing is a way to automatically add a lot of [potentially useful predictors](https://otexts.com/fpp2/useful-predictors.html) automatically to the `X` matrix. What I have in mind is something similar to the `fast.ai` `get_transforms()` function, that automatically generates time series features.

## Exponential smoothing

The standard [method](https://otexts.com/fpp2/expsmooth.html) is simple. However it is not linear in the weights.
Not clear how to fit it in our framework.

Exponential smoothing is not limited to a single method. Effort has been put in improving the base model with seasonality and trend components. 9 variations [are available](https://otexts.com/fpp2/taxonomy.html) depending on how you add trend and seasonality components.

## ARIMA Models

The basic hypothesis is a _stationary_ time series.

- [AR part](https://otexts.com/fpp2/AR.html): already there. We have to investigate if different methods to solve the linear system are currently used.
- [MA part](https://otexts.com/fpp2/MA.html): crucial part. How to add it to our framework?
- [I part](https://otexts.com/fpp2/stationarity.html): necessary since the input time series need to be stationary. We may want to integrate this part with the seasonality/trend removal part of the library.
- [SARIMA](https://otexts.com/fpp2/seasonal-arima.html): as for the I part, we need to syncronize with the seasonality part of the library to do something consistent.