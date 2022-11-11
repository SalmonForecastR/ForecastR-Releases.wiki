## Model Types

The original design of ForecastR involved the generation of age-specific or total-abundance forecasts using several forecasting approaches, including: (i) simple and complex sibling regressions with the ability to include environmental/biological covariates; (ii) time series models such as ARIMA, exponential smoothing, and naïve models (based on any number of preceding years in abundance time series); and (iii) mechanistic models such as average return rate models that depend on auxiliary data such as the number of outmigrant juveniles, the number of hatchery fish released or the number of spawners in previous years. For both age-structured and non-age-structured data, AIC-based model selection takes place within model types (e.g., ARIMA and exponential smoothing) prior to model ranking across model types based on the above mentioned metrics of retrospective evaluation.

Applicable models depend on the structure of data loaded in by the user (app options respond to data structure).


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

## Naive Models

Several naïve models (i.e., simple time series models without explicitly modeled mechanisms) have performed well forecasting Pacific salmon escapements (Haeseker et al. 2008). In ForecastR, naïve time series models are used to predict escapement or terminal run at age a for the return year RY + 1 from escapement or terminal run at age a for the return years RY, RY-2, RY-4, thus representing naïve models based on the age-specific abundance of the current year, the last three years or the last 5 years, respectively.

For model RY, the naïve time series model predicts escapement or terminal run at age a for the return year RY+ 1 from escapement or terminal run at age *a* based on the equation:

$A_{RY+1,a} = A_{RY,a} + \epsilon$

For RY-2, RY-4, or any other desired time lag, naïve time series models predict escapement or terminal
run at age a for the return year RY + 1 from escapement at age a for the previous n return years
corresponding to that same age as:

$A_{RY+1,a} = \frac{\sum_{i=0}^{n} A_{RY-i,a}}{n-1} + \epsilon$  **FIX**

## Return Rate (Mechanistic) Models

The ‘return rate’ forecast method is commonly used to forecast terminal run sizes for several Washington Coast and Puget Sound natural and hatchery salmon stocks. The basic estimators for the total and age-specific terminal runs are:

**𝑇𝑅𝑅𝑌= Σ𝑇𝑅𝑅𝑌,𝑎𝑎 max𝑎 min 𝑇𝑅𝑅𝑌,𝑎= 𝑁𝐵𝑌 ∙ 𝑟𝑎  FIX**

where:
* TRRY,a = the terminal return of age a fish during return year RY
* NBY = the number of outmigrant juveniles from brood year BY = RY - a contributing to the upcoming year’s return
* ra = the average terminal return per outmigrant for age a fish for the n most recent broods,

**𝑟𝑎= Σ 𝑇𝑅𝑖,𝑎𝐵𝑌𝑖=𝐵𝑌−𝑛Σ 𝑁𝑖𝐵𝑌𝑖=𝐵𝑌−𝑛 FIX**

For the return rate forecast method, there are several variations due to:
(i) Varying forecast response variables, i.e., terminal run, escapement, etc.
(ii) Varying measures of freshwater production (i.e., releases, outmigrants, or spawners) for contributing broods
(iii) Varying numbers of years n contributing to the mean return rate, and
(iv) The degree of age specificity for return rates (i.e., there are stocks for which the return is computed using a constant return age structure).
The table below shows a numerical example of this mechanistic model using hypothetical data. Note that this process requires access to total outmigrants in 2010 in order to forecast the 2013 age-3 adult returns.

*Table: Example of return rate forecast method [Age 3 Fish; Abundance = Terminal Run]**

![ReturnRateModelTable](https://user-images.githubusercontent.com/30556192/200919918-e2f53231-1864-41eb-a12d-698e17eb00b7.PNG)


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

### Exponential Smoothing Models

Exponential Smoothing (ETS) models are a general class of novel state-space models for forecasting a univariate time series (Gelper et al. 2010). The acronym ETS can be thought of as ExponenTial Smoothing, but in effect denotes the error (E), trend (T), and seasonal components (S) which can be used to describe the time series to be forecasted. The trend component represents the growth or the decline of the time series over an extended period of time. For time series defined at time intervals which are fractions of a year (e.g., months), the seasonal component is a pattern of change that repeats itself from year to year. The error component captures irregular, short-term fluctuations present in the series, which cannot be attributed to the trend and seasonal components.

Exponential Smoothing models can be classified according to the nature of the error, trend, and seasonal components of the underlying time series. The error (E) component can be either additive (A) or multiplicative (M). The trend (T) component can be additive (A), multiplicative (M) or inexistent (N). The trend (T) component can also be dampened additively (Ad) or multiplicatively (Md). The seasonal (S) component can be either additive (A), multiplicative (M) or inexistent (N).

Each particular combination of options for the error, trend and seasonal components of a time series gives rise to a specific exponential smoothing model. Since the possibilities for each component are Error = {A, M}, Trend = {N, A, Ad, M, Md} and Seasonal = {N, A, M}, in total there exist 2 x 5 x 3 = 30 such exponential smoothing models. A complete list of the 30 exponential smoothing models is available at https://www.otexts.org/fpp/7/7. This list distinguishes between models with additive errors and models with multiplicative errors. Each model consists of a measurement equation which describes the observed time series data and some transition equations which describe how the unobserved states of the time series (i.e., level, trend, seasonal) change over time.

The **ets()** function from the R package "forecast" is used in this report to implement exponential smoothing. Given an input time series, the *ets()* function uses AIC to select the optimal exponential smoothing model for that series. The input time series for the *ets()* function include age-specific and total terminal run or escapement for a given salmon stock. For each of these series, the *ets()* function will produce an optimal exponential smoothing model after performing automated model selection on the basis of AIC. The optimal model will be such that it will have the smallest AIC value among all candidate models entertained during the model selection process.


## Simple and complex Sibling Regression Models

**Insert TEXT AND TABLES**




### Basic Approach




### Simple Sibling Regression

**Insert TEXT**


### Log Power Sibling Regression

**Insert TEXT**

### Pooled Sibling Regression Models (Simple, LogPower)


**Insert TEXT**

																										

### Sibling Regressions with Time-Varying Parameters (Kalman Filter)

**Insert TEXT AND TABLES**

### Generalized Linear Models (GLM) Sibling Regressions


**Insert TEXT**




