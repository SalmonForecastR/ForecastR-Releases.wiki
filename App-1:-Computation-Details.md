This wiki page summarizes the computational steps for each model fit and forecast, as well as the subsequent steps (retrospective, bootstrap, ranking). Note: Here we cover *how* the calculations are implemented in R. For concepts, context, and rationales, refer to: Vélez-Espino, L.A., Parken, C.K., Clemons, E.R., Peterson, R., Ryding, K., Folkes, M., and Pestal, G. 2019. ForecastR: tools to automate procedures for forecasting of salmonid terminal run and escapement. Final Report submitted to the Southern Boundary Restoration and Enhancement Fund, Pacific Salmon Commission, Vancouver BC. 119 p. Available online [here](https://www.psc.org/publications/fund-backgrounders-final-reports/#453-information-1501025108) [and here](https://www.researchgate.net/publication/331877146_ForecastR_tools_to_automate_forecasting_procedures_for_salmonid_terminal_run_and_escapement) (open in new window to stay in this page).


## Model Fits and Forecasts

Code Note: All these calculations are implemented in *R/Module_Sub_EstimationFunctions.R*. When sourced, this creates a list object with an element for each model, which has sub-elements called *estimator* and *pt.fc*. These sub-elements are calculation functions that can be accessed like this:
```
> estimation.function[["ModelName"]]$estimator(model.data= XYZ,settings=list(some model specific settings), tracing=FALSE)
```
### Naive Models

#### Model Fit
For Naive model covering mean of *n* years (*Naive-n*), calculate the running n-year average to get fitted values, and store the n filter weights as coefficients. For example, for Naive5 the weights are c(1/5,1/5,1/5,1/5,1/5). The running average calculation is implemented using the *filter()* from the *stats* package which is part of base R.

```
rng.avg.vals <- stats::filter(data.use, filter=rep(1/avg.yrs,avg.yrs),side=1) # side = 1 means "past-looking rng avg"
```

#### Point Forecast and 80% Intervals

For point forecast, apply the filter weights to the last n obs.
Simple lower and upper prediction intervals are calculated (for now) as
* For Naive2+, use 10th and 90th percentiles
* For Naive1, use +- 50%

A more appropriate approach for calculation intervals is to use the retrospective residuals, but this is implemented as a separate option.


### Sibling Regressions: Simple and LogPower

Sibling regressions are implemented using the linear model function *lm()* in base R. The only differences between the simple and logpower sibling regressions are:
* regression formula fed into the call to *lm()*
* bias correction applied during back-conversion from log-transformed data in the logpower sib reg.

#### Model Fit


```
For SibRegSimple
sibreg.formula <-  paste(names(model.data)[1], " ~ -1 + ",names(model.data)[2])
model.fit <- lm.fit(formula.use = sibreg.formula ,data.use=model.data)

For SibRegLogPower
logpower.formula <-  paste("log(",names(model.data)[1], ") ~ 1 + log(",names(model.data)[2],")")   # +1
model.fit <- lm.fit(formula.use = logpower.formula ,data.use=model.data)
```


#### Point Forecast and 80% Intervals


```
For SibRegSimple
pt.fc <- predict.lm(fit.obj,newdata = data, interval= "prediction", level=0.8 )

For SibRegLogPower
pt.fc.raw <- predict.lm(fit.obj,newdata = data , interval= "prediction", level=0.8 )
n <- length(fit.obj$fitted.values)
bias.correction <- (summary(fit.obj)$sigma^2 * ((n-2)/n)) / 2
pt.fc <- exp(pt.fc.raw + bias.correction) # convert back from log, including bias correction
# bias correction as per Sprugel (1983)
```

### Sibling Regressions: Kalman Filter

These sibling regressions with time varying parameters are implemented using custom code provided by Carrie Holt (DFO). This code was originally developed by Bryce MacGregror (2001), then adapted by Brian Pyper, Brigitte Dorner and Carrie Holt (2002-2018). For further inquires contact Carrie Holt: carrie.holt@dfo-mpo.gc.ca

#### Model Fit

Details to be included



#### Point Forecast and 80% Intervals

Details to be included


### ARIMA Model

using functions from the *{forecast}* package.

#### Model Fit

```
if(settings$BoxCox){lambda.use <- forecast::BoxCox.lambda(model.data, method="guerrero") }
if(!settings$BoxCox){lambda.use <- NULL }
model.fit <- forecast::auto.arima(model.data, allowmean=TRUE, allowdrift=FALSE, lambda=lambda.use)
```




#### Point Forecast and 80% Intervals

```
if(settings$BoxCox){lambda.use <- forecast::BoxCox.lambda(data, method="guerrero") }
if(!settings$BoxCox){lambda.use <- NULL }
fc.out <- forecast::forecast(fit.obj, h=1,lambda=lambda.use,biasadj=TRUE,level=80)
pt.fc <-  as.numeric(c(fc.out$mean,fc.out$lower, fc.out$upper))
```



### Time Series Models: ARIMA and Exponential Smoothing

using functions from the *{forecast}* package.

#### Model Fit

```
Both Models
if(settings$BoxCox){lambda.use <- forecast::BoxCox.lambda(model.data, method="guerrero") }
if(!settings$BoxCox){lambda.use <- NULL }

TimeSeries Arima
model.fit <- forecast::auto.arima(model.data, allowmean=TRUE, allowdrift=FALSE, lambda=lambda.use)

TimeSeriesExpSmooth
model.fit <- forecast::ets(model.data, model="ZZZ", lambda=lambda.use)
```




#### Point Forecast and 80% Intervals

```
Both Models
if(settings$BoxCox){lambda.use <- forecast::BoxCox.lambda(data, method="guerrero") }
if(!settings$BoxCox){lambda.use <- NULL }
fc.out <- forecast::forecast(fit.obj, h=1,lambda=lambda.use,biasadj=TRUE,level=80)
pt.fc <-  as.numeric(c(fc.out$mean,fc.out$lower, fc.out$upper))
```


