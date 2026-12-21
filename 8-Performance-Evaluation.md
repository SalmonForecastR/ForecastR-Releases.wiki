## Purpose
* Calculate performance measures
* Use the performance measures to rank models
* Select the top-ranked models for closer consideration

The basic approach is the same for all the variations currently used in *ForecastR*
* compare the estimated values to observed values (i.e. residuals)
* calculate summary performance measures (e.g. root means square error of the residuals)

However, there are many different ways of getting a set of residuals.
The wiki page maps out the variations and establishes a terminology for our use within this project.
The next page describes how the retrospective performance measures are used for model ranking.

Note that there is a whole other family of performance measures based on *loglikelihood* (e.g. [AIC/BIC](https://stat.ethz.ch/R-manual/R-devel/library/stats/html/AIC.html)). These could be calculated for some of the models (e.g. the linear regression fits used for the various sibling regressions), but are not comparable across model fits using different data (e.g. different ARIMA models). For an overview see [Hyndman's comments](https://robjhyndman.com/hyndsight/aic/).
ForecastR is fitting different models across age classes, and also calculating performance for the total forecast, so performance measures based on likelihood would (a) not be available for all the forecast components and (b) not comparable across all models.

## Performance Measures
In all cases: *Resid = Est-Obs*

|**Label**|**Name** | **Calculation**|**Properties**|
|-- |--|--|--|
|MRE | Mean Raw Error | *Sum(Resid)/n* | TBI| 
|MAE |  Mean Absolute Error | *Sum(Abs(Resid))/n* | TBI|  
|MPE | Mean Percent Error | *Sum(Resid/Obs)/n* | TBI| 
|MAPE |  Mean Absolute Error | *Sum(Abs(Resid)/Obs)/n* | TBI|  
|MASE | Mean Absolute Scaled Error | *TBI* | TBI|  
|RMSE | Root Mean Square Error  |  *Sqrt( sum(resid^2)/n )* | TBI|


## Fundamental Variations in Residual Calculation

Residuals used for the performance measures can use different estimated values:

|**Approach**|**Description** | **Pro**|**Con**|
|-- |--|--|--|
|from the model fit  | uses all data available now to estimate what past forecasts would have been (i.e. just use the fitted values | uses all the observation, covers all available years | overconfidence in early forecasts?,different number of residuals depending on model  |
| from a retrospective test |  uses the early part of the data (e.g. first 15 years), fits the model, and calculates the forecast for the next year (e.g. year 16). Repeat for the remaining years | "more realistic" because uses only information you would have had at the time  | may leave only a short window for performance eval (e.g. if have only 20 years of data) , may be biased by recent pattern |

Note: Another approach is to get residuals from a *jackknife* test (i.e. drop a few obs and estimate the forecast, repeat). However this is not applicable to time series models, because it scrambles the data, and is not currently part of the *ForecastR* functionality.



## Implementation

### Fitted Performance
* Output from the module *fitModel()* includes residual-based performance measures by age class (i.e. using the fitted values, a.k.a "static retrospective") in the element *$fitted.pm*.

### Retrospective Performance
* Output from the module *doRetro()* includes three summary tables with performance measures from the dynamic retrospective:
   * *$retro.pm.all.constantyrs*: Use all the retrospective years that have the min.yrs data for the youngest age.
   * *$retro.pm.all.varyrs*: for each age class, vary the number of retrospective years used (i.e more for younger ages), but keep the number of years used to fit the model the same (e.g. for each age class, calculate the first retrospective FC for the 16th yr).
   * *$retro.pm.bal*: balanced output, using the same retrospective years for all age classes and the total. Another way of thinking about this: Use all the retrospective years that have the min.yrs data for the oldest age (and the total).

*Note that options 1 and 2 will always be the same for the youngest age, and options 2 and 3 will always be the same for the oldest age and the total. Also note that the total performance measure is based on the "total residuals =  Total FC - Total Obs", with both the Total FC and the Total Obs being simply the sum of the age-specific values.*

For an illustration of these 3 options, see the schematic at  [this issue](https://github.com/avelez-espino/Ck-ForecastR-Releases/issues/16) (TRANSFER HERE)



* Using the  data file *FinalSampleFile_WithAge_exclTotal.csv* (Atnarko 2018 FC), let's do a retrospective test with a minimum of 15 years (*doRetro()* with *min.yrs =15*)
* This gives us retrospective residuals for each age class starting in 2005.
* However, the number of years used for each model fit (each retrospective year) differs by age class, as shown in the table below.




![Retro_Example](https://user-images.githubusercontent.com/30556192/54143805-d1ed3180-43e7-11e9-9faf-ee9d5b0d22a3.png)

This gives us 3 options for calculating performance measures based on the retrospective residuals (e.g. Mean Raw Error).

Type | Use | Marked with|Retro years used
-- | -- | -- | --
All - Constant Years | All resids (min yrs for youngest) | green area | 2005 to 2017 for all age classes and the total
All - Variable Years | Min yrs by Age | darkblue  numbers  | 2005-2017 for age 3, 2006-2017 for age 4, 2007 to 2017 for age 5, 2008-2017 for Age6 and the total
Balanced | Min yrs for oldest | box  | 2008-2017 for all ages and the total


