**forecastR allows users to quickly and easily test many variations of model ranking, in order to support interactive explorations while testing the robustness of conclusions.**

## Step 1: Choose Basic Settings For Model Ranking

*Note: These settings are selected on the left-hand panel in the "Compare" Tab.*

### Step 1.1: Choose An Evaluation Type

The first basic choice is how to calculate performance measures for each individual model. 

There are currently 4 options available, falling into 2 basic types:

- Use the fitted values (i.e., residuals from the model fit)
- Use the retrospective values (i.e. residuals from the user-selected time window for retrospective testing). For the retrospective option, there are 3 variations for handling calculating performance measures for age-structured data, because the number of available retrospective residuals available varies by age class.  Users can choose to use either *balanced years retrospective* (same retrospective years for all ages and Total, covering the time window with *min.years* for the oldest age class), *constant years retrospective* (all available retrospective years for each age, within time window defined by *min.yrs* for the youngest age), or *variable years retrospective* (use variable number of retrospective years, but same number of years for each age-specific model fit). 

The default setting is to use *balanced years retrospective* performance measures.

See details and an example on the [Performance Evaluation Wiki Page](https://github.com/SalmonForecastR/ForecastR-Releases/wiki/8-Performance-Evaluation#retrospective-performance)




### Step 1.2 Choose Performance Measures

The second basic choice is which of the calculated performance measures to use for model ranking.

*foreastR* can rank models based on 1 of the performance measures, or some aggregate index of multiple, user-selected performance measures. (See list of performance measures [here](https://github.com/SalmonForecastR/ForecastR-Releases/wiki/8-Performance-Evaluation#performance-measures))

The default setting is to include all 6 alternative performance measures (with equal weighting)


### Step 1.3: Choose How Ranks Are Calculated

The third basic choice is how performance measures for different models are compared to each other to assign ranks.

*forecastR* can produce model rankings based on two fundamentally different approaches: ordinal and scaled. 

Ranks of model relative performance are commonly calculated on an ordinal scale (first, second, third,... place). In forecastR a model's rank, by each performance measure (PM), is calculated and the PM ranks by model are then summed (or averaged) to produce an overall rank estimate. Ordinal ranking removes fine scale information on the relative performance of models, potentially resulting in model rank ties. Scaled ranking is an alternative method to ordinal ranking that preserves the relative performance of models as represented in each PM. Additionally, as each PM outcome is presented on a common scale (i.e. rank), results across PM types can be compared and summarized. The scaled method simply applies a linear scaling of the distance between PM values while fixing the best PM value equal to 0 and the worst PM value equal to the number of models assessed. Thus, like ordinal scaling the top model will have a rank of 1 and the worst model rank will equal the number of models assessed, but intermediate models will have fractional values indicating relative distance from the best model. ForecastR can present results using either ordinal or scaled ranking.

In cases when the ordinal ranking (which is the default approach) produces the same best average rank for more than one model, scaled ranking can be useful to identify a winner model.

**Ranking Example 1**
For this example, the settings are to use only 1 performance measure (MAPE) and scaled ranking is turned off.
For age 3, the six candidate models receive integer ranks from 1 to 6. For age 4, two of the models are tied for 2nd place, so both receive a rank of 2.5. The *Total.rank* is based on residuals for the total forecast (some of all ages), while the *rank.sum* is sum of age-specific ranks. For example, *TSArimaBC* has rank 1 for Age 3, rank 5 for Age 4, rank 4 for Age 5, and rank 1 for Age 6, giving a rank.sum of 11. The table is sorted based on rank.sum.


![RankingExample_SinglePMScaledRankingOn](https://github.com/user-attachments/assets/e1c7f18d-f1b1-4624-b2cf-71547017efa9)


**Ranking Example 2**

All settings for this example are the same, except that *scaled ranking* is turned on. Ranks for each model range from 0 to 6, with intermediate ranks scaled based on the relative value of the performance measure. *TSArimaBC* is still the highest-ranked model for Age 3. *TSExpSmoothBC* is still the second highest-ranked model but instead of rank = 2 2, it gets rank = 0.67. This way models that are "close" second rise up in the *rank.sum* compared to models that are "distant" second., and similarly for lower ranks. Another way of thinking about this is: with scaled ranking, any performance measure that results in very similar performance is down-weighted in the overall rank, while a performance measure with a wide spread of values has more influence on the overall rank.

![RankingExample_SinglePMScaledRankingOn](https://github.com/user-attachments/assets/60d4bffc-cab9-40d6-a98a-1ad3c4ae8826)



## Step 2: Review Alternative Ranking Approaches

*Note: These alternatives are part of the standard output on the "Compare" Tab. You see them when selecting the "Model Selection" Tab or the "Ranking Details" Tab.*

*forecastR* currently shows 3 alternatives :

* Choose best performing model by age, then add the forecasts (**Total_SumBestByAge**)
    * This option take the residuals for each age class, calculates the performance measures for each age class, and calculates the rank for each age class
    * Then it selects the best model for each age class based on the average rank for that age class across the alternative performance measures
    * Lastly, the best forecast for each age class are added up
* Choose the single model with the best performing total forecast (**Total_FC**)
    * For each forecast, this option adds up the annual observed by age and the annual forecast by age to get annual total residuals
    * Then it calculate the performance measures and model ranks using these total residuals and selects the model with the best average rank across performance measures
    * Lastly, it take the forecast from the model with the best rank based on total residuals
* Choose the single model with the best performance across age classes (**Sum_CumulRank**)
    * This option takes the residuals for each age class, calculates the performance measures for each age class, and calculates the rank for each age class
    * Then it selects the best overall model based on the sum of ranks across age classes, where the rank for each age is the average across the alternative performance measures
    * Lastly, it takes the forecast for the best overall model

