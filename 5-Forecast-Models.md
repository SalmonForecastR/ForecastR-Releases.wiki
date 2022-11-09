() denotes models not planned for the current phase

```
                                                                   
                                                                     |--- Simple
                                                                     |--- (GLM SibReg)
                                                      |--- No Cov ---|--- LogPower
                                                      |              |--- Kalman Filtered
                                 |--- Sib Reg     --- |
                                 |                    |              |--- Simple (= complex?)
                                 |                    |--- Cov    ---|--- (LogPower)
                                 |                                   |--- (Kalman)
             |--- With Age    ---|                            
             |                   |                                   |--- ARIMA  
             |                   |--- Time Series -------------------|--- Exp Smooth 
             |                   |                                   |--- (Kalman Filter)
             |                   |
             |                   |                                 
             |                   |--- Naive       -------------------|--- Generic Naive
             |                                                                                                            
             |
START------- |
             |                                                       |--- ARIMA  
             |                   |--- Time Series -------------------|--- Exp Smooth 
             |--- Without Age ---|
                                 |                                
                                 |--- Naive       -------------------|--- Generic Naive
                                                                  
                                                                        

```


## Time Series Models 

ForecastR currently includes 2 types of time series model: ARIMA and Exponential Smoothing

### ARIMA Models

ARIMA models are a general class of models for forecasting a univariate time series which can be
stationarized by transformations such as differencing and logging (Chatfield 2004). The acronym
ARIMA stands for "Auto-Regressive Integrated Moving Average."

ARIMA models are represented using the ARIMA notation (p, d, q), where p is the number of
autoregressive terms, d is the number of (non-seasonal) differences, and q is the number of lagged
forecast errors in the forecasting equation. If selected by the user, the Box-Cox transformation can be
applied to each time series prior to carrying out the ARIMA modeling. The transformation can stabilize
the variance of the original time series (e.g., by removing large fluctuations in the series or by making
the patterns noticed in the series more consistent across the entire span of the series). As a result, the
transformation can lead to simpler forecasting models which may produce more accurate forecasts.
The Box-Cox transformation encompasses a family of transformations that includes logarithmic and
power transformations. Its application involves identifying an appropriate exponent (lambda) which
indicates the power to which all of the original time series values should be raised prior to modeling.
The method identifies the lambda value which minimizes the coefficient of variation for subseries of
the original time series. Once the optimal value for the exponent lambda governing the Box-Cox
transformation is determined, the ARIMA (or exponential smoothing) models are applied to the Box-
Cox transformed data in order to produce point forecasts of abundance. These point forecasts are
back-transformed via a reverse Box-Cox transformation to obtain point forecasts on the original scale.
Further details about the Box-Cox transformation can be found at https://www.otexts.org/fpp/2/4.
Forecasting a univariate time series on the basis of ARIMA modeling involves three steps:
1. Identification: Differencing of order d is applied to make the time series stationary;
2. Estimation: An ARMA (p, q) model is fitted to the differenced time series;
3. Forecasting: The ARIMA (p, d, q) model is used to forecast future values of the time series.

ForecastR relies on the auto.arima() function from the R package "forecast" (Hyndman and Khandakar 2008) to implement the steps described above. This function uses automation to identify the orders p, d, and q of the ARIMA models fitted to historical terminal run or escapement data series specific to each age class. Specifically, the auto.arima() function finds the order of differencing d first and then identifies the orders p and q via AIC. The function then proceeds to estimate the unknown parameters describing the ARIMA (p, d, q) models and to produce point and interval forecasts.

